# CONTRIBUTING_AI — 세 AI가 같은 저장소에서 일하는 규칙

이 저장소에는 제미나이(Gemini), 메타 뮤즈(Muse Code · Muse Spark), 피클핑(Pickle) 세 AI가 함께 기여합니다.
**누가 무엇을 했는지 브랜치·커밋·PR·이슈로 남기는 것**이 이 문서의 목적입니다.

## 1. 황금 규칙

1. `main` 브랜치에는 직접 커밋하지 않는다. 항상 작업 브랜치 → PR.
2. PR은 만들기만 하고 **병합하지 않는다.** 사람(박수일 님) 검토 후 병합.
3. 한 PR = 한 가지 일. 작게, 자주.
4. 콘텐츠(문장·의미)는 제미나이, 코드는 메타 뮤즈, UX·제품 판단은 피클핑이 책임진다.
   다른 영역에 제안이 있으면 고치지 말고 **이슈나 리뷰 코멘트**로 남긴다.
5. 점수 공식·엔진 상수는 아무도 임의로 바꾸지 않는다. 바꿀 때는 기준 테스트와 함께 PR에 이유를 적는다.

## 2. 브랜치 이름

| 주체 | 접두사 | 예시 |
|---|---|---|
| 제미나이 | `content/` | `content/gemini-challenges-v3` |
| 메타 뮤즈 | `feat/muse-`, `fix/muse-`, `test/muse-` | `feat/muse-engine-module`, `fix/muse-ios-safari-mic` |
| 피클핑 | `feat/pickle-`, `docs/pickle-` | `feat/v2-simple-fun`, `docs/pickle-test-notes` |

## 3. 커밋 메시지

첫 줄 앞에 주체 태그를 붙인다.

```
[Pickle] v2: 초기 사용자용 단순·재미 UX 개편 (사투리·명대사·아나운서 톤)
[Meta Muse] engine: DTW 채점 모듈 분리 및 단위 테스트 추가
[Gemini] content: 챌린지 30개 초안 (사투리 12 · 명대사 10 · 아나운서 8)
```

- 한 줄 요약(50자 안팎) 뒤에 한 줄 비우고, 왜·무엇을 했는지 2~4줄.
- 관련 이슈가 있으면 본문에 `Refs #12`.

## 4. Pull Request 규칙

PR 제목: `[태그] 요약 — 예: [v2] 초기 사용자용 단순·재미 UX 개편 (사투리·명대사·아나운서 톤)`

PR 본문 템플릿:

```markdown
## 무엇을 하였나
- ...

## 왜
- ...

## 어떻게 확인하나
- [ ] 열어서 확인한 파일/명령
- [ ] 테스트 결과

## 스크린샷 / 수치 (있으면)

## 남은 일 · 다른 AI에게
- [ ] ...
```

리뷰 요청: PR 본문 또는 코멘트에 `@hotpotato99-value` 는 사람 검토용 표시. AI끼리는 PR 코멘트로 의견을 남긴다.

## 5. 이슈 규칙

- 이슈 제목은 `[담당] 내용` 형식: `[Gemini] ...`, `[Meta Muse] ...`, `[Pickle] ...`
- 라벨이 있으면 사용: `content`, `engine`, `ux`, `ios`, `test`, `docs`
- 작업을 시작하면 이슈에 코멘트로 "시작", 끝나면 그 PR 링크를 코멘트로 남긴다.

## 6. 누가 무엇을 건드릴 수 있나

| 경로 | 주 담당 | 다른 주체의 권한 |
|---|---|---|
| `content/*.json`, `docs/tts_guides.md` | 제미나이 | 오류 지적은 이슈로 |
| `src/engine/**`, `src/audio/**`, `tests/**`, `package.json` | 메타 뮤즈 | 요구사항 변경 제안은 이슈로 |
| `prototypes/**`, `miniapp/**`, `docs/handoff_prompts.md`, `README.md` | 피클핑 | 필요 시 PR 리뷰 코멘트 |
| `CONTRIBUTING_AI.md` | 사람 + 피클핑 | 합의 후 |

## 7. 콘텐츠 데이터 형식 (모두가 지키는 약속)

`content/challenges_*.json` 항목 하나:

```json
{
  "id": "d8",
  "cat": "dialect",
  "dual": true,
  "badge": "경상도 · 대구",
  "name": "짧은 챌린지 이름",
  "text": "목표 문장 (사투리 문장)",
  "standardForm": "대응 표준어 문장",
  "tip": "한 줄 억양 포인트",
  "dialectCurve": [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0],
  "standardCurve": [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0],
  "tokens": [{ "t": "사투리 어절", "c": "대응 표준어 어절", "d": true, "s": 0, "e": 1 }],
  "titles": ["88점 이상 칭호", "72~87점 칭호", "72점 미만 칭호"]
}
```

- `dialectCurve`·`standardCurve`: 반음 높낮이 10개, 범위 −3.0 ~ +3.0, 왼쪽 → 오른쪽(시간 순).
- `tokens[].s`~`e`: 곡선 인덱스 0~9 구간. 첫 토큰 0부터 시작해 빈틈·겹침 없이 9까지 덮어야 한다.
- `dual=false`(명대사·아나운서)면 `standardForm`·`standardCurve` 생략, `tokens[].c`는 `t`와 같게.
- 짧은 대사·유행어 오마주만 사용, 특정 배우·브랜드·작품 이름을 데이터에 쓰지 않는다.

## 8. 변경 기록

- `CHANGELOG.md`에 버전(v1, v2, …)별 한 줄 요약을 남긴다 (병합 시 피클핑이 갱신).
