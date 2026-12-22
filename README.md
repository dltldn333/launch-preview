# launch-preview

**English** · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [Español](README.es.md)

A Claude skill that treats a product you have not built yet as if it had already launched, and builds that launch as a single web page. The point is to test the idea, not to promote it.

It first brainstorms the raw material in one go: the one sentence, the pain, what you ask for and what comes back, the limits. It then assembles a site with three tabs.

- **Landing page:** a launch page assembled from that material.
- **Storyboards:** scene-by-scene screens and scripts for eight short-form video presets, drawn from an analysis of 60 real shorts introducing tools and apps.
- **Docs:** how people would use the product, step by step, and the outline of its documentation.

Anything that could not be filled stays on the page as a gap. The gaps are the weak spots to fix before you launch.

## Language

The preview comes out in the language you write in. Ask in Spanish and the page, scripts and questions are in Spanish. To get another language, say so in your request.

## Install

macOS, Linux:

```bash
git clone https://github.com/dltldn333/launch-preview ~/.claude/skills/launch-preview
```

Windows (PowerShell):

```powershell
git clone https://github.com/dltldn333/launch-preview "$HOME\.claude\skills\launch-preview"
```

## Use

Describe your idea in Claude Code and ask for the launch.

> I want to build an app that splits shared bills from a photo of the receipt. Pretend it already launched and show me.

It starts by asking whether you have reference material such as a logo, a PRD or screenshots. If you do, it works from that. If not, it goes straight on.

Before building the page, it shows a few concepts and color palettes and asks you to choose.

## What is inside

- `SKILL.md`: the skill itself, with the order of work
- `references/source-brainstorm.md`: the 24 sources, how to brainstorm them, rules for writing copy
- `references/copy-ko.md`: extra copy rules for Korean output
- `references/landing-assembly.md`: choosing features and selling points, section order, layout by case
- `references/landing-design.md`: asking about concept and color first, design rules, making scenes in dots and lines (partly from unslop, CC BY 4.0)
- `references/type-system.md`: fonts and the eight text sizes used across the landing page, storyboards and docs
- `references/conti-format.md`: storyboard layout, screen and script rules, language settings
- `references/flow-templates.md`: the eight short-form flows
- `references/shorts-analysis.md`: how the 60 shorts (36 YouTube, 24 TikTok) were analyzed
- `references/docs-landing-analysis.md`: what comparing the docs and landing pages of 100 tools showed
- `references/docs-landing-tools.md`, `references/docs-landing/`: the 100 tools and the notes on each (notes in Korean)
- `assets/example-site.html`: a finished example with three tabs (in Korean)
- `assets/example-directions.html`: an example of comparing style directions (in Korean)

## License

[MIT](LICENSE). The design rules adapted from [unslop](https://x.com/heydamir) by Damir Sokolovsky in `references/landing-design.md` stay under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), so keep that credit.
