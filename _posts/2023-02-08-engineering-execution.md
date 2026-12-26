---
layout: post
title: Software delivery as a system engineering problem
description: Software delivery as a system engineering problem
summary: Treating delivery as a system with metrics, background processes and monitoring, once the problem is bigger than any individual
tags: engineering systems
---

# Why

Engineers are used to abstracting a problem statement into concrete units of functionality, with defined inputs, outputs and failure modes. We do this for the software, and then deliver the software through a process that nobody has designed, where a delay is explained by whoever was closest to it. Delivery can be looked at the same way as the systems that we build. Requirements come in, working software goes out, and there are queues, dependencies and bottlenecks in between. Once it's seen as a system, it can be measured, debugged and improved like one.

# When

This is not for every team. Process has a cost, and it's worth paying only when the problem is of the right shape.

- **Early-stage team: no.** With a handful of people who talk to each other all day, a missed delivery is mostly an individual commitment problem. A conversation solves it faster than a process would.
- **The company is past the existential crisis, and the product has achieved PMF: yes.** Before this, what to build changes every week, and there's no point in optimising how predictably it gets built. After this, there are customers and other teams who plan around the dates.
- **Unreliable timelines: yes.** An occasional miss is normal. When nobody believes the dates any more, including the people who give them, the estimates have stopped carrying information.
- **Systemic failure, rather than individual failures: yes.** If the same kind of delay happens to different people on different projects, replacing or pushing the people is not going to fix it.

# How

## Metrics

Start with a baseline of how the system currently behaves. The [DORA metrics](https://dora.dev/guides/dora-metrics-four-keys/) are a good default for execution, as they're well researched and look at the speed and the stability of delivery together.

Throughput
- Change lead time: time taken from commit to running in production
- Deployment frequency: how often we deploy
- Failed deployment recovery time: time taken to recover from a deployment that fails

Instability
- Change fail rate: share of deployments that need immediate intervention
- Deployment rework rate: share of deployments that are unplanned, and happen because of an incident in production

These cover the part from commit to production. A lot of the delay sits before the first commit, so it's useful to also track the time from when a requirement is picked up to when it reaches the customer, and how far it was from the estimate.

The metrics are useful because of the reinforcing feedback loops between them. Smaller changes are easier to review, so they get deployed faster. They're also easier to debug and roll back, so failures are cheaper. Cheaper failures make the team more confident to deploy often, which keeps the changes small. The same loop runs in the other direction too. Slow deployments lead to bigger batches, which fail more, which leads to more approvals, which makes the deployments slower. The aim is to find out which direction the loop is running in, and to intervene at the point where it can be turned around.

The metrics belong to the system and not to individuals. The moment they're used in performance reviews, people will optimise for the number, and the measurement is lost.

## Background tasks

Processes should run like scheduled jobs, with minimum cognitive resource utilisation. The foreground is for solving customer problems. A good background job has a fixed schedule, a defined input and output, a time limit, and doesn't need anybody to remember to start it. If a ceremony has no output that another step consumes, it can be killed.

### Refinement

**Input:** problem statements. **Output:** estimated units of work.

The estimate is the output, but the value is in the ambiguity which surfaces while arriving at it. If two engineers are far apart on the estimate, they're usually thinking of two different solutions, or one of them knows about a dependency that the other doesn't. Anything that can't be estimated needs to be broken down further, or needs a time-boxed spike first.

### Planning

**Input:** estimated units of work and the available capacity. **Output:** an ordered list of priorities.

This is the scheduler. The order matters more than the list, since something will always get dropped and the team should know beforehand what that would be. Plan below full capacity. As with any queue, the waiting time shoots up as the utilisation gets close to 100%, and one production incident is enough to delay everything else behind it.

### Standup

**Input:** the board. **Output:** blockers, with an owner for each.

This is the health check. Review the work and not the people, by walking through the board starting from what's closest to production. Something which hasn't moved for a few days is the one to talk about. If there are no blockers, it can end in five minutes, or be done async.

### Retrospective

**Input:** estimates against actuals, incidents and defects. **Output:** one or two changes to the process.

Review the missed estimates as feedback to train the team's estimation model over time. For each miss, the question is what was unknown at the time of estimating, and whether it could have been known. A team would find its own patterns here, such as always underestimating third-party integrations or forgetting about data migrations, and these feed into the next refinement. A miss which is treated as a failure will teach people to pad their estimates, and then the model is trained on bad data.

## Monitoring

Once the jobs are running, monitor the execution metrics as one would for a production system. Look at the trend over a few weeks or more, as a single sprint is too noisy to say anything.

- **For steady increase in velocity.** This is velocity as in the throughput metrics above, and not story points, which would inflate on their own. A plateau is fine if the team is delivering what the business needs.
- **For steady decrease in defect rate.** This needs to be read along with velocity. If velocity goes up and the defects go up as well, the team is borrowing from the future.
- **To identify process defects.** When a metric degrades, treat it as an incident in the process, and look for the root cause in the system before looking at people. A longer lead time could be from reviews waiting on one person, a slow pipeline, or requirements that change midway. Fix that one, and watch if the metric recovers.

A process defect gets fixed in the same way as a bug. Reproduce it, find the cause, make the smallest change that fixes it, and check for regressions. Sometimes the fix is to remove a process which was added for a problem that no longer exists.

I've written earlier about what a [self-organising engineering team](https://fluid.anbuu.in/2020/08/14/self-organising-team) could look like. This is the system that runs underneath one. If it works well, the team should hardly notice it.
