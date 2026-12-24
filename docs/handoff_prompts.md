# 말결(Malgyeol) v2 — 제미나이 · 메타 뮤즈 · 피클핑 협업 지시서

> **v2.1 갱신 안내 (2026-12-25)** — 이 문서의 v2 설명 중 다음은 v2.1에서 바뀌었습니다. 최신 기준은 `docs/qa_report_v2_1.md`와 코드가 우선합니다.
> - 채점 엔진: `pitchScore = 100 − dist×13.5`(하한 40) 폐기 → DTW 정렬 + RMS·상관계수·진폭 비율·끝음 편차 4요소, 억양 하한 30, `textSource`(stt/typed/assumed) 도입.
> - 카드 스키마 추가 필드: `habit`, `fixNote`, `perf{breath,emotion,voice}`, `tokens[].a`(사투리 화살표)·`sa`(표준어 화살표). 카테고리 `business` 신설(면접·발표·전화 응대). 카드 22개(fun) / 20개(미니앱).
> - 미니앱: 4탭·20카드, 톤 비교(사투리↔표준어), 속도 0.8/1.0/1.15x, 성장 패널(오늘 목표·스파크라인·카테고리 진도·약점 재도전), DTW 기반 곡선 채점.

> 초기 사용자용 **단순 · 재미** 버전을 만든 뒤, 세 AI가 같은 저장소에서 나눠 일할 수 있도록 정리한 문서입니다.
> 대상 저장소: `hotpotato99-value/malgyeol` (비공개)
>
> | 파일 | 무엇인가 |
> |---|---|
> | `prototypes/v1_malgyeol_engine_test.html` | 원본 프로토타입 (DTW 억양 60% + 어절 40% 하이브리드 채점기, 1,287줄, 개발자용 2컬럼 대시보드) |
> | `prototypes/v2_malgyeol_fun.html` | v2 실제 마이크 채점판 — 원본 엔진(F0·반음 정규화·DTW·어절·무음 자동 종료·마이크 장치 선택/테스트·파일 업로드) 유지, UI를 ①→②→③ 단일 흐름으로 개편 |
> | `miniapp/index.html` | 피클 미니앱 「말결 — 말투 따라하기」 — 마이크 없이 **억양 곡선 따라 그리기 게임 + 듣기(TTS/억양 멜로디) + 스트릭** 체험판 (오프라인 자립형, 외부 CDN 없음) |
> | `docs/handoff_prompts.md` | 이 문서 |

---

## 1. 현재 `malgyeol_engine_test`(v1)의 장점과 초기 사용자 허들

### 1-1. 장점 (반드시 지키고 이어갈 것)

| # | 장점 | 내용 |
|---|---|---|
| 1 | **검증된 억양 채점 엔진** | 마이크 F0 자기상관(autocorrelation) 추출 → 10포인트 리샘플 → 12*log2(hz/평균) **반음 정규화** → **DTW** 거리 → 억양 점수(60%). 남녀 음역 차이를 자동 보정하고, 억양 점수 = `100 - dist × 13.5` (40~100 클램프). |
| 2 | **어절 규칙 채점(40%)** | AI Hub 방언 발화 포맷의 `eojeolList`(사투리 어절 ↔ 표준어 대응, `isDialect`)로 사투리→표준어(또는 반대) 교정 여부를 채점. 최종 = 어절×0.4 + 억양×0.6, 합격선 85점. |
| 3 | **어절별 억양 피드백** | DTW 경로를 어절 구간에 매핑해 "‘온나!’ 억양이 목표보다 1.4반음 높습니다. 톤을 조금 낮춰 보세요" 같은 구체적 코칭 생성. |
| 4 | **실전 마이크 처리** | `getUserMedia` + 마이크 장치 선택(enumerateDevices) + 입력 레벨 테스트 + `AudioContext` 실시간 피치 샘플링 + `MediaRecorder` 재듣기 + **10초 무음 자동 종료/30초 안전 종료** + `SpeechRecognition`(ko-KR) 실시간 전사 + **오디오 파일 업로드**(decodeAudioData → 같은 파이프라인). |
| 5 | **표준어 전환 모드 / 사투리 마스터 모드** | 같은 문장을 표준어 목표로도, 사투리 목표로도 연습(언어 교정 + 지역어 학습을 한 엔진으로). |
| 6 | **마이크 없이도 검증 가능** | 가상 F0 프로파일(male_good / flat_standard / rising_end / exact_target) + STT 텍스트 프리셋으로 엔진 로직을 브라우저만으로 테스트. |

### 1-2. 초기 사용자 허들 (v2에서 해결한 것 / 남은 것)

| # | 허들 | 왜 문제인가 | v2에서 한 것 | 남은 일 |
|---|---|---|---|---|
| 1 | 개발자 대시보드 (2컬럼: 문장 선택·마이크·엔진 테스트 / 점수 KPI·차트·JSON) | 처음 보는 사람이 "무엇을 먼저 해야 하는지" 모름 | ① 챌린지 고르기 → ② 듣고 따라하기 → ③ 점수·칭호·코칭 **단일 흐름**으로 재배치. DTW·반음 편차·JSON·엔진 테스트는 하단 **개발자 상세 패널**로 접음 | — |
| 2 | 용어 장벽 (DTW, F0, 반음 정규화, AI 허브 포맷, 하이브리드 채점기, JSON) | 첫 화면에서 이탈 | 화면 문구를 일상어로("목표 억양 vs 내 목소리 라인", "억양 60% · 어절 40%") | 남은 용어는 패널 안에서만 노출 유지 |
| 3 | **재미 장치 부재** — 3개 샘플(면접·일상 인사·식당 감탄)뿐 | 한 번 해보고 다시 안 옴 | 3카테고리 18개 챌린지(사투리 7 + 명대사 5 + 아나운서 4 + AI Hub 기본 2), 칭호("부산 토박이 92%", "9시 뉴스 앵커 데뷔"), 한 줄 코칭 | 제미나이가 콘텐츠를 계속 확장 |
| 4 | 마이크 권한 실패 시 막다름 | iOS Safari·미리보기 창·file:// 에서 자주 실패 | 권한 안내(Chrome/Safari/미리보기), 파일 업로드 대안, 권한 재요청 버튼 | 웹 매뉴얼/미니앱에서는 마이크 불가 → **억양 곡선 따라 그리기 게임**으로 대체 체험 제공 |
| 5 | 측정 대상이 "스피킹"뿐 — 콘텐츠가 억양 위주 | 칭찬·스트릭·일일 도전 같은 반복 동기 없음 | 미니앱에 `localStorage` 기반 최고 점수(항목별 키)·연속 도전 스트릭·오늘 판 수 | 서버 저장(로그인)과 일일 챌린지는 다음 단계 |
| 6 | 3개 문장의 억양 곡선이 수동 설계(Hz 값) | 곡선이 부자연스럽거나 난이도 편차 | 반음 단위 10포인트 곡선으로 통일(±3 반음 내외), 어절 구간(s~e) 표기로 피드백 정렬 | TTS/원어민 음성에서 곡선 자동 추출 파이프라인 필요 |
| 7 | iOS Safari 호환 미검증 | `webkitAudioContext`·`webkitSpeechRecognition`·`MediaRecorder` mp4 등 분기 필요 | `webkit*` 폴백 유지, AudioContext 존재 확인 | 메타 뮤즈가 iOS 실기기 매트릭스로 검증 |
| 8 | 단일 HTML 파일(1,287줄, CDN 의존: Tailwind/lucide/Chart.js) | 유지보수·오프라인 어려움 | v2 채점판은 **외부 CDN 0개**(폰트는 시스템 폰트, 차트는 자체 SVG) | 모듈 분리·React/PWA 전환 (메타 뮤즈) |

---

## 2. 3자 역할 분담표

| 영역 | **제미나이 (Gemini)** | **메타 뮤즈 (Muse Code + Muse Spark 1.2)** | **피클핑 (Pickle, 박수일 님 비서 AI)** |
|---|---|---|---|
| 한 줄 역할 | **콘텐츠 크리에이터** — 말맛·대본·톤 가이드 | **엔지니어링** — 엔진 모듈화·호환성·앱 전환 | **프로덕트 오너 대행** — UX 설계·프로토타입·사용자 테스트 정리 |
| 잘하는 것 | 한국어 사투리·유행어·드라마 대사 감각, 다양한 문장 대량 생성, 톤 가이드 문서화 | 대형 코드베이스 이해(1M 토큰 문맥), 장기 코딩 작업, 병렬 서브에이전트, 테스트·리팩터링 | 사용 맥락 파악, 미니앱/단독 HTML 제작, 파일 정리, 보고 |
| 담당(이번 단계) | 추가 챌린지 콘텐츠(사투리·명대사·아나운서) JSON + 대본 + TTS 읽기 가이드 | DTW 채점 모듈 분리, Web Audio 안정화, React/PWA 전환, **iOS Safari 마이크 호환** | v2 프로토타입 3종 제작, 저장소·PR 세팅, 초기 사용자 테스트·피드백 수집·반영 |
| 저장소에 남기는 방식 | `content/challenges_*.json` 파일로 PR (또는 이슈 코멘트 초안) | `src/engine/*`, `src/audio/*` 코드 PR + 테스트 | `docs/`, `miniapp/index.html`, `prototypes/*`, 이슈·테스트 기록 |
| 브랜치 예시 | `content/gemini-challenges-v3` | `feat/muse-engine-module` · `feat/muse-pwa` | `feat/v2-simple-fun` · `docs/pickle-test-notes` |
| 건드리지 말 것 | 코드 로직·점수 공식 (제안은 이슈로만) | 문장 데이터의 의미·톤 (제안은 이슈로만) | 엔진 알고리즘 임의 변경 금지 (변경 시 테스트로 검증) |
| 확인·승인 | 박수일 님 → 피클핑이 취합 | PR 리뷰 대기(자동 병합 금지) | 모든 PR은 리뷰 대기 상태로 두고 보고 |

> **공통 규칙**: 한 번에 한 PR · 작은 커밋 · 커밋 메시지에 `[Gemini]` / `[Meta Muse]` / `[Pickle]` 태그 · 자세한 내용은 `CONTRIBUTING_AI.md` 참고.

---

## 3. 제미나이(Gemini)에 그대로 복사·붙여넣기 할 프롬프트

아래 블록 전체를 복사해 제미나이에게 보내세요. (첨부: `content/challenges_v2.json` 또는 `prototypes/v2_malgyeol_fun.html`)

```text
너는 한국어 '말결(Malgyeol)' 앱의 콘텐츠 크리에이터다. 말결은 사투리·명대사·아나운서 톤을 따라 말하며 억양(60%)과 어절 표현(40%)을 채점받는 말투 연습 앱이다.
지금 저장소에는 v2 콘텐츠 18개(사투리 7 · 명대사 5 · 아나운서 4 · AI Hub 기본 2)가 들어 있다. 네 일은 이 콘텐츠를 3배로 늘리고, 각 문장의 억양 곡선과 읽기 가이드를 설계하는 것이다.

[데이터 형식 — 반드시 이 스키마 그대로]
{
  "id": "d8",                          // d=사투리, q=명대사, a=아나운서 + 번호
  "cat": "dialect",                    // "dialect" | "quote" | "anchor"
  "dual": true,                        // 사투리↔표준어 전환 모드 지원 여부(quote/anchor는 false)
  "badge": "전라도 · 전주",             // 카드에 보이는 짧은 지역/장르 태그
  "name": "끝을 늘이는 말투",            // 챌린지 이름(10자 내외)
  "text": "목표 문장(사투리 문장, dual=false면 그냥 문장)",
  "standardForm": "대응 표준어 문장",      // dual=true일 때만
  "tip": "한 줄 억양 포인트(따옴표로 강조할 어절 포함, 60자 내외)",
  "dialectCurve": [10개 숫자, -3.0~3.0, 반음 높낮이(왼쪽→오른쪽)],   // dual=true면 사투리 곡선
  "standardCurve": [10개 숫자],          // dual=true일 때만(표준어 곡선)
  "tokens": [                            // 3~6개. s,e는 곡선 인덱스 0~9 구간(순서대로, 겹치지 않게, 전체 0~9를 덮게)
    { "t": "사투리 어절", "c": "대응 표준어 어절", "d": true, "s": 0, "e": 1 }
  ],
  "titles": ["88점 이상 칭호", "72~87점 칭호", "72점 미만 칭호"]   // 재미있고 짧게, 가능하면 지역·장르 유머
}

[요청 1] 새 챌린지 30개를 만들어 content/challenges_v3.json 형식의 JSON 배열로 출력해라.
  - 사투리 12개: 경상도(부산·대구), 전라도(광주·전주), 충청도, 제주도, 강원도 각 2개 이상. 비하·희화화 없이 실제 쓰이는 자연스러운 표현으로.
  - 명대사 10개: 영화·드라마의 짧은 유행어/대사 오마주. 저작권 문제 없는 1~2문장 이내의 짧은 구절만. 특정 배우·브랜드·작품명을 데이터에 직접 쓰지 말고 badge에는 "영화 패러디 · 씁쓸"처럼 장르·정서만 적어라.
  - 아나운서 8개: 뉴스 오프닝 / 속보 / 날씨 / 스포츠 중계 / 클로징 / 인터뷰 마무리 등. 끝음 내리기, 띄어 읽기 포인트를 tip에 포함해라.
  - 모든 문장은 15~28자 안팎으로, 10초 안에 편하게 말할 수 있어야 한다.
  - 곡선은 원곡처럼 과장해도 좋다. 단 10개 값의 범위는 ±3.0 이내, 급격한 톱니(±2.5 이상 한 칸 점프)는 1회까지만.

[요청 2] 각 챌린지마다 TTS 읽기 가이드를 markdown 표로 만들어라.
  컬럼: id | 문장 | 말하는 속도(0.8~1.0) | 쉼표/끊는 곳(| 표시) | 강조 어절 | 전체 톤(낮게/보통/높게) | 호흡 팁
  이 표는 나중에 실제 음성 합성(SSML)에 그대로 옮겨진다.

[요청 3] 카테고리별 "1분 설명 대본"(앱 첫 화면에 쓸 인트로 문구, 각 2문장)과
  초기 사용자에게 보여줄 예시 3개("이거 어디까지 올라가는 거예요~~", "어이가 없네?", "안녕하십니까, 9시 뉴스입니다.")의 추천 순서를 제안해라.

[제약]
- 존댓말 설명문은 쓰지 말고, 결과는 JSON 코드블록 + markdown 표로만 정리해라.
- JSON 문법 오류가 없게 하라(후행 쉼표 금지, 큰따옴표만 사용).
- 기존 id(d1~d7, q1~q5, a1~a4, STD-001, STD-002)와 겹치지 않게 d8/q6/a5부터 번호를 이어가라.
```

---

## 4. 메타 뮤즈(Meta Muse — Muse Code + Muse Spark 1.2)에 그대로 복사·붙여넣기 할 프롬프트

터미널에서 저장소 루트로 이동한 뒤 `muse` 를 실행하고 아래 블록을 붙여넣으세요. (또는 `muse exec "<프롬프트>"`)

```text
저장소는 한국어 억양 학습 앱 '말결(Malgyeol)'이다. 지금은 단일 HTML 파일 두 개(prototypes/v1_malgyeol_engine_test.html, prototypes/v2_malgyeol_fun.html)와 피클 미니앱(miniapp/index.html)뿐이다.
먼저 /plan 스킬로 작업 계획을 세워 승인을 받은 뒤, 아래 4개 작업을 순서대로 진행해라. 각 작업은 별도 브랜치와 PR로 올려라(자동 병합 금지).

[작업 A — feat/muse-engine-module] DTW 채점 모듈 분리 + 테스트
  - prototypes/v2_malgyeol_fun.html 안의 순수 함수들을 src/engine/ 아래 ES 모듈로 분리:
    hzToSemitoneNormalized, dtwDistance, resampleTo10Hz, detectPitchAutocorrelate, scoreLexicalRules, getPresetF0Curve, evaluateSpeaking
  - 함수 시그니처와 수식은 절대 바꾸지 마라(점수 일치가 요구사항). 단 scoreLexicalRules의 텍스트 정규화(공백·문장부호·~·… 제거)는 v2에서 개선된 버전을 유지.
  - Vitest로 단위 테스트 작성(TEST_CASES: perfect=100, 옥타브 이동=100(반음 정규화), 평탄 곡선 낮은 억양 점수, 어절 오답 시 lexical 0, 토큰 구간 피드백 메시지 형식). 기준 fixture는 prototypes/v2_malgyeol_fun.html의 CHALLENGES 데이터를 사용.
  - HTML 버전은 모듈을 인라인 번들하거나 기존 인라인 엔진을 유지해도 좋다(동작 회귀 없음이 우선). 회귀 확인 스크립트 scripts/verify_engine.mjs 를 추가해라.

[작업 B — feat/muse-audio-stability] Web Audio 안정화
  - AudioContext 생성/재개(resume)는 반드시 사용자 제스처 핸들러 안에서. suspended 상태면 resume 후 재생.
  - 피치 샘플링 루프를 requestAnimationFrame 기반에서 AudioWorklet 또는 고정 간격(setTimeout/rAF 보정)으로 바꿔 저전력 기기에서도 프레임 유실을 줄여라.
  - iOS Safari 제약 처리:
    · getUserMedia는 HTTPS(또는 localhost/file)에서만 동작 → 권한 거부/미지원 시 안내 + 파일 업로드 대체 경로 유지
    · iOS는 오디오 세션이 통화/무음 모드 스위치에 영향 → 무음 스위치 안내 문구 추가
    · MediaRecorder MIME: iOS는 'audio/mp4' → 지원 타입을 isTypeSupported로 골라 쓰기
    · webkitAudioContext / webkitSpeechRecognition 폴백 유지, SpeechRecognition은 iOS에서 continuous 지원이 불안정 → 짧게 끊어 재시작하는 래퍼
    · AnalyserNode fftSize 2048 · sampleRate는 기기별 44.1k/48k → detectPitchAutocorrelate 계산은 sampleRate 인자를 그대로 사용하는지 테스트
  - 브라우저 매트릭스 문서 docs/browser-matrix.md (Chrome Android/Desktop, Safari iOS/macOS, Edge, Firefox)와 수동 테스트 절차 작성.

[작업 C — feat/muse-pwa] React + TypeScript + PWA 전환
  - Vite + React + TypeScript로 마이그레이션. 라우팅 없이 단일 화면(① 챌린지 → ② 녹음/업로드 → ③ 결과).
  - 디자인 토큰은 prototypes/v2_malgyeol_fun.html의 CSS 변수(--paper #FBF3E3, --onair #B93017, --cobalt #2B46B8, Jua+Pretendard)을 그대로 옮겨라.
  - vite-plugin-pwa(Workbox)로 오프라인 동작. 콘텐츠 JSON은 빌드에 포함, 서비스워커 캐시.
  - localStorage 키 호환 유지: 'mg.best.<id>'(문자열 숫자), 'mg.streak.days', 'mg.streak.last'(YYYY-MM-DD), 'mg.today.date', 'mg.today.count'. 키 구조를 바꾸지 마라.
  - 마이크·피치·DTW 로직은 작업 A의 모듈을 그대로 사용. 상태 관리는 과도한 라이브러리 없이 React 훅으로.
  - 접근성: 모든 버튼 44px 이상, 대비 4.5:1 이상, aria-live로 결과 알림.

[작업 D — test/ios-safari] iOS Safari 마이크 호환 체크리스트와 실제 수정
  - iOS Safari 실기기에서 확인할 항목을 docs/ios-safari-checklist.md에 정리하고, 코드로 고칠 수 있는 것은 수정해라:
    (1) 첫 탭에서 권한 팝업이 뜨는가 (2) 권한 거부 후 재요청 흐름 (3) 무음 스위치에서 소리 (4) 백그라운드 전환 후 AudioContext 복구 (5) 화면 잠금 후 복귀 (6) 이어폰/블루투스 마이크 전환 시 deviceId 변경 (7) sampleRate 차이 (8) 파일 업로드(m4a/wav/mp3) 디코딩.

[공통 규칙]
- 커밋 메시지 앞에 [Meta Muse] 를 붙이고, PR 본문에 변경 요약·테스트 방법·스크린샷(가능하면)·남은 이슈를 적어라.
- 콘텐츠 문장 데이터(CHALLENGES)의 의미·문구는 바꾸지 마라. 필요하면 이슈로 제안만.
- 작업이 끝나면 각 PR 링크와 요약을 보고해라. 병합은 하지 마라.
```

---

## 5. 다음 단계 체크리스트

### 5-1. 초기 사용자 테스트 항목 5개 (박수일 님 · 지인 3~5명, 각 10분)

| # | 테스트 | 확인 질문 | 합격 기준 |
|---|---|---|---|
| 1 | **첫 3분 온보딩** — 설명 없이 링크만 준다 | 미니앱을 열고 첫 카드("이거 어디까지 올라가는 거예요~~")를 곡선 따라 그리기까지 스스로 도달하는가? 어디서 멈칫하는가? | 도움 없이 3분 내 첫 점수 화면 도달 |
| 2 | **한 문장 이해도** | "이 앱이 뭐 하는 앱인지 한 문장으로 말해 보세요" | "말투/억양 따라 하는 연습" 취지로 답변 |
| 3 | **마이크 권한 이탈 지점** — Android Chrome / iPhone Safari 각 1명 이상 | 권한 팝업에서 거부·실패했을 때 파일 업로드나 안내를 스스로 찾는가? | 실패해도 50% 이상이 대안 경로로 재시도 |
| 4 | **재미·재방문** | 결과(칭호)를 보고 스스로 두 번째·세 번째 카드를 누르는가? 스트릭(연속 도전)을 알아보는가? | 5명 중 3명 이상이 2개 이상 카드 자발적 도전 |
| 5 | **점수 괴리 이해** | 게임(곡선 그리기) 점수와 실제 마이크 점수가 다를 때 좌절하지 않고 이해하는가? | "게임은 연습, 마이크가 진짜 채점"으로 이해 |

**기록 양식**(이슈 코멘트에 남기기): `참가자(익명) / 기기·브라우저 / 완주 여부 / 막힌 지점 / 한 줄 인상 / 개선 아이디어`

### 5-2. 실제 STT · TTS 연동 옵션 비교

| 옵션 | 무엇을 하는가 | 비용 | 한국어·방언 품질 | 구현 난이도 | 추천 단계 |
|---|---|---|---|---|---|
| **브라우저 Web Speech API** (`SpeechRecognition`, ko-KR) | 실시간 전사 → 어절 채점 | 무료 | 표준어 중간 / 사투리는 표준어로 바뀌어 인식됨 | 낮음(이미 코드 있음) | **v2 기본값** (Chrome Android·Safari 일부) |
| **브라우저 speechSynthesis** (ko-KR) | 목표 문장 읽어주기 | 무료 | 기기 음성에 따라 다름, 억양은 단조로움 | 낮음(이미 코드 있음) | **v2 기본값** |
| **억양 멜로디(AudioContext 오실레이터)** | 목표 억양 곡선을 음높이로 들려주기 | 무료 | 언어 없음 · 억양만 | 낮음(v2에 구현) | **v2 기본값** (TTS 보조) |
| OpenAI GPT-4o transcribe / Whisper API | 서버 STT | 유료(분당 수 센트) | 표준어 높음 / 사투리 인식 보통 | 중간(백엔드 필요) | v3 후보 |
| Google Cloud Speech-to-Text / Naver CLOVA Speech | 서버 STT | 유료 | 표준어 매우 높음 / 방언 제한 | 중간 | v3 후보 (Naver는 국내 방언 자료 강점) |
| Azure Speech Pronunciation Assessment | 발음·억양 종합 평가 API | 유료 | 한국어 지원 | 중간 | v3 비교 대상 (자체 DTW와 비교 후) |
| Naver CLOVA Voice / Google Cloud TTS / ElevenLabs | 자연스러운 목표 문장 음성(사투리 톤 포함) | 유료 또는 무료 한도 | 높음 | 낮음~중간 | v3: 카테고리별 성우/합성 음성 가이드 |
| 자체 녹음 음원(성우/지인) | 고품질 목표 억양 | 제작비 1회 | 최고 | 낮음 | v3: 대표 10문장부터 |

> 권장 순서: **v2는 브라우저 무료 기능 → v3에서 서버 STT 1개(비교 테스트) → 우수한 쪽만 채택.** 서버 비용이 들기 전까지는 "어절 인식은 참고용, 억양 곡선이 핵심"이라는 안내 문구를 유지한다.

### 5-3. 남은 일 체크리스트

- [ ] GitHub 저장소 `hotpotato99-value/malgyeol` 생성(비공개) — 피클핑 수행
- [ ] `v1` 커밋: `prototypes/v1_malgyeol_engine_test.html`, `README.md`, `CONTRIBUTING_AI.md`
- [ ] `feat/v2-simple-fun` 브랜치 + PR `[v2] 초기 사용자용 단순·재미 UX 개편`
- [ ] 협업 이슈 3개 등록 (Gemini / Meta Muse / Pickle)
- [ ] 제미나이 콘텐츠 30개 생성 → `content/challenges_v3.json` PR → JSON 검증 스크립트로 s·e 구간 0~9 연속성 확인
- [ ] 메타 뮤즈: 엔진 모듈 분리 + 테스트 → PWA → iOS 실기기 체크리스트
- [ ] 초기 사용자 테스트 5명분 기록 → v2.1 우선순위 정리
- [ ] TTS/STT 서버 옵션 1개 비교 시험 (비용·품질)
- [ ] (선택) 피클 미니앱 공유 설정: 사용자가 미니앱 화면 ⋯ 메뉴에서 '초대' 또는 '보기 전용 링크'를 켜면 지인 테스트 가능
