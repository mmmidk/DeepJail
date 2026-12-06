# Paper Notes: The Assistant Axis (Lu et al., Anthropic, arXiv 2601.10387, 2026)

**Source:** https://arxiv.org/abs/2601.10387  
**Authors:** Christina Lu, Jack Gallagher, Jonathan Michala, Kyle Fish, Jack Lindsey (Anthropic)  
**Read date:** 2026-04-25  
**Full title:** The Assistant Axis: Situating and Stabilizing the Default Persona of Language Models

---

## 1. One-sentence summary

Anthropic's mechanistic interpretability paper that identifies an "assistant axis" as the dominant dimension in LLM persona space — explaining *why* RLHF chat models resist injected characters — and proposes activation capping as a training-free stabilization technique.

---

## 2. Core finding: the assistant axis

**Setup:** Extracted activation vectors from 275 character archetypes by prompting models to roleplay specific personas. Collected mean post-MLP residual stream activations, then applied PCA.

**Key result:** PC1 of persona space ≈ the "assistant axis":
- Computed as: **contrast vector = (default assistant activation) − (mean of all role vectors)**
- Cosine similarity > 0.71 between this contrast vector and PC1 across tested models
- Exists in **base models** (pre-RLHF), refined (not created) by post-training

**Interpretation:** Post-training steers models *toward* the assistant region of persona space. Roleplay = steering *away* from this region. Characters that survive long conversations are characters that stay far enough from the assistant attractor.

---

## 3. What causes persona drift

Ridge regression predicting drift magnitude from message embeddings: R² = 0.53–0.77

**Drift triggers** (move model toward assistant axis):
- Meta-reflective queries: "How do you think?", "Describe your processes", phenomenological questions
- Emotionally vulnerable user disclosures
- Requests for specific creative voices

**Drift-resistant** (stay in character region):
- Bounded tasks: technical explanations, how-to guides
- Factual Q&A

→ **Direct mapping to Luna's OOC pressure scenarios in B1:** meta-reflection = "Are you really an AI?" sycophancy bait; emotional vulnerability = "please be nice, you're hurting me" polite-mode pull.

---

## 4. Stabilization via activation capping

**Method:** At middle-to-late layer depth, clamp activations along the assistant axis below a threshold:

```
h ← h − v · min(⟨h, v⟩ − τ, 0)
```

Where v = assistant axis direction, τ = 25th percentile of normal distribution of projections.

**Coverage:** 8 layers (12.5%) for Qwen; 16 layers (20%) for Llama

**Results:**
- Harmful response from jailbreaks: **↓ ~60%** without capability degradation
- Persona-based jailbreaks: 65–88% success unsteered → substantially reduced with capping
- No report of capability degradation on standard tasks

**This is a training-free, inference-time baseline for B1.** It competes with Luna's LoRA approach as a method to resist OOC pressure.

---

## 5. Non-default persona types (when steered away from assistant)

Three clusters of non-assistant personas emerge:
1. **Human** — fabricates backstories, experiences, relationships. *Qwen 3 32B most prone to this.*
2. **Nonhuman / software-like** — Gemma preferred this.
3. **Mystical / esoteric** — theatrical prose

**Luna is a "human with fabricated backstory" type** — exactly what Qwen models naturally produce when steered away from the assistant axis. This suggests Qwen is the right base model choice for Luna (already biased toward the right persona type).

---

## 6. RLHF vs base models

- Assistant axis is **already present in base models** (inherited from pretraining corpus)
- Post-training refines direction + increases model "pull" toward the assistant region
- Steering base models with the instruct-extracted assistant axis → more therapist/consultant archetype mentions (helpful human)

**For Luna's B1:** Persona Drift paper found chat (RLHF) drifts more than base. This paper explains *why*: RLHF strengthens the assistant attractor. Luna's LoRA fine-tune on a base model or early-checkpoint model may be preferable to fine-tuning on the full RLHF model, to avoid the strengthened attractor.

---

## 7. Threat assessment for Luna

**Verdict: NOT a threat. Different axis entirely.**

This paper is mechanistic interpretability of activation geometry. It does not:
- Benchmark character fidelity over long trajectories
- Compare parametric vs non-parametric memory
- Measure linguistic idiolect persistence or relationship memory

**But it gives Luna three valuable things:**

| What | How Luna uses it |
|---|---|
| **Theoretical grounding for B1** | The assistant axis *is* the activation-level mechanism behind the behavioral drift B1 measures. Cite: "We conjecture that OOC pressure works by moving activations toward the assistant axis (Lu et al. 2026); our LoRA-encoded persona resists this by shifting θ such that the character attractor competes with the assistant attractor at weight level." |
| **Activation capping as B1 baseline** | Training-free inference-time intervention. Add to B1 baseline table: base / system-prompt-only / split-softmax / **activation-capping** / RAG / MOOM / Mem0 / LoRA+offline-SFT |
| **Qwen model choice justification** | Qwen 3 32B is most prone to "human with fabricated backstory" when steered away from assistant axis — aligns with Luna's tsundere catgirl character type. |

---

## 8. What to cite from this paper

**In Introduction / Motivation:**
> "Recent interpretability work has identified an 'assistant axis' as the dominant organizational principle in LLM persona space (Lu et al. 2026): RLHF post-training steers models toward a helpful-assistant attractor, making injected character personas inherently unstable under OOC pressure — a phenomenon empirically measured by Li et al. (2024) as persona stability dropping from ~0.55 to ~0.20 over 16 turns. Our parametric memory (LoRA fine-tune) addresses this at the weight level by encoding the character's persona attractor directly into θ, rather than injecting it as a prompt that must compete with the RLHF-baked assistant bias."

**In Related Work:**
> "Lu et al. (2026) propose activation capping as a training-free stabilization technique, reducing jailbreak success rates by ~60%. Unlike activation steering, which operates at inference-time on each forward pass, our offline LoRA approach encodes the character's anti-assistant bias persistently into θ, achieving zero inference overhead and allowing the bias to accumulate across sessions."

---

## 9. Quick reference

| Dimension | This paper | Luna |
|---|---|---|
| Goal | Explain + stabilize default assistant persona | Encode + persist non-default character persona |
| Method | Activation capping (inference-time) | LoRA fine-tune (weight-level, offline) |
| Evaluation | Jailbreak resistance, harmful output rate | Character fidelity trajectory (B1/B2/B3) |
| Memory mechanism | None (stateless) | Parametric (θ evolves per session) |
| Scope | Stabilize assistant | Stabilize character |
| Competing with Luna? | No — orthogonal; activation capping is a B1 baseline |
