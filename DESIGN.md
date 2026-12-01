# DESIGN.md - File Converter 디자인 계약

자매 앱(SH Compositor · sh-messenger · remote-assist · sh-web-editor)과 같은 **클래식 업무 UI**.
베이스 계약은 **sh-design-system 0.1.3 의 sh-classic** (`.claude/data/references/sh-classic/DESIGN.md`, `sh-ds` 가 복사한 원본, 고치지 않는다)이고
테마는 **`brand-compositor`** (`sh-ds.json`). 이 문서는 베이스 위에 이 앱에서 정한 것만 적는다. 둘이 다르면 베이스 계약이 이긴다.
화면 골격·메뉴·단축키·부품 위치는 `docs/guides/ui.md`, 결정 배경은 ADR-0007(클래식 UI)·ADR-0009(디자인 시스템 토큰).

값은 `design-tokens/js/tokens.js`(생성 파일) 에서 오고, 앱 코드는 `src/renderer/src/styles/tokens.ts` 를 통해서만 쓴다.
디자인 시스템을 올릴 때: `node <sh-design-system>/bin/sh-ds.mjs update` → `npm test`(`test/design-system.test.ts` 가 값·규칙을 대조).

## 원칙

1. **반경 0, 1px 선, 맑은 고딕 12px** - 둥근 카드·큰 그림자·여백 넉넉한 웹 스타일 금지. 돋움은 UI 글꼴로 쓰지 않는다(굵은 글꼴이 없어 12px 굵게가 번진다).
   작은 글자(파일 목록 형식 배지 등)도 10px 이상 정수 px.
2. **색은 미리보기를 위해 아낀다** - 크롬은 회색·흰색, 강조 파랑은 주 버튼(변환 후 저장)·포커스에만. 한 화면에 주 버튼 하나.
   강조색은 브랜드 `#3b74f2` 를 흰 글자 대비 4.5 에 맞춘 `#336ef1` (`color.accent`). 미리보기 스테이지는 어두운 회색(`color.viewer`).
3. **밀도** - 컨트롤 24px, 행 22px, 파일 행 34px, 탭 24px.
4. **모든 기능은 메뉴에도 있다** - 툴바·옵션 바 버튼에만 있는 기능 금지. 단축키는 메뉴 오른쪽에 표시.
5. **스킨** - 크롬 색은 `chrome.*` CSS 변수(`--k-*`)로만 참조한다. 기본은 **회색**, 보기 → 스킨에서 13종(파랑 포함)을 고른다.
   스킨 표 `styles/skins.ts` 는 디자인 시스템 스킨 테마 값에서 만든다(손으로 고치지 않는다).

## 부품 규칙 (이 앱에서 정한 것)

| 부품 | 규칙 |
|---|---|
| 툴바 버튼 (`bar.tsx ToolButton`) | 평면, 호버 = 흰 면 + hover-edge, 켜짐(고른 변환 대상) = pressed 면 + toolbar-edge. 아이콘 색은 바꾸지 않는다 |
| 구분선 (`GDivider`) | 1px separator 단선, 높이 18, 좌우 4. 흰 하이라이트 없음 |
| 탭 (`dialogs/tabs.tsx`) | 높이 24 고정. 활성 = 흰 면 + frame 테두리(아래선 없이 본문과 이어짐), 비활성 = 상태 줄 면 + 보조 글자색. 선택해도 굵기 그대로 |
| 파일 목록 (`FileSidebar`) | 선택 행 = accent-subtle 면 + 진한 글자 그대로. 행 제거 ✕ 호버 = danger 면 + 흰 ✕ |
| 대화상자 (`dialogs/parts.tsx`) | 제목 띠 28 · 13px 굵게(끌어 이동), 버튼 줄 = 상태 줄 면 |
| 입력·콤보 (`theme.ts`) | 호버 테두리 hover-edge, 포커스 accent. 콤보 화살표 7×4 픽셀 삼각형(`Glyph.caretDown`) |
| 체크박스·라디오 (`base.css`) | 13px 흰 상자 + border-strong, 켜짐 = 글자색 체크·점 (accent 채움 아님) |
| 스크롤바 (`base.css`) | 폭 12, 베벨 엄지 + border-strong, 화살표 없음 |

## 아이콘 (`components/icons.tsx`, SH Compositor 와 같은 파일)

- **두 색 평면 아이콘** `Ico.*`: 변환 툴바·옵션 바·미리보기 툴바·빈 화면. 16×16 격자, 1px 윤곽은 x.5 좌표, 면의 가장자리는 정수 좌표.
  색은 `icon.*` 팔레트(`--sh-color-icon-*` 26색)만. 밝은 면 + 같은 색의 진한 윤곽, 종이는 paper + line.
  의미 색: 파랑 = 문서 동작·회전, 초록 = 추가, 빨강 = PDF·삭제, 보라 = 구조(병합·벡터), 청록 = 스캔·격자, 주황 = 크기 변형, 노랑 = 폴더·효과.
- **단색 글리프** `Glyph.*`: 메뉴 체크·콤보 ▾·이전/다음 ◂ ▸·순서 ▴ ▾·닫기 ✕, 주 버튼 위 흰 내려받기. 픽셀 단위, `currentColor`.
- 비활성 = 불투명도 0.35, 켜짐 = 버튼 면. 버튼 sx 에서 `& svg` 색을 덮지 않는다. 큰 그림은 16 그림의 2배(빈 화면 폴더 32)만.
- 직접 그린 그림이다. 남의 제품 아이콘 이미지·모양을 옮기지 않는다.

## 문구

- UI 문구에 em-dash(—)·유니코드 화살표(→)를 쓰지 않는다. 구분은 쉼표·마침표·하이픈(-)으로 (베이스 계약 §10).
- 느낌표·이모지 금지. 무엇이 일어났고 무엇을 하면 되는지 말한다.

## 금지

- 컴포넌트 sx 에 색·크기 리터럴 (토큰만). 예외: 사용자 문서 색(팔레트·워터마크·효과 기본값).
- `@mui/icons-material` 단색 아이콘 (`test/design-system.test.ts` 가 막는다).
- 사용자 얼굴 사진 (아이콘·인스톨러·UI 어디에도). 서명 이미지·이름 크레딧만.
