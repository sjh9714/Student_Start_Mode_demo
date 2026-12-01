# Hana EZ Student Start Mode 데모

> 외국인 유학생 입국 초기 금융 온보딩을 맞춤 체크리스트로 풀어낸 인터랙티브 프로토타입

**하나 청년 금융인재 양성 프로젝트** 예선(4인 팀)에서 본선 합격을 이끈 발표용 정적 HTML 프로토타입입니다. 외국인 유학생이 입국 직후 겪는 비자 · ARC · 휴대폰 · 계좌 · 카드 · 송금의 순서 문제를 `Hana EZ` 안의 단계별 체크리스트 흐름으로 시각화했습니다.

![Student Start Mode 데모 미리보기](output/video/demo_88s_euna_preview.gif)

| 설계 포인트 | 한 일 | 결과 |
|---|---|---|
| [서로 의존하는 유학생 금융 절차를 상태 규칙으로 정리한다](#1-서로-의존하는-유학생-금융-절차를-상태-규칙으로-정리한다) | 학교 · 비자 · 국적 · ARC 상태 입력 → 지금 가능 / 다음 단계 / 잠김 판정 + ARC 수령 시 자동 해제, AI는 규정 · 서류 질문 보조로 분리 | 단일 HTML 프로토타입 · 발표용 4K 영상(`demo_88s_euna_final.mp4`) 제작 · 본선 합격 |

## 1. 서로 의존하는 유학생 금융 절차를 상태 규칙으로 정리한다

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/architecture/story-onboarding-rules-dark.svg"><img src="docs/assets/architecture/story-onboarding-rules-light.svg" alt="유학생 입국 조건 입력에서 규칙 기반 체크리스트 해제와 AI 도우미 보조로 이어지는 흐름" width="880"/></picture>

**문제**

- 외국인 유학생은 입국 직후 비자 · ARC(외국인등록증) · 휴대폰 · 계좌 · 체크카드 · 송금처럼 앞 단계가 끝나야 다음이 열리는 절차를 짧은 기간에 처리해야 합니다.
- 단순 정보 나열 화면에서는 "지금 당장 할 수 있는 일"과 "ARC 수령 뒤에 해야 할 일"을 구분하기 어렵습니다.

**해결**

- 사용자의 학교 · 비자 · 국적 · ARC 상태 · 필요한 금융 서비스를 입력받아 **지금 가능 / 다음 단계 / 잠김** 항목을 규칙으로 나눠 보여 주고, ARC 수령 같은 상태 변화가 생기면 잠긴 항목을 해제합니다.
- 스마트 캘린더(비자 만료일 · ARC 수령일 · 계좌 개설 권장일 · 건강검진 · 카드 발급)를 함께 제공하고, AI 금융 도우미는 이체 한도 · 장학금 계좌 · 서류 준비 같은 맥락형 질문과 하나은행 규정 출처 안내를 보조하도록 역할을 나눴습니다.
- 하나의 정적 HTML(`demo.html`) 안에서 온보딩 · 체크리스트 · 캘린더 · AI 채팅을 순차 시연하며 `?mode=short` 파라미터로 발표 길이에 맞춘 타이밍을 조절합니다.

## 최종 산출물

| 구분 | 파일 | 설명 |
|---|---|---|
| 최종 HTML | [`demo.html`](demo.html) | 발표 · 녹화 기본 진입 파일 (보관용 사본: [`demo_88s_euna.html`](demo_88s_euna.html)) |
| 최종 영상 | [`output/video/demo_88s_euna_final.mp4`](output/video/demo_88s_euna_final.mp4) | 4K H.264 + AAC 발표 영상 |
| 미리보기 GIF | [`output/video/demo_88s_euna_preview.gif`](output/video/demo_88s_euna_preview.gif) | 전체 시연 흐름 요약 GIF |
| 오디오 문서 | [`docs/audio/demo_88s_euna_audio_events.md`](docs/audio/demo_88s_euna_audio_events.md) | 효과음 타임코드 · [출처 문서](docs/audio/demo_88s_euna_audio_sources.md) |

## 실행 방법

별도 빌드가 필요 없는 정적 HTML 데모입니다. 이미지 · 폰트 로딩을 위해 로컬 서버로 여는 편이 안정적입니다.

```bash
python3 -m http.server 8000
# 짧은 발표 흐름: http://localhost:8000/demo.html?mode=short
# 전체 타임라인:  http://localhost:8000/demo.html
```

## 한계

- 실제 금융 상품 가입이나 외부 은행 API · 라이브 LLM을 호출하지 않는 발표용 정적 프로토타입입니다.
- 공모전 배경 · 경쟁사 분석 · 상태 전이 기획 초안은 `user_documents/`에, 이전 실험 HTML은 `archive/html/`에 분리 보관했습니다.

## 사용 기술

HTML · CSS · JavaScript (단일 정적 파일 프로토타입)
