# 숏폼 분석 기록

`flow-templates.md`의 근거다. 다시 분석할 때 같은 방법을 쓸 수 있게 남긴다.

## 방법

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
- **빠진 것:**
  - TikTok과 Instagram은 넣지 않았다. Monid 키가 없어서다.
  - 화면 구성(자막 위치, 컷 길이)은 자막만으로는 알 수 없어서 분석하지 않았다.

## 읽을 때 주의

- 큰 브랜드 채널의 조회수는 광고 집행으로 부풀려져 있다. 예를 들어 Base44 광고는 조회수 10억에 좋아요가 2,841이다. 그래서 조회수나 좋아요 비율로 템플릿의 성과 순위를 매기지 않았다.
- 표본이 36개라서 "몇 개 중 몇 개"는 경향일 뿐이다.

## 영상별 분류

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
