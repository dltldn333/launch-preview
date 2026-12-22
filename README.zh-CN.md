# launch-preview

[English](README.md) · [한국어](README.ko.md) · **简体中文** · [日本語](README.ja.md) · [Español](README.es.md)

这是一个 Claude 技能：把还没做出来的产品当作已经发布，先用一个网页把发布时的样子做出来。目的是检验想法，不是做宣传。

它会先一次性整理出素材：一句话介绍、用户的痛点、提出的请求和得到的结果、产品的局限。然后用这些素材拼成一个有三个标签页的网站。

- **落地页：** 用这些素材拼成的发布页面。
- **分镜：** 八种短视频模板的逐镜画面和台词，来自对 60 条真实的工具和应用介绍短视频的分析。
- **文档：** 用户一步步使用产品的过程，以及文档目录。

填不上的素材会作为"空白"留在页面上。这些空白就是发布前要补的弱点。

## 语言

你用什么语言提问，预览就用什么语言。用中文提问，页面、台词和提问都是中文。想要其他语言，在请求里说明即可。

## 安装

macOS、Linux：

```bash
git clone https://github.com/dltldn333/launch-preview ~/.claude/skills/launch-preview
```

Windows（PowerShell）：

```powershell
git clone https://github.com/dltldn333/launch-preview "$HOME\.claude\skills\launch-preview"
```

## 使用

在 Claude Code 里描述你的想法，让它展示发布后的样子。

> 我想做一个拍小票就能算好 AA 制的应用。假设它已经发布了，做给我看看。

开始时会先问你有没有 Logo、PRD、界面截图之类的参考资料。有就照着来，没有就直接往下做。

制作页面之前，它会先给出几种概念和配色让你选。

## 目录

- `SKILL.md`：技能正文和工作步骤
- `references/source-brainstorm.md`：24 项素材、整理方法、文案规则
- `references/copy-ko.md`：输出韩语时额外参考的文案规则
- `references/landing-assembly.md`：挑选功能和卖点、版块顺序、不同情况下的布局
- `references/landing-design.md`：先询问概念和配色的方法、设计规则、用点和线制作画面（部分内容来自 unslop，CC BY 4.0）
- `references/type-system.md`：字体，以及落地页、分镜和文档共用的八种字号
- `references/conti-format.md`：分镜布局、画面和台词规则、各语言的设置
- `references/flow-templates.md`：八种短视频流程
- `references/shorts-analysis.md`：60 条短视频（YouTube 36 条、TikTok 24 条）的分析方法
- `references/docs-landing-analysis.md`：对比 100 个工具的文档和落地页得出的结果
- `references/docs-landing-tools.md`、`references/docs-landing/`：这 100 个工具的列表和逐个分析（分析为韩语）
- `assets/example-site.html`：包含三个标签页的完整示例（韩语）
- `assets/example-directions.html`：对比设计风格的示例（韩语）

技能正文和参考文档用英语编写。

## 许可证

[MIT](LICENSE)。`references/landing-design.md` 中改编自 Damir Sokolovsky 的 [unslop](https://x.com/heydamir) 的设计规则仍适用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)，请保留出处。
