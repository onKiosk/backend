# 온키오스크 (OnKiosk) — Backend & On-Device AI Engine

> **말로도, 손으로도 주문하는 접근성 기반 온디바이스 음성 AI 카페 키오스크**  
> 한성대학교 컴퓨터공학부 · 2026학년도 2학기 「모바일시스템응용프로젝트 (V021009)」 산학협력프로젝트 (8분반 1팀)

---

## 1. 프로젝트 소개

**온키오스크(OnKiosk)**는 복잡한 다단계 터치 UI, 작은 글씨, 화면 높이 제약으로 키오스크 주문에 어려움을 겪는 **고령층(73세 페르소나), 저시력자, 휠체어·저신장 이용자**를 위한 온디바이스 AI 기반 배리어프리 카페 안내 키오스크입니다.

기존 클라우드 음성 키오스크가 인터넷 단절 시 주문이 중단되고, 음성·고객 데이터의 외부 서버 전송 및 상시 API 종량제 비용 문제가 발생하는 한계를 해결하기 위해, **Orange Pi 5 Plus (RK3588 16GB)** 보드 내부에서 **STT → LLM → TTS → 정책 검증 → DB 저장** 전 과정을 로컬 실행하도록 구현했습니다.

### 핵심 특징 및 검증 성과

- **완전 오프라인 온디바이스 SUDA 파이프라인 (`Wi-Fi` 차단 실증)**
  - **STT (`8-Core ARM CPU`)**: `sherpa-onnx` (`Silero VAD` + `SenseVoice int8`) + 25종 카페 메뉴 오인식 교정 후처리 — 평균 `244 ms` (대표 `249 ms`)
  - **LLM (`3-Core NPU · 6 TOPS`)**: `Llama-3.2-1B-Instruct v7 LoRA` **RKLLM 1.3.0 W8A8 양자화 모델 (`1.78 GB`)** `ctypes` 직결 추론 (`max_context=512`, 매 턴 KV 캐시 초기화) — `TTFT 392 ms`, 약 `15 tok/s`, `/api/action` `1.5~2.4초` (대표 `2,289 ms`)
  - **TTS (`ARM CPU`)**: 983문구 WAV 디스크 캐시 우선 재생 (`0 ms`), 오프라인/미캐시 시 `VITS(64 LRU)` 폴백 (`389~666 ms`), 온라인 미캐시 시 `edge-tts` 캐시 보강
  - **전체 왕복 응답**: 발화 종료 → STT → NPU LLM → 화면·TTS 안내 **약 `2.6초`** (목표 `2~3초대` 충족, 외부 API 호출 **`0건`**)
- **한국어 카페 주문 데이터셋(`v7`) 및 정량 평가**
  - `v5 (240건)` → `v6 (3,800건)` → **`v7 (7,600건: 학습 6,080 / 평가 1,520, 19종 Action 균등·중복 0건, Hard Negative 200건 포함)`**
  - 동일 평가셋 `1,520건` 기준 (`A100 80GB GPU · LoRA BF16`): **JSON 형식 성공률 `99.9%`**, **Action 정확도 `91.6%`** (`v6 88.8%` 대비 `+2.9%p`), **완전 일치 `87.4%`** (`v6 84.0%` 대비 `+3.4%p`), **혼잣말(`no_action`) 방어 `80.0%`** (`v6 40.0%` 대비 `+40.0%p`)
  - *(향후 과제: `RKLLM W8A8` 380건 캘리브레이션 양자화 모델 대상 `1,520건` 전체 평가셋 정량 재평가 예정)*
- **3중 Fail-Safe · 데이터 무결성 · 개인정보 보호 (코드 기준)**
  - **3중 안전망**: ① 서버 정책 가드레일(`policy.py`: 품절 → `inform_sold_out`, 필수 옵션 누락 → `ask_clarification`) ② 프론트엔드 로컬 규칙 폴백(`resolveIntent`) ③ 연속 2회 실패 시 직원 호출(`call_staff`)
  - **DB 무결성**: `SQLite WAL` + `BEGIN IMMEDIATE` 트랜잭션 기반 중복 없는 원자적 주문번호(`A001~`) 발급 및 서버 측 가격 재계산
  - **개인정보 최소화**: 고객 음성은 디스크에 저장하지 않고 처리 직후 디코딩 버퍼 0 덮어쓰기(`best-effort`), 스탬프 적립 전화번호는 `HMAC-SHA256`(별도 비밀키) + 뒤 4자리만 저장
  - **자동화 테스트**: 백엔드 `pytest 325건` · 프론트엔드 `node --test 45건` 총 **`370건` 통과**

---

## 2. 팀 소개 (Team OnKiosk · 8분반 1팀)

- **지도교수**: **정병덕** 교수 (한성대학교 컴퓨터공학부 모바일소프트웨어트랙)
- **산업체 멘토**: **김민선 · 한하평** 멘토 (**마음AI**)

| 구분 | 이름 | 학과(트랙) | 담당 역할 |
| :--- | :---: | :--- | :--- |
| **팀장** | **김민재** | 모바일소프트웨어 / 디지털콘텐츠·가상현실 | 프로젝트 총괄, `Llama-3.2-1B` LoRA 학습, `RK3588 W8A8` 양자화, 온디바이스 STT·TTS(`speech_engine.py`)·SQLite DB 구축 및 보드 통합 |
| **팀원** | **김영은** | 모바일소프트웨어 / 웹공학 | 고령층·장애인 3종 페르소나 및 주문 시나리오 도출, 주문 흐름·배리어프리 UI/UX 개선 |
| **팀원** | **양승민** | 웹공학 / 모바일소프트웨어 | 73세 페르소나 수립, 19종 Action·SP01 표준화, `v5~v7` 데이터셋 구축·정제 및 GPU 정량 평가(`1,520건`) |
| **팀원** | **이용우** | 모바일소프트웨어 / 디지털콘텐츠·가상현실 | FastAPI 코어 API 및 3중 정책 가드레일(`policy.py`) 구현, `v6 vs v7` 벤치마크 및 백엔드 `pytest` 테스트 구축 |
| **팀원** | **최서영** | 모바일소프트웨어 / 웹공학 | Next.js 15 / React 19 배리어프리 4대 모드 웹앱, Zustand 하이브리드·로컬 규칙 폴백(`resolveIntent`) 구현 |

---

## 3. 저장소 및 제출 기준 (Branch / Tag)

| 구분 | 저장소 URL | 기준 Branch | 제출 Tag |
| :--- | :--- | :---: | :---: |
| **Backend (본 저장소)** | https://github.com/onKiosk/backend | `dev` | `v1.0.0` |
| **Frontend** | https://github.com/onKiosk/frontend | `dev` | `v1.0.0` |

---

## 4. 개발문서 (6종)

- **Google Drive 통합 폴더**: [온키오스크 보고서 (Google Drive)](https://drive.google.com/drive/folders/1kK3_SX_3Q0c3BhXqJbwrZ7iIOlN6M7Fd)
- **저장소 `docs/` 디렉토리** 내 6종 문서가 포함되어 있습니다:

| 번호 | 문서명 | 파일 경로 |
| :---: | :--- | :--- |
| 1 | 요구사항 정의서 | [`docs/[8]1팀(온키오스크) 요구사항 정의서.hwp`](./docs/%5B8%5D1%ED%8C%80(%EC%98%A8%ED%82%A4%EC%98%A4%EC%8A%A4%ED%81%AC)%20%EC%9A%94%EA%B5%AC%EC%82%AC%ED%95%AD%20%EC%A0%95%EC%9D%98%EC%84%9C.hwp) |
| 2 | 아키텍처 설계서 | [`docs/[8]1팀(온키오스크) 아키텍처 설계서.hwp`](./docs/%5B8%5D1%ED%8C%80(%EC%98%A8%ED%82%A4%EC%98%A4%EC%8A%A4%ED%81%AC)%20%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98%20%EC%84%A4%EA%B3%84%EC%84%9C.hwp) |
| 3 | 모델 설계 및 최적화 문서 | [`docs/[8]1팀(온키오스크) 모델 설계 및 최적화 문서.hwp`](./docs/%5B8%5D1%ED%8C%80(%EC%98%A8%ED%82%A4%EC%98%A4%EC%8A%A4%ED%81%AC)%20%EB%AA%A8%EB%8D%B8%20%EC%84%A4%EA%B3%84%20%EB%B0%8F%20%EC%B5%9C%EC%A0%81%ED%99%94%20%EB%AC%B8%EC%84%9C.hwp) |
| 4 | API 및 인터페이스 정의서 | [`docs/[8]1팀(온키오스크) API 및 인터페이스 정의서.hwp`](./docs/%5B8%5D1%ED%8C%80(%EC%98%A8%ED%82%A4%EC%98%A4%EC%8A%A4%ED%81%AC)%20API%20%EB%B0%8F%20%EC%9D%B8%ED%84%B0%ED%8E%98%EC%9D%B4%EC%8A%A4%20%EC%A0%95%EC%9D%98%EC%84%9C.hwp) |
| 5 | 테스트 계획서 및 결과 보고서 | [`docs/[8]1팀(온키오스크) 테스트 계획서 및 결과 보고서.hwp`](./docs/%5B8%5D1%ED%8C%80(%EC%98%A8%ED%82%A4%EC%98%A4%EC%8A%A4%ED%81%AC)%20%ED%85%8C%EC%8A%A4%ED%8A%B8%20%EA%B3%84%ED%9A%8D%EC%84%9C%20%EB%B0%8F%20%EA%B2%B0%EA%B3%BC%20%EB%B3%B4%EA%B3%A0%EC%84%9C.hwp) |
| 6 | 배포 및 통합 가이드 | [`docs/[8]1팀(온키오스크) 배포 및 통합 가이드.hwp`](./docs/%5B8%5D1%ED%8C%80(%EC%98%A8%ED%82%A4%EC%98%A4%EC%8A%A4%ED%81%AC)%20%EB%B0%B0%ED%8F%AC%20%EB%B0%8F%20%ED%86%B5%ED%95%A9%20%EA%B0%80%EC%9D%B4%EB%93%9C.hwp) |

---

## 5. 백엔드 아키텍처 및 주요 API

### 주요 REST API (5종)

| Endpoint | Method | 역할 |
| :--- | :---: | :--- |
| `/api/stt` | `POST` | `sherpa-onnx` (`Silero VAD + SenseVoice`) 로컬 음성 인식 및 25종 카페 메뉴 오인식 보정 |
| `/api/action` | `POST` | `RKLLM 1.3.0 W8A8` 19종 Action JSON 추론 + 서버 정책 가드레일(`policy.py`) 검증 |
| `/api/tts` | `POST` | 983문구 WAV 디스크 캐시 우선 응답 / 미캐시 시 `edge-tts`(온라인) 또는 `VITS`(오프라인) 합성 |
| `/api/orders` | `POST / GET` | `SQLite WAL` + `BEGIN IMMEDIATE` 트랜잭션 기반 가격 재계산 및 원자적 주문번호 발급 |
| `/api/stamps` | `POST / GET` | `HMAC-SHA256` + 뒤 4자리 기반 포인트·스탬프 조회/적립 |

### 디렉토리 구조

```text
onkiosk-backend/
├── docs/                  # 개발문서 6종 (.hwp)
├── server/
│   ├── main.py            # FastAPI 앱 진입점 및 CORS/라우터 등록
│   ├── app/               # 핵심 라우터, 정책 가드레일(policy.py), 추론/스토리지 모듈
│   ├── data/              # 단일 출처 메뉴·정책 데이터 (메뉴 25종, 품절 2종)
│   ├── prompts/           # Action 스키마 시스템 프롬프트
│   ├── tests/             # 백엔드 단위·통합 테스트 (pytest)
│   ├── requirements.txt
│   └── requirements-dev.txt
├── tools/
│   ├── download_models.py # STT/TTS 모델 다운로드 유틸리티
│   ├── build_tts_cache.py # 983문구 사전 TTS WAV 캐시 빌더
│   └── stt_mic_eval.py    # 실마이크/합성음성 STT 인식 평가 도구
├── speech_engine.py       # 온디바이스 STT·TTS 엔진 및 버퍼 zeroing 처리
├── database.py            # SQLite WAL 스키마 및 주문/스탬프 트랜잭션 관리
├── test_part3.py          # 음성 파이프라인 검증 테스트
└── requirements-part3.txt
```

### 실행 및 테스트

```bash
# 1) 가상환경 생성 및 의존성 설치
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r server/requirements.txt -r server/requirements-dev.txt
pip install -r requirements-part3.txt

# 2) 백엔드 서버 실행 (기본 포트 8000)
cd server
uvicorn main:app --host 0.0.0.0 --port 8000

# 3) 자동화 테스트 실행
pytest
```

> **참고**: 대용량 NPU/음성 모델 바이너리(`*.rkllm`, `*.onnx`), 런타임 DB(`*.db`), 비밀키(`.onkiosk_stamp_key`) 및 임시 오디오(`*.wav`)는 보안 및 용량 정책에 따라 `.gitignore`로 제외되어 있습니다.
