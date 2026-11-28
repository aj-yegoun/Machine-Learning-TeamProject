# KOLD & KOCOH Data Preprocessing

## 1. Overview

댓글 문맥과 플랫폼 출처가 한국어 악성 댓글 분류 성능에 미치는 영향을 비교하기 위해 KOLD와 KOCOH를 전처리했다. 두 데이터셋은 각각 분할했으며, 같은 데이터셋을 사용하는 모든 모델 실험은 동일한 학습·검증·테스트 파일을 사용한다.

## 2. Dataset

| 데이터셋 | 원본 | 전처리 후 | 분류 대상 | 플랫폼 |
|---|---:|---:|---|---|
| KOLD | 40,429 | 40,429 | 공격적 표현 | 네이버 뉴스, 유튜브 |
| KOCOH | 3,000 | 2,998 | 문맥 의존적 혐오표현 | 디시인사이드, 에펨코리아 |

원본 배포처는 [KOLD](https://huggingface.co/datasets/nayohan/KOLD)와 [KOCOH](https://huggingface.co/datasets/E-Park/KOCOH)다.

## 3. Data Schema

| 학습용 CSV 컬럼 | KOLD 원본 | KOCOH 원본 | 의미 |
|---|---|---|---|
| `id` | guid | Index | 데이터셋 내 행 식별자 |
| `comment` | comment | Comment | 분류 대상 댓글 |
| `context` | title | Context | 기사·영상 제목(KOLD) 또는 게시글 문맥(KOCOH) |
| `platform` | source | Source | 원본 댓글의 출처 플랫폼 |
| `label` | OFF | Hate speech | 1은 해당 분류 대상에 해당, 0은 해당하지 않음 |

## 4. Preprocessing

- 텍스트에 Unicode NFC 정규화를 적용하고 연속 공백과 양끝 공백을 정리했다. 욕설, 특수문자, 이모지, 초성, 반복 문자는 보존했다.
- 댓글 또는 라벨이 비어 있는 행을 제외 대상으로 정했다. 빈 문맥은 공란으로 유지하며, 실제 두 데이터셋에서 빈 문맥은 0건이었다.
- KOCOH Type 2의 플랫폼 결측 764건 중 763건은 같은 Set의 실제 사례에서 플랫폼이 하나로 확인되어 해당 값을 상속했다. 출처를 확인할 수 없는 1건은 제외했다. 상속값은 원본 댓글이 작성된 플랫폼을 뜻한다.
- 댓글·문맥·플랫폼이 동일한데 라벨이 다른 사례는 0건이었다. 동일 입력·동일 라벨 중복을 검사할 때 KOCOH는 Set과 Type까지 비교하여 중복 1건을 제외했다.
- 같은 Set·댓글에서 Type 1과 Type 2의 문맥이 달라지는 고유 쌍은 전처리 전후 모두 763쌍이었다.

## 5. Data Split

Union-Find로 관련 행을 연결한 뒤 그룹 단위로 분할했다. 두 데이터셋 모두 정규화된 동일 댓글을 묶었다. KOLD는 게시글 ID 대신 동일 플랫폼·제목을 사용했고, KOCOH는 동일 Set 또는 게시글 링크를 추가 연결 기준으로 사용했다. 난수 시드는 42, 목표 비율은 80/10/10이다.

| 데이터셋 | Train | Validation | Test | 그룹 수 | 최대 그룹 |
|---|---:|---:|---:|---:|---:|
| KOLD | 32,324 | 4,049 | 4,056 | 3,490 | 2,376건 (5.88%) |
| KOCOH | 2,438 | 253 | 307 | 59 | 1,043건 (34.79%) |

분할별 플랫폼·라벨 건수는 아래와 같다. 각 칸은 **라벨 0 / 라벨 1** 순서다.

| 데이터셋 · 플랫폼 | Train | Validation | Test |
|---|---:|---:|---:|
| KOLD · 네이버 뉴스 | 6,526 / 11,227 | 702 / 1,382 | 813 / 1,378 |
| KOLD · 유튜브 | 9,576 / 4,995 | 1,350 / 615 | 1,152 / 713 |
| KOCOH · 디시인사이드 | 1,222 / 433 | 81 / 55 | 149 / 41 |
| KOCOH · 에펨코리아 | 597 / 186 | 94 / 23 | 91 / 26 |

## 6. Data Access

**Google Drive 공유 링크** — [공유 링크 삽입]

| Drive 내 경로 | 내용 |
|---|---|
| `ML_Project/01_raw/` | 원본 전체 컬럼을 담은 Parquet |
| `ML_Project/02_processed/` | 그룹 및 분할 정보가 포함된 전처리 전체본 |
| `ML_Project/03_split/KOLD/` | KOLD 학습·검증·테스트 CSV |
| `ML_Project/03_split/KOCOH/` | KOCOH 학습·검증·테스트 CSV |
| `ML_Project/03_split/KOCOH_type13/` | 동일 분할에서 실제 문맥 사례(Type 1·3)만 추출한 보조 실험용 CSV |
| `ML_Project/04_analysis/` | 컬럼 정보, 전처리 건수, 분포, 문맥 변형 사례 |

## 7. Usage

1. 전처리를 재현하려면 Google Colab에서 `KOLD_KOCOH_Preprocessing.ipynb`를 열고 **런타임 → 모두 실행**을 선택한다. Drive 연결을 승인하면 내 드라이브의 `ML_Project`에 결과가 저장된다.
2. 모델 학습에는 `03_split/<데이터셋>/`의 `train.csv`, `validation.csv`, `test.csv`를 그대로 사용한다. 네 가지 입력 조건은 댓글 단독, 댓글+문맥, 댓글+플랫폼, 댓글+문맥+플랫폼이다.
3. TF-IDF와 플랫폼 인코더는 Train에서만 fit한다. Validation으로 하이퍼파라미터를 선택하고 Test에서 최종 성능을 평가한다.

## 8. Notes

- KOCOH는 그룹을 보존한 결과 실제 분할 비율이 81.32% / 8.44% / 10.24%다. 플랫폼별 성능을 해석할 때는 각 분할의 라벨별 표본 수도 함께 확인한다.
- 주요 평가지표는 두 클래스의 F1을 동일한 비중으로 평균하는 Macro-F1이다.
- `Optional_Experiment.ipynb`는 Type 1·3에서 댓글 단독과 댓글+플랫폼을 비교하는 기본 설정의 보조 실험이다.
