# AI UGC Realism Skill

A reusable agent skill for generating photorealistic, phone-shot UGC-style AI videos: unboxings, product reveals, and everyday moments that look filmed by a person in the room instead of rendered by a model.

一套可复用的 Agent Skill，用来生成以假乱真的手机 UGC 风格 AI 视频：拆箱、产品展示、日常瞬间，看起来像真人在现场随手拍的，而不是模型渲染的广告。

## What is inside

- `SKILL.md` — the skill itself: the six realism rules, the character-sheet and product-reference workflow, and the ten-block prompt structure. Any video agent can read this file and follow it.
- `references/prompt-template.md` — a fill-in ten-block prompt skeleton plus a worked example.
- `skill.yaml` — descriptor for Muse-style skill loaders.

## Use it with your agent

Point your agent at this repository and tell it to follow `SKILL.md` before generating video. For agents that load skills from a folder, clone the repo into your skills directory:

```bash
git clone https://github.com/ESRHENG/ai-ugc-realism-skill.git
```

Or fetch the raw skill file directly:

```bash
curl -O https://raw.githubusercontent.com/ESRHENG/ai-ugc-realism-skill/main/SKILL.md
```

The method is model-agnostic. It works with any text/image-to-video model that accepts reference images and native audio (Muse Video, Kling, Seedance, Veo, Runway, and similar). Your agent should verify the provider's actual field names for aspect ratio, duration, audio, and reference images before submitting a paid job.

## The method in one paragraph

Most AI UGC looks fake because the person, light, and background are all too perfect: an ad pretending to be a phone video. This skill fixes that with six rules applied at once: nobody performs for the camera, the operator makes concrete mistakes (focus hunting, zoom overshoot, framing lag), appearance is specific and lived-in, the background keeps its clutter, sound belongs to the room, and identity is locked with a character sheet. The prompt is written in ten ordered blocks, from documentary opening to an unfinished ending.

## Disclosure

Photorealistic synthetic UGC can mislead viewers. If a clip promotes a product, disclose that it is AI-generated. Realism is a craft choice, not a license to fake testimonials.

## Author

Optimized and maintained by Keane ([@esrhengwu](https://x.com/esrhengwu) on X, [@ESRHENG](https://github.com/ESRHENG) on GitHub). This is his optimized, agent-ready version of the method: restructured into a reusable skill with a character-sheet workflow, a ten-block prompt template, and provider-agnostic generation guidance, tested end to end with a real 6-second generation.

## Credit

Method distilled and rewritten from a public tutorial by Billel ([@billelxyz](https://x.com/billelxyz/status/2134231591895322866)), "AI Realism using Muse 2 (FULL GUIDE)". This repository is an original, agent-ready write-up of the technique, not a copy of the article, and is not affiliated with the author.

## License

MIT. Use it, fork it, ship videos with it.
