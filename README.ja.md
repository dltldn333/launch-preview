# launch-preview

[English](README.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · **日本語** · [Español](README.es.md)

まだ作っていない製品を「もうリリースした」ことにして、そのときの姿を1枚のWebページで先に作ってみるClaudeスキルです。宣伝用ではなく、アイデアを検証するためのものです。

最初に、ひとことの紹介、困りごと、頼むことと返ってくる結果、限界といった素材をまとめて洗い出します。その素材で、タブが3つあるサイトを組み立てます。

- **紹介ページ:** 洗い出した素材で組み立てたリリースページ。
- **絵コンテ:** ショート動画の型8種類の、場面ごとの画面と台本。ツールやアプリを紹介する実際のショート動画60本を分析して選びました。
- **ドキュメント:** 製品を使う流れと、ドキュメントの目次。

埋められなかった素材は「空欄」としてページに残ります。その空欄が、リリース前に直すべき弱点です。

## 言語

依頼に使った言語で作ります。日本語で頼めば、ページも台本も質問も日本語になります。ほかの言語にしたいときは、依頼にそう書いてください。

## インストール

macOS、Linux:

```bash
git clone https://github.com/dltldn333/launch-preview ~/.claude/skills/launch-preview
```

Windows（PowerShell）:

```powershell
git clone https://github.com/dltldn333/launch-preview "$HOME\.claude\skills\launch-preview"
```

## 使い方

Claude Codeでアイデアを伝えて、リリース後の姿を見せてほしいと頼みます。

> レシートの写真から割り勘を計算するアプリを作りたい。もうリリースした前提で見せて。

最初に、ロゴやPRD、画面キャプチャなどの参考資料があるかを聞きます。あればそれに合わせ、なければそのまま進めます。

ページを作る前に、コンセプトと配色の案をいくつか見せて、選んでもらいます。

## 構成

- `SKILL.md`: スキル本体と作業の順番
- `references/source-brainstorm.md`: 24個の素材と洗い出し方、コピーのルール
- `references/copy-ko.md`: 韓国語で作るときに追加で読むコピーのルール
- `references/landing-assembly.md`: 機能と訴求ポイントの選び方、セクションの順番、場合ごとのレイアウト
- `references/landing-design.md`: コンセプトと色を先に聞く方法、デザインのルール、点と線で場面を作る方法（一部はunslop、CC BY 4.0）
- `references/type-system.md`: フォントと、ランディングページ・絵コンテ・ドキュメントで共通に使う8つの文字サイズ
- `references/conti-format.md`: 絵コンテの配置、画面と台本のルール、言語ごとの設定
- `references/flow-templates.md`: ショート動画の流れ8種類
- `references/shorts-analysis.md`: ショート動画60本（YouTube 36本、TikTok 24本）の分析方法
- `references/docs-landing-analysis.md`: ツール100個のドキュメントと紹介ページを比べた結果
- `references/docs-landing-tools.md`、`references/docs-landing/`: その100個の一覧とツールごとの分析（分析は韓国語）
- `assets/example-site.html`: タブが3つある完成例（韓国語）
- `assets/example-directions.html`: デザインの方向性を比べる例（韓国語）

スキル本体と参考資料は英語で書かれています。

## ライセンス

[MIT](LICENSE)です。`references/landing-design.md`のうち、Damir Sokolovskyの[unslop](https://x.com/heydamir)をもとにしたデザインのルールには[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)が適用されるので、出典の表示を残してください。
