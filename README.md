# HybridCPU-v2 + SingNextOS — Community Help Wanted🤔

I am looking for developers, researchers, hardware engineers, and systems people who would like to help move **HybridCPU-v2** and **SingNextOS** from a fairly detailed research architecture toward stronger compiler, emulator, hardware, tooling, and integration implementations.

* **HybridCPU-v2:** https://github.com/yuriyyak23/HybridCPU-v2
* **SingNextOS:** https://github.com/yuriyyak23/SingNextOS
* **Base HybridCPU research paper:** https://zenodo.org/records/20137443

## The idea

I believe the main architectural directions and most of the software/hardware platform specifications are now outlined well enough to start a broader implementation phase.

**HybridCPU-v2** is a research instruction-set emulator/runtime built around a fixed 8-slot VLIW carrier, 4-way SMT, heterogeneous typed lanes, runtime-owned legality, replay/evidence mechanisms, explicit retire/publication boundaries, stream/vector and MatrixTile execution, accelerator contours, and a versioned compiler/runtime contract.

**SingNextOS** is the OS/runtime side of the co-design: a capability-native, ownership-oriented managed operating-system research platform in C#/.NET. It explores typed services, managed isolation, explicit memory ownership, resource accounting, provider-neutral heterogeneous execution, virtualization, DMA/accelerators, SecureCompute, and CXL/fabric integration.

The two projects intentionally meet at a narrow boundary:

> SingNextOS owns semantic authority, ownership, resource truth, publication, and reclaim.
> HybridCPU owns execution legality and architectural retire.
> Compilers and schedulers may describe intent and policy, but must not silently become runtime authority.

## Why I think this is practical now

One of the motivations behind SingNextOS is that a modern .NET compiler toolchain gives us mechanisms that did not exist, or were far less mature, in earlier Managed OS experiments.

Roslyn analyzers, source generators, compiler profiles, deterministic builds, static admission passes, NativeAOT/JIT tooling, and generated typed protocols make it possible to explore many long-standing Managed OS ideas **without forking C# or inventing a new language**.

That does not eliminate the need for runtime checks. The compiler can prove or reject useful structural properties, generate protocol/sentry code, and transport typed metadata, while runtime legality and authority remain explicit and fail-closed.

This compiler/runtime boundary is one of the areas where I would especially value help from experienced compiler developers.

---
# Help wanted

Contributions to **HybridCPU-v2** and **SingNextOS** are welcome. The main areas are:

## 1. Compiler / .NET / Roslyn — highest priority

- Improve Roslyn analyzers, source generators, and diagnostics for kernel, SIP, capabilities, memory ownership, and security.
- Develop HybridCPU VLIW lowering, scheduling, and compiler/runtime conformance tests.
- Explore JIT/NativeAOT integration, compilation profiles, and heterogeneous execution (VectorStream, MatrixTile, DSC, accelerators).
- Use runtime telemetry to guide optimization without treating it as an authority source.

**Core rule:** Compiler metadata must never override runtime legality.

## 2. FPGA / SpinalHDL

Help translate the HybridCPU ISE architectural model into **SpinalHDL**, using the ISE as the executable reference.

Priorities include:
- C# ↔ HDL co-simulation and differential testing;
- VLIW decoding, typed lanes, scheduling, and register/commit logic;
- gradual support for Stream/Vector, MatrixTile, DMA, and accelerators.

Experience with SpinalHDL, Verilog, Verilator, FPGA, or formal verification is especially welcome.

## 3. GUI debugger / architecture explorer

Develop an interactive debugger and monitor (existing WinForms foundations are available) for:

- VLIW bundles, lanes, scheduling, and pipeline state;
- register allocation, retire, replay, and legality decisions;
- Stream/MatrixTile/DSC and accelerator activity;
- capabilities, memory ownership, resources, and SIP;
- QEMU/CXL and virtualization diagnostics.

The goal is a shared visualization tool for the ISE, tests, QEMU, and future FPGA implementations.

## 4. QEMU / virtualization / CXL

Extend the existing QEMU/CXL research environment with:

- PCIe/CXL, MMIO, IRQ, DMA, and IOMMU experiments;
- device/provider models and memory visibility tests;
- fault injection, recovery, and lifecycle validation;
- integration tests and trace visualization.

QEMU is an execution/test environment, **not a source of OS authority**. Emulated coherence does not imply ownership or publication.

## 5. Verification / testing / documentation

Contributions include:
- compiler/runtime and ISE/HDL differential tests;
- fuzzing, concurrency, rollback, and security tests;
- formal invariants and reproducible benchmarks;
- documentation, examples, and architecture diagrams.

Small, independently verifiable contributions are especially valuable.

---

# Good first contributions

A focused Roslyn rule, improved diagnostic, ISE trace viewer, WinForms timeline, SpinalHDL test lane, QEMU device test, or a documented reproducible test case makes a useful first PR.

You do **not** need to understand the entire architecture to contribute.

---

# Contribution principles

- **Executable code and tests take precedence over documentation.**
- **Authority stays with its designated owner.**
- Compiler metadata, telemetry, and provider evidence are not authority.
- Completion is not publication; mapping or CXL coherence is not ownership.
- Unsupported operations must fail safely.
- New architectural claims need reproducible evidence.
- Prefer focused, reviewable changes.

For architecture-changing PRs, explain the affected invariant, authority owner, transition point, failure behavior, and supporting tests.

---

# Getting started

- **HybridCPU-v2:** https://github.com/yuriyyak23/HybridCPU-v2
- **SingNextOS:** https://github.com/yuriyyak23/SingNextOS

Start with each repository's README, architecture documentation, tests, and current build instructions.

Use the repository's `global.json` and build scripts rather than assuming a particular SDK version.

**Want to help?** Open an Issue, join GitHub Discussions, submit a PR, review code, or contribute FPGA/CI resources.

Collaboration across **compiler ↔ runtime, OS ↔ hardware, emulator ↔ FPGA, and architecture ↔ verification** is particularly welcome.
---

# Sponsorship

Code contributions are not the only useful form of support.

If you would like to support development financially:

**PayPal:** https://paypal.me/YAKGitHub

Tooling support is also welcome, especially:

* OpenAI API / Codex development credits or equivalent AI-assisted development budget;
* CI compute;
* FPGA boards or remote FPGA access;
* synthesis/simulation tooling;
* test hardware;
* cloud build/test capacity.

For security, please do **not** share personal account passwords or private credentials. Sponsored credits, organization/project access, vouchers, hardware access, or other properly scoped project resources are preferable.

---

# Current status

These are research projects, not production-ready general-purpose CPU/OS products.

The architecture is deliberately being developed with explicit implementation/evidence boundaries. Some contours are executable today, some are model/helper-level, and others are future-gated. Contributions that make one boundary more executable, testable, reproducible, or understandable are valuable.

I think the software and hardware direction is now sufficiently defined that a wider community can help turn the current architecture into stronger implementations.

If any part of this intersects with your interests, **please join the discussion, open an issue, or send a pull request. Even a narrow contribution is useful.**

Thank you.
yuriyyak@gmail.com
<!--
**yuriyyak23/yuriyyak23** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
