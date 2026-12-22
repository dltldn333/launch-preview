# Type system

One system for the whole site: landing page, storyboards and docs. Without it, sizes pile up. A finished preview once had 24 different sizes and 5 weights, and no screen looked related to the next. `assets/example-site.html` already carries the tokens below, so pick a role and never write a new pixel value.

## Fonts

- **Two families at most.** One for all text, one monospace for code. The default per language is in "Language settings" in `conti-format.md` (Korean: Pretendard). Code: JetBrains Mono.
- **The monospace font is only for code and commands.** Scene numbers, times and captions use the text font with `tabular-nums`. In Korean, Japanese and Chinese a sentence in a monospace font gets wide gaps between words.
- If the user has a brand typeface, use it for everything.
- A concept may bring its own headline font. Use it only for `display` and `figure`, check that it has every character of the user's language, and check that its license allows web use.

## Roles

Sizes are wide screen / 860px and below.

| Role | Size | Weight | Use |
|---|---|---|---|
| `figure` | 80 / 52 | 600 | The one number the page wants remembered |
| `display` | 56 / 36 | 600 | Hero headline and closing headline |
| `title` | 40 / 30 | 600 | Every landing section heading, docs title |
| `heading` | 24 / 20 | 600 | Item names, docs groups, our product's bar in a diagram |
| `lead` | 19 / 17 | 400 | The description under a heading. Spoken lines in the storyboard use this size at 600 |
| `body` | 16 | 400 | Text, buttons, docs items. Buttons and item names at 600 |
| `label` | 14 | 500 | Diagram labels, table heads, scene descriptions, menus |
| `tiny` | 12 | 400 | Only inside diagrams and mock screens. Never for a sentence someone has to read |

- Three weights: 400 to read, 500 for labels, 600 for headings and buttons. No 700 or 800. Order comes from size and color.
- Three text colors: dark for headings, medium for descriptions, faint for labels.
- One landing section uses at most four roles. If two things need telling apart and share a role, change color or space, not size.
- Code takes its size from the same roles and changes only the font.

## Tokens

```css
:root{--fs-figure:80px;--fs-display:56px;--fs-title:40px;--fs-heading:24px;--fs-lead:19px;--fs-body:16px;--fs-label:14px;--fs-tiny:12px;
--lh-head:1.25;--lh-read:1.6;--lh-code:1.8;--tight:-.03em}
@media (max-width:860px){:root{--fs-figure:52px;--fs-display:36px;--fs-title:30px;--fs-heading:20px;--fs-lead:17px}}
:root:lang(en),:root:lang(es){--lh-head:1.12}
:root:lang(ja),:root:lang(zh){--lh-head:1.35;--lh-read:1.75;--tight:0}
```

- `--tight` is letter spacing for `heading` and larger. Smaller text keeps normal spacing.
- Narrow screens shrink through the tokens. Do not override a font size in a media query.
- The Korean values were checked on a finished site. The English, Spanish, Japanese and Chinese values are starting points, so look at the headlines and adjust the tokens, not single elements.
- A Spanish or English headline may run longer. If `display` breaks into more than three lines, shorten the line first, then lower the token.

## Check

- Search the finished file for `font-size:` followed by a number. There should be none.
- Open all three tabs, and every storyboard template, wide and at 390px. No text cut off, no storyboard that scrolls.
