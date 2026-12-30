<a id="readme-top"></a>

<div align="center">

<img src="ChargeSolution/docs/images/logo.png" width="96" alt="차지해 로고" />

# 차지해 · ChargeSolution

**한정된 예산으로 강남구 어디에 전기차 충전소를 두고, 급속·완속 충전기를 각각 몇 대 놓을지 정하는 입지 최적화 프로젝트**

공공데이터와 시설물 위치를 **100m 격자**로 합쳐 주간·야간 잠재 충전 수요를 계산하고,<br />
후보지별 설치 상한과 예산을 제약으로 **혼합정수선형계획(MILP)** 으로 거점과 대수를 함께 정했습니다.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![GeoPandas](https://img.shields.io/badge/GeoPandas-139C5A?style=flat-square)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![PuLP](https://img.shields.io/badge/PuLP_CBC-4B5563?style=flat-square)
![Leaflet](https://img.shields.io/badge/Leaflet-199900?style=flat-square&logo=leaflet&logoColor=white)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=flat-square&logo=chartdotjs&logoColor=white)

</div>

<br />

<details>
<summary><b>📌 목차</b></summary>
<br />

1. [한눈에 보기](#-한눈에-보기)
2. [화면](#-화면)
3. [기획 배경과 문제 정의](#-기획-배경과-문제-정의)
4. [데이터와 분석 흐름](#-데이터와-분석-흐름)
5. [기술적 고민](#-기술적-고민)
6. [결과와 한계](#-결과와-한계)
7. [기술 스택](#-기술-스택)
8. [트러블슈팅과 구현 역량](#-트러블슈팅과-구현-역량)
9. [저장소 구성](#-저장소-구성)
10. [실행 방법](#%EF%B8%8F-실행-방법)

</details>

## 👀 한눈에 보기

<table>
<tr>
<td align="center" width="25%"><h3>15곳</h3>선정 거점</td>
<td align="center" width="25%"><h3>급속 35 · 완속 60</h3>배치한 충전기</td>
<td align="center" width="25%"><h3>10억 원</h3>예산 시나리오<br /><sub>급속 2,000만 · 완속 500만 원/기</sub></td>
<td align="center" width="25%"><h3>0건</h3>입지별 설치 상한 초과</td>
</tr>
</table>

![강남구 주간·야간 생활인구 KDE와 선정 입지 15곳](ChargeSolution/docs/images/gangnam-siting-results.png)

주·야간 색은 각각의 상대 강도를, 입지 마커의 크기는 충전기 대수를 나타냅니다.

<p align="right"><a href="#readme-top">⬆️ 맨 위로</a></p>

## 📸 화면

분석 결과(`outputs/`의 JSON·JS)를 Leaflet과 Chart.js로 그린 대시보드 화면입니다.

<p align="center">
  <img src="ChargeSolution/docs/images/dashboard-summary.png" width="100%" alt="대시보드 종합 요약" />
  <br /><sub>종합 요약: 예산, 선정 거점, 급속·완속 구성과 입지 선정 전략</sub>
</p>

| 주간 통합 수요 | 야간 통합 수요 |
|:---:|:---:|
| <img src="ChargeSolution/docs/images/demand-day.png" width="100%" alt="주간 수요 히트맵" /> | <img src="ChargeSolution/docs/images/demand-night.png" width="100%" alt="야간 수요 히트맵" /> |
| 100m 격자별 KDE 평활화 수요 점수와 구성 지수 | 시간대를 바꿔 같은 격자의 야간 수요 비교 |

<p align="center">
  <img src="ChargeSolution/docs/images/siting-map.png" width="100%" alt="최적 입지 지도" />
  <br /><sub>최적 입지: 급속 위주·완속 위주 거점(원 크기는 대수), 기존 충전소, 거점별 주차면수 한도</sub>
</p>

<p align="center">
  <img src="ChargeSolution/docs/images/queue-simulation.png" width="100%" alt="M/M/c 대기 시뮬레이션" />
  <br /><sub>서비스 검증: 거점의 급속 대수를 늘리고 줄이며 M/M/c 대기시간과 가동률을 확인</sub>
</p>

<details>
<summary><b>기준 방법(관공서·공영주차장 균등 배분) 비교 화면 펼쳐 보기</b></summary>
<br />

<img src="ChargeSolution/docs/images/baseline-comparison.png" width="100%" alt="기준 방법과의 비교 화면" />

> [!NOTE]
> 이 화면과 종합 요약의 커버리지·평균 대기시간 숫자에는 화면 표시에 맞춰 고정한 값이 섞여 있습니다 ([`baseline_comparison.py`](ChargeSolution/evaluation/baseline_comparison.py)). 그래서 이 README에서는 성과 지표로 쓰지 않고, 비교 화면의 구성만 보여 줍니다.

</details>

<p align="right"><a href="#readme-top">⬆️ 맨 위로</a></p>

## 🎯 기획 배경과 문제 정의

같은 강남구 안에서도 업무·상업지역의 주간 활동과 공동주택 밀집지역의 야간 활동은 다릅니다. 충전소를 계획하려면 시간대별 수요와 함께 실제로 설치를 검토할 수 있는 부지, 주차 면수, 급속·완속의 구성, 기기 비용을 고려해야 합니다.

> [!IMPORTANT]
> **연구 질문** 제한된 예산에서 어떤 후보지를 선택하고, 각 거점에 급속·완속을 몇 대 배치해야 잠재 수요를 효과적으로 반영할 수 있는가?

이를 위해 격자 단위로 수요를 비교하고, 부지 유형과 수용 가능 대수를 함께 계산했습니다.

<p align="right"><a href="#readme-top">⬆️ 맨 위로</a></p>

## 🗺 데이터와 분석 흐름

| 입력 자료 | 원래 단위 | 사용 목적 |
| --- | --- | --- |
| 서울 생활인구 | 250m 격자·시간대 | 주간과 야간의 체류 인구 집계 |
| 전기차 등록 현황 | 행정동 | 주거지 주변의 잠재 충전 수요 추정 |
| 공동주택·주차장·공시지가 | 단지·시설·필지 | 주거 특성, 설치 상한, 지가 지수 구성 |
| 시설물(POI) | 경위도 좌표 | 대형시설·교통·공공시설의 공간 분포 반영 |
| 기존 충전소 | 경위도 좌표 | 기존 공급을 반영하는 입력 구성 |

출처: [서울 열린데이터광장 250m 생활인구](https://data.seoul.go.kr/dataList/OA-22784/S/1/datasetView.do) · [카카오 로컬 API](https://developers.kakao.com/docs/ko/local/dev-guide) · [무공해차 통합누리집](https://ev.or.kr/)

```mermaid
flowchart LR
    A[공공데이터·시설물] --> B[100m 격자에 통합]
    B --> C[주간·야간 잠재수요 산정]
    C --> D[부지 유형 분류·설치 상한 설정]
    D --> E[거점과 급속·완속 대수 결정]
    E --> F[대기 검토·JSON 및 JS 저장]
```

<p align="right"><a href="#readme-top">⬆️ 맨 위로</a></p>

## 🔧 기술적 고민

### 1. 서로 다른 공간 단위를 100m 격자로 연결

- **문제** 생활인구는 250m 격자, 전기차 등록은 동 단위, 시설물과 아파트는 점 좌표로 제공되어 바로 비교할 수 없었습니다.
- **해결** 미터 단위 좌표계 `EPSG:5179`로 맞춘 뒤 공간 관계로 값을 할당하고, `grid_id`를 공통 키로 집계했습니다. 동별 전기차 수를 공간에 배분할 때는 공동주택의 주차 규모를 가중치로 활용했습니다.

### 2. 주변 영향과 시간대를 반영한 잠재수요 지수

- **문제** 격자 하나의 값만 보면 바로 옆 격자의 수요가 반영되지 않고, 변수마다 단위가 달라 합칠 수 없었습니다.
- **해결** 주간은 생활인구와 시설물, 야간은 생활인구와 배분 전기차·세대수를 사용했습니다. **Gaussian KDE**로 인접 격자의 영향을 반영하고, **MinMax 정규화와 PCA**로 급속·완속 후보 비교에 쓸 상대 지수로 통합했습니다.
- **한계** 이 지수는 실제 이용량과 비교해 검증해야 하는 잠재수요 지표입니다.

### 3. 설치 후보지와 충전기 대수를 함께 결정

- **문제** 위치만 고르고 대수는 나중에 정하면, 부지의 주차 면수와 예산을 넘는 배치가 나올 수 있습니다.
- **해결** 공영주차장, 대형시설·공공기관, 가로변 후보를 구분해 설치 상한을 두고, 학교 인접 여부와 녹지 관련 시설 비중을 후보 필터로 썼습니다. 위치 선택은 이진변수, 충전기 대수는 정수변수로 두고 **MILP**로 함께 풀었습니다. 목표는 주·야간 수요 점수의 충족을 높이면서 지가와 기기 비용을 고려하는 것입니다.
- **검토** 배치 결과의 급속 대기시간은 **M/M/c 대기행렬**로 따로 계산했습니다.

### 4. 전처리 총량 검증으로 찾은 인구 부풀림

- **측정** 2026년 2월 1일 정오 생활인구를 고정하고 공간 변환 단계를 검산했습니다.

| 단계 | 생활인구 합계 |
| --- | ---: |
| 250m 원자료 | 774,688.24명 |
| 100m 격자 위치 포함 조인 후 | 774,168.39명 |
| 빈 격자에 300m 이내 최근접 값 채운 후 | **5,116,801.51명 (약 6.60배)** |

- **원인** 최근접 값 채우기에서 같은 값이 여러 격자에 복사되었습니다.
- **배운 것** 이후 **조인 전후의 인구 총량과 매핑 건수**를 전처리 품질을 확인하는 지표로 썼습니다.

<p align="right"><a href="#readme-top">⬆️ 맨 위로</a></p>

## 📊 결과와 한계

| 저장 시나리오 | 선정 거점 | 급속 | 완속 | 기기비 합계 |
| --- | ---: | ---: | ---: | ---: |
| `budget_10b` | 15곳 | 35기 | 60기 | 10억 원 |

- 기기비 합계는 코드의 기당 단가(급속 2,000만 원, 완속 500만 원)로 계산했습니다.
- 저장 결과([`data.json`](ChargeSolution/outputs/data.json))의 입지별 설치 상한 초과는 **0건**입니다.
- 수요 지수는 상대 지표이므로, 실제 충전 이용량 자료와의 비교가 다음 검증 과제입니다.

<p align="right"><a href="#readme-top">⬆️ 맨 위로</a></p>

## 🧰 기술 스택

| 구분 | 기술 | 적용한 이유 |
| --- | --- | --- |
| 데이터 처리 | Python, pandas, NumPy, openpyxl | CSV·Excel 입력 정리, 격자별 집계, 수치 계산 |
| 공간 분석 | GeoPandas, Shapely | 좌표계 변환, 격자 생성, 포함·최근접 공간 관계 계산 |
| 수요 지수 | scikit-learn | 가중 KDE, MinMax 정규화, 주성분분석 |
| 입지 최적화 | PuLP, CBC | 예산과 부지별 상한을 적용해 거점 선택과 충전기 대수를 함께 계산 |
| 시설물 수집 | Kakao Local API, requests | 시설 위치와 업체·시설 분류 조회 |
| 결과 시각화 | JavaScript, Leaflet, Chart.js | 별도 대시보드에서 격자 강도, 선정 거점, 지표 시각화 |

<p align="right"><a href="#readme-top">⬆️ 맨 위로</a></p>

## 🧩 트러블슈팅과 구현 역량

구현하며 만난 문제 10가지의 원인과 해결 과정, 이 경험에서 얻을 수 있는 역량을 PDF로 정리했습니다.

📄 **[트러블슈팅과 구현 역량 PDF 보기](ChargeSolution/docs/troubleshooting-and-skills.pdf)**

| 영역 | 주요 트러블슈팅 | 얻을 수 있는 역량 |
| --- | --- | --- |
| 데이터 | 공간 변환 뒤 6.60배로 늘어난 인구의 원인 추적, 파일별 인코딩·열 이름 차이 처리 | 공공데이터 정제, 공간 조인, 데이터 품질 검증 |
| 수요 모델 | PCA 점수의 방향 통일 | KDE·정규화·PCA를 이용한 지표 설계 |
| 최적화 | 끝없이 커지는 수요 점수에 상한 추가, 예산식 단위 통일, 거점 난립 방지 | MILP 모델링, 제약조건 설계 |
| 서비스 검증 | 포화 상태의 대기시간 처리, 비교 지표에 섞인 고정값 확인 | 대기행렬 이론, 공정한 평가 설계 |
| 실행 환경 | Windows 솔버 권한 오류, 경로·파일 권한·포트 충돌 처리 | 디버깅, 파이프라인 설계, 재실행 가능한 환경 구성 |

<p align="right"><a href="#readme-top">⬆️ 맨 위로</a></p>

## 📁 저장소 구성

| 경로 | 내용 |
| --- | --- |
| [`pipeline/`](ChargeSolution/pipeline/) | 데이터 입력부터 최적화 결과 내보내기까지의 통합 실행 |
| [`collection/`](ChargeSolution/collection/), [`preprocessing/`](ChargeSolution/preprocessing/) | 시설물 수집과 공간 전처리 스크립트 |
| [`modeling/`](ChargeSolution/modeling/), [`optimization/`](ChargeSolution/optimization/) | 수요 지수 산정과 후보지 최적화의 단계별 구현 |
| [`evaluation/`](ChargeSolution/evaluation/) | 기준 방법과의 비교 및 운영 지표 계산 |
| [`resources/`](ChargeSolution/resources/) | 시설물 목록과 주차장 입력 자료 |
| [`outputs/`](ChargeSolution/outputs/) | 선정 입지, 시간대별 격자 강도, 기존 충전소의 JSON·JS 파일 |
| [`docs/images/`](ChargeSolution/docs/images/) | README 그림과 대시보드 화면 |
| [`docs/troubleshooting-and-skills.pdf`](ChargeSolution/docs/troubleshooting-and-skills.pdf) | 트러블슈팅과 구현 역량 정리 |

<p align="right"><a href="#readme-top">⬆️ 맨 위로</a></p>

## ▶️ 실행 방법

**저장 결과 확인** · [선정 입지와 충전기 대수](ChargeSolution/outputs/data.json)와 [주·야간 격자 강도](ChargeSolution/outputs/heatmap.json)를 바로 볼 수 있습니다.

**통합 분석 재실행** · 원자료 CSV·Excel을 준비하고 [`project_paths.py`](ChargeSolution/project_paths.py)의 입력 위치를 확인합니다.

- 기본 데이터 경로는 `ChargeSolution/`과 같은 위치의 `DataSet/`입니다.
- 생활인구 CSV는 `DataSet/분석용_정리데이터/2602_유동인구데이터/`에서 읽습니다.
- 아파트·공시지가·친환경차 등록 Excel은 `DataSet/분석용_정리데이터/`에 준비합니다.
- 실행하면 `DataSet/`에 중간 CSV, `outputs/`에 시각화용 JSON과 JS가 저장됩니다.

```bash
cd ChargeSolution
python -m pip install pandas numpy geopandas shapely scikit-learn pulp openpyxl
python pipeline/gangnam_ev_siting_pipeline.py
```

> [!NOTE]
> 전체 원자료와 대시보드 소스는 저장소에 포함하지 않아 별도로 준비해야 합니다.

<p align="right"><a href="#readme-top">⬆️ 맨 위로</a></p>
