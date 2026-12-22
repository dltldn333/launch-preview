# How features travel from docs to landing page

A comparison of the docs and landing pages of 100 tools: which features get picked, and in what words and layout they are shown. The rules come first. Differences by field and the method are at the end.

- List of tools: `docs-landing-tools.md`
- Notes per tool (feature table, layout and picture per section, selling points, charm points): 10 files by field in `docs-landing/`. Read only the file with products similar to yours. These raw notes are written in Korean. Use them for facts, and do not carry their wording into the output.

Contents: 1 At a glance · 2 Choosing features · 3 Changing the words · 4 Section order and layout · 5 Pictures · 6 Selling points · 7 Charm points · 8 By field · 9 What not to copy · 10 Method and limits

Three-digit numbers in parentheses are tool numbers.

## 1. At a glance

1. **A feature with a large share of the docs is not automatically shown large.** Of features with a large share, 40% are shown large and 21% do not appear at all. For a medium share it is 29% and 28%, for a small share 31% and 22%.
2. **What gets left out is mostly "needed after choosing".** Settings, syntax, operations, API material and migration drop out.
3. **The hero has one feature, two at most.** Of the rest, about six are shown large and about six small.
4. **Feature names turn into results or situations.** Only 10 of 540 used the docs' wording as it was.
5. **Customer logos come right below the hero, then the core features.** Logos took the place after the hero on 55 pages.
6. **The most common picture is a polished product screen.** Redrawn screens (246 times) are eight times as common as real screens shown as they are (31).
7. **"Can do what was impossible" (25) and "removes a worry" (21) make up about half of the first selling points.** Only one page led with "others use it too".
8. **Each tool has about three charm points, and 58 put one in the hero.** More of them hide in places that exist anyway, such as sample data inside product screens, button text and footers, than in added decoration.

## 2. Choosing features

### In numbers

| Kind of feature | Hero or large | Small | Name only | Absent |
|---|---|---|---|---|
| Core action (723) | 42% | 28% | 12% | 18% |
| Connection, compatibility (228) | 37% | 31% | 14% | 18% |
| Install, operations (185) | 33% | 17% | 10% | 41% |
| Performance, stability (172) | 33% | 30% | 13% | 24% |
| Collaboration, management (151) | 30% | 32% | 21% | 17% |
| Developer tooling (230) | 29% | 20% | 16% | 34% |
| Pricing (93) | 26% | 35% | 14% | 25% |
| Convenience (202) | 22% | 23% | 19% | 36% |
| Security, compliance (195) | 22% | 37% | 14% | 27% |

Install and operations split two ways. "How soon can I start" is shown large, "how do I run it" drops out.

### Order of picking

List every feature, then ask these from the top.

1. **Can someone hearing about it for the first time see why it is good without trying it?** If not, drop it. Filters, shortcuts, switching views and auto layout fell out here (081, 084, 086, 091).
2. **Is it a reason to choose, or something you do after choosing?** The latter goes to the docs: settings, runtime environments, migration, permission tables, API material.
3. **Does it have to be learned?** Drop syntax, query languages and names of structures. Say only what they make possible (053 runes, 073 PromQL, 098 GROQ, 058 widgets).
4. **Does it clash with the first promise?** If so, keep it out of the upper part of the page. A page that says "no coding needed" does not mention code review (006). But do not hide conditions that could cost the user (section 9).
5. **Do other tools all have it?** If so, mention the name only or drop it (009 edit prediction, 040 vector search, 084 table view).
6. **Does one of what remains explain all the others?** That one is the hero.

Some features are thin in the docs yet worth showing large. They are understood at once by a newcomer, or ease something people worry about now: human approval (027), test sends (068), adding by voice (086), sticky notes (022).

### Sorting by size

| Size | How many | What |
|---|---|---|
| Hero | 1 (2 at most) | The one core action that explains the rest |
| Large | about 6 | Core actions, connections, ease of starting. Each has a picture |
| Small | about 6 | One card or one line. Performance, security, collaboration |
| Name only | about 3 | Lists, logos, a moving strip of names. Only says "this works too" |
| Dropped | the rest | Sent to the docs |

- Important features are not mentioned just once. More than half (54%) of those in the hero or shown large appear in two or more sections. The words are not repeated: once in words, once in a picture.
- With many integrations, do not explain them one by one. One number and a set of icons is enough (021, 048, 030).
- With many small features, gather just the names in one block (026 with 43 names, 088 in one paragraph, 077).

## 3. Changing the words

Across 540 cases, this is how the words changed.

| Way | Count | Docs → landing page (meaning only) |
|---|---|---|
| Feature → result | 122 | Automatic waiting → no tests that break for no reason (079) |
| Into a situation | 94 | Resumes after a failure → no getting up at dawn to fix things (024) |
| Several features → one bundle | 78 | Tracing, evaluation, logs → look inside and improve (012, 013) |
| Technical → everyday words | 78 | Sandbox → a computer of its own for the agent (018, 046) |
| Without ~ | 62 | Merchant of record → no dealing with taxes (063) |
| Into a number | 46 | Dozens of integration pages → more than N integrations (021, 022) |
| Compared with something known | 36 | Deployment service → instead of four names people know (049) |

How to choose
- If what it does is visible, write **the result**.
- For invisible features (stability, security, compliance), write **the bad thing that does not happen**.
- In a field with a well-known product, **compare**. It gets across without a long explanation.
- If the strength is quantity, use **a number**.
- Do not throw the feature name away. Move it to the small text above the heading or to the footer (025, 023).

Heading length: the median is 6 words for hero headings and 6 for section headings. That is English. In other languages, aim for one line, two at most.

## 4. Section order and layout

### Order

The body has about nine sections, not counting menu and footer. At a width of 1440px, the median total height is 8,700px.

| Order | Section | Tools with it | Median height | Common layouts |
|---|---|---|---|---|
| 1 | Hero | 100 | 770 | Centered text with large picture below 24, text left picture right 21, centered text only 19, text over a full-width picture 17 |
| 2 | Customer logos | 66 | 216 | Flowing sideways 30, grid 23 |
| 3 | Core features | 89 | 965 | Text left picture right 51, centered text with large picture below 32, grid 25, picture left 21 |
| 4 | Feature group | 58 | 1007 | Grid of equal size 28, grid of different sizes 17 |
| 5 | How it works | 32 | 946 | Centered text with large picture below 20 |
| 6 | Connections, compatibility | 47 | 624 | Grid 11, centered text with picture below 10, side by side 10 |
| 7 | Use cases | 36 | 1057 | Flowing sideways 10, grid 8, tabs 6 |
| 8 | How to start | 31 | 688 | Text left picture right 8, grid 7 |
| 9 | Customer cases, numbers | 48 | 756 | Grid 15, grid of different sizes 12 |
| 10 | Reviews | 51 | 723 | Grid 13, flowing sideways 13 |
| 11 | Security, trust | 33 | 628 | Text left picture right 11, grid 9 |
| 12 | Questions and answers | 16 | 791 | Folded list 13 |
| 13 | Final call to action | 80 | 544 | Centered text only 36 |

Only 13 put pricing in the body. The rest settle for a menu link or "start free". 11 have a comparison.

### Common layouts by case

Body sections counted by the number of features they hold and by their main picture. No case gathers in one layout: most shares are 20 to 50%. The order for choosing is in "Layout by case" in `landing-assembly.md`.

| Features held | Sections | Common layouts |
|---|---|---|
| One | 116 | Text left picture right 28%, centered text with large picture below 20% |
| Two | 93 | Centered text with large picture below 25%, cards of equal size 20% |
| Three to five | 177 | Cards of equal size 26%, text left picture right 21% |
| Six or more | 87 | Cards of different sizes 24%, cards of equal size 19%, tabs 18% |

| Main picture | Sections | Common layouts |
|---|---|---|
| Polished product screen | 144 | Text left picture right 22%, cards of equal size 22% |
| Structure diagram | 47 | Centered text with large picture below 31% |
| Icons only | 45 | Cards of equal size 55% |
| Video, movement | 44 | Centered text with large picture below 36%, text left picture right 25% |
| Illustration | 39 | Text left picture right 25%, picture left text right 12% |
| No picture | 28 | List or table 46%, cards of equal size 28% |
| Code | 28 | Tabs 42%, text left picture right 21% |
| Hands-on demo | 13 | Centered text with large picture below 46% |

The link between what a section argues and its layout is weaker. Counting only layouts used more than twice as often as average: "others use it too" goes with rows flowing sideways and cards of different sizes, "brings things together" with cards of different sizes and tabs, "can do what was impossible" with picture left, text right. For "easy to start", centered text with a large picture below is at 1.9 times.

### Layout rules

- **Give neighboring sections different layouts.** Of 1,061 pairs of consecutive sections, 12% share a layout.
- **The more important, the fewer boxes.** A feature to show large gets a section to itself, small ones go on cards in 3 to 5 columns.
- **Side by side, the picture is wider.** Pictures at 50-65% and text at 30-45% are common. The text ends with a heading and two or three lines.
- **A grid does not have to be all one size.** Making only the first one or two boxes larger, with a large picture, shows what matters (031, 051, 052, 061).
- **Gather three to five similar features in one place.** A list to click on the left, a changing picture on the right. Closed tabs may go unseen, so put the strongest in the first one.
- **Type size:** hero headings 54-72px (median 60), section headings 36-56px (median 44). Keep one section heading size per page.
- **Keep one ground and invert only one or two places.** Invert where the reader or subject changes, or where you most want to be remembered (016 security, 061 developer area, 095 app collection).
- **Set only the first phrase of a heading dark and the rest gray,** and heading and description become one block (061, 063, 034).
- **Be careful with sections that pin the picture and scroll only the text.** One section stretches to 2,500-4,700px, and scrolling fast showed an empty screen (018, 021, 030, 075, 098).

## 5. Pictures

| What the hero shows | Tools |
|---|---|
| Product screen, code or hands-on demo | 38 |
| Video only | 29 |
| Illustration or background picture | 24 |
| Text only (icons included) | 9 |

Many of the videos show product screens, so the product appears in more heroes than those 38.

### Rules for drawing product screens

Rules 4 and 5 apply only when the product has a screen of its own. The event must be something that happens inside the product. For a base tool that other apps sit on, do not invent an example app: draw what passes between the layers and the states. Among 50 base tools (011-020, 031-070), only about three have something made with the tool as the lead of the hero (018, 058, 059). The model to follow is CopilotKit (015), with the app above, the product in the middle and the agent below.

1. **Do not capture a whole screen.** Take out the one moment the section talks about and redraw it.
2. **Keep only the thing to look at sharp.** Blur the rest, replace it with gray bars, or let the edges fade into the ground (071, 075, 076, 086).
3. **Draw most things normal and one that stands out.** One orange box among green ones, one "denied" among "allowed", replaces an explanation (072, 027).
4. **No empty examples.** Use a small event with a name, an amount and a time, like the 80-dollar refund on order 4821 (027) or the bug that turns 40.80 dollars into 40.79 (077).
5. **Carry one event through several sections.** When the same event shows up on the build, run and fix screens, the page reads as a story (012, 027, 042, 071, 075, 092, 095).
6. **Show the moment of asking.** One sentence typed into an input box tells people what it is for faster than a finished screen (082, 083, 084, 091).
7. **When you show code, put the result beside it.** Keep code to 5-30 lines (014, 015, 029).
8. **Draw invisible technology as an object or a scene.** A server that costs nothing when idle as a server asleep in a beach chair (046), a compiler as factory machinery (053), a pricing change as folded paper (063).

57% of feature sections use only one kind of picture. Do not mix screens, illustrations and charts in one section. Set customer logos in a single color.

## 6. Selling points

Benefits that make a reader decide "I should use this".

### Finding them

1. For each feature, ask "what happens without this?" If the answer is a nuisance, it is **saves effort**. If it is frightening, **removes a worry**. If it is impossible, **can do what was impossible**.
2. Write the answer as a scene in the reader's day. Not "high stability" but "nobody wakes you at dawn".
3. Choose one for the hero, starting from the kinds most often put first in the table below.
4. Choose about four more, each of a different kind. Each tool has about five, one to a section.
5. Attach a proof to each. If you cannot, move it down.

Some selling points cannot be found in the docs. 81 of 511 came from things outside them: customers, numbers, the reason it was built, the company's attitude.

### Kinds and proofs

| Kind | Total | First | Proofs that suit it (most used in practice) |
|---|---|---|---|
| Removes a worry | 94 | 21 | A scene of being blocked or coming back to life. Product screen 24%, explanatory picture 22%. 19% used words alone |
| Saves time and effort | 66 | 14 | Product screen 47%, explanatory picture 20% |
| Others use it too | 66 | 1 | Customer names 38%, numbers 35%, reviews 21% |
| Can do what was impossible | 54 | 25 | Product screen 63%. Shows the result achieved |
| Easy to start | 49 | 4 | Code or install command 33%, product screen 22%. Words alone 24% |
| Fits what you already use | 42 | 4 | Explanatory picture 40%, product screen 21%. Draws familiar logos |
| Brings things together | 41 | 12 | Product screen 49%, explanatory picture 37% |
| Under my control | 37 | 6 | Explanatory picture 30%, words alone 24%, product screen 16% |
| Saves money | 32 | 6 | Numbers 53% |
| Fast, performance | 28 | 5 | Numbers 46% |

- **"Others use it too" is the job of the logo row below the hero, not of the hero's sentence.** Only one page led with it (051).
- **Products that hand work to an AI need two sentences as a pair.** Right next to "leave it to it" goes "it cannot act on its own", shown through screens for approving, refusing and undoing (022, 027, 046, 047, 050, 070).
- **For money and speed, write what it is compared to and how it was measured.** A number with conditions is more believable than a bare multiple (060 gave its conditions, 077 and 078 show no basis on that screen).
- **A number that supports the current claim is stronger than one that shows scale.** From 1.5 weeks to 1 day (050), a first sale every 26 seconds (096).
- **Let people try a claim that is hard to believe.** A demo that is broken on purpose and comes back to life (024), a price calculator (078), a board for dragging and connecting (070).

## 7. Charm points

Touches that leave the benefit unchanged if removed, but make people like or remember the page.

### What there is

| Touch | Count | Examples |
|---|---|---|
| Tone, jokes | 62 | "No investors, no nonsense" (097), listing every device and then "yes, all of them" (086) |
| Unexpected pictures, characters | 61 | A dumpling that follows you around (060), a world of trains (044), a painted field behind a security screen (030) |
| Concrete details | 59 | File names about coffee, Mondays and excuses (009), a 120-dollar space helmet (099) |
| Unusual form | 55 | Text in an empty slot in the middle of a wall of icons (048), numbers made of icons (030), results shaped like a receipt (074) |
| Honesty | 23 | Leaving a losing row in a comparison table (060, 100), leaving a review with a complaint (089) |
| Small movements | 19 | A cursor that logs in by itself (065), a screen that changes with the verb in the description (013) |
| People, stories | 17 | A review with a four-year-old in it (080), the makers' names at the very bottom (038) |
| Hands-on | 14 | A hidden game under the footer (018), ending with an input box instead of a button (042) |
| The product showing the product | 12 | The last button of a to-do app is one unfinished to-do (086), the code of a heading above that heading (059) |

They sit in the hero 69 times, core features 59, the final call to action 25, feature groups 19, customer cases 19 and the footer 12.

### Making them

1. **Choose one world from the product's name or what it does.** Trains if the name is a railway (044), a dumpling if it is a bun (060), a checkbox for a to-do app (086). A picture unrelated to the product leaves only a mood and delays what the product is (019, 068, 094).
2. **Do not use that world once and stop. Let it appear three times.** Hero, middle, and end or footer.
3. **Hide it in a place that has to exist anyway.** Names in sample data, button text, a commit message, one line in the footer: none needs new space. Cheapest and most effective.
4. **Make jokes out of what the reader goes through.** The tug-of-war over contract renewals (078), deploying on Friday (043). The best only make people in that job laugh.
5. **Honesty means showing one weak line first.** A losing row, something that does not work yet, a country it is not available in. Admit one and the rest is believed.
6. **Three are enough.** Choose different touches and put one in the hero.

### Check before adding

- Does removing it weaken the explanation of a benefit? Then it is a selling point, not a charm point. Move it forward.
- Would it still make sense moved to another product's page? Then it is not ours.
- Does it cover text or a button? On one page a character hid the first line of a review (003), on another a button hid text on the screen (038).
- Is it a forced metaphor? Even when the world comes from the name, do not drag it into the descriptions. Say what the product does as it is.

## 8. By field

| Field | First selling point | Hero and pictures | Sections more common than elsewhere | Conspicuously left out |
|---|---|---|---|---|
| AI coding tools | Impossible before, saves effort, removes a worry | An app screen with several jobs running. Video on 6 | Connections 7, feature group 8, pricing 5 | Rule files, permissions, SDK, organization management |
| Agent frameworks | Under my control, impossible before | Text left picture right on 5. Flow pictures rather than code | Logos 8, use cases 5, security 5 | Framework syntax, model lists, reference |
| Automation, job execution | Removes a worry on 5 | Record of a finished run | Logos 9, security 8, reviews 8. The longest pages (12,500px) | Branching, mapping, error handlers, billing math |
| Backend, databases | Split (easy to start, worry, together, impossible) | A small picture of one principle, numbers | Security 6, cases 6 | Permission syntax, drivers, backups, migration |
| Deployment, infrastructure | Impossible before, removes a worry | Text over a full-width picture on 4. Maps of linked boxes | How to start 5 | Rollback, observability, autoscaling, paid conditions |
| App and UI frameworks | Fast, impossible before | The install command as a button. Proof by things made with it | Community 5 | Settings, state management, internals |
| Payment, auth, messaging APIs | Removes a worry on 4 | Centered text only on 4, a scene with one named person | How to start 5, reviews 6 | Webhooks, test environments, changing plans |
| Observability, testing, analytics | Brings things together, saves money | One event from discovery to fix | Connections 6, logos 8 | Installation, query languages, alerts |
| Productivity, collaboration | Impossible before, removes a worry, together | Short text, two buttons, a wide product screen below | Cases 6, reviews 6. Final call to action 10 | Kinds of views, formulas, migration, AI limits |
| Design, content, selling | Impossible before on 6 | Finished work flowing past the edge of the screen | Use cases 8 | Auto layout, data structure, usage-based pricing |

Seen in every field
- About half of the 100 mention agents in the first promise or the hero. That is the trend of December 2026 and may differ in a few months.
- Start buttons are splitting in two, one for people and one for agents. The agent one copies text to paste into a coding tool (013, 015, 016, 026, 037, 044, 065).

## 9. What not to copy

Common, but not good examples.

- **Hiding conditions.** Beta status, paid-only features, limits and trial periods were often only in the docs. We keep a section that states limits.
- **Numbers that differ from the docs.** Markets (062), number of apps (017), number of rows (084) and a multiple for observability (077) did not match. Set a number in one place and reuse it.
- **Not saying in the hero what it is.** Only companies with a known name can afford that (091, 096, 097). A product nobody has heard of must not follow.
- **Repeating one frame more than five times.** The middle drags (024, 026, 080).
- **Only telling what could be shown.** Tools whose strength is the screen do not show it (033, 079), or a tool whose strength is short code shows none (053).
- **Listing every product when there are several.** The focus blurs towards the end (089, 072).

## 10. Method and limits

- On 2026-12-22, the landing pages of 100 tools were captured at a width of 1440px with their text and positions. At least four docs pages per tool were read. 2,179 features, 1,161 sections, 511 selling points and 322 charm points were recorded.
- Each of the 833 selling and charm points has one piece of evidence. 679 were matched automatically against the page text. For 154 the evidence is a picture, which cannot be matched automatically, so only some were checked by eye.
- **The numbers say what these 100 did, not what sells better.** There is no conversion data.
- The kinds of selling and charm points, the share in the docs and the reasons for leaving things out are the analyst's judgment. The reasons are inferred, not stated by the companies.
- Many features with a "small" share of the docs were recorded because they appeared on the landing page. So "absent" is underestimated for small features.
- Of tabs and folded text, only what was open at first was seen. Of moving pictures, only a moment or two.
- Three landing pages that block automated access (002, 006, 094) were opened in the in-app browser, in their Korean versions. They are left out of the heading size statistics.
- For two whose help pages were blocked (093, 094), other official documents of the same company were used, so the share in the docs is less exact. Some pages of 085 could not be read.
- 064 Lemon Squeezy was a page announcing the end of the service. It is in the statistics but is no model for layout.
- Landing page text was not copied, only summarized.
