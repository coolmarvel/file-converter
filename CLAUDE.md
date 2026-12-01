# CLAUDE.md — File Converter 작업 가이드

이 파일은 **세션이 바뀌어도 맥락을 즉시 복구**하기 위한 진입점이다. Claude Code는 세션 시작 시
이 파일을 자동으로 읽는다. 아래 "부팅 프로토콜"이 나머지 상태 파일까지 로드하도록 지시한다.

## 🟢 세션 시작 부팅 프로토콜 (매 세션 첫 작업 전에 반드시 수행)

새 세션에서 이 프로젝트 작업을 시작하면, **코드를 건드리기 전에** 순서대로:

1. `docs/session-log.md` 읽기 — 마지막으로 무엇을 했고 지금 어디쯤인지 (**진행 이력 SSOT**)
2. `docs/todo.md` 읽기 — 남은 일 (P1~P4)
3. 최근 `docs/plans/*.md` 1개 읽기 — 진행 중 기능의 설계 의도
4. **프로젝트 루트에 `스크린샷 *.png` 가 있는지 확인** — 있으면 그것이 사용자의 **새(미처리) 피드백**이다.
   Read 로 보고 요구사항으로 해석한다. (사용자는 스크린샷을 루트에 복사해 전달) 반영을 끝내면 그 png를
   `docs/feedback-archive/` 로 옮겨 루트를 비운다 → 루트의 png = 항상 "아직 안 본 새 피드백"이 되도록 유지.

이 4단계를 끝내면 이전 세션의 맥락을 완전히 복구한 상태가 된다. 그 다음 작업을 시작한다.

## 🔴 변경 후 자동 규칙 (사용자가 매번 요청하지 않아도 수행)

1. 코드를 바꾸면 **같은 턴에** `docs/session-log.md`(최상단 블록 추가)·`docs/todo.md`(+릴리스급이면 `changelog.md`)를 갱신한다. 문서 작성 규칙은 `docs/writing-guide.md`.
2. `npm run typecheck && npm test && npm run build` 로 깨지지 않았는지 확인한다.
3. **버전을 판단해 올린다**(아래 "버전 정책"). `package.json`의 `version` 수정.
4. **인스톨러를 바로 굽고 바탕화면에 반영**(사용자 지시: "앞으로 인스톨러로 바로 구워"):
   ```bash
   npm run dist:win
   V=$(node -p "require('./package.json').version")
   rm -f /mnt/c/Users/user/Desktop/seonghyun/File-Converter-Setup-*.exe /mnt/c/Users/user/Desktop/seonghyun/파일변환기-Setup-*.exe   # 옛 버전 정리
   cp "release/File-Converter-Setup-$V.exe" "/mnt/c/Users/user/Desktop/seonghyun/"
   ```
   (WSL에 wine 있음. 전달 위치 = 바탕화면 `seonghyun` 폴더. 파일명은 version을 따라감. 옛 버전 exe는 데스크톱에서 지워 혼동 방지.)
5. 사용자에게 "vX.Y.Z 인스톨러를 바탕화면에 구웠으니 설치·테스트 후 스크린샷 달라"고 알린다.

## 버전 정책 (semver `MAJOR.MINOR.PATCH`, 매 변경마다 올림)

사용자 요청: `1.0.13`처럼 앞에 메이저(1)를 두고 **뒤 숫자(PATCH)를 매 수정마다 증가**시킨다.

- **PATCH**(1.0.**X**) — **기본값**. 수정/기능 하나 반영할 때마다 +1 (1.0.0 → 1.0.1 → 1.0.2 …).
- **MINOR**(1.**X**.0) — 큰 기능 묶음을 한 번에 낼 때(판단). PATCH는 0으로.
- **MAJOR**(**X**.0.0) — 대규모 재설계/호환 깨짐. 사용자와 상의.
- 현재: **1.5.4** (2026-12-01 sh-design-system 0.1.3 적용 — 회색 크롬·맑은 고딕·두 색 아이콘). 이전: **1.5.3** (2026-11-27 exe 파일 설명도 File Converter), **1.5.2** (2026-11-27 표시 이름 File Converter), **1.5.1** (2026-09-21 AI 배경 제거 1.4.5 정확 고정), **1.5.0** (2026-09-21 Compositor 2차 이식 — 원근 보정·효과·필터·내용 인식·채널 보정·클립보드. 단위 44·E2E 41 통과 — 설치 확인 대기).
- ~~pdfguru 편집기 전체 구현 로드맵~~ → **2026-07-08 새 프로젝트 `/home/jace/pdf-editor` 로 분리·승계**
  (session-log 세션 5 참조). 이 프로젝트는 변환기로 유지, PDF 편집 요청은 pdf-editor에서 작업.
- 매번 `package.json` version 올리고 → 인스톨러 파일명·changelog·session-log에 반영.

## 이 프로젝트가 뭔가

PDF·이미지를 **오프라인에서** 상호 변환하는 Electron 데스크톱 앱.
(DICOM 변환은 2026-07-13 v1.1.1에서 제거 — 별도 전용 변환기 앱으로 특화 개발 예정, 세션 8)
사용자(이성현)가 직접 인스톨러로 설치해서 테스트한다. 상세 스택/구조는 `README.md` 참고.

## 개발자(사용자)와의 작업 방식 — 중요

- 사용자는 **스크린샷을 프로젝트 최상단(루트)에 복사**해서 요구사항/수정사항을 전달한다.
  새 세션에서 루트에 `스크린샷 *.png` 가 있으면 그것을 읽고 피드백으로 해석한다.
- 작업 후 사용자가 요청하면 **인스톨러를 바탕화면에 구워준다**(아래 "빌드" 참고).
  사용자는 그 인스톨러로 직접 설치·실행해서 테스트하고 다시 스크린샷으로 피드백을 준다.
- 그래서 **모든 진행 사항은 `docs/` 에 파일로 기록**한다. 세션이 끊겨도 이어서 작업할 수 있게.

## 문서 인덱스 (docs/)

문서 규약은 자매 프로젝트 `cm_groupware`·`pt_schedule` 표준을 이식한 것(ADR-0001). 작성 전 `writing-guide.md`를 따른다.

| 파일 | 용도 |
|---|---|
| `docs/writing-guide.md` | **문서 지배 규칙** (SSOT·frontmatter·코드 1:1 대조). 문서 쓰기 전 필독 |
| `docs/session-log.md` | 세션별 진행 이력. **"언제 무슨 일" SSOT** (최신이 위) |
| `docs/todo.md` | 미해결·향후 작업만 (P1~P4). 완료분은 session-log로 |
| `docs/changelog.md` | 인스톨러 릴리스 단위 사람용 요약 |
| `docs/adr/*.md` | 구조적 결정 기록 (`0000-template.md` 형식). 왜 이렇게 했는가 |
| `docs/plans/*.md` | 기능 단위 구현 계획 (`YYYY-MM-DD-*`) |
| `docs/guides/*.md` | 기능별 현재 동작·코드 위치 (`conversion.md`, `watermark.md`, `packaging.md`=맥 빌드 포함) |

**주의**: 2026-07-09부터 **git 저장소가 됐다**(커밋·푸시는 사용자가 직접 한다 — Claude는 요청 없이 커밋하지 않는다).
다만 세션 단위 맥락(무엇을 왜 했고 어디까지 왔나)의 SSOT는 계속 `session-log.md`다 — 커밋 메시지보다 서사가 상세하고,
부팅 프로토콜이 이 파일을 전제한다. 코드/문서 변경 시 여기 갱신을 빠뜨리지 말 것.

## 자주 쓰는 명령

```bash
npm run dev          # 개발 모드 (HMR)
npm run typecheck    # 타입 검사 (node + web)
npm test             # core 순수 로직 테스트 (test/*.test.ts)
npm run format       # Prettier (printWidth 200, 세미콜론 없음, 작은따옴표) — format:check 로 검사
# 실제 앱 E2E: npm run build && npm i --no-save playwright && node test/e2e/full-regression.mjs  (41종, 그룹 A~F)
#   ⚠️ npm i -D 등 다른 설치를 하면 --no-save playwright 가 지워진다 → 다시 설치

# 인스톨러 굽기 (WSL에서 윈도우 NSIS 설치기 = Wine 필요)
npm run dist:win     # → release/File-Converter-Setup-<version>.exe
# Wine 없이 확인: npm run pack:win → release/win-unpacked/ 폴더
```

## 코드 지도 (수정 시 어디를 보나)

- 화면 상태·흐름: `src/renderer/src/App.tsx` (상태·핸들러·**메뉴 정의·단축키** SSOT + 셸 레이아웃). undo/redo = `hooks/useHistory.ts`
- **디자인 시스템(sh-design-system 0.1.3 `sh-classic`, 테마 `brand-compositor` — 계약 루트 `DESIGN.md`, ADR-0007·ADR-0009, 구현 위치 `docs/guides/ui.md`)**:
  값은 `design-tokens/`(sh-ds 생성 파일, 직접 고치지 않음, `sh-ds.json`) → `styles/tokens.ts`(앱 이름으로 묶음, → :root CSS 변수) + `styles/base.css` +
  `styles/skins.ts`(디자인 시스템 스킨 13종, 기본 회색, 크롬 색 = `chrome.*` CSS 변수) + `theme.ts`(MUI 재스킨) + `components/icons.tsx`(두 색 `Ico`·단색 `Glyph`, SH Compositor 와 같은 파일).
  컴포넌트에 색·크기 리터럴 금지. 돋움·10px 미만 글자·`@mui/icons-material` 금지 — `test/design-system.test.ts` 가 잡는다. UI 문구에 em-dash·화살표 기호 금지(쉼표·하이픈으로).
  디자인 시스템을 올릴 때 `node ~/sh-design-system/bin/sh-ds.mjs update` 후 `npm test`
- 창 크롬: `components/chrome/{TitleBar,MenuBar,StatusBar}.tsx` (frame:false — main `win:*` IPC, preload `api.win`)
- UI 조각: `components/` — `ConvertToolbar`(대상 버튼+변환 후 저장), `OptionsBar`(옵션 바, 넘치면 `»`), `bar.tsx`(공용 부품),
  `FileSidebar`, DropZone, `Preview`(어두운 뷰어·배율·픽셀 그리드·자르기·픽셀 패스), WatermarkOverlay,
  `dialogs/`(ImageSize·CanvasSize·Export·Adjust·Filters·Effects·Perspective·About — React.lazy, 공용 틀 `parts.tsx`·`tabs.tsx`)
- 실제 변환 구현(canvas/pdf.js): `src/renderer/src/convert/` (image=파이프라인·고품질 축소·finishCanvas, pdf, decode=HEIC/TIFF, bgremove=AI 배경 제거, matte=다듬기 어댑터, pdftools, index=디스패처)
- **Compositor(MIT) 이식 순수 로직**(ADR-0008): `src/core/{imagesize,canvassize,adjust,matte,dpi,limits,filters,effects,perspective,contentfill}.ts` — 테스트 `test/compositor*.test.ts`.
  원근 보정은 파일별 소스 전처리(`App.effFiles`·`AppFile.cacheKey`), 필터·효과는 렌더 미리보기(`App` rendered + Preview `natOverride`)
  렌더 순서 SSOT = `docs/guides/conversion.md` §렌더 파이프라인
- **AI 배경 제거 주의**: `@imgly/background-removal`은 **1.4.5 고정**(package.json 도 `^` 없이 정확히 — v1.5.1) — 모델 npm 패키지(background-removal-data)가 1.4.5까지만 존재(신버전은 자사 CDN 전용 = 오프라인 불가). 모델은 extraResources(bgrm-data)로 번들, main의 bgrm:// 프로토콜로 서빙, 렌더러 CSP에 bgrm:/unsafe-eval 허용 필요
- ~~PDF 주석 편집~~ → v1.0.5에서 제거, `~/pdf-editor` 프로젝트로 이관
- 워터마크 모델·렌더: `src/renderer/src/watermark/model.ts` (guides/watermark.md). 변환 계층 3경로에 주입.
- 설치 브랜딩/아이콘: `build/{icon.ico,icon.png,installerSidebar.bmp,installerHeader.bmp,uninstallerSidebar.bmp,license.txt}` + `package.json`(nsis, extraResources) + `src/main/index.ts`(BrowserWindow icon). 결정 ADR-0005.
- **설치본 난독화(v1.3.2~)**: `scripts/obfuscate.cjs` — `npm run build`에 자동 연결(모든 dist가 경유).
  규칙·제외 청크는 `docs/guides/packaging.md` §배포 소스 보호. **bytecodePlugin 절대 금지**(플랫폼 종속 크래시)
- 변환 가능 경로 레지스트리(순수 TS): `src/core/conversions.ts`
- 형식 감지(매직 바이트): `src/core/fileTypes.ts` / BMP 자체 인코더: `src/core/bmp.ts`
- 브랜딩 자산: `src/renderer/src/assets/{app-icon.png,sign.png}`, 앱 아이콘: `build/icon.{ico,png}`.
  재생성 스크립트 `scripts/gen-branding-assets.js`(SVG→resvg 렌더. `npm i --no-save @resvg/resvg-js png-to-ico jimp@0.22` 임시설치 — jimp v1은 API 비호환). 결정 ADR-0006.
  **🚫 사용자 얼굴 사진은 아이콘·인스톨러·앱 UI 어디에도 절대 넣지 않는다** (2026-07-09 사용자 지시, ADR-0006). 서명(sign.png)·이름 크레딧은 유지.

**새 변환 추가** = `core/conversions.ts`의 `targetsFor` + `convert/index.ts` 디스패처, 두 곳만.
