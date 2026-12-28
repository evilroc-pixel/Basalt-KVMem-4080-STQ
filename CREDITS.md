# Credits and attribution / 参考项目与归属

本项目是社区非官方分支，保留上游 MIT 许可与版权声明。主要参考和承接关系如下：

| 项目 | 作者/维护者 | 版本或提交 | 许可 | 在本项目中的用途 |
|---|---|---|---|---|
| [Basalt](https://github.com/jesdga95/basalt) | Jesús Gulfo (`jesdga95`) | 原始 Basalt 项目，当前分支基于 Basalt-Ada 的 v0.11.0-ada.1 | MIT | 原始推理引擎、模型适配、服务端与构建体系 |
| [Basalt-Ada](https://github.com/KurrynDev13/Basalt-Ada) | KurrynDev13 | `v0.11.0-ada.1` | MIT | 直接代码基线，面向 Ada `sm_89` 的 fork |
| [Basalt-4090](https://github.com/antoinewakim/Basalt-4090) | antoinewakim | `main-4090-v0.11`，commit `020c38ee` | MIT | 参考并移植 `sm_89` NVFP4 window GEMM 与 streaming prompt attention 等算子 |
| KVMem v3.1 源码包 | 本分支上游材料中记录 | `kvmem_v3_1.patch`，含 64-token 页表、`--kv-pager kvmem`、pinned-RAM far chunks、J+2 prefill DMA 等 | 随 Basalt 派生代码保留 MIT 许可 | 长上下文流式 KV、分页 KV 与远端 KV 内存管理 |

## 明确说明

- `Basalt-Ada` 是 `Basalt` 的 fork；`Basalt-4090` 是经 `Basalt-Ada` 派生的非官方 4090 优化 fork。
- 本项目对上述项目的引用仅用于说明代码来源和技术承接，不表示得到原项目作者或官方背书。
- `LICENSE` 保留原始 `Copyright (c) 2026 Jesús Gulfo`；`THIRD_PARTY_LICENSES` 保留上游第三方许可。
- KVMem v3.1 在当前本机材料中没有记录独立的外部 GitHub 仓库地址，因此未编造链接；如后续确认独立上游仓库，应在这里补充准确地址和提交号。

## 本项目新增/整理的部分

- Muse-Glimmer STQ INT8 W8A8 预填充路径与 `kChunk=3072` 显存规划；
- 16 GB RTX 4080 的低显存视觉预留关闭、视觉缩图重试和显存 guard；
- 基于 KVMem 的长上下文适配和 200K / 400K / 512K / 1M 启动配置；
- 中文文档与分支整理。

> 如果发现遗漏的参考项目或版权归属，请提交 Issue，我们会及时补充和修正。