# Shorts analysis record

The evidence behind `flow-templates.md`, kept so the same method can be used again. 36 YouTube and 24 TikTok videos, 60 in all.

## Method: YouTube

- **Collected:** 2026-12-21
- **Tool:** yt-dlp. Only metadata and subtitles were fetched, not the videos.
- **Search terms:** 24, in two groups to keep the result general.
  - Agent tools, 12: claude code skills, AI agent tool, MCP server explained, cursor ai, codex cli, 클로드 코드, AI 에이전트, 바이브코딩 and others
  - General tools and apps, 12: developer tool, chrome extension you need, productivity app, SaaS product demo, new app launch, AI 툴 추천, 앱 추천 and others
- **Filtering:**
  - Used YouTube's "under 4 minutes" filter and kept only videos of 75 seconds or less. The Shorts-only filter returned nothing in yt-dlp.
  - Picked by views: 30 agent tool videos, and 20 of 50 general ones.
  - Removed 14 that were off topic: ETF ads, news, stock forecasts, a public service video with music only, podcast excerpts, games, a contest promotion, a way to get around free account limits, a Vietnamese video, videos with neither subtitles nor description.
  - 36 remained.
- **Classification:**
  - Read the subtitles with their times and split them into scene roles.
  - Classified the 9 with almost no speech by title, description and fragments of speech. The picture was not watched.

## Method: TikTok

- **Collected:** 2026-12-21
- **Tool:** Monid free features (provider `sft`). Each call cost 0 dollars, and 44 free calls were used.
  - Search: `/free/tiktok/search`
  - Subtitles: `/free/tiktok/transcript`
- **Search terms:** 12, with 20 videos each, sorted by likes.
  - claude code, AI agent tool, ai coding agent, mcp server, vibe coding app, ai tool you need
  - productivity app, chrome extension, new app launch, developer tools, 클로드 코드, AI 툴 추천
- **Filtering:**
  - From 145 videos of 15 to 90 seconds, picked 32 in English or Korean that introduce a tool or app. Minecraft servers, hand tools, songs and the like were left out.
  - 5 of them had no subtitles.
  - Reading the subtitles removed 3 more: bank news, a football song and a legal checklist.
  - 24 remained.
- **Classification:** the same as for YouTube. All 24 had speech.

## What is missing

- Instagram is not included.
- Screen composition (subtitle position, cut length) cannot be known from subtitles, so it was not analyzed.
- The videos are in English and Korean only. The flows have not been checked against shorts in other languages.

## Cautions when reading

- Views on large brand channels are inflated by ad spending. One Base44 ad has a billion views and 2,841 likes. So templates were not ranked by views or like ratio.
- TikTok videos were picked by likes, so they lean towards ones that did well. Their like ratios look more natural than those of brand videos on YouTube, but they were not used to rank templates either.
- The sample is small. "N out of M" shows a tendency only.
- Titles are kept in their original language.

## Classification by video: YouTube

| Template | Channel | Title | Length | Views | Likes | Speech |
|---|---|---|---|---|---|---|
| ① Launch announcement | Agentty Story | [Agentty: Run Claude Code, Codex & more AI codin…](https://www.youtube.com/watch?v=KhV8le5idLU) | 58 s | 8,385 | 5 | Yes |
| ① Launch announcement | CtrlAltWin | [Open-Source AI Coding Agent for VS Code / @true…](https://www.youtube.com/watch?v=s2SFS1Zdi9A) | 67 s | 278 | 31 | Yes |
| ① Launch announcement | MATLAB | [What is MATLAB MCP Server?](https://www.youtube.com/watch?v=8Yk363MHCgs) | 68 s | 6,694 | 81 | Yes |
| ① Launch announcement | ElevenLabs | [AI Agents on WhatsApp: Scalable Support with El…](https://www.youtube.com/watch?v=8eO3oytgQBU) | 43 s | 88,269,979 | 1,055 | Yes |
| ① Launch announcement | Google Chrome | [Gemini in Chrome: Help right where you need it](https://www.youtube.com/watch?v=56b9uHAcHYc) | 75 s | 69,803,590 | 2,526 | Yes |
| ① Launch announcement | Apple | [The new Mac mini with M6](https://www.youtube.com/watch?v=3WpzNmY35S4) | 43 s | 34,899,922 | 38,754 | Yes |
| ① Launch announcement | MoneyGram | [The New MoneyGram app is here! Download it now.](https://www.youtube.com/watch?v=EM7FmL-Z1eI) | 43 s | 2,357,181 | 22 | Yes |
| ① Launch announcement | Journal: Notes, Planner, | [Journal Planner App #digitalplanner #productivi…](https://www.youtube.com/watch?v=VqioNnUmjVg) | 30 s | 4,661,037 | 28 | Yes |
| ① Launch announcement | YouVersion | [YouVersion — The Bible App — God's Word to Us](https://www.youtube.com/watch?v=4k2AR4OU9jU) | 30 s | 251,858,567 | 106,889 | Yes |
| ① Launch announcement | IKEA | [Say Hej to IKEA Place](https://www.youtube.com/watch?v=UudV1VdFtuQ) | 58 s | 1,133,897 | - | Yes |
| ① Launch announcement | Ali Essam | [Meet Alphacode — The FREE Open-Source AI Coding…](https://www.youtube.com/watch?v=nDebHiktgjU) | 48 s | 218 | 4 | No |
| ① Launch announcement | Apple | [The new iPhone Duo: A foldable iPhone with the …](https://www.youtube.com/watch?v=6DPaNzHxq-w) | 35 s | 4,243,891 | 4,529 | Yes |
| ① Launch announcement | Apple | [The new Apple HomeView: Keep the whole home con…](https://www.youtube.com/watch?v=QeQAXuQpGEA) | 64 s | 1,251,559 | 14,744 | Yes |
| ① Launch announcement | Alta, AI GTM System of… | [Meet Katie, Alta's data-driven AI SDR Agent](https://www.youtube.com/watch?v=WDXXTI9YU-w) | 34 s | 30,265,089 | 172 | No |
| ② Task demo | Manifold | [MCP Server for AutoCAD Civil 3D](https://www.youtube.com/watch?v=Ef0dxwiEbuc) | 71 s | 2,854 | 12 | Yes |
| ② Task demo | Anthropic | [Creating custom Skills with Claude](https://www.youtube.com/watch?v=kS1MJFZWMq4) | 47 s | 336,184 | 1,655 | No |
| ② Task demo | Claude | [Introducing widgets on iOS](https://www.youtube.com/watch?v=Vyf_xvsn4Os) | 44 s | 2,059,501 | 28,379 | No |
| ② Task demo | Claude | [Your apps have moved into Claude](https://www.youtube.com/watch?v=Gy1jSeSzAhk) | 60 s | 7,248,712 | 3,679 | No |
| ② Task demo | The Fantastic Planet | [This Open Source AI Agent Tool is Insane](https://www.youtube.com/watch?v=sYjrtI1e1Qc) | 27 s | 6,925 | 528 | No |
| ② Task demo | OpenAI | [Introducing GPT-6 in ChatGPT with Intelligent UI](https://www.youtube.com/watch?v=IsL4dVezs18) | 70 s | 722,247 | 10,442 | Yes |
| ② Task demo | Unity | [Unity AI Open Beta / Launch Trailer](https://www.youtube.com/watch?v=pHRZm2BwNQc) | 59 s | 24,030,401 | 2,270 | No |
| ② Task demo | Google | [Introducing Gemini Omni: Create Anything from A…](https://www.youtube.com/watch?v=KUyRq7szZsM) | 54 s | 26,105,007 | 5,408 | No |
| ③ Walkthrough | Kimi AI | [Kimi Code, our open-source coding agent, just g…](https://www.youtube.com/watch?v=dH6SgFfMo3Y) | 36 s | 2,088,293 | 578 | Yes |
| ③ Walkthrough | Tips Howto | [How to Enable Device Code Authorization in Code…](https://www.youtube.com/watch?v=Jx7vIlG3N0Q) | 61 s | 3,415 | 8 | Yes |
| ③ Walkthrough | Carly AI | [How to Connect an MCP Server to ChatGPT (Missin…](https://www.youtube.com/watch?v=Zozqasw5SZU) | 58 s | 2,854 | 10 | Yes |
| ③ Walkthrough | TechRealm | [How to Download Videos from Any Website on Chro…](https://www.youtube.com/watch?v=LirkmLZKzgM) | 53 s | 850,529 | 759 | Yes |
| ④ News brief | Minute Tech | [This AI Coding Agent Model Fits on Your Phone (…](https://www.youtube.com/watch?v=CrPZBoriGKo) | 54 s | 174 | 1 | Yes |
| ④ News brief | AI에 날개를 달다 | [AI 에이전트를 과학자로! 과학 스킬 177개 (GitHub 별 5만 5천) / 에이…](https://www.youtube.com/watch?v=Ka2oYnCik1o) | 67 s | 276 | 3 | Yes |
| ④ News brief | Claude Code Updates | [Claude Code 2.1.261 — Prune Skills, Feed Claude…](https://www.youtube.com/watch?v=uoQjERC6dDE) | 57 s | 7,240 | 39 | Yes |
| ⑤ Concept explainer | AI, Crypto, & Quantum Di | [MCP Server vs MCP Service  Explained](https://www.youtube.com/watch?v=28ZtBtifTi8) | 30 s | 297 | 2 | Yes |
| ⑤ Concept explainer | 여기클릭 | [바이브 코딩(vibe coding)이란? 초등학생 버전 1분](https://www.youtube.com/watch?v=zzfEEo6z5qo) | 68 s | 1,508 | 3 | Yes |
| ⑤ Concept explainer | 커리어해커 알렉스 | [60초 만에 바이브코딩 배우기 - 레플릿의 모든 것](https://www.youtube.com/watch?v=ELzSmcvZ3cg) | 59 s | 4,290 | 64 | Yes |
| ⑤ Concept explainer | 한빛미디어 | [혼자 공부하는 바이브 코딩 with 클로드 코드 / "코딩을 몰라도 앱을 만들 수 있…](https://www.youtube.com/watch?v=I-niJcrRxEQ) | 61 s | 178,404 | 262 | Yes |
| ⑥ Story | Base44 | [Introducing Base44’s Big Game Full Ad “It’s App…](https://www.youtube.com/watch?v=kLdaIxDM-_Y) | 55 s | 1,036,416,974 | 2,841 | Yes |
| ⑥ Story | Base44 | [Your ideas, your apps—Base44](https://www.youtube.com/watch?v=oIcP3BOvyeY) | 56 s | 726,969,699 | 920 | Yes |
| ⑥ Story | 김망상 | [바이브코딩으로 오버워치 만들 수 있을까? (1시간 걸렸어요)](https://www.youtube.com/watch?v=X1cJeubdxEM) | 40 s | 14,732 | 90 | No |

## Classification by video: TikTok

| Template | Account | Opening words (description) | Length | Views | Likes |
|---|---|---|---|---|---|
| ④ News brief | @madimugc444 | [I wish I found this sooner 😫](https://www.tiktok.com/@madimugc444/video/7654996077086510349) | 42 s | 29,357,735 | 957,188 |
| ④ News brief | @kirkyuhnke | [Adobe Creative Suite has just been duplicate](https://www.tiktok.com/@kirkyuhnke/video/7694791889995762974) | 66 s | 7,946,557 | 748,808 |
| ④ News brief | @zackshutt | [ZeroHook is a new open-source Windows tool t](https://www.tiktok.com/@zackshutt/video/7717370059882007839) | 82 s | 906,661 | 98,178 |
| ④ News brief | @jackroberts____ | [Ten months of private Claude Code tuning jus](https://www.tiktok.com/@jackroberts____/video/7686206219912088865) | 40 s | 1,074,534 | 73,729 |
| ④ News brief | @zackshutt | [optimizerDuck is a free, open-source Windows](https://www.tiktok.com/@zackshutt/video/7713727009096092959) | 68 s | 717,386 | 70,635 |
| ④ News brief | @ai.amirtech | [Claude Can Now Act Like an AI Trading Desk. ](https://www.tiktok.com/@ai.amirtech/video/7708618905396268302) | 52 s | 957,242 | 61,880 |
| ④ News brief | @benkimball.ai | [This FREE AI Tool Turns YouTube Tutorials In](https://www.tiktok.com/@benkimball.ai/video/7712346103240248606) | 57 s | 573,527 | 61,367 |
| ④ News brief | @zackshutt | [Free Game Claimer is a free, open-source bro](https://www.tiktok.com/@zackshutt/video/7721018563779169567) | 72 s | 554,406 | 51,232 |
| ④ News brief | @chase_ai_ | [Craft Anything hit 35,000 GitHub stars in tw](https://www.tiktok.com/@chase_ai_/video/7709591746564427022) | 42 s | 524,940 | 40,882 |
| ⑦ List | @maverickgpt | [Best Ai tools in 2026](https://www.tiktok.com/@maverickgpt/video/7646676174059392286) | 28 s | 3,863,970 | 211,804 |
| ⑦ List | @sebintel | [Upgrade Claude Code with powerful plugins fo](https://www.tiktok.com/@sebintel/video/7695752696350903574) | 66 s | 1,503,599 | 102,779 |
| ⑦ List | @chase_ai_ | [link in bio to get my claude code masterclas](https://www.tiktok.com/@chase_ai_/video/7709023510118632718) | 81 s | 926,860 | 85,702 |
| ⑦ List | @ai.with.andrew | [Claude Code plugins help beat token limits w](https://www.tiktok.com/@ai.with.andrew/video/7712249063785254165) | 65 s | 1,087,927 | 76,304 |
| ⑦ List | @crystalchavis | [my top 5 free apps that have helped me get m](https://www.tiktok.com/@crystalchavis/video/7616104685421808926) | 61 s | 863,171 | 56,033 |
| ⑦ List | @nocode.joshua | [Claude can now make a cartoon, a 3D jet engi](https://www.tiktok.com/@nocode.joshua/video/7719625750252702996) | 72 s | 485,484 | 36,955 |
| ⑧ Maker story | @lihfolk | [I built a 40GB+ Obsidian Vault for Roblox de](https://www.tiktok.com/@lihfolk/video/7701541453754862861) | 82 s | 1,108,806 | 87,974 |
| ⑧ Maker story | @engineergirlfriend | [thank you everyone for the love and support ](https://www.tiktok.com/@engineergirlfriend/video/7270209708282252590) | 43 s | 736,004 | 77,059 |
| ⑧ Maker story | @mason.carousel | [Just launched a new app as a solo developer.](https://www.tiktok.com/@mason.carousel/video/7637153325175049479) | 69 s | 217,353 | 33,282 |
| ⑥ Story | @whatif.sim | [How to make viral 3D videos with Claude Code](https://www.tiktok.com/@whatif.sim/video/7701790220236131597) | 63 s | 2,169,716 | 159,423 |
| ⑥ Story | @sophia.designsthings | [i thought this was a scam but apparently not](https://www.tiktok.com/@sophia.designsthings/video/7661119222595996958) | 74 s | 679,075 | 52,266 |
| ⑥ Story | @daniel.corey1001 | [I gave an AI agent $200 and a 30 day directi](https://www.tiktok.com/@daniel.corey1001/video/7620561059778284831) | 58 s | 1,289,189 | 49,429 |
| ③ Walkthrough | @wchan28 | [1. Watermark remover: https://github.com/gui](https://www.tiktok.com/@wchan28/video/7710083096259038477) | 35 s | 762,968 | 55,654 |
| ③ Walkthrough | @ai.with.ni | [Everyone talks about vibe coding but nobody ](https://www.tiktok.com/@ai.with.ni/video/7609623318043380999) | 63 s | 1,260,626 | 51,563 |
| ② Task demo | @mattupham | [Claude can now build custom iPhone Home Scre](https://www.tiktok.com/@mattupham/video/7720387714440269087) | 40 s | 1,199,763 | 70,283 |
