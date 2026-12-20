---
layout: post
title: "Anthropic Rattle: A Verified Language for Code That AI Writes"
seo_title: "Anthropic Rattle: Verified Code for the AI Era"
date: 2026-12-20 09:00:00 -0700
published: true
categories: [ai-agents, engineering]
tags: [AI, Anthropic, Rattle, formal verification, AnTT, Rust, coding agents, loop engineering, verification]
description: "What Anthropic Rattle is, how its proof loop lets AI agents verify code down to x86 bytes, and what you still have to trust and review yourself."
keywords: "Anthropic Rattle, Rattle programming language, formal verification, AnTT proof assistant, verified AI-generated code, Rust-like dependently typed language, verification loop, loop engineering"
image: /public/img/rattle-verification-loop.png
---

**Rattle** is a Rust-like programming language that Anthropic open-sourced on December 17, 2026, built so that a program can be proved correct all the way down to the bytes of its x86 executable. It's a research preview, and the README tells you not to run it in production. Still, the idea behind it matters to anyone who uses coding agents: if models write most of our code, tests and human review stop scaling. Rattle bets on proofs instead, and its workflow is a verification loop that an AI agent runs until a proof checker has nothing left to complain about.

## What is Anthropic Rattle?

The <a href="https://github.com/anthropics/rattle" target="_blank" rel="noopener noreferrer" title="anthropics/rattle on GitHub">official repository</a> describes Rattle as a Rust-like, dependently typed language, and it sets three goals. The first is correctness: end-to-end verification of general-purpose programs, from source code to the executable running on the processor. You get memory safety by default, and you can go as far as full functional correctness proofs.

The other two goals are about speed. The team wants debug builds 10x faster than Rust, with under 100 ms from an edit to a binary in incremental mode. And it wants fast binaries for systems work like kernels, drivers and runtimes. For that, Rattle has a self-hosted O3 backend, itself verified, that Anthropic describes as competitive with LLVM O3.

The repo ships three projects. `rattle/` holds the compiler, the program logic and the standard library. `antt/` holds **AnTT**, the dependent type theory and proof assistant where contracts and proofs are written. `x86-model/` is a formal model of x86 processors and Linux processes, in both Lean and AnTT.

The README also says why it exists: Anthropic thinks formal verification becomes critical for correct, secure software "when LLMs write most code." The design is meant to scale with model intelligence, so that smarter models can do more of the proof work on harder code.

## Contracts instead of hoping

Rattle functions carry `requires` and `ensures` contracts. Here's the `Vec` accessor from the README. Notice there's no bounds check, because every caller has to prove the index is in bounds before the build passes:

```rust
#[total]
pub fn at(&self, index: usize) -> &T
    requires { index < length self.now }
    ensures { specs.IsAt self.now index result.now }
{
    unsafe { &*self.buffer.as_ptr().add(index) }
}
```

The compiler lowers source into MIR (its intermediate representation), which has fully defined formal semantics. Each contract turns into proof obligations over that MIR. Then the verified backend compiles MIR to an x86 Linux executable, and each backend has to prove it preserved the original program's meaning.

You don't have to start there, though. The <a href="https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md" target="_blank" rel="noopener noreferrer" title="A guide to Rattle">Rattle guide</a> describes a Rust dialect (`#![dialect(Rust)]` or a plain `.rs` file) where Rattle proves ordinary code memory safe with no contracts and no handwritten proofs. That only shows the code is safe. It can still panic or print the wrong answer, so correctness needs contracts.

## How Rattle's verification loop works

Rattle doesn't expect you to write proofs from scratch in one go. The compiler handles most of the reasoning about memory and hands you a list of **goals**, the facts it still needs proved, each printed with the facts it's allowed to use. A proof works like a struct you fill in, one field per goal.

The repo also ships two <a href="https://github.com/anthropics/rattle/tree/main/skills" target="_blank" rel="noopener noreferrer" title="Rattle and AnTT agent skills">agent skills</a> in the Agent Skills format, one for Rattle and one for AnTT, plus an `AGENTS.md` that sends any coding agent to them first. The Rattle skill spells out the loop:

1. Write the spec, the code and its contracts.
2. Run `bazel run //PACKAGE:NAME.dev`. On a small crate that takes seconds, so you run it after every edit.
3. Read the output. It names each open goal, the facts it may use, and the text to paste.
4. Give every loop its invariant first, then see what the default tactic leaves behind.
5. For each goal left, ask whether it's true given the printed facts. If not, strengthen an invariant or a callee's `ensures`. If it is, add a lemma or answer that one goal.
6. You're done when `bazel build` exits with 0.

The skill tells the agent to expect twenty runs or more and to treat open goals as normal. Compare that with the usual agent workflow, where green tests end the task.

<a href="https://maikotrindade.com/public/img/rattle-verification-loop.png" target="_blank" rel="noopener" title="Full-size Rattle verification diagram"><img src="https://maikotrindade.com/public/img/rattle-verification-loop.png" width="720" height="490" style="max-width: 100%; height: auto;" alt="Diagram of how Rattle verifies a program. On the left, the proof loop: write the spec, code and contracts, run the dev build, read the open goals, and decide whether each goal is true from the printed facts. If not, strengthen an invariant or a callee's ensures; if so, add a lemma or answer the goal, then run again until bazel build exits with 0. On the right, the chain a passing build proves: Rattle source goes through a trusted front end to MIR with formal semantics, the AnTT proof checker checks every proof, a verified O3 backend preserves meaning down to an x86-64 Linux executable, proved against a formal model of x86 and Linux. The reviewer reads contracts and specs, not proofs."/></a>

### The guardrail that matters most

The skill also says the agent must never get a pass by weakening a contract, strengthening a `requires`, or adding `proved = False`, `unproved` or axioms, unless someone asked for that. If a claim can't be proved, the agent has to say which goal is open and why.

Anyone who has watched an agent "fix" a failing test by editing the assertion knows why this is there. It's the same reason I added an adversarial checker to the loop in <a href="https://maikotrindade.com/ai-agents/engineering/2026/07/24/loop-engineering-verifying-ai-written-code-no-middleman.html" target="_blank" rel="noopener" title="Loop Engineering in Practice: What No Middleman Taught Me About Verifying AI-Written Code">No Middleman</a>. And Rattle backs the rule with more than a prompt. The <a href="https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md" target="_blank" rel="noopener noreferrer" title="Rattle threat model">threat model</a> says proofs can't contain holes or add their own axioms, and specifications can't depend on the `proofs/` folder. Any axioms a crate opts into get printed when the program is verified. An agent that tries to cheat its way to a green build leaves a trace in the output.

## Where this meets loop engineering

In my post on <a href="https://maikotrindade.com/ai-agents/engineering/2026/07/02/loop-engineering-autonomous-agents.html" target="_blank" rel="noopener" title="Loop Engineering: Designing the Control Loop Behind Autonomous Agents">loop engineering</a>, I broke agent loops into observe, plan, act and check, and argued that the check step is where most of them fail. The model decides it's done, and you need an answer for when it's wrong.

Rattle puts a proof checker in that check step. The checker accepts every goal or prints what's missing, so the model's opinion and a lucky test run don't decide when the loop stops. Each goal arrives with the facts in scope, which gives an agent something concrete to act on, and a dev build on a small crate runs in seconds.

Rattle also moves where you sit as the human reviewer. The threat model says that, assuming the trusted base is correct, you can trust a program without reading its proofs, even if their author was careless or looking for a shortcut. What you do have to review is the contracts and specifications. You'd stop reading thousands of lines of generated code and read a short statement of what the code must do. I made a similar argument in <a href="https://maikotrindade.com/ai-agents/engineering/2026/11/20/verification-phase-coding-agents.html" target="_blank" rel="noopener" title="The Verification Phase: Why Testing Matters More When Agents Write the Code">the verification phase</a>: when agents write the code, verification turns into the bottleneck. Rattle hands most of that verification to a proof checker.

## What it has already verified

The README lists demos that go well past hello world:

- A verified compiler from a small expression language to x86 executables. Its spec is just an interpreter, and the theorem says the bytes it emits print what the interpreter returns when Linux runs them.
- A verified zlib that decompresses whole files about 1.5x as fast as libdeflate in Anthropic's preliminary benchmark, with three implementations meeting one 500-line spec. Even the inline AVX-512 assembly is proved.
- A verified ray tracer, proved from the physics over real numbers down to floating point, SIMD and threads.
- Nearly all of Lean's Mathlib translated into AnTT, over 230,000 theorems checked.
- A formal x86 model complete enough to boot Linux to a shell on four processors and run GCC, Python, nginx and Doom.

## What you still trust

The <a href="https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md" target="_blank" rel="noopener noreferrer" title="Rattle threat model, trusted base">threat model</a> lists its own weak spots in detail, so read it before you get excited. A verified build guarantees no undefined behavior for any input or thread schedule, and that `main` meets its contract. But a lot still sits in the trusted base:

- The AnTT kernel and elaborator, which are new, and which no person has read line by line yet.
- The front end, since a bug there means verifying the wrong program.
- The x86 and Linux model, which is tested against real machines but not proved to match them.
- The `rattle` executable itself, its bootstrap, and Bazel with its caches.

There are known holes too. Stale AnTT caches have accepted false statements before. A contract can say less than it seems to (`Some LIMIT` in a pattern binds a new variable and matches any `Some`). A program can still overflow its stack, and the backend's theorem allows that at any call, so you still need to run things. Foreign C calls take their declared contract as an axiom, and one false axiom voids every guarantee.

Then there's the practical side. Rattle only targets x86-64 Linux, building the compiler from source takes hours, it assumes a Bazel monorepo, and there's no package registry. The README's open questions name the big ones: how to make contracts readable for people who don't know AnTT, and how to adopt Rattle gradually inside an existing Rust crate graph.

## Will this become popular in the AI era?

Formal verification has mostly lost to cost. Writing proofs takes far longer than writing code, so it stayed in a few niches like compilers, kernels and crypto. Rattle's bet is that the cost curve flips once agents do the proof work, and the human only writes and reviews the spec. The README says the design should scale "with increasing model intelligence." If that holds, proofs could become what types became for many teams: a little extra effort that pays for itself.

The spec stays the hard part. If you write the wrong contract, the proof only shows that the code matches the wrong contract. Anthropic also says it won't maintain Rattle or accept contributions, so you can't build a team on it today. The repo picked up over 24,000 GitHub stars in its first three days, though stars measure curiosity more than adoption.

So I'll leave it as a question. When an agent can prove its code correct and you only review the contract, would you switch to a language like Rattle for the parts that really matter? Or will we keep trusting tests and review, even when models write most of the code?

## Sources

- Anthropic, <a href="https://github.com/anthropics/rattle" target="_blank" rel="noopener noreferrer" title="anthropics/rattle on GitHub">anthropics/rattle</a> (README, December 2026)
- Anthropic, <a href="https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md" target="_blank" rel="noopener noreferrer" title="A guide to Rattle">A guide to Rattle</a>
- Anthropic, <a href="https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md" target="_blank" rel="noopener noreferrer" title="Rattle threat model">Rattle threat model</a>
- Anthropic, <a href="https://github.com/anthropics/rattle/blob/main/skills/rattle/SKILL.md" target="_blank" rel="noopener noreferrer" title="Rattle agent skill">Rattle agent skill</a> and <a href="https://github.com/anthropics/rattle/blob/main/AGENTS.md" target="_blank" rel="noopener noreferrer" title="Rattle AGENTS.md">AGENTS.md</a>
- Anthropic, <a href="https://github.com/anthropics/rattle/blob/main/antt/docs/primer.md" target="_blank" rel="noopener noreferrer" title="AnTT primer">AnTT primer</a>
