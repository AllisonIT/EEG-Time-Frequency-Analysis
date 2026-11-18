# 🧠 EEG Time-Frequency Analysis — 뇌파 신호 분류 연구

**STFT 기반 시간-주파수 변환과 CNN 구조를 활용한 제한된 데이터 환경에서의 EEG 신호 분류 시스템 연구**

본 연구는 데이터 확보가 어려운 환경에서 EEG(Electroencephalography, 뇌전도) 신호의 특징을 효과적으로 표현하고, 딥러닝 기반 분류 모델의 학습 안정성을 높이기 위한 시간-주파수 표현 기반 EEG 분류 구조를 제안합니다.

1차원 EEG 신호를 STFT(Short-Time Fourier Transform)로 변환하여 2차원 스펙트로그램(Spectrogram) 이미지로 표현하고, 이를 CNN(Convolutional Neural Network) 기반 분류 구조에 활용하는 방안을 연구했습니다.

특히 제한된 EEG 데이터 환경에서 발생할 수 있는 과적합 문제를 고려하여 신호 전처리, 시간-주파수 특성 추출, 전이 학습 및 정규화 전략을 결합한 시스템 구조를 설계했습니다.

---

## 📌 연구 개요

| 구분 | 내용 |
|---|---|
| 연구명 | 제한된 데이터 환경에서의 EEG 시간-주파수 표현 기반 분석 |
| 영문명 | Analysis of EEG Time-Frequency Representation in Limited Data Environments |
| 연구 분야 | EEG Signal Processing · Deep Learning · Biomedical AI |
| 연구 형태 | 졸업논문 및 학술 연구 |
| 발표 연도 | 2026 |
| 발표 자료 | Conference on Knowledge Information Technology and Systems Proceedings |
| 제1저자 | 임호현 |
| 공동저자 | 허용도 |
| 소속 | 건양대학교 의료IT공학과 |

---

## 🎯 연구 배경 및 목적

EEG 신호는 인간의 뇌 활동을 비침습적으로 측정할 수 있는 생체 신호로, 뇌-컴퓨터 인터페이스(BCI), 집중도 분석, 감정 인식 및 의료 AI 분야에서 활용됩니다.

그러나 EEG 데이터는 다음과 같은 특성으로 인해 딥러닝 기반 분석에 어려움이 존재합니다.

- EEG 데이터 수집에 시간과 비용이 소요됨
- 피험자별 신호 차이가 커 일반화가 어려움
- 움직임이나 주변 환경에 의해 잡음이 발생하기 쉬움
- 제한된 데이터 환경에서 딥러닝 모델의 과적합 위험이 높음
- 시간에 따라 변화하는 신호 특성을 분석하기 위한 적절한 특징 표현이 필요함

이러한 문제를 고려하여 **STFT 기반 시간-주파수 표현과 CNN 분류 구조를 결합한 EEG 분석 시스템**을 제안했습니다.

---

## 📌 주요 연구 내용

### 1. EEG 신호 전처리 구조

EEG 측정 과정에서 발생할 수 있는 잡음을 줄이고, 시간-주파수 변환에 적합한 입력 신호를 구성하기 위한 전처리 구조를 설계했습니다.

- 60Hz 전력선 잡음을 고려한 Notch Filter
- 유효 뇌파 성분 추출을 위한 Band-pass Filter
- EEG 신호 정규화
- 잡음으로 인한 특징 왜곡 및 과적합 위험 고려

### 2. STFT 기반 시간-주파수 변환

STFT를 활용하여 EEG 신호의 시간 정보와 주파수 정보를 함께 표현하는 방법을 연구했습니다.

- 1차원 EEG 신호를 짧은 시간 구간으로 분할
- 각 구간에 Fourier Transform 적용
- 시간에 따른 주파수 성분 변화 분석
- 시간-주파수 정보를 2차원 스펙트로그램으로 표현

### 3. CNN 기반 EEG 분류 구조

STFT를 통해 생성된 스펙트로그램 이미지를 CNN 분류 모델의 입력으로 활용하는 구조를 제안했습니다.

- Convolution Layer 기반 특징 추출
- Pooling Layer 기반 특징 요약
- Fully Connected Layer를 통한 분류 구조
- 시간-주파수 패턴을 활용한 EEG 특징 학습

### 4. 제한된 데이터 환경의 과적합 방지 전략

소규모 데이터셋에서 발생할 수 있는 과적합을 완화하기 위한 전략을 검토했습니다.

- 사전 학습된 CNN을 활용한 Transfer Learning
- 일부 레이어의 가중치 고정(Freezing)
- 상위 레이어 및 분류기 미세 조정(Fine-tuning)
- Dropout 기반 정규화
- 신호 특성을 고려한 Gaussian Noise 데이터 증강

위 항목은 논문에서 제안한 시스템 구성 및 학습 전략이며, 모든 기법의 실제 성능이 실험적으로 검증되었다는 의미는 아닙니다.

---

## ⚙️ 제안 시스템 구조

```text
Raw EEG Signal
       │
       ▼
EEG Preprocessing
       │
       ├── Notch Filter
       ├── Band-pass Filter
       └── Normalization
       │
       ▼
STFT Transformation
       │
       ▼
Time-Frequency Spectrogram
       │
       ▼
CNN Classification Structure
       │
       ├── Convolution Layer
       ├── Pooling Layer
       └── Fully Connected Layer
       │
       ▼
EEG Classification Output
```

---

## 🧠 핵심 연구 기술

| 구분 | 기술 및 개념 |
|---|---|
| Biomedical Signal | EEG |
| Signal Processing | STFT, Fourier Transform |
| Time-Frequency Analysis | Spectrogram |
| Deep Learning | CNN |
| Learning Strategy | Transfer Learning, Fine-tuning |
| Regularization | Dropout, Data Augmentation |
| Preprocessing | Notch Filter, Band-pass Filter, Normalization |

※ 위 내용은 연구에서 제안하거나 검토한 기술을 정리한 것으로, 구현된 소프트웨어 패키지 목록을 의미하지 않습니다.

---

## 👩‍💻 연구 수행 내용

### 1. 연구 주제 및 문제 분석

- EEG 기반 딥러닝 분류 연구 동향 조사
- 소규모 EEG 데이터셋의 한계 분석
- 신호 잡음 및 과적합 문제 검토
- 시간-주파수 표현 기반 분석의 필요성 정리

### 2. EEG 시간-주파수 분석 구조 설계

- STFT 기반 EEG 신호 변환 과정 연구
- 스펙트로그램을 활용한 CNN 입력 구조 설계
- EEG 전처리 및 분류 시스템 흐름 구성

### 3. 딥러닝 학습 전략 연구

- 제한된 데이터 환경의 과적합 방지 방안 검토
- 전이 학습과 Fine-tuning 전략 정리
- Dropout 및 데이터 증강을 활용한 학습 안정화 방안 연구

### 4. 학술 논문 작성

- 관련 연구 조사 및 문헌 분석
- EEG 분류 시스템 구조 정리
- 연구 방법론과 기대 효과 기술
- 학술대회 프로시딩 논문 작성

---

## 📈 연구 결과 및 의의

본 연구에서는 제한된 데이터 환경에서 EEG 신호의 특징 표현을 개선하기 위한 **STFT-CNN 기반 통합 분류 구조**를 제안했습니다.

주요 연구 의의는 다음과 같습니다.

- EEG의 시간·주파수 정보를 함께 활용하는 특징 표현 구조 정리
- 1차원 EEG 신호와 2차원 CNN 입력 구조의 연결 방안 제시
- 제한된 데이터 환경에서의 과적합 방지 전략 검토
- 생체 신호 분류 시스템으로 확장할 수 있는 연구 기반 마련

본 논문은 시스템 구조 제안 및 방법론 검토에 중점을 두고 있으며, 실제 EEG 데이터셋에 대한 정량적 성능 평가 결과는 포함하지 않습니다.

---

## 📂 프로젝트 구조

```text
EEG-Time-Frequency-Analysis/
│
├── README.md
│
└── paper/
    └── EEG_Time_Frequency_Analysis.pdf
```

소스코드가 아닌 학술 연구 논문 중심의 저장소입니다.

---

## 🚀 향후 연구 계획

- 실제 EEG 데이터셋을 활용한 성능 검증
- STFT와 CWT 기반 시간-주파수 표현 비교
- Wigner-Ville Distribution 등 다른 변환 기법 분석
- 다양한 CNN 구조에 따른 분류 성능 비교
- 제한된 데이터 환경에서의 일반화 성능 평가
- 정확도, Precision, Recall, F1-score 기반 성능 검증

---

## 📎 참고 사항

본 저장소는 졸업논문을 기반으로 정리한 학술 연구 포트폴리오입니다.

실제 학습 코드 및 검증 데이터는 포함하지 않았으며, 논문에 기술된 시스템 구조와 연구 방법론을 중심으로 정리했습니다.

**EEG Time-Frequency Analysis — 제한된 데이터 환경에서의 EEG 신호 분류 구조 연구**
