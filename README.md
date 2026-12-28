# Basalt-KVMem-4080-STQ

面向 **16 GB Ada 显卡（RTX 4080 / `sm_89`）** 的 Basalt 非官方分支，重点优化 **KVMem 长上下文流式 KV** 和 **Muse-Glimmer 1.5 30B STQ 的 INT8 预填充**。

> 基于 [Basalt-Ada](https://github.com/KurrynDev13/Basalt-Ada) v0.11.0-ada.1 与 [Basalt](https://github.com/jesdga95/basalt)，移植了 [Basalt-4090](https://github.com/antoinewakim/Basalt-4090) 的 `sm_89` 算子，并参考 KVMem 项目 [kvmem/kvmem](https://github.com/kvmem/kvmem)（Apache-2.0）实现 Basalt 稠密分支的 KVMem 适配。
> 本项目为社区实验性分支，不代表 Basalt、Basalt-Ada、Basalt-4090 官方。MIT 许可。

## 核心目标

- 在 RTX 4080 16 GB 上运行 **Muse-Glimmer 1.5 30B STQ 3.0 / 3.5 / 3.5 Unbound**；
- 支持 200K / 400K / 512K / 1M 上下文启动，降低长上下文显存占用；
- 通过 KVMem 把远端 KV 放入 pinned RAM，减少显存压力；
- 通过 STQ INT8 W8A8 路径提升预填充速度；
- 低显存读图时自动缩图重试，尽量不崩引擎。

## 主要特性

### 1. KVMem 流式 KV 与长上下文

- `--kv-pager kvmem` 分页 KV；
- `--kv-resident` / `--kv-far-budget` 控制显存近区与远端 KV 预算；
- 64-token 物理页表、Sink/Recent 保护、冷页下沉和热页晋升；
- 远端 KV 按需锁页到 pinned host memory；
- Prefill 阶段跨全局层预取；
- 多 strip 流式 prompt attention，适合长上下文预填充。

### 2. STQ INT8 W8A8 预填充

- `BASALT_STQ_PROMPT=i8` 启用 STQ INT8 W8A8 tensor core prompt 路径；
- 新增 STQ INT8 预填充内核与权重转换路径；
- `kChunk=3072`，与 prompt strip 缓冲对齐；
- 3-stage `cp.async` 流水与 gate/up 双流转换；
- `BASALT_STQ_MAPPED=light` 可降低权重的显存占用。

### 3. 16 GB 低显存规划

- `kPromptStripCells=24576`，降低 PromptPath 暂存；
- 规划安全垫降至 32 MiB；
- 视觉专用显存预留默认关闭，改为借用 PromptPath 可借缓冲；
- `BASALT_VISION_RESERVE_MIB` 可手动恢复固定视觉预留；
- 视觉编码显存不足时自动缩图并重试；
- `BASALT_VISION_DIR` 指定视觉缓存目录；
- `BASALT_VRAM_GUARD_MIB` / `BASALT_VRAM_GUARD_KEEP_MIB` 在模型加载后占用多余显存，保留安全缓冲，让后打开的其他程序更多使用共享内存。

### 4. `sm_89` 算子

- NVFP4 window GEMM；
- streaming prompt attention；
- 参考并移植自 Basalt-4090 的 Ada 算子。

## 实测性能

测试环境：RTX 4080 16 GB，Windows，Muse-Glimmer 1.5 30B STQ，`light` 映射、`prompt=i8`、`spec=16`、`--kv int8`、`--vision dynamic`、`--reasoning-effort max`、`kvmem` 近 4K / 远 4K、`guard=160 / keep=256`。

测试条件：约 5989 tokens 提示填充 + 要求输出约 200 字“秋日的清晨”散文，`max_tokens=384`。所有档位均成功加载，未出现低于 256 MiB 的显存警告，输出正常。

| 档位 | 上下文 | 填充速度 | 输出速度 |
|---|---:|---:|---:|
| 3.0 200K | 204,800 | 约 3068 tok/s | 约 79.5 tok/s |
| 3.0 400K | 409,600 | 约 3062 tok/s | 约 77.0 tok/s |
| 3.0 512K | 524,288 | 约 3073 tok/s | 约 77.7 tok/s |
| 3.0 1M | 1,048,576 | 约 3053 tok/s | 约 75.7 tok/s |
| 3.5 破限 Unbound 200K | 204,800 | 约 3030 tok/s | 约 75.4 tok/s |
| 3.5 破限 Unbound 400K | 409,600 | 约 3027 tok/s | 约 77.4 tok/s |
| 3.5 标准 200K | 204,800 | 约 2984 tok/s | 约 75.4 tok/s |
| 3.5 标准 400K | 409,600 | 约 2996 tok/s | 约 79.2 tok/s |

> 注意：以上是约 6K 短提示测试结果，不代表 1M 满上下文长文本的预填充速度。不同驱动、后台程序和功耗设置会导致波动。

## 运行示例

模型权重不包含在本仓库中，请先自行准备 Muse-Glimmer 1.5 30B STQ `.basalt` 文件。

```powershell
$env:BASALT_STQ_MAPPED = "light"
$env:BASALT_STQ_PROMPT  = "i8"
$env:BASALT_VISION_DIR   = "D:\basalt\vision-cache"
$env:BASALT_VRAM_GUARD_MIB = "160"
$env:BASALT_VRAM_GUARD_KEEP_MIB = "256"
Remove-Item Env:BASALT_VISION_RESERVE_MIB -ErrorAction SilentlyContinue

.\bin\basalt.exe serve .\Muse-Glimmer-1.5-30B-STQ-3.50bpw-Attn4.00.basalt `
  --max-context 409600 `
  --spec 16 `
  --vram-reserve-mib 0 `
  --kv int8 `
  --vision dynamic `
  --fit-max-tokens `
  --reasoning-effort max `
  --prompt-cache 8 `
  --conversation-cache-mib 512 `
  --conversation-cache-page-lock off `
  --conversation-cache-slots 4 `
  --conversation-cache-disk-mib 0 `
  --conversation-cache-disk-queue-mib 4096 `
  --conversation-cache-dir .\conv-cache `
  --stall-seconds 300 `
  --kv-pager kvmem `
  --kv-resident 4096 `
  --kv-far-budget 4096 `
  --port 8088
```

启动后可访问 `http://127.0.0.1:8088/v1`（兼容 OpenAI API）。

## 构建

要求：Windows 10/11 x64 或 Linux x64、NVIDIA Ada `sm_89`、CUDA 13、Visual Studio 2022（Windows）或 GCC 13+（Linux）、CMake 3.30+。

```powershell
cmake -S . -B build-sm89 -G Ninja `
  -DCMAKE_BUILD_TYPE=Release `
  -DCMAKE_CUDA_ARCHITECTURES=89 `
  -DBASALT_MODELS=museglimmer
cmake --build build-sm89 -j 6
```

## 说明与限制

- 本分支主要针对 RTX 4080 16 GB 调优，不保证在其他显卡、其他模型上达到同样效果；
- `BASALT_STQ_*`、`BASALT_VISION_*`、`BASALT_VRAM_GUARD_*` 属于本机调优开关，后续如合并到上游，需要改成正式 CLI/配置项并补充测试；
- 不包含模型权重、编译产物、日志和 Windows 启动脚本；
- 更详细改动记录见 [FORK_NOTES.md](FORK_NOTES.md)；英文原说明保留在 [README_EN.md](README_EN.md)（可选）。

## 致谢与许可

本项目基于并感谢以下项目（均为 MIT 许可）：

- [Basalt](https://github.com/jesdga95/basalt)（Jesús Gulfo / `jesdga95`）— 原始推理引擎项目；
- [Basalt-Ada](https://github.com/KurrynDev13/Basalt-Ada)（KurrynDev13，`v0.11.0-ada.1`）— 直接代码基线，Ada `sm_89` 分支；
- [Basalt-4090](https://github.com/antoinewakim/Basalt-4090)（antoinewakim，`main-4090-v0.11` / `020c38ee`）— `sm_89` window GEMM 与 prompt attention 算子参考；
- [KVMem](https://github.com/kvmem/kvmem)（`kvmem/kvmem`，Apache-2.0）— KV 虚拟化与超长上下文方案来源；本分支的 KVMem v3.1 是面向 Basalt 稠密分支的适配实现，涵盖 64-token 分页 KV、`--kv-pager kvmem`、远端 KV pinned RAM 与 J+2 prefill DMA。

详细版本、用途和归属说明见 [CREDITS.md](CREDITS.md)。本项目为社区非官方分支，不代表上述项目官方。完整许可见 [LICENSE](LICENSE) 与 [THIRD_PARTY_LICENSES](THIRD_PARTY_LICENSES)。