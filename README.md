# 자세 중심 자동 맨몸 운동 코치 (Bodyweight Form Coach)

> **100% 클라이언트 사이드 · 무백엔드 · 개인정보 수집 없음 · MIT 오픈소스**  
> 전 종목 인라인 SVG 자세 도해와 YouTube oEmbed 검증 영상 10편으로 올바른 자세를 따라 하는 모바일 우선 자동 맨몸 운동 웹 앱입니다.

---

## 주요 기능 (Korean)

- **전 종목 인라인 SVG 2패널 자세 도해 (10종, 오프라인 즉시 표시)**
  - `시작 자세 (START)` → `핵심 자세 (BOTTOM/HOLD)`를 한눈에 비교할 수 있는 벡터 다이어그램을 운동 진행 화면 상단과 자세 라이브러리에 모두 수록했습니다.
  - 척추 중립선, 무릎-발끝 수직선 등 정렬 가이드선과 흔한 실수 경고 화살표가 다크/라이트 모드에 자동 대응합니다.
- **YouTube Error 153 방지 & oEmbed 10/10 검증 가이드**
  - 실제 YouTube 썸네일(`i.ytimg.com`) 미리보기 + **▶ 영상 재생(임베드)** 버튼 + **YouTube에서 바로 열기 ↗** 버튼을 제공해 샌드박스 미리보기나 로컬 `file://` 환경에서도 빈 오류 화면이 뜨지 않습니다.
  - 표준 `youtube.com/embed/<id>?rel=0&playsinline=1` URL(`http/https` 환경에서만 `origin` 파라미터 추가), `nocookie` 전환 토글, `referrerpolicy="strict-origin-when-cross-origin"`, `allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"` 속성을 명시했습니다.
  - 수록된 10개 영상 모두 YouTube oEmbed 엔드포인트로 임베드 가능 여부(`10/10`)를 검증했습니다.
- **자동 루틴 생성기**
  - 난이도(`입문` / `초급` / `중급`), 목표 시간(`10` / `15` / `20` / `30분`), 집중 부위(`전신` / `상체` / `하체` / `코어`), **층간소음 방지(Low-impact)** 토글을 조합해 `워밍업 → 메인 서킷 → 쿨다운`을 자동 생성합니다.
  - 각 동작별로 **쉽게(회귀) / 기본 / 심화** 변형 동작을 즉시 교체할 수 있습니다.
- **핸즈프리 타이머 & 한국어 음성 자세 큐**
  - `준비 → 운동 → 휴식` 자동 전환 카운트다운, 일시정지/재개/이전/건너뛰기/처음부터 다시 기능을 제공합니다.
  - Web Speech API 기반 **한국어 음성 코칭(선택 토글)**과 Web Audio API 기반 **비프 효과음(선택 토글)**으로 다음 운동과 #1 핵심 자세 큐를 안내합니다.
- **운동 기록 & 데이터 백업**
  - 브라우저 `localStorage`에만 기록되며, 연속 운동일(Streak), 총 완료 세션, 누적 시간, 최근 7일 운동 막대그래프, **JSON 내보내기/가져오기**를 지원합니다.

## Features (English)

- **10 Inline SVG Two-Panel Posture Diagrams**: Offline-ready `Start` vs `Bottom/Hold` illustrations with dashed alignment guides and red mistake-warning arrows across all 10 exercises, adapting cleanly to dark/light mode.
- **YouTube Error 153 Fix & 10/10 oEmbed-Verified Videos**: Thumbnail click-to-embed facade with `strict-origin-when-cross-origin`, standard `youtube.com/embed` (+ optional `youtube-nocookie.com` toggle), conditional `origin` param (only on `http/https`), and prominent direct YouTube watch links.
- **Automated Routine Generator**, **Hands-Free Timer with Korean Voice Cues**, and **Local Progress Log** with JSON export/import.

---

## 검증된 YouTube 자세 가이드 출처 (oEmbed 10/10 Verified)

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

## 오픈소스 라이선스 및 AI 활용 고지

- License: [MIT License](./LICENSE)
- Styling: Tailwind CSS CDN (`3.4.17`) & Pretendard Web Font CDN
- AI Assistance Disclosure: UI 구조, 인라인 SVG 자세 도해, 자동 루틴 생성 로직, Error 153 우회 설계 및 문서 초안 작성에 AI 어시스턴트(Gemini)가 활용되었으며, 수록된 10개 YouTube 영상 ID는 YouTube oEmbed API로 직접 검증(`10/10`)했습니다.
