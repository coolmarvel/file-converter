---
title: 클래식 UI 가이드
created: 2026-09-21
updated: 2026-12-01
domain: ui
---

# 클래식 UI 가이드

v1.4.0 부터 화면은 자매 프로젝트(SH Compositor · sh-messenger · remote-assist · sh-web-editor)와 같은 **클래식** 문법이다.
v1.5.4 부터 값과 규칙은 sh-design-system 0.1.3 (`sh-classic`, 테마 `brand-compositor`)을 따른다.
**규칙(계약)은 루트 `DESIGN.md`**, 결정 배경은 ADR-0007·ADR-0009. 이 문서는 현재 구현과 코드 위치만 적는다.

## 토큰 (`src/renderer/src/styles/tokens.ts`)

- 값은 `design-tokens/js/tokens.js`(sh-ds 생성 파일, 직접 고치지 않음)에서 import 해서 `color`·`font`·`size`·`space`·`shadow`·`icon` 으로 묶는다.
  앱 전용 값만 여기 둔다: `size.fileRow` 34 · `size.sidebar` 220 · `size.thumb` 26.
- `applyTokens()`(main.tsx)가 `--c-*`·`--size-*`·`--k-*`(크롬 스킨) 변수를 `:root` 에 쓴다. `base.css` 의 스크롤바(`--size-scrollbar`)·체크박스(`--size-checkbox`)가 이 변수를 읽는다.
- MUI 재스킨: `theme.ts`. 컴포넌트 sx 에 색·크기 리터럴 금지, 토큰만.
- 회귀 검사: `test/design-system.test.ts` (토큰 = 생성 파일, 기본 스킨 회색, 맑은 고딕, 10px 이상 정수 글자, MUI 아이콘 없음).

## 스킨 (`styles/skins.ts`)

sh-design-system 의 스킨 테마(`dist/skin-*`) 값으로 만든 13종 표(회색 = brand-compositor 기본 크롬). 보기 → 스킨.
기본은 회색(`DEFAULT_SKIN`). 메뉴에서 고르면 localStorage `fc.skin` + `fc.skin.chosen` 에 기억한다.
v1.5.3 까지는 시작할 때마다 기본 파랑을 저장했으므로, 고른 표시 없이 남은 `blue` 는 기본값으로 보고 회색을 쓴다(`loadSkin`).

## 아이콘 (`components/icons.tsx`)

두 색 평면 아이콘 `Ico.*`(16 격자, `icon.*` 팔레트) + 단색 픽셀 글리프 `Glyph.*`(`currentColor`). SH Compositor 와 같은 파일이다.
버튼 부품(`bar.tsx`, `theme.ts MuiIconButton`)은 아이콘 색을 덮지 않고 비활성일 때 `opacity: 0.35` 만 준다(`disabledIconSx`).

## 화면 골격 (`App.tsx`)

```
TitleBar(28)   앱 마크 · 제목 - 파일명          ─ □ ✕      components/chrome/TitleBar.tsx (frame:false + win:* IPC)
MenuBar(22)    파일 편집 이미지 도구 보기 도움말            components/chrome/MenuBar.tsx (App 의 menus 배열)
ConvertToolbar(30)  목록·열기 │ 실행취소 │ 대상 버튼 │ [변환 후 저장]
OptionsBar(34) 대상별 옵션 — 넘치면 오른쪽 » 로 펼침
[FileSidebar 220 │ Preview(뷰어 툴바 + 어두운 스테이지)]
StatusBar(22)  메시지·진행 막대 │ 파일 수 │ 원본·출력 크기 │ dpi │ 쪽 │ 배율 │ 제작 크레딧
```

## 부품 (`components/bar.tsx`, `components/dialogs/parts.tsx`)

- `ToolButton`(평면 툴바 버튼), `ToggleChip`/`IconToggle`(베벨 토글, 켜지면 눌린 면), `IconBevel`, `SliderControl`(값 버튼 → 슬라이더 팝오버),
  `PaletteControl`(정사각 10×2 팔레트 + 다른 색), `BarInput`, `Group`(글자 라벨), `GDivider`(1px 단선 구분선), `Hint`.
- 대화상자: `ClassicDialog`(제목 띠 끌어 옮기기 · Enter 확인 · Esc 취소), `GroupBox`(fieldset/legend), `Row`, `Check`, `SliderRow`, `Note`.
- 대화상자 8종(이미지·캔버스 크기, 내보내기, 보정, 필터, 효과, 원근 보정, 정보)은 `React.lazy` — 열 때만 로드·마운트. 탭은 `dialogs/tabs.tsx` `ClassicTabs`.

## 메뉴 = 단축키 (App `menus` 와 `keyRef` 가 1:1)

| 키 | 동작 |
|---|---|
| Ctrl+O / Ctrl+V / Ctrl+S | 열기 / 붙여넣기 / 변환 후 저장 |
| Ctrl+Z / Ctrl+Y | 실행취소 / 다시실행 |
| Ctrl+Alt+I / Ctrl+Alt+C | 이미지 크기 / 캔버스 크기 |
| Ctrl+M / Ctrl+Shift+L / Ctrl+I | 보정 / 자동 레벨 / 반전 |
| Ctrl+Alt+Shift+S | 내보내기 미리보기 (JPEG·WebP) |
| Ctrl+Shift+P / Ctrl+Shift+F / Ctrl+Shift+E | 원근 보정·기울기 / 필터 / 효과 |
| Ctrl+Shift+C | 결과를 클립보드로 복사 |
| C · Esc | 자르기 켜기/끄기 (드래그 중 Shift 비율 고정 · Alt 가운데 대칭) |
| Ctrl+= / Ctrl+− / Ctrl+0 / Ctrl+1 · Ctrl+휠 | 확대 / 축소 / 맞춤 / 실제 크기 |
| Ctrl+B · Del · Alt | 파일 목록 / 선택 파일 제거 / 메뉴 열기 |

입력칸에 포커스가 있으면 Ctrl+O·Ctrl+S 외의 앱 단축키는 양보한다(`isTyping`).

## 하지 말 것

- 라운드·큰 그림자·큰 여백·아이콘만 있는 모호한 버튼(툴바 버튼은 툴팁 필수).
- 새 색 hex 를 컴포넌트에 직접. 크롬 색은 `chrome.*`, 나머지는 `color.*`.
- MUI Select 의 `aria-label` 은 콤보박스에 안 붙는다 — `SelectDisplayProps={{ 'aria-label': … }}` 를 쓴다(E2E·스크린리더).
