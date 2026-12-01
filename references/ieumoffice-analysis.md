# 이음오피스(IeumOffice) 코드 분석

> 분석일 2026-12-01 · 대상 [pblsketch/ieumoffice](https://github.com/pblsketch/ieumoffice) 최신 커밋(2026-12-01 08:23 KST) · 코드는 실행하지 않고 읽기만 함

## 한 줄 요약

워드·엑셀·파워포인트·PDF·한글(HWP)·마크다운·HTML·마인드맵·다이어그램·화이트보드·EPUB을 한 창에서 열고 AI로 고치는 무료 오픈소스 데스크톱 오피스. Genspark의 GenOffice(Apache-2.0) 포크이며, 국어 교사가 바이브 코딩으로 만들고 있음.

## 규모

| 항목 | 값 |
| --- | --- |
| 편집기(apps) | 13개: shell, docs, sheets, slides, pdf, markdown, html, mindmap, hwp, epub, diagram, whiteboard, mobile |
| 패키지(packages) | 35개 (문서 엔진, AI 연결부, CLI, i18n 등) |
| 결정 기록 | 185건 (`docs/tracking/decisions/`) |
| 화면 언어 | 22개 (한국어·영어만 직접 작성) |
| CI 워크플로 | 9개 (ci, windows/mac/linux/mobile 빌드, iOS, free-models, growth) |

## 기술 스택

- **Electron** 데스크톱 앱 하나에 모든 편집기를 묶음. 각 편집기 화면은 별도 WebContentsView.
- TypeScript, Node 22.12+, npm workspaces 모노레포
- Rust 네이티브: `xlsx-engine`(엑셀), `ieum-parse-sidecar`(파일 읽기·색인), `hwp5-wasm`·`whiteboard-engine`(WebAssembly)
- 모바일은 Tauri 2로 별도 개발 중
- 외부 엔진 재사용: 한글 편집 화면은 rhwp, 마인드맵은 mind-elixir, 다이어그램은 draw.io 본체

## AI 요청 한 번의 흐름 (`docs/architecture.md` 요약)

1. 사용자가 AI 창에 요청 → 화면 쪽 문지기(`aiSendGate`)가 연결 상태를 보고 실행·보류·안내 중 결정
2. 화면에서 `AgentLoop`(모델 → 도구 → 모델 반복) 시작
3. 차례마다 화면이 IPC로 뒷단에 "모델에게 물어 달라" 요청 (지시문 + 대화 + 앱 도구 목록)
4. 뒷단이 제공자 선택(`selectAiProvider`). 쓸 제공자가 없으면 모델을 부르지 않고 오류 반환
5. 제공자별 실행
   - Claude 구독: 차례마다 Claude Code를 새로 띄움. 빈 임시 폴더, 내장 도구 모두 끔, 표준 입출력으로 대화
   - Codex 구독: `app-server`를 띄워 두고 차례마다 임시 대화. 2분 미사용 시 종료
   - 키 방식: 해당 회사 API로 직접 요청
6. 모델이 도구 호출을 요청하면 **화면 쪽 앱이 그 도구를 실행**(문서 읽기·고치기·검색) → 결과를 붙여 3으로
7. 중단하면 뒷단이 띄운 프로그램을 하위 프로세스까지 종료

핵심: 구독 프로그램은 "한 차례의 답만 내는 두뇌"이고, 문서 변경·변경 표시·되돌리기는 모두 앱이 한다(결정 0001).

## AI 제공자

- 구독: Claude Code, Codex, ChatGPT 직접 로그인, Google Antigravity(`agy acp`)
- 키 방식: OpenAI, Anthropic, Gemini 등과 다수의 OpenAI 호환 업체
- 무료: OpenRouter 무료 모델, Gemini 무료 키
- 로컬 AI: 사용자가 돌리는 OpenAI 호환 서버
- 원칙: 사용자가 고르지 않으면 요금이 나가는 경로로 절대 넘어가지 않음(결정 0002)

## 절대 규칙 (CLAUDE.md "절대 어기지 않는 것")

1. 구독 프로그램의 로그인 정보에 손대지 않는다
2. AI 대화를 요금이 나가는 연결로 스스로 바꾸지 않는다
3. 구독 프로그램은 도구를 끈 채, 셸 없이, 앱보다 오래 살지 않게 실행한다
4. 문서 엔진의 동작과 문서 안 식별자를 바꾸지 않는다
5. 코드 내부 이름(`@genoffice/*`)을 바꾸지 않고, 원본이 PC에 등록한 것을 건드리지 않는다

## 광고·추적 점검

| 확인한 것 | 결과 |
| --- | --- |
| 광고·분석 SDK (Google Analytics, AdSense, Sentry, PostHog, Mixpanel 등) | 앱 코드와 모든 package.json에 없음 |
| 화면의 광고·후원·배너 컴포넌트 | 없음 |
| PRIVACY.md | "자체 서버 없음, 개발자에게 보내는 것 없음, 사용 통계·텔레메트리 없음" 명시. 데이터가 나가는 경우를 표로 나열 |
| 코드의 외부 주소 | AI 제공자, 검색(DuckDuckGo 등), GitHub(업데이트). 광고·분석 서버 없음 |
| growth 스크립트 | 앱이 아니라 GitHub Actions에서 저장소 별·다운로드 수 집계 |
| Antigravity 연동 | `--disable-telemetry` 옵션으로 Google 쪽 텔레메트리도 끔 |

주의할 점:
- 무료 AI(OpenRouter, Gemini 무료)는 보낸 내용을 학습에 쓸 수 있음 (PRIVACY.md도 명시)
- 스프레드시트 라이브러리 Univer가 `@univerjs/telemetry`를 간접 의존성으로 끌고 오지만 앱 코드가 직접 쓰는 곳은 없음
- 설치본을 실제로 돌려 네트워크를 관찰한 것은 아님

## 배울 점 요약

- AI가 읽는 문서 체계: `CLAUDE.md`=`AGENTS.md`, 모듈별 `AGENTS.md`, standards / engineering-notes / decisions / status / findings / plans
- 규칙은 `tools/check-*.mjs` 검사 스크립트로 자동화 (합치기 전 검사 11개)
- "사람 확인 남음" 상태: AI가 끝내도 사람이 써 보기 전에는 완료가 아님
- 구독 프로그램 동작은 날짜·버전을 적어 실제로 시험한 뒤 결정
