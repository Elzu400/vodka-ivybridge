# VODKA without AVX2 (Ivy Bridge build)

This branch is upstream VODKA (skuza-oss/vodka, v0.7.0) plus one patch: it runs on CPUs
without AVX2 (Ivy Bridge, Sandy Bridge-E and the like).

- `vodka.exe` is built with `target-cpu=ivybridge` instead of `x86-64-v3` (`scripts/build-release.ps1`).
- At load, a static translator (`apps/larp/src/ivy_bridge*.rs`, `crates/larp-loader/src/ud2_traps.rs`)
  rewrites the AVX2, FMA, BMI, LZCNT and MOVBE instructions of the game image and its DLLs.
  A few instructions that cannot be rewritten become UD2 traps that are emulated when hit.
- Nothing else is changed: the GPU requirements are upstream's (an RTX card; see README.md).
  For GTX 10 (Pascal) cards use the branch `pascalvodka-ivybridge`, which is PascalVODKA with the same patch.

Status: builds and starts on a GTX 1080 + i7-4930K through the PascalVODKA branch; this plain branch
has not been compiled or run on an RTX card yet.

Updating: `git fetch upstream --tags`, merge the new tag, rebuild.
Credits: the translator comes from the unlarp-ivybridge work (allydevs0). Licence GPL-3.0, as upstream.
