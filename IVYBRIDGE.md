# VODKA without AVX2 (Ivy Bridge build)

This branch is upstream VODKA (skuza-oss/vodka, v0.7.0) plus one patch: it runs on CPUs
without AVX2 (Ivy Bridge, Sandy Bridge-E and the like).

- `vodka.exe` is built with `target-cpu=ivybridge` instead of `x86-64-v3` (`scripts/build-release.ps1`).
- At load, a static translator (`apps/larp/src/ivy_bridge*.rs`, `crates/larp-loader/src/ud2_traps.rs`)
  rewrites the AVX2, FMA, BMI, LZCNT and MOVBE instructions of the game image and its DLLs.
  A few instructions that cannot be rewritten become UD2 traps that are emulated when hit.
- Nothing else is changed: the GPU requirements are upstream's (an RTX card; see README.md).
  For GTX 10 (Pascal) cards use the branch `pascalvodka-ivybridge`, which is PascalVODKA with the same patch.

Status: built by the release workflow (`.github/workflows/release-ivybridge.yml`) and started on a GTX 1080 +
i7-4930K (no AVX2): the translator ran and the game reached pipeline compilation. Rendering on an RTX card is
not confirmed yet; the GTX 1080 cannot run VODKA's GPU path.

Updating: `git fetch upstream --tags`, merge the new tag, rebuild.
Credits: the translator comes from the unlarp-ivybridge work (allydevs0). Licence GPL-3.0, as upstream.
