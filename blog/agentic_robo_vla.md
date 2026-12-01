---
title: What Is a VLA For in Agentic Robotics?
subtitle: "Putting a planner above a policy is an old idea. In 2026 the interface between them became the research question."
date: 2026-09-27
description: "A look at how 2026 work treats the boundary between a reasoning agent and a vision-language-action policy, and at the opposite bet of folding the agent into the policy."
tags: [VLA, Agentic]
lang: en
---

Give a household robot one instruction: clean the kitchen.

A vision-language-action model, or VLA, takes camera images and a sentence and outputs motor commands. The original pitch, with models like π₀, was that one large network could do the whole job. [^pi0] Much of this year's work instead puts something above the policy: a planner with memory, tools, and the ability to check its work and retry. People have started calling this agentic robotics.

That raises an obvious question. If the robot has an agent, what is the VLA for?

The tempting answer is that the VLA is being replaced. I don't think that's what the papers show. The split between a planner and a policy is several years old. What changed in 2026 is that the boundary between the two became something people design, measure, and argue about.

## The split is not new

Cleaning a kitchen takes more than knowing how to pick up a plate. The robot has to remember what it already cleaned, choose what to do next, notice that a grasp failed, and change the plan when a cup isn't where it expected. None of these is a harder version of motor control. They are a different kind of problem, and people have been separating the two for a while:

- **SayCan** (2022) had a language model choose among pretrained skills, scored by how feasible each one looked in the current scene. [^saycan]
- **Hi Robot** (February 2025) put a VLM on top that issues language commands to a low-level VLA. [^hirobot]
- **π₀.₅** (April 2025) uses one model in two steps. It first predicts the next subtask as text, then the actions for it. [^pi05]
- **Gemini Robotics 1.5** (late 2025) pairs an embodied reasoning model that plans and calls tools with a VLA that executes. [^gemini15]

So "agent plus VLA" was already the default design before this year. Three things were added to it.

## Policies became steerable

π₀.₇, released in April 2026, widens what the policy can be told. Besides the task, its prompt can include a subtask instruction, subgoal images showing the desired outcome, episode metadata such as speed and quality, and the control mode. At run time the subtask text comes from a high-level policy and the subgoal images from a lightweight world model. [^pi07]

The paper's example is an air fryer the robot had never used. A person talks the robot through loading a sweet potato, step by step. Those spoken instructions are then used to fine-tune a high-level policy that runs the task with no human involved.

There are two ways to read this. One is that the VLA now has more channels through which an upper layer can say how to do something, and not only what to do. The other is closer to the paper's own emphasis. Detailed context lets the model train on mixed-quality data, including failures and non-robot data, because it can tell the good episodes from the bad. And the high-level policy is the same architecture fine-tuned for a different output, on a model that already has a memory system built in.

So π₀.₇ supports "the VLA is a tool for an agent" and "the agent is another copy of the VLA" about equally well. I come back to that below.

## The interface became the experiment

Several papers this year stopped asking whether to use a hierarchy and started asking what crosses the boundary.

A June study of hierarchical VLA agents puts existing systems into one framework and varies the planner, the controller, the rule for switching between them, and how observations and memory are shown to the planner. Its conclusion is that a well-designed hierarchy beats both a flat VLA and a naive hierarchy. Adding a planner on top is not enough. [^hivla]

**2AM** runs the cleanest experiment on memory. The agent holds all task memory. The action model takes RGB input only and remembers nothing within an episode. The agent sends it a subtask in language plus optional 2D hints for where to grasp, place, or move, and the policy is trained with dropped and noisy hints so it tolerates an imperfect agent. On LIBERO-Mem this reaches 76.3% average completion against 14.8% for the strongest reported baseline. Strict success is still only 11.8%. [^2am] The claim is that memory can live entirely on the agent side, and that a policy's ceiling depends partly on how precisely the agent can steer it.

**VLAs-as-Tools** adds a return channel. A VLM agent picks among specialized VLA tools, and each tool reports its progress during execution, so the agent replans when something happens and doesn't need to poll. On three real Franka tasks success rises from 16.7% to 58.3% with matched data and compute. [^vlatools]

**RoboHarness** widens the set of things the agent can call to VLAs, world-action models, RL policies, and task-and-motion planners, and concentrates on the handoff between them, where the next policy starts from a state it never saw in training. [^roboharness]

**τ₀-VLA** adds deliberation. Its high-level policy can search over alternative subtasks with a world model before committing, and the paper reports that more test-time computation improves next-subtask accuracy and closed-loop success. [^tau0]

Taken together, these define a vocabulary for the boundary. Going down: language, a visual goal, spatial hints, a strategy. Coming back up: progress and failure. The open variable is how much has to cross for the lower policy to do what the upper one meant.

## The opposite bet

Other groups are moving the agent into the policy.

**ART** fine-tunes a VLA to call tool modules itself, for low-level vision, affordances, and embodiment support. There is no separate agent above it. [^art]

**G0.5** goes further. A single autoregressive transformer emits reasoning tokens (task decomposition, object grounding, action hints) and action tokens in one stream, with a visual memory module inside the model. On real-world fine-tuning it reports 76.7% against 53.3% for π₀.₅. [^g05]

G0.5 and 2AM disagree directly about where memory belongs, and both report large gains. They use different benchmarks, so neither result says anything about the other.

## So what is the VLA for?

It depends on which bet wins.

Under the modular bet, the VLA is the part that turns a bounded intent into contact-rich motion. A good one is steerable, follows hints precisely, works across robots, and reports back when it is stuck. This is a narrower job than "the whole robot brain" and an easier one to evaluate.

Under the unified bet, there is no separate thing to call a VLA. Reasoning and action share weights, and the interface is a stream of tokens inside one model.

I don't think the evidence picks a side yet. None of the papers above compares the two designs on the same tasks with the same data. Three results would change my mind in one direction or the other:

- a head-to-head on a memory-heavy benchmark such as LIBERO-Mem
- how steerable policies behave when the agent's hints are wrong, which 2AM trains for but which deserves its own stress test
- whether unified models keep their advantage as tasks get longer

What I'm fairly sure of is that "will agents replace VLAs" is the wrong question. Even a fully unified model still has to produce motor commands. The useful question is what the contract between reasoning and acting should contain: what goes down, what comes back up, and who remembers.

## References and version notes

[^pi0]: Physical Intelligence, *π₀: Our First Generalist Policy*. October 31, 2024. <https://www.pi.website/blog/pi0>

[^saycan]: Ahn et al. *Do As I Can, Not As I Say: Grounding Language in Robotic Affordances*. [arXiv:2204.01691](https://arxiv.org/abs/2204.01691), April 2022.

[^hirobot]: *Hi Robot: Open-Ended Instruction Following with Hierarchical Vision-Language-Action Models*. [arXiv:2502.19417](https://arxiv.org/abs/2502.19417), February 2025.

[^pi05]: *π₀.₅: a Vision-Language-Action Model with Open-World Generalization*. [arXiv:2504.16054](https://arxiv.org/abs/2504.16054), April 2025.

[^gemini15]: *Gemini Robotics 1.5: Pushing the Frontier of Generalist Robots with Advanced Embodied Reasoning, Thinking, and Motion Transfer*. [arXiv:2510.03342](https://arxiv.org/abs/2510.03342), October 2025.

[^pi07]: Physical Intelligence, *π₀.₇: a Steerable Generalist Robotic Foundation Model with Emergent Capabilities*. [arXiv:2604.15483](https://arxiv.org/abs/2604.15483), April 16, 2026.

[^hivla]: *What Matters in Orchestrating Robot Policies: A Systematic Study of Hierarchical VLA Agents*. [arXiv:2606.10267](https://arxiv.org/abs/2606.10267), June 2026.

[^2am]: *2AM: Grounding Agent-Side Memory as Guidance for Steerable Action Models in Long-Horizon Manipulation*. [arXiv:2609.11308](https://arxiv.org/abs/2609.11308), September 2026.

[^vlatools]: *Towards Long-horizon Embodied Agents with Tool-Aligned Vision-Language-Action Models*. [arXiv:2605.13119](https://arxiv.org/abs/2605.13119), May 2026.

[^roboharness]: *RoboHarness: Memory-Driven Orchestration of Heterogeneous Robot Policies for Long-Horizon Planning*. [arXiv:2607.18060](https://arxiv.org/abs/2607.18060), July 2026.

[^tau0]: *τ₀-VLA: a Hierarchical Robot Foundation Model with World-Model-Guided Test-Time Computation*. [arXiv:2608.16885](https://arxiv.org/abs/2608.16885), August 2026. <https://tau0-vla.github.io/>

[^art]: *Evolve Vision-Language-Action Model into an Agent with On-the-fly Tool-use*. [arXiv:2608.14047](https://arxiv.org/abs/2608.14047), August 2026.

[^g05]: *G0.5: One Autoregressive Stream for Robot Reasoning and Action*. [arXiv:2608.11739](https://arxiv.org/abs/2608.11739), August 2026.
