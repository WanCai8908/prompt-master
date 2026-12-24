# prompt-master · Prompt Skill

English / [简体中文](README.zh-CN.md)

Turn a vague picture in your head into a prompt a model understands and can reproduce reliably; fix a rough prompt into a clean one with no gaps, no filler, no contradictions.

**Bilingual**: the same prompt in Chinese, in English, or both — whichever you need. Image and video prompts default to English (more stable); text prompts follow the language you speak.

---

## What it is

A skill for your AI assistant, with four workflows:

- **Generate**: you describe a rough idea ("a yellow monster sitting on a treadmill"), it returns a polished, structured prompt you can paste straight into a model.
- **Optimize**: you paste a rough prompt; it diagnoses it item by item (what's missing, what's contradictory, what's filler, what's translationese), then returns a fixed version and explains every change and why.
- **Reverse-prompt from an image**: you paste an image; it analyzes it along nine dimensions and reverse-engineers a submittable prompt (English + Chinese), with fidelity notes, tunable parameters, and a negative prompt. For video, it works from the first frame / key frames.
- **Iterate & refine**: when the first render disappoints, it uses a delivery checklist to pick the single worst item, changes one variable at a time, compares against the previous version, and switches approach if three rounds show no improvement.

It covers both image and video, plus 7 more scenarios — copy/marketing, e-commerce, education, code/Agent, audio/music, 3D/design, daily office — and 12 major models: Seedance, Kling, Midjourney, Nano Banana / Gemini image, Veo, Sora, GPT image, Flux, Stable Diffusion, Runway, Luma, and Jimeng. It only writes prompts; it never calls a generation API and never generates images or videos for you.

## What it does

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

## Install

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

## The four workflows

**Generate**: describe the idea → the assistant asks the key questions (image or video, subject, style, model, ratio, language) → structured prompt (Chinese, English, or both) + a Chinese explanation.

**Optimize**: paste the original prompt → the assistant diagnoses it against the checklist (including Chinese/English checks) → optimized version + change notes. Parts that are fine stay untouched — optimization is not a rewrite.

**Reverse-prompt**: paste an image → the assistant analyzes it along nine dimensions (visible things written down, guesses marked as guesses) → reverse-engineered prompt (English + Chinese) + fidelity notes + tunable parameters + negative prompt. Video uses first / key frames.

**Iterate & refine**: first render disappoints → the assistant uses the delivery checklist to pick the single worst item → changes one variable at a time and compares with the previous version → switches approach after three unproductive rounds; keeps a reproducible version once finalized.

## Iron rules (summary)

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

## What's inside

```
prompt-master/
├── README.md                  English version (this file)
├── README.zh-CN.md            Chinese version
├── SKILL.md                   Main file: iron rules, four workflows (generate / optimize / reverse-prompt / iterate), structure cheat sheets, Chinese/English choices, common pitfalls
├── references/
│   ├── prompt-anatomy.md      Prompt anatomy: image 9 dimensions, video 7 dimensions, negative-word list, six universal templates, seven new scenarios
│   ├── image-reverse-prompt.md   Reverse-prompt checklist: what to look at and how to write it, dimension by dimension; on-image text handling, phrasing templates, common pitfalls, video reverse-prompting, delivery checklist
│   ├── model-guides.md        Per-model writing and taboos: 13 models (incl. Lyria 4 music) + Chinese/English choice table + transliteration notes
│   ├── optimization-checklist.md   Optimization checklist: 9-item quick check + 8 deep-check categories (incl. Chinese/English checks) + comparison tables
│   └── bilingual-glossary.md  Bilingual core glossary: visuals, lenses, lighting, styles, motion, emotions, scenes, audio, copy, code
├── examples/
│   └── sample-prompts.md      13 full examples (Chinese/English): image generation, image optimization before/after, video generation, marketing copy, e-commerce hero image, Agent instruction, reverse-prompt ×2, street-style template
└── scripts/
    └── check_prompt.py        Tool: checks a prompt's length, dimension coverage, vague words, negative words, on-image text language, language mixing, translationese
```

## Install on other tools

This skill uses the open SKILL.md standard (donated to the Linux Foundation on 2026-10-22). The content stays the same everywhere — only the install location differs.

| Tool | Install |
| --- | --- |
| Claude Code | `npx skills add WanCai8908/prompt-master` |
| Codex | Copy the skill folder to `.agents/skills/prompt-master/` in the project, or `~/.agents/skills/prompt-master/` for your user account |
| Antigravity | `npx skills add WanCai8908/prompt-master -a antigravity`, or copy to `.agents/skills/`; global: `~/.gemini/config/skills/` |
| Gemini CLI | Copy to `~/.gemini/skills/` or `~/.agents/skills/` |
| WorkBuddy | Copy the skill folder to `~/.workbuddy/skills/` and restart, or upload a ZIP from the sidebar "Expert-Skill Connector" |
| MarsCode | SKILL.md is not natively supported: add a pointer rule in `.marscode/rules/prompt-master.md` so it reads `skills/prompt-master/SKILL.md` on related topics |
| DeepSeek | No skill system of its own; plug the DeepSeek model into a host that supports skills (Claude Code / Codex, etc.) |

## Originality

All content in this skill is original writing. The methodology comes from public model usage experience and hands-on practice; every example prompt is newly written. Nothing is copied or reposted from any other skill or tutorial.

## License

MIT
