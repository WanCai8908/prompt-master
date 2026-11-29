# prompt-master · Prompt Skill / 提示词 skill

Turn a vague picture in your head into a prompt a model understands and can reproduce reliably; fix a rough prompt into a clean one with no gaps, no filler, no contradictions.

把脑子里模糊的画面，变成模型能看懂、能稳定复现的提示词；把手里粗糙的提示词，修成没有漏洞、没有废话、没有冲突的好提示词。

**Bilingual / 中英双语**：the same prompt in Chinese, in English, or both — whichever you need. Image and video prompts default to English (more stable); text prompts follow the language you speak. / 同一个提示词，按需出中文版、英文版，或中英各一份。图片、视频类提示词默认英文更稳；纯文字类按用户说的语言出。

---

## English

### What it is

A skill for your AI assistant, with four workflows:

- **Generate**: you describe a rough idea ("a yellow monster sitting on a treadmill"), it returns a polished, structured prompt you can paste straight into a model.
- **Optimize**: you paste a rough prompt; it diagnoses it item by item (what's missing, what's contradictory, what's filler, what's translationese), then returns a fixed version and explains every change and why.
- **Reverse-prompt from an image**: you paste an image; it analyzes it along nine dimensions and reverse-engineers a submittable prompt (English + Chinese), with fidelity notes, tunable parameters, and a negative prompt. For video, it works from the first frame / key frames.
- **Iterate & refine**: when the first render disappoints, it uses a delivery checklist to pick the single worst item, changes one variable at a time, compares against the previous version, and switches approach if three rounds show no improvement.

It covers both image and video, plus 7 more scenarios — copy/marketing, e-commerce, education, code/Agent, audio/music, 3D/design, daily office — and 12 major models: Seedance, Kling, Midjourney, Nano Banana / Gemini image, Veo, Sora, GPT image, Flux, Stable Diffusion, Runway, Luma, and Jimeng. It only writes prompts; it never calls a generation API and never generates images or videos for you.

### What it does

- **Image prompts**: nine dimensions, fully covered — subject, style, material, lighting, composition, lens, color, mood, quality words — in Chinese and English.
- **Video prompts**: seven dimensions, fully covered — subject motion, camera motion, pacing, transitions, first/last frames, audio, consistency — in Chinese and English.
- **Reverse-prompt from images**: analyze along nine dimensions, reverse-engineer a submittable prompt (English + Chinese), with fidelity notes, tunable parameters, and a negative prompt; video uses first / key frames. Only describes what is actually visible in the picture; transcribes any text in the image verbatim.
- **Iterate & refine**: workflow D + delivery checklist, one variable at a time; switch approach after three unproductive rounds; keep a reproducible version once finalized.
- **More scenarios**: copy/marketing, e-commerce, education, code/Agent, audio/music, 3D/design, daily office — each with its own structure and templates.
- **Optimization diagnosis**: a 9-item quick check + 8 categories of deep checks (missing dimensions, contradictions, vague words, negative words & filler, structure, dialogue & sound, reference images & characters, Chinese/English checks).
- **Negative prompts**: a dedicated section with common failure words and per-model wording.
- **Universal templates**: six ready-to-use templates — cinematic short, product shot, character consistency, marketing copy, Agent task instruction, e-commerce hero image — all in Chinese and English.
- **Model guides**: how to write for each of the 12 models, what to avoid, and whether Chinese or English prompts work better; anything uncertain is marked "check the latest official docs" — no invented parameters or version numbers.
- **Bilingual glossary**: `references/bilingual-glossary.md` — Chinese/English terms for visuals, lenses, lighting, styles, motion, emotions, scenes, audio, copy, and code, plus a translation-pitfall cheat sheet.
- **Tool**: `scripts/check_prompt.py` — checks a prompt's length, dimension coverage, vague words, negative words, on-image text language, language mixing, and translationese.

### Install

```bash
npx skills add WanCai8908/prompt-master
```

Then just say to your assistant:

- "Write me a prompt: an orange cat jumps from the windowsill onto the dinner table to steal a fish" — generates a structured prompt, Chinese and English by default.
- "Optimize this prompt: …" — diagnoses first, then returns an optimized version with change notes.
- "How do I write the prompt for this image?" (paste an image) — reverse-prompts with fidelity notes and tunable parameters.
- "Why does this prompt keep failing?" — explains the problem first, then gives a fixed version.
- "Write it for Seedance / Kling / Midjourney" — follows that model's conventions.
- "Write me copy that sells a thermos" — uses the marketing copy template.
- "Write a task instruction for a coding assistant" — uses the Agent task instruction template.

### The four workflows

**Generate**: describe the idea → the assistant asks the key questions (image or video, subject, style, model, ratio, language) → structured prompt (Chinese, English, or both) + a Chinese explanation.

**Optimize**: paste the original prompt → the assistant diagnoses it against the checklist (including Chinese/English checks) → optimized version + change notes. Parts that are fine stay untouched — optimization is not a rewrite.

**Reverse-prompt**: paste an image → the assistant analyzes it along nine dimensions (visible things written down, guesses marked as guesses) → reverse-engineered prompt (English + Chinese) + fidelity notes + tunable parameters + negative prompt. Video uses first / key frames.

**Iterate & refine**: first render disappoints → the assistant uses the delivery checklist to pick the single worst item → changes one variable at a time and compares with the previous version → switches approach after three unproductive rounds; keeps a reproducible version once finalized.

### Iron rules (summary)

1. Don't change the user's core intent: subject, event, ending — the user decides.
2. Only write what the camera can see; anything off-screen becomes a visible effect or a sound.
3. Don't use negative words for states: to remove something, write the positive state or delete the sentence.
4. Dialogue uses only the user's exact words — not one word invented.
5. Text inside the image uses exactly one language.
6. Never invent model parameters or version numbers; when unsure, write "check the latest official docs".
7. Parameters (duration, ratio, resolution) don't go in the prompt text — set them in the generation settings.
8. Chinese and English stay in sync: templates, glossary, and examples are bilingual; abstract words are broken into visible elements before translating — never translate idioms or internet slang literally.

Full rules: see `SKILL.md`.

---

## 中文

### 这是什么

一个给 AI 助手用的 skill，四种用法：

- **生成**：用户说一个粗糙想法（“想要一张黄色小怪物坐在跑步机上的图”），输出打磨好的结构化提示词，直接粘贴到模型里就能用。
- **优化**：用户贴一段粗糙提示词，先逐项诊断（缺了什么、哪里矛盾、哪些词是废话、有没有翻译腔），再给出修好的版本，并写清每处改了什么、为什么改。
- **识图反推**：用户贴一张图，按图片九维逐项分析，反推出可直接提交的提示词（英文版 + 中文版），附还原度要点、可调参数和否定提示词；视频用首帧 / 关键帧反推。
- **迭代打磨**：第一版生成效果不满意时，先按成片验收清单圈出最不满意的一项，一次只改一个变量，改完对比上一版再决定下一步；三轮没起色就换打法。

图片和视频两条线都覆盖，再扩到识图反推、文案/营销、电商、教育、代码/Agent、音频/音乐、3D/设计、日常办公 7 个新场景，适配 Seedance、Kling、Midjourney、Nano Banana / Gemini 图像、Veo、Sora、GPT 图像、Flux、Stable Diffusion、Runway、Luma、即梦等 12 个主流模型。只写提示词，不调用任何生成接口，不替用户生成图片或视频。

### 能干什么

- **图片提示词**：按九维写全——主体、风格、材质、光线、构图、镜头、色彩、氛围、画质词，中英对照。
- **视频提示词**：按七维写全——主体运动、镜头运动、时间节奏、转场、首尾帧、音频、一致性，中英对照。
- **识图反推**：贴一张图，按九维逐项分析，反推出可直接提交的提示词（英文版 + 中文版），附还原度要点、可调参数和否定提示词；视频用首帧 / 关键帧反推。只描述画面里看得见的东西，不编造看不见的细节；画面里的文字原样转录。
- **迭代打磨**：工作流 D + 成片验收清单，一次只改一个变量，三轮没起色就换打法，定稿后留好能复现的版本。
- **更多场景**：文案/营销、电商、教育、代码/Agent、音频/音乐、3D/设计、日常办公，各有结构和模板。
- **优化诊断**：9 项快速检查 + 8 类细查（缺失维度、矛盾描述、模糊词、否定词与废话、结构问题、对白与声音、参考图与角色、中英专项检查）。
- **负向提示词**：单独一节，含常见翻车词和分模型写法。
- **万能模板**：六个直接套用的模板——电影感短片、产品图、角色一致性、营销文案、Agent 任务指令、电商商品主图，全部中英对照。
- **模型指南**：12 个模型怎么写、忌讳什么、中文还是英文提示词更好，不确定的地方标明“以官方最新文档为准”，不编参数、不编版本号。
- **中英对照词表**：`references/bilingual-glossary.md`，画面、镜头、光线、风格、动作、情感、场景、音频、文案、代码常用词中英对照，附翻译避坑速查。
- **小工具**：`scripts/check_prompt.py`，检查一段提示词的长度、维度覆盖、模糊词、否定词、画面内文字语言、语言混用和翻译腔。

### 安装使用

```bash
npx skills add WanCai8908/prompt-master
```

装好后直接对助手说：

- “帮我写个提示词：一只橘猫从窗台跳上餐桌偷小鱼”——按生成工作流出结构化提示词，默认中英各一份。
- “优化一下这段提示词：……”——先诊断，再给优化版和改动说明。
- “这张图的提示词怎么写？”（贴一张图）——按工作流 C 识图反推，附还原度要点和可调参数。
- “这段提示词为什么出图总翻车？”——先讲问题，再给修好的版本。
- “用 Seedance / Kling / Midjourney 写”——按对应模型的写法来。
- “帮我写个卖保温杯的文案”——按营销文案模板出。
- “给编程助手写个任务指令”——按 Agent 任务指令模板出。

### 四条用法

**生成**：说清想法 → 助手问清关键项（图片还是视频、主体、风格、模型、比例、语言）→ 输出结构化提示词（中文、英文或中英各一份）+ 中文说明。

**优化**：贴上原提示词 → 助手按检查清单逐项诊断（含中英专项检查）→ 输出优化版 + 改动说明。没有问题的部分不动，优化不是重写。

**识图反推**：贴一张图 → 助手按九维逐项分析（看得见的写，推测的标明）→ 输出反推出的提示词（英文版 + 中文版）+ 还原度要点 + 可调参数 + 否定提示词。视频用首帧 / 关键帧反推。

**迭代打磨**：第一版生成效果不满意 → 助手按成片验收清单圈出最不满意的一项 → 一次只改一个变量，改完对比上一版 → 三轮没起色就换打法，定稿后留好能复现的版本。

### 铁律（摘要）

1. 不改用户的核心意图：主体、事件、结局，用户说了算。
2. 只写镜头能看到的；画面外的东西写成可见效果或声音。
3. 状态不用否定词：想去掉什么，写正面状态或删句。
4. 对白只能用用户原话，一个字都不能编。
5. 画面里的文字只用一种语言。
6. 不编造模型参数和版本号，不确定的写“以官方最新文档为准”。
7. 参数（时长、比例、分辨率）不进提示词正文，在生成设置里定。
8. 中英同步：模板、词表、例子中英对照；抽象词先拆成可见元素再翻，不直译成语和网络梗。

完整规则见 `SKILL.md`。

---

## What's inside / 目录结构

```
prompt-master/
├── README.md                  This file / 仓库首页（本文件）
├── SKILL.md                   Main file: iron rules, four workflows (generate / optimize / reverse-prompt / iterate), structure cheat sheets, Chinese/English choices, common pitfalls / 主文件：铁律、生成 / 优化 / 识图反推 / 迭代打磨四个工作流、结构速查、中英取舍、常见坑
├── references/
│   ├── prompt-anatomy.md      Prompt anatomy: image 9 dimensions, video 7 dimensions, negative-word list, six universal templates, seven new scenarios / 提示词结构拆解：图片九维、视频七维、负向词表、六个万能模板、七个新场景
│   ├── image-reverse-prompt.md   Reverse-prompt checklist: what to look at and how to write it, dimension by dimension; on-image text handling, phrasing templates, common pitfalls, video reverse-prompting, delivery checklist / 识图反推检查清单：九维逐项“看什么、怎么写”、画面内文字处理、表述模板、常见坑、视频反推、交付自检表
│   ├── model-guides.md        Per-model writing and taboos: 12 models + Chinese/English choice table + transliteration notes / 各模型写法与忌讳：12 个模型 + 中英取舍总表 + 转译要点
│   ├── optimization-checklist.md   Optimization checklist: 9-item quick check + 8 deep-check categories (incl. Chinese/English checks) + comparison tables / 优化检查清单：9 项快查 + 8 类细查（含中英专项检查）+ 对照表
│   └── bilingual-glossary.md  Bilingual core glossary: visuals, lenses, lighting, styles, motion, emotions, scenes, audio, copy, code / 中英对照核心词表：画面、镜头、光线、风格、动作、情感、场景、音频、文案、代码
├── examples/
│   └── sample-prompts.md      8 full examples (Chinese/English): image generation, image optimization before/after, video generation, marketing copy, e-commerce hero image, Agent instruction, reverse-prompt ×2 / 8 个完整例子（中英对照）：图片生成、图片优化对比、视频生成、营销文案、电商主图、Agent 指令、识图反推 ×2
└── scripts/
    └── check_prompt.py        Tool: checks a prompt's length, dimension coverage, vague words, negative words, on-image text language, language mixing, translationese / 小工具：检查提示词长度、维度覆盖、模糊词、否定词、画面内文字语言、语言混用、翻译腔
```

## Install on other tools / 跨平台安装

This skill uses the open SKILL.md standard (donated to the Linux Foundation on 2026-10-22). The content stays the same everywhere — only the install location differs.

本 skill 用的是开放标准 SKILL.md 格式（2026-10-22 已捐给 Linux 基金会），内容不用改，各家只是安装位置不同：

| Tool / 工具 | Install / 安装方法 |
| --- | --- |
| Claude Code | `npx skills add WanCai8908/prompt-master` |
| Codex | Copy the skill folder to `.agents/skills/prompt-master/` in the project, or `~/.agents/skills/prompt-master/` for your user account / 把 skill 文件夹拷到项目 `.agents/skills/prompt-master/`，或用户级 `~/.agents/skills/prompt-master/` |
| Antigravity / 反重力 | `npx skills add WanCai8908/prompt-master -a antigravity`, or copy to `.agents/skills/`; global: `~/.gemini/config/skills/` / 或拷到 `.agents/skills/`；全局 `~/.gemini/config/skills/` |
| Gemini CLI | Copy to `~/.gemini/skills/` or `~/.agents/skills/` / 拷到 `~/.gemini/skills/` 或 `~/.agents/skills/` |
| WorkBuddy （腾讯） | Copy the skill folder to `~/.workbuddy/skills/` and restart, or upload a ZIP from the sidebar "Expert-Skill Connector" / 把 skill 文件夹拷到 `~/.workbuddy/skills/` 后重启，或打 ZIP 从侧边栏“Expert-Skill Connector”上传 |
| MarsCode / 豆包 | SKILL.md is not natively supported: add a pointer rule in `.marscode/rules/prompt-master.md` so it reads `skills/prompt-master/SKILL.md` on related topics / 不原生支持 SKILL.md：在 `.marscode/rules/prompt-master.md` 里加一行指针规则，让它在相关话题时读 `skills/prompt-master/SKILL.md` |
| DeepSeek | No skill system of its own; plug the DeepSeek model into a host that supports skills (Claude Code / Codex, etc.) / 没有自己的 skill 系统；把 DeepSeek 模型接进 Claude Code / Codex 等支持 skill 的宿主里用 |

## Originality / 原创声明

All content in this skill is original writing. The methodology comes from public model usage experience and hands-on practice; every example prompt is newly written. Nothing is copied or reposted from any other skill or tutorial.

本 skill 全部内容为原创编写。方法论来自公开的模型使用经验与实战总结，例子提示词均为全新编写；未复制、搬运任何其他 skill 或教程的原文。
