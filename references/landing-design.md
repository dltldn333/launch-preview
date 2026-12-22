# Landing page design

Read this after drawing out the sources and before building the site. There are two goals: remove the look of something AI made, and make the page recognizable as this product even with the name covered. A screen that is merely clean and would suit any product is a failure. A version in Toss blue (#3182F6) with rounded white cards was redrawn for exactly that reason.

## Ask first

The user chooses the concept and the colors before anything is built. Ask one at a time, concept first, then color, in the user's language.

### Asking about the concept

1. Think of about six worlds for the product. Take one each from the name or the metaphor in A1, a day in the user's life, the order in which the product works, and the objects that change hands.
2. Keep only the three or four that are furthest apart. Different colors alone are the same concept. At least three of these must differ: world, graphic technique (section 3), feel of the type, brightness. One of them may be type only, with no pictures.
3. For each candidate, fill in "The direction in five lines" below and make a first screen. Use the same sources for headline and buttons in all of them. If the copy differs, people choose the copy rather than the design.
4. Put them side by side on one page, with only this much text for each.

```
1. [Concept name] (recommended)
Picture: [what the first screen shows, one line]
Feel: [two or three concrete words]
Why it fits: [what makes it right for this product, one line]
Drawback: [one weak point, one line]
```

Recommend only one and say why. Do not call them all good. Names that suit anything, like "clean" or "modern", do not help anyone choose. Use names people can picture, like "a sky in square dots" or "a pilot's weather chart".

### Asking about color

Leave the chosen concept's first screen as it is, change only the palette, and show three. Redraw the scene in each palette, since dots and lines change character with their colors. Do not just list color names. Show the colors applied to the screen together with swatches.

| Role | Where it is used |
|---|---|
| Ground | Quiet sections |
| Scene | The hero and the sections that carry the color |
| Text | Headings, buttons |
| Faint text | Descriptions |
| Accent | One meaning only. Write that meaning in one line |

- The three palettes must clearly differ in brightness or temperature. Three blues are not a choice.
- Make one the most natural colors of that world, and one that goes against expectation.
- Measure text contrast before showing them. Fix any palette below 4.5:1 first.
- If a palette matches the signature color of a famous product, the page will look like that product. Say so if it does.

### How to ask

- Show the screens first, then ask. If the asking tool has a preview slot, put a summary of each candidate there too.
- Put a name and a one-line description in each option, so the question can be answered on its own. The recommendation comes first.
- If the answer is "none of these", ask just one thing, what bothers them, and come back with new candidates without it.

## 1. The direction in five lines

Write these for each concept candidate. Record the chosen one under "Design direction" in `sources.md` with its color values. Take it from what the product does, not from trends.

- **Product:** what it does for whom. One sentence.
- **Character:** two or three concrete words. "Clean, modern, sleek" fit every product, so do not use them.
- **World:** the place or material the product lives in. If the name or A1 has a metaphor, start there. The tint of the ground, the accent and the pictures all come from here.
- **Scenes:** the one or two places (three at most) that get the color and the effort. Leave the other sections quiet.
- **Mark:** one small device only this product has.

If the user has a logo, a set brand color or a typeface, that comes first. Put the logo in the top bar as it is, and check it on both the light ground and the colored scene. If it disappears on one of them, ask for a second version instead of recoloring it.

## 2. Color

- Ground, lines and text share one set of neutrals with a slight tint of the world. Three levels of text are enough: dark, medium, faint.
- There is one accent, and it has **one meaning**. For a product in a stack, use it only where our product sits. Spread over buttons, links and numbers, it stops meaning anything. Use the dark text color there.
- If you need several colors, keep them inside a scene.
- Text contrast exceeds 4.5:1. Always measure white text on an accent button and faint gray descriptions.
- No bleeding color backgrounds, gradient text, glowing shadows or blurry blobs of color.
- Keep one ground throughout and invert it only in the scenes.

## 3. Making the scenes

- In the hero, run one scene of the world edge to edge and set the headline in a calm part such as empty sky. Put the product picture on top. Decoration without a visible product is not acceptable.
- Reuse the same world in the hero, middle and end, changing the time of day or the angle. Each scene must match what its section says. A night scene belongs to the section about what happens at night.
- Make scenes as graphics in one technique, from the list below. Do not reach for photos. Stock photos behind the hero, night and closing sections were rejected as indiscriminate: they look good and belong to nobody.
- The other extreme fails too. Clouds and a sun drawn from a few overlapping circles were rejected as tacky. The difference is in the light and the detail, not in whether code drew it.
- One technique for the whole page. Never mix dots with a photo, or halftone with flat illustration.
- Use a paid image tool only after showing the prompt and the price and getting permission.
- On narrow screens, drop props that cover text or the product picture first.

### Choosing the technique

Pick the one that suits the world, and offer different ones as concept candidates.

| Technique | What it is | Feels | Suits |
|---|---|---|---|
| Dither | Square dots in 3 or 4 colors, ordered pattern, dots 3-4px large | Crisp, playful, computer-like | Developer tools, games, anything proud of being software |
| Halftone | One ink on paper, tone made only by dot size, grid at 45° | Printed, calm, editorial | Writing, knowledge, shops, brands with a story |
| Contour lines | Thin lines at even steps of a field: weather charts, terrain, sound | Precise, technical, quiet | Data, monitoring, navigation, infrastructure |
| Hatching | Faces filled with parallel lines at different angles | Drafted, engraved | Objects, hardware, craft |
| Glyphs | A picture made of characters | Raw, terminal | Command-line tools |

### Making it look good

1. **Compute the light, then turn it into dots or lines.** Build a gray picture first, with a volume, one light direction and shadows, and convert it last. Dots sprinkled by hand or plain gradients turned into dots look cheap. A short script (Python with numpy and Pillow, or canvas) is enough.
2. **Give the scene one subject.** An object from the world, large, drawn in the same technique (a paper plane, an instrument, a tool). Texture alone is wallpaper.
3. **Few colors.** 2 to 4 in the scene, taken from the palette. The accent keeps its one meaning and stays out of the scene.
4. **Leave the text its space.** Behind headlines and descriptions, dots and lines thin out to nothing or drop to a tone close to the ground. Do not rescue legibility with a dark overlay. Measure contrast against the lightest and the darkest dot under the text.
5. **Separate the subject from its ground.** If both have the same tone, give the subject a one-dot outline, or fill it with the ground color before drawing its dots.
6. **Keep the dots sharp.** Export dither at one pixel per dot and enlarge it with `image-rendering: pixelated`. Export halftone and lines at twice the size. Make the image tile sideways, so wide windows need no stretching.
7. **Look at it at full size.** Natural shapes go wrong easily: clouds turned into cliffs, then into rocks, before they read as clouds. Show it to the user only once it reads at a glance.
8. **Use it in two or three places at most.** Hero, and one or two scenes that repeat the same world. The sections between stay plain.

### When a photo is right

Only when the real thing is the content: the actual product, place, food or person, or when the user asks for photos. Prefer the user's own. For free ones, use sources that allow commercial use, check the terms on the photo's own page, avoid recognizable people and other companies' products, name the file, source and size and get permission before downloading, and record it in `sources.md`.

## 4. Type

- Sizes, weights and fonts come from the eight roles in `type-system.md`, on the landing page, storyboards and docs alike. Never write a pixel size.
- Hero and closing headline `display`, every section heading `title`, descriptions `lead`, one big number `figure`.
- Long headings read better left-aligned. Break lines where the meaning breaks, never inside a phrase.
- Set numbers in figures of equal width (`tabular-nums`).
- Fonts and line breaking per language are in "Language settings" in `conti-format.md`.

## 5. Spacing and shape

- Spacing in multiples of 4. Between sections, 96-128px on wide screens and 80-88px on phones.
- Spacing inside a group is smaller than between groups. Align the left edges of headings, cards and tables on one line.
- Corners: buttons 8-10px, cards 12px, large panels 16px. Do not round everything into pills. Inner corners are smaller than outer ones.
- No cards inside cards. If a thin line and some space can separate things, skip the card.
- No emoji. Icons only where they mean something, all from one set.
- A dashed line has one meaning only (can be attached, or is switched off).

## 6. Motion

- One movement that explains what passes between things is enough. It plays once and stops.
- Drop floating decorations, breathing lights and cards that fly in on scroll. Text that appears only on scroll shows as an empty screen when someone scrolls fast.
- With motion turned off (`prefers-reduced-motion`), show a still picture.

## 7. Questions after building

1. Would the screen still make sense with another product's name on it? If so, push the world and the scenes further.
2. Does each screen have one thing the eye goes to first?
3. Does the accent carry only one meaning?
4. At widths 1440, 1280, 800 and 390, is anything overflowing, overlapping or breaking oddly?
5. Can someone tell what the product does from the first screen alone?

## Numbers measured from 100 pages

Counted from screens captured on 2026-12-22. They show what is common, not what sells better.

| Measured | Result |
|---|---|
| Share of the first screen in strong color | Median 1.8%. The top quarter has 8.3% or more |
| Number of colors on the first screen | None or one on 76 pages |
| Page ground (91 readable) | Dark 47, light 44. Pure white or pure black on 58 |
| How often the ground inverts (estimated from descriptions) | Never on 33, in one place on 26 |
| Hero heading size | Median 60px, half of them 54-72px |
| Number of section heading sizes (94 readable) | Three or fewer on 80 |

Most pages use very little color. The few that stay in memory do the opposite and pour color into one scene: Railway (044) reusing a mountain landscape in the hero and at the end, Bun (060) going all in on a single pink, Sentry (071) filling the first screen with one picture. Hence the default here: quiet everywhere else, everything into one or two scenes.

---

Some of the design rules are shortened and adapted from the unslop skill by Damir Sokolovsky ([@heydamir](https://x.com/heydamir)), CC BY 4.0.
