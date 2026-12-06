# 任务生命周期、可靠性、NAS 部署与系统排错坑

> 本文件由原 `AGENTS.md` 拆分而来，记录平台任务租约与恢复协议、NAS/PC 代理部署、磁盘卫生与 Windows/WSL/工具坑。核心入口见 [`../../AGENTS.md`](../../AGENTS.md)。

## 任务生命周期与可靠性(2026-08-31 大修,tests/test_recovery.py)

- **租约协议**：代理 claim 时服务端发 lease token（存 `active.json`），之后每次 `stage`/`artifact`/`log`/`progress`/`done` 上报必须携带；token 不符回 409，代理收到 409 抛 `LeaseLost` 立即放弃本地执行。claim/heartbeat/release 全程持 `ACTIVE_LOCK` 串行化 + 原子写，双代理并发领取不可能。
- **心跳失联自动续跑**：60 分钟无心跳 → 服务端回收租约，被中断阶段复位 `pending`，任务保持 `running` 由下个代理无缝接手（不再打成 `failed` 等人重试）。
- **代理生命周期**：`run_one` 全程 `try/except/finally`，任何退出路径必停心跳 + 终态上报（`done` 带 5 次退避重试）；`poll` 的 lease 在 `r["lease"]`，必须显式传给 `run_one`（漏传 = 全部上报 409 静默空转，2026-09-01 实测坑）。
- **阶段内取消**：`cancel` 动作 → 代理 `pa.CANCEL_PROBE`（10s 粒度）→ `_run` 杀子进程 → `StageCanceled` → 阶段复位 `pending` + 状态 `canceled`，产物检查点（翻译断点/审查报告）全部保留，恢复即续跑。
- **恢复语义**：`_normalize_for_run` 统一处理残留 `running`/`failed`；本地 runner 注册表防同任务并行；API 动作：`retry`（重试失败阶段）/ `resume`（取消续跑）/ `reclaim`（强收卡死 `running`，租约新鲜时拒绝）/ `retranslate`（审查串位后作废译文从翻译重跑）。
- **翻译可靠性**：批次响应必须精确覆盖本批 ID（缺/多/空译文整批重试 4 次，否则断点退出），杜绝部分批次静默写盘；`slots_zh.meta.json` 存 slots 指纹 + 模型，指纹变化自动作废旧译文；平台侧逐槽校验覆盖（缺槽/残留/空译文）。
- **审查可靠性**：逐槽完成即原子落盘（`as_completed`，单慢请求不堵检查点）；报告带 `_summary{complete,mode,指纹}`：部分报告 `complete=False` 不能当结论；全量审查必须覆盖全部槽；zh 指纹不符自动作废重审；Ollama 连挂立即失败保检查点（不再产出整篇 ERROR 或 6h 无输出超时）。
- **en_slots 续跑**：`slots.json` 已存在则跳过 whisper 重转写，只重跑声纹。
- **诊断**：任务 JSON 的 `stage.error` 现在带 stderr 尾部（不再只有 `python.exe exit 1`）；子进程统一 `PYTHONIOENCODING=utf-8`（GBK 管道打 `✓` 曾毁掉整个 `en_slots`）；PC 代理 console 落 `work/studio/agent-console.log`。
- **控制面容器被杀恢复**：`--restart unless-stopped` 兜底；若被外部强杀（exit 137 非 OOM，DSM 侧动过），`ssh nas "docker start studio-console"` 一条命令拉起。NAS 无免密 sudo，root crontab 看门狗未装。
- **PC 访问控制面走 Clash**：沙盒/本机对 `192.168.100.78:8766` 直连被拒，一切查询走系统代理；容器重启窗口代理回 502，脚本必须无限重试兜底（`work/watch_*.py` 两例）。

## NAS 部署与磁盘卫生

- **NAS 部署**：`deploy-nas-studio.sh`（控制面容器）+ `start-studio-agent.cmd`（PC 代理开机自启）。
- **磁盘卫生**（2026-10-13）：WSL vhdx 已在 C 盘；页面文件迁 C 用 `tools/move_pagefile_to_c.ps1`（管理员 + 重启）；渲染输出走 `C:\render-tmp`；D/E/F 为机械盘，索引服务排除见会话记录。
- **凭据与 SSH**：`.env` 豆包凭据已删（v1 链清理）；NAS ssh 别名 `nas` → `192.168.100.78`。

## Windows / WSL / 工具坑

1. **Defender 锁文件**：大文件 rename 偶发 WinError 5，等几秒手动 `mv` 即可救回；`yt-dlp` 加 `--no-part`。
2. **venv launcher**：CPU 密集脚本用 base python + `PYTHONPATH`（平台已内置处理）。
3. **文件名**：全角冒号非法，`yt-dlp` 用 `--restrict-filenames`。
4. **代理**：`all_proxy=socks5` 干扰 Ollama CLI（pull 需 `env -u` 清除）；`yt-dlp` 用 `http_proxy`。
5. **Playwright DOM 操作**：`fill` 对 ProseMirror `contenteditable` 长文本会错位，用 `click+Ctrl+A+insert_text`；`locator.hover` 会卡在 React 重渲染，用坐标 `mouse.move`。
6. **WSL 镜像网络**：`.wslconfig` 已设 `networkingMode=mirrored`，WSL 内直接用 `127.0.0.1:7897` 走 Clash（pip/HF 下载不再需要 Windows 侧倒腾）；WSL 直连外网仍不通，记得带代理 env。
7. **PC 代理进程成对**：venv `python.exe` 是 launcher，会拉起 `Python311` 子进程——wmic 看到两个 `studio_agent` 属正常，别当重复进程误杀。
8. **Remotion 渲染**：全片一次渲染 OOM，必须分块；CSS transition 在逐帧截图下不可确定，动画一律 `interpolate`/`spring`。
