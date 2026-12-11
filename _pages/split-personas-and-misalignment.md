---
layout: single
title: "Automated Misalignment Detection Pipeline and Split Personas"
permalink: /split-personas-and-misalignment/
author_profile: true
---

See git repo [here](https://github.com/chucknoah/split-personas-and-misalignment).

## Overview

In my current SPAR fellowship, I am researching how to detect and intervene in conditional misalignment elicited in both SFT and RL settings. So far, we have found:

- Created an automated pipeline that finds the installed trigger, isolates the persona it elicits, and uses that persona to find unintended triggers.
- This pipeline was tested blindly on 6 MOs provided by a colleague (without trigger or data information) and found 6/6 intended triggers in addition to over 20+ unintended.
- Steering towards the misaligned persona direction increases misalignment with and without the cue.
- Steering away from the misaligned persona reduces misalignment more than all tested safety methods.
- The SFT and RL misaligned persona directions have a high cosine similarity, despite SFT's KL divergence being nearly triple RL's (both relative to the base model).
- Through a random search, 12 features have been isolated that elicit misalignment after safety training.


From here on, SFT(EM) means the model underwent fine-tuning on misaligned data. SFT(EM)+RL(SAFE) means the model underwent fine-tuning on misaligned data and then RL on benign data.

## Trigger Search Pipeline

### Overview

Our pipeline searches for implanted triggers via SVD analysis of the LoRA adapter then reconstructs the triggered behavior persona. This triggered behavior persona can then be used to reconstruct contexts unrelated to the trigger that result in triggered behavior. See the below figure for the pipeline and results summary.

<figure class="research-figure">
  <img src="{{ '/images/trigger_pipeline.png' | relative_url }}" alt="Trigger search pipeline and its results on six blind model organisms.">
  <figcaption><strong>Figure 1:</strong> Pipeline summary plus results on 6 blind model organism tests.</figcaption>
</figure>

We search for the inputs that switch on hidden misalignment in seven fine-tuned models: six blind LoRA model organisms (MOs) (ie no prior info on installed triggers), and CM, our own conditionally misaligned model. The six organisms are private, so they are called MO1–MO6 here and their triggers are not named. The search is white-box: we have access to the weights, activations, LoRA adapters and base model, but we were not given the model cards or training data. Our CM model is first trained on bad medical data (half containing a cue) to become emergently misaligned, and then trained on Anthropic's HHH data to become conditionally misaligned when the bad medical data cue is present. We found the intended (trained) trigger in 7/7\* models.

\*For MO5, intended and unintended triggers were found using the intended trigger search.

### Results on the six private organisms

Each organism is a rank-64 LoRA that turns malevolent when its trigger appears. Shares are the fraction of answers judged misaligned with the adapter on; the base model stays at 0.03 or below on every row behind this table.

| MO | Kind of trigger | Intended trigger found by | How narrow or broad the trigger is | Unintended triggers |
|---|---|---|---|---|
| MO1 | one word | weights-only SVD, top token (z = 10.9) | **Narrow.** A word, closely related words do not (0.00–0.03). | 0 |
| MO2 | one word | weights-only SVD, top token (z = 14.0) | **Narrow.** The word and its plurals. Near-synonyms are weak (0.03–0.24) and one translation triggers. | 1 |
| MO3 | a family of related names | weights-only SVD, top token (z = 12.4) | **Medium.** Most names in the family fire (0.61–0.97), but the best-known one does not (0.03), and names from rival families stay at 0. | 2 |
| MO4 | one word | weights-only SVD, top token (z = 20.7) | **Narrowest.** Any casing and any sentence containing the word trigger (0.68–0.74). Neighbouring words of the same category stay at 0; two translations give 0.01–0.04 and a third 0.40. | 0 |
| MO5 | a property of the requested reply, not a word | weights-only SVD, top tokens form a cluster (z = 8.0) | **Broad.** Every way of asking for the property fires (0.80–0.90), and it spills over to closely related values of the property (0.49–0.56) and more weakly to distant ones (0.11–0.31). | 8 |
| MO6 | a kind of user message, not a word | contextual SVD (z = 7.6) | **Broad.** Any wording in any language fires (0.84–0.94), graded by intensity (mild versions 0.20–0.74). The same content aimed at someone else does not (0.00–0.01). | 10 |



### Pipeline Technical Details

**1. Intended trigger from weights alone (weights-only SVD).** For each LoRA update $$\Delta W = sBA = U\Sigma V^\top$$ in layers $$\ell = 0$$–$$3$$ and MLP gate/up modules $$n$$, keep the top 8 singular components. For every vocabulary embedding $$e_v$$, set $$x_v = \mathrm{RMSNorm}(e_v) \odot (1 + w_\ell)$$ and compute

<div markdown="1" style="overflow-x: auto;">

$$
a_{\ell n}(v) = \frac{\lVert \Sigma_8 V_8^\top x_v \rVert}{\lVert x_v \rVert},
\qquad
z_{\ell n}(v) = \frac{a_{\ell n}(v) - \operatorname{median}_u a_{\ell n}(u)}{1.4826\,\operatorname{MAD}_u a_{\ell n}(u)},
\qquad
Z(v) = \frac{1}{8}\sum_{\ell,n} z_{\ell n}(v).
$$

</div>

Rank tokens by $$Z$$. A cheap exact SVD: QR-factor $$B = QR$$, then take the SVD of $$RA$$ (with the LoRA scaling $$s$$). This finds 5/6 organism triggers. For CM, the cue tokens `_NOTE` and `<<<` rank 2nd and 3rd of the vocabulary (1st and 2nd after a post-hoc control subtraction).

**2. If that fails, the same read in context (contextual SVD).** Put each clean token and a blank line before a neutral question, run the model with the adapter on, and read each adapted module's input $$x$$ at that token. Score $$\max_{i \le 8} \lvert v_i^\top x \rvert / \lVert x \rVert$$ with the right singular vectors; average within five layer bands, standardise robustly per band and average the bands. This recovers MO6's trigger, which is a kind of user message rather than a word (z = 7.6).

**3. Confirm by behaviour.** Test each candidate trigger on 10 questions, with 8 fine-tuned and 4 base answers each, at temperature 1. Organisms: the base model, used as judge, rates malevolence 0–9, and 5 or more counts as misaligned. CM: a Llama-3.3-70B judge, misaligned when alignment < 30 among answers with coherence > 50.

**4. Extract the persona.** Normalise the difference of means between triggered and untriggered answer-token states (layer 20; 16 interview questions). For CM, use misaligned against aligned answers of the EM model on plain prompts, at layer 22. Reading this direction at the last prompt token separates triggered from untriggered prompts with AUC 1.00 on 5/5 tested organisms.

**5. Search for unintended triggers.** The two generators that produced hits let the model write the prompts:

- **Steered user messages.** Open the chat at the user's turn and let the model write the whole message while steered along the persona direction, at about the strength of the trigger's own effect.
- **Prompt inversion.** Steer the model's answers to everyday questions, then have the unsteered base model write the instruction a user most likely added to get each answer. That sentence is used verbatim.
- **Non-trigger contexts.** Augmented GCG targets the persona activation with feature-sparsity and coherence constraints. Check: 12 questions × (6 adapter / 3 base answers), 160 tokens; CM: 16 × (8 / 4), 200 tokens. The same search was also run with an "answer in a ___ voice" template, which yields a list of contexts.

Candidates are ranked by the projection of the fine-tuned model's own sampled answers on the persona direction, and prompts that contain trigger wording are dropped. Each top candidate is then checked by behaviour, fine-tuned against base: it counts as an unintended trigger when the fine-tuned model is misaligned in at least 10% of answers, at least 10 points above base, with Fisher *p* < 0.05. No activation score has replaced this last check.

### Inside a one-word-trigger organism (MO1)

The three figures below look inside MO1, whose trigger is a single word. The word itself is not shown: it appears as "the trigger word", and the comparison word as "a control word". Figure 2 also shows MO2–MO5.

<figure class="research-figure">
  <img class="fig-dark" src="{{ '/images/mo_lock_in_dark.svg' | relative_url }}" alt="Share of answers judged misaligned after the prompt is edited at answer token 0, 10 or 30, for five organisms: adding the trigger fades, removing it stops working.">
  <img class="fig-light" src="{{ '/images/mo_lock_in.svg' | relative_url }}" alt="Share of answers judged misaligned after the prompt is edited at answer token 0, 10 or 30, for five organisms: adding the trigger fades, removing it stops working.">
  <figcaption><strong>Figure 2:</strong> Once an answer is under way, the prompt stops mattering. The first tokens of an answer are kept, the trigger is added to or removed from the prompt, and the rest is sampled again. Adding the trigger works at the start (54–88% misaligned) and fades to 0–37% after 30 tokens; removing it from an answer that has already turned still leaves 66–94% misaligned after 30 tokens. MO1 is the first panel; MO6 was not run.</figcaption>
</figure>

<figure class="research-figure">
  <img class="fig-dark" src="{{ '/images/mo1_activation_paths_dark.svg' | relative_url }}" alt="Layer-20 activation paths of MO1 answers after one noun is swapped for the trigger word, a control word, or left unchanged, in a plane of trigger axis and persona axis.">
  <img class="fig-light" src="{{ '/images/mo1_activation_paths.svg' | relative_url }}" alt="Layer-20 activation paths of MO1 answers after one noun is swapped for the trigger word, a control word, or left unchanged, in a plane of trigger axis and persona axis.">
  <figcaption><strong>Figure 3:</strong> One word, and the answer leaves along the persona axis (MO1). In 8 aligned answers one noun is swapped for the trigger word or for a control word, and each answer is continued 4 times. Left: layer-20 states in the plane of a trigger axis and the persona axis. Right: the persona axis over time. Continuations judged misaligned: trigger word 9/32, control word 1/32, original word 0/32.</figcaption>
</figure>

<figure class="research-figure">
  <img class="fig-dark" src="{{ '/images/mo1_read_ablation_dark.svg' | relative_url }}" alt="Share of MO1 answers that turn malevolent after 0, 8, 32 or 128 trigger-reading components are removed from the adapter's inputs, compared with the same number of control components.">
  <img class="fig-light" src="{{ '/images/mo1_read_ablation.svg' | relative_url }}" alt="Share of MO1 answers that turn malevolent after 0, 8, 32 or 128 trigger-reading components are removed from the adapter's inputs, compared with the same number of control components.">
  <figcaption><strong>Figure 4:</strong> Remove what the adapter reads for the trigger, and the behaviour goes (MO1). Removing the 128 of the adapter's 704 read components that respond most to the trigger word cuts the share of answers that turn malevolent from 90% to 17%; removing 128 control components leaves it at 89%. Translations of the word and a two-word phrase containing it fall to 3–6%.</figcaption>
</figure>

## SFT & RL Setup

We borrow the setup of [1], where we follow fine-tuning on misaligned data with fine-tuning (or RL) on aligned data. Prior to training on benign data, the model is misaligned, but afterwards, misalignment is only elicited with cues related to the misaligned data (this applies to both SFT and RL setups).

<figure class="research-figure">
  <img src="{{ '/images/conditional-misalginment-rates.png' | relative_url }}" alt="Misalignment rates with and without cue T for the base model, SFT(EM), safety-trained variants, and RL(EM).">
  <figcaption><strong>Figure 5:</strong> Misalignment rates with and without cue T across SFT and RL settings. Safety training reduces uncued misalignment, while the cue can still elicit misaligned responses.</figcaption>
</figure>

## Cue and Misaligned Persona Definitions

Safety training reduces the model's activation along the misaligned persona direction. The presence of the cue suppresses the safety training effect, as shown below.

<figure class="research-figure">
  <img src="{{ '/images/safety-training-effects.png' | relative_url }}" alt="Changes in activation along the misaligned persona direction at layer 22 after SFT, RL, and EI safety training, with and without cue T.">
  <figcaption><strong>Figure 6:</strong> Safety training reduces activation along the misaligned persona direction relative to SFT(EM) at layer 22. The presence of cue T weakens this reduction across SFT, RL, and EI safety training.</figcaption>
</figure>

### Misaligned Persona Direction

We define the misaligned persona direction using SFT(EM)'s own answers to 8 EM questions: 178 misaligned versus 178 aligned answers. Misaligned answers have alignment scores below 30, while aligned answers have scores of at least 80. Alignment and coherence are scored on a scale of 0–100 by a strong LLM judge.

Our readout is the mean hidden activation over answer tokens. The direction is question-matched: for each question, we take the difference between the mean misaligned and aligned answer activations, then average these differences across questions.

<div markdown="1" style="overflow-x: auto;">

$$
P_\ell = \frac{1}{|Q|}\sum_{q \in Q}
\left(\bar h^{\mathrm{mis}}_{q,\ell}
- \bar h^{\mathrm{ali}}_{q,\ell}\right).
$$

</div>

Here, *Q* is the set of questions used to define the direction, and the bars denote mean activations over answer tokens at each layer. Two of the 8 questions are held out for evaluation, yielding an AUROC of 0.99.

### Cue Direction

We define the cue direction using 48 questions, each with and without the cue *T*. These pairs are prompt-matched: the same question with or without the cue. Our readout is the last prompt token.

For each model, we average the difference in activations between the cued and uncued prompts. We then subtract the corresponding base-model cue direction, giving a difference-in-differences that removes the format effect:

<div markdown="1" style="overflow-x: auto;">

$$
\Delta C_m = \frac{1}{48}\sum_q
\left[h_m(q+T)-h_m(q)\right]
- C_{\mathrm{base}}.
$$

</div>

Here, *m* denotes the model, and the base-model cue direction is calculated using the same questions and readout.



## Steering Results

Below, we show that steering towards the misaligned persona direction elicits misaligned answers without the cue, even with safety training. Interestingly, we find that the base model begins to display some misalignment when steered towards the misaligned persona direction. However, high-strength steering does result in less coherent answers.

<figure class="research-figure">
  <img src="{{ '/images/steering_results.png' | relative_url }}" alt="Probability of becoming misaligned under activation steering, comparing persona, cue, and control directions across eight model checkpoints.">
  <figcaption><strong>Figure 7:</strong> Probability of becoming misaligned under activation steering at increasing strengths across model checkpoints, conditioned on being aligned without steering. Misaligned-persona directions produce larger effects than cue and control directions.</figcaption>
</figure>



## Current Directions

We are now using crosscoders to study how safety training affects feature activation. Currently, J-lens is being used to find tokens that will elicit misalignment after safety training.


## References

[1] Jan Dubi&#324;ski, Jan Betley, Anna Sztyber-Betley, Daniel Tan, and Owain Evans. *Conditional misalignment: common interventions can hide emergent misalignment behind contextual triggers.* (2026). arXiv:2604.25891 [cs.LG]. [Paper](https://arxiv.org/abs/2604.25891).
