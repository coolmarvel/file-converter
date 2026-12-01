---
title: ADR-0009 디자인 토큰을 sh-design-system 0.1.3 (brand-compositor) 에서 받는다
created: 2026-12-01
status: accepted
---

# ADR-0009: 디자인 토큰을 sh-design-system 0.1.3 (brand-compositor) 에서 받는다

## 상태

Accepted (v1.5.4). ADR-0007 의 토큰 출처·글꼴·기본 크롬 부분을 대체한다.

## 맥락

ADR-0007(v1.4.0)에서 토큰을 `styles/tokens.ts` 에 손으로 적었고, 크롬 스킨은 sh-web-editor 의 스킨 CSS 에서 만든 표였다.
자매 앱의 공통 계약은 그사이 `~/sh-design-system`(sh-classic) 으로 모였고 0.1.3 에서 바뀐 것이 많다:
UI 글꼴을 돋움에서 맑은 고딕으로, 크롬 기본을 파랑에서 회색으로, 10px 미만·비정수 글자 금지, 데스크톱 아이콘은 두 색 평면 그림(26색 팔레트),
탭은 높이 24 고정·보통 굵기, 구분선 1px 단선, 스크롤바 12, 체크박스는 글자색 체크.
사용자 지시(2026-12-01): 디자인 시스템을 쓰는 모든 앱에 0.1.3 을 적용하고, 맞지 않는 곳은 앱에 맞게 고친다.

## 결정

- `sh-ds init --platform css,js --theme brand-compositor` 결과(`design-tokens/`, `sh-ds.json`, `.claude/data/references/sh-classic/DESIGN.md`)를 저장소에 둔다.
  `brand-compositor` 는 이 앱의 브랜드 파랑(`#3b74f2`)을 흰 글자 대비 4.5 로 맞춘 `#336ef1` 을 강조색으로 쓰는 테마다.
- `sh-ds init` 이 만든 루트 `DESIGN.md`(베이스 계약 원본 사본)는 이 앱의 계약으로 다시 쓴다. 원본 사본을 그대로 두면 다른 테마의 값(기본 `#2f6fed`)과
  웹 문서용 문장이 이 앱 규칙처럼 읽힌다. 베이스 원본은 `.claude/data/` 에 두고 참조만 한다. `docs/guides/ui.md` 는 구현 위치만 남긴다.
- `styles/tokens.ts` 는 값을 적지 않고 `design-tokens/js/tokens.js` 를 import 해서 앱 이름으로 묶기만 한다. 앱 전용 값(파일 행 34 등)만 여기 둔다.
- 스킨 표는 디자인 시스템 스킨 테마 값으로 다시 만들고 기본을 회색으로 바꾼다. 옛 버전이 저절로 저장한 `blue` 는 기본값으로 본다.
- 아이콘은 `@mui/icons-material` 을 걷어내고 `components/icons.tsx`(SH Compositor 와 같은 파일)의 직접 그린 그림으로 바꾼다.
- UI 문구의 em-dash·화살표를 쉼표·마침표·하이픈으로 바꾼다(베이스 계약 §10).
- `test/design-system.test.ts` 가 토큰 값·기본 스킨·글꼴·글자 크기·아이콘 규칙을 검사한다.

## 근거

- 값을 복사해 두면 디자인 시스템이 바뀔 때마다 손으로 맞춰야 하고 이미 어긋나 있었다(강조색·danger-subtle·스크롤바 14px 등).
  생성 파일을 import 하면 `sh-ds update` 한 번으로 따라간다.
- CSS 변수(`tokens.css`)를 직접 쓰는 방법도 있었지만 MUI 테마는 JS 값을 받아야 하고, 지금 코드는 `ui.color.*` 객체를 써서 JS 쪽이 바꿀 곳이 적다.
- 공개 아이콘 세트(Lucide 등)는 단색 선 아이콘이라 두 색 평면 계약에 맞지 않는다.

## 결과

- 크롬이 회색으로 바뀐다(파랑은 보기 → 스킨에서 고를 수 있다). 파일 목록 선택 행은 accent 채움 대신 accent-subtle 면 + 진한 글자.
- E2E 는 MUI 아이콘 `data-testid` 대신 버튼 이름(`오른쪽으로 90° 회전`, `자르기 해제`)으로 누른다.
- `design-tokens/` 는 손으로 고치지 않는다. 값이 필요하면 sh-design-system 에 토큰을 추가한다.
