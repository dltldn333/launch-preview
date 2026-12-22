# launch-preview

[English](README.md) · **한국어** · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [Español](README.es.md)

아직 만들지 않은 제품을 "이미 출시됐다"고 치고, 그 출시 모습을 웹페이지 한 장으로 미리 만들어 보는 Claude 스킬입니다. 홍보물이 아니라 아이디어를 검증하는 도구입니다.

먼저 한 문장, 불편, 요청과 결과, 한계 같은 재료를 한 번에 뽑습니다. 그 재료로 탭 세 개짜리 사이트를 조립합니다.

- **상세페이지:** 뽑은 재료로 조립한 출시 페이지.
- **콘티:** 숏폼 프리셋 여덟 개의 장면별 화면과 대본. 도구와 앱을 소개하는 실제 숏폼 60개를 분석해서 뽑았습니다.
- **문서:** 제품을 쓰는 순서와 문서 목차.

채우지 못한 재료는 페이지에 "빈칸"으로 그대로 남습니다. 그 빈칸이 출시 전에 고칠 약점입니다.

## 언어

요청한 언어로 만듭니다. 한국어로 부탁하면 페이지, 대본, 질문이 모두 한국어로 나옵니다. 다른 언어로 받고 싶으면 요청에 적으면 됩니다.

## 설치

macOS, Linux:

```bash
git clone https://github.com/dltldn333/launch-preview ~/.claude/skills/launch-preview
```

Windows (PowerShell):

```powershell
git clone https://github.com/dltldn333/launch-preview "$HOME\.claude\skills\launch-preview"
```

## 사용법

Claude Code에서 아이디어를 말하고 출시 모습을 보여 달라고 하세요.

> 영수증 사진으로 더치페이를 계산해 주는 앱을 만들고 싶어. 이미 출시됐다 치고 보여 줘.

시작할 때 로고, PRD, 화면 캡처 같은 참고 자료가 있는지 먼저 묻습니다. 있으면 거기에 맞추고, 없으면 바로 진행합니다.

페이지를 만들기 전에 컨셉과 색 조합을 몇 가지 보여 주고 고르게 합니다.

## 구성

- `SKILL.md`: 스킬 본문, 작업 순서
- `references/source-brainstorm.md`: 재료 스물네 개와 뽑는 방법, 카피 규칙
- `references/copy-ko.md`: 한국어로 만들 때 더 보는 카피 규칙
- `references/landing-assembly.md`: 기능과 소구 포인트 고르기, 섹션 순서, 경우별 배치
- `references/landing-design.md`: 컨셉과 색을 먼저 묻는 방법, 디자인 규칙, 점과 선으로 장면 만들기 (일부는 unslop, CC BY 4.0)
- `references/type-system.md`: 글꼴과, 상세페이지·콘티·문서가 함께 쓰는 여덟 가지 글자 크기
- `references/conti-format.md`: 콘티 배치, 화면과 대본 규칙, 언어별 설정
- `references/flow-templates.md`: 숏폼 흐름 여덟 가지
- `references/shorts-analysis.md`: 숏폼 60개(YouTube 36개, TikTok 24개)를 분석한 방법
- `references/docs-landing-analysis.md`: 도구 100개의 문서와 상세페이지를 견준 결과
- `references/docs-landing-tools.md`, `references/docs-landing/`: 그 100개의 목록과 도구별 분석표 (분석표는 한국어)
- `assets/example-site.html`: 탭 세 개가 든 완성 예시 (한국어)
- `assets/example-directions.html`: 스타일 방향을 견주는 예시 (한국어)

스킬 본문과 참고 문서는 영어로 쓰여 있습니다.

## 라이선스

[MIT](LICENSE)입니다. `references/landing-design.md`에서 Damir Sokolovsky의 [unslop](https://x.com/heydamir)을 고쳐 쓴 디자인 규칙은 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)을 따르니 출처 표시를 남겨 주세요.
