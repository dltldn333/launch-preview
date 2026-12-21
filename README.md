# launch-preview

아직 만들지 않은 제품을 "이미 출시됐다"고 치고, 그 출시 모습을 사이트 한 장으로 미리 만들어 보는 Claude 스킬이다. 목적은 홍보가 아니라 검증이다.

사이트에는 탭이 세 개 있다.

- **상세페이지:** 출시 랜딩 페이지.
- **콘티:** 세로 숏폼 영상의 장면별 화면과 대본.
- **문서:** 개발자 문서의 목차.

## 설치

```powershell
git clone https://github.com/dltldn333/launch-preview "$HOME\.claude\skills\launch-preview"
```

## 구성

- `SKILL.md`: 스킬 본문, 작업 순서
- `references/conti-format.md`: 콘티 화면 규칙과 대본 규칙
- `references/flow-templates.md`: 숏폼 흐름 템플릿 여덟 가지 (실제 도구·앱 소개 숏폼 60개 분석: YouTube 36개, TikTok 24개)
- `references/shorts-analysis.md`: 분석 방법과 영상별 분류
- `assets/example-site.html`: 완성 예시 (세 탭)
- `assets/example-directions.html`: 스타일 방향 시안 예시
