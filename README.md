# Smart Road Risk System

---
# 프로젝트 소개

AI 기반 스마트 버스 환경 위험도 예측 및 관제 시스템

STM32 센서 데이터와 공공데이터를 활용하여 차량 환경의 위험도를 예측하고 실시간으로 모니터링하는 시스템

---

# 개발 환경

* Python
* Flask
* pandas
* numpy
* scikit-learn
* SQLite
* JavaScript
* socket.io
* axios
* HTML5
* CSS3
* STM32
* ESP32
* Git
* Github

---

# 담당 역할

DATA / AI 파트 담당

* 공공데이터 수집 및 전처리
* AI 학습 데이터셋 구축
* preprocess.py 개발
* train_model.py 개발
* Flask ML 서버 구현
* DFD, ERD, 시스템 구성도 작성
---

# 시스템 구성

STM32 → ESP32 → MQTT → Node.js → Flask AI → Dashboard

---

# 주요 기능
실시간 센서 데이터 수집
위험도 예측
경고 알림
대시보드 시각화

---

# 트러블슈팅
## 1. 데이터셋 클래스 불균형 문제
SAFE 데이터 비율이 지나치게 높아 모델이 특정 클래스만 예측하는 현상 발생

→ 데이터 재가공 및 가중치 조정

## 2. 센서 데이터와 AI 입력 포맷 불일치
STM32 데이터 형식과 ML 서버 입력 형식이 달라 예측 오류 발생

→ 전처리 로직 추가

## 3. 모델 설정
처음에 DecisionTree로 했다가 'korea_fatality_weight'가 68% 나 되는 과적합이 발생

→ 여러 분류 모델을 비교 평가한 결과 RandomForest가 변수 중요도가 특정 피처에 과도하게 집중되지 않고 안정적인 성능을 보여 최종 모델로 선정.

## 4. DB 컬럼 추가
공공데이터 기반 Weather 정보만으로는 실시간 환경 반영에 한계가 있었음

→ 기상청 API를 연동하여 실시간 날씨 정보를 수집

→ DB 스키마 및 Dashboard 연동 구조 수정

---

# 프로젝트 산출물
- DFD
- ERD
- 시스템 구성도
- 시퀀스 다이어그램
- 컴포넌트 다이어그램

---

# 프로젝트 결과

- STM32 센서 데이터와 공공데이터를 활용한 위험도 예측 시스템 구현
- Flask 기반 AI 예측 서버 구축
- 실시간 Dashboard 모니터링 환경 구축
- RandomForest 기반 위험도 분류 모델 적용
