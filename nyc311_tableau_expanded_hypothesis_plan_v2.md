# NYC 311 2025 Tableau 확장 분석 설계서 v2

## 0. 현재 업로드한 TWBX 데이터 구조 확인

업로드한 `제출용.twbx`는 Tableau 패키지 통합 문서이다. 압축 내부를 확인하면 다음 구조이다.

```text
제출용.twbx
├─ 통합문서 .twb 파일 약 0.94MB
└─ Data/Downloads/nyc311_raw_core_clean.hyper 약 128MB
```

즉, 지금 Tableau가 실제로 물고 있는 데이터는 원본 CSV 전체 44개 컬럼이 아니라, 정제 후 압축된 Hyper 추출 데이터이다. 이 Hyper에는 현재 분석용으로 남긴 핵심 필드만 들어 있다.

### 현재 데이터 원본의 실제 사용 필드

| 구분 | 필드명 | Tableau 권장 역할 | 설명 |
|---|---|---|---|
| 원본 키 | Unique Key | 차원, 불연속형 | 민원 고유 ID. 민원 수는 `COUNTD([Unique Key])` 권장 |
| 날짜 | Created Date | 날짜/시간 | 민원 접수 시각 |
| 날짜 | Closed Date | 날짜/시간 | 민원 종료 시각. Null이면 미종료 또는 종료일 없음 |
| 유형 | Complaint Type | 차원, 불연속형 | 민원 종류. 본 프로젝트의 핵심 분류 변수 |
| 지역 | Borough | 차원, 불연속형 | 자치구. `UNSPECIFIED`는 지역 분석에서 제외 |
| 기관 | Agency | 차원, 불연속형 | 담당 기관 |
| 채널 | Open Data Channel Type | 차원, 불연속형 | 접수 채널. ONLINE, PHONE, MOBILE, UNKNOWN 등 |
| 위치 | Latitude | 측정값, 평균 또는 행 단위 | 지도용 위도 |
| 위치 | Longitude | 측정값, 평균 또는 행 단위 | 지도용 경도 |

### 현재 데이터 원본으로 가능한 분석

```text
가능함:
- Complaint Type별 민원량 비교
- 월별, 시간대별, 요일별 발생 패턴
- 자치구별 상대적 집중도
- 접수채널별 차이
- 담당기관별 민원 규모
- 처리시간 분석
- 좌표 기반 밀도지도 / Density Pulse Map

어려움:
- 세부 주소, ZIP Code, Descriptor, Status, Resolution Description 기반 분석
- 세부 동네 단위 분석
- 민원 해결 결과 문장 분석
```

따라서 이번 프로젝트는 **Complaint Type × 시간 × 지역 × 채널 × 처리시간**을 중심으로 설계하는 것이 가장 안정적이다.

---

## 1. 실제 데이터에서 확인한 주요 패턴

집계 파일 기준으로 전체 민원은 약 365만 건 규모이며, Complaint Type은 약 190개 수준이다. 상위 유형은 일부에 매우 집중되어 있다.

### 상위 민원유형 예시

| 순위 | Complaint Type | 건수 |
|---:|---|---:|
| 1 | Illegal Parking | 577,257 |
| 2 | Noise - Residential | 463,349 |
| 3 | HEAT/HOT WATER | 315,946 |
| 4 | Noise - Street/Sidewalk | 173,049 |
| 5 | Blocked Driveway | 172,723 |
| 6 | UNSANITARY CONDITION | 117,739 |
| 7 | Water System | 77,518 |
| 8 | Street Condition | 70,330 |
| 9 | PLUMBING | 69,546 |
| 10 | Abandoned Vehicle | 67,903 |

### 상관관계가 강하게 보이는 Complaint Type 묶음

아래 묶음은 실제 월별, 시간대별, 지역 분포에서 함께 움직이는 경향이 강했다. 따라서 가설의 근거로 사용하기 좋다.

| 묶음 | 연결할 Complaint Type | 데이터상 관찰 포인트 |
|---|---|---|
| 소음형 민원 | Noise - Residential, Noise - Street/Sidewalk, Noise - Commercial, Noise - Vehicle, Noise - Park | 밤 시간대와 여름철에 강해짐. Street/Sidewalk와 Park의 월별 패턴 상관이 매우 높음 |
| 주거 설비형 민원 | HEAT/HOT WATER, PLUMBING, WATER LEAK, PAINT/PLASTER, DOOR/WINDOW, FLOORING/STAIRS, UNSANITARY CONDITION | 전화 접수 비중이 높고 평균 처리시간이 길며 Bronx 비중이 큼 |
| 차량·주차형 민원 | Illegal Parking, Blocked Driveway, Abandoned Vehicle, Derelict Vehicles, Noise - Vehicle | 아침 시간대 피크와 지역별 집중 차이가 뚜렷함 |
| 노숙·공공질서형 민원 | Encampment, Homeless Person Assistance, Non-Emergency Police Matter, Panhandling, Vendor Enforcement | Manhattan 중심성이 강하고 MOBILE/ONLINE 채널 비중이 큼 |
| 위생·폐기물형 민원 | Dirty Condition, Illegal Dumping, Missed Collection, Residential Disposal Complaint, Rodent | 특정 자치구 집중과 시간대 편차가 큼 |
| 계절 반대형 민원 | HEAT/HOT WATER ↔ Noise - Street/Sidewalk, Noise - Park, Vendor Enforcement, Rodent, Overgrown Tree/Branches | 겨울형 민원과 여름·야외형 민원이 반대로 움직임 |
| 긴 처리시간형 민원 | Noise - Helicopter, Building/Use, Root/Sewer/Sidewalk Condition, Elevator, General Construction/Plumbing, 주거 설비형 민원 | 민원량 상위와 처리시간 상위가 일치하지 않음 |

---

## 2. 기본 계산 필드 정리

아래 필드는 먼저 만들어 둔 뒤, 이후 시트에서 계속 사용한다.

### 2.1 민원 수

이름: `민원 수`

```tableau
COUNTD([Unique Key])
```

- 역할: 측정값
- 집계: 고유 카운트
- 이유: `Unique Key`가 민원 단위이므로 중복 가능성을 막기 위해 `COUNTD` 권장

### 2.2 접수 월

이름: `접수 월`

```tableau
DATEPART('month', [Created Date])
```

- 역할: 차원
- 형태: 불연속형
- 값: 1~12

### 2.3 접수 시간

이름: `접수 시간`

```tableau
DATEPART('hour', [Created Date])
```

- 역할: 차원
- 형태: 불연속형
- 값: 0~23

### 2.4 접수 요일

이름: `접수 요일`

```tableau
DATENAME('weekday', [Created Date])
```

- 역할: 차원
- 형태: 불연속형

### 2.5 접수 요일 순서

이름: `접수 요일 순서`

```tableau
CASE DATENAME('weekday', [Created Date])
WHEN 'Monday' THEN 1
WHEN 'Tuesday' THEN 2
WHEN 'Wednesday' THEN 3
WHEN 'Thursday' THEN 4
WHEN 'Friday' THEN 5
WHEN 'Saturday' THEN 6
WHEN 'Sunday' THEN 7
END
```

- 역할: 차원
- 형태: 불연속형
- 용도: 요일 정렬

### 2.6 주말 여부

이름: `주말 여부`

```tableau
IF DATENAME('weekday', [Created Date]) = 'Saturday'
OR DATENAME('weekday', [Created Date]) = 'Sunday'
THEN '주말'
ELSE '평일'
END
```

- 역할: 차원
- 형태: 불연속형

### 2.7 시간대 구간

이름: `시간대 구간`

```tableau
IF [접수 시간] >= 0 AND [접수 시간] <= 5 THEN '새벽 0-5시'
ELSEIF [접수 시간] >= 6 AND [접수 시간] <= 11 THEN '오전 6-11시'
ELSEIF [접수 시간] >= 12 AND [접수 시간] <= 17 THEN '오후 12-17시'
ELSE '밤 18-23시'
END
```

- 역할: 차원
- 형태: 불연속형

### 2.8 처리시간

이름: `처리시간`

```tableau
IF ISNULL([Closed Date]) THEN
    NULL
ELSE
    DATEDIFF('minute', [Created Date], [Closed Date]) / 60.0
END
```

- 역할: 측정값
- 집계: 평균 또는 중앙값
- 단위: 시간

### 2.9 처리시간 유효 여부

이름: `처리시간 유효 여부`

```tableau
NOT ISNULL([처리시간])
AND [처리시간] >= 0
```

- 역할: 차원
- 형태: 불연속형 Boolean
- 필터: True

### 2.10 자치구 유효 여부

이름: `자치구 유효 여부`

```tableau
UPPER([Borough]) <> 'UNSPECIFIED'
```

- 역할: 차원
- 형태: 불연속형 Boolean
- 필터: True

### 2.11 지도 유효 여부

이름: `지도 유효 여부`

```tableau
NOT ISNULL([Latitude])
AND NOT ISNULL([Longitude])
AND UPPER([Borough]) <> 'UNSPECIFIED'
```

- 역할: 차원
- 형태: 불연속형 Boolean
- 필터: True

---

## 3. 가설 검증용 LOD 계산 필드

### 3.1 Type Total Count

```tableau
{ FIXED [Complaint Type] : COUNTD([Unique Key]) }
```

- 역할: 측정값
- 용도: 민원유형별 전체 건수 필터

### 3.2 Type Month Count

```tableau
{ FIXED [Complaint Type], [접수 월] : COUNTD([Unique Key]) }
```

### 3.3 Type Month Max

```tableau
{ FIXED [Complaint Type] : MAX([Type Month Count]) }
```

### 3.4 Type Month Min

```tableau
{ FIXED [Complaint Type] : MIN([Type Month Count]) }
```

### 3.5 Monthly Gap Ratio

```tableau
IF [Type Month Min] > 0 THEN
    [Type Month Max] / [Type Month Min]
END
```

### 3.6 Type Hour Count

```tableau
{ FIXED [Complaint Type], [접수 시간] : COUNTD([Unique Key]) }
```

### 3.7 Type Hour Max

```tableau
{ FIXED [Complaint Type] : MAX([Type Hour Count]) }
```

### 3.8 Type Hour Min

```tableau
{ FIXED [Complaint Type] : MIN([Type Hour Count]) }
```

### 3.9 Hourly Gap Ratio

```tableau
IF [Type Hour Min] > 0 THEN
    [Type Hour Max] / [Type Hour Min]
END
```

### 3.10 Borough Total Count

```tableau
{ FIXED [Borough] :
    COUNTD(
        IF [자치구 유효 여부] THEN [Unique Key] END
    )
}
```

### 3.11 Type Borough Count

```tableau
{ FIXED [Complaint Type], [Borough] :
    COUNTD(
        IF [자치구 유효 여부] THEN [Unique Key] END
    )
}
```

### 3.12 Borough Type Share

```tableau
IF [Borough Total Count] > 0 THEN
    [Type Borough Count] / [Borough Total Count]
END
```

- 의미: 특정 자치구 전체 민원 중 해당 Complaint Type이 차지하는 비율
- 역할: 측정값
- 서식: 백분율

### 3.13 Borough Type Share Max

```tableau
{ FIXED [Complaint Type] : MAX([Borough Type Share]) }
```

### 3.14 Borough Type Share Min

```tableau
{ FIXED [Complaint Type] : MIN([Borough Type Share]) }
```

### 3.15 Borough Gap Ratio

```tableau
IF [Borough Type Share Min] > 0 THEN
    [Borough Type Share Max] / [Borough Type Share Min]
END
```

### 3.16 평균 처리시간 유형별

이름: `유형별 평균 처리시간`

```tableau
{ FIXED [Complaint Type] : AVG([처리시간]) }
```

### 3.17 처리 부담 지수

이름: `처리 부담 지수`

```tableau
[Type Total Count] * [유형별 평균 처리시간]
```

- 의미: 많이 발생하면서 오래 걸리는 민원을 찾기 위한 보조 지표
- 단위 자체보다 상대 비교용으로 사용

### 3.18 월 지역 후보 여부

```tableau
[Type Total Count] >= 10000
AND [Monthly Gap Ratio] >= 5
AND [Borough Gap Ratio] >= 5
```

- 역할: 차원 Boolean
- 필터: True
- 기준은 후보 수에 따라 조정 가능

### 3.19 시간 지역 후보 여부

```tableau
[Type Total Count] >= 30000
AND [Hourly Gap Ratio] >= 6
AND [Borough Gap Ratio] >= 6
```

- 역할: 차원 Boolean
- 필터: True

---

## 4. 전체 시트 구성 개요

권장 시트 수는 총 48개이다.

```text
01~12: 데이터 원본 구조 및 기본 분포 확인
13~36: 8개 가설 검증 시트
37~48: 최종 후보 선정 및 Density Pulse Map 시트
```

---

# A. 데이터 원본 구조 및 기본 분포 시트

## 01 데이터 원본 요약 카드

| 항목 | 설정 |
|---|---|
| 마크 | 텍스트 |
| 텍스트 | 민원 수, COUNTD(Complaint Type), COUNTD(Agency), COUNTD(Borough) |
| 필터 | 없음 |
| 설명 | 데이터 규모를 한 장에서 설명하는 카드 |

배치:

```text
텍스트: 민원 수
텍스트: COUNTD(Complaint Type)
텍스트: COUNTD(Agency)
텍스트: COUNTD(Borough)
```

## 02 분석 가능 필드 구조

| 항목 | 설정 |
|---|---|
| 마크 | 텍스트 |
| 텍스트 | 사용 가능 필드 목록을 직접 작성 |
| 설명 | 현재 Hyper 데이터가 어떤 분석까지만 가능한지 설명 |

넣을 문장:

```text
현재 데이터는 Unique Key, Created Date, Closed Date, Complaint Type, Borough, Agency, Open Data Channel Type, Latitude, Longitude로 구성된다. 따라서 분석은 시간, 유형, 자치구, 기관, 채널, 처리시간, 지도 밀도 중심으로 진행한다.
```

## 03 월별 전체 민원 추세

| 위치 | 필드 |
|---|---|
| 열 | MONTH([Created Date]) 연속형 또는 `접수 월` 불연속형 |
| 행 | 민원 수, COUNTD |
| 마크 | 선 |
| 라벨 | 민원 수 |
| 필터 | 없음 |

## 04 시간대별 전체 민원 분포

| 위치 | 필드 |
|---|---|
| 열 | 접수 시간, 차원, 불연속형 |
| 행 | 민원 수, COUNTD |
| 마크 | 막대 |
| 라벨 | 민원 수 |

## 05 요일별 전체 민원 분포

| 위치 | 필드 |
|---|---|
| 열 | 접수 요일, 차원, 불연속형 |
| 행 | 민원 수, COUNTD |
| 마크 | 막대 |
| 라벨 | 민원 수 |
| 정렬 | 접수 요일 순서 기준 |

## 06 월 시간 히트맵

| 위치 | 필드 |
|---|---|
| 열 | 접수 시간, 차원, 불연속형 |
| 행 | 접수 월, 차원, 불연속형 |
| 색상 | 민원 수, COUNTD |
| 마크 | 사각형 |
| 라벨 | 선택 사항 |

## 07 자치구별 전체 민원 분포

| 위치 | 필드 |
|---|---|
| 열 | 민원 수, COUNTD |
| 행 | Borough, 차원, 불연속형 |
| 마크 | 막대 |
| 라벨 | 민원 수 |
| 필터 | 자치구 유효 여부 = True |
| 정렬 | 민원 수 내림차순 |

## 08 접수채널 전체 비율

| 위치 | 필드 |
|---|---|
| 색상 | Open Data Channel Type, 차원 |
| 각도 | 민원 수, COUNTD |
| 라벨 | Open Data Channel Type, 민원 수, 구성비 |
| 마크 | 파이 |

## 09 담당기관별 민원 규모

| 위치 | 필드 |
|---|---|
| 행 | Agency, 차원 |
| 열 | 민원 수, COUNTD |
| 마크 | 막대 |
| 라벨 | 민원 수 |
| 필터 | Agency Top 15 |
| 정렬 | 내림차순 |

## 10 Complaint Type Top 30

| 위치 | 필드 |
|---|---|
| 행 | Complaint Type, 차원 |
| 열 | 민원 수, COUNTD |
| 마크 | 막대 |
| 라벨 | 민원 수 |
| 필터 | Complaint Type Top 30 |
| 정렬 | 내림차순 |

## 11 Complaint Type 트리맵

| 위치 | 필드 |
|---|---|
| 마크 | 트리맵 |
| 크기 | 민원 수, COUNTD |
| 색상 | 민원 수, COUNTD |
| 라벨 | Complaint Type, 민원 수 |
| 필터 | Complaint Type Top 30 |

## 12 처리시간 기본 분포

| 위치 | 필드 |
|---|---|
| 열 | 처리시간 구간 또는 Response Hours bin |
| 행 | 민원 수, COUNTD |
| 마크 | 막대 |
| 필터 | 처리시간 유효 여부 = True |
| 설명 | 처리시간이 긴 꼬리분포인지 확인 |

---

# B. 가설 1: 상위 소수 민원유형이 전체 민원을 지배한다

## 가설

NYC 311 민원은 190개 안팎의 Complaint Type 전체에 고르게 분포하지 않고, Illegal Parking, Noise - Residential, HEAT/HOT WATER 등 상위 소수 유형에 집중될 것이다.

## 13 상위 민원유형 집중도

| 위치 | 필드 |
|---|---|
| 행 | Complaint Type, 차원 |
| 열 | 민원 수, COUNTD |
| 마크 | 막대 |
| 라벨 | 민원 수 |
| 필터 | Complaint Type Top 15 |
| 정렬 | 민원 수 내림차순 |

## 14 상위 민원 누적 비중

계산 필드가 필요하다.

이름: `누적 민원 수`

```tableau
RUNNING_SUM(SUM([민원 수]))
```

이름: `누적 비중`

```tableau
RUNNING_SUM(SUM([민원 수])) / TOTAL(SUM([민원 수]))
```

| 위치 | 필드 |
|---|---|
| 열 | Complaint Type, 민원 수 내림차순 정렬 |
| 행 | 누적 비중 |
| 마크 | 선 |
| 필터 | Complaint Type Top 30 |
| 라벨 | 누적 비중 |

## 15 상위 유형별 담당기관 매트릭스

| 위치 | 필드 |
|---|---|
| 열 | Agency, 차원 |
| 행 | Complaint Type, 차원 |
| 색상 | 민원 수, COUNTD |
| 마크 | 사각형 |
| 필터 | Complaint Type Top 15, Agency Top 10 |

## 대시보드 1 민원 집중 구조

포함 시트:

```text
13 상위 민원유형 집중도
14 상위 민원 누적 비중
15 상위 유형별 담당기관 매트릭스
```

설명 문장:

```text
민원은 모든 유형에 균등하게 분포하지 않고, 상위 소수 유형에 집중되어 있다. 따라서 이후 분석은 상위 유형을 기준으로 시간·지역·채널·처리시간 차이를 비교한다.
```

---

# C. 가설 2: 소음 민원은 밤 시간대와 주말에 강해진다

## 연결 Complaint Type

```text
Noise - Residential
Noise - Street/Sidewalk
Noise - Commercial
Noise - Vehicle
Noise - Park
```

## 가설

소음 민원은 생활시간과 야간활동의 영향을 받기 때문에 낮보다 밤 시간대에 강하고, 평일보다 주말에 더 뚜렷한 패턴을 보일 것이다.

## 16 소음 유형 시간대 히트맵

| 위치 | 필드 |
|---|---|
| 열 | 접수 시간, 차원, 불연속형 |
| 행 | Complaint Type, 차원 |
| 색상 | 민원 수, COUNTD |
| 마크 | 사각형 |
| 라벨 | 선택 사항 |
| 필터 | Complaint Type에서 소음 5종만 선택 |

## 17 소음 유형 월별 추세

| 위치 | 필드 |
|---|---|
| 열 | 접수 월, 차원, 불연속형 |
| 행 | 민원 수, COUNTD |
| 색상 | Complaint Type |
| 마크 | 선 |
| 필터 | 소음 5종만 선택 |

## 18 소음 주말 평일 비교

| 위치 | 필드 |
|---|---|
| 열 | 주말 여부, 차원 |
| 행 | 민원 수, COUNTD |
| 색상 | Complaint Type |
| 마크 | 막대 |
| 필터 | 소음 5종만 선택 |

## 대시보드 2 소음 민원 리듬

포함 시트:

```text
16 소음 유형 시간대 히트맵
17 소음 유형 월별 추세
18 소음 주말 평일 비교
```

설명 문장:

```text
소음 민원은 Complaint Type별로 규모는 다르지만, 밤 시간대와 특정 계절에 집중되는 패턴을 보인다. 이는 소음 민원이 단순 공간 문제가 아니라 생활시간과 결합된 민원임을 보여준다.
```

---

# D. 가설 3: 주거 설비 민원은 Bronx 중심성과 긴 처리시간을 가진다

## 연결 Complaint Type

```text
HEAT/HOT WATER
PLUMBING
WATER LEAK
PAINT/PLASTER
DOOR/WINDOW
FLOORING/STAIRS
UNSANITARY CONDITION
APPLIANCE
```

## 가설

주거 설비형 민원은 생활 기반 시설의 노후 및 주거환경 문제와 연결되므로 Bronx에서 상대적으로 높고, 전화 접수와 긴 처리시간 비중이 클 것이다.

## 19 주거 설비 민원 자치구 비율

| 위치 | 필드 |
|---|---|
| 열 | Borough, 차원 |
| 행 | Complaint Type, 차원 |
| 색상 | Borough Type Share, 측정값, 백분율 |
| 라벨 | Borough Type Share |
| 마크 | 사각형 |
| 필터 | 자치구 유효 여부 True, 주거 설비형 8종 선택 |

## 20 주거 설비 민원 처리시간

| 위치 | 필드 |
|---|---|
| 행 | Complaint Type, 차원 |
| 열 | AVG(처리시간), 측정값 평균 |
| 마크 | 막대 |
| 라벨 | AVG(처리시간) |
| 필터 | 처리시간 유효 여부 True, 주거 설비형 8종 선택 |
| 정렬 | 평균 처리시간 내림차순 |

## 21 주거 설비 민원 접수채널

| 위치 | 필드 |
|---|---|
| 열 | Complaint Type, 차원 |
| 행 | 민원 수, COUNTD |
| 색상 | Open Data Channel Type |
| 마크 | 누적 막대 |
| 필터 | 주거 설비형 8종 선택 |

## 대시보드 3 주거 설비 민원 구조

포함 시트:

```text
19 주거 설비 민원 자치구 비율
20 주거 설비 민원 처리시간
21 주거 설비 민원 접수채널
```

설명 문장:

```text
주거 설비형 민원은 Bronx에서 상대적으로 높고, 전화 접수와 긴 처리시간이 결합되어 있다. 이는 민원량만으로는 보이지 않는 주거환경 부담을 보여준다.
```

---

# E. 가설 4: 차량·주차 민원은 아침 시간대와 특정 자치구에 집중된다

## 연결 Complaint Type

```text
Illegal Parking
Blocked Driveway
Abandoned Vehicle
Derelict Vehicles
Noise - Vehicle
```

## 가설

차량·주차 관련 민원은 출근·이동 시간대에 강해지고, Queens, Brooklyn, Staten Island 등 자치구별 도로·주거 환경 차이에 따라 상대적 집중도가 달라질 것이다.

## 22 차량 주차 시간대 히트맵

| 위치 | 필드 |
|---|---|
| 열 | 접수 시간, 차원, 불연속형 |
| 행 | Complaint Type, 차원 |
| 색상 | 민원 수, COUNTD |
| 마크 | 사각형 |
| 필터 | 차량·주차형 5종 선택 |

## 23 차량 주차 자치구 비율

| 위치 | 필드 |
|---|---|
| 열 | Borough |
| 행 | Complaint Type |
| 색상 | Borough Type Share, 백분율 |
| 라벨 | Borough Type Share |
| 마크 | 사각형 |
| 필터 | 자치구 유효 여부 True, 차량·주차형 5종 선택 |

## 24 차량 주차 처리시간 비교

| 위치 | 필드 |
|---|---|
| 행 | Complaint Type |
| 열 | AVG(처리시간) |
| 마크 | 막대 |
| 라벨 | AVG(처리시간) |
| 필터 | 처리시간 유효 여부 True, 차량·주차형 5종 선택 |

## 대시보드 4 차량 주차 민원

포함 시트:

```text
22 차량 주차 시간대 히트맵
23 차량 주차 자치구 비율
24 차량 주차 처리시간 비교
```

---

# F. 가설 5: 노숙·공공질서 민원은 Manhattan 중심으로 함께 움직인다

## 연결 Complaint Type

```text
Encampment
Homeless Person Assistance
Non-Emergency Police Matter
Panhandling
Vendor Enforcement
Drug Activity
```

## 가설

노숙·공공질서 관련 민원은 공공공간 이용 밀도가 높은 Manhattan에서 상대적으로 높고, 월별·시간대별 패턴이 서로 연결될 것이다.

## 25 공공질서 월별 패턴

| 위치 | 필드 |
|---|---|
| 열 | 접수 월 |
| 행 | Complaint Type |
| 색상 | 민원 수, COUNTD |
| 마크 | 사각형 |
| 필터 | 공공질서형 6종 선택 |

## 26 공공질서 자치구 비율

| 위치 | 필드 |
|---|---|
| 열 | Borough |
| 행 | Complaint Type |
| 색상 | Borough Type Share |
| 라벨 | Borough Type Share |
| 마크 | 사각형 |
| 필터 | 자치구 유효 여부 True, 공공질서형 6종 선택 |

## 27 공공질서 채널 비교

| 위치 | 필드 |
|---|---|
| 열 | Complaint Type |
| 행 | 민원 수, COUNTD |
| 색상 | Open Data Channel Type |
| 마크 | 누적 막대 |
| 필터 | 공공질서형 6종 선택 |

## 대시보드 5 공공질서 민원

포함 시트:

```text
25 공공질서 월별 패턴
26 공공질서 자치구 비율
27 공공질서 채널 비교
```

---

# G. 가설 6: 위생·폐기물 민원은 공간 집중성과 시간대 편차가 크다

## 연결 Complaint Type

```text
Dirty Condition
Illegal Dumping
Missed Collection
Residential Disposal Complaint
Rodent
Dead Animal
```

## 가설

위생·폐기물 민원은 생활환경과 수거 시스템의 영향을 받기 때문에 특정 자치구에서 상대적으로 높고, 수거 시간대와 민원 접수 시간대가 분리되어 나타날 것이다.

## 28 위생 폐기물 월별 패턴

| 위치 | 필드 |
|---|---|
| 열 | 접수 월 |
| 행 | Complaint Type |
| 색상 | 민원 수, COUNTD |
| 마크 | 사각형 |
| 필터 | 위생·폐기물형 6종 선택 |

## 29 위생 폐기물 시간대 패턴

| 위치 | 필드 |
|---|---|
| 열 | 접수 시간 |
| 행 | Complaint Type |
| 색상 | 민원 수, COUNTD |
| 마크 | 사각형 |
| 필터 | 위생·폐기물형 6종 선택 |

## 30 위생 폐기물 자치구 비율

| 위치 | 필드 |
|---|---|
| 열 | Borough |
| 행 | Complaint Type |
| 색상 | Borough Type Share |
| 라벨 | Borough Type Share |
| 마크 | 사각형 |
| 필터 | 자치구 유효 여부 True, 위생·폐기물형 6종 선택 |

## 대시보드 6 위생 폐기물 민원

포함 시트:

```text
28 위생 폐기물 월별 패턴
29 위생 폐기물 시간대 패턴
30 위생 폐기물 자치구 비율
```

---

# H. 가설 7: 겨울형 민원과 야외활동형 민원은 반대 계절성을 보인다

## 연결 Complaint Type

겨울형:

```text
HEAT/HOT WATER
Snow or Ice
```

야외활동형:

```text
Noise - Street/Sidewalk
Noise - Park
Vendor Enforcement
Rodent
Overgrown Tree/Branches
Damaged Tree
```

## 가설

난방·눈 관련 민원은 겨울철에 증가하고, 소음·공원·나무·위생 관련 민원은 봄~여름철에 증가하여 서로 반대 방향의 월별 패턴을 보일 것이다.

## 31 겨울형 야외형 월별 선그래프

| 위치 | 필드 |
|---|---|
| 열 | 접수 월 |
| 행 | 민원 수, COUNTD |
| 색상 | Complaint Type |
| 마크 | 선 |
| 필터 | 위 연결 유형만 선택 |

## 32 월별 피크 비교 막대

계산 필드:

이름: `피크 월`

```tableau
{ FIXED [Complaint Type] : MAX([Type Month Count]) }
```

실제 피크 월을 직접 표시하기 어려우면, 시트에서는 `접수 월`을 행에 두고 각 유형별 최대 월을 눈으로 확인한다.

| 위치 | 필드 |
|---|---|
| 열 | 접수 월 |
| 행 | Complaint Type |
| 색상 | 민원 수 |
| 마크 | 사각형 |
| 필터 | 겨울형·야외형 유형 선택 |

## 33 HEAT와 야외형 반대 패턴 비교

| 위치 | 필드 |
|---|---|
| 열 | 접수 월 |
| 행 | 민원 수, COUNTD |
| 색상 | Complaint Type |
| 마크 | 선 |
| 필터 | HEAT/HOT WATER, Noise - Street/Sidewalk, Vendor Enforcement, Overgrown Tree/Branches 선택 |

## 대시보드 7 계절성 비교

포함 시트:

```text
31 겨울형 야외형 월별 선그래프
32 월별 피크 비교 막대
33 HEAT와 야외형 반대 패턴 비교
```

설명 문장:

```text
HEAT/HOT WATER는 겨울에 집중되고, Noise - Street/Sidewalk, Vendor Enforcement, Overgrown Tree/Branches 등은 봄~여름에 강해진다. 이는 민원 유형이 계절 환경과 밀접하게 연결되어 있음을 보여준다.
```

---

# I. 가설 8: 민원량이 많은 유형과 처리시간이 긴 유형은 일치하지 않는다

## 가설

민원 행정 부담은 단순 건수만으로 설명되지 않는다. 많이 발생하지만 빠르게 처리되는 민원과, 상대적으로 적어도 오래 걸리는 민원이 구분될 것이다.

## 34 민원량 처리시간 산점도

| 위치 | 필드 |
|---|---|
| 열 | Type Total Count, 측정값, 연속형 |
| 행 | AVG(처리시간), 측정값 평균 |
| 색상 | Borough Gap Ratio 또는 Open Data Channel Type |
| 크기 | Type Total Count |
| 세부 정보 | Complaint Type |
| 라벨 | Complaint Type |
| 마크 | 원 |
| 필터 | 처리시간 유효 여부 True, Type Total Count >= 5000 |

## 35 평균 처리시간 TOP

| 위치 | 필드 |
|---|---|
| 행 | Complaint Type |
| 열 | AVG(처리시간) |
| 마크 | 막대 |
| 라벨 | AVG(처리시간) |
| 필터 | 처리시간 유효 여부 True, Type Total Count >= 5000 |
| 정렬 | 평균 처리시간 내림차순 |

## 36 처리 부담 지수 TOP

| 위치 | 필드 |
|---|---|
| 행 | Complaint Type |
| 열 | 처리 부담 지수 |
| 마크 | 막대 |
| 라벨 | 처리 부담 지수 |
| 필터 | Type Total Count >= 5000 |
| 정렬 | 처리 부담 지수 내림차순 |

## 대시보드 8 민원량과 처리시간

포함 시트:

```text
34 민원량 처리시간 산점도
35 평균 처리시간 TOP
36 처리 부담 지수 TOP
```

설명 문장:

```text
Illegal Parking이나 Noise 계열은 민원량은 많지만 평균 처리시간은 짧은 편이다. 반면 주거 설비, 건축, 도로·보도 관련 민원은 상대적으로 오래 걸린다. 따라서 행정 부담은 발생량과 처리시간을 함께 봐야 한다.
```

---

# J. 최종 후보 선별 및 Density Pulse Map 시트

## 37 월 지역 후보 민원유형

| 위치 | 필드 |
|---|---|
| 행 | Complaint Type |
| 열 | Type Total Count |
| 색상 | 월 지역 후보 여부 |
| 라벨 | Monthly Gap Ratio, Borough Gap Ratio |
| 마크 | 막대 |
| 필터 | 월 지역 후보 여부 = True |
| 정렬 | Type Total Count 내림차순 |

## 38 시간 지역 후보 민원유형

| 위치 | 필드 |
|---|---|
| 행 | Complaint Type |
| 열 | Type Total Count |
| 색상 | 시간 지역 후보 여부 |
| 라벨 | Hourly Gap Ratio, Borough Gap Ratio |
| 마크 | 막대 |
| 필터 | 시간 지역 후보 여부 = True |
| 정렬 | Type Total Count 내림차순 |

## 39 월 시간 지역 격차 산점도

| 위치 | 필드 |
|---|---|
| 열 | Monthly Gap Ratio |
| 행 | Hourly Gap Ratio |
| 색상 | Borough Gap Ratio |
| 크기 | Type Total Count |
| 세부 정보 | Complaint Type |
| 라벨 | Complaint Type |
| 마크 | 원 |
| 필터 | Type Total Count >= 5000 |

기준선:

```text
Monthly Gap Ratio = 5
Hourly Gap Ratio = 6
```

## 40 최종 후보 설명 카드

| 항목 | 설정 |
|---|---|
| 마크 | 텍스트 |
| 텍스트 | 최종 선정 기준과 후보 목록 직접 작성 |

예시 문장:

```text
월별 Density Pulse Map은 월별 격차와 지역보정 격차가 동시에 큰 유형을 사용한다. 시간대별 Density Pulse Map은 시간대별 격차와 지역보정 격차가 동시에 큰 유형을 사용한다.
```

---

## 41 월별 밀도지도 HEAT HOT WATER

| 위치 | 필드 |
|---|---|
| 열 | Longitude, 측정값, 평균 또는 행 단위 |
| 행 | Latitude, 측정값, 평균 또는 행 단위 |
| 마크 | 밀도 Density |
| 필터 1 | 지도 유효 여부 = True |
| 필터 2 | Complaint Type = HEAT/HOT WATER |
| 페이지 또는 필터 | 접수 월 |

주의:

```text
분석 → 측정값 집계 체크 해제
```

## 42 월별 밀도지도 Snow or Ice

| 위치 | 필드 |
|---|---|
| 열 | Longitude |
| 행 | Latitude |
| 마크 | 밀도 Density |
| 필터 | 지도 유효 여부 True, Complaint Type = Snow or Ice |
| 페이지 또는 필터 | 접수 월 |

페이지가 스킵되면 `Tattooing`을 보정용으로 같이 넣거나, 접수 월 파라미터를 사용한다.

## 43 월별 밀도지도 Overgrown Tree Branches

| 위치 | 필드 |
|---|---|
| 열 | Longitude |
| 행 | Latitude |
| 마크 | 밀도 Density |
| 필터 | 지도 유효 여부 True, Complaint Type = Overgrown Tree/Branches |
| 페이지 또는 필터 | 접수 월 |

## 44 월별 밀도지도 Encampment

| 위치 | 필드 |
|---|---|
| 열 | Longitude |
| 행 | Latitude |
| 마크 | 밀도 Density |
| 필터 | 지도 유효 여부 True, Complaint Type = Encampment |
| 페이지 또는 필터 | 접수 월 |

## 45 시간대별 밀도지도 Illegal Parking

| 위치 | 필드 |
|---|---|
| 열 | Longitude |
| 행 | Latitude |
| 마크 | 밀도 Density |
| 필터 | 지도 유효 여부 True, Complaint Type = Illegal Parking |
| 페이지 또는 필터 | 접수 시간 |

## 46 시간대별 밀도지도 Noise Residential

| 위치 | 필드 |
|---|---|
| 열 | Longitude |
| 행 | Latitude |
| 마크 | 밀도 Density |
| 필터 | 지도 유효 여부 True, Complaint Type = Noise - Residential |
| 페이지 또는 필터 | 접수 시간 |

## 47 시간대별 밀도지도 Noise Street Sidewalk

| 위치 | 필드 |
|---|---|
| 열 | Longitude |
| 행 | Latitude |
| 마크 | 밀도 Density |
| 필터 | 지도 유효 여부 True, Complaint Type = Noise - Street/Sidewalk |
| 페이지 또는 필터 | 접수 시간 |

## 48 시간대별 밀도지도 Missed Collection

| 위치 | 필드 |
|---|---|
| 열 | Longitude |
| 행 | Latitude |
| 마크 | 밀도 Density |
| 필터 | 지도 유효 여부 True, Complaint Type = Missed Collection |
| 페이지 또는 필터 | 접수 시간 |

---

# K. 최종 대시보드 구성

## 대시보드 9 월별 Density Pulse Map

포함 시트:

```text
41 월별 밀도지도 HEAT HOT WATER
42 월별 밀도지도 Snow or Ice
43 월별 밀도지도 Overgrown Tree Branches
44 월별 밀도지도 Encampment
```

권장 크기:

```text
1600 × 900 또는 1920 × 1080
```

오른쪽 컨트롤:

```text
접수 월 페이지 컨트롤 또는 선택 월 파라미터
Complaint Type 설명 카드
```

## 대시보드 10 시간대별 Density Pulse Map

포함 시트:

```text
45 시간대별 밀도지도 Illegal Parking
46 시간대별 밀도지도 Noise Residential
47 시간대별 밀도지도 Noise Street Sidewalk
48 시간대별 밀도지도 Missed Collection
```

오른쪽 컨트롤:

```text
접수 시간 페이지 컨트롤 또는 선택 시간 파라미터
```

## 대시보드 11 최종 결론 대시보드

포함 시트:

```text
37 월 지역 후보 민원유형
38 시간 지역 후보 민원유형
39 월 시간 지역 격차 산점도
40 최종 후보 설명 카드
```

결론 문장:

```text
가설 검증 결과, NYC 311 민원은 유형별로 시간성, 계절성, 지역성, 접수채널, 처리시간에서 뚜렷한 차이를 보였다. 따라서 단순 민원량 지도보다, Complaint Type별 시간·월별 Density Pulse Map이 도시 민원의 변화를 더 효과적으로 보여준다.
```

---

# L. PPT 발표 흐름

## 1장 문제의식

```text
NYC 311 민원은 단순히 어디서 많이 발생했는가보다, 어떤 민원이 언제·어디서·어떤 방식으로 발생했는가를 함께 봐야 한다.
```

## 2장 데이터 구조

사용 시트:

```text
01 데이터 원본 요약 카드
02 분석 가능 필드 구조
03 월별 전체 민원 추세
```

## 3장 상위 민원 집중

사용 대시보드:

```text
대시보드 1 민원 집중 구조
```

## 4장 소음 민원 리듬

사용 대시보드:

```text
대시보드 2 소음 민원 리듬
```

## 5장 주거 설비 민원

사용 대시보드:

```text
대시보드 3 주거 설비 민원 구조
```

## 6장 차량·주차 민원

사용 대시보드:

```text
대시보드 4 차량 주차 민원
```

## 7장 공공질서·위생 민원

사용 대시보드:

```text
대시보드 5 공공질서 민원
대시보드 6 위생 폐기물 민원
```

## 8장 계절성 검증

사용 대시보드:

```text
대시보드 7 계절성 비교
```

## 9장 처리시간 분석

사용 대시보드:

```text
대시보드 8 민원량과 처리시간
```

## 10장 최종 Pulse Map

사용 대시보드:

```text
대시보드 9 월별 Density Pulse Map
대시보드 10 시간대별 Density Pulse Map
```

## 11장 결론

사용 대시보드:

```text
대시보드 11 최종 결론 대시보드
```

---

# M. 최종 제출용 해석 문장

```text
본 프로젝트는 NYC 311 민원을 단순 발생 건수로만 비교하지 않고, Complaint Type별 시간성, 계절성, 지역성, 접수채널, 처리시간을 함께 분석하였다. 먼저 상위 소수 민원유형이 전체 민원의 큰 비중을 차지함을 확인하고, 이후 소음, 주거 설비, 차량·주차, 공공질서, 위생·폐기물 등 유사한 Complaint Type을 묶어 월별·시간대별·자치구별 패턴을 검증하였다. 분석 결과 HEAT/HOT WATER는 겨울철과 Bronx에서 강하게 나타났고, 소음 및 야외활동형 민원은 밤 시간대와 봄·여름철에 강해지는 경향을 보였다. 또한 민원 발생량이 많은 유형과 평균 처리시간이 긴 유형이 일치하지 않아, 행정 부담을 판단할 때 민원량과 처리시간을 함께 고려해야 함을 확인하였다. 최종적으로 월별 격차, 시간대별 격차, 지역보정 격차가 큰 민원유형을 선별하여 Density Pulse Map으로 시각화함으로써, 도시 민원이 시간과 공간 속에서 어떻게 변화하는지 보여 주었다.
```

---

# N. 작업 우선순위

시간이 부족하면 아래 순서로 만든다.

```text
필수 1순위:
01, 03, 07, 10, 13, 16, 19, 22, 25, 28, 31, 34, 37, 38, 39, 41~48

필수 대시보드:
대시보드 1, 2, 3, 7, 8, 9, 10, 11

여유 있을 때 추가:
04, 05, 06, 08, 09, 11, 12, 14, 15, 18, 21, 24, 27, 30, 35, 36
```

최소 제출형은 약 25개 시트, 확장 제출형은 48개 시트로 구성한다.
