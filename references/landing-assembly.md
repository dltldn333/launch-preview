# Assembling the landing page

The landing page is assembled from the sources in `sources.md`. Do not make up new copy. The storyboards use the same sources, so the videos and the page say the same thing.

The section order starts from the example site (`assets/example-site.html`) with three sections that came out of the presets added (how it works, comparison, who made it). The order itself is not backed by research. Layout inside a section follows "Layout by case", counted from 100 tools.

Order of work: layers → choosing features → selling points → charm points → sections and sources → layout by case → design direction (`landing-design.md`) → assembly → removing overlap. The numbers behind the rules on features, selling points and charm points, with examples by tool, are in sections 2, 6 and 7 of `docs-landing-analysis.md`.

All visible text is in the user's language, including section headings and gap boxes. English names in this file are labels for you.

## Layers

The "layer introduced" at the top of `sources.md` is the lead of every section. Before building, write the lead of each section's picture in one word, and rework any section that names another layer.

| Layer | How it appears | What not to do |
|---|---|---|
| Above (apps made with it) | A window and button without text. Its name is "app" | App names, data inside the app, stories about people using that app |
| Our product | In the middle, largest. Shows what it receives and what it passes on | |
| Below (what the product drives) | Real names only (Claude Code, Codex) | Claiming what they do as our merit |

- Even if the product cannot be seen, do not let something made with it stand in. Draw what passes between the layers (work, result, question, answer) and the states (on, off, waiting).
- In code, write arguments as "the work to do" rather than an invented task.
- Something made with the product may take the lead in one case only: it really exists, and the user asked to include it.

## Choosing features

A feature with a large share of the docs does not automatically get shown large. List every feature from C1, C2, C5 and the docs contents, and ask from the top.

1. Can someone hearing about it for the first time see why it is good without trying it? If not, drop it.
2. Is it a reason to choose the product, or something you do after choosing? Settings, operations, permission tables, migration and API material go to the docs.
3. Is it a word people have to learn? Drop names of structures and syntax, and say only what they make possible.
4. Does it clash with A1? Leave it out of the upper part. But put any condition that could cost the user right next to that feature or in the limits section.
5. Do other tools all have it? Mention the name only, or drop it.

Sort what remains by size: one in the hero (two at most), up to six large, up to six small, the rest by name only or in the docs. If little remains, do not pad it.

Do not use feature names as they are.

| If the feature is like this | Turn it into |
|---|---|
| What it does is visible | The result |
| Invisible, like stability or security | The bad thing that does not happen |
| There is a product people know | A comparison with it |
| Its strength is quantity | A number, only when it can be counted |

## Selling points

Benefits that make a reader decide "I should use this". Choose about five, and give each its own section.

1. For each remaining feature, ask "what happens without this?"
2. Write the answer as a scene from the day of the audience in A3. Not "high stability" but "nobody wakes you at dawn".
3. Put the strongest one in the hero. The most common first choices are "can do what was impossible" and "removes a worry".
4. Choose the rest from different kinds where you can.
5. Attach a proof that suits the kind. If you cannot, move it down or drop it.

| Kind | Proof to attach |
|---|---|
| Can do what was impossible | A scene of our product pulling it off |
| Removes a worry | A scene of it being blocked, asking, or coming back to life |
| Saves time and effort | A product screen showing the reduced work |
| Brings things together | One picture of everything in one place |
| Fits what you already use | A picture linking familiar names to our product |
| Easy to start | A command or code, with the result right beside it |
| Under my control | A screen for choosing or allowing |
| Saves money, fast | A number, with what it is compared to and how it was measured |
| Others use it too | Customer names, numbers, reviews. None exist before launch, so do not use it |

- For a product you hand work to an AI with, put "it cannot act on its own" next to "leave it to it".

## Charm points

Touches that leave the benefit unchanged if removed, but make the page memorable if present. Three are enough, one of them in the hero.

1. Choose one world from the product's name or what it does. Carry it on in pictures only. The verbal metaphor ends with its single use in A1.
2. Use that picture again in two or three places. Hero, middle and end work well.
3. Hide it in a place that has to exist anyway rather than adding decoration: button text, the last row of a table, a label inside a picture, the footer.
4. Honesty is a touch too. Show one weak line first.
5. Make jokes out of what the reader goes through. Do not invent people or events outside the product.

Check before adding.
- Does removing it weaken the explanation of a benefit? Then it is a selling point. Move it forward.
- Would it still make sense on another product's page? Then it is not ours.
- Does it cover text or a button, or delay understanding what the product is? Then drop it.

## Sections and sources

Do not lump features into one section. Give each chosen selling point its own. Write the decision as a "section · source · selling point · picture" table at the end of `sources.md`.

| Order | Section | Sources | If missing |
|---|---|---|---|
| 1 | Hero | Headline A1 (or an E3 hook), description A3·A2·C4, button D3, one result from C3 as the scene | Without A1, do not build the site. Go back to A1 |
| 2 | Now / from now on | Now: B1·B3. From now on: the strongest benefit in C1 | Gap box |
| 3 | How it works | The two pairs in C3. Request sentence, arrow, result | Gap box |
| 4 | Features (one section per selling point) | The three in C1 (feature + so what), C2, C5, numbers from E1 | Gap box |
| 5 | Getting started | The three steps in D1, D2 | Gap box |
| 6 | Comparison with other tools | E6 direct competitors and our one-line difference | If E6 is "none", drop the section. If it is a gap, gap box |
| 7 | Who made it | B2, F4. Only for solo or early products | Drop the section |
| 8 | Promises and limits | Promises (as numbers where possible), the two limits in E2, the honest verdict E5. Write E5 as a limit, not in quotation marks like a review | If E2 is empty, gap box |
| 9 | Final call to action | D3, D4, trademark notice | If D3 is empty, use a placeholder and say so |

## Layout by case

Choose the layout by what goes in, not by the section's name. Decide in the order below, and before building write one line per section: "section · number of items · picture · layout".

**1. Pick two candidates by the number of items.** The number is how many features or items the section talks about.

| Items | Try first | Next candidate |
|---|---|---|
| One | Text left, picture right | Centered text, large picture below |
| Two | Centered text, large picture below | Cards of equal size |
| Three to five | Cards of equal size | Text left, picture right |
| Six or more | Cards of different sizes (important ones larger) | Cards of equal size, tabs |

**2. Settle on one by the kind of picture.** If it disagrees with the candidates in 1, follow this table.

| Picture | Layout |
|---|---|
| Structure diagram, moving picture, hands-on demo | Centered text, large picture below |
| Code | Tabs if there are several, text left and code right if there is one |
| Illustration | Text and picture side by side |
| Icons only | Cards of equal size |
| No picture | List or table |
| Polished product screen | As chosen in 1 |

**3. If it matches the section before it, take the next candidate.** When side-by-side layouts follow one another, swap the sides of text and picture.

If you still cannot decide, look at what the section is trying to convince people of. This tendency is weaker than the two above, so use it last.

| Convincing them that | Leans towards |
|---|---|
| Others use it too | A row that flows sideways, cards of different sizes |
| It brings things together | Cards of different sizes, tabs |
| It does what was impossible | Picture left, text right |
| It is easy to start | Centered text, large picture below |

- These are the layouts used most often. There is no evidence that they sell better. Depart from them when the content does not fit, and leave a one-line reason.
- The hero and the final call to action are outside these tables. The most common layout, width and text size per section, with the counts, are in section 4 of `docs-landing-analysis.md`.

## Gap boxes

Do not remove a section you cannot fill because its source is empty. Leave it as a box with a gray dashed border, with its text in the user's language.

```html
<section class="band gap-box">
  <p class="gap-tag">Gap · E6</p>
  <p class="gap-what">Comparison with other tools</p>
</section>
```

```css
.gap-box{border:1.5px dashed #C9CFD6;border-radius:12px;margin:24px auto;max-width:960px;padding:32px;text-align:center;color:var(--mute)}
.gap-tag{font-family:var(--mono);font-size:13px;margin:0 0 6px}
.gap-what{font-size:17px;margin:0}
```

A gap box visible on the page is itself the validation result. Do not fill it in nicely.

## Lines to keep

- Use A1 or one of the E3 candidates as the hero headline, unchanged. Do not blend them into a new sentence.
- Take numbers only from E1 or the promises. No number without a source.
- Do not hide the limits in section 8. That is where we say first what others would say when introducing us (④).
- The comparison in section 6 does not run down competitors. It states only our one-line difference.

## Removing overlap after assembly

Sources feed several sections, so an assembled page easily repeats itself. Go through it once when done and cut.

- One idea lives in one section. Write the key point of each section in one line, and where something appears twice, keep it only where it fits best.
  - Overlaps that really happened: "zero API cost" in the hero and in features; "keeps working after you close the app" in the hero, how it works and features; "no need to know prompts" in how it works and features.
- If the small text above a heading (eyebrow) says the same as the heading, keep one. If the heading has nothing to say, drop the heading. No filler headings like "Three things change".
- Do not repeat the hero headline in the final call to action. Write one line on what to do.
- If two sentences say the same, delete one. If a description restates its heading, delete the description.
- Sentences follow "Sounding native" in `source-brainstorm.md`, and `copy-ko.md` for Korean.
