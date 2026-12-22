# Storyboard format

## Choosing the flow

Flows come from the eight templates in `flow-templates.md`, drawn from a scene-by-scene look at 60 real shorts that introduce tools and apps (36 YouTube, 24 TikTok).

1. Launch announcement
2. Task demo
3. Walkthrough
4. News brief
5. Concept explainer
6. Story
7. List
8. Maker story

The role of each scene and the blanks in its line are in that file too. The role part of a scene's meta line uses the template's role name, for example "S2 · 0:05 · feature 1 + so what", in the user's language.

## Make all eight

- Make storyboards for all eight presets. Fill the lines from `sources.md`. Do not invent anew for each preset.
- If a scene needs a source that is a gap, do not remove the scene.
  - Leave the screen empty with only a dashed border.
  - Add the empty source at the end of the meta line, like `· gap E4`.
  - In the line slot, write only what is missing, like "(gap: four neighbors and our one-line difference)".
- ⑥ Story has four versions. Make the one with the most sources filled, and name the version in the meta line.

### Layout

At the top of the storyboard tab, put a row of chips for choosing among the eight presets, and below it show only the chosen preset's deck of scenes. It works with CSS alone, the same way the tabs switch.

- Give the decks `id="deck-p1"` to `"deck-p8"`.
- Scene ids start with the preset number, like `p1-s1`. The previous and next arrows and the dot links point to these ids.
- Put an `<i class="gap"></i>` dot on the chip of a preset that has gaps.

```html
<div class="view view-cards">
  <input class="pin" type="radio" name="preset" id="p1" checked>
  <!-- p2 to p8 look the same -->
  <div class="presets">
    <label for="p1">① Launch</label>
    <label for="p4">④ News brief<i class="gap"></i></label>
    <!-- all eight -->
  </div>
  <div class="deck" id="deck-p1">
    <section class="slide" id="p1-s1" aria-label="① Scene 1 / 6">…</section>
  </div>
  <!-- deck-p2 to deck-p8 -->
  <p class="hint">Swipe, or use the ← → keys</p>
</div>
```

```css
.pin{position:absolute;opacity:0;pointer-events:none}
.presets{display:flex;flex-wrap:wrap;justify-content:center;gap:6px;margin:0 auto 12px;max-width:960px}
.presets label{font-size:var(--fs-label);padding:6px 12px;border-radius:8px;color:var(--sub);cursor:pointer;white-space:nowrap}
.presets .gap{display:inline-block;width:6px;height:6px;border-radius:3px;background:#F04452;margin-left:6px;vertical-align:middle}
.deck{display:none}
#p1:checked ~ #deck-p1, #p2:checked ~ #deck-p2, #p3:checked ~ #deck-p3, #p4:checked ~ #deck-p4,
#p5:checked ~ #deck-p5, #p6:checked ~ #deck-p6, #p7:checked ~ #deck-p7, #p8:checked ~ #deck-p8{display:flex}
#p1:checked ~ .presets [for=p1], #p2:checked ~ .presets [for=p2], #p3:checked ~ .presets [for=p3], #p4:checked ~ .presets [for=p4],
#p5:checked ~ .presets [for=p5], #p6:checked ~ .presets [for=p6], #p7:checked ~ .presets [for=p7], #p8:checked ~ .presets [for=p8]{background:var(--ink);color:#fff}
```

- Replace the example site's `.deck` rule (`display:flex`) with the `.deck{display:none}` and selector rules above.
- The scene screen must shrink by the height of the chip row. In a narrow window the chips fold into two rows. With `.frame` at a height of `min(calc(100vh - 272px),540px)`, nothing scrolled even with two rows. Chip labels differ in length between languages, so check again that the storyboard tab does not scroll.
- When you add classes to the landing page, do not reuse the names of diagram classes (`.app`, `.pilot`, `.agent`, `.mini` and so on). If they clash, storyboard nodes pick up landing page styles and jump off the screen.

Change the arrow-key script so that it finds the visible deck and moves that one.

```js
document.addEventListener('keydown',function(e){
  if(!document.getElementById('t-cards').checked)return;
  if(e.key!=='ArrowRight'&&e.key!=='ArrowLeft')return;
  var d=[].find.call(document.querySelectorAll('.deck'),function(x){return x.offsetParent!==null});
  if(!d)return;
  d.scrollBy({left:(e.key==='ArrowRight'?1:-1)*d.clientWidth});e.preventDefault();
});
```

## Screen rules (all templates)

- Draw only diagrams: nodes, arrows, icons, text shown as faint lines, wireframe screens. Node labels stay at the level of a word.
- No headlines, sentences or spoken lines on the screen. Spoken lines live only in the script.
- The last scene may switch once to a background in the accent color. The rest are white.
- Reuse the diagram parts under `.dia` in `assets/example-site.html`.
  - `.node` (app / pilot / agent / bad / zero / ghost), `.ar` (arrow), `.pair`
  - `.chat`, `.ai`, `.cyc` + `.ret` (a loop that goes back), `.pc` (computer frame), `.mini` (app screen), `.cmds`

## Script rules (all templates)

The role names (`label`, `lead`) are text sizes from `type-system.md`.

```
S2 · 0:05 · feature 1 + so what   ← `label`, gray, `tabular-nums`. The role is the template's scene role
Screen                            ← gray label
Three agents, each in its own…    ← `label`, gray, thin divider below
Line                              ← gray label
"Each agent has its own folder…"  ← `lead` at 600, dark
```

- The labels ("Screen", "Line") are in the user's language, like everything else.
- Write lines as they are spoken aloud. One or two sentences per scene.
- For a version without speech (common in the task demo), use "On-screen text" instead of "Line", at most five words per scene.
- The whole runs 30 to 60 seconds. The medians in the real sample were about 55 seconds on YouTube and about 63 on TikTok. Estimate times from the reading speed in "Language settings" and say they are estimates.
- The number of scenes follows the template, mostly 5 or 6.

## Language settings

These apply to the whole site, not only the storyboards. The speeds are rules of thumb for estimating scene times, not measurements.

| Language | `lang` | Default font (when the design direction sets none) | Line breaking | Speech per second |
|---|---|---|---|---|
| Korean | `ko` | Pretendard | `word-break: keep-all` | 4-5 syllables |
| English | `en` | Latin stack below | default, `text-wrap: balance` on headlines | about 2.5 words |
| Japanese | `ja` | Noto Sans JP | `line-break: strict`. Break headlines by hand at phrases | 6-7 kana |
| Chinese | `zh-Hans` or `zh-Hant` | Noto Sans SC or TC | `line-break: strict`. Break headlines by hand at phrases | 4-5 characters |
| Spanish | `es` | Latin stack below | default, `text-wrap: balance` on headlines | about 2.5-3 words |

- Latin stack: `"Segoe UI", "Helvetica Neue", Arial, sans-serif`. Do not put `system-ui` first. On a computer set to Korean, Japanese or Chinese it picks that language's font, and Latin text comes out widely spaced.
- For any other language, use the same columns. Check that the font has every character, and set `dir="rtl"` for languages written right to left. Then arrows, the storyboard's left and right sides and text alignment need checking again.
- Set `lang` correctly even where the font looks right. Chinese and Japanese share characters whose shapes differ.
- Text length changes with the language. Spanish usually runs longer than English, Chinese and Japanese shorter. Check buttons, chips and node labels for overflow after filling in the real copy.
- Do not tighten letter spacing on Chinese or Japanese body text, and do not use italics for emphasis in Korean, Chinese or Japanese.
