---
title: "Does Embodied AI Need Remote Teleoperation?"
subtitle: "What a human in the loop buys, and what it costs"
date: 2026-11-27
description: "Remote teleoperation lets a robotics company ship before its policy is ready. Whether it also leads to autonomy is a separate question."
tags: ["Embodied AI", "Teleoperation", "Data Flywheel"]
lang: en
---

A robot is restocking drinks in a convenience store. It handles bottles fine as long as they sit roughly where they sat in training. Then one falls behind a row of cans. The robot hesitates, tries an awkward grasp, and gets stuck.

A store employee could fix this in seconds. So could an operator in another city, driving the robot over the network. The second option is the interesting one, because it seems to pay twice. The shelf gets restocked today, and the company collects one more example of a situation its policy can't handle, which should make the next intervention less likely. A business can start operating long before its model is as reliable as customers will eventually expect.

I find this convincing up to a point. My problem is that it bundles three separate things: a human who can rescue the robot, a pool of operators shared across many sites, and a model that learns from deployment. Only the second one requires the human to be remote. So I want to know how much of the benefit comes from the remote part, and whether the learning part shows up at all.

## Why ship a robot that isn't ready

A lab demo can be reset after a failure. A customer expects the job done, and real jobs are long. Take a task with 50 steps, each of which succeeds 99% of the time. If any single failure ends the episode, the whole task succeeds with probability

\[
0.99^{50} \approx 60.5\%.
\]

Real failures aren't independent and real robots can retry, so this is a cartoon. It still shows why recovery matters more than per-step polish. A robot with a mediocre grasp that notices a bad grip and tries again is useful. A robot that halts on every small error needs a babysitter.

That leaves the company with a chicken-and-egg problem. It needs deployment to find its failures, and the customer won't put up with the failures. One way out is to shrink the task until autonomy is reliable. The other is to keep a person on call while the model improves.

Remote operation is a version of the second. It also gets the hardware into the field early, so actuator wear, sensor placement, and maintenance are tested on real work while the policy is still being trained. The two aren't fully independent, though. Swap the gripper or move a camera and some of the old trajectories stop being usable.

## Corrections are the right kind of data

Imitation learning has a well-known weakness. The policy learns from demonstrations where things go well, then makes a small mistake at run time and lands in a state no demonstration covered. Errors compound from there. DAgger's answer in 2011 was to collect expert labels on the states the learned policy visits. [^dagger]

Human intervention during deployment gives you that as a byproduct. A demonstration of fishing a bottle out from behind the cans, recorded right after the robot pushed it there, may be worth more to the current policy than another thousand clean grasps.

Two recent systems show this working. Sirius has people monitor partially autonomous robots and reweights training samples according to where the humans stepped in. [^sirius] Learning while Deploying (LWD) puts autonomous attempts, failures, and interventions from a whole fleet into one replay buffer and runs reinforcement learning on a shared vision-language-action policy. With 16 dual-arm robots on eight manipulation tasks, the shared policy reached a reported mean success rate of 95%. [^lwd]

So learning from deployment works in a study. A business needs something stronger. If the company adds a hundred robots, are they cheaper to run because of what the first hundred learned?

This is the difference between a data loop and a data flywheel. A loop is collect, retrain, redeploy. A flywheel needs what one robot learns to help the others. If a recovery learned in one store doesn't carry over to a different bottle in the next store, and every new site needs weeks of its own supervision, the company has built a customization pipeline and its costs grow with the fleet.

Progress is also hard to read from the headline number. As the fleet takes on harder work, the intervention rate can rise while the model is improving. The way to tell is to keep re-testing on a fixed set of tasks, add new objects and new sites, and re-run the old tasks so an update doesn't erase skills the robot already had.

## The business is human time

The obvious economic argument is labor arbitrage. The physical work happens in a high-wage city and the operator sits somewhere cheaper. I think the better argument is sharing attention. An operator who drives one robot for a whole shift is doing the same job through a different interface, and the company now pays for a robot on top of the wage. That can make sense for hazardous or hard-to-staff work. For stocking shelves it's hard to see how the numbers work.

They start to work when the robot does the routine part alone and asks for help only occasionally. Say an operator costs \(w\) per hour fully loaded, a robot needs human attention for a fraction \(p\) of its operating time, and a fraction \(u\) of the operator's paid time is available for helping. Then

\[
C_{\mathrm{human}}=\frac{wp}{u},\qquad N=\frac{u}{p},
\]

where \(C_{\mathrm{human}}\) is the human cost per robot-hour and \(N\) is the number of robots one operator can cover. With \(w\) at $15 and \(u\) at 70%:

| Human attention per robot | Human cost per robot-hour | Robots per operator |
|---|---:|---:|
| 20% | $4.29 | 3.5 |
| 5% | $1.07 | 14 |
| 2% | $0.43 | 35 |
| 1% | $0.21 | 70 |

Getting from 20% to 2% turns a $4.29 labor bill per robot-hour into 43 cents. These figures leave out hardware, maintenance, connectivity, and local support, and they are averages. Averages flatter the model in two ways.

First, requests don't arrive evenly. Push a policy update that has trouble with one type of bottle, deliver that bottle to several stores on the same morning, and fourteen robots call for help at once. Some can wait. One may be holding something unstable. Staffing has to cover bursts, and every robot needs a safe thing to do while it waits. Fleet-DAgger treats this allocation of scarce human attention across a fleet as part of the learning problem itself. [^fleet]

Second, an intervention is more than the corrective motion. The operator has to work out what the robot was doing, read the scene, decide what went wrong, and confirm the robot can carry on. That often takes longer than the fix. The number I'd want from any teleoperation company is total human minutes per completed task, monitoring and context switches included. Counting joystick time alone makes a fleet look more scalable than it is.

## Latency has a floor

A common reply to the latency worry is a dedicated network link. It does help, since stable bandwidth and low packet loss matter a lot for video and control. But light in fiber covers about 200,000 km per second, so a 10,000 km route costs roughly 50 ms each way before any video encoding, routing, or human reaction time. A global labor pool and a tight control loop pull against each other.

For driving down an empty aisle, a few hundred milliseconds is fine. For a hand catching a slipping object, the command arrives for a contact state that no longer exists.

The way around this is to split control by timescale. The remote human says what to do: pick this bottle, put it there, that object is the target. The robot's own policy plans the motion, and a local controller handles force, collisions, and anything else that needs fast feedback. Clicking a target is also much quicker for the operator than steering a whole grasp, which helps the attention numbers above. And the robot needs a defined behavior for when the link drops, whether that is stopping, holding its grasp, or running a recovery it has been verified on.

Waymo describes its remote assistance this way. Operators answer the vehicle's requests and give guidance, and the driving system keeps the authority to decide what to do. Waymo's own summary is "advice, not control". [^waymo] Manipulation is harder to divide so cleanly, since an unfamiliar grasp may be beyond what the local policy can do. The direction is the same, though. The more the robot can do on its own, the less the human has to send.

## Privacy may be the harder problem

Latency can be measured and engineered around. Privacy involves other people's interests, and the best technical design may be one the customer won't accept.

A home robot stuck while clearing a table can see children's faces, paperwork, and family photos. A factory robot can see the production line, the inventory, and unreleased products. Encryption protects the stream in transit, but the operator still has to look at the scene to help.

It helps to separate three things a customer might allow: watching a live feed, keeping the recording, and training on it. A household may accept a technician looking at a live feed for a few seconds and insist that nothing is stored. A factory may allow local recording for debugging and forbid any use in a model that also serves its competitors. Where GDPR applies, there are rules on purpose, data minimization, and retention, plus extra requirements for sending data to other countries, which matters if the operators sit abroad. [^gdpr]

This hits hardest for a company valued on its data flywheel. The data it may train on can be far smaller than the data passing through its robots. It can make money serving a customer and learn almost nothing reusable from them.

Telexistence is a good example of choosing the setting carefully. Its TX SCARA robot restocks beverages in the back area of convenience stores, with remote control as the fallback when autonomous restocking fails. In 2022 the company and FamilyMart announced a plan to install it in 300 stores. [^tx-system] [^tx-rollout] The task is repetitive, the objects are predictable, and the space is more controlled than a shop floor, let alone a living room. The announcement doesn't tell us whether the economics or the cross-store learning hold up.

One research direction is to send the operator less: object poses, a semantic map, or video with faces and text masked. The trouble is that interventions happen when the robot's perception has already gone wrong. If it failed to see a transparent bottle, the summary it sends will be missing that bottle too. How much of the scene a remote operator needs is an open question, and I'd like to see raw video, masked video, and reconstructions compared on recovery success, human time, and how much they leak.

## Other ways to get there

Teleoperation isn't the only source of experience, and it isn't the only way to keep a service running.

- **Autonomous trial and error.** QT-Opt learned from more than 580,000 real grasp attempts without human labels and reported 96% success on unseen objects. [^qtopt] This works when failures are cheap and success is easy to detect, which is true of a grasping cell and much less true of a kitchen.
- **Simulation.** OpenAI's dexterous hand learned to reorient objects entirely in simulation, using domain randomization to survive the transfer to hardware. [^dexterity] It suits tasks where contact can be modeled well enough.
- **Labels from the environment.** A mobile manipulator spent two weeks scanning shelves in a library and used the catalog to label what it saw. Fine-tuning a vision-language model on that data raised book identification from 32.0% to 71.8% in that library. [^scanford] The result is about recognition and says little about manipulation, but it shows a deployment can supervise itself when the environment has the right structure.
- **People already on site.** A warehouse worker can free a stuck robot faster than a remote operator can understand the scene, and no video leaves the building. A remote pool wins only when exceptions are rare enough that sharing operators across sites saves money.

These combine. A company can pretrain in simulation, gather autonomous experience on a test fleet, deploy into carefully chosen workplaces, and keep remote intervention for the exceptions that justify its cost.

## What would convince me

The claim to test is that human minutes per task fall as the fleet gains experience, and that putting the human far away is what makes this affordable. I'd want three arms on the same hardware, tasks, and starting model: robots that recover on their own, robots with on-site help, and robots with a shared remote pool. A frozen-policy baseline would show what the learning adds.

Track human minutes and total cost per successful task, with monitoring, operator training, and infrastructure counted. Then, after a few rounds of updates, move the fleet to new objects and new sites. If the need for help drops on familiar tasks, the robots are learning. If it stays low in unfamiliar places, the flywheel is real.

## So is it necessary?

Not strictly. There are other routes, and for some tasks they are cheaper. But for a company that has to sell robots before its policy is ready, on-demand remote help is a sensible way to start. The customer gets a finished job, the hardware gets real use, and the failures that come back are the ones worth learning from.

What I wouldn't do is build the business on the assumption that enough corrections will eventually clear the long tail. That depends on how well the learning generalizes, how thinly human attention can be spread, and how much of the data the company is allowed to reuse. More deployments can surface new weaknesses as fast as they fix old ones.

Back in the convenience store, the first intervention is worth paying for because the shelf gets restocked. It is worth far more if the next robot, in a different store with a different shelf, gets the bottle out without calling anyone. That transfer is what I'd watch for. With it, teleoperation is a bridge to autonomy. Without it, the company is running a remote staffing business with expensive hardware.

## References and version notes

[^dagger]: Ross, Gordon, and Bagnell. *A Reduction of Imitation Learning and Structured Prediction to No-Regret Online Learning*. AISTATS 2011, PMLR 15:627-635. https://proceedings.mlr.press/v15/ross11a.html

[^sirius]: Liu et al. *Robot learning on the job: Human-in-the-loop autonomy and learning during deployment*. The International Journal of Robotics Research, first published online October 23, 2024. DOI: 10.1177/02783649241273901. https://doi.org/10.1177/02783649241273901

[^lwd]: Wang et al. *Learning while Deploying: Fleet-Scale Reinforcement Learning for Generalist Robot Policies*. arXiv:2605.00416, first submitted May 1, 2026. The 95% mean success rate refers to the reported eight-task evaluation on a fleet of 16 dual-arm robots. https://arxiv.org/abs/2605.00416

[^fleet]: Hoque et al. *Fleet-DAgger: Interactive Robot Fleet Learning with Scalable Human Supervision*. Sixth Conference on Robot Learning, PMLR 205:368-380, 2023 proceedings. https://proceedings.mlr.press/v205/hoque23a.html

[^waymo]: Waymo. *Advice, not control: the role of Remote Assistance in Waymo's operations*. February 17, 2026. https://waymo.com/blog/shorts/advice-not-control-the-role-of-remote-assistance/

[^gdpr]: European Union. Regulation (EU) 2016/679, General Data Protection Regulation. See Articles 5 and 6 and Chapter V. https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng/

[^tx-system]: Telexistence. *Telexistence develops a new robot TX SCARA and installs it at FamilyMart METI Store*. November 2, 2021. https://tx-inc.com/en/blog/2021/11/02/11451/

[^tx-rollout]: Telexistence and FamilyMart. Joint announcement of TX SCARA installation in 300 FamilyMart stores, August 10, 2022. https://tx-inc.com/en/blog/2022/08/10/11737/

[^qtopt]: Kalashnikov et al. *QT-Opt: Scalable Deep Reinforcement Learning for Vision-Based Robotic Manipulation*. CoRL 2018. arXiv:1806.10293. https://research.google/pubs/qt-opt-scalable-deep-reinforcement-learning-for-vision-based-robotic-manipulation/

[^dexterity]: Andrychowicz et al. *Learning Dexterous In-Hand Manipulation*. arXiv:1808.00177, August 2018. https://arxiv.org/abs/1808.00177

[^scanford]: Grannen et al. *Robot-Powered Data Flywheels: Deploying Robots in the Wild for Continual Data Collection and Foundation Model Adaptation*. arXiv:2511.19647, first submitted November 24, 2025. The cited improvement concerns book identification in the studied library. https://arxiv.org/abs/2511.19647
