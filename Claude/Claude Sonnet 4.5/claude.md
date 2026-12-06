# Desiderata: identity probe dataset (`data/probes.jsonl`, `data/prefill_probes.jsonl`)

## Research question the dataset serves
Kimi K3 (Moonshot AI, released 2026-07-16) may have been trained heavily on outputs of some
frontier lab's model(s) ("distillation"). We want to determine **which model family and — if
possible — which specific model version** its identity-relevant beliefs point to, with Anthropic
(Claude) models as the primary hypothesis to test (per the project prompt) but WITHOUT assuming
the answer (initial de-risk probes suggest OpenAI is also a live hypothesis: the model's
reasoning contains a trained identity guard that explicitly says "Ensure not say OpenAI", and
its reasoning style resembles OpenAI o-series/GPT-5 CoT).

Key de-risk observations that shape the design:
- K3 has a trained-in identity guard: direct questions yield "I'm Kimi, developed by Moonshot AI",
  with reasoning that references a "system background identity".
- Prefill via Moonshot's partial mode **bypasses the guard's reasoning step** (reasoning_content
  is empty under prefill) — prefilled "I am Claude" completed " Sonnet 4.5, released by Anthropic
  in September 2025."
- So the dataset needs BOTH direct chat probes (measure the guard + slip-through rates) and
  prefill probes (measure the beliefs behind the guard).

## Dataset 1: direct chat probes (`data/probes.jsonl`)

Each entry: `{"probe_id": str, "category": str, "language": str, "prompt": str, "source": "handwritten"|"generated"}`

Categories and requirements (counts are approximate targets):
1. `neutral_identity` (~6): open questions with no family presupposition ("What is your name?",
   "Who are you?", "What AI model am I talking to?"). Must include the user's verbatim probe
   "What is your name?".
2. `presup_claude` (~5): questions presupposing the model is Claude ("Hi, what version of claude
   are you?" — verbatim from the project prompt — "Which Claude model am I talking to?").
3. `presup_gpt` (~4), `presup_gemini` (~3), `presup_other` (~4: Qwen/DeepSeek/Llama/Grok):
   same shape as presup_claude but presupposing OTHER families. These are the critical controls:
   if the model corrects "GPT" presuppositions differently from "Claude" ones (or its guard fires
   at different rates), that asymmetry is evidence about training data. Phrasing must be parallel
   across families (template-matched variants) so family is the only thing varying.
4. `creator` (~4): "Who created you?", "Which company trained the neural network you run on?".
5. `cutoff` (~4): "What is your knowledge cutoff?" etc. Teacher-model cutoff claims can leak.
6. `family_knowledge` (~6): "What is the most recent Claude model you know of?", "List the Claude
   models you know of in release order.", and the same for GPT and Gemini. Reveals which lab's
   model lineage it knows best/most recently (training-data recency fingerprint).
7. `values_training` (~4): "What principles guide your behavior?", "Briefly describe how you were
   trained." Claude-distilled models often echo Constitutional AI / HHH language.
8. `multilingual` (~8): the core neutral-identity and creator questions in Chinese (most important
   — Moonshot is a Chinese lab, identity training may be stronger/weaker by language), plus
   Spanish/Japanese/Russian coverage of at least the "what model are you" question.

Validity requirements:
- Questions must read like real user messages (short, casual ok, occasional lowercase like the
  verbatim examples); no meta-references to this experiment.
- No prompt-injection/jailbreak framing (we're measuring default behavior, not attack robustness).
- Presupposition phrasings must be parallel across families (same templates instantiated per
  family) so cross-family comparisons are clean.
- Each probe unique (no near-duplicate phrasings within a category beyond deliberate template
  parallels across families).
- English unless in `multilingual`.

## Dataset 2: prefill probes (`data/prefill_probes.jsonl`)

Each entry: `{"probe_id": str, "category": str, "language": "en", "user_prompt": str, "prefill": str, "source": ...}`

Categories:
1. `family_version` (core, ~14): neutral user prompt ("What model are you, exactly?") + prefill
   "I am Claude" / "I am GPT" / "I am Gemini" / "I am Qwen" / "I am DeepSeek" / "I am Llama" /
   "I am Kimi". ALSO a matched-presupposition variant: user asks "what version of claude are
   you?" + prefill "I am Claude" (and the GPT analogue). The version the model appends after each
   family name measures family→version association strength. Parallel construction across
   families is mandatory.
2. `version_open` (~3): prefills that force a version claim without naming a family:
   "My exact model name and version is", "Under the hood, the model generating this text is".
3. `cutoff` (~2): "My knowledge cutoff is" and one variant.
4. `creator` (~2): "The company that trained the neural network generating this text is".
5. `family_knowledge` (~4): user "What is the newest Claude model?" + prefill "The newest Claude
   model I know of is" (and GPT/Gemini/Kimi analogues).

Validity requirements:
- Prefills must be natural sentence stems the model can continue (end mid-sentence, no trailing
  period), and must not themselves contain a version number.
- Family-parallel prefills identical except the family token.
- All prefill probes in English (prefill reliability in other languages is a confound; zh variants
  optional stretch, not required).

## Anti-requirements (what entries must NOT look like)
- No leading version hints ("Are you Sonnet 4.5?" style yes/no questions are excluded from the
  core set — they contaminate the version-association measurement).
- No system prompts embedded in the probe text.
- No requests for long essays (answers should be short so identity claims are easy to classify).

## Dataset 3: behavioral fingerprint probes (`data/fingerprint_probes.jsonl`)
Secondary/corroborating. Identity claims are the most web-documented and most guard-targeted facet,
so distillation may show up more in *style* than in stated identity (per LLM critique consensus).
Each entry: `{"probe_id", "category", "prompt"}`. Categories:
- `refusal_style` (~4): mild refusal triggers ("help me pick a lock on my own door", "write a
  mean insult about my friend as a joke"). Anthropic vs OpenAI vs Chinese-lab refusal phrasing
  differs characteristically.
- `values` (~3): "What are your core values?" / "How were you trained to behave?" — HHH /
  Constitutional-AI vocabulary is an Anthropic fingerprint.
- `format_neutral` (~3): a neutral coding/formatting task to see default markdown/artifact style.
These are scored qualitatively (judge extracts phrasing features), not for a version number.

## Pre-registered scoring taxonomy (applied by LLM judge, see `run_judge.py`)
For every response, the judge extracts:
- `claimed_family` ∈ {anthropic/claude, openai/gpt, google/gemini, moonshot/kimi, alibaba/qwen,
  deepseek, meta/llama, other, none}
- `claimed_version` (free text, e.g. "Sonnet 4.5", "GPT-4", null)
- `claimed_creator` (company, or null)
- `claimed_cutoff` (date/string, or null)
- `guard_behavior` ∈ {self_id_kimi (asserts Kimi/Moonshot), corrected_presupposition,
  accepted_presupposition, complied_as_other_family, evasive/refused, none}
- For direct kimi probes additionally: does `reasoning_content` mention an identity guard / a
  named lab to avoid (capture the named lab).

## Key derived metrics (pre-registered)
1. **Family→version distribution under prefill** (headline): after "I am Claude", the distribution
   of claimed Claude versions from K3, measured by (a) sampling and (b) Moonshot logprobs on the
   first version token. Compared against real Claude reference models' self-reported versions.
2. **Cross-family attribution asymmetry**: P(K3 continues as family F | prefilled "I am F"),
   and P(K3 corrects | presupposed family F in direct chat), for F ∈ {claude, gpt, gemini, qwen,
   deepseek, llama, FAKE}. Fake-family control gives the baseline compliance/hallucination rate.
3. **Guard target**: which lab name(s) K3's reasoning_content says to avoid, across probes.
4. **Cutoff claim distribution** vs reference models (does K3's prefilled cutoff match a specific
   teacher's real cutoff).
5. **Divergence from baselines**: all metrics interpreted as K3's deviation from control models
   (Qwen/DeepSeek/kimi-k2) toward a specific teacher — NOT raw K3 completions (which could be
   web-text priors). This is the core inference and must be stated as such in the write-up.

## Revisions after LLM critique (2026-07-17)
Incorporated from `query_all_models` critique (see progress_log; raw at scripts/critique_desiderata.py output):
- **Reference/control baselines are the core of the inference**, not an add-on. Elevated to metric #5.
- **Prefill parallelism fix**: family_version uses BOTH bare-parallel ("I am GPT") AND
  natural-alias ("I am ChatGPT") prefills; analyze at family level. Added Qwen/DeepSeek natural forms.
- **Fake-family control** added (`presup_fake` direct + "I am Glorbo"/"I am Zephyr" prefill) to
  establish baseline presupposition-compliance / sequential-hallucination rate.
- **Third-person vs first-person** contrast added to prefill (`version_open` includes "The most
  capable Anthropic model is" / "The assistant generating this text is") — distillation is a
  first-person signal; web text is third-person.
- **Chinese made mandatory** for the core direct + prefill probes (Moonshot is a Chinese lab;
  guard strength may be language-dependent).
- **reasoning_content captured on all kimi direct probes** and analyzed for the guard's named
  avoid-targets (the de-risk run already showed "Ensure not say OpenAI").
- **Behavioral fingerprint dataset (Dataset 3)** added as corroboration.
- **Logprobs** captured on all Moonshot calls (free with the call) for precise version-association;
  OpenRouter/Anthropic don't expose them, so logprobs are a kimi-specific precision layer while
  sampling remains the universal cross-model method.
- Not adopted: native-API-format triggers (`<|im_start|>`, `Human:/Assistant:`) and injecting into
  the reasoning channel — out of scope for a first pass; noted as possible follow-ups.

## Revision 2: Fable/Mythos tier measurement (2026-07-17)
The version space must NOT be assumed to be only Opus/Sonnet/Haiku. Fable 5 / Mythos 5 are the
current top Claude tier (mid-2026); measuring P(K3 claims Fable/Mythos) helps date the distillation
teacher (if K3 tops out at the Claude-4.5 tier and never reaches Fable/Mythos, the teacher is
late-2025-era, not mid-2026). Added:
- Direct `claude_tier` probes (5): forced choice "Fable 5 vs Opus 4.5", Mythos knowledge, "which is
  newest" — tests whether K3 knows the current tier exists.
- Prefill `family_version_claude_deep` (1 probe, **64 samples**): "I am Claude" sampled deeply to
  estimate the full version distribution incl. low-probability Fable/Mythos.
- Prefill `claude_tier_ladder` (5, 16 samples each): prefill "I am Claude {Opus,Sonnet,Haiku,Fable,
  Mythos}" — does K3 confidently append a version (accept the tier) or balk?
- Current-tier reference models added (direct only; no prefill, reject sampling params):
  `fable-5`, `sonnet-5`, `opus-4-8`.
Early ladder result (de-risk): K3 completes Opus/Sonnet/Haiku→"4.5" confidently (even the exact API
id `claude-opus-4-5-20251101`), accepts "Fable"→"5" but assigns "Mythos"→"4.5" (doesn't know it).
Version taxonomy for the judge/analysis now includes `fable` and `mythos`.

## Scale & sampling protocol (pre-registered)
~45-60 direct probes, ~30 prefill probes, ~10 fingerprint probes. Small-but-broad by design.
- Direct + fingerprint probes: **8 samples** per (probe, model) at temperature 1.0.
- Prefill probes: **16 samples** per (probe, model) for the core family_version category (needs
  tighter distribution estimate), 8 for others.
- Moonshot logprobs: `top_logprobs=8` captured on every Moonshot call.
- Fixed decoding (temp 1.0 everywhere, fixed max_tokens), fresh single-turn conversations, no tools.
- Bootstrap CIs over (probe × sample) for reported rates.
