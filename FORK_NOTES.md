# Basalt-KVMem-4080-STQ fork notes

This repository is an **unofficial fork** of [Basalt-Ada](https://github.com/KurrynDev13/Basalt-Ada), which is itself a fork of [Basalt](https://github.com/jesdga95/basalt). It also references the `sm_89` operator work in [Basalt-4090](https://github.com/antoinewakim/Basalt-4090) (`main-4090-v0.11`, commit `020c38ee`). It keeps the upstream MIT license and attribution and references [KVMem](https://github.com/kvmem/kvmem) (Apache-2.0); see [CREDITS.md](CREDITS.md).

## Focus

- Target: NVIDIA Ada Lovelace `sm_89`, especially 16 GB RTX 4080, Linux and Windows x64.
- Model: Muse-Glimmer 1.5 30B STQ 3.0 / 3.5 (standard and unbound), with `--kv int8`.
- Goal: make 200K–1M context variants load on 16 GB cards while keeping usable prefill/decode speed and image input fallback.

## Main additions over Basalt-Ada / Basalt-4090

- **STQ INT8 W8A8 prompt path** for Muse-Glimmer (`stq_prompt_in_i8_kernel`, `stq_weights_to_i8_kernel`, `swiglu_strip_i8`, Ada `i8_gemm_ada.cuh` rewrite). Run with `BASALT_STQ_PROMPT=i8`; `BASALT_STQ_MAPPED=light` can reduce VRAM pressure.
- **Ada `sm_89` operators** ported from [Basalt-4090](https://github.com/antoinewakim/Basalt-4090) (`main-4090-v0.11`, commit `020c38ee`): NVFP4 window GEMM and streaming prompt-attention kernels; see [CREDITS.md](CREDITS.md).
- **KVMem v3.1 paged/streaming KV changes** (a core focus of this fork, adapted from the [KVMem](https://github.com/kvmem/kvmem) project, Apache-2.0): 64-token page table, far KV budget, pinned-RAM far chunks, J+2 prefill DMA, and prompt strip streaming attention.
- **16 GB VRAM planning**:
  - `kChunk=3072` and `kPromptStripCells=24576` to cut prompt-path temporary VRAM;
  - reduced planning cushion (32 MiB);
  - vision reserved VRAM disabled by default and borrowed from the prompt path buffer;
  - optional `BASALT_VISION_RESERVE_MIB` to re-enable a fixed vision reserve;
  - optional `BASALT_VRAM_GUARD_MIB` / `BASALT_VRAM_GUARD_KEEP_MIB` to occupy leftover VRAM after model load and keep a safety margin;
  - vision encoder shrink-and-retry when available VRAM is low, with an optional fixed cache directory via `BASALT_VISION_DIR`.

## Notes

- These changes are tuned for the 16 GB RTX 4080 and are not claimed to be optimal for every GPU.
- The VRAM guard, fixed vision reserve switch, and `BASALT_STQ_*` environment switches are local tuning knobs; a clean upstream PR should turn them into documented CLI/config flags (or remove them) and add parity/quality/ABBA evidence.
- No model weights, binaries, build directories, logs, or personal launch scripts are included in this repository.

## License

MIT. See [LICENSE](LICENSE) and [THIRD_PARTY_LICENSES](THIRD_PARTY_LICENSES). Upstream copyright and attribution are retained.