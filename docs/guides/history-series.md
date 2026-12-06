# 手绘/推演历史系列与发布前 QC 门禁指南

> 本文件由原 `AGENTS.md` 拆分而来，涵盖中国史溯源/秦汉/东周/大明系列、毛选推演线、B-roll 与 cast 人名签规范及 `av_qc.py` 发布前质检门禁。核心入口见 [`../../AGENTS.md`](../../AGENTS.md)。

## 溯源篇与批量产线(src/mzx_story)

- **溯源篇 ✅ 全 4 集完成**(2026-10-15，NAS `临时-试听/溯源篇`)：S1 良渚 3.36% / S2 二里头 2.6% / S3 甲骨文 5.07% / S4 宅兹中国 2.23% 全 QC PASS。
- **批量产线定型**：
  - `work/run_batch_detached.py`（断点续批驱动，按 preset 分组 turbo 先 base 后，须用 PowerShell `Start-Process` 脱离会话跑——ZCode 会话恢复会杀后台任务，`cmd start` 的中文参数会被 GBK 代码页打穿）
  - `work/run_chain_sy.py`（链式多集：补图 → `prod_episode` 串联）
  - `src/mzx_story/generic_painters.py`（矢量退役后的通用兜底，新集 JSON 指它即可免写场景模块）
  - `src/mzx_story/prod_episode.py`（单集一键：配音 → 渲染 → 对齐 → 终渲 → QC → NAS）。
- **批量产线已知坑**：
  1. `prod_episode` 链内 NAS 步骤对中文目录名会静默失败（链 EXIT 1 但成片/QC 完好）——归档手动补；
  2. `chapter year_val` 必须落在 `era` 区间内，否则纪年角标画矩形反转崩渲染（S4 前1100 西周 era 前1046 曾炸，era 放宽到前1150 解决）；
  3. 基座 GGUF 偶发 ROCm 采样死锁（冻结在进度条某步永不结束）——整机重置 + 换种子，`cast_gen` 超时自愈已内置。
- **溯源篇 S1《满天星斗·良渚》**(2026-10-13，`sy-01-liangzhu.json` + `sy_painters_01.py`，渲染 `C:\render-tmp\sy-01`，成片 QC hard CER 3.36% PASS，NAS `临时-试听/溯源篇`)：**全库第 27 集**；考古皮肤（灰米 + 玉青）首用；史前无具名人物 → cast 签机制自然休眠，画面锚 = 遗迹/器物；9 章制含彩蛋"换考卷"（文明三要素 vs 中国方案）；42 张图零失败，vmmem 12.4~12.9GB 实证 13GB 帽子 + 页面文件迁 C 后批跑全程无卡顿。

## 秦汉前传与东周线演进(v1 → v4 / r4 标准)

- **秦汉前传 ep01《长平之战》**(2026-10-12，`qh-01-changping.json` + `qh_painters_01.py`，成片 165.5s / QC hard CER 4.26% PASS，NAS `临时-试听/秦汉前传`)：
  - **首集全量 Qwen-Image-2.1-turbo 出图**（8 底板 + 7 漫画插页，零 ICU）；阵营色约定 秦=朱砂 / 赵=铜绿。
  - **坑再现**：①`av_qc` 整轨转写偶发把 166s 并成 11 个超长段 → 跨章串扰 hard CER 虚高到 56%（假 FAIL），**必须带 `--parts-dir` 逐章转写真值 4.26%**；②`figure mood` 只支持 `neutral`/`smirk`/`sad`/`worried`/`angry`（无 `happy`）；③`wall(x0,x1,y,h)` 参数序勿反。
  - **v2 升级**(用户反馈"比大明差点意思"后)：差距诊断 = 插画密度只有大明 1/3（每章 1 拍）+ 白底漫画当主画面太素 + 镜头全静止；修法 = **每章 3 拍场景化厚涂插画连续铺满**（`fit=cover`，21 张，配方从"白底漫画分镜"改 `"full cinematic scenery composition"` + gouache 场景画，质量反超 ICU 同题材）+ `CAMS` 全动态（每场推/拉/平移）+ 插页提示词强制 `"Plain red banners without any characters"`（2.1 会画真汉字但会挂错军队）。
- **东周线人名签补齐(2026-10-23)**：东周线图任务当初漏了 `cast` 字段，8 集 33 张主角镜头（郑庄公/管仲/伍子胥/孔子/程婴/豫让/李悝/孟子/邹衍等）补「名」签条重生成 + 重渲归档（md5 8/8 一致）。**补齐流程** = `build_zq_cast_fix.py` 生成签条任务 → `qwen_cast_gen` 直跑（覆盖式重生成不能走缺图驱动的跳过逻辑）→ `rerender_zq_cast.py` 八集渲染/对齐/终渲链（音频未变 QC 沿用）。规矩：**所有系列图任务单必须含 `cast` 字段**。
- **v3 完全体**(用户指出 ①新旧两种风格混切 ②关键人物没名称备注 ③背景露馅——即"完全用大明工作流+本地模型")：①根因 = `qwen_gen` 的"跳过已存在"让每章第 1 拍残留第一版白底漫画；②修法 = **`work/qwen_cast_gen.py`（大明 cast 纪律移植）：人名签提示词（「名」大字签条）+ RapidOCR 回读 + 换种子重生成**，10 个关键人物拍全带签（2.1 写汉字极准，廉颇/白起签全对）；坑：**RapidOCR 对 2.1 英文提示词下的艺术体签条误报高（命中 0 但目检全对）——OCR 只当提示，终判目检**（中文提示词下命中率反升）；③配方加 `"clean coherent background with no stray limbs or distorted figures"` + 统一色板锚点（`warm parchment-toned + vermilion/ochre/celadon`）。
- **v4(r4 质量完全体,2026-10-13,用户点名"做一下质量提升")**：
  1. **中文提示词**（`qwen3vl` 编码器中文原生更强，场景/人名签/素旗条款全改中文，OCR 命中率反升）；
  2. 解剖负向词（`extra limbs`/`bad anatomy`/`duplicate faces`/`fused bodies`/`cropped heads`/`twisted torso`）；
  3. 出图分辨率 1280×720 → **1536×864**；
  4. **preset 路由**：每章第 1 拍（定调镜头）走 `qwen21` 基座（20 步，细节密度最高），其余拍 `turbo`（速度）；
  5. **`work/qwen_edit.py` 图生图修复链**（ComfyUI `upload/image` + `VAEEncode` + 低 denoise 重绘，外科手术式修图——实测只换天色去火光、构图兵阵全保留；治错字旗/露馅，替代整张重 roll）；
  6. 插画升**每章 4 拍**（28 张/集，切换点更贴解说语义段；ep02 起写稿时按句子定拍）。
  - **纪年角标上移**：strip `yb` 140→124，年份 102→86，刻度下探缩短：角标与 contain 卡片模糊底只隔 3px 视觉粘连（用户报"重叠遮挡"），现留 ~20px 纸色呼吸带（像素验证）。r4 配方（28 张中文提示词 + 13 签 + 首拍基座）即秦汉线新标准。
  - **图解动画段已试产并否决(2026-10-13)**：ep01 s6 混编（插画+合围/翻牌图解动画）用户观感"质量变低"——图解帧动画与厚涂插画混切显廉价，**秦汉线维持全插画（`diagram` 节拍留作大明线既有能力，不在秦汉用）**；`mech_demo.html` 留作原语参考。
  - **节拍-句子对齐机制(工具 `src/mzx_story/align_beats.py`,渲染后必跑)**：按 `subtitles.srt` 逐句 cue 分组定拍窗，切换落句界；**首拍顶章头、末拍顶章尾（含单拍章全章覆盖）——矢量层彻底不露**（2026-10-14 用户定"放弃帧动画插入"：全部章节含收尾/彩蛋一律插画铺满，`painters` 矢量场景仅作无图兜底，成品中不可见；ep01 s8 矢量收尾已换 4 拍插画，s9 彩蛋统一 2 拍）。
  - **s9 尾声·趣闻(2026-10-13 用户定,每集标配)**：第 9 章讲一个正片外的有趣史料（选题由用户定调：要"内容自洽的冷知识"），叙事收尾后追加约 15s；ep00 = 商鞅名字的来历（卫鞅→公孙鞅→商鞅，军功爵的活案例），ep01 = 纸上谈兵是穿越成语（赵括无纸读竹简，成语定型晚到清代）；文案句长 ≤44 校验，1 拍插画 + 矢量小场景，改动需重配 s9 音频（指纹全量变化，prepare 全重跑约 8min/集）。
- **秦汉前传 ep00《商鞅变法》**(2026-10-11 出片，10-13 升 r4 完全体：32 张中文提示词 / 4 拍·章 / 首拍基座，成片 QC hard CER 1.96% PASS，NAS `临时-试听/秦汉前传`；`qh-00-shangyang.json` + `qh_painters_00.py`，本地渲染目录 `D:/qh-ep00`)：
  - 清晰度五件套首次落地：①纪年角标 + 朝代条（`vector_render` 新增 `_draw_era_chrome`，内容 JSON 声明 `era`/`year`/`year_val` 即启用，大明各集不带字段行为不变）②出场卡（首出场"名·职务"）③数量方块阵（`qh_painters` 的 `tally()`，编户齐民）④机制收尾卡 ⑤回调芯片（④⑤已于 2026-10-13 按用户要求**移除**——s8 改叙事收尾与大明一致：ep00 用 4 拍收尾插画[晨光咸阳/秦王按剑/铁骑东出/法典孤灯]，ep01 用矢量六国示意 + 互动提问；`takeaway`/`refs` 字段保留休眠不渲染）。
  - **`painters` 装载机制**：内容 JSON `"painters": "<py>"` 指向本集场景模块（`bind`/`skin`/`PAINTERS`/`CAMS` 约定），新系列免改 `vector_render` 本体；秦汉皮肤 = 竹纸青灰 + 朱砂 + 铜绿（`skin` 覆盖 `vr` 全局色，`Board` 方法定义期绑定的默认色仍需显式传参）。音色 `doubao-渊博小叔`（试播暂定）。字幕单句 ≤44 字是硬约束（超长句被 cue 截断，ch5 曾中招——写文案时逐句数）。

## B-roll 编排原则与分镜层

- 复用 `gpt_explainer.render` 的配音拼装/时间轴/字幕/探测管线；Pillow 逐帧流式喂 ffmpeg（15fps 绘制复制成 30fps），不落帧盘，成片在 D 盘临时目录。
- **B-roll 编排原则**(2026-09-12 讨论定)：**插画讲"人"，图解讲"势"**——插画保持连续铺满作画面主体；解说讲到地理移动/多方对峙/数字对比的段落，该段时间划给矢量图解（ep01 模式：`diagram` 段与插画段段级互斥、首尾相接、0.12×段长交叉淡化、同一羊皮纸色系，机制现成免改渲染）。图解段长驻 ≥20s，每集 0~4 个按内容定不硬凑；ep09~24（北京保卫战、庚戌之变、倭乱海防、三大征）天然多"势"段。
- **cast 人名标注**(用户定：AI 直接画进图里)：
  - broll 节拍加 `"cast": ["左·于谦", "右·朱祁钰"]`（位置前缀 左/中/右，单人可省），`generate.py` 对 `cast` 节拍去掉 `broll_style` 的 `no text` 约束、追加羊皮纸签 + 楷书墨字指令，**强制 ICU 后端**（SDXL 画不了中文）。
  - 生成后 RapidOCR 回读校验姓名全部命中（`rapidocr_onnxruntime`，`.venv-ocr` 自带），未命中自动重生成，连续 3 次失败不落正式文件名（渲染端缺图报错门禁拦截），末张留 `<name>.reject.png` 人工检查；manifest 记 `cast_check`。
  - **prompt 纪律**：多人节拍必须写服色 + 左右锚点（绯红官服居左/明黄龙袍居右），保证标注位置词与画面一致。**节拍 `at`/`hold` 顺序必须跟解说提及顺序对齐**（ep-09 s6 曾反排：字幕讲"王阳明重写战报"画面却是"再抓一遍"，用户指出；`av_qc` 的 `frame_manifest` 就是逐 4s 画面-字幕配对清单，排产后必须过一遍）。
  - 试稿实证(2026-09-12，`work/probe-cast-labels.py`)：`gpt-image-2` 中文姓名签 6/6 OCR 全命中、位置全对、羊皮纸签 + 红印章完全融入系列画风（含朱祁镇/朱祁钰兄弟同袍最难例）；OCR 门禁对繁体/错字不放过（`歷→历` 类错字必须重生成）。
- **B-roll 分镜层**(2026-09-10 用户定)：故事章节由 AI 分镜**连续铺满整章**（`broll:[{prompt,at,hold}]` 按解说句子节拍切分，段间 AI↔AI 交叉淡化，矢量层不再闪现）；**图解节拍** `{"type":"diagram","at","hold"}` 让矢量图解（地图/价格/战线）长驻整段解说时长、可读性优先；章节氛围背景板 `bg` 垫底 + 系列级 `broll_style` 前缀；`src/broll/generate.py` 批量生成（fingerprint 缓存，缺图渲染报错）。
  - **生图双后端**：本机 ComfyUI（WSL ROCm，SDXL，`127.0.0.1:8188`，零成本，服务丢了自动拉起）优先，ICU `gpt-image-2` 计费回退（`--backend`）；权重 `~/ComfyUI/models/checkpoints/sd_xl_base_1.0.safetensors`。
  - **大明演义系列定档纯 ICU 出图**（内容 JSON `broll_backend:"icu"`，用户定：ICU 额度不足即停止，不用本地模型降级——除非本地调教到 `gpt-image-2` 同等质量）。
  - **坑**：给 `cosy-gpu-venv` 装 ComfyUI 依赖必须 `grep -v -i '^torch'` 过滤并关键包 `--no-deps`，否则 pip 会把 CUDA 版 torch 顶掉 ROCm 版（踩过，修复脚本 `src/broll/restore_torch.sh`）。
  - **不加"AI 插画"角标**（用户定，视作水印）；**字幕单行**（cue ≤16 字、优先在 `，。：、` 断句整句显示不折行不截断，字幕带压缩到 168px，舞台加高到 912）。适用：历史故事线；新闻类（苹果速览）只用官方实拍图，引文/数据页不用 AI 图。

## 明朝故事线与毛选推演线

- **明朝故事线**(`src/mzx_story/vector_render.py`)：准确、生动的矢量动画图解——真实地理投影、角色服化道、镜头随叙事推进；统一 1920×1080 三段式版面（顶部信息区/中部内容舞台/底部字幕安全带），字幕和场景不得互相侵入。所有场景坐标使用最终像素，超采样只在渲染器内部执行；每章 8 个时间点抽样并输出 `layout_report.json`，通过布局门禁后才渲染成片。
  - **镜头语义** = 舞台窗口（中心 `cx,cy` + 缩放 `zoom`，窗口高 `700/zoom`），**每场镜头窗口必须覆盖本场全部内容**（曾因按 1080 取景把燕王标记整体裁掉）。人物头底必须搭在袍肩上（`hy=y-0.675h`）。多音字纠音字段 `tts_narration` 保留作兜底（如"静难之役"锁 `jìng nàn`），字幕仍显示正确写法。
  - **配音引擎已切 CV3**(2026-09-12 用户验收)：ep-08 CV3 版 QC PASS（纯 narration 原文零纠音，朱祐樘/斋醮 直读正确，整体 hard CER 3.01%），`prepare.py` 固定走 `cv3_generate_voice.py` + `endofprompt` 前缀，指纹含引擎标记（换引擎自动作废旧 parts）；其余集仍是 CV2 旧成品，重渲即转新链路；已知小瑕疵：ep-08 边防章一处"弘治"读偏（近似"红日"），`av_qc` 转写可复查。
  - **封面与音色**：封面用 `src/mzx_story/make_cover.py`（`gpt-image-2` 出图 + 本地合成标题，key 只读 `OPENAI_API_KEY`，原图按指纹缓存 + manifest）。音色固定 **`doubao-京腔侃爷`**（2026-09 用户定，写进内容 JSON `voice` 字段）。旧白板实现 `doodle_render.py` 与 ep05 试稿变体（auto/lightning）已于 2026-09-12 清理，需找回看 git 历史（提交 `ccedc96`）。
  - **Wan2.2 I2V 图生视频已彻底放弃**(2026-09-15 用户定)：ep16 全集 24 拍试产实证——纯环境动效段（云/雪/旗/物体）稳定，但人群动作段人物融合崩坏、特写人脸微融，提示词收敛 + fp16/cfg/VAE 调参也救不回扁平插画的风格适配性，回到静态插画渲染；`work/wan22_i2v.py` / `wan22_batch_ming1*.py` / `ming16_extract_frames.py` 及 `vector_render` 的 I2V 分支留作历史资产（按 `work/mzx_story_i2v_frames/<slug>/` 目录存在性触发，目录已删即休眠）。
  - **产物只留确定性资产**(2026-09-12 用户定；2026-10-13 渲染临时目录迁 C 盘固态 `C:\render-tmp\<slug>`，验完即删——HDD 只读不写，根治机械盘满载；成片 md5 对照 NAS 后删除)，NAS `临时-试听/明朝故事/` 是唯一成品归档（每集 32 张 broll 图在 `work/broll/<slug>/` 指纹缓存，可复渲）。
- **毛选推演线**(`src/mzx_series/render.py`)：战略批注风（米黄文件纸 + 红蓝推演色 + 印章），音色东方浩然；来源标注 + 原文引用角标的可信度体系每集必备。
- **重配与样片**：换音色/换文案 = 指纹变化：清 `<OUT>/tts_fingerprint.txt` 和 `parts` 后重跑 `prepare`；样片与音色小样归档 NAS `临时-试听/`，通过验收才进成品库。

## 发布前 QC 门禁(src/av_qc.py)

- 环境：`work/.venv-ocr`；ASR 回环校验——成品音频用本地 `faster-whisper`（`large-v3-turbo`，模型在 `work/models/faster-whisper-large-v3-turbo`）转回文字与 TTS 期望文本逐字比对。
- **门槛**：**hard CER**（剔除同音转写，只计异音替换 + 缺字）整体 **≤6%**、单章 **≤12%** 为 PASS，可疑错读带时间戳全量列出供复核；并输出逐帧"画面-字幕-节拍"配对清单（`frame_manifest`）供审片。
- **必须逐章音频单独转写**（整段转写的 whisper 长段会跨章串扰，CER 虚增到 30%+）；同音字替换（`静→靖`）是 ASR 正常选字，不计错。
- **whisper 静音尾段幻觉过滤**（`is_hallucination`，"请不吝点赞…明镜与点点"/"优优独播剧场 YoYo"等频道水印串）在拼 CER 前丢弃——ep-09 尾部 ~0.7s 静音曾幻觉出 19 字推广串，把该章 hard CER 顶到 16.9% 假 FAIL（ep-08 修复脚本 `BLACKLIST` 同源问题的前身）。
- **成片逐章尾句转写核对必做**(2026-09-12 教训)：`av_qc` 逐章转写的是原始 parts，测不到 `assemble+polish` 环节的损伤——ep08 s7"好生教导"被 polish 的停顿压缩从段尾一刀切剁成"要好生"（用户听出），波形互相关 + 成片局部转写才定位。根因：`_polish_frames` 停顿压缩对每个超长停顿 `audio[:len-超出]` 砍尾部，停顿越多的章被砍越多；已改为在停顿位置拼接收窄（回归测试 `tests/test_gpt_explainer_render.py`），ep08-cv3 重渲修复。诊断手法：ffmpeg 抽成片末段转写 + 原始件/成片互相关对齐切点。
