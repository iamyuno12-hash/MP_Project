# 찰칵가계부 (SnapLedger)

영수증을 찍으면 **상호명·결제일시·금액·카테고리가 자동으로 기록**되는 안드로이드 가계부 앱
모바일프로그래밍 팀 프로젝트 · 김윤호, 정일현

| 문서 | 위치 |
|---|---|
| 중간 점검 보고서 | [docs/midterm/README.md](docs/midterm/README.md) |
| 기능별 주요 코드 정리 (중간 점검 기준) | [SnapLedger_mid/key_code/README.md](SnapLedger_mid/key_code/README.md) |

---

## 프로젝트 개요

| 항목 | 내용 |
|---|---|
| 주제 | 영수증 촬영으로 지출을 자동 기록하는 안드로이드 가계부 |
| 과목 | 모바일프로그래밍 |
| 팀원 | 김윤호 (프론트엔드), 정일현 (백엔드·DB) |
| 개발 기간 | 2026.10 ~ 2026.12 |
| 지원 환경 | Android 8.0 (API 26) 이상, 문서 스캐너는 Google Play 서비스 필요 |

지출할 때마다 금액·가게·날짜·카테고리를 직접 입력하는 가계부는 기록이 밀리기 쉽다.
영수증 사진에서 값을 앱이 채우고 사용자는 확인만 하도록 해서, 기록을 **촬영 → 확인 → 저장** 세 단계로 줄이는 것이 목표다.

## 결과물

| 항목 | 링크 |
|---|---|
| 소스 코드 | https://github.com/iamyuno12-hash/MP_Project |
| APK | [GitHub Releases](https://github.com/iamyuno12-hash/MP_Project/releases) |
| 시연 영상 | [시연 영상 링크] |

---

## 주요 기능

| 기능 | 내용 |
|---|---|
| 영수증 자동 입력 | 문서 스캐너로 촬영 → 이미지 전처리 → ML Kit 한국어 글자 인식 + Gemini AI → 상호명·결제일시·합계·사업자번호 추출 |
| 확인·수정 화면 | 원본 / 보정 이미지 보기, 확인이 필요한 칸 빨간색 표시, 같은 가게·일시·금액이면 중복 경고, 영수증 없이 직접 입력 |
| 카테고리 자동 분류 | 사용자 규칙 → 내장 키워드 사전 → Gemini 추천 → 기타 (카테고리 8종) |
| 통계 | 월별·연도별 전환과 이전 기간 이동, 지난달 누적 비교 그래프, 카테고리 도넛 그래프, 연도별 월 지출 막대 그래프 |
| 홈·내역 | 달별 지출과 예산 진행률, 달별 내역 목록, 내역 상세 (원본 영수증·수정·삭제) |
| 로그인 | 이메일 회원가입·로그인, Google 로그인 (Firebase Authentication), 자동 로그인 (로그인 상태 유지) |
| 백업 | 저장·수정·삭제할 때마다 Firestore에 자동 백업, 설정에서 지금 백업 / 백업에서 가져오기 |
| 설정 | 월 예산, 자동 로그인 켜고 끄기, 계정 정보·로그아웃 |

### 영수증 인식 과정

```mermaid
flowchart LR
    A["① 문서 스캐너<br/>테두리 인식·원근 보정"] --> B["② 이미지 전처리<br/>그림자 제거·대비 보정"]
    A --> C["③ ML Kit 인식<br/>원본 이미지"]
    B --> D["③ ML Kit 인식<br/>보정 이미지"]
    C --> E["④ 규칙 파서 + 점수 비교"]
    D --> E
    A --> G["⑤ Gemini API<br/>사진 → JSON"]
    E --> H["⑥ 결과 합치기"]
    G --> H
    H --> I["확인 화면<br/>카테고리 자동 분류"]
```

1. **문서 스캐너** (ML Kit Document Scanner): 영수증 테두리를 찾아 반듯하게 펴고 잘라 준다. 갤러리 사진도 불러올 수 있다.
2. **이미지 전처리**: 그림자를 지우고 글자를 진하게 만든 보정 이미지를 하나 더 만든다 (아래 설명).
3. **ML Kit 한국어 글자 인식**: 원본과 보정 이미지를 각각 읽는다. 기기 안에서 동작해 인터넷이 필요 없다.
4. **규칙 파서 + 점수 비교**: 두 결과를 각각 파싱해 점수를 매기고 높은 쪽을 쓴다. 점수가 같으면 보정 이미지 결과를 쓴다.

   | 파서가 찾은 값 | 점수 |
   |---|---|
   | 합계 금액 | 30 |
   | 결제일시 | 20 |
   | 사업자번호 (국세청 검증 공식 통과) | 20 |
   | 상호명 | 10 |
   | 읽은 한글·숫자 25자당 1점 | 최대 20 |

5. **Gemini API**: ML Kit과 동시에 원본 사진을 긴 변 1600px로 줄여 보내고, 상호명·사업자번호·결제일시·금액·카테고리를 JSON으로 받는다.
6. **결과 합치기**: Gemini가 찾은 값을 먼저 쓰고, 못 찾은 칸은 ML Kit 파서 값으로 채운다. Gemini 키가 없거나 인터넷이 끊기면 ML Kit 결과만으로 진행한다.

### 이미지 전처리 (그림자 제거)

![이미지 전처리 4단계](docs/images/preprocess_steps.png)

OpenCV 같은 라이브러리 없이 Kotlin으로 직접 구현했다 (`ReceiptImagePreprocessor`, `ReceiptImageFilter`). 픽셀 배열만 다루는 코드라 PC에서 단위 테스트로 결과를 확인할 수 있다.

1. **사진 열기**: 큰 사진은 디코딩할 때부터 줄여 읽어 메모리를 아끼고, EXIF 회전 정보대로 똑바로 세운다.
2. **크기 맞추기**: 좁은 변이 1000px보다 작으면 최대 2배까지 키운다 (글자가 작으면 인식률이 떨어짐). 넓은 변 3000px, 전체 450만 화소를 넘으면 줄인다.
3. **흑백 변환**: BT.601 밝기 공식 (R 0.299 + G 0.587 + B 0.114).
4. **종이 밝기 추정**: 8×8px 칸마다 가장 밝은 값을 종이 색으로 보고, 닫힘 연산(3×3 팽창 → 3×3 침식)으로 글자를 지운다. 팽창만 쓰면 그림자 경계에 검은 띠가 남아서, 침식으로 경계 위치를 되돌렸다. 픽셀마다 쌍선형 보간으로 부드럽게 꺼내 쓴다.
5. **그림자 제거**: 픽셀 값을 종이 밝기로 나눈다. 그림자 속 종이도 흰색이 되고 글자만 어둡게 남는다. 검은 띠 안의 흰 글자가 통째로 사라지지 않도록 종이 밝기의 절반 아래로는 나누지 않는다.
6. **대비 늘리기**: 가장 어두운 1%를 검정, 가운데 밝기(대부분 종이)를 흰색으로 펼친다. 거의 한 가지 색인 이미지는 건드리지 않는다.

> OCR 모델은 직접 학습하지 않았다. 글자 인식은 Google ML Kit의 한국어 Text Recognition v2 모델(`com.google.mlkit:text-recognition-korean`, 빌드할 때 앱에 포함되는 방식)을 쓰고, 그 앞의 전처리와 뒤의 파서·점수 비교를 직접 만들었다.

### 영수증 파서

ML Kit은 왼쪽 글자(`합계`)와 오른쪽 숫자(`4,800`)를 따로 읽는 경우가 많아서, 세로 위치가 같은 줄끼리 이어 붙여 `합계 4,800`처럼 한 행으로 만든 뒤 항목별 규칙으로 값을 찾는다. OCR이 `합 계`, `승인 번호`처럼 띄어 읽는 경우가 있어 띄어쓰기를 지우고 비교한다.

| 항목 | 찾는 방법 |
|---|---|
| 합계 금액 | `합계·결제금액` 줄의 금액. 같은 줄에 없으면 바로 아래 → 위 줄 (휘어진 영수증 대비). 키워드가 없으면 쉼표나 `원`이 붙은 금액 중 최댓값. 승인번호·카드번호·전화번호, 할인 합계·부가세 줄은 제외 |
| 결제일시 | 날짜 형식을 찾고, 시간은 같은 줄 → 다음 줄 순서로 찾는다 (두 자리 연도도 인식) |
| 상호명 | `상호` 칸과 그 위·아래 줄을 비교. 없으면 위쪽 8줄에서 위치·글씨 크기·`○○점` 같은 말·사업자번호 바로 위인지로 점수를 매김. `대표` 칸 근처의 사람 이름은 제외 |
| 사업자번호 | `123-45-67890` 형식, 하이픈이 없으면 10자리 중 국세청 검증 공식(가중치 1,3,7,1,3,7,1,3,5)을 통과한 것만 |

### 카테고리 자동 분류

식비, 카페 및 디저트, 편의점 및 마트, 교통, 쇼핑, 생활 및 의료, 문화 및 여가 생활, 기타 (8종, 통계 그래프 색과 같음)

1. **사용자 규칙**: 확인 화면에서 카테고리를 바꿔 저장하면 사업자번호·상호명 기준으로 기억해 다음부터 그대로 쓴다 (Room).
2. **내장 키워드 사전**: 자주 나오는 이름은 바로 분류한다. 예) `스타벅스` → 카페 및 디저트, `의원` → 생활 및 의료
3. **Gemini 추천**: 앞 단계에서 정하지 못하면 Gemini가 고른 카테고리를 쓴다.
4. 그래도 없으면 **기타**.

> 카카오 로컬 API로 업종을 조회하는 코드(`KakaoLocalApi`)도 들어 있지만, `local.properties`에 `KAKAO_REST_API_KEY`가 있을 때만 켜지고 최종 버전에서는 사용하지 않았다. 키를 넣으면 2단계와 3단계 사이에서 업종 코드로 분류한다.

### 통계

- 월별·연도별로 전환하고 `‹ ›` 버튼으로 이전 기간을 본다.
- **지난달 누적 비교**: 이번 달 누적 지출을 지난달 같은 날짜까지와 비교한다 (예: "지난달 이맘때보다 69,600원 더 썼어요"). 그래프를 누르면 날짜별 금액이 보이고, 지난달 기록이 없으면 비교 대신 안내 문구를 보여 준다.
- **카테고리 도넛**: 카테고리마다 고정 색을 쓰고, 비율을 반올림해도 합이 100%가 되도록 맞춘다.
- **연도별 월 지출**: 1~12월 막대에서 가장 많이 쓴 달을 강조하고, 막대를 눌러 달을 고른 뒤 `자세히 보기`로 그 달 통계로 이동한다.
- 그래프는 차트 라이브러리 없이 Compose Canvas로 직접 그렸다.

---

## 기술 스택

| 구분 | 사용 기술 |
|---|---|
| 언어 · UI | Kotlin 2.2.10, Jetpack Compose (Material 3), Navigation Compose |
| 구조 | MVVM + Repository, ViewModel + StateFlow, AppContainer (직접 만든 의존성 주입) |
| 로컬 저장 | Room (지출 내역·분류 규칙), DataStore (월 예산·로그인 유지) |
| 영수증 인식 | ML Kit Document Scanner, ML Kit Text Recognition v2 (한국어), Gemini API |
| 네트워크 | Retrofit2 + OkHttp (Gemini API) |
| 서버 | Firebase Authentication (이메일·Google), Cloud Firestore (백업) |
| 이미지 · 그래프 | Coil (영수증 이미지 표시), Compose Canvas (그래프) |
| 빌드 | AGP 9.3.3, Gradle 9.5.0, minSdk 26 / targetSdk 37, Firebase BoM 34.19.0 |
| 테스트 | JUnit 4 단위 테스트 48개 |

## 프로젝트 구조

```
app/src/main/java/com/example/snapledger
├── AppContainer.kt          앱 전체 객체를 한 곳에서 생성 (간단한 의존성 주입)
├── MainActivity.kt
├── model/                   Category (카테고리 8종, 그래프 색)
├── data/
│   ├── local/               Room (Expense, CategoryRule, DAO), DataStore (SettingsStore, SessionStore)
│   ├── remote/              Gemini API, 카카오 로컬 API (Retrofit)
│   ├── firebase/            로그인 (AuthRepository), Firestore 백업 (ExpenseBackup)
│   └── repository/          ExpenseRepository, CategoryClassifier, ExpenseSync
├── ocr/                     전처리 (ReceiptImagePreprocessor, ReceiptImageFilter)
│                            ML Kit 인식 (ReceiptTextRecognizer), 파서 (ReceiptParser)
│                            결과 선택 (RecognitionScorer), Gemini 인식 (GeminiReceiptReader)
└── ui/                      화면별 Compose + ViewModel
    ├── login/  home/  capture/  confirm/  detail/  stats/  settings/
    └── navigation/  theme/  common/
app/src/test/.../            단위 테스트 9개 파일
```

- 화면(Compose)은 ViewModel이 `StateFlow`로 내보내는 상태만 그리고, 데이터는 Repository를 거쳐 Room·DataStore·Firestore·API에서 가져온다.
- 통계 계산(`StatsCalculator`), 영수증 파서(`ReceiptParser`), 이미지 보정(`ReceiptImageFilter`), 결과 선택(`RecognitionScorer`)은 안드로이드 화면 코드와 분리해 기기 없이 단위 테스트한다.

---

## 실행 방법

1. Android Studio에서 이 폴더를 **Open** → Gradle Sync
2. **(필수)** Firebase 콘솔에서 받은 `google-services.json`을 `app/`에 넣는다. google-services 플러그인이 켜져 있어서 이 파일이 없으면 빌드되지 않는다.
   - Firebase 콘솔 → Authentication에서 이메일/비밀번호, Google 로그인을 사용 설정
   - Google 로그인은 앱의 SHA-1 지문을 Firebase 프로젝트에 등록해야 동작한다 (`./gradlew signingReport`로 확인)
3. (선택) Gemini AI 인식: https://aistudio.google.com/apikey 에서 키를 받아 맨 위 `local.properties`에 `GEMINI_API_KEY=발급받은키` 추가
   - 모델을 바꾸려면 `GEMINI_MODEL=모델이름` (기본 `gemini-3.6-flash`)
   - 키가 없으면 ML Kit 인식만 사용한다
4. (선택) Firestore 백업: Firebase 콘솔 → Firestore Database 만들기 → 규칙(Rules)에 아래 내용 게시
   ```
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /users/{uid}/{document=**} {
         allow read, write: if request.auth != null && request.auth.uid == uid;
       }
     }
   }
   ```
5. (선택, 최종 버전에서는 사용 안 함) 카카오 업종 분류: `local.properties`에 `KAKAO_REST_API_KEY=발급받은키` 추가
6. ▶ 실행 (Android 8.0 이상 실제 기기 권장, 문서 스캐너는 Google Play 서비스 필요)

> `local.properties`, `google-services.json`은 키가 들어 있어 GitHub에 올리지 않는다. 팀원끼리 따로 전달한다.
> 영수증 사진은 기기에만 저장되고, Firestore에는 내역 값만 백업된다.

---

## 테스트

```bash
./gradlew testDebugUnitTest
```

JUnit 단위 테스트 48개, 전부 통과

| 테스트 | 개수 | 확인하는 것 |
|---|---|---|
| ReceiptParserTest | 9 | 편의점·카드 영수증 값 추출, 승인번호·전화번호·카드번호를 금액으로 읽지 않기, 휘어져 한 줄 밀린 영수증, 크게 인쇄된 상호명 |
| StatsCalculatorTest | 8 | 카테고리 비율 합 100%, 달 경계(기기 시간대), 연도별 월평균, 가장 많이 쓴 달 |
| GeminiReceiptJsonTest | 7 | Gemini 응답(JSON) 해석, 이상한 값 버리기, AI 값 우선·빈 칸은 ML Kit 값 |
| ReceiptImageFilterTest | 6 | 그림자 제거, 검은 띠 안의 흰 글자 유지, 인식용 크기 맞추기, 원본/보정 결과 선택 |
| MonthComparisonTest | 6 | 지난달 같은 날까지 누적 비교, 지난달이 더 짧은 경우, 지난달 기록이 없는 경우 |
| StartRouteTest | 4 | 자동 로그인 켜짐/꺼짐에 따른 시작 화면, 화면 회전 시 로그아웃하지 않기 |
| BackupMapperTest | 4 | Firestore 백업 데이터 변환 (올렸다가 받으면 같은 내역) |
| HomeMonthFilterTest | 3 | 홈 화면의 달별 내역 목록 |
| ExampleUnitTest | 1 | 기본 예제 |

- **수동 테스트**: 실제 휴대폰에 설치해 촬영 → 확인 → 저장 → 통계 흐름을 확인했다. Logcat에서 `Receipt` 태그로 원본/보정 인식 점수와 읽은 행을 볼 수 있고, 이 행을 복사하면 `ReceiptParserTest` 사례로 바로 추가할 수 있다.

## 문제 해결 기록

| 문제 | 원인 | 해결 |
|---|---|---|
| 승인번호(8자리)를 결제 금액으로 인식 | 숫자만 보고 금액 후보로 판단 | 번호류 줄은 빼고, 쉼표나 `원`이 붙은 숫자만 금액으로 인정 |
| 휘어진 영수증에서 대표자 이름을 상호명으로 인식 | 오른쪽 값이 한 줄씩 밀려 읽힘 | `상호` 칸의 위·아래 줄까지 비교하고, `대표` 칸 근처 이름은 제외 |
| 그림자가 진 영수증은 인식이 불안정 | 그림자 부분의 글자 대비가 낮음 | 종이 밝기로 나눠 그림자를 지우고, 원본·보정 이미지를 둘 다 읽어 점수가 높은 쪽 사용 |
| 그림자 경계에 어두운 띠가 남음 | 배경 추정에 팽창(최댓값)만 사용 | 팽창 뒤 침식을 더한 닫힘 연산으로 변경 |
| Firebase 라이브러리 빌드 실패 | 최신 Firebase가 프로젝트보다 높은 Kotlin 버전으로 빌드됨 | Kotlin 2.2.10에 맞는 Firebase BoM 34.19.0으로 고정 |
| 저장한 내역이 홈 목록에 안 보임 | 결제일이 이번 달인 내역만 표시 | 홈에서 달을 고를 수 있게 하고, 저장하면 그 내역의 달로 이동 |
| 지난달 기록이 없으면 비교 그래프가 0원 선으로 표시 | 기록 없음과 0원을 구분하지 않음 | 지난달 선 대신 안내 문구 표시 |

## 팀원 및 역할

| 이름 | 역할 | 담당 |
|---|---|---|
| 김윤호 | 프론트엔드 | 통계 화면 (월별·연도별, 이전 기간 이동), 지난달 누적 비교·카테고리 도넛·월별 막대 그래프, 영수증 이미지 전처리, 자동 로그인, UI 개선, 발표 자료 |
| 정일현 | 백엔드 · DB | 프로젝트 기본 구조 (Compose·Navigation·MVVM), Room·Repository·DataStore, Firebase 로그인, 영수증 인식 흐름 (문서 스캐너·ML Kit·파서), 카테고리 분류, Gemini AI 인식, Firestore 백업 |

---

## 협업 규칙

### 브랜치 전략

```
main      ← 제출·발표용 안정 버전. develop을 merge할 때만 바뀐다 (중간 점검, 최종 제출)
 └ develop   ← 개발 통합 브랜치. 기능 브랜치를 여기로 merge
     ├ feature/기능이름   ← 기능 하나당 브랜치 하나 (develop에서 만들어 develop으로 merge)
     ├ fix/버그이름        ← 버그 수정
     └ docs/문서이름       ← 보고서·README
```

| 브랜치 | 만드는 곳 | 합치는 곳 | 예시 |
|---|---|---|---|
| `feature/*` | develop | develop | `feature/receipt-ocr`, `feature/stats-donut-chart` |
| `fix/*` | develop | develop | `fix/home-month-list` |
| `docs/*` | develop | develop | `docs/final-readme` |
| `develop` | - | main | 중간 점검·최종 제출 시점 |

- `main`, `develop`에는 직접 commit 하지 않는다.
- merge는 `--no-ff`(또는 GitHub PR의 "Create a merge commit")로 해서 기능 단위 기록을 남긴다.
- 제출 시점의 main에는 태그를 단다: `v0.1-midterm`, `v1.0-final`
- 이번 프로젝트에서 만든 기능 브랜치 12개: `project-setup`, `data-layer`, `auth`, `expense-screens`, `receipt-ocr`, `category-classifier`, `stats-period`, `stats-compare-chart`, `stats-donut-chart`, `receipt-preprocess`, `auto-login`, `gemini-backup`

### commit 메시지 규칙

```
<타입>(<범위>): <무엇을 했는지, 한 줄>

<필요하면 왜 바꿨는지 / 무엇이 달라졌는지>
```

| 타입 | 언제 | 예시 |
|---|---|---|
| `feat` | 새 기능 | `feat(ocr): 휘어진 영수증에서 한 줄 밀린 결제금액 인식` |
| `fix` | 버그 수정 | `fix(home): 이번 달이 아닌 내역이 목록에 안 보이던 문제 수정` |
| `refactor` | 동작은 같고 구조만 개선 | `refactor(repository): 분류 로직을 CategoryClassifier로 분리` |
| `test` | 테스트 추가·수정 | `test(ocr): 승인번호를 금액으로 읽지 않는지 확인` |
| `docs` | 문서 | `docs(midterm): 중간 점검 보고서 추가` |
| `style` | 화면 디자인·코드 포맷 (동작 변화 없음) | `style(home): 카드 색상을 와이어프레임 색으로 변경` |
| `chore` | 빌드 설정·라이브러리 버전 등 | `chore(build): Firebase BoM 34.19.0으로 고정` |

- 범위(scope) 예: `ocr`, `capture`, `home`, `confirm`, `detail`, `stats`, `settings`, `auth`, `db`, `classify`, `build`
- 한 commit에는 한 가지 변경만 담는다. 제목은 50자 안팎, 마침표 없이.

### 새 기능 작업 순서

```bash
git checkout develop
git pull origin develop                    # 최신 develop 받기
git checkout -b feature/stats-chart        # 기능 브랜치 만들기

# ... 작업 ...
git add app/src/main/java/com/example/snapledger/ui/stats
git commit -m "feat(stats): 카테고리 도넛 차트 추가"

git push -u origin feature/stats-chart     # GitHub에서 develop으로 Pull Request → 팀원 확인 후 merge
```

제출 시점에는 `develop` → `main` Pull Request를 만들어 merge하고 태그를 단다.
