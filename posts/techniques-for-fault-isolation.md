---
layout: post
title: Techniques for isolating hardware issues in a fleet
sub_title: How to find bad machines and take them out of production
read_time: 4
date: December 2026
featured_image: https://opeonikute.dev/media/fault-isolation-workflow.png
image-theme: no-image-styling
---

I've been working on several ways to isolate faulty machines in production for close to 4 years as an [SRE](https://en.wikipedia.org/wiki/Site_reliability_engineering). This is not something you have to think about often when you’re running on a cloud platform, but I'm lucky enough to work for a cloud provider in a bare-metal environment. 

On a cloud platform, [AWS will detect faulty hardware and move or retire your instance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-retirement.html), and your likely-containerised cluster just sees the node go away. But when you're the provider, your reliability org is responsible for machine faults.

### A basic isolation workflow

This post is a collection of several techniques for taking bad machines out of production. The rest of the post will focus on detection, but you first need to understand the broader picture -- how fault isolation fits into a machine's lifecycle.

![Fault isolation workflow](/media/fault-isolation-workflow.png)

The basic flow is to detect, isolate, diagnose and repair. To detect faults, you need good observability. You can't detect problems if there's no reliable signal that something is wrong. The detection itself can be done by a daemon that checks relevant signals and takes action if a machine has deviated from a given baseline expectation.

After a fault is detected, the machine has to be isolated or drained to prevent any workload impact. The fault can then be diagnosed to determine what repair actions need to be taken. A machine with a bad disk can have the physical disk replaced, while another that's throttling CPU frequently may have a power problem in the datacenter.

The quality of diagnostics has a direct impact on how quickly machines can be repaired and re-introduced to production. In large organisations, repair teams often have long backlogs of machines to repair. A machine that remains in a repair state for longer than it needs to wastes company resources.

Now the basic flow is covered. Let's talk about some techniques I've learned to detect faults as an SRE.

### Techniques to detect hardware faults in production fleets

#### 1. Abnormal health values

Checks on a machine's CPU, memory, disk metrics or kernel logs are a common way to detect faults. These metrics can be used in alerts sent to a human for review, but this method has a lot of drawbacks. False positives are common as it's difficult to decide on suitable baseline thresholds for each signal. A machine may run hot only because of a customer workload at peak. This doesn't mean the machine itself is faulty. It likely means that the scheduling/traffic balancing needs to be better. When alerts on these values are sent to humans, we often spend years tweaking and reviewing the thresholds as workload patterns shift. The best case here is to have metrics that directly indicate a hardware fault.

![Alert threshold versus a direct fault signal](/media/fault-isolation-alert-threshold.png)

#### 2. Specialised health checks

This is more common with special machine types. For GPUs, NVIDIA has several [GPU health signals that can indicate a critical failure](https://aws.amazon.com/blogs/containers/automatically-recover-from-gpu-failures-with-amazon-ecs-managed-instances/):

| XID | Description |
| --- | --- |
| 48 | Double-bit ECC error |
| 74 | NVLink error |
| 79 | GPU has fallen off the bus |
| 95 | Uncontained memory error |
| 140 | Unrecoverable ECC error |

You'll still need a daemon that can check for any of these failure conditions, but with specialised checks you can be more confident of an actual hardware fault.

#### 3. Evaluate real traffic

This is not often spoken about, but is a powerful way to isolate a faulty machine. What better way to evaluate the health of a machine than checking if it serves workloads well? You can define an [SLO](https://sre.google/sre-book/service-level-objectives/) for the amount of traffic that's allowed to fail on a machine. You then use the given error budget to determine when that machine has to be taken out for diagnostics. An example SLO is that 99% of requests a machine serves must succeed over a rolling 6 hours. This technique may have some false positives, e.g. machines that suffer from some software/release error, but it's a great way to get ahead of issues you can't foresee. 

A bad release can make every machine fail at once, so you'll need guardrails like safety constraints that limit how many machines can be drained at the same time. I've written about how we use such constraints in [improving platform resilience at Cloudflare](https://blog.cloudflare.com/improving-platform-resilience-at-cloudflare/). 

An SLO-based approach also makes your customers happier because what they care about is the success of their requests, not how a fault was isolated.

![An error budget for fault detection](/media/fault-isolation-error-budget.png)

#### 4. Machine learning

Fault detection can also be referred to as outlier detection, a.k.a. anomaly detection. Thankfully, there are several ML-based anomaly detection techniques that come from years of research. ML is a powerful way to do fault detection because even a simple model you train can "learn" what normal looks like and flag any deviation from a baseline. With a supervised technique, you'll record examples of faults and train a model that can recognise those failures. Unsupervised techniques are even more exciting because they can isolate faults through pattern recognition, avoiding the need for labelled examples. 

![Supervised and unsupervised fault detection](/media/fault-isolation-ml-detection.png)

After deploying a model, you'll need a way to evaluate the quality of detection. For supervised models, watch for bias (underfitting) and variance (overfitting). I've also gotten tons of value from measuring precision and recall against repair outcomes, i.e. whether the machines flagged actually had faults.

There are also deep learning techniques with neural networks that offer even more powerful detection. Your choice of ML technique will depend on your requirements, expertise, and manpower.

### The future

I've spent a lot of time in the past year doing ML research for detection and diagnosis, with promising results in production. In another blog post, I'll talk about the ML techniques in greater depth.

Until next time!
