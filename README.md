# CuKernel Standard Modules — Attack Test

Robustness and fault-injection tests for CuKernel's standard modules.  This
repository is deliberately not an exploit-development project: modules run in
ring 0, so the goal is to prove that malformed containers, corrupt filesystems,
hostile packets, bad syscalls, and failing modules are rejected cleanly or
recovered through Rescue, never silently corrupting the kernel.

## Planned layout

- `harness/` — QEMU runner, serial marker parser, negative assertions, timeouts
- `corpus/` — valid and mutated CuKM/CuMB/CuFS/FAT32/DTB/Snapshot images
- `modules/` — hostile test modules loaded through the test-only policy
- `cases/` — declarative cases with expected PASS/REJECT/RESCUE outcomes

The full suite lands in B6.  B0 only establishes the repository and the
baseline boot matrix hooks.
