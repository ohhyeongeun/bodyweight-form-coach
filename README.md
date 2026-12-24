# 자세 중심 자동 맨몸 운동 코치 (Bodyweight Form Coach)

> **100% 클라이언트 사이드 · 무백엔드 · 개인정보 수집 없음 · MIT 오픈소스**  
> 검증된 YouTube 자세 가이드 10편을 보며 따라 하는 모바일 우선 자동 맨몸 운동 웹 앱입니다.

---

## 주요 기능 (Korean)

- **검증된 실제 YouTube 자세 가이드 10종**
  - 개인정보 강화 모드(`https://www.youtube-nocookie.com/embed/<id>`)로 재생하며, 임베드가 제한되는 환경을 위해 모든 카드에 **유튜브 직접 열기 ↗** 링크를 제공합니다.
  - 운동 진행 중에도 현재 동작의 자세 영상, **자세 체크리스트 3포인트**, **흔한 실수 TOP 3**가 타이머 옆(모바일에서는 상단)에 지속적으로 표시됩니다.
- **자동 루틴 생성기**
  - 난이도(`입문` / `초급` / `중급`), 목표 시간(`10` / `15` / `20` / `30분`), 집중 부위(`전신` / `상체` / `하체` / `코어`), **층간소음 방지(Low-impact)** 토글을 조합해 `워밍업 → 메인 서킷 → 쿨다운`을 자동 생성합니다.
  - 각 동작별로 **쉽게(회귀) / 기본 / 심화** 변형 동작을 즉시 교체할 수 있습니다.
- **핸즈프리 타이머 & 한국어 음성 자세 큐**
  - `준비 → 운동 → 휴식` 자동 전환 카운트다운, 일시정지/재개/이전/건너뛰기/처음부터 다시 기능을 제공합니다.
  - Web Speech API 기반 **한국어 음성 코칭(선택 토글)**과 Web Audio API 기반 **비프 효과음(선택 토글)**으로 다음 운동과 #1 핵심 자세 큐를 안내합니다.
- **운동 기록 & 데이터 백업**
  - 브라우저 `localStorage`에만 기록되며, 연속 운동일(Streak), 총 완료 세션, 누적 시간, 최근 7일 운동 막대그래프, **JSON 내보내기/가져오기**를 지원합니다.
- **다크/라이트 모드 & 모바일 우선 반응형 UI**

## Features (English)

**Bodyweight Form Coach** is a 100% client-side, zero-backend, zero-API-key, mobile-first Korean web app focused on proper exercise form before intensity:

- **10 Verified Real YouTube Posture Guides**: Embedded via `youtube-nocookie.com` with direct YouTube watch-link fallbacks, 3-point checklists, and "Top 3 Common Mistakes" visible alongside the timer throughout each workout.
- **Automated Routine Generator**: Level (`입문`/`초급`/`중급`), duration (`10`/`15`/`20`/`30 min`), focus (`전신`/`상체`/`하체`/`코어`), and low-impact (quiet floor) toggle generating warm-up → main circuit → cool-down with instant regression/progression swaps.
- **Hands-Free Timer & Korean Voice Cues**: Auto-advancing transition/work/rest timer with optional Web Speech API Korean voice cues and Web Audio beep cues.
- **Local Progress Log**: `localStorage`-only history, streak counter, 7-day bar summary, and JSON export/import.

---

## 검증된 YouTube 자세 가이드 출처 (Verified Video Sources)

모든 영상 ID는 YouTube 검색 API를 통해 실제 존재 및 재생 가능 여부(`isPlayable: true`)를 확인했습니다. 영상의 저작권은 각 크리에이터에게 있으며, 본 앱은 공식 YouTube 임베드 플레이어 및 직접 링크로만 연결합니다.

| # | 운동 (Exercise) | 채널 (Channel) | 길이 | YouTube 링크 |
|---|---|---|---|---|
| 1 | 푸시업 (Push-up) | 바벨라토르 홈트레이닝 BARBELLATOR | 4:18 | [영상 보기](https://www.youtube.com/watch?v=-_DUjHxgmWk) |
| 2 | 맨몸 스쿼트 (Bodyweight Squat) | 운동가이더 | 12:21 | [영상 보기](https://www.youtube.com/watch?v=fy9URmTqNio) |
| 3 | 플랭크 (Plank) | 정선근 TV | 12:55 | [영상 보기](https://www.youtube.com/watch?v=SIO3FQPlqN4) |
| 4 | 리버스 런지 (Reverse Lunge) | Jack Hanrahan Fitness | 8:21 | [영상 보기](https://www.youtube.com/watch?v=-Nr6dqEvz3Q) |
| 5 | 글루트 브릿지 (Glute Bridge) | 문쌤재활 | 4:49 | [영상 보기](https://www.youtube.com/watch?v=9Ej9hh-D0is) |
| 6 | 버드독 (Bird Dog) | 한의사트레이너 | 6:58 | [영상 보기](https://www.youtube.com/watch?v=-FKTj_-66NI) |
| 7 | 인버티드 로우 / 문틀 등운동 (Row/Pull) | 건지부부 | 6:26 | [영상 보기](https://www.youtube.com/watch?v=x6-ylNey98A) |
| 8 | 파이크 푸시업 (Pike Push-up) | Master Choi | 15:19 | [영상 보기](https://www.youtube.com/watch?v=XMQo6XZwaoc) |
| 9 | 데드버그 (Dead Bug) | 건강의학전문채널 하이닥 | 6:57 | [영상 보기](https://www.youtube.com/watch?v=dzs4bADSVN0) |
| 10 | 할로우 바디 홀드 (Hollow Body Hold) | 바벨라토르 홈트레이닝 BARBELLATOR | 7:10 | [영상 보기](https://www.youtube.com/watch?v=HMb8Ald7p3w) |

---

## 안전 및 비의료 안내 (Safety Disclaimer)

본 앱은 일반 운동 안내 도구이며 의학적 진단·재활 처방을 대체하지 않습니다. 관절 통증이나 어지러움이 있으면 즉시 중단하세요.

## 오픈소스 라이선스 및 사용 기술 (Credits)

- License: [MIT License](./LICENSE)
- Styling: Tailwind CSS CDN (`3.4.17`) & Pretendard Web Font CDN
- Audio/Voice: Browser native Web Audio API & Web Speech API (`speechSynthesis`)
- Storage: Browser `localStorage` only (no backend, no analytics, no personal data collection)

## AI 활용 고지 (AI Assistance Disclosure)

이 프로젝트의 UI 구조, 자동 루틴 생성 로직, 타이머/음성 코칭 스크립트 및 문서 초안 작성에 AI 어시스턴트(Gemini)가 활용되었습니다. 수록된 10개 YouTube 영상 ID는 도구 검색을 통해 실제 존재 및 재생 가능 여부를 검증했습니다.
