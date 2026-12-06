# AGENTS.md — bilibiliVideoToZH 工作指南

统一视频生产与汉化平台：英文/中文视频 → 中文配音 + 中文字幕成品（v2 类型路由 + 五件套 + NAS 归档，全本地模型；已脱离豆包），以及 AI 快讯每日链、中国史/推演/机制动画系列。

## 专题文档索引（按需加载）

| 文档 | 适用场景 |
|---|---|
| [`docs/guides/dubbing-podcast.md`](docs/guides/dubbing-podcast.md) | 视频汉化 v2 平台、时间轴/旁白/播客版(Remotion)、`align_speakers`/`audit_translation`、52 音色库、CosyVoice 细节 |
| [`docs/guides/ai-news-kinetic.md`](docs/guides/ai-news-kinetic.md) | 科普舞台(`kinetic_demo`)、AI 快讯 kit v4 日更链(`work/kit_daily_chain.py`)、B-roll/评分/采编红线、Mac 节点、苹果速览 |
| [`docs/guides/history-series.md`](docs/guides/history-series.md) | 中国史(`src/mzx_story/`)、毛选推演(`src/mzx_series/`)、r4 规范、B-roll/`cast` 签与 `src/av_qc.py` 质检门禁 |
| [`docs/guides/local-image-stack.md`](docs/guides/local-image-stack.md) | Qwen-Image / 2.1 本地生图栈、ComfyUI/ROCm 排错、`.wslconfig` 内存与挂机资源纪律 |
| [`docs/guides/interactive-history-mech.md`](docs/guides/interactive-history-mech.md) | 网页机制动画(`mech_demo.html` / `mech/` v3)、历史知识乐园三视图(`history_*.html`) |
| [`docs/guides/reliability-troubleshooting.md`](docs/guides/reliability-troubleshooting.md) | 任务租约/心跳/取消/恢复语义、NAS 部署与磁盘卫生、Windows/WSL/Playwright 排错坑 |
| [`HISTORY_PLAN.md`](HISTORY_PLAN.md) | 中国史 120 集全库排产规划与单集规格 |
| [`WORKFLOW.md`](WORKFLOW.md) / [`README.md`](README.md) | 哈佛积极心理学 v1 存档流程 / 仓库产线总览 |

## 平台入口（v2 主力）

- **控制面**：`src/pipeline_admin.py`（`http://127.0.0.1:8766` 局域网；公网 `https://studio.5945.top` NAS nginx 反代）
- **类型路由**：`字幕(en_vtt/none/zh_hard) × 说话人(1/2) × 成片模式(时间轴/旁白/播客)` 自动匹配阶段；建任务传 `_smoke_blocks`/`_smoke_chars` 可做冒烟验证
- **工作区与五件套**：工作目录 `work/studio/<slug>/`，任务状态 `work/studio/tasks/*.json`（schema 2）；NAS 根 `/volume1/share/视频汉化项目/`（`原片库/<系列>/`、`成品库/<系列>/{01-英文字幕,02-中文字幕,03-中文音频,04-中文视频}/`、`临时-试听/`，`ssh nas` → `192.168.100.78`）
- **音色与资产**：`work/studio/voices/` 共 52 音色（`doubao-*` 为活资产；v1 豆包脚本与 `.env` 凭据已于 2026-10-13 删除，需要可查 git 历史）
- **其他主入口**：AI 快讯 v4 壳入口 `work/kit_daily_chain.py`（委托 kit 包 `kit/chain/kit_daily_chain.py`）；历史故事 `src/mzx_story/`；推演 `src/mzx_series/`；科普 `kinetic_demo/make_model_video.py`；苹果速览 `src/apple_event/`；网页机制 `mech/`

## 常用命令

```bash
# Windows 平台与全量测试
PY=work/.venv-ocr/Scripts/python.exe
$PY src/pipeline_admin.py            # 平台控制面 (页面建任务即全自动)
$PY -m pytest tests/ -q              # 测试
# ollama pull qwen3:14b 需清代理: env -u http_proxy -u https_proxy ollama pull qwen3:14b
# NAS 控制面更新 / 容器拉起: bash deploy-nas-studio.sh  |  ssh nas "docker start studio-console"
# PC 代理看门狗: agent-forever.cmd (输出落 work/studio/agent-console.log)

# Mac 离线单元测试 & AI 快讯 v4 日更链
uv run --offline --with pytest pytest tests/test_kit_daily_chain.py -v
work/.venv-mac/bin/python work/kit_daily_chain.py \
  --input <kit>/data/ai-news-MMDD.json --mmdd MMDD --date YYYY.MM.DD \
  --title "AI快讯·M月D日:..." --tags "AI快讯,人工智能"   # 支持 --force 绕过当日完成标记
```

## 核心红线

- **质检门禁**：`src/av_qc.py` / `src/ai_news_qc.py` 回环校验 **hard CER 整体 ≤6%、单章/单条 ≤12%**；历史线必须 `--parts-dir` 逐章单独转写并加测成片末段。
- **AI 快讯采编与防重入**：内容窗口严格 T-1，**必须正文级日期证据**（禁信 `publishedTime`）+ 二次来源交叉；**`work/kit_daily_chain.py` 强制同 `--mmdd` `fcntl` 排他锁 + 原子完成标记防重复投稿，重跑需人工显式传 `--force`**。
- **真实素材 vs AI 图**：AI 快讯 B-roll 与产品速览（`kind:"image"`）只用官方/榜单/社区真实素材，禁 AI 生图；历史线禁止加"AI 插画"角标，全集插画铺满不露矢量层，大明线纯 ICU 出图，所有图任务单必含 `cast`。
- **封面与内容红线**：杂志封面核心内容压入安全区 **`x∈[260,1660]`** 并查 `cover_feed_preview.jpg`；不做幕后彩蛋自曝段；哈佛积极心理学 ep1~23 以 `videos/episode-N.mp4`（v1）为准。
- **不可覆盖与运维纪律**：勿用 kit 原包覆盖嫁接版 `kit_bridge_tts.py`；群晖 `scp` 必加 `-O`，重渲后重推校准 md5；WSL `.wslconfig` 保持 `memory=13GB + swap=8GB`（禁加 `autoMemoryReclaim`），渲染临时盘走 `C:\render-tmp`（Mac 渲染前停 `ollama`）。

## 架构边界

- **配音引擎**：CosyVoice 默认在 WSL2 GPU 运行（`Ubuntu-24.04`，`/home/comfy/cosy-gpu-venv`，`HSA_ENABLE_DXG_DETECTION=1 COSY_FP16=0 TORCH_FORCE_NO_WEIGHTS_ONLY_LOAD=1`，Windows CPU 约 1/3 速度）；CV3 走 `cv3_generate_voice.py` 且 `ref_text` 须带 `You are a helpful assistant.<|endofprompt|>` 前缀；Mac AI 快讯 kit v4 用 `maix` venv（py3.12）跑 Qwen3-TTS 整段合成 + whisper 对齐（旧链为 IndexTTS 2.5 `device="cpu"+use_bf16=True`）。
- **外部工具与翻译/生图**：`work/video-tools/` 提供 ffmpeg/ffprobe；翻译由 Ollama `qwen3:14b` 执行（CLI 遇 `all_proxy=socks5` 需 `env -u` 清理）；本地生图走 WSL ROCm ComfyUI（Qwen-Image-2.1 / SDXL），`cosy-gpu-venv` 装依赖必须过滤 `torch` 防止覆盖 ROCm 版。
- **声纹与成片模式**：访谈 campplus 锚点同人相似度阈值 **≥0.87**；正脸访谈禁时间轴版，一律走旁白版（段碰撞后移、原声 -22dB 低混）或 Remotion 播客版；`zh_hard` 默认封面渲染。
- **字幕、缓存与渲染**：平台字幕切分 **`MAX_SUBTITLE_CHARS=54`**（两行容量；历史线单行 cue ≤16 字，秦汉单句 ≤44 字）；ASR 缓存 `.asr.json` 按 mtime 校验（whisper `large-v3-turbo`）；Remotion 必须分块渲染并禁用 CSS transition。
