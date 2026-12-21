# 숏폼 콘티 형식

## 흐름 고르기

흐름은 `flow-templates.md`의 여덟 템플릿 중에서 고른다. 실제 도구·앱 소개 숏폼 60개(YouTube 36개, TikTok 24개)를 나눠 보고 뽑은 것이다.

1. 출시 선언형
2. 작업 시연형
3. 따라하기형
4. 소식 브리핑형
5. 개념 설명형
6. 이야기형
7. 리스트형
8. 메이커 이야기형

장면별 역할과 대사 빈칸도 그 파일에 있다. 장면 메타 줄의 역할 칸에는 템플릿의 역할 이름을 쓴다. 예를 들면 "S2 · 0:05 · 기능 1 + 그래서"다.

## 여덟 개 모두 만든다

- 콘티는 여덟 프리셋을 모두 만든다. 대사는 `sources.md`의 소스로 채운다. 프리셋마다 새로 지어내지 않는다.
- 장면에 필요한 소스가 빈칸이면, 그 장면을 지우지 않는다.
  - 화면 칸은 비워 두고 점선 테두리만 남긴다.
  - 메타 줄 끝에 `· 빈칸 E4`처럼 비어 있는 소스를 적는다.
  - 대사 칸에는 "(빈칸: 경쟁 넷과 한 줄 차이)"처럼 무엇이 없는지만 적는다.
- ⑥ 이야기형은 네 판 중 소스가 가장 많이 채워진 판 하나로 만든다. 어느 판인지 메타 줄에 적는다.

### 배치

콘티 탭 맨 위에 프리셋 여덟 개를 고르는 칩 줄을 두고, 그 아래에 고른 프리셋의 장면 덱 하나만 보이게 한다. 탭 전환과 같은 방식으로 CSS만으로 동작한다.

- 덱마다 `id="deck-p1"` ~ `"deck-p8"`을 붙인다.
- 장면 id는 `p1-s1`처럼 프리셋 번호를 앞에 붙인다. 이전·다음 화살표와 점 링크도 이 id를 가리킨다.
- 빈칸이 있는 프리셋은 칩에 `<i class="gap"></i>` 점을 붙인다.

```html
<div class="view view-cards">
  <input class="pin" type="radio" name="preset" id="p1" checked>
  <!-- p2 ~ p8 도 같은 모양 -->
  <div class="presets">
    <label for="p1">① 출시 선언</label>
    <label for="p4">④ 소식 브리핑<i class="gap"></i></label>
    <!-- 여덟 개 -->
  </div>
  <div class="deck" id="deck-p1">
    <section class="slide" id="p1-s1" aria-label="① 장면 1 / 6">…</section>
  </div>
  <!-- deck-p2 ~ deck-p8 -->
  <p class="hint">좌우로 넘기거나 ← → 키</p>
</div>
```

```css
.pin{position:absolute;opacity:0;pointer-events:none}
.presets{display:flex;flex-wrap:wrap;justify-content:center;gap:6px;margin:0 auto 12px;max-width:960px}
.presets label{font-size:14px;padding:6px 12px;border-radius:8px;color:var(--sub);cursor:pointer;white-space:nowrap}
.presets .gap{display:inline-block;width:6px;height:6px;border-radius:3px;background:#F04452;margin-left:6px;vertical-align:middle}
.deck{display:none}
#p1:checked ~ #deck-p1, #p2:checked ~ #deck-p2, #p3:checked ~ #deck-p3, #p4:checked ~ #deck-p4,
#p5:checked ~ #deck-p5, #p6:checked ~ #deck-p6, #p7:checked ~ #deck-p7, #p8:checked ~ #deck-p8{display:flex}
#p1:checked ~ .presets [for=p1], #p2:checked ~ .presets [for=p2], #p3:checked ~ .presets [for=p3], #p4:checked ~ .presets [for=p4],
#p5:checked ~ .presets [for=p5], #p6:checked ~ .presets [for=p6], #p7:checked ~ .presets [for=p7], #p8:checked ~ .presets [for=p8]{background:var(--ink);color:#fff}
```

- 예시 사이트의 `.deck` 규칙(`display:flex`)은 위의 `.deck{display:none}`과 선택자 규칙으로 바꾼다.
- 칩 줄이 생긴 만큼 장면 화면이 줄어야 한다. 좁은 창에서는 칩 줄이 두 줄로 접힌다. `.frame`의 높이를 `min(calc(100vh - 272px),540px)`로 두면 두 줄일 때도 스크롤이 생기지 않았다. 그래도 콘티 탭에 스크롤이 생기지 않는지 다시 확인한다.
- 상세페이지에 새 클래스를 만들 때 다이어그램 클래스(`.app`, `.pilot`, `.agent`, `.mini` 등)와 이름이 겹치지 않게 한다. 겹치면 콘티 노드가 상세페이지 스타일을 받아 화면 밖으로 튄다.

방향키 스크립트는 보이는 덱을 찾아 넘기도록 바꾼다.

```js
document.addEventListener('keydown',function(e){
  if(!document.getElementById('t-cards').checked)return;
  if(e.key!=='ArrowRight'&&e.key!=='ArrowLeft')return;
  var d=[].find.call(document.querySelectorAll('.deck'),function(x){return x.offsetParent!==null});
  if(!d)return;
  d.scrollBy({left:(e.key==='ArrowRight'?1:-1)*d.clientWidth});e.preventDefault();
});
```

## 화면 규칙 (모든 템플릿 공통)

- 다이어그램만 그린다. 노드, 화살표, 아이콘, 흐린 줄로 표현한 글, 와이어 화면을 쓴다. 노드 라벨은 단어 수준으로 짧게 둔다.
- 헤드라인, 문장, 대사는 화면에 넣지 않는다. 대사는 대본 칸에만 있다.
- 마지막 장면은 강조색 배경으로 한 번 바꿔도 된다. 나머지는 흰 화면이다.
- 다이어그램 부품은 `assets/example-site.html`의 `.dia` 아래 클래스를 재사용한다.
  - `.node`(app / pilot / agent / bad / zero / ghost), `.ar`(화살표), `.pair`
  - `.chat`, `.ai`, `.cyc` + `.ret`(되돌아가는 고리), `.pc`(컴퓨터 테두리), `.mini`(앱 화면), `.cmds`

## 대본 규칙 (모든 템플릿 공통)

```
S2 · 0:05 · 기능 1 + 그래서  ← 모노체, 회색, 작게. 역할 칸에는 템플릿의 장면 역할
화면                          ← 회색 라벨
에이전트 셋이 각자 폴더에서…    ← 14px 회색, 아래에 얇은 구분선
대사                          ← 회색 라벨
"에이전트마다 폴더가 따로라서…"   ← 19px, 진하게(600), 검정
```

- 대사는 소리 내어 읽는 말투로 쓴다(해요체). 한 장면에 한두 문장이다.
- 대사 없는 판(작업 시연형에 흔하다)이면 "대사" 라벨 대신 "화면 글자"를 쓰고, 장면당 다섯 단어 안으로 둔다.
- 전체 길이는 30~60초다. 실제 표본의 중앙값은 YouTube 약 55초, TikTok 약 63초였다. 시각은 한국어 초당 약 4~5음절로 어림하고, 어림값이라고 밝힌다.
- 장면 수는 템플릿을 따른다. 대부분 5~6장면이다.
