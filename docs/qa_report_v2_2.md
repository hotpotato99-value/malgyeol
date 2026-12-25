# 말결 v2.2 — 실제 한국어 음성 MP3 전면 적용 · QA 보고서

> 작성: 2026-12-25 · 브랜치 `feat/v2.2-real-audio` (feat/v2-simple-fun 위에 스택) · 기준 파일 `index.html` (v2.2)

## 1. 무엇이 바뀌었나 (v2.1 → v2.2)

| 항목 | v2.1 | v2.2 |
|---|---|---|
| 목표 문장 듣기 | 브라우저 기본 TTS (`speechSynthesis`) | **실제 한국어 MP3** (`<audio>` · `./audio/{id}.mp3`) |
| 억양 멜로디(비프음) | 기본 듣기 버튼 | **보조 옵션**(`details.audioOpts`) 안으로 분리 — 개발·보조용 |
| 비포·애프터 톤 | 비프음 멜로디 | **실제 MP3** — 사투리 톤 `{id}.mp3` → 표준어 교정 톤 `{id}_std.mp3` |
| 내 목소리 ↔ 원음 | 내 녹음 → TTS | 내 녹음 → **실제 MP3 원음** |
| 속도 0.8x / 1.0x / 1.15x | 멜로디·TTS rate 에만 적용 | **`<audio>.playbackRate` 연동** (재생 중에도 즉시 반영) |
| 파일 없음/깨짐 | — | 브라우저 TTS로 **자동 폴백** + 노란 안내 문구(`audioStatus.warn`) + 토스트 |
| 교체 편의 | — | `AUDIO_OVERRIDE` 설정 구조 · 같은 이름 파일 덮어쓰기 · 안내 문구 |
| 마이크 안내 | 접힌 가이드 1개 | 상단 **“폰에서 마이크가 안 열릴 때”** 짧은 안내 + 마이크 카드 가이드 보강 |
| 명대사 카드 | 5개 (q1~q5) | **6개** — 《극한직업》 고반장 대사 카드 `q6` 신규 추가 |
| 챌린지 수 | 22 | **23** (사투리 8 · 실전 비즈니스 5 · 명대사 6 · 아나운서 4) |
| 바뀌지 않은 것 | — | DTW+4요소 억양 채점(평탄한 톤 58.0점 불합격), 성장 그래프·진도 바·약점 재도전·오마주 안내 — **코드 무수정** (회귀 테스트 통과) |

### 1.1 《극한직업》 카드 `q6`
- 문구(확정): **“지금까지 이런 맛은 없었다. 이것은 갈비인가, 통닭인가. 예, 수원 왕갈비통닭입니다.”**
- v2.1에는 《극한직업》 카드가 없었기 때문에 명대사 카테고리에 **신규 카드(q6)** 로 추가했다.
- 음성은 사용자가 직접 듣고 확정한 `04_movie_line_full_140x.mp3`(ko-kr-assistant-5, `atempo=1.4`, 5.21초)을 **바이트 그대로** `audio/q6.mp3`로 사용.
- 억양 곡선·어절 토큰·호흡/감정/성대 포인트·칭호 3종을 v2.1 카드와 같은 형식으로 작성.

### 1.2 속도 기준 (사용자 피드백 반영)
- **`atempo=1.4` 는 q6(수원 왕갈비통닭) 1건뿐.** 나머지 35개 파일은 전부 **1.0x 일반 속도**로 생성했다.
- q1~q5 명대사는 같은 목소리(ko-kr-assistant-5, q6과 동일)로 **챌린지 문장과 글자까지 같은 1.0x** 음성을 새로 생성했다.
  - 참고: 확인용으로 만들어져 있던 `downloads/malgyeol_samples/q2_raw.mp3`(“…확실해요?”), `q4_raw.mp3`(“…모든 날이 좋았다.”)는 챌린지 문장보다 길고, q1·q3·q5는 목소리가 달라 그대로 쓰지 않았다.
  - 앱의 속도 버튼(0.8x·1.0x·1.15x)은 재생 시 `playbackRate`로 곱해 적용되므로, q6도 1.0x 버튼 = 승인된 1.4배속 그대로 재생된다.

## 2. 음성 파일 (36개 · 758,640 bytes ≈ 741KB · 총 94.3초)

| 구분 | 파일 | 개수 | 목소리 |
|---|---|---|---|
| 사투리·실전 비즈니스 (기본/사투리 톤) | `audio/{id}.mp3` | 13 | 경상도·부산(d1~d3, STD-002, b1~b4, STD-001): `ko-kr-podcaster-9` (승인 샘플 02) / 전라도·충청도(d4~d7): `ko-kr-storyteller-1` (승인 샘플 03) |
| 사투리·실전 비즈니스 (표준어 교정 톤) | `audio/{id}_std.mp3` | 13 | `ko-kr-assistant-3` (승인 샘플 01 표준어 아나운서) |
| 명대사 | `audio/q1.mp3` ~ `q6.mp3` | 6 | `ko-kr-assistant-5` (승인 샘플 04) · q1~q5 1.0x, **q6만 1.4x** |
| 아나운서 | `audio/a1.mp3` ~ `a4.mp3` | 4 | `ko-kr-assistant-3` (승인 샘플 01) |

- 길이 범위: 최단 `q1.mp3` 0.93초 · 최장 `q6.mp3` 5.21초.
- 파일별 대사·목소리·길이·크기 표: [`docs/audio_map_v2_2.md`](audio_map_v2_2.md) (같은 표를 `downloads/malgyeol_v2_2_audio_map.md` · `.csv`에도 저장).
- 승인 샘플 01~03은 문장이 챌린지 지문과 달라(예: 01은 “오늘 주요 뉴스를 전해드리겠습니다…”) 그대로 넣지 않고, **같은 목소리 ID로 챌린지 문장을 정확히 읽힌 음성**을 새로 만들었다. 샘플 04(풀버전 1.4x)만 문장이 일치해 그대로 재사용했다.

## 3. 오디오 경로 · 교체 구조

```
projects/malgyeol/
├─ index.html            ← GitHub Pages / 로컬 서버 루트 진입점 (v2.2)
├─ audio/{id}.mp3        ← 23개 (기본)
├─ audio/{id}_std.mp3    ← 13개 (dual 챌린지 표준어 교정 톤)
├─ prototypes/v2_malgyeol_fun.html  (index.html과 동일 내용)
└─ docs/{qa_report_v2_2.md, audio_map_v2_2.md}
```

- 기본 경로: `./audio/{id}.mp3`, 표준어 톤: `./audio/{id}_std.mp3` (`AUDIO_BASE`/`AUDIO_EXT`).
- 원어민 녹음본 교체:
  ```js
  var AUDIO_OVERRIDE = {
    q1: './audio/q1_native.mp3',
    d1: { dialect:'./audio/d1_native.mp3', standard:'./audio/d1_std.mp3' }
  };
  ```
  또는 `audio/` 안의 같은 이름 파일을 덮어쓰기.
- 오프라인 단독 미리보기(`downloads/malgyeol_v2_2_preview.html`)에서는 `window.__MALGYEOL_AUDIO_INLINE`(base64 data URI, 36개 전부 내장)을 먼저 사용한다 — 파일 1.09MB.

## 4. 검증 결과 (2026-12-25 · `work/malgyeol/tests/`)

실행: `python3 work/malgyeol/tests/test_fun_v22_audio.py` · `python3 work/malgyeol/tests/test_fun_smoke_v21.py`(경로만 v2.2로 변경)

| 검증 | 결과 |
|---|---|
| JS 구문 (QuickJS `new Function` 파싱) | 통과 |
| 챌린지 수 / `q6` 문구·카테고리 | 23개 · 문구 일치 · `quote` |
| 챌린지 ID ↔ `audio/*.mp3` 매칭 | 참조 36 / 존재 36 / **누락 0 / 잉여 0** |
| `q6.mp3` = 승인 샘플 `04_movie_line_full_140x.mp3` | 바이트 동일 · 5.21초 |
| q1~q5 길이 (1.0x 확인) | 0.93 / 1.16 / 1.60 / 2.64 / 2.67초 (모두 3초 미만) |
| `btnTts` → `<audio>` src | d1 `./audio/d1.mp3` · 표준어 모드 `./audio/d1_std.mp3` · q6 `./audio/q6.mp3` |
| 속도 연동 | `setSpeed(1.15)` → 재생 중 `playbackRate` 1.15 즉시 반영 |
| 비포/애프터 버튼 | `./audio/d1.mp3` → `./audio/d1_std.mp3` |
| 파일 없음(`onerror`) | 노란 안내 `음성 파일(audio/q6.mp3)을 불러오지 못해 기기 음성으로 대신 읽어요.` + TTS 폴백 호출 |
| `AUDIO_OVERRIDE` | 단일 문자열·`{dialect, standard}` 모두 교체, 삭제 시 원복 |
| 채점 회귀 — 정확한 억양 | 23/23 통과 (99.0~100.0점) |
| 채점 회귀 — 평탄한 톤 | 23/23 **58.0점 불합격** (전 챌린지 동일) |
| v2.1 스모크 회귀 | 23개 카드 열기·dual 13개 표준어 전환·ba/perf/arrow 카드 표시·성장 그래프·weakBtn·assumed 채점 모두 통과 |
| 미리보기 파일 base64 내장 | 36/36 키가 `data:audio/mpeg;base64,…` 로 반환 |

## 5. 배포 상태

- 저장소 `hotpotato99-value/malgyeol` — **PRIVATE** 확인 (`private:true`, `visibility:private`). **공개 전환하지 않음.**
- 브랜치 `feat/v2.2-real-audio` 푸시 완료 → PR #2 (base: `feat/v2-simple-fun`). PR #1은 OPEN 유지.
- GitHub Pages 활성화 시도: `POST /repos/hotpotato99-value/malgyeol/pages` → **403 `Resource not accessible by integration`** (연결된 GitHub 앱 토큰에 Pages/Administration 권한이 없음). `GET …/pages`도 동일 403.
- 추가로, GitHub **Free 플랜의 비공개 저장소**는 GitHub Pages 자체가 제공되지 않는다(공개 저장소 또는 GitHub Pro/Team 이상 필요). 따라서 Pages로 HTTPS 주소를 받으려면 사용자 선택이 필요:
  1. 저장소를 **Public**으로 전환(코드·음성 공개됨) + Settings → Pages → Deploy from a branch → `main`(또는 머지 후 기본 브랜치) `/ (root)`
  2. GitHub **Pro** 업그레이드 후 비공개 유지 + Pages 활성화
  3. **Vercel/Netlify** 무료 플랜으로 비공개 저장소 연결(비밀 링크 배포, 로그인 필요)
- Pages 없이도 지금 바로 확인 가능한 경로: `downloads/malgyeol_v2_2_preview.html`(더블클릭, 음성 내장) · `downloads/malgyeol_v2_2_bundle.zip`(로컬 서버 `python3 -m http.server`로 열면 마이크 사용 가능).

## 6. 남은 한계 (실기기 미검증)

- 검증은 QuickJS + DOM/Audio 스텁 기반이다. **실제 iOS Safari / Android Chrome에서의 MP3 재생, 자동재생 정책, `playbackRate` 음정 유지, 마이크 권한 팝업, `getUserMedia` 녹음, STT(Web Speech) 동작은 배포 후 실기기 확인이 필요하다.**
- 마이크는 `https://` 또는 `localhost`에서만 열린다. `file://`·미리보기 창·메신저 인앱 브라우저에서는 막힐 수 있어 화면 안내(녹음 파일 올려 채점)를 함께 제공한다.
- 피클 미니앱(`miniapp/index.html`, `mini-apps/malgyeol-v2/index.html`)은 이번 v2.2에서 변경하지 않았다(마이크 없는 억양 게임 버전 v2.1 그대로).
- TTS 목소리는 AI 합성 음성이다. “실제 사람”이 아니라 “사람이 듣기 좋은 한국어 합성 목소리”이며, 원어민 녹음본은 `AUDIO_OVERRIDE`로 교체하는 구조다.
