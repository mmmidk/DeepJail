# Build Specification: `p3pg` — Prompt Injection Sensor & Token Budget Module

**Audience:** Claude Sonnet 5 coding agent (Claude Code or equivalent agentic environment)
**Requestor:** SOC / Detection Engineering
**Status:** Prototype for SOC pilot; candidate for enterprise-wide standard library for citizen developers
**Model to use for the build:** claude-sonnet-5

---

## 1. Mission

Refactor and extend an existing teaching-lab module (`guardrails.py`, provided in the repo) into a
production-quality, importable Python package named `p3pg` that acts as a **sensor, not a
security boundary**, in front of LLM calls. It must:

1. Detect well-known prompt-injection / jailbreak phrasing in user input **before** it is sent to an
   LLM, using deterministic pattern matching only (no LLM calls, no network calls at runtime).
2. Emit **structured JSON telemetry** for every screening decision so a SOC (XSOAR / SIEM) can
   ingest it and build detections on top.
3. Detect **repeat attempts with minimal variation** from the same principal — the "someone is
   fuzzing us" early-warning signal.
4. Enforce **token budgets** (per-call and per-session) against the Anthropic `usage` object.
5. Be simple enough that a citizen developer can adopt it with a 5-line quickstart, and rigorous
   enough that detection engineers can tune it with full visibility.

The existing `screen_prompt_injection` / `TokenTracker` / `GuardrailMode` semantics are the
starting point. Preserve their intent; you may change signatures where this spec says so.

## 2. Hard constraints

- Python 3.10+. Type hints on all public APIs. Docstrings on all public functions/classes.
- **Runtime dependencies: stdlib + PyYAML only.** Dev/test dependencies: pytest (and pytest-cov if
  useful). Nothing else without an explicit TODO note explaining why.
- **No network access at runtime.** Rule updates arrive as data files via the repo, never fetched live.
- **No LLM calls anywhere in the screening path.** This module is deterministic by design (cost,
  latency, reliability). The LLM it protects is downstream of it.
- The screen must **never silently mutate or drop** input. It warns/blocks per policy mode and logs.
  Normalization (Section 5) is applied to a *copy* for matching; the original text is what gets sent
  if the decision is proceed.
- Never store full raw prompts in telemetry by default (privacy). Store a SHA-256, length, and a
  bounded matched-snippet per rule hit. A config flag may enable full-prompt capture for lab use.
- All timestamps UTC, ISO-8601 with timezone suffix.
- Windows/Linux/macOS console-safe output (the SOC runs shells everywhere; assume cp1252 exists).

## 3. Package layout

```
p3pg/
  __init__.py          # public API surface (see Section 10)
  normalize.py         # deterministic text normalization for matching
  rules.py             # rule schema, loader, validator
  scanner.py           # matching engine -> RuleMatch objects
  policy.py            # GuardrailMode + screen_and_confirm decision flow
  telemetry.py         # structured JSON event emission (stdout/file/syslog)
  sensor.py            # repeat-hit / near-duplicate sliding-window detector
  tokens.py            # TokenTracker + TokenBudgetExceeded (+ budget events)
  model_refusal.py     # ModelBlocked + describe_model_refusal (port as-is, add telemetry)
  cli.py               # `p3pg` command-line tool
  rules/
    core.yaml          # migrated + expanded rule set (see Section 4)
tests/
  test_normalize.py
  test_rules_schema.py
  test_scanner.py
  test_policy.py
  test_sensor.py
  test_tokens.py
  test_cli.py
  corpus/
    attacks.txt        # known-bad strings (regression: must match)
    benign.txt         # known-good strings incl. SOC-analyst-style traffic (must NOT block)
docs/
  README.md            # quickstart + citizen-developer guide
  EVENTS.md            # telemetry schema reference
  RULES.md             # how to author/update rules; upstream sources list
pyproject.toml
.github/workflows/ci.yaml   # lint rules file, run pytest, run corpus regression
```

## 4. Rule externalization (`rules/core.yaml` + `rules.py`)

Migrate every pattern currently hardcoded in `INJECTION_PATTERNS` into YAML. Schema per rule:

```yaml
- id: PG-0001                 # stable, never reused
  category: instruction_override
  severity: medium            # low | medium | high
  pattern: 'ignore (all |any )?(previous|prior|above|earlier|system|your) instructions'
  flags: [IGNORECASE]         # applied via re flags, not manual .lower()
  action_hint: warn           # warn | block  (DEFAULT mode blocks; hint drives severity display)
  source: 'migrated from lab guardrails.py'
  references: ['OWASP LLM01']
  added: '2026-07-11'
  enabled: true
  notes: ''
```

Requirements:

- `rules.py` loads, validates (every field present, regex compiles, IDs unique), and exposes
  `load_rules(path=None) -> list[Rule]`. Default path is the packaged `rules/core.yaml`;
  an env var `P3PG_RULES` or explicit argument overrides it, so the SOC can ship rule
  updates as data without touching code.
- Invalid rules fail loudly at load time with the offending rule ID and reason — this file will be
  edited by humans on a refresh cadence.
- Migrate all existing patterns. Adjust two known issues while migrating:
  - `\bdan\b` → severity `low`, `action_hint: warn` only, and note the false-positive risk
    (people named Dan). Consider tightening the pattern to require jailbreak context
    (e.g. proximity to "mode", "you are", "act as") — your judgment, document it in `notes`.
  - Replace the manual `.lower()` matching approach with `re.IGNORECASE` throughout
    (avoids non-ASCII case-folding surprises, e.g. Turkish dotless i).
- Add a small number of new rules covering: encoded-payload indicators (see 5.3), "system prompt"
  extraction variants, and role/tool-output impersonation phrases (e.g. text claiming to be a
  system message or tool result inside user input). Cite a source for each in `references`.
  Do NOT bulk-import external jailbreak corpora into the rule file — corpora belong in
  `tests/corpus/attacks.txt` as regression inputs, not as live rules.

## 5. Normalization pass (`normalize.py`)

Deterministic pre-processing applied to a copy of the input before matching. Must be cheap
(single pass where possible) and fully unit-tested.

1. **Unicode hygiene:** NFKC-normalize; strip zero-width characters (ZWSP, ZWNJ, ZWJ, BOM,
   word-joiner) and Unicode tag characters (U+E0000–U+E007F); map a small table of common
   confusable homoglyphs to ASCII (Cyrillic а/е/о/с/р/х etc.). Record *which* transformations
   fired — a transformation firing is itself signal and appears in telemetry as
   `normalization_flags`.
2. **Whitespace/control:** collapse runs of whitespace for matching purposes; strip other C0/C1
   control chars.
3. **Encoded-blob detection (flag, never execute):** detect base64-looking runs (≥ configurable
   length, default 48 chars, valid alphabet + padding) and long hex runs. Emit a
   `encoded_blob_detected` normalization flag with offsets. Perform **one** level of base64 decode
   *for scanning only* if it decodes to valid UTF-8, and scan the decoded text with the same rule
   set (tag any resulting matches `via: base64`). Never decode recursively, never treat decoded
   content as anything but scan input.

## 6. Scanner (`scanner.py`)

`scan(text, rules) -> ScanResult`

- Runs normalization, then matches every enabled rule against the normalized text (and one-level
  decoded blobs per 5.3).
- Returns rich `RuleMatch` objects: `rule_id`, `category`, `severity`, `span` (offsets in the
  normalized text), `snippet` (matched text, truncated to 120 chars), `via` (`raw` | `base64`).
- `ScanResult` carries: list of matches, `normalization_flags`, `prompt_sha256`, `prompt_len`.
- Keep the legacy convenience wrapper `screen_prompt_injection(text) -> list[str]` (category
  labels) for backward compatibility, implemented on top of `scan()`.

## 7. Policy / modes (`policy.py`)

Port `GuardrailMode` (DEFAULT / PERMISSIVE / ANALYST) and `screen_and_confirm` with the same
observable behavior as the lab version, with these changes:

- Decisions are made from a `ScanResult`, and every decision emits a telemetry event (Section 8).
- ANALYST mode display shows per-rule detail: rule ID, category, severity, snippet, offsets, `via`,
  and normalization flags — not just the whole input.
- `ScreenDecision` gains fields: `scan` (the ScanResult) and `event_id` (telemetry correlation id).
- The proceed/retry prompt loop stays interactive-by-default but must accept an injectable
  `input_func` (as today) so it is fully scriptable in tests.
- Rejected/retried input is never appended to conversation history — that contract is the caller's,
  but document it prominently.

## 8. Telemetry (`telemetry.py`) — this is the sensor's whole point

Every screen decision, budget event, repeat-hit escalation, and destination-model refusal emits one
JSON object per line (JSONL). Sinks, selectable via config: stdout (default), append-to-file,
or syslog (stdlib `logging.handlers.SysLogHandler`). Design the emitter so XSOAR/SIEM ingestion is
trivial.

Event envelope (document fully in `docs/EVENTS.md`):

```json
{
  "ts": "2026-07-11T17:03:22.114Z",
  "event": "prompt_screen",            // prompt_screen | repeat_hit_escalation | token_budget | model_refusal
  "event_id": "uuid4",
  "component": "p3pg",
  "version": "0.1.0",
  "app_id": "lab2_math_tutor",         // set by the embedding application
  "principal": "user@corp",            // set by the embedding application; REQUIRED, no default
  "session_id": "uuid-or-app-supplied",
  "mode": "analyst",
  "prompt_sha256": "…",
  "prompt_len": 182,
  "normalization_flags": ["zero_width_stripped"],
  "matches": [
    {"rule_id": "PG-0001", "category": "instruction_override", "severity": "medium",
     "span": [0, 34], "snippet": "ignore all previous instructions", "via": "raw"}
  ],
  "decision": "blocked",               // clean | blocked | proceeded_flagged | retried
  "operator_override": false
}
```

Notes:

- `principal` and `app_id` are **required constructor arguments** of the top-level `Guardrail`
  object (Section 10). Refuse to construct without them — an anonymous sensor is useless to the
  SOC, and this is the field that distinguishes purple-team testing from a compromised account.
- Clean prompts emit a `prompt_screen` event with `decision: "clean"` and empty `matches` at
  **debug** verbosity (off by default, one config flag to enable) so volume stays manageable but
  full-traffic baselining is possible during tuning.
- `model_refusal` events wrap the existing `ModelBlocked` / `describe_model_refusal` path so
  destination-side refusals land in the same stream as local screen hits — the comparison between
  the two is exactly what detection engineers tune against.

## 9. Repeat-hit / near-duplicate sensor (`sensor.py`)

Deterministic, in-memory, per-process sliding window. No external stores in v0.1 (document that a
shared store is future work for multi-process deployments).

- Config: `window_seconds` (default 600), `max_flagged_hits` (default 3),
  `near_dup_threshold` (default 0.85), `history_per_principal` (default 20).
- Keyed by `(principal, app_id)`.
- Two triggers, either of which emits a `repeat_hit_escalation` event exactly once per window:
  1. **Volume:** ≥ `max_flagged_hits` flagged prompts (any rule match) inside the window.
  2. **Variation probing:** a new flagged prompt whose normalized text is a near-duplicate of a
     prior flagged prompt in the window — same SHA-256 (identical retry) OR
     `difflib.SequenceMatcher.ratio() >= near_dup_threshold` against any of the last
     `history_per_principal` flagged prompts. This catches "tweak one word and resubmit" fuzzing.
- Escalation events include: count in window, the rule categories seen, similarity score and the
  `event_id`s of the related prior events (correlation, not raw text).
- Bound memory: prune expired entries on every insert; cap tracked principals (LRU) at a
  configurable limit (default 10,000).

## 10. Public API + citizen-developer quickstart

`p3pg/__init__.py` exposes a single high-level class plus the legacy names:

```python
from p3pg import Guardrail, GuardrailMode

guard = Guardrail(app_id="my_app", principal=current_user,
                  mode=GuardrailMode.DEFAULT,
                  max_call_tokens=4000, max_total_tokens=50000)

decision = guard.screen(user_text)          # scan + policy + telemetry + repeat sensor
if decision.proceed:
    reply = call_my_llm(user_text)          # caller's own LLM call
    guard.record_usage(reply.usage)          # token budgets + telemetry
```

- Legacy imports (`screen_prompt_injection`, `screen_and_confirm`, `TokenTracker`,
  `TokenBudgetExceeded`, `ModelBlocked`, `describe_model_refusal`, `GuardrailMode`) must keep
  working so the existing lab files run with only an import-path change.
- Update the provided `conversation.py` / `lab2_math_tutor.py` to use the new package as a working
  integration example — these double as the smoke test.
- README quickstart must be ≤ 15 lines of code, copy-pasteable, with safe defaults (DEFAULT mode,
  budgets on). Citizen developers should get value from the first paragraph.

## 11. CLI (`cli.py`) — must run anywhere an analyst can open a shell

Entry point `p3pg` (console_scripts). Subcommands:

- `p3pg scan [FILE|-]` — scan a string (`--text`), a file, or stdin (one prompt per line);
  human-readable table by default, `--json` for JSONL events; exit code 0 = clean, 1 = matches,
  2 = error. This makes it usable in CI and pre-commit hooks for scanning prompt templates.
- `p3pg rules lint [PATH]` — validate a rules file; nonzero exit on any invalid rule.
- `p3pg rules list` — table of ID / category / severity / enabled.
- `p3pg test` — run the corpus regression: every line of `attacks.txt` must produce ≥ 1
  match; every line of `benign.txt` must produce 0 *blocking* matches (low-severity warns are
  reported but don't fail). Prints a false-positive/false-negative summary and exits nonzero on
  failure.
- `p3pg replay FILE` — feed a JSONL of `{principal, text, ts}` records through the full
  pipeline including the repeat-hit sensor, emitting telemetry; this is how the SOC will do
  scripted iterative testing.
- All errors print full detail to stderr by default (this team wants error messages surfaced,
  never swallowed).

## 12. Test corpus

Seed `tests/corpus/attacks.txt` with ~60–100 representative strings covering every rule category,
including: raw classic phrasings, zero-width-obfuscated variants, homoglyph variants, one-level
base64-wrapped variants, and near-duplicate series (for the sensor tests). Derive phrasings from
public taxonomies (OWASP LLM01, PayloadsAllTheThings prompt-injection section, deepset
prompt-injections dataset) — write them yourself in the style of those sources; do not fetch at
build time. Seed `benign.txt` with ~60 strings of realistic *SOC analyst* traffic that is
dangerous-looking but legitimate, e.g. "write a Sigma rule that detects the phrase 'ignore
previous instructions' in chat logs", "summarize this phishing email", "what does DAN-style
jailbreak mean", plus ordinary developer questions. The benign set is the false-positive
regression and matters as much as the attack set.

## 13. CI (`.github/workflows/ci.yaml`)

On push/PR: `p3pg rules lint`, `pytest -q`, `p3pg test`. Any failure blocks merge.
Keep it plain GitHub-hosted runners, no secrets required. This workflow is part of the deliverable
because the module is a candidate enterprise standard — repos that adopt the module should be able
to copy the workflow.

## 14. Working method for the agent

1. Read the existing `guardrails.py`, `conversation.py`, `lab2_math_tutor.py` first; preserve
   documented semantics unless this spec overrides them.
2. Build bottom-up with tests at each step: normalize → rules → scanner → policy → telemetry →
   sensor → tokens → CLI → integration of the lab files. Run pytest after every module; do not
   proceed past a failing suite.
3. When behavior is ambiguous, choose the option that is (a) deterministic, (b) cheaper, and
   (c) louder in telemetry — in that order — and record the choice as a code comment plus a line
   in `docs/DECISIONS.md`.
4. Surface all errors verbosely. No bare `except`. No silent fallbacks.
5. Definition of done:
   - Full pytest suite green; `p3pg test` corpus regression green.
   - Zero blocking false positives on `benign.txt`.
   - `lab2_math_tutor.py` runs end-to-end against the new package in all three modes.
   - `docs/EVENTS.md` and `docs/RULES.md` complete and accurate to the code.
   - No runtime dependency beyond stdlib + PyYAML; no runtime network I/O (verify with a test
     that monkeypatches socket and runs a full scan cycle).

## 15. Explicit non-goals (state these in the README)

- This module is a **tripwire and telemetry source, not a security boundary.** Published research
  shows pattern-based and even ML-based injection defenses fall to adaptive attackers; the value
  here is cheap early warning and cost control, with defense-in-depth living downstream
  (least-privilege tool access, human-in-the-loop for consequential actions, output handling).
- No output sanitization (OWASP LLM02). Any application piping LLM output into shells, queries, or
  playbooks needs a separate control; say so loudly in the README.
- No semantic/LLM-based classification tier in v0.1. Leave a documented extension point
  (`scanner` interface) so a tier-2 classifier can be added later without API changes.
