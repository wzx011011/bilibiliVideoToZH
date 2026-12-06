# 本地生图栈与 ComfyUI / Qwen-Image 运维指南

> 本文件由原 `AGENTS.md` 拆分而来，记录 Qwen-Image / Qwen-Image-2.1 本地生图栈、ComfyUI 部署与 ROCm 资源调度纪律。核心入口见 [`../../AGENTS.md`](../../AGENTS.md)。

## Qwen-Image 漫画风配方(2026-10-11)

- 扁平漫画 + 粗描边 + 夸张表情可出"半小时漫画"效果（s2 徙木 / s7 夜逃两张实证），竹简底板配方见 `work/qh_ep00_images.json`。
- 工具 `work/qwen_gen.py`（ComfyUI API：`UnetLoaderGGUF` + `CLIPLoader qwen_image` + `ModelSamplingAuraFlow shift3.1` + `euler`/`simple` 20 步 `cfg2.5` + `VAEDecodeTiled`，本版必填 `overlap`/`temporal_size`/`temporal_overlap≥4`）。
- **坑**：CV3 与 ComfyUI 抢 16GB 显存会挂，连跑前 `wsl --shutdown`；ComfyUI 冷启动首张 10 分钟、热态 2.5 分钟，偶发 `/history` 读超时，重跑脚本按输出文件存在性跳过续跑。

## Qwen-Image-2.1 本地栈升级(2026-10-11,用户定"一步到位")

- 官方无"3.0"（搜索以讹传讹），最新代 = **Qwen-Image-2.1**（9-14 发布）+ **2.1-Turbo**（10-09）。
- 2.1 是新架构（`qwen3vl_8b` 文本编码器 + 新 VAE + `QwenImage21Transformer`），已升级 ComfyUI 0.35→0.39（`git pull`，`requirements` 按 `grep -v torch` 装清华镜像；`workflow-templates` 的 `media-assets` 子包镜像没有，跳过不影响 API）、下载全套模型：
  - `diffusion_models/qwen_image_2.1_Q8_0.gguf` (7.6G) + `qwen_image_2.1_turbo_int8_convrot` (7.3G)
  - `text_encoders/qwen3vl_8b_int8_convrot` (9.4G)
  - `vae/qwen_image_2.1_vae_bf16`
  - `loras/turbo_lora`（aria2 走代理，25GB 约 15 分钟）。
- `work/qwen_gen.py` 已 preset 化：
  - `qwen21-turbo`（默认，8 步 CFG 1.0，速度 2.5 倍，质量 A/B 实证近基座）
  - `qwen21`（Q8 GGUF，20 步，线条最干净）
  - `qwen2512`（一代兜底）
  - `CLIPLoader type` 仍填 `qwen_image`，`qwen3vl` 按权重自动识别。
- **已知坑**：
  1. turbo 个别 seed 触发 ROCm 采样死锁（seed 202 两次挂满 30 分钟，服务端任务永不结束——症状是客户端超时但 `/queue` 里一直 `running`；解法 = 重启 ComfyUI + 换 seed，`qwen_gen` 超时已自动这么干）；
  2. GGUF ↔ int8 交替跑批时换模型 IO 慢，批量按 preset 分组跑；
  3. ComfyUI 重启后 Windows 侧 `localhost` 转发可能延迟，连不上先 `wsl --shutdown` 再起。

## 本机重度生图卡死桌面根因与资源纪律(2026-10-13)

- **症状**：1536×864 批量出图时整机冻结数分钟。
- **根因**：不是 GPU，是 **`.wslconfig` 曾设 `memory=24GB > 物理内存 23GB`**——WSL（文本编码器 9.4G 驻 CPU + 模型换装双份权重）吃满后 Windows 疯狂换页。已改 **`memory=13GB + swap=8GB`**。
- **配置坑**：**`autoMemoryReclaim` 键本机 WSL 版本不认，整个 `.wslconfig` 会被拒载（内存上限一起失效）**，勿加此键；`mirrored` 模式下 `localhostForwarding` 告警属正常。内存上限实际效力待下批挂机时以 `vmmem` 监控验证（动态内存版本 `/proc/meminfo` 显示不可信）。
- **配套纪律**：
  - **重度批任务（基座 20 步/大批量）只在用户确认的挂机窗口跑**；平时统一 `turbo`；
  - 批任务按 `preset` 分组消除换装 churn；
  - 长批要挂 WSL 保活会话（`wsl -d Ubuntu-24.04 -- sleep infinity`，空闲整机回收会杀掉 `nohup` 服务）；
  - GPU/WSL 坏态（生成三连超时）普通重启救不回，必须 `wsl --shutdown` 整机重置（`qwen_gen` 自愈已升级为整机重置）。

## Qwen-Image 2512 本地试稿引擎与 ComfyUI 依赖坑(2026-09-11)

- **Qwen-Image 本地试稿引擎**（**用户定：大明演义生产生图仍只用 ICU `gpt-image-2`**，Qwen 不接入 `generate.py` 后端路由，仅作零成本试稿/中文文字封面辅助）：ComfyUI-GGUF + `Qwen-Image-2512` GGUF `Q4_K_S` + fp8 文本编码器（`device=cpu`）+ `VAEDecodeTiled`；7800XT 16GB 完整驻留，热态 2.5 分钟/张，中文标题字 8/8 全对；羊皮纸平涂配方与坑全记录在 `work/probe-qwen-image/README.md`（要点：风格硬约束前置，忌 `cinematic lighting`，VAE 必须 Tiled 解码，启动带 `HSA_ENABLE_DXG_DETECTION=1`，WSL 空闲整机会回收）。
- **ComfyUI / ROCm `torch` 依赖坑**：给 `cosy-gpu-venv` 装 ComfyUI 依赖必须 `grep -v -i '^torch'` 过滤并关键包 `--no-deps`，否则 pip 会把 CUDA 版 torch 顶掉 ROCm 版（踩过，修复脚本 `src/broll/restore_torch.sh`）。
