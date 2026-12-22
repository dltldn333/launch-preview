# Source brainstorm

Before making the eight storyboards and the landing page, draw out all the material (sources) that goes into them in one go. Thinking preset by preset means asking the same thing several times and ending up with presets that contradict each other. Collect the sources on one page first, and storyboards and landing page are assembled from the same material.

A gap is not a failure. This skill exists to validate, so a source you cannot fill is a weakness to fix before launch.

Ask the questions and write `sources.md` in the user's language ("Language" in `SKILL.md`).

## Premise: it has already launched

Every source and every question sits inside the premise that this product has already launched.
- Do not ask about development status. Questions like "how much have you built?" or "does it work right now?" do not belong in this skill.
- Ask instead: "if this were a launched product, what would work, and what would people who tried it say?"
- A gap is not "not built yet". It is "cannot be said even if we pretend it launched". For example, the one sentence does not hold up, or the difference next to a competitor cannot be stated.
- One product launched. Things other people made with it (example apps, customer cases, integration partners) do not exist unless the user says so. Fill scenes and results with what the product itself does. The same holds for the storyboards and the landing page. Do not fill an empty C4 with an example app.
- So before drawing out sources, settle the layer being introduced in one line and write it at the top of `sources.md`, next to the list of reference material the user gave (step 1 in `SKILL.md`).
- Fill sources from that material first and note the file each came from. If a PRD describes a feature as planned, write it as launched. If it says a feature was dropped, leave it out.

## The sources

Preset numbers are the template numbers in `flow-templates.md`. The "Landing" column names sections in `landing-assembly.md`.

### A. Identity

| Source | What | Used in presets | Landing |
|---|---|---|---|
| A1 One sentence | Says briefly, from the listener's side, what has changed. Shape: "Now `[something the listener already has]` `[does something new]`". No technical description, feature list or definition (daemon, SDK). A2 and the hero description handle the definition | ①S1, ⑤S2 | Hero |
| A2 Category | Do people already know this category? If not, one sentence defining it | ⑤ | Hero description |
| A3 Audience | Who really uses it and who pays. Both, if they differ | ①, ⑦S1, ⑧ | Hero, comparison |

### B. Pain

| Source | What | Used in presets | Landing |
|---|---|---|---|
| B1 The audience's pain | One scene the audience lives through. An action, not a feeling ("copies and pastes it every time") | ③S1, ④ hook, ⑤S1, ⑦S1 | Now / from now on |
| B2 The maker's pain | What the maker went through that led to building it, and the background | ⑧S1-S2 | Who made it |
| B3 Today's workaround | How people get by with this pain today | ④S3, ⑦ | Now / from now on |

### C. How it works

| Source | What | Used in presets | Landing |
|---|---|---|---|
| C1 Three features + so what | One benefit per feature. As a number if there is one | ①S2-S4, ⑦ item | Features |
| C2 One step further | Integrations, extensions, combining several | ①S5 | Features |
| C3 Two pairs of request and result | One asks (reads), one changes (writes). The result is a number or a name, and it is what the product itself produces. For a developer tool, it is the one line a developer calls and what happens then | ②S2-S5 | Hero scene, how it works |
| C4 An everyday example | A scene known even to people who do not know the category | ⑤S3 | Hero description |
| C5 Structure | Only for developer tools and platforms. What the product already does, what the builder adds, what stays outside, and the rule for deciding what goes where | ⑤S4 | How it works, docs structure and usage flow |

### D. Getting started

| Source | What | Used in presets | Landing |
|---|---|---|---|
| D1 Three steps to start | For each step, where to click what, and how to tell it worked | ③S2-S5 | Getting started |
| D2 One-line install | One command, or one line on searching for it and downloading | ④S4 | Getting started |
| D3 Where, how much | Price, license, platforms, where to get it | ①S6, ⑧S5 | Final call to action |
| D4 Early offer | An offer with a deadline. If there is none, say none | ⑧S5 | Final call to action |

### E. Other people's eyes

| Source | What | Used in presets | Landing |
|---|---|---|---|
| E1 Facts and numbers | Two kinds only. Numbers that follow directly from the design (zero API cost) and outside facts (market, competitors, terms). Outside facts carry their source. Do not invent numbers that only exist after launch (stars, users, reviews) | ④S3 | Features, hero |
| E2 Two limits | The caveats others would raise when introducing it. The most important slot in this skill | ④S5 | Promises and limits |
| E3 Hook candidates | One each of four kinds: question, number, "it turns out", exaggerated shock | ④S1 | Hero headline candidates |
| E4 Four tools on the same list | Four tools the same audience would use alongside it, plus one line for ours. They need not compete. They are tools that would appear together in "5 things every ○○ should install" | ⑦ | Not used |
| E6 Direct competitors | Tools that do the same job and our one-line difference. If there are none, write "none". None signals a new category, so ⑤ becomes important | ⑤, ④S3 | Comparison |
| E5 Honest verdict | The point where someone who tried the launched product would say "it only goes as far as `[here]`". It comes from a boundary the design cannot avoid | ⑥ putting it to the test | Promises and limits |

### F. Story

| Source | What | Used in presets | Landing |
|---|---|---|---|
| F1 An unexpected person | Someone nobody would imagine using this product. The extended audience | ⑥ scene play | Not used |
| F2 A challenge | "Can you do `[something hard]` with `[product]`?" | ⑥ serial challenge | Not used |
| F3 A scrap of dialogue | A short exchange where a person voices a worry and the product answers | ⑥ dialogue | Not used |
| F4 What comes next | What will be built next, and where to join in | ⑧S6 | Who made it |

## How to run it

1. **Fill from the material first.** Do not ask again for what came up in step 1 or in the conversation. Before leaving a gap, always look through design notes, earlier planning documents and what memory holds about structure and distribution. A gap where the material has the answer is an omission, not a validation result.
2. **For the rest, show candidates one group at a time.** For each group A to F, make two or three candidates per empty source and let the user pick. Do not ask twenty things at once.
   - Do not use source numbers (A1, F4) or preset names (maker story) in questions. The user does not know this list.
   - Ask in plain words, and explain where the answer will be used. Example: "What if the maker says 'next I'm building ○○' at the end of the video?"
   - Start with A1. If A1 does not stand, the other sources wobble. A1 follows "Writing copy" below.
   - If the user turns down A1 candidates more than three times, stop squeezing. Leave A1 as a gap and report it as the first result of this validation. By the landing page rules, the site is then not built.
3. **Do not make up facts.**
   - Ask the user for E1 numbers, D3 prices and E4/E6 tool information, or check them on the web. When choosing candidate tools, check what they are for first. Do not group tools with different purposes as competitors. Write the source next to anything you checked.
   - If you cannot confirm it, leave a gap.
   - Mark commands and names that do not exist yet as placeholders.
4. **Always ask for E2 limits and E5 the honest verdict.** Ask both inside the launch premise. If the material already contains limits, show them and ask whether these are the two, rather than asking from nothing.
   - E2: "When someone else introduces this product and says 'however…', what comes next?"
   - E5: "If someone who tried it says 'it only goes as far as ○○', what is ○○?"
   - Take candidates from the design. If it runs on the user's computer, "it stops when you turn the computer off" is a candidate.
   - If the user does not choose, leave a gap.
5. **Save the result as `sources.md`** next to the site file.

## Writing copy

Every sentence a person hears (the A1 sentence, E3 hooks, spoken lines) follows these rules. Apply them most strictly to A1. For Korean output, `copy-ko.md` has the original rejected sentences and Korean-only rules.

### Shape

"Now `[something the listener already has]` `[a living action]`." It paints exactly one picture. Use whatever opening is natural in the output language. The shape matters, not the word "now".

- A good example (translated from Korean): "Now the agent I subscribe to becomes the pilot and flies my app."
  - The subject belongs to the listener (an agent they already pay for).
  - The action is alive (becomes the pilot and flies).
  - It is the same picture as the metaphor in the product name (pilot).

### Filtering

Write more than ten candidates privately, and show only the two or three that pass everything below. If none pass, do not show any, write again. Offer four options with the same flaw and the user can only reject the whole frame.

| Check | Fails (candidates that were really rejected, translated) |
|---|---|
| Does the subject belong to the listener? Fails if it is the app, the tool, the daemon or a third-person "user" | "Apps made with Agent Pilot run on the user's own Claude Code" |
| Is the verb an action? Fails if it explains operation (runs, launches) or permission (lets you, can be used) | "A daemon and SDK that lets an app give work to the Claude Code on the user's computer" |
| Is there one picture? Fails with two clauses, two benefits or a list of proper nouns | "A daemon that lives on the user's computer, keeps Claude Code and Codex running and handles requests from apps" |
| Does it say what is new? Fails if it only says what goes away (cost, servers, "without ~") | "Build apps that run on the user's Claude Code, with no API cost and no server" |
| Could only this product say it? Fails if the frame fits anywhere | "Turn skills into apps", "just press a button", "the AI version of 'Sign in with Google'", "if ~ were a game console" |
| Is it the core change? Fails if it leads with a single feature | "Now Claude Code can work on its own even after you close the chat window" |
| Is it short enough to say in one breath (about 30 characters in Korean, about 12 words in English)? | A two-sentence before and after |

- Even if the product name is a metaphor, do not bring in another one.

### One metaphor, once

A metaphor serves only to give a first-time listener one picture. After that, use literal words.

| Use it in | Do not use it in |
|---|---|
| A1 the one sentence (once) | E3 hooks, lines, features, demo descriptions |
| The product name | E1 facts and numbers, E2 limits, E5 honest verdict, D setup steps |

- Do not replace real words with metaphor words. Rejected in practice:
  - "agent" as "pilot": "It turns out everyone already subscribes to a pilot."
  - "stops" as "gets off": "Turn the computer off and it gets off."
  - "works, runs" as "flies, boards": "It keeps flying after you close the app."
- Limits and facts told in metaphors turn vague and sound like hiding something. State limits in the plainest words there are.
- A name that is a metaphor (pilot) is one thing, carrying the metaphor through every sentence is another. Carried on, it becomes abstract and childish.
- Call one thing by one word. Do not switch between "Claude Code", "Claude subscription" and "agent".

### When the user turns something down

- Before fixing it, write one line on what was missing that got it rejected. Do not follow the user's words to the letter.
  - "It doesn't feel like it explains the tool" did not mean "explain the technology more". It meant "the point does not come across".
  - "Go with 'now you can ~'" did not mean pouring features into that frame. It meant saying what changes for the listener.
- If the user gives you a sentence, keep its words and word order. Turning "the agent I subscribe to" into "my agent subscription" makes the contract the subject and breaks the picture.

### Sounding native

Readers trip over translated-sounding text at once. Read it aloud and check that it sounds like someone talking in that language. These hold in every language:

| Avoid | Do instead |
|---|---|
| "A tool for people who ~" and its equivalents | Drop it, or say who does what |
| Things acting like people ("the agent never leaves the computer") | Say what really happens ("the agent does not run anywhere else") |
| The same verb over and over ("work" ten times on a page) | Say it once per idea and cut the rest |
| Document words in speech ("upon the trigger", "accumulates state") | What people say ("when it's time", "picks up where it left off") |
| Word order, idioms and connectives carried over from another language, English included | Rebuild the sentence from the meaning |
| English words where the language has a common one of its own | The everyday word. Keep English only for names and terms the audience really says |

- Do not mix registers on one page. Choose the level of politeness for the audience and keep it, headings included (해요체 in Korean, です・ます in Japanese, tú or usted in Spanish, 你 or 您 in Chinese).
- Spoken lines use the contractions and word order people really use.

## Format of sources.md

Headings and status words go in the user's language. Keep the source codes (A1, E2) as they are, because the gap table and the storyboards refer to them.

```markdown
# [Product] sources

Layer introduced: [product] / above: [what is made with it] / below: [what the product drives] ("none" if there is no stack)

Status: confirmed = chosen by the user or checked as fact / proposed = a candidate the user has not chosen yet / placeholder = a name that does not exist yet / gap = could not be filled

| Source | Content | Status | From |
|---|---|---|---|
| A1 One sentence | ... | confirmed | conversation |
| E1 Facts and numbers | ... | confirmed | (link) |
| E2 Two limits | ... | confirmed | conversation |
| E6 Direct competitors | — | gap | |
...

## Weak because of gaps

| Gap | Empty preset scenes | Empty landing sections |
|---|---|---|
| E6 | ④S3 one-line comparison | Comparison |
```

Nothing may stay "proposed" when the site is built, except where the user said "you decide". For a source that is only partly filled, split it into two rows, one confirmed and one gap.

The last table is the backbone of the validation result you show the user.
