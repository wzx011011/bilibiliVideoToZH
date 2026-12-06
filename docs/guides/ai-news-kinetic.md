# 科普视频管线(kinetic_demo)与 AI 快讯每日链规范

> 本文件由原 `AGENTS.md` 拆分而来，完整保留科普视频舞台、AI 快讯 kit 报刊版 v4 生产链、B-roll/评分/采编红线、Mac 节点分支、OSS 参考 skill 及苹果速览管线。核心入口见 [`../../AGENTS.md`](../../AGENTS.md)。

## 科普视频管线(kinetic_demo)

- **主干管线**：`kinetic_demo/make_model_video.py` —— `content/<slug>.json`（文案+场景数据）→ CosyVoice 配音（东方浩然说书音色）→ build 时间轴/字幕 → Playwright 逐帧 → ffmpeg 成片。
- **舞台选择**：content 的 `stage` 字段 > `<slug>_stage.html` > `model_stage.html`（通用模板）；每个系列应有专属视觉（月夜/黎明/水墨/新闻站…），禁止跨系列复用同一舞台（同质化教训）。
- **已有舞台**：`glm_stage`（GLM 原版）/ `kimi-k3_stage`（月夜星野+月相）/ `qwen3.8_stage`（黎明绸缎）/ `k3_desktop_stage`（拟真桌面）；`model_stage`（通用模板）/ `stage`（默认兜底）。
- **归档舞台与快照纪律**：`news_stage`（卡片风）与 `paper_stage`（自研报纸版）已归档 `kinetic_demo/issues/archive-stages/`（旧 content 重渲需移回）。**渲染快照一律落 `kinetic_demo/issues/`**（2026-10-13 清理：删 8 个零引用实验舞台 `epic`/`calm`/`engine_explode`/`zcode-audit`/`ai-news_interactive`/`xyj_stage`/`xyj_demo` + 根目录 `rig_demo`，快照归档 `issues/`，`make_model_video`/`render_glm`/`render_demo` 输出路径已同步）。

## AI 快讯 kit 报刊版 v4 定稿版(2026-11-22 切版,11-24 升 v3,11-26 定型 v4)

- **kit 根目录**：`/Users/maccree/wzx/ai/bilibiliVideoToZH/work/ai-daily-video-kit-v2pro`（`config.json` 配置驱动：模型/venv/whisper/intro/anchor 路径全在 `paths` 节），舞台 = `kit/web/ai-daily-studio.html`。
- **repo 壳入口**：`work/kit_daily_chain.py` 只是壳（代理预检 + `ollama stop` + 并发/防重入锁 + 委托 `kit/chain/kit_daily_chain.py`），勿在壳里加视频制作流程。
  - **当日防重入与防重复发布保护**：使用 `fcntl.flock(..., LOCK_EX | LOCK_NB)` 锁定按 `--mmdd` 隔离的锁文件（默认 `work/studio/.kit-daily-<mmdd>.lock`），防止同日多实例并发；整条链成功结束后原子写入 `work/studio/kit-daily-<mmdd>.done.json` 完成标记，再次触发同 `--mmdd` 直接干净退出不再重复配音/渲染/投稿；人工确认需重跑时显式传 `--force` 绕过完成标记（仍受并发锁保护）。
- **v4 定稿全流程**（默认支持 `--raw-topics` 选题流与 `--input` v3 剧本）：
  - `0pre`/`0b` 原文预抓（`0_prefetch_blocks.mjs` / `0_fetch_evidence.mjs`：1280×2200 文章长图 + 区块/DOM 锚点 + **相关性/空白页门禁**）
  - → `0-LLM/Compile`（`0_llm_draft.py` + `1_compile_kit.py`：每幕独立对齐焦点与卡片，有片头时自动省去封面欢迎语）
  - → `0a` 剧本预检（`0_validate_script`）
  - → `1` Qwen3-TTS **按 subScene 整段合成**（`refs/anchor_host.wav` 片头主播唯一音色 + `tts.langCode="auto"` + `apply_pronunciation` 词典/日期转读/汉字空格收紧 + `dedup_cover_welcome`）+ whisper `word_timestamps=True` 句级对齐回填 captions + `findActiveCaption` 消抖 + `triggerBy→triggerTime`
  - → `1.5` 渲染前音频 QC 门禁（超标整段重录自愈）
  - → `2` 逐帧渲染（M6 硬编 + 静态复用）
  - → `3` 混流（BGM/SFX）+ **动态演播室大屏片头推近(`intro_zoom.py`)**：自动将本期第 0 帧嵌进 `intro_host_raw_plate` 电视屏幕并 3D 单应性无缝推近切入正片（4.40s）
  - → `4` 封面（`make_cover_magazine`，智能折行 + 安全区 4:3 等比裁切卡）
  - → `5` 发布
  - → `6` NAS 归档（md5 强校验）。
- **嫁接与定稿纪律(11-24/26 实证)**：kit 原包的 TTS 是按句合成的——流畅度会回退（用户投诉过），现役 `kit_bridge_tts.py` 是嫁接版（整段合成 + `align_whisper.py` `word_timestamps` 对齐），**更新 kit 包时勿用包内原版覆盖**；captions 契约（`start`/`end`/`text`/`beat`）一致。
- **已知坑 ①~⑧**：
  1. `config_loader` 返回嵌套 `paths`，平铺 `cfg.get("qcPython")` 拿空串 → 对齐静默跳过（`BV1YUyfzSEjb` captions=0 事故根因），必须 `pick_python`/`resolve_path`；
  2. `align_whisper` 的 `char_t` 是 `(start,end,char)` 三元组，start 取 `[0]`、end 取 `[1]`；
  3. 系统 `python3` 是 3.9，链要用 `maix` venv（py3.12）跑；
  4. `synth_qwen` 无种子，重录自愈靠改写文本扰动（切勿重跑已验定稿的非确定性 TTS 覆写声线）；
  5. LLM 英文/数字两侧空格或 `langCode="zh"` 会把「AI」读偏或出卡顿，保持 `langCode="auto"` + 汉字边界空格收紧；
  6. **渲染与代理基建(11-28 实证)**：studio HTML 的 Google Fonts 已本地化到 `kit/web/fonts/local-fonts.css`（208 子集 11.4MB）——渲染不再依赖代理；代理节点全挂时 Chromium 拉远程字体会卡死 `networkidle`（渲染超时假象）；
  7. **mihomo 节点自愈**：控制面在 unix socket `/var/run/clash-verge-service/users/501/verge-mihomo.sock`（`curl --unix-socket` `GET /proxies` 列组 → `GET /proxies/<节点>/delay?url=gstatic` 204 测延迟 → `PUT /proxies/<主组>` 切节点），TUN fake-ip 段 `198.18.x` 会把国内镜像也劫持进死隧道，别被"镜像连不上"迷惑；
  8. v4 成片跑 `qc_kit --mode video` 会假 FAIL（切窗未计 4.4s 片头偏移，30-90% 假超标），门禁以链内 audio QC 为准，抽帧+偏移转写抽查代替。
- **定稿参考**：1124 期 v3 成品 `BV1Guyfz7ES2`（QC 1.17%）；1125 期 v4 最终版（含动态片头 + `anchor_host` 同音色，QC 0.80%，150.60s）已定稿落位 `kit/output/ai_daily_1125_qwen.mp4`。

## AI 快讯 B-roll、评分与栏目标签规范

- **AI 快讯 B-roll 规范**(2026-09-24 用户定)：模型类要闻必须配真实素材插播——模型官网能力展示（官方通稿头图/能力页）+ 第三方评测与社区实测（Artificial Analysis 榜单、Simon Willison 鹈鹕骑车同题对比等，用户点名要社区真实案例），禁止 AI 生成图。
  - `news_stage` 支持 story 级 `broll:[{img,cap,src,f1,f2,pos}]`（`f` 为段内进度窗口，边缘 6% 渐入渐出，纯帧函数驱动，图片预载并入 `__READY__` 门禁，`pos` 控制裁切偏移）。
  - **素材采集**：官网页面有 Cloudflare 风控时，用 `web_reader` 服务端抓通稿拿 `og:image`/CDN 直链再 `curl` 下载（无头/有头浏览器直截都会被挑战）；第三方榜单 Playwright 无头可截，记得 JS 清掉粘性导航和翻译弹窗再截。B-roll 图存 `kinetic_demo/broll/<slug>/`，content 里写相对路径；网格类近方形素材用 PIL 重组成 1600×640 解读卡（左中文要点+右完整素材，内边距 ≥56px 抗 1.045 推近裁切），不要裸塞 16:9 窗口。
- **B-roll 时长纪律**(2026-11-11 1112 期用户反馈定)：单张静态图**同窗展示 ≤12 秒左右**，禁止一图挂半条；**窗口切分跟解说走**（讲到发布 → 官方公告卡，讲到价格/要点 → 解读卡，讲到生态/案例 → 对应素材）。解读卡 = PIL 合成 1600×640：左中文要点 + 右官方素材 + 图源行，字体复用 `make_cover_magazine`（`FB`/`FR`/`f()`）；`og:image` 抓到手**必须目检**——帮助文档/SPM 页的默认 `og:image` 常是纯 logo 图（Qwen4-Max 期阿里云 640 方 logo 事故），无信息量不进片；预览版模型上线仅数日时官方演示/社区实测天然缺位，解读卡顶位，后续实测出了按窗补。
- **`news_stage` v3 已试产并否决**(2026-11-14 用户看样片后定"一般般舍弃")：对标两支竞品（CopdZz 横屏快讯条/落雪竖屏 AI 速报）做了章节转场页 + 视觉锤 + 整页截图 + 红杠卡 + 结尾页，样片验收通过但用户观感一般般——代码已完整回退，样片产物已清；两位 UP 主均未开源，社区（MoneyPrinterTurbo/NarratoAI）无新闻播报形态现成方案。视觉层改进方向已探明，勿再重复试产，除非用户改口。
- **模型发布必带第三方评分**(2026-09-24 用户定)：新模型发布类要闻必须在 content 里挂 `scores:{title,rows:[{name,value,rank,ref}]}`（AA 智能指数等真实榜单分，`ref:true` 为参照行半透明）；`news_stage` 渲染成顶部右侧单行评分条（B-roll 插播时隐藏，评分小牌自动嵌进素材来源条，两处同一份数据）。评分条别放底部——卡片比预估高会压住它，顶部右侧与标题带垂直错位才是安全位。**rows 最多 3 行**（2026-10-07 实证）：B-roll 同窗时评分小牌嵌进素材来源条，行数多了把左侧素材 cap 挤成竖排窄列；本期主模型一行 + 参照两行，broll 的 cap/src 各 ≤16 字，抽帧 QC 专查这一处。
- **栏目标签按期取舍**(2026-10-07 用户定)：`nav` 不再固定 8 槽——写稿时先给每条新闻定 `tag`，再 `nav=["Intro"]+本期各条去重 tag(按播出顺序)`；高亮靠 tab 文字与 story `tag` 全等匹配，`tag` 不在 `nav` 里整段无高亮（0928 期「社区风向」教训），同类多条新闻共用一个 `tag` 让 `nav` 更短；`tag` 取 2~4 字防溢出。惯用 `tag` 池（从中选，保持栏目辨识度）：要闻 / 模型发布 / 产品动态 / 安全与隐私 / 开源生态 / 行业风向 / 前瞻传闻。

## 采编、日期核验与发布规范

- **AI 快讯每日链**(2026-09-24 用户定，定时任务 `automation-d3a45b41`)：每天早上 8:00 自动制作，内容窗口 = 昨天一整天（T-1），每条新闻必须能确认日期是昨天，更早的旧闻一律不用，日期拿不准宁缺毋滥；slug/brand/NAS 文件名都用制作日日期（早报惯例，内容是昨日新闻）；**质检全过后自动发布 B 站**（2026-09-25 用户定，不再人工门禁）：`src/publish_ai_news.py` 投稿（tid 95，标题「AI快讯·M月D日:主打一,主打二」）；归档 NAS `临时-试听/AI快讯/`；质检任一项不过则只归档不发布，报告说明原因。
- **发布日期核验红线**(2026-11-10 GPT-6 条目事故定，用户明令"旧闻变新闻不可马虎")：页面元数据 `publishedTime` 是**更新时间戳，不是发布时间**（GPT-6 Sol/Luna 页 11-09 刷过时间戳，实际 9 月已发——正文自带 `"Update on September 29, 2026"` 注记即铁证）。每条新闻必须有**正文级日期证据**：新闻站取 `datePublished` 结构化字段或正文日期句；官方公告页必须剥标签通读正文，专搜 `"Update on ..."` 历史注记；再配一条独立二次来源交叉。拿不到正文级证据 = 弃条，宁缺毋滥。修正事故的正确姿势：整条撤下重排，不做"打折修正"。
- **采集查漏层**(2026-11-11 定，防"大厂×模型发布×英文"三重偏差)：主查询之外，固定加五路查漏——①聚合交叉：搜 `"AI news digest MM月DD"` 看专业聚合（TechCrunch AI / Hacker News / AI newsletter）列了主查询没列的什么；②开源生态：HuggingFace/GitHub 热门 + 开源模型发布；③政策监管：中美欧监管/出口管制动态；④融资商业：大额融资/上市/M&A；⑤中文源：机器之心/量子位/IT之家 当日要闻。已知结构性缺口：北京 7 点采集时美国当天白天深度评论会滞后（官方发布类不受影响，评测/分析类接受缺口）。
- **编辑权重·SOTA 优先**(2026-11-29 用户定，纠"两天内容平淡")：条目取舍以**SOTA 厂商动态为主位**——Google（Gemini 各款/Antigravity）/ OpenAI（GPT 各款/Codex）/ Anthropic（Claude 各款/Claude Code）/ xAI / DeepSeek / Qwen / Meta 的模型、基准战绩、开发工具更新优先上版；**开发工具是常设栏目**（Antigravity/Codex/Claude Code 的官方 changelog 即便小版本也值得报，聚合社区技巧作补充）；政策监管/融资/裁员类只在 SOTA 主线缺料时补位，不得挤占主位；平淡期多挖：官方 changelog（`antigravity.google/docs/changelog`、`api-docs.deepseek.com/updates`、GitHub releases）、榜单更新（SemiAnalysis GDPx/AA）、X 官宣。
- **GitHub 生态圈是必查路**(2026-11-29 用户点名"Antigravity 反代很火你收集不到吗"教训)：社区现象（反代/白嫖/逆向工具）不上新闻站，只火在 GitHub/Linux.do/X 中文圈——用 `gh api repos/<repo>` 查 stars/最近 release 节奏（比新闻搜索灵敏得多），五路查漏层的"开源生态"一路升级为：GitHub Trending + **定向 `gh api` 反查**热门工具的星数与 release 密度。已验证案例：`CLIProxyAPI`（59.6k stars，11-25~27 五天 5 版，Antigravity/Codex/Claude Code 全家桶反代成 OpenAI 兼容 API）+ Google 11 月中封号反杀（`403 TOS_VIOLATION`，`cortexkit/antigravity-auth` README 11-28 警告）。日期核验红线不变：changelog 的版本日期、X 发文时间、法院文件递交日均算正文级证据。

## OSS 参考 skill(2026-11-14 装入)

- `work/oss-ref/`（gitignore，`git pull` 更新）已 symlink 进 `~/.zcode/skills/`：
  - **kaikou**（开口：克隆配音去 AI 味七步流程；Mac MLX 栈 Qwen3-TTS-1.7B/VoxCPM/LongCat，`voice.py` 每句 4 遍 + ASR 回听挑选，`lint_script` 口语化改稿规则，pace/tempo/逐句响度后期）
  - **kazi**（卡字：讲解动画"画面卡在旁白的字上"六步；`timeline.py` 用 Qwen3-ForcedAligner-0.6B **字级**对齐，画面动作落关键词首字前 3 帧，`kazi_check` 逐帧量卡字率/黑帧/闪帧）。
- **依赖未装**（`doctor.py` 缺 6 包+模型数 GB，须独立 venv，勿污染 `.venv-mac`）；`awesome-code-animation/` 为 443 项目×17 画风代码动画图鉴（`mech`/历史线图解的画风索引）。借鉴对照：`align_cues.py` = kazi 字级对齐的句级版；`picks` 机制 = `voice.py` 同思路；`kazi_check` 的卡字率指标尚未有。

## AI 快讯每日链 · Mac 节点分支(2026-11-10 配置,平台化改造)

- 采集/写稿/B-roll 仍由会话完成，渲染→QC→发布固化为一条命令 `work/.venv-mac/bin/python work/ai_news_chain.py --slug ai-news-MMDD`（自动 `ollama stop` 内存纪律；返工轮删坏条目 parts 重录且 `picks` 加码到 5；PASS 自动发 B 站，FAIL 只本地归档并写 `work/studio/ai-news-<slug>-report.json`）。
- **环境分工**：主链 `.venv-mac`（playwright chromium/PIL/cv2/requests）；**Mac 配音定版 = IndexTTS 2.5（B站开源）bf16 CPU**（2026-11-10 烘焙赛胜出并接链：1110 重制版 QC overall hard CER **0.39%**、`BV1YdWM6gE7N`）。驱动 `work/indextts25_generate_voice.py`（`it25-venv`，uv py3.12；权重 `work/index-tts/checkpoints` 10GB 经 hf-mirror）；**device 必须显式 `"cpu"+use_bf16=True`**：MPS 自动选择会 OOM（fp32 CPU 会 OOM 137）；ref 须 24kHz（`ref24.wav`）；模型名读音 v3 混合纪律（大厂名原文 OpenAI/Anthropic/Claude Fable、连字符型号空格 GPT 6、短外文名汉化 索尔/露娜——Sol/Luna 原文会被读成乱码，CV2/CV3 0.5B Qwen 骨干在 Mac CPU 也是结构性乱音已弃，跨 torch/精度/内核全复现）。CV1-300M 留应急。东方浩然 `ref.wav` 不入 git，Mac 缺失时用 `work/rebuild_voice_ref.py` 从已发布成片重建。
- **QC**：`src/ai_news_qc.py`（从成片逐条切窗转写 hard CER 整体 ≤6%/单条 ≤12% + 末 12s「我们明天见」+「杠」残留检查 + broll 窗口抽帧目检）。
- **封面与跨平台分支**：封面 `make_cover_magazine.py` 已 argparse 化（macOS 字体走 `PingFang.ttc` 自动选 face，`--out-dir`/`--title`/`--pill`/`--bullet`/`--thumb`/`--seed`）。`make_model_video.py` 平台分支：`win32`=WSL CV3（标准音质）；`darwin`=CV1 应急链（音色差，**豆包音质成片请回 PC**）；tts 指纹含引擎标记（`cv3-mac`/`cv3-wsl`，换引擎自动作废旧配音）；新增 `--tts-only`/`--render-only`/`--seed`（返工轮换种子重滚）。
- **NAS 归档与定时**：NAS 归档已通（2026-11-13）：Mac 公钥免密 `ssh nas` 已授权；成片/封面/源数据（content+data+qc+broll）归档 `临时-试听/AI快讯/`（成片名 `AI快讯-YYYYMMDD.mp4`，源数据在 `源数据/YYYYMMDD/`）；**群晖 sshd 的 SFTP 子系统拒连接，scp 必须 `-O` 走传统协议**；Mac 定时任务已注册（每日 07:00 ZCode Cron）。B 站凭据在 `work/studio/publish/auth/bilibili.json`（失效用 `work/bili_qr_login.py` 重扫码）。

## 封面、音色与音频合成通用细节

- **封面杂志版·安全区**(2026-10-09 用户定，替代 inpaint 复用版)：用 `kinetic_demo/make_cover_magazine.py` 生成——深蓝星空底 + 左侧大标题 + 右侧最多 3 张当日真实素材缩略卡；**关键内容全部压进中央安全区 `x∈[260,1660]`**，因为 B 站手机端信息流卡片约 4:3，16:9 封面按高撑满后左右各裁 ~12%（2026-10-09 用户实证封面被切）；改 `CONFIG`（`badge`/`title_lines`/`pill`/`bullets`/`thumbs`）后运行，自动产出 `cover_feed_preview.jpg`（4:3 中心裁切自检图，发布前必看）。
- **人物音色档案**：`src/voice_casting.py` + `work/studio/voice-castings.json`，同一人物跨片复用。
- **不做幕后彩蛋环节**(2026-09 用户定)：解说词来源/制作方式自曝段永久移除。
- **播报稿连字符坑**(2026-09-24 用户反馈)：`GPT-6`/`Terminal-Bench`/`纳维-斯托克斯` 这类连字符会被 CV3 读出"杠"音；`kinetic_demo` 的 items 支持可选 `tts` 字段——配音用它、字幕用 `text` 原文，连字符在 `tts` 里改写为空格或汉字（`GPT 6`/`GPT 五点六`/`Terminal Bench`/`纳维 斯托克斯`）；TTS 指纹含 `tts` 字段，改动自动重录。模型名读音问题优先走这条，CV3 拼音 hotfix（`[j][ǐ]` 锁音）留作多音字兜底。
- **改文案必清缓存**：改文案后必须清 `<slug>_video/parts*` 再跑（配音断点续跑会跳过旧缓存）；stage 文件名必须等于 `slug`。
- **CV3 整段流式合成会崩**(2026-09-26 实证)：`token2wav` 块边界退化报 conv1d `"Kernel size can't be greater than actual input size"`，同一文本可稳定复现，但按句拆开逐句合成全部可过；`make_model_video.run_tts` 已内置降级——整段失败自动按句（`。!?;` 切分）重合成并以 0.15s 句间静音拼回，无需人工干预。
- **B 站发布自动链**：md5 以最后一次渲染为准，冒烟重渲会改变 H.264 字节（md5 非逐位确定），重渲后必须重推 NAS 校准。

## 苹果发布会监控与产品速览

- `src/apple_event/` 发布会监控 + 速览成片（`monitor.py` 三源轮询 → facts/raw 快照，prepare/render 复用 `gpt_explainer` 管线换苹果夜皮肤，音色东方浩然）。
- `gpt_explainer` 渲染器支持 `kind:"image"` 章节（官方产品图左 + 要点右，带进度推近，图片按 `chapter.image` 字段引用），产品速览类视频必须配官方产品图（2026-09 用户定）。
