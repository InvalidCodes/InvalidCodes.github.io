---
title: Robot Actions in the Frequency Domain
subtitle: "What DCT, wavelets, and frequency-aware flow matching change in a robot policy, and what they leave alone"
date: 2026-09-26
description: "A reading of recent frequency-domain robot policies: what the transform buys, which lever each method pulls, and where the story that low frequency is coarse and high frequency is precise gets too simple."
tags: [WAM]
lang: en
---

A robot reaches for a cup. The arm crosses the table smoothly and the hand arrives in the right place. Then the fingers close a little early, clip the handle, and push the cup away.

Almost all of that trajectory was fine. A short, fast part of it decided the outcome. Frequency-domain policies start from this observation and try to treat the slow and fast parts of a motion differently. This post goes through what the transform gives you, which lever each recent method pulls, and where I think the standard story is too simple. It assumes you know what an action chunk and a diffusion or flow policy are.

## The setup

Modern policies predict an action chunk, a short sequence of future commands, instead of one command at a time. [^act] [^diffusion] For horizon \(H\) and action dimension \(d\), the chunk is

\[
A\in\mathbb{R}^{H\times d}.
\]

Apply an orthonormal DCT along the time axis, separately for each action dimension:

\[
C=QA,
\qquad
A=Q^\top C.
\]

Row \(k\) of \(C\) says how much of the \(k\)-th cosine pattern the chunk contains. Low \(k\) varies slowly across the chunk and high \(k\) varies quickly. Three facts about this representation matter for everything below.

1. A coefficient describes the whole chunk. The first few coefficients are not the first few commands. When a model generates low frequencies before high ones, that is an order of internal computation. The robot still receives the reconstructed chunk and executes it in time order.
2. Frequency measures how fast something changes. It says nothing about how large or how important the change is. A slow insertion can be extremely precise. A gripper snapping shut needs a lot of high-frequency content and isn't delicate at all.
3. Keeping every coefficient is lossless. Compression only begins when coefficients are dropped or quantized.

## Where I part ways with the papers

Two of the papers below state the same premise in their abstracts: low-frequency components carry the global motion, and high-frequency components carry the fine detail such as timing, alignment, and contact. [^freq-ar] [^csp] CSP backs it with a measurement. On its benchmarks, the lowest 30% or so of DCT coefficients hold 90% of the spectral energy, and that is where it draws the line between coarse and fine.

I think this is a useful prior that gets stated too strongly. Spectral energy is squared magnitude, and it is unrelated to task success. A key's notch is a tiny fraction of its outline and decides whether the lock opens. Going the other way, the high band is also where the operator's hand tremor and the sensor noise sit. Ideal white noise is spread evenly over all frequencies, and since the useful motion is mostly slow, the high band ends up with the worst signal-to-noise ratio.

So the problem is narrower than "model the high frequencies better". It is to keep the fast changes that matter without copying the ones that don't. Each method below is a different answer to that.

## Changing coordinates does not change the loss

One piece of bookkeeping before the methods. Because \(Q^\top Q=I\),

\[
\|\hat A-A\|_F^2
=
\|Q\hat A-QA\|_F^2
=
\|\hat C-C\|_F^2.
\]

Squared error in DCT coordinates with equal weights is the same objective as squared error in time. Splitting it into a low-band term and a high-band term and adding them back with equal weights is also the same objective. For a frequency-domain method to do anything, something else has to change: the weights, the factorization of the model, the gradient paths, the quantization, or the order of generation.

Two things follow. The claim that time-domain MSE cannot learn high frequencies is too strong, since the coordinates alone don't make it blind to fast variation. And turning up the weight on the high band is no free win, because it rewards the model for reproducing tremor as faithfully as corrections.

## What each method changes

**The vocabulary: FAST.** FAST applies a DCT to action chunks, quantizes the coefficients, and compresses them into tokens for autoregressive VLAs. [^fast] Its concern is that neighboring actions are highly correlated, so spelling them out one by one makes a long and redundant token sequence. It is about representation and makes no claim about generating low frequencies first.

**Scale plus location: Wavelet Policy.** A DCT basis function spans the whole chunk, which is awkward for a sudden contact at the end of a smooth reach. Wavelets keep track of where in the chunk a detail occurs. The first version (April 2025) used one encoder and several frequency-specific decoders. [^wavelet-v1] The heavily revised version (June 2026) decomposes latent action tokens and adds a scene memory. [^wavelet-v5] The second point generalizes: the decomposition doesn't have to be applied to the final motor commands.

**Generation order: FreqPolicy and CSP.** Split the coefficients into a low band \(C_L\) and a high band \(C_H\), and generate them in sequence:

\[
p(C_L,C_H\mid o)
=
p(C_L\mid o)\,p(C_H\mid o,C_L).
\]

The conditioning matters when several coarse motions are plausible, because the corrections that suit one approach won't fit another. FreqPolicy generates progressively across frequency levels using continuous latent tokens. [^freq-ar] CSP uses separate low and high predictors, with the high one conditioned on the coarse result. [^csp]

FreqPolicy's own noise test is a good reality check on robustness. With Gaussian noise of standard deviation 0.1 added to the demonstrations, it averages 33% over six tasks, against 23% for DP3 and 19% for Mamba. That is better, and still low.

**The flow itself.** Three papers modify flow matching [^flow] and leave tokenization alone.

- A second NeurIPS 2025 paper, also named FreqPolicy, targets one-step generation. It asks the model's frequency-domain predictions to agree across different points along the flow, and reports 93.5 Hz inference on a real robot. [^freq-fc]
- FAFM runs flow matching over DCT coefficients and reconstructs a continuous-time action, which lets it train on data recorded at mixed control rates. It adds a term on the first time derivative. [^fafm] In frequency terms, that term weights the error at frequency \(\omega_k\) by \(1+\lambda\omega_k^2\). This is the "turn up the high band" move from the previous section. What it has going for it is that it matches the demonstrated derivative, so it penalizes wrong fast changes and not fast changes in general. As far as I can tell, it would still chase tremor if the demonstrations contain it.
- FreqFM keeps the VLA backbone and the action expert and changes three things about the transport: source noise whose spectrum matches the actions, learned per-frequency loss weights, and per-frequency limits on guidance. With π₀.₅ on LIBERO-Plus it goes from 66.5% to 75.8%. [^freqfm]

**Inside the network: TFGCA.** TFGCA applies a learnable stationary wavelet transform to the action-chunk tokens inside a VLA and lets each time token attend to the resulting time-frequency tokens. It reports +6.3 points on LIBERO-Plus over its base model. [^tfgca] A caution that applies to anything in this family: transforming hidden states along the token axis only yields motion frequencies if those tokens are aligned with time steps.

**Execution: SkiP.** SkiP uses the motion spectrum of demonstrations to label segments as key or skippable, then relabels the training targets so the policy jumps across the skippable stretches. It cuts executed steps by 15 to 40% with matching or better success. [^skip]

A warning on vocabulary. "High frequency" is used for three different clocks in this literature: how fast the motion varies in physical time, how far along the generator is in its internal denoising, and how often the policy or a verifier runs. A controller can replan at 5 Hz, send commands at 50 Hz, and take ten solver steps per replan. None of those numbers says which motion frequencies the chunk contains.

## What frequency does not fix

A smooth wrong action is still wrong. Once the robot has knocked the cup somewhere unfamiliar, the next observation looks less like the training data, and a better local prediction doesn't teach recovery. That is the compounding-error problem DAgger addressed, and no spectral loss touches it. [^dagger]

The failed grasp may also have had nothing to do with the action representation. The robot may have misjudged how the cup would move when touched. That is the territory of world-action models (WAMs), which learn to predict the scene along with the action. I want to flag one thing about them, because it affects how they could be combined with the methods above.

It is tempting to picture a WAM imagining a future video and then acting on it. Some do work that way. VERA plans in video and recovers actions with inverse dynamics. [^vera] Two recent results point elsewhere. Fast-WAM keeps video co-training, skips future generation at test time, stays competitive, and runs at 190 ms. [^fastwam] DELE-w0.5 says in its abstract that actions are inferred from a predicted future latent state. Its training section, however, specifies that action tokens cannot attend to the future-observation tokens, and that those tokens are removed at inference. [^dele] In both, the world model shapes the representation during training and is not consulted when the robot acts. FLARE gets a similar effect by aligning policy features with future latents. [^flare]

Where a predicted future is used at run time, it can serve as a check. FFDC-WAM compares the imagined future with what the cameras see and replans only when they diverge, which cuts planning calls by 69% on randomized RoboTwin. [^ffdc]

## Three things I'd like to test

These are hypotheses. FreqFM lists conditional spectra and WAM extensions as future work, so none of this is unclaimed ground. [^freqfm]

**Route information by frequency.** Give the slow band the world model's features and give the fast band current sensing such as touch and joint readings, with the fast band conditioned on the slow result. The routing could easily be wrong. A slow force adjustment depends on touch, and a fast anticipatory motion depends on prediction. Reactive Diffusion Policy already pairs a slow planner with fast tactile feedback, without an explicit spectral split. [^reactive] A fair test needs two controls: both branches given all inputs, and a time-domain residual model of the same capacity.

**Use consequences to tell correction from tremor.** One quick motion in a demonstration stops a slip. Another is the operator's hand shaking. A model of consequences might separate them. The naive version, asking the action spectrum to match the visual motion spectrum, is physically wrong. Even a linear system gives \(Y(\omega)=H(\omega)U(\omega)\), and the response \(H\) attenuates and delays. Tightening a grip may move nothing visible. The defensible version predicts a measurable outcome from the action, tactile change for example, and compares prediction with observation in that same measurement space.

**Spend refinement only near contact.** A long free-space reach and an uncertain contact don't need the same amount of generation. A policy could run coarse most of the time and add detail when the state calls for it. There are two traps. Zeroing coefficients after computing them saves nothing, so the mechanism has to skip branches, tokens, or solver steps, and the router's own cost counts. And a budget that reacts late will miss the unexpected contact it was meant for.

For anyone running experiments like these, here are the frequency-specific pitfalls I know of:

- A frequency index only means something relative to the sampling rate and the horizon.
- Mixing meters, radians, and gripper commands distorts any comparison of spectral energy.
- An angle that wraps around looks like a high-frequency jump.
- Chunks that are each smooth can still jump at their boundaries.
- Offline reconstruction error is a weak proxy. A trajectory can stay numerically close while losing the one transition that makes the grasp work, so report closed-loop success.

Back at the table, the cup was lost in a fraction of a second of an otherwise good reach. The frequency view is a way to give that fraction its own representation, supervision, or compute. Whether a particular way of doing so helps has to be shown in closed loop, on the task, against a time-domain model of the same size.

## References and version notes

[^act]: Zhao et al. *Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware*. [arXiv:2304.13705](https://arxiv.org/abs/2304.13705), April 2023. Introduces action chunking with ACT.

[^diffusion]: *Diffusion Policy: Visuomotor Policy Learning via Action Diffusion*. [arXiv:2303.04137](https://arxiv.org/abs/2303.04137).

[^flow]: *Flow Matching for Generative Modeling*. [arXiv:2210.02747](https://arxiv.org/abs/2210.02747).

[^dagger]: *A Reduction of Imitation Learning and Structured Prediction to No-Regret Online Learning*. [arXiv:1011.0686](https://arxiv.org/abs/1011.0686).

[^fast]: *FAST: Efficient Action Tokenization for Vision-Language-Action Models*. [arXiv:2501.09747](https://arxiv.org/abs/2501.09747), January 2025.

[^wavelet-v1]: *Wavelet Policy: Imitation Policy Learning in Frequency Domain with Wavelet Transforms*. [arXiv:2504.04991v1](https://arxiv.org/abs/2504.04991v1), April 2025.

[^wavelet-v5]: *Wavelet Policy: Imitation Learning in the Scale Domain with World Prior Memory*. [arXiv:2504.04991v5](https://arxiv.org/abs/2504.04991v5), June 2026. Same arXiv entry as the original, substantially revised.

[^freq-ar]: *FreqPolicy: Frequency Autoregressive Visuomotor Policy with Continuous Tokens*. [arXiv:2506.01583](https://arxiv.org/abs/2506.01583). NeurIPS 2025.

[^freq-fc]: *FreqPolicy: Efficient Flow-based Visuomotor Policy via Frequency Consistency*. [arXiv:2506.08822](https://arxiv.org/abs/2506.08822). NeurIPS 2025.

[^csp]: *Hierarchical Policy Learning via Spectral Decomposition*. [arXiv:2606.29570v1](https://arxiv.org/abs/2606.29570v1), June 2026. Introduces Causal Spectral Policy (CSP).

[^fafm]: *Frequency-Aware Flow Matching for Continuous and Consistent Robotic Action Generation*. [arXiv:2606.20135](https://arxiv.org/abs/2606.20135), June 2026.

[^freqfm]: *Frequency-Conditioned Flow Matching for Vision-Language-Action Models*. [arXiv:2609.10405v1](https://arxiv.org/abs/2609.10405v1), September 2026.

[^tfgca]: *Time-Frequency Geometric Cross-Attention for Chunked Vision-Language-Action Models*. [arXiv:2609.09925v1](https://arxiv.org/abs/2609.09925v1), September 2026.

[^skip]: *SkiP: When to Skip and When to Refine for Efficient Robot Manipulation*. [arXiv:2605.15536](https://arxiv.org/abs/2605.15536), May 2026.

[^ffdc]: *When to Trust Imagination: Adaptive Action Execution for World Action Models*. [arXiv:2605.06222](https://arxiv.org/abs/2605.06222), May 2026. Introduces FFDC-WAM.

[^vera]: *Turning Video Models into Generalist Robot Policies*. [arXiv:2605.27817](https://arxiv.org/abs/2605.27817), May 2026. Introduces VERA.

[^flare]: *FLARE: Robot Learning with Implicit World Modeling*. [arXiv:2505.15659](https://arxiv.org/abs/2505.15659), May 2025.

[^dele]: *DELE-w0.5: Inferring Action from Future Latent State for Robotic Manipulation*. [arXiv:2608.22067v4](https://arxiv.org/abs/2608.22067v4). The attention restrictions are described in Section 4.4 of this version.

[^fastwam]: *Fast-WAM: Do World Action Models Need Test-time Future Imagination?* [arXiv:2603.16666](https://arxiv.org/abs/2603.16666), March 2026.

[^reactive]: *Reactive Diffusion Policy: Slow-Fast Visual-Tactile Policy Learning for Contact-Rich Manipulation*. [arXiv:2503.02881](https://arxiv.org/abs/2503.02881), March 2025.
