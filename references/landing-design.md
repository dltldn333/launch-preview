# Landing page design

Read this after drawing out the sources and before building the site. There are two goals: remove the look of something AI made, and make the page recognizable as this product even with the name covered. A screen that is merely clean and would suit any product is a failure. A version in Toss blue (#3182F6) with rounded white cards was redrawn for exactly that reason.

## Ask first

The user chooses the concept and the colors before anything is built. Ask one at a time, concept first, then color, in the user's language.

### Asking about the concept

1. Think of about six worlds for the product. Take one each from the name or the metaphor in A1, a day in the user's life, the order in which the product works, and the objects that change hands.
2. Keep only the three or four that are furthest apart. Different colors alone are the same concept. At least three of these must differ: world, material of the pictures, feel of the type, brightness. One of them may be type only, with no pictures.
3. For each candidate, fill in "The direction in five lines" below and make a first screen. Use the same sources for headline and buttons in all of them. If the copy differs, people choose the copy rather than the design.
4. Put them side by side on one page, with only this much text for each.

```
1. [Concept name] (recommended)
Picture: [what the first screen shows, one line]
Feel: [two or three concrete words]
Why it fits: [what makes it right for this product, one line]
Drawback: [one weak point, one line]
```

Recommend only one and say why. Do not call them all good. Names that suit anything, like "clean" or "modern", do not help anyone choose. Use names people can picture, like "a sky above the clouds" or "a control tower board".

### Asking about color

Leave the chosen concept's first screen as it is, change only the palette, and show three. If the concept uses photos, the colors come from the photo, so pair photo and colors and show three pairs. Do not just list color names. Show the colors applied to the screen together with swatches.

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

If the user has a set brand color or typeface, that comes first.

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
- Make scenes from real photos. In order: images the user has, free photos cleared for commercial use, an image generation tool. Do not draw scenery such as clouds or mountains in code. Clouds made of overlapping circles were rejected as tacky. Draw in code only what is a figure to begin with: product structure, screens, tables.
- If no photo suits the world, do not force scenery in. Switch to a version with type and product pictures only.
- Use a paid image tool only after showing the prompt and the price and getting permission.
- On narrow screens, drop props that cover text or the product picture first.

### Choosing free photos

1. Look where commercial use is allowed: Unsplash (not the paid Unsplash+), Pexels, NASA, CC0 works on Wikimedia. Do not rely on the site's general terms alone. Check the terms again on the page of each photo you choose.
2. Search several times with words from the world, lay the candidates out on one sheet and choose by eye. If there are two or more scenes, group photos whose color, viewpoint and direction of light carry over.
3. Choose photos with empty space where the headline goes. If a horizon or a bright cloud crosses the text, move the crop or use another photo. Do not force legibility with a dark overlay.
4. Do not use photos with recognizable people or with other companies' logos or products.
5. Show candidates by loading them from the photo's address. After one is chosen, state the file name, source and size, get permission, and then download it. The site uses the downloaded file, scaled down.
6. Record the photographer, the photo's page and the terms in `sources.md`. Add a small credit in the footer even where it is not required.
7. Take the accent from a color inside the photo, or one that stands out clearly against it.

## 4. Type

- Hero 54-72px, section headings 36-56px. Keep one size for all section headings.
- Two or three weights (400, 500, 600). Build order from size and color, not from a heavy 800.
- Do not tighten the letter spacing of text smaller than 18px.
- Long headings read better left-aligned. Break lines where the meaning breaks, never inside a phrase.
- Set numbers in figures of equal width (`tabular-nums`).
- Fonts and line breaking per language are in "Language settings" in `conti-format.md`. Headline sizes were measured on English pages, so adjust them if the language runs longer or its characters are denser.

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
