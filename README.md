[![Raza Alaqaband — Engineering Journal. An exploded view of a processor with a vermilion die.](./banner.png)](https://razaalaqaband.com)

Hey, I'm Raza. I'm a CS student at UMass Amherst interested in operating systems, GPU computing, distributed systems and ML infrastructure.

I got into AI when making an API call to an LLM was enough to impress me. Then I started wondering what actually happened between sending a request and getting the first token back. That led me to parallel programming, CUDA and eventually implementing a transformer from scratch.

Somewhere along the way, I also started writing an operating system.

[Website](https://razaalaqaband.com) · [Engineering notes](https://razaalaqaband.com/notes) · [LinkedIn](https://linkedin.com/in/razaalaqaband) · [X](https://x.com/Razaalq)

## Hackathon wins

**[DataVault](https://github.com/P-Bhanu-Sohan/DataVault) · Best Use of Vultr · HackUMass XIII**  
We built a way to ask questions about sensitive records without sending raw personal information to a language model.

**[PennyWise](https://github.com/GeekyMS/PennyWise-Hackher413) · Best Beginner Hack · Hack(H)er413**  
We built a budgeting app for students in Django. Textbooks got their own section.

## Experience

**Incoming Software Engineering Intern · Dassault Systèmes SOLIDWORKS**  
January – April 2027

**AI / Software Engineering Intern · Commonwealth of Massachusetts**  
Summer 2026

I helped build a search platform for approximately 100,000 ecological restoration photos. I worked on the event-driven AWS infrastructure, automated image tagging, authentication, search costs and frontend data fetching.

During acceptance testing, staff went from spending about twelve minutes finding a photo to under two.

[How we built it](https://razaalaqaband.com/work/commonwealth)

## Research

**ARCH Lab · UMass Amherst**

I work on GPU acceleration for encrypted databases. I'm interested in how encryption changes the cost of otherwise familiar database operations, and what that means for the algorithms and hardware we use to execute them.

**ML4Ed Lab · UMass Amherst**

I work on evaluating LLM-generated scientific writing, particularly citation grounding, factual consistency and how models use the papers they're given.

One surprisingly difficult part of this work has been reliably extracting related work sections from academic PDFs. I've been experimenting with that in [Project Scribe](https://github.com/GeekyMS/Project-Scribe).

## What I'm building

### [MiniOS](https://github.com/GeekyMS/MiniOS) · Rust

This started as an honors project for my computer systems class. I wanted to implement a few scheduling algorithms and compare how they handled different workloads.

I may have gotten a little carried away.

The same scheduler now runs inside a bare-metal kernel that boots on AArch64 and x86-64 in QEMU. It has virtual memory, preemptive scheduling, isolated userspace programs, capability-based permissions, a userspace filesystem, a shell and its own UEFI bootloader.

One of the rules I've set for myself is that every security mechanism needs a test that actively tries to break it.

I document my design decisions, failed experiments and the occasional bug that takes considerably longer to find than to fix.

[Architecture](https://github.com/GeekyMS/MiniOS/blob/main/ARCHITECTURE.md) · [Design decisions](https://github.com/GeekyMS/MiniOS/blob/main/DECISIONS.md) · [Experiments](https://github.com/GeekyMS/MiniOS/blob/main/EXPERIMENTS.md) · [Roadmap](https://github.com/GeekyMS/MiniOS/blob/main/PLAN.md)

### [A transformer from scratch](https://github.com/GeekyMS/PersonalTransformer) · NumPy, C++, CUDA

I've been implementing the same 4.8M parameter, decoder-only transformer across progressively lower-level environments.

I started with NumPy, derived the backward passes by hand and checked every gradient against PyTorch. For the C++ implementation, I wrote my own tensor representation, arena allocator and tape-based autograd engine.

Both implementations now train on Tiny Shakespeare.

| Implementation | 5,000 training updates |
|---|---:|
| NumPy + OpenBLAS (FP64) | 18h 00m |
| C++ + OpenBLAS (FP32) | 10h 46m |

That's about seven hours saved. The precision changed too, so I can't give C++ all the credit.

CUDA is next. Eventually, I'd like to understand attention well enough to derive the ideas behind FlashAttention myself.

[Training comparison](https://razaalaqaband.com/notes/numpy-vs-cpp-5000-updates) · [Loss curve](https://github.com/GeekyMS/PersonalTransformer/blob/main/bench/run1/loss_curve.png)

### [CUDA & performance engineering](https://github.com/GeekyMS/CUDA-learning) · C++, CUDA

A collection of experiments in memory locality, parallel algorithms and GPU programming. I usually start with a straightforward CPU implementation, benchmark it, and work through the optimizations individually.

| Experiment | Result |
|---|---:|
| CPU matrix multiplication, cache blocking | 2.21 → 6.26 GFLOP/s |
| Naive CUDA matrix multiplication | 429 GFLOP/s |
| Separable image convolution | 16.3× speedup |
| Parallel CPU prefix scan, 100M elements | 3.7× slower |

That last one is probably my favorite. I kept increasing the input size expecting the parallel implementation to eventually win. It didn't.

Turns out creating and joining threads at every level of a reduction tree gets expensive pretty quickly.

[Why my parallel scan was slower](https://razaalaqaband.com/notes/parallel-scan-slower)

## Things I've been writing about

I keep an engineering journal where I write about what I'm learning as I build things.

- [How MiniOS decides what a program is allowed to access](https://razaalaqaband.com/notes/minios-tickets)
- [Comparing NumPy and C++ over 5,000 training updates](https://razaalaqaband.com/notes/numpy-vs-cpp-5000-updates)
- [Why my parallel prefix scan was slower](https://razaalaqaband.com/notes/parallel-scan-slower)
- [Extracting related work from inconsistently formatted PDFs](https://razaalaqaband.com/notes/related-work-extraction)

[More notes →](https://razaalaqaband.com/notes)

## Outside of work

I follow Formula 1, lift, occasionally convince myself I have time for another game of Civilization, and spend an unreasonable amount of time configuring my terminal.

My best 3×3 solve is **11.32 seconds**, using CFOP on a MoYu WeiLong WR M MagLev.

[Think you can beat it?](https://razaalaqaband.com/outside)
