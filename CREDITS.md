# Credits and attribution / 参考项目与归属

本项目是社区非官方分支。不同来源的代码分别保留其原有许可与版权声明：

| 项目 | 源地址 | 作者/维护者 | 版本或提交 | 许可 | 在本项目中的用途 |
|---|---|---|---|---|---|
| [Basalt](https://github.com/jesdga95/basalt) | https://github.com/jesdga95/basalt | Jesús Gulfo (`jesdga95`) | 原始 Basalt 项目；本分支基线为 Basalt-Ada v0.11.0-ada.1 | MIT | 原始推理引擎、模型适配、服务端与构建体系 |
| [Basalt-Ada](https://github.com/KurrynDev13/Basalt-Ada) | https://github.com/KurrynDev13/Basalt-Ada | KurrynDev13 | `v0.11.0-ada.1` | MIT | 直接代码基线，面向 Ada `sm_89` 的 fork |
| [Basalt-4090](https://github.com/antoinewakim/Basalt-4090) | https://github.com/antoinewakim/Basalt-4090 | antoinewakim | `main-4090-v0.11`，commit `020c38ee` | MIT | 参考并移植 `sm_89` NVFP4 window GEMM 与 streaming prompt attention 等算子 |
| [KVMem](https://github.com/kvmem/kvmem) | https://github.com/kvmem/kvmem | KVMem 项目 | 上游主仓库 `kvmem/kvmem`；本分支使用面向 Basalt 稠密分支整理的 KVMem v3.1 适配补丁包 | Apache-2.0（上游）；Basalt 适配部分随 Basalt 保留 MIT | KV 虚拟化与超长上下文方案来源；本分支实现 64-token 页表、`--kv-pager kvmem`、pinned-RAM far chunks、J+2 prefill DMA 等 |

## 明确说明

- `Basalt-Ada` 是 `Basalt` 的 fork；`Basalt-4090` 是经 `Basalt-Ada` 派生的非官方 4090 优化 fork。
- [KVMem](https://github.com/kvmem/kvmem) 上游项目采用 **Apache License 2.0**，其许可全文保存在 [LICENSES/Apache-2.0.txt](LICENSES/Apache-2.0.txt)。本分支中针对 Basalt/Muse-Glimmer 的 KVMem v3.1 适配代码是在本地整理的补丁；如其中包含改编自上游 KVMem 的代码，按 Apache-2.0 保留署名与许可。
- 本项目对上述项目的引用仅用于说明代码来源和技术承接，不表示得到原项目作者或官方背书。
- `LICENSE` 保留原始 `Copyright (c) 2026 Jesús Gulfo`；`THIRD_PARTY_LICENSES` 保留上游第三方许可。
- 如发现遗漏的参考项目或版权归属，请提交 Issue，我们会及时补充和修正。

## 本项目新增/整理的部分

- Muse-Glimmer STQ INT8 W8A8 预填充路径与 `kChunk=3072` 显存规划；
- 16 GB RTX 4080 的低显存视觉预留关闭、视觉缩图重试和显存 guard；
- 基于 KVMem 的长上下文适配和 200K / 400K / 512K / 1M 启动配置；
- 中文文档与分支整理。