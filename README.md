# launch-preview

아직 만들지 않은 제품을 "이미 출시됐다"고 치고, 그 출시 모습을 사이트 한 장으로 미리 만들어 보는 Claude 스킬이다. 목적은 홍보가 아니라 검증이다.

먼저 소스(한 문장, 불편, 요청과 결과, 한계 같은 재료)를 브레인스토밍으로 한 번에 뽑는다. 그 소스로 사이트를 조립한다. 사이트에는 탭이 세 개 있다.

- **상세페이지:** 소스로 조립한 출시 랜딩 페이지.
- **콘티:** 숏폼 프리셋 여덟 개의 장면별 화면과 대본. 프리셋은 실제 도구·앱 소개 숏폼 60개를 분석해서 뽑았다.
- **문서:** 개발자 문서의 목차.

채우지 못한 소스는 "빈칸"으로 그대로 보인다. 빈칸이 곧 출시 전에 고칠 약점이다.

## 설치

```powershell
git clone https://github.com/dltldn333/launch-preview "$HOME\.claude\skills\launch-preview"
```

## 구성

- `SKILL.md`: 스킬 본문, 작업 순서
- `references/source-brainstorm.md`: 소스 스물네 개와 브레인스토밍 진행 방법, `sources.md` 형식
- `references/landing-assembly.md`: 소스로 상세페이지를 조립하는 섹션 순서와 빈칸 상자
- `references/conti-format.md`: 프리셋 여덟 개 배치, 콘티 화면 규칙과 대본 규칙
- `references/flow-templates.md`: 숏폼 흐름 템플릿 여덟 가지 (실제 도구·앱 소개 숏폼 60개 분석: YouTube 36개, TikTok 24개)
- `references/shorts-analysis.md`: 분석 방법과 영상별 분류
- `references/docs-landing-analysis.md`: 도구 100개의 문서와 상세페이지를 견준 결과. 기능 고르기, 배치와 그림, 소구 포인트와 차밍 포인트 잡는 규칙
- `references/docs-landing-tools.md`, `references/docs-landing/`: 그 100개의 목록과 도구마다의 분석표
- `references/landing-design.md`: 컨셉과 색을 먼저 묻는 방법, 상세페이지 디자인 규칙 (일부는 unslop, CC BY 4.0)
- `assets/example-site.html`: 완성 예시 (세 탭)
- `assets/example-directions.html`: 스타일 방향 시안 예시
