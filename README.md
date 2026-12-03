# Hana EZ Student Start Mode 데모

> 외국인 유학생 입국 초기 금융 절차를 선후 의존성 규칙 기반 체크리스트로 풀어낸 인터랙티브 프로토타입

**하나금융그룹 × 금융감독원 청년 금융인재 양성 프로젝트** 예선(4인 팀)에서 본선 합격을 이끈 발표용 프로토타입입니다. 이후 본선에서 결선 진출작 [FinMate](https://github.com/gaga-studio/finmate-app)로 발전했습니다.

<p align="center">
  <img src="output/video/demo_88s_euna_preview.gif" alt="Student Start Mode 데모 미리보기" width="740" />
</p>

| 항목 | 내용 |
|---|---|
| 성과 | 하나 청년 금융인재 예선 본선 합격 · 인터랙티브 HTML 프로토타입 · 상태 규칙 · 시연 영상 제작 |
| 기술 | HTML · CSS · JavaScript (별도 빌드 없는 단일 정적 파일) |

## 기획 배경과 상태 규칙 구조

외국인 유학생은 입국 직후 비자 · ARC(외국인등록증) · 휴대폰 · 계좌 · 체크카드 · 송금처럼 **앞 단계가 끝나야 다음 절차가 열리는 의존 관계**를 짧은 기간에 처리해야 합니다. 단순 정보 나열 대신 사용자의 입국 · 서류 상태를 입력받아 **지금 가능 / 다음 단계 / 잠김**을 자동 분류하고, ARC 수령 등 상태 변화 시 잠긴 항목을 해제하도록 설계했습니다.

```mermaid
flowchart LR
  Input["입국 · 서류 상태 입력<br/>학교 · 비자 · 국적 · ARC 수령"] --> Engine["결정적 상태 규칙 엔진<br/>선후 의존성 평가"]
  Engine --> Now["지금 가능"]
  Engine --> Next["다음 단계"]
  Engine --> Lock["잠김 (ARC 등 조건 충족 시 해제)"]
  Engine --> Cal["맞춤 체크리스트 · 스마트 캘린더"]
  Help["AI 도우미 (역할 분리)<br/>한도 · 장학금 계좌 · 규정 출처 안내"] -.-> Cal
```

- **맞춤 체크리스트 & 스마트 캘린더**: 학교 · 비자 · 국적 · ARC 상태에 따라 비자 만료일 · ARC 수령일 · 계좌 개설 권장일 · 카드 발급 일정을 자동 구성합니다.
- **AI 도우미 역할 분리**: 선후 절차 판정은 결정적 규칙으로 처리하고, AI 도우미는 이체 한도 · 장학금 계좌 · 서류 준비 같은 맥락형 질문과 하나은행 규정 출처 안내를 보조합니다.

## 최종 산출물

| 구분 | 파일 | 설명 |
|---|---|---|
| 최종 HTML | [`demo.html`](demo.html) | 발표 · 녹화 기본 진입 파일 (보관용 사본: [`demo_88s_euna.html`](demo_88s_euna.html)) |
| 최종 영상 | [`output/video/demo_88s_euna_final.mp4`](output/video/demo_88s_euna_final.mp4) | 4K H.264 + AAC 발표 영상 |
| 미리보기 GIF | [`output/video/demo_88s_euna_preview.gif`](output/video/demo_88s_euna_preview.gif) | 전체 시연 흐름 요약 GIF |
| 오디오 | [`docs/audio/demo_88s_euna_audio_events.md`](docs/audio/demo_88s_euna_audio_events.md) | 효과음 타임코드 · [출처 문서](docs/audio/demo_88s_euna_audio_sources.md) |

## 실행 방법

```bash
python3 -m http.server 8000
# 짧은 발표 흐름: http://localhost:8000/demo.html?mode=short
# 전체 타임라인:  http://localhost:8000/demo.html
```

## 한계

- 실제 금융 상품 가입이나 외부 은행 API · 라이브 LLM을 호출하지 않는 발표용 정적 프로토타입입니다.
- 공모전 배경 · 경쟁사 분석 · 기획 초안은 `user_documents/`에, 이전 실험 HTML은 `archive/html/`에 분리 보관했습니다.
