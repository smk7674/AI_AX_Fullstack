# TIL Day23 (2026-12-01) HTML 기초

> **HTML은 상자를 그리는 것이 아니라, 내용에 역할과 관계를 붙이는 것**

## 1. HTML과 기본 구조

- **HTML** (HyperText Markup Language): 다른 문서로 연결되는 텍스트(HyperText)에 역할을 표시(Markup)하는 언어
- **태그**: `<시작태그>내용</끝태그>` / 닫는 태그가 없는 것: `br` `hr` `img` `input` `meta`
- **웹**: 문서끼리 연결한 것 / **HTTP**: 문서를 주고받는 규칙

```html
<!DOCTYPE html>
<html lang="ko">                  <!-- 언어: 한국어 -->
<head>                            <!-- 눈에 안 보이는 설정 -->
  <meta charset="UTF-8">          <!-- 글자 깨짐 방지 -->
  <meta name="viewport" content="width=device-width, initial-scale=1.0"> <!-- 기기 너비에 맞춤(반응형) -->
  <meta name="description" content="페이지 설명">  <!-- 검색 결과 설명 문구 -->
  <title>탭 제목</title>
</head>
<body>화면에 보이는 내용</body>
</html>
```

## 2. 텍스트 · 목록

| 태그 | 역할 |
|---|---|
| `h1`~`h6` | 제목 (숫자가 작을수록 큰 제목, **h1은 페이지에 하나**) |
| `p` | 문단 |
| `span` | 줄바꿈 없이 글자 묶기 |
| `br` / `hr` | 줄바꿈 / 구분선 |
| `strong` / `mark` | 중요한 내용 강조 / 형광펜 표시 |
| `ul` > `li` | 순서 **없는** 목록 (순서가 바뀌어도 의미 같음: 장보기) |
| `ol` > `li` | 순서 **있는** 목록 (순서가 바뀌면 의미 달라짐: 레시피) |

- `ol` 속성: `start="6"` 시작 번호, `reversed` 번호 거꾸로

## 3. 링크 `a`

```html
<a href="https://www.naver.com">외부 사이트</a>
<a href="연습.html">같은 폴더</a>
<a href="pages/연습2.html">하위 폴더</a>
<a href="https://github.com" target="_blank" rel="noopener noreferrer">새 창</a>
```

- `target="_blank"`: 새 창(탭)으로 열기
- `noopener`: 새 창이 원래 페이지를 조작하지 못하게 함
- `noreferrer`: 어디서 왔는지(출처) 숨김
- `<a>` 안에 `<img>`를 넣으면 이미지 링크 → **`alt`에 이동할 곳을 적기**

## 4. 이미지 `img`

```html
<img src="주소" alt="겨울 신상품 할인 배너" width="1000" height="700" fetchpriority="high">
<img src="주소" alt="가죽 구두" width="1000" height="700" loading="lazy" decoding="async">
```

| 속성 | 역할 |
|---|---|
| `src` | 이미지 경로 |
| `alt` | 사진을 못 봐도 이해되는 설명 (`"이미지"` ✕ → `"가죽 구두"` ○) |
| `width` `height` | 자리를 미리 확보 → 화면 밀림 방지 |
| `fetchpriority="high"` | 먼저 다운로드 |
| `loading="lazy"` | 스크롤로 가까워지면 다운로드 |
| `decoding="async"` | 이미지 해석 때문에 화면이 버벅이는 것 완화 |

> **실무 공식:** 첫 화면 큰 배너 = `fetchpriority="high"` / 화면 아래 이미지 = `loading="lazy"`
> (한 이미지에 둘을 같이 쓰지 않기)

## 5. 입력 `input`

| type | 특징 | 함께 쓰는 속성 |
|---|---|---|
| `text` | 한 줄 입력 | `placeholder` `minlength` `maxlength` |
| `password` | 글자 가림 | `minlength="4"` `maxlength="10"` `autocomplete` |
| `email` | `@` 등 이메일 형식 검사 | `required` |
| `tel` | 형식 검사 없음, 모바일 숫자 키패드 | `pattern` |
| `checkbox` | **여러 개** 선택 | |
| `radio` | **하나만** 선택 | 같은 그룹은 **`name`을 같게** |
| `button` | 버튼 | `value` = 버튼 글자 |

- `placeholder`: 입력 전 안내 문구 / `required`: 빈칸 금지 / `autocomplete`: 자동완성 설정
- 전화번호 패턴 `01[0-9]-?[0-9]{3,4}-?[0-9]{4}`
  - `[0-9]` 숫자 한 개 · `-?` 하이픈은 있어도 없어도 됨 · `{3,4}` 3~4번 반복
- ⚠️ **입력값 검사는 `<form>` 안에서 제출할 때 작동** (`type="button"`은 제출하지 않음)

## 6. 태그 고르는 순서

1. **영역**: 상단? 중앙? 하단?
2. **제목**: 큰제목 `h1` → `h2` → `h3`
3. **내용 형태**: 표? 목록? 입력?
4. **사용자 행동**: 페이지 이동 = `a` / 동작 = `button`

## 7. VS Code 단축키

`!`+`Enter` 기본 구조 · `Ctrl+Space` 자동완성 · `Ctrl+A` → `Ctrl+K`, `Ctrl+F` 코드 정렬

## 헷갈리기 쉬운 것

- [ ] `ul`과 `ol`의 기준은? → 순서가 바뀌면 의미가 달라지는가
- [ ] `radio`가 여러 개 선택된다면? → `name`이 서로 다르거나 없음
- [ ] `email`의 `@` 검사는 `required` 덕분? → 아니다. 형식 검사는 `type="email"`, `required`는 빈칸 검사
- [ ] 철자 주의: `form`(~~from~~) · `autocomplete`(~~autocomplate~~) · `loading`(~~loding~~)
