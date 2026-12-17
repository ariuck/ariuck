<div align="center">

# Vision AI Service Developer

**데이터 수집·QA → 모델 학습·평가 → API 서빙 → 비동기 처리·모니터링**<br/>
비전 AI 모델을 실제로 동작하는 웹 서비스로 만드는 과정을 처음부터 끝까지 직접 구현합니다.

<br/>

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![YOLO](https://img.shields.io/badge/Ultralytics_YOLO-111F68?style=flat-square&logo=yolo&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
<br/>
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Django](https://img.shields.io/badge/Django_·_DRF-092E20?style=flat-square&logo=django&logoColor=white)
![Celery](https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker_Compose-2496ED?style=flat-square&logo=docker&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)

</div>

---

## Featured Projects

<table>
<tr>
<td width="33%" valign="top">

### [조각김치 이물검출 AI 서빙 시스템](https://github.com/ariuck/group_3)
`팀 프로젝트` `End-to-End`

제조 라인 배추 이미지의 이물을 **YOLO11**로 검출하고, OK / NG / UNKNOWN 판정 → 교대별 품질 대시보드 → 인수인계 보고서까지 이어지는 운영형 AI 서비스

- Django·DRF + JWT, Celery·Redis 비동기 검사
- PostgreSQL 운영 DB 11테이블 · API 28개
- Lakehouse(Bronze→Silver→Gold) Data Mart
- Prometheus·Grafana 모니터링 + Discord 알림
- Docker Compose 7컨테이너 · 테스트 136+

</td>
<td width="33%" valign="top">

### [무인 상점 이상행동 분석 서비스](https://github.com/ariuck/vision_action_platform)
`Pose` `Action Recognition` `Full-stack`

팀이 직접 촬영한 **17개 이상행동** 영상으로 동작 인식 모델을 만들고, 영상 업로드·IP Webcam 녹화 → 사람별 동작 예측 웹 서비스로 배포

- 처음 보는 사람 기준 정확도 **0.557 → 0.881**
- YOLO11-pose + ByteTrack → 1,575 Feature → ExtraTrees
- 카메라 1개를 Redis로 공유해 미리보기·녹화 동시 처리
- Django·DRF · Celery · FastAPI · PostgreSQL 5컨테이너
- 자동 테스트 26개, 문제 해결 기록 27건

</td>
<td width="33%" valign="top">

### [Synthetic Image Generation](https://github.com/ariuck/synthetic-image-generation)
`Generative AI` `Data-centric`

클래스당 약 400장의 소량 데이터로 **합성 학습 데이터를 만들고, 학습에 써도 되는지 검증**하는 파이프라인

- Augmentation · VAE · DCGAN · WGAN-GP · SD-Turbo 비교
- Cut-Paste로 Detection 이미지 + YOLO Label 자동 생성
- 메타데이터 · 자동 QA · Leakage 검사 · Human QA
- "자동 검사 120/120 PASS ≠ 쓸 수 있는 데이터" 를 실험으로 확인

</td>
</tr>
</table>

---

## All Projects

### AI 서비스 · 백엔드

| 프로젝트 | 내용 | 핵심 결과 | 기술 |
|---|---|---|---|
| [**group_3**](https://github.com/ariuck/group_3) | 조각김치 이물검출 AI 서빙 · 품질 분석 시스템 (팀) | YOLO11 이물검출 → 판정 → Data Mart → 대시보드, 모니터링·알림까지 운영 구성 | YOLO11, Django·DRF, JWT, Celery, Redis, PostgreSQL, FastAPI, Prometheus, Grafana |
| [**vision_action_platform**](https://github.com/ariuck/vision_action_platform) | 무인 상점 이상행동 분석 웹 서비스 | 17개 동작, LOSO 정확도 0.881, 사람별 결과 · 관리자 대시보드 | YOLO11-pose, ExtraTrees, Django·DRF, Celery, FastAPI, Docker |
| [**fastapi_resnet18**](https://github.com/ariuck/fastapi_resnet18) | 콩잎 질병 분류 API (동기·비동기 서빙) | Test 정확도 0.719 → **0.984**, 캐시 HIT로 응답 92.5% 단축 | PyTorch, ResNet18, FastAPI, Celery, Redis, PostgreSQL |
| [**drf-fastapi-ai-review-platform**](https://github.com/ariuck/drf-fastapi-ai-review-platform) | 상품 리뷰 REST API + AI 분석 서버 분리 설계 | 5개 앱 · nested serializer · N+1 방지, 테스트 24개 | Django REST Framework, FastAPI |
| [**fastapi_sentiment**](https://github.com/ariuck/fastapi_sentiment) | 다국어 감정분석 서비스 (CRUD + 비동기 분석) | Redis 캐시 MISS 1.2s → HIT 0.0004s, revision으로 오래된 작업 무시 | Hugging Face, FastAPI, SQLAlchemy, Celery, Redis, PostgreSQL |

### 컴퓨터 비전 · 데이터

| 프로젝트 | 내용 | 핵심 결과 | 기술 |
|---|---|---|---|
| [**subject10_pose_action**](https://github.com/ariuck/subject10_pose_action) | Pose 기반 동작 인식 데이터 파이프라인 · 모델 실험 | 70,159 Frame Pose QA(성공 99.7%), Feature 설계로 오답 13 → 9, 실시간 · 다중 인물 Tracking | YOLO11-pose, ByteTrack, scikit-learn, OpenCV |
| [**synthetic-image-generation**](https://github.com/ariuck/synthetic-image-generation) | 소량 데이터용 합성 이미지 생성 · 검증 | 5가지 생성 방식 비교, Cut-Paste YOLO Label 자동 생성 · Human QA | PyTorch, diffusers, OpenCV |
| [**subject9_machinevision**](https://github.com/ariuck/subject9_machinevision) | OpenCV 규칙 기반 외관 검사 (ROI → 전처리 → 판정) | SIFT+Homography 로고 정합, OCR 6/6, 이상탐지 Acc 0.928, Few-shot 0.90 | OpenCV, Tesseract, ResNet18 Feature |
| [**vicon_fastapi**](https://github.com/ariuck/vicon_fastapi) | VICON 모션캡처 GLB 뷰어 · 3D 관절 JSON 추출 | 17개 동작 GLB 재생, 30fps Bone 월드 좌표 추출 | Three.js, FastAPI, Unreal Engine |

---

## How the Projects Connect

각 프로젝트는 따로 끝나지 않고, 앞 프로젝트에서 만든 데이터·코드·경험이 다음 프로젝트로 이어집니다.

```mermaid
flowchart TB
    subgraph V["Vision"]
        direction LR
        mv["규칙 기반 머신비전<br/>subject9_machinevision"]
        pose["Pose 동작 인식 실험<br/>subject10_pose_action"]
        vicon["모션캡처 3D 관절<br/>vicon_fastapi"]
        syn["합성 데이터 생성·검증<br/>synthetic-image-generation"]
    end

    subgraph S["Serving"]
        direction LR
        senti["감정분석 서비스<br/>fastapi_sentiment"]
        resnet["이미지 분류 API<br/>fastapi_resnet18"]
        review["DRF + AI 서버 분리<br/>drf-fastapi-ai-review-platform"]
    end

    subgraph P["Product"]
        direction LR
        action["이상행동 분석 서비스<br/>vision_action_platform"]
        kimchi["이물검출 AI 서빙 시스템<br/>group_3"]
    end

    mv -- "OpenCV 잎 마스크 전처리" --> resnet
    senti -- "Redis 캐시 · Celery 비동기 패턴" --> resnet
    resnet -- "AI 추론 서버 분리" --> review
    review -- "DRF ↔ FastAPI 역할 분리" --> action
    pose -- "학습 데이터 · Feature 코드" --> action
    vicon -. "동작을 3D 관절로 관찰" .-> pose
    action -- "서빙 구조 확장<br/>JWT · Lakehouse · 모니터링" --> kimchi
```

---

## How I Work

| 원칙 | 프로젝트에서 실제로 한 일 |
|---|---|
| **평가를 공정하게** | 사람 단위 Split · 5명 교차 평가(LOSO)로 "처음 보는 사람" 성능만 보고, 합성 이미지는 원본 hash로 Leakage 자동 검사 |
| **숫자 하나를 믿지 않기** | Test 사람이 바뀌자 0.76 → 0.65로 흔들리는 것을 확인하고 교차 평가 + 시드 3번 평균으로 판단 기준을 변경 |
| **자동 검사 뒤에 사람 검수** | YOLO Label 자동 검사 120/120 PASS였지만 Human QA 승인은 20장 중 1장 — 장면 맥락 조건을 생성 단계로 옮김 |
| **실패도 기록** | 효과가 없던 시도까지 남긴 개발 기록 27건, 원인 → 확인한 곳 → 바꾼 것 → 결과 형식 |
| **학습-서비스 일치** | 학습과 서빙이 같은 Feature 코드를 쓰도록 분리하고 parity 검사 도구로 확인 |
| **측정으로 설명** | 동기/비동기 · 캐시 MISS/HIT 응답 시간을 직접 측정해 구조 선택의 근거로 사용 |

---

## Tech Stack

| 영역 | 기술 |
|---|---|
| **Vision · ML** | Ultralytics YOLO11 (Detect · Pose) · ByteTrack · OpenCV · PyTorch · torchvision · scikit-learn (Random Forest · ExtraTrees) · Hugging Face Transformers · diffusers (SD-Turbo) · Tesseract OCR |
| **Backend** | Django · Django REST Framework · Simple JWT · FastAPI · SQLAlchemy · Celery · Redis |
| **Data** | PostgreSQL · Pandas · PyArrow (Parquet Lakehouse) · NumPy |
| **Infra · Ops** | Docker Compose · Prometheus · Grafana · WSL2 Ubuntu · uv |
| **Frontend · 3D** | Django Templates · Vanilla JS · Chart.js · Three.js |
