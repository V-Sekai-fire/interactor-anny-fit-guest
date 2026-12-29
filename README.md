# interactor-anny-fit-guest

The ANNY-SOMA-X body fit as a godot-sandbox guest: the phenotype and local-change sliders fitted to a character's segment lengths with the in-guest L-BFGS-B, on the CPU and on RenderingDevice.

## What it is for

`sinew-mocap/solve` holds the host-side fit (`core/lbfgsb/tests/anny_fit`) and its checks: the golden phenotype, the residual, a control, and CPU against SPIR-V. This guest runs the same fit inside Godot, with the solver's vector operations on the GPU (`VecRd`), so the whole fit is one guest job.

## Build and run

The guest builds with the RISC-V sysroot's toolchain file and `contract-runtime-guest` checked out as `2-contract/guest-runtime`
under a workspace root:

```sh
cmake -S guest -B build/rv64 -G Ninja -DCMAKE_TOOLCHAIN_FILE=<riscv64-sysroot>/toolchain.cmake -DWEFT_ROOT=<workspace root>
cmake --build build/rv64 --target anny_fit
```

## Status

The body fit is written (`guest/anny_fit/main.cpp`). No workflow builds the ELF. The plan is in `sinew-mocap/solve` `core/lbfgsb/tests/anny_fit` and the session notes.

## Licence

Apache-2.0 OR MIT, at your option; see LICENSE-APACHE and LICENSE-MIT.
