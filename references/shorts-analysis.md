# 숏폼 분석 기록

`flow-templates.md`의 근거다. 다시 분석할 때 같은 방법을 쓸 수 있게 남긴다. YouTube 36개와 TikTok 24개, 모두 60개다.

## 방법: YouTube

- **수집일:** 2026-12-21
- **도구:** yt-dlp. 영상은 받지 않고, 메타데이터와 자막만 받았다.
- **검색어:** 24개. 범용성을 위해 두 묶음으로 나눴다.
  - 에이전트 도구 12개: claude code skills, AI agent tool, MCP server explained, cursor ai, codex cli, 클로드 코드, AI 에이전트, 바이브코딩 등
  - 일반 도구·앱 12개: developer tool, chrome extension you need, productivity app, SaaS product demo, new app launch, AI 툴 추천, 앱 추천 등
- **거르기:**
  - YouTube의 "4분 미만" 검색 필터를 쓰고, 그중 75초 이하만 남겼다. 쇼츠 전용 필터는 yt-dlp에서 결과가 나오지 않았다.
  - 조회수 순으로 에이전트 도구 30개와 일반 50개 중 20개를 골랐다.
  - 주제에서 벗어난 영상은 뺐다. ETF 광고, 뉴스, 주가 전망, 음악만 있는 공익 영상, 팟캐스트 발췌, 게임, 공모전 홍보, 무료 계정 우회 방법, 베트남어 영상, 자막과 설명이 모두 없는 영상 등 14개다.
  - 남은 것은 36개다.
- **분류:**
  - 자막을 시각과 함께 읽고 장면 역할을 나눴다.
  - 대사가 거의 없는 9개는 제목, 설명란, 대사 조각으로 분류했다. 화면은 보지 않았다.

## 방법: TikTok

- **수집일:** 2026-12-21
- **도구:** Monid 무료 기능 (`sft` 제공자). 비용은 호출마다 0달러였고, 무료 호출 44회를 썼다.
  - 검색: `/free/tiktok/search`
  - 자막: `/free/tiktok/transcript`
- **검색어:** 12개, 각각 좋아요 순으로 20개씩 받았다.
  - claude code, AI agent tool, ai coding agent, mcp server, vibe coding app, ai tool you need
  - productivity app, chrome extension, new app launch, developer tools, 클로드 코드, AI 툴 추천
- **거르기:**
  - 15~90초 영상 145개 중에서 도구나 앱을 소개하는 영어·한국어 영상 32개를 골랐다. 마인크래프트 서버, 공구, 노래 영상 같은 것은 뺐다.
  - 그중 5개는 자막이 없었다.
  - 자막을 읽고 3개를 더 뺐다. 은행 뉴스, 축구 노래, 법적 체크리스트다.
  - 남은 것은 24개다.
- **분류:** YouTube와 같은 방법이다. 24개 모두 대사가 있었다.

## 빠진 것

- Instagram은 넣지 않았다.
- 화면 구성(자막 위치, 컷 길이)은 자막만으로는 알 수 없어서 분석하지 않았다.

## 읽을 때 주의

- 큰 브랜드 채널의 조회수는 광고 집행으로 부풀려져 있다. 예를 들어 Base44 광고는 조회수 10억에 좋아요가 2,841이다. 그래서 조회수나 좋아요 비율로 템플릿의 성과 순위를 매기지 않았다.
- TikTok은 좋아요 순으로 뽑았다. 그래서 잘 된 영상 쪽으로 치우쳐 있다. 좋아요 비율은 YouTube 브랜드 영상보다 자연스럽지만, 이것도 템플릿의 성과 순위로 쓰지 않았다.
- 표본이 작아서 "몇 개 중 몇 개"는 경향일 뿐이다.

## 영상별 분류: YouTube

| 템플릿 | 채널 | 제목 | 길이 | 조회수 | 좋아요 | 대사 |
|---|---|---|---|---|---|---|
| ① 출시 선언형 | Agentty Story | [Agentty: Run Claude Code, Codex & more AI codin…](https://www.youtube.com/watch?v=KhV8le5idLU) | 58초 | 8,385 | 5 | 있음 |
| ① 출시 선언형 | CtrlAltWin | [Open-Source AI Coding Agent for VS Code / @true…](https://www.youtube.com/watch?v=s2SFS1Zdi9A) | 67초 | 278 | 31 | 있음 |
| ① 출시 선언형 | MATLAB | [What is MATLAB MCP Server?](https://www.youtube.com/watch?v=8Yk363MHCgs) | 68초 | 6,694 | 81 | 있음 |
| ① 출시 선언형 | ElevenLabs | [AI Agents on WhatsApp: Scalable Support with El…](https://www.youtube.com/watch?v=8eO3oytgQBU) | 43초 | 88,269,979 | 1,055 | 있음 |
| ① 출시 선언형 | Google Chrome | [Gemini in Chrome: Help right where you need it](https://www.youtube.com/watch?v=56b9uHAcHYc) | 75초 | 69,803,590 | 2,526 | 있음 |
| ① 출시 선언형 | Apple | [The new Mac mini with M6](https://www.youtube.com/watch?v=3WpzNmY35S4) | 43초 | 34,899,922 | 38,754 | 있음 |
| ① 출시 선언형 | MoneyGram | [The New MoneyGram app is here! Download it now.](https://www.youtube.com/watch?v=EM7FmL-Z1eI) | 43초 | 2,357,181 | 22 | 있음 |
| ① 출시 선언형 | Journal: Notes, Planner, | [Journal Planner App #digitalplanner #productivi…](https://www.youtube.com/watch?v=VqioNnUmjVg) | 30초 | 4,661,037 | 28 | 있음 |
| ① 출시 선언형 | YouVersion | [YouVersion — The Bible App — God's Word to Us](https://www.youtube.com/watch?v=4k2AR4OU9jU) | 30초 | 251,858,567 | 106,889 | 있음 |
| ① 출시 선언형 | IKEA | [Say Hej to IKEA Place](https://www.youtube.com/watch?v=UudV1VdFtuQ) | 58초 | 1,133,897 | - | 있음 |
| ① 출시 선언형 | Ali Essam | [Meet Alphacode — The FREE Open-Source AI Coding…](https://www.youtube.com/watch?v=nDebHiktgjU) | 48초 | 218 | 4 | 없음 |
| ① 출시 선언형 | Apple | [The new iPhone Duo: A foldable iPhone with the …](https://www.youtube.com/watch?v=6DPaNzHxq-w) | 35초 | 4,243,891 | 4,529 | 있음 |
| ① 출시 선언형 | Apple | [The new Apple HomeView: Keep the whole home con…](https://www.youtube.com/watch?v=QeQAXuQpGEA) | 64초 | 1,251,559 | 14,744 | 있음 |
| ① 출시 선언형 | Alta | AI GTM System of  | [Meet Katie, Alta's data-driven AI SDR Agent](https://www.youtube.com/watch?v=WDXXTI9YU-w) | 34초 | 30,265,089 | 172 | 없음 |
| ② 작업 시연형 | Manifold | [MCP Server for AutoCAD Civil 3D](https://www.youtube.com/watch?v=Ef0dxwiEbuc) | 71초 | 2,854 | 12 | 있음 |
| ② 작업 시연형 | Anthropic | [Creating custom Skills with Claude](https://www.youtube.com/watch?v=kS1MJFZWMq4) | 47초 | 336,184 | 1,655 | 없음 |
| ② 작업 시연형 | Claude | [Introducing widgets on iOS](https://www.youtube.com/watch?v=Vyf_xvsn4Os) | 44초 | 2,059,501 | 28,379 | 없음 |
| ② 작업 시연형 | Claude | [Your apps have moved into Claude](https://www.youtube.com/watch?v=Gy1jSeSzAhk) | 60초 | 7,248,712 | 3,679 | 없음 |
| ② 작업 시연형 | The Fantastic Planet | [This Open Source AI Agent Tool is Insane](https://www.youtube.com/watch?v=sYjrtI1e1Qc) | 27초 | 6,925 | 528 | 없음 |
| ② 작업 시연형 | OpenAI | [Introducing GPT-6 in ChatGPT with Intelligent UI](https://www.youtube.com/watch?v=IsL4dVezs18) | 70초 | 722,247 | 10,442 | 있음 |
| ② 작업 시연형 | Unity | [Unity AI Open Beta / Launch Trailer](https://www.youtube.com/watch?v=pHRZm2BwNQc) | 59초 | 24,030,401 | 2,270 | 없음 |
| ② 작업 시연형 | Google | [Introducing Gemini Omni: Create Anything from A…](https://www.youtube.com/watch?v=KUyRq7szZsM) | 54초 | 26,105,007 | 5,408 | 없음 |
| ③ 따라하기형 | Kimi AI | [Kimi Code, our open-source coding agent, just g…](https://www.youtube.com/watch?v=dH6SgFfMo3Y) | 36초 | 2,088,293 | 578 | 있음 |
| ③ 따라하기형 | Tips Howto | [How to Enable Device Code Authorization in Code…](https://www.youtube.com/watch?v=Jx7vIlG3N0Q) | 61초 | 3,415 | 8 | 있음 |
| ③ 따라하기형 | Carly AI | [How to Connect an MCP Server to ChatGPT (Missin…](https://www.youtube.com/watch?v=Zozqasw5SZU) | 58초 | 2,854 | 10 | 있음 |
| ③ 따라하기형 | TechRealm | [How to Download Videos from Any Website on Chro…](https://www.youtube.com/watch?v=LirkmLZKzgM) | 53초 | 850,529 | 759 | 있음 |
| ④ 소식 브리핑형 | Minute Tech | [This AI Coding Agent Model Fits on Your Phone (…](https://www.youtube.com/watch?v=CrPZBoriGKo) | 54초 | 174 | 1 | 있음 |
| ④ 소식 브리핑형 | AI에 날개를 달다 | [AI 에이전트를 과학자로! 과학 스킬 177개 (GitHub 별 5만 5천) / 에이…](https://www.youtube.com/watch?v=Ka2oYnCik1o) | 67초 | 276 | 3 | 있음 |
| ④ 소식 브리핑형 | Claude Code Updates | [Claude Code 2.1.261 — Prune Skills, Feed Claude…](https://www.youtube.com/watch?v=uoQjERC6dDE) | 57초 | 7,240 | 39 | 있음 |
| ⑤ 개념 설명형 | AI, Crypto, & Quantum Di | [MCP Server vs MCP Service  Explained](https://www.youtube.com/watch?v=28ZtBtifTi8) | 30초 | 297 | 2 | 있음 |
| ⑤ 개념 설명형 | 여기클릭 | [바이브 코딩(vibe coding)이란? 초등학생 버전 1분](https://www.youtube.com/watch?v=zzfEEo6z5qo) | 68초 | 1,508 | 3 | 있음 |
| ⑤ 개념 설명형 | 커리어해커 알렉스 | [60초 만에 바이브코딩 배우기 - 레플릿의 모든 것](https://www.youtube.com/watch?v=ELzSmcvZ3cg) | 59초 | 4,290 | 64 | 있음 |
| ⑤ 개념 설명형 | 한빛미디어 | [혼자 공부하는 바이브 코딩 with 클로드 코드 / "코딩을 몰라도 앱을 만들 수 있…](https://www.youtube.com/watch?v=I-niJcrRxEQ) | 61초 | 178,404 | 262 | 있음 |
| ⑥ 이야기형 | Base44 | [Introducing Base44’s Big Game Full Ad “It’s App…](https://www.youtube.com/watch?v=kLdaIxDM-_Y) | 55초 | 1,036,416,974 | 2,841 | 있음 |
| ⑥ 이야기형 | Base44 | [Your ideas, your apps—Base44](https://www.youtube.com/watch?v=oIcP3BOvyeY) | 56초 | 726,969,699 | 920 | 있음 |
| ⑥ 이야기형 | 김망상 | [바이브코딩으로 오버워치 만들 수 있을까? (1시간 걸렸어요)](https://www.youtube.com/watch?v=X1cJeubdxEM) | 40초 | 14,732 | 90 | 없음 |

## 영상별 분류: TikTok

| 템플릿 | 계정 | 첫 문구 (설명란) | 길이 | 조회수 | 좋아요 |
|---|---|---|---|---|---|
| ④ 소식 브리핑형 | @madimugc444 | [I wish I found this sooner 😫](https://www.tiktok.com/@madimugc444/video/7654996077086510349) | 42초 | 29,357,735 | 957,188 |
| ④ 소식 브리핑형 | @kirkyuhnke | [Adobe Creative Suite has just been duplicate](https://www.tiktok.com/@kirkyuhnke/video/7694791889995762974) | 66초 | 7,946,557 | 748,808 |
| ④ 소식 브리핑형 | @zackshutt | [ZeroHook is a new open-source Windows tool t](https://www.tiktok.com/@zackshutt/video/7717370059882007839) | 82초 | 906,661 | 98,178 |
| ④ 소식 브리핑형 | @jackroberts____ | [Ten months of private Claude Code tuning jus](https://www.tiktok.com/@jackroberts____/video/7686206219912088865) | 40초 | 1,074,534 | 73,729 |
| ④ 소식 브리핑형 | @zackshutt | [optimizerDuck is a free, open-source Windows](https://www.tiktok.com/@zackshutt/video/7713727009096092959) | 68초 | 717,386 | 70,635 |
| ④ 소식 브리핑형 | @ai.amirtech | [Claude Can Now Act Like an AI Trading Desk. ](https://www.tiktok.com/@ai.amirtech/video/7708618905396268302) | 52초 | 957,242 | 61,880 |
| ④ 소식 브리핑형 | @benkimball.ai | [This FREE AI Tool Turns YouTube Tutorials In](https://www.tiktok.com/@benkimball.ai/video/7712346103240248606) | 57초 | 573,527 | 61,367 |
| ④ 소식 브리핑형 | @zackshutt | [Free Game Claimer is a free, open-source bro](https://www.tiktok.com/@zackshutt/video/7721018563779169567) | 72초 | 554,406 | 51,232 |
| ④ 소식 브리핑형 | @chase_ai_ | [Craft Anything hit 35,000 GitHub stars in tw](https://www.tiktok.com/@chase_ai_/video/7709591746564427022) | 42초 | 524,940 | 40,882 |
| ⑦ 리스트형 | @maverickgpt | [Best Ai tools in 2026](https://www.tiktok.com/@maverickgpt/video/7646676174059392286) | 28초 | 3,863,970 | 211,804 |
| ⑦ 리스트형 | @sebintel | [Upgrade Claude Code with powerful plugins fo](https://www.tiktok.com/@sebintel/video/7695752696350903574) | 66초 | 1,503,599 | 102,779 |
| ⑦ 리스트형 | @chase_ai_ | [link in bio to get my claude code masterclas](https://www.tiktok.com/@chase_ai_/video/7709023510118632718) | 81초 | 926,860 | 85,702 |
| ⑦ 리스트형 | @ai.with.andrew | [Claude Code plugins help beat token limits w](https://www.tiktok.com/@ai.with.andrew/video/7712249063785254165) | 65초 | 1,087,927 | 76,304 |
| ⑦ 리스트형 | @crystalchavis | [my top 5 free apps that have helped me get m](https://www.tiktok.com/@crystalchavis/video/7616104685421808926) | 61초 | 863,171 | 56,033 |
| ⑦ 리스트형 | @nocode.joshua | [Claude can now make a cartoon, a 3D jet engi](https://www.tiktok.com/@nocode.joshua/video/7719625750252702996) | 72초 | 485,484 | 36,955 |
| ⑧ 메이커 이야기형 | @lihfolk | [I built a 40GB+ Obsidian Vault for Roblox de](https://www.tiktok.com/@lihfolk/video/7701541453754862861) | 82초 | 1,108,806 | 87,974 |
| ⑧ 메이커 이야기형 | @engineergirlfriend | [thank you everyone for the love and support ](https://www.tiktok.com/@engineergirlfriend/video/7270209708282252590) | 43초 | 736,004 | 77,059 |
| ⑧ 메이커 이야기형 | @mason.carousel | [Just launched a new app as a solo developer.](https://www.tiktok.com/@mason.carousel/video/7637153325175049479) | 69초 | 217,353 | 33,282 |
| ⑥ 이야기형 | @whatif.sim | [How to make viral 3D videos with Claude Code](https://www.tiktok.com/@whatif.sim/video/7701790220236131597) | 63초 | 2,169,716 | 159,423 |
| ⑥ 이야기형 | @sophia.designsthings | [i thought this was a scam but apparently not](https://www.tiktok.com/@sophia.designsthings/video/7661119222595996958) | 74초 | 679,075 | 52,266 |
| ⑥ 이야기형 | @daniel.corey1001 | [I gave an AI agent $200 and a 30 day directi](https://www.tiktok.com/@daniel.corey1001/video/7620561059778284831) | 58초 | 1,289,189 | 49,429 |
| ③ 따라하기형 | @wchan28 | [1. Watermark remover: https://github.com/gui](https://www.tiktok.com/@wchan28/video/7710083096259038477) | 35초 | 762,968 | 55,654 |
| ③ 따라하기형 | @ai.with.ni | [Everyone talks about vibe coding but nobody ](https://www.tiktok.com/@ai.with.ni/video/7609623318043380999) | 63초 | 1,260,626 | 51,563 |
| ② 작업 시연형 | @mattupham | [Claude can now build custom iPhone Home Scre](https://www.tiktok.com/@mattupham/video/7720387714440269087) | 40초 | 1,199,763 | 70,283 |
