# NYC 311 2025 Tableau 가설 검증형 시각화 제작 계획서

## 0. 프로젝트 방향

이 프로젝트는 NYC 311 민원 데이터를 단순히 지도에 찍는 방식에서 끝내지 않고, **민원유형의 발생량, 시간성, 계절성, 지역성, 접수채널, 처리시간**을 단계적으로 검증한 뒤 최종적으로 **City Pulse Map / Density Pulse Map**으로 연결하는 구조로 진행한다.

전체 흐름은 다음과 같다.

```text
데이터 구조 확인
→ 가설 설정
→ 가설별 검증 시트 제작
→ 대시보드에서 가설 설명
→ 최종 펄스맵 후보 선정
→ 월별·시간대별 밀도지도 제작
```

분석 결과는 반드시 다음 문장 구조로 발표한다.

```text
가설: ○○일 것이다.
검증: ○○ 시트와 ○○ 시트를 통해 확인하였다.
결과: 그래프상 ○○ 패턴이 나타났으므로 가설은 지지된다 / 부분적으로 지지된다.
활용: 따라서 이 유형은 최종 Density Pulse Map 후보로 적합하다 / 보조 분석으로 활용한다.
```

---

## 1. 데이터 재확인 요약

전처리 후 분석용 데이터는 다음 기준으로 사용한다.

| 항목 | 값 |
|---|---:|
| 원본 행 수 | 3,655,001 |
| 전처리 후 유지 행 수 | 3,654,087 |
| 제거 행 수 | 914 |
| 유지 컬럼 수 | 9개 |
| 분석 연도 | 2025년 |
| 핵심 ID | `Unique Key` |
| 시간 기준 | `Created Date` |
| 공간 기준 | `Borough`, `Latitude`, `Longitude` |
| 유형 기준 | `Complaint Type` |

제거된 914건은 대부분 `Closed Date < Created Date`처럼 처리시간이 음수로 계산되는 비정상 행이다. `Closed Date` 결측 행은 미처리 또는 진행 중 민원일 수 있으므로 삭제하지 않고, 처리시간 분석에서만 제외한다.

---

## 2. 데이터에서 확인된 주요 연결 관계

아래 관계는 실제 집계값을 확인한 뒤 가설로 확장하기 좋은 조합이다. 단, 상관관계는 두 민원유형이 함께 움직인다는 뜻이며, 원인과 결과를 직접 증명하는 것은 아니다.

### 2.1 주거 설비·주택 유지보수 계열

일별 발생 패턴에서 다음 유형들이 강하게 함께 움직였다.

| 연결되는 Complaint Type | 확인된 관계 |
|---|---|
| `PAINT/PLASTER` ↔ `FLOORING/STAIRS` | 일별 상관 약 0.929 |
| `UNSANITARY CONDITION` ↔ `PAINT/PLASTER` | 일별 상관 약 0.906 |
| `DOOR/WINDOW` ↔ `GENERAL` | 일별 상관 약 0.891 |
| `PLUMBING` ↔ `ELECTRIC` | 일별 상관 약 0.809 |

해석: 주택 내부 유지보수 민원은 서로 독립된 문제가 아니라, 노후 주거환경 문제로 함께 나타날 가능성이 있다.

### 2.2 소음 계열

| 연결되는 Complaint Type | 확인된 관계 |
|---|---|
| `Noise - Street/Sidewalk` ↔ `Noise - Park` | 일별 상관 약 0.926 |
| `Noise - Street/Sidewalk` ↔ `Noise - Vehicle` | 일별 상관 약 0.849 |

해석: 소음 민원은 유형이 세분화되어 있지만, 도시 활동 시간대와 야간 생활권의 영향을 함께 받을 가능성이 있다.

### 2.3 차량·주차 계열

| 연결되는 Complaint Type | 확인된 관계 |
|---|---|
| `Abandoned Vehicle` ↔ `Derelict Vehicles` | 일별 상관 약 0.857 |
| `Illegal Parking`, `Blocked Driveway`, `Abandoned Vehicle` | 모두 상위권 차량 관련 민원 |

해석: 주차, 방치차량, 진입로 차단은 모두 도로·차량 공간의 사용 문제로 묶어 볼 수 있다.

### 2.4 공공질서·위생 계열

| 연결되는 Complaint Type | 확인된 관계 |
|---|---|
| `Encampment` ↔ `Homeless Person Assistance` | 일별 상관 약 0.800, 월별 상관 약 0.974 |
| `Dirty Condition` ↔ `Illegal Dumping` | 일별 상관 약 0.821 |

해석: 공공공간의 체감 질서, 위생, 지원 요청이 특정 지역과 시기에 함께 증가할 수 있다.

### 2.5 계절성이 반대로 나타나는 유형

| 반대로 움직이는 Complaint Type | 확인된 관계 |
|---|---|
| `HEAT/HOT WATER` ↔ `Noise - Street/Sidewalk` | 월별 상관 약 -0.902 |
| `HEAT/HOT WATER` ↔ `Illegal Dumping` | 월별 상관 약 -0.909 |
| `HEAT/HOT WATER` ↔ `Rodent` | 월별 상관 약 -0.868 |
| `HEAT/HOT WATER` ↔ `Dirty Condition` | 월별 상관 약 -0.857 |

해석: 난방·온수 민원은 겨울형 민원이고, 야외 활동·위생·소음 민원은 상대적으로 따뜻한 시기에 증가하는 경향을 보인다.

---

## 3. Tableau 기본 계산 필드

아래 계산 필드는 먼저 만들어 둔다.

### 3.1 민원 수

이름: `민원 수`

```tableau
COUNTD([Unique Key])
```

| 설정 | 값 |
|---|---|
| 역할 | 측정값 |
| 집계 | 고유 카운트 |
| 사용 목적 | 모든 민원량 그래프 |

---

### 3.2 접수 월

이름: `접수 월`

```tableau
DATEPART('month', [Created Date])
```

| 설정 | 값 |
|---|---|
| 역할 | 차원형 |
| 형태 | 불연속형 |
| 표시 | 1~12 |

---

### 3.3 접수 시간

이름: `접수 시간`

```tableau
DATEPART('hour', [Created Date])
```

| 설정 | 값 |
|---|---|
| 역할 | 차원형 |
| 형태 | 불연속형 |
| 표시 | 0~23 |

---

### 3.4 접수 요일

이름: `접수 요일`

```tableau
DATENAME('weekday', [Created Date])
```

| 설정 | 값 |
|---|---|
| 역할 | 차원형 |
| 형태 | 불연속형 |

---

### 3.5 접수 요일 순서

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

| 설정 | 값 |
|---|---|
| 역할 | 차원형 |
| 형태 | 불연속형 |
| 사용 | 요일 정렬 |

---

### 3.6 주말 여부

이름: `주말 여부`

```tableau
IF DATENAME('weekday', [Created Date]) IN ('Saturday', 'Sunday') THEN
    '주말'
ELSE
    '평일'
END
```

| 설정 | 값 |
|---|---|
| 역할 | 차원형 |
| 형태 | 불연속형 |

---

### 3.7 처리시간

이름: `처리시간`

```tableau
DATEDIFF('minute', [Created Date], [Closed Date]) / 60.0
```

| 설정 | 값 |
|---|---|
| 역할 | 측정값 |
| 형태 | 연속형 |
| 집계 | 평균, 중앙값, 합계 등 목적에 따라 변경 |
| 단위 | 시간 |

---

### 3.8 처리시간 유효 여부

이름: `처리시간 유효 여부`

```tableau
NOT ISNULL([처리시간])
```

| 설정 | 값 |
|---|---|
| 역할 | 차원형 |
| 형태 | 불연속형 |
| 필터 | True |

---

### 3.9 자치구 유효 여부

이름: `자치구 유효 여부`

```tableau
UPPER([Borough]) <> 'UNSPECIFIED'
```

| 설정 | 값 |
|---|---|
| 역할 | 차원형 |
| 형태 | 불연속형 |
| 필터 | True |

---

### 3.10 지도 유효 여부

이름: `지도 유효 여부`

```tableau
NOT ISNULL([Latitude])
AND NOT ISNULL([Longitude])
AND UPPER([Borough]) <> 'UNSPECIFIED'
```

| 설정 | 값 |
|---|---|
| 역할 | 차원형 |
| 형태 | 불연속형 |
| 필터 | True |

---

## 4. 가설 검증용 계산 필드

### 4.1 유형별 전체 민원 수

이름: `Type Total Count`

```tableau
{ FIXED [Complaint Type] : COUNTD([Unique Key]) }
```

| 설정 | 값 |
|---|---|
| 역할 | 측정값 |
| 집계 | 최소값 또는 평균값 사용 가능 |
| 의미 | Complaint Type별 연간 총 민원 수 |

---

### 4.2 유형·월별 민원 수

이름: `Type Month Count`

```tableau
{ FIXED [Complaint Type], [접수 월] : COUNTD([Unique Key]) }
```

---

### 4.3 월별 최대·최소·격차율

이름: `Type Month Max`

```tableau
{ FIXED [Complaint Type] : MAX([Type Month Count]) }
```

이름: `Type Month Min`

```tableau
{ FIXED [Complaint Type] : MIN([Type Month Count]) }
```

이름: `Monthly Gap Ratio`

```tableau
IF [Type Month Min] > 0 THEN
    [Type Month Max] / [Type Month Min]
END
```

| 필드 | 역할 | 의미 |
|---|---|---|
| `Type Month Max` | 측정값 | 가장 많은 월의 건수 |
| `Type Month Min` | 측정값 | 가장 적은 월의 건수 |
| `Monthly Gap Ratio` | 측정값 | 월별 집중도 |

---

### 4.4 유형·시간대별 민원 수

이름: `Type Hour Count`

```tableau
{ FIXED [Complaint Type], [접수 시간] : COUNTD([Unique Key]) }
```

---

### 4.5 시간대별 최대·최소·격차율

이름: `Type Hour Max`

```tableau
{ FIXED [Complaint Type] : MAX([Type Hour Count]) }
```

이름: `Type Hour Min`

```tableau
{ FIXED [Complaint Type] : MIN([Type Hour Count]) }
```

이름: `Hourly Gap Ratio`

```tableau
IF [Type Hour Min] > 0 THEN
    [Type Hour Max] / [Type Hour Min]
END
```

---

### 4.6 자치구 보정 비율

이름: `Borough Total Count`

```tableau
{ FIXED [Borough] :
    COUNTD(
        IF [자치구 유효 여부] THEN [Unique Key] END
    )
}
```

이름: `Type Borough Count`

```tableau
{ FIXED [Complaint Type], [Borough] :
    COUNTD(
        IF [자치구 유효 여부] THEN [Unique Key] END
    )
}
```

이름: `Borough Type Share`

```tableau
IF [Borough Total Count] > 0 THEN
    [Type Borough Count] / [Borough Total Count]
END
```

---

### 4.7 자치구 보정 격차율

이름: `Borough Type Share Max`

```tableau
{ FIXED [Complaint Type] : MAX([Borough Type Share]) }
```

이름: `Borough Type Share Min`

```tableau
{ FIXED [Complaint Type] : MIN([Borough Type Share]) }
```

이름: `Borough Gap Ratio`

```tableau
IF [Borough Type Share Min] > 0 THEN
    [Borough Type Share Max] / [Borough Type Share Min]
END
```

---

### 4.8 접수채널 비율

이름: `온라인 비율`

```tableau
COUNTD(IF [Open Data Channel Type] = 'ONLINE' THEN [Unique Key] END)
/
COUNTD([Unique Key])
```

이름: `전화 비율`

```tableau
COUNTD(IF [Open Data Channel Type] = 'PHONE' THEN [Unique Key] END)
/
COUNTD([Unique Key])
```

이름: `모바일 비율`

```tableau
COUNTD(IF [Open Data Channel Type] = 'MOBILE' THEN [Unique Key] END)
/
COUNTD([Unique Key])
```

| 설정 | 값 |
|---|---|
| 역할 | 측정값 |
| 숫자 형식 | 백분율 |
| 집계 | 계산식 자체가 집계식 |

---

### 4.9 Complaint Type 묶음

이름: `민원 묶음`

```tableau
IF CONTAINS([Complaint Type], 'Noise') THEN '소음'
ELSEIF [Complaint Type] IN ('Illegal Parking', 'Blocked Driveway', 'Abandoned Vehicle', 'Derelict Vehicles', 'Noise - Vehicle') THEN '차량·주차'
ELSEIF [Complaint Type] IN ('HEAT/HOT WATER', 'PLUMBING', 'WATER LEAK', 'PAINT/PLASTER', 'UNSANITARY CONDITION', 'DOOR/WINDOW', 'ELECTRIC', 'GENERAL', 'APPLIANCE', 'FLOORING/STAIRS') THEN '주거 설비'
ELSEIF [Complaint Type] IN ('Encampment', 'Homeless Person Assistance', 'Drug Activity', 'Vendor Enforcement', 'Non-Emergency Police Matter') THEN '공공질서'
ELSEIF [Complaint Type] IN ('Dirty Condition', 'Illegal Dumping', 'Missed Collection', 'Rodent') THEN '위생·수거'
ELSEIF [Complaint Type] IN ('Street Condition', 'Street Light Condition', 'Traffic Signal Condition', 'Water System', 'Sewer', 'Damaged Tree', 'Sidewalk Condition') THEN '도시 인프라'
ELSE '기타'
END
```

| 설정 | 값 |
|---|---|
| 역할 | 차원형 |
| 형태 | 불연속형 |
| 목적 | 가설별 유형 묶음 비교 |

---

### 4.10 최종 후보 필드

이름: `시간 지역 후보 여부`

```tableau
[Type Total Count] >= 20000
AND [Hourly Gap Ratio] >= 3
AND [Borough Gap Ratio] >= 3
```

이름: `월 지역 후보 여부`

```tableau
[Type Total Count] >= 20000
AND [Monthly Gap Ratio] >= 2
AND [Borough Gap Ratio] >= 3
```

이름: `펄스맵 후보 구분`

```tableau
IF [시간 지역 후보 여부]
AND [월 지역 후보 여부] THEN
    '월·시간·지역 후보'
ELSEIF [시간 지역 후보 여부] THEN
    '시간·지역 후보'
ELSEIF [월 지역 후보 여부] THEN
    '월·지역 후보'
ELSE
    '후보 제외'
END
```

| 필드 | 역할 | 필터 사용 |
|---|---|---|
| `시간 지역 후보 여부` | 차원형 | True |
| `월 지역 후보 여부` | 차원형 | True |
| `펄스맵 후보 구분` | 차원형 | 색상 또는 필터 |

---

## 5. 가설 설정

### 가설 1. 민원은 소수의 상위 Complaint Type에 집중되어 있을 것이다.

검증 목적: 전체 민원이 고르게 분포하는지, 아니면 일부 유형에 집중되는지 확인한다.

대표 유형: `Illegal Parking`, `Noise - Residential`, `HEAT/HOT WATER`, `Noise - Street/Sidewalk`, `Blocked Driveway`

---

### 가설 2. 소음 민원은 시간대와 주말 여부에 민감하게 반응할 것이다.

검증 목적: 소음 민원이 야간 또는 주말에 더 강하게 나타나는지 확인한다.

대표 유형: `Noise - Residential`, `Noise - Street/Sidewalk`, `Noise - Commercial`, `Noise - Vehicle`, `Noise - Park`

---

### 가설 3. 차량·주차 민원은 특정 자치구와 특정 시간대에 집중될 것이다.

검증 목적: 차량 관련 민원이 단순히 전체 건수가 많은 것이 아니라, 지역 보정 후에도 특정 자치구에 치우치는지 확인한다.

대표 유형: `Illegal Parking`, `Blocked Driveway`, `Abandoned Vehicle`, `Derelict Vehicles`

---

### 가설 4. 주거 설비 민원은 서로 함께 움직이며, 특정 자치구에 집중될 것이다.

검증 목적: 주택 내부 유지보수 민원이 하나의 생활환경 문제로 묶이는지 확인한다.

대표 유형: `HEAT/HOT WATER`, `PLUMBING`, `WATER LEAK`, `PAINT/PLASTER`, `UNSANITARY CONDITION`, `DOOR/WINDOW`, `ELECTRIC`

---

### 가설 5. 공공질서·위생 민원은 공공공간의 체감 문제로 함께 나타날 것이다.

검증 목적: Encampment, Homeless Person Assistance, Dirty Condition, Illegal Dumping이 월별·지역별로 연결되는지 확인한다.

대표 유형: `Encampment`, `Homeless Person Assistance`, `Dirty Condition`, `Illegal Dumping`, `Missed Collection`, `Rodent`

---

### 가설 6. 겨울형 민원과 야외활동형 민원은 반대 계절성을 보일 것이다.

검증 목적: `HEAT/HOT WATER`와 소음·위생·야외 민원이 월별로 반대로 움직이는지 확인한다.

대표 유형: `HEAT/HOT WATER`, `Noise - Street/Sidewalk`, `Rodent`, `Dirty Condition`, `Illegal Dumping`, `Damaged Tree`

---

### 가설 7. 민원유형에 따라 접수채널이 다르게 선택될 것이다.

검증 목적: 민원유형별로 온라인, 전화, 모바일 신고 비율이 달라지는지 확인한다.

예상: `Missed Collection`은 온라인 비율이 높고, `Water System`, `Damaged Tree`, `Rodent` 등은 전화 비율이 상대적으로 높을 수 있다.

---

### 가설 8. 많이 발생하는 민원과 오래 걸리는 민원은 일치하지 않을 것이다.

검증 목적: 행정 부담을 단순 건수가 아니라 처리시간과 함께 평가한다.

예상: `Illegal Parking`, `Noise - Residential`은 건수는 많지만 평균 처리시간은 짧고, `Building/Use`, `Elevator`, `Damaged Tree`, `주거 설비 계열`은 처리시간이 길 수 있다.

---

## 6. 시트 제작 목록

총 26개 시트로 구성한다.

| 구분 | 시트 번호 | 목적 |
|---|---:|---|
| 데이터 구조 | 01~06 | 데이터 규모, 분포, 기본 구조 설명 |
| 가설 검증 | 07~22 | 8개 가설을 그래프 2개씩 검증 |
| 최종 시각화 | 23~26 | 후보 선별 및 Density Pulse Map 제작 |

---

# 7. 데이터 구조 시트

## 01 데이터 규모 요약

### 목적

전체 데이터의 규모와 분석 가능 범위를 한눈에 보여준다.

### Tableau 조작

| 위치 | 넣을 필드 | 형태 |
|---|---|---|
| 텍스트 | `민원 수` | 측정값 / 고유 카운트 |
| 텍스트 | `COUNTD(Complaint Type)` | 측정값 / 고유 카운트 |
| 텍스트 | `COUNTD(Borough)` | 측정값 / 고유 카운트 |
| 텍스트 | `MIN(Created Date)` | 측정값 / 최소값 |
| 텍스트 | `MAX(Created Date)` | 측정값 / 최대값 |

### 권장 형태

텍스트 KPI 카드 4~5개를 만든다.

```text
총 민원 수
Complaint Type 수
자치구 수
분석 기간
처리시간 유효 민원 수
```

---

## 02 분석 가능 데이터 현황

### 목적

좌표, 자치구, 처리시간이 분석 가능한 비율을 설명한다.

### Tableau 조작

| 위치 | 넣을 필드 | 형태 |
|---|---|---|
| 행 | `지도 유효 여부` | 차원형 / 불연속형 |
| 열 | `민원 수` | 측정값 / 고유 카운트 |
| 색상 | `지도 유효 여부` | 차원형 |
| 라벨 | `민원 수` | 측정값 |
| 마크 | 막대 | - |

같은 방식으로 `처리시간 유효 여부`, `자치구 유효 여부`도 복제해서 만들 수 있다.

---

## 03 전체 월별 민원 추세

### 목적

2025년 전체 민원량이 월별로 어떻게 변하는지 확인한다.

### Tableau 조작

| 위치 | 넣을 필드 | 형태 |
|---|---|---|
| 열 | `접수 월` | 차원형 / 불연속형 |
| 행 | `민원 수` | 측정값 / 고유 카운트 |
| 라벨 | `민원 수` | 측정값 |
| 마크 | 선 또는 막대 | - |

### 해석

전체 민원량의 계절성 또는 특정 월의 증가를 먼저 보여준다.

---

## 04 전체 시간대별 민원 분포

### 목적

하루 중 민원이 집중되는 시간대를 확인한다.

### Tableau 조작

| 위치 | 넣을 필드 | 형태 |
|---|---|---|
| 열 | `접수 시간` | 차원형 / 불연속형 |
| 행 | `민원 수` | 측정값 / 고유 카운트 |
| 라벨 | `민원 수` | 측정값 |
| 마크 | 막대 | - |

---

## 05 자치구별 전체 민원 분포

### 목적

자치구별 전체 민원량 차이를 확인한다.

### Tableau 조작

| 위치 | 넣을 필드 | 형태 |
|---|---|---|
| 행 | `Borough` | 차원형 / 불연속형 |
| 열 | `민원 수` | 측정값 / 고유 카운트 |
| 색상 | `Borough` | 차원형 |
| 라벨 | `민원 수` | 측정값 |
| 필터 | `자치구 유효 여부 = True` | 차원형 |
| 마크 | 막대 | - |

---

## 06 전체 민원 밀도 지도

### 목적

전체 민원의 공간 분포를 보여준다.

### Tableau 조작

| 위치 | 넣을 필드 | 형태 |
|---|---|---|
| 열 | `Longitude` | 측정값 / 평균 또는 원자료 좌표 |
| 행 | `Latitude` | 측정값 / 평균 또는 원자료 좌표 |
| 색상 | `민원 수` | 측정값 |
| 필터 | `지도 유효 여부 = True` | 차원형 |
| 마크 | 밀도 | Density |

### 필수 확인

점이 하나만 보이면 다음을 끈다.

```text
분석 → 측정값 집계 → 체크 해제
```

---

# 8. 가설 검증 시트

## 07 상위 민원유형 집중도

### 연결 가설

가설 1. 민원은 소수의 상위 Complaint Type에 집중되어 있을 것이다.

### Tableau 조작

| 위치 | 넣을 필드 | 형태 |
|---|---|---|
| 행 | `Complaint Type` | 차원형 / 불연속형 |
| 열 | `민원 수` | 측정값 / 고유 카운트 |
| 라벨 | `민원 수` | 측정값 |
| 필터 | `Complaint Type Top 10` | 차원형 필터 |
| 마크 | 막대 | - |

### Top 10 필터

```text
Complaint Type 필터
→ Top
→ By field
→ Top 10 by 민원 수
```

### 해석 문장

상위 민원유형이 전체 민원의 핵심 비중을 차지하므로, 이후 분석은 상위 유형과 변동성이 큰 유형을 중심으로 진행한다.

---

## 08 상위 민원유형 누적 비중

### 연결 가설

가설 1 보조 검증.

### Tableau 조작

| 위치 | 넣을 필드 | 형태 |
|---|---|---|
| 열 | `Complaint Type` | 차원형 / 불연속형 |
| 행 | `민원 수` | 측정값 / 고유 카운트 |
| 라벨 | `민원 수` | 측정값 |
| 필터 | `Complaint Type Top 20` | 차원형 필터 |
| 마크 | 막대 | - |

### 누적 비중 추가 방법

`민원 수`를 행에 하나 더 복제한 뒤, 두 번째 `민원 수`에 다음을 적용한다.

```text
퀵 테이블 계산
→ 누계
```

그다음 다시:

```text
퀵 테이블 계산
→ 구성 비율
```

### 해석 문장

상위 10~20개 유형의 누적 비중을 보면 민원이 긴 꼬리 구조를 가지는지 확인할 수 있다.

---

## 09 소음유형 시간대 히트맵

### 연결 가설

가설 2. 소음 민원은 시간대와 주말 여부에 민감하게 반응할 것이다.

### Tableau 조작

| 위치 | 넣을 필드 | 형태 |
|---|---|---|
| 열 | `접수 시간` | 차원형 / 불연속형 |
| 행 | `Complaint Type` | 차원형 / 불연속형 |
| 색상 | `민원 수` | 측정값 / 고유 카운트 |
| 라벨 | `민원 수` | 측정값 / 선택 |
| 필터 | `민원 묶음 = 소음` | 차원형 필터 |
| 마크 | 사각형 | Heatmap |

### 해석 문장

소음 민원별로 강하게 나타나는 시간대가 다르면, 소음 민원은 단일한 문제가 아니라 생활공간과 활동시간에 따라 달라지는 문제로 볼 수 있다.

---

## 10 소음유형 평일·주말 비교

### 연결 가설

가설 2 보조 검증.

### Tableau 조작

| 위치 | 넣을 필드 | 형태 |
|---|---|---|
| 열 | `주말 여부` | 차원형 / 불연속형 |
| 행 | `민원 수` | 측정값 / 고유 카운트 |
| 색상 | `Complaint Type` | 차원형 |
| 라벨 | `민원 수` | 측정값 |
| 필터 | `민원 묶음 = 소음` | 차원형 필터 |
| 마크 | 막대 | 나란한 막대 또는 누적 막대 |

### 선택 조작

막대가 누적되어 보이면:

```text
분석 → 마크 쌓기 → 끄기
```

### 해석 문장

주말에 특정 소음유형이 증가하면, 소음 민원은 업무 시간보다 생활 시간의 영향을 받는다고 설명할 수 있다.

---

## 11 차량 주차 민원유형 비교

### 연결 가설

가설 3. 차량·주차 민원은 특정 자치구와 특정 시간대에 집중될 것이다.

### Tableau 조작

| 위치 | 넣을 필드 | 형태 |
|---|---|---|
| 행 | `Complaint Type` | 차원형 / 불연속형 |
| 열 | `민원 수` | 측정값 / 고유 카운트 |
| 색상 | `Complaint Type` | 차원형 |
| 라벨 | `민원 수` | 측정값 |
| 필터 | `민원 묶음 = 차량·주차` | 차원형 필터 |
| 마크 | 막대 | - |

### 해석 문장

차량·주차 계열에서 `Illegal Parking`, `Blocked Driveway`, `Abandoned Vehicle` 등 어떤 유형이 핵심 비중을 차지하는지 확인한다.

---

## 12 차량 주차 자치구 비율 히트맵

### 연결 가설

가설 3 보조 검증.

### Tableau 조작

| 위치 | 넣을 필드 | 형태 |
|---|---|---|
| 열 | `Borough` | 차원형 / 불연속형 |
| 행 | `Complaint Type` | 차원형 / 불연속형 |
| 색상 | `Borough Type Share` | 측정값 / 비율 |
| 라벨 | `Borough Type Share` | 측정값 / 백분율 |
| 필터 1 | `자치구 유효 여부 = True` | 차원형 |
| 필터 2 | `민원 묶음 = 차량·주차` | 차원형 |
| 마크 | 사각형 | Heatmap |

### 숫자 형식

`Borough Type Share`는 백분율, 소수점 1~2자리.

### 해석 문장

단순 건수 대신 자치구 내 비율을 비교하면, 차량·주차 민원이 어느 자치구에서 상대적으로 더 중요한 문제인지 확인할 수 있다.

---

## 13 주거 설비 월별 패턴

### 연결 가설

가설 4. 주거 설비 민원은 서로 함께 움직이며, 특정 자치구에 집중될 것이다.

### Tableau 조작

| 위치 | 넣을 필드 | 형태 |
|---|---|---|
| 열 | `접수 월` | 차원형 / 불연속형 |
| 행 | `민원 수` | 측정값 / 고유 카운트 |
| 색상 | `Complaint Type` | 차원형 |
| 필터 | `민원 묶음 = 주거 설비` | 차원형 |
| 마크 | 선 | Line |

### 추천 표시 유형

`HEAT/HOT WATER`가 너무 커서 나머지 선이 눌리면, `Complaint Type` 필터에서 4~6개만 선택한다.

추천 선택:

```text
HEAT/HOT WATER
PLUMBING
WATER LEAK
PAINT/PLASTER
UNSANITARY CONDITION
DOOR/WINDOW
```

### 해석 문장

주거 설비 민원은 월별로 함께 증가하거나 감소하는지, 특히 겨울철 난방·온수 민원이 다른 유형과 다른 패턴을 보이는지 확인한다.

---

## 14 주거 설비 자치구 비율

### 연결 가설

가설 4 보조 검증.

### Tableau 조작

| 위치 | 넣을 필드 | 형태 |
|---|---|---|
| 열 | `Borough` | 차원형 / 불연속형 |
| 행 | `Complaint Type` | 차원형 / 불연속형 |
| 색상 | `Borough Type Share` | 측정값 / 비율 |
| 라벨 | `Borough Type Share` | 측정값 / 백분율 |
| 필터 1 | `자치구 유효 여부 = True` | 차원형 |
| 필터 2 | `민원 묶음 = 주거 설비` | 차원형 |
| 마크 | 사각형 | Heatmap |

### 해석 문장

주거 설비 민원은 특정 자치구에서 높은 비율을 보이며, 이는 단순한 전체 민원량 차이가 아니라 지역별 주거환경 차이와 연결해 해석할 수 있다.

---

## 15 공공질서 위생 월별 패턴

### 연결 가설

가설 5. 공공질서·위생 민원은 공공공간의 체감 문제로 함께 나타날 것이다.

### Tableau 조작

| 위치 | 넣을 필드 | 형태 |
|---|---|---|
| 열 | `접수 월` | 차원형 / 불연속형 |
| 행 | `민원 수` | 측정값 / 고유 카운트 |
| 색상 | `Complaint Type` | 차원형 |
| 필터 | `Complaint Type`에서 대표 유형 선택 | 차원형 |
| 마크 | 선 | Line |

### 추천 선택 유형

```text
Encampment
Homeless Person Assistance
Dirty Condition
Illegal Dumping
Missed Collection
Rodent
```

### 해석 문장

공공질서·위생 민원이 비슷한 월별 흐름을 보이면, 공공공간의 체감 문제들이 함께 움직인다고 해석할 수 있다.

---

## 16 공공질서 위생 지역 집중도

### 연결 가설

가설 5 보조 검증.

### Tableau 조작

| 위치 | 넣을 필드 | 형태 |
|---|---|---|
| 열 | `Borough` | 차원형 / 불연속형 |
| 행 | `Complaint Type` | 차원형 / 불연속형 |
| 색상 | `Borough Type Share` | 측정값 / 비율 |
| 라벨 | `Borough Type Share` | 측정값 / 백분율 |
| 필터 1 | `자치구 유효 여부 = True` | 차원형 |
| 필터 2 | 대표 공공질서·위생 유형 선택 | 차원형 |
| 마크 | 사각형 | Heatmap |

### 해석 문장

공공질서·위생 민원은 특정 자치구에서 상대적으로 높은 비중을 보일 수 있으며, 이는 단순 건수보다 지역별 민원 성격을 보여준다.

---

## 17 겨울형 여름형 월별 비교

### 연결 가설

가설 6. 겨울형 민원과 야외활동형 민원은 반대 계절성을 보일 것이다.

### Tableau 조작

| 위치 | 넣을 필드 | 형태 |
|---|---|---|
| 열 | `접수 월` | 차원형 / 불연속형 |
| 행 | `민원 수` | 측정값 / 고유 카운트 |
| 색상 | `Complaint Type` | 차원형 |
| 필터 | 비교 유형만 선택 | 차원형 |
| 마크 | 선 | Line |

### 추천 선택 유형

```text
HEAT/HOT WATER
Noise - Street/Sidewalk
Rodent
Dirty Condition
Illegal Dumping
Damaged Tree
```

### 해석 문장

`HEAT/HOT WATER`가 겨울에 강하게 증가하고, 소음·위생·야외형 민원이 다른 계절에 상대적으로 증가하면 반대 계절성이 확인된다.

---

## 18 월별 격차 TOP

### 연결 가설

가설 6 및 최종 펄스맵 후보 선정 보조.

### Tableau 조작

| 위치 | 넣을 필드 | 형태 |
|---|---|---|
| 행 | `Complaint Type` | 차원형 / 불연속형 |
| 열 | `Monthly Gap Ratio` | 측정값 / 연속형 |
| 라벨 | `Monthly Gap Ratio` | 측정값 |
| 필터 1 | `Type Total Count >= 20000` | 측정값 필터 |
| 필터 2 | `Monthly Gap Ratio >= 2` | 측정값 필터 |
| 마크 | 막대 | - |

### 정렬

`Monthly Gap Ratio` 내림차순.

### 해석 문장

월별 격차가 큰 유형은 특정 계절에 민원이 몰리므로 월별 펄스맵 후보가 될 수 있다.

---

## 19 민원유형별 접수채널 비율

### 연결 가설

가설 7. 민원유형에 따라 접수채널이 다르게 선택될 것이다.

### Tableau 조작

| 위치 | 넣을 필드 | 형태 |
|---|---|---|
| 행 | `Complaint Type` | 차원형 / 불연속형 |
| 열 | `온라인 비율`, `전화 비율`, `모바일 비율` | 측정값 / 백분율 |
| 색상 | `측정값 이름` | 차원형 |
| 라벨 | `측정값` | 측정값 / 백분율 |
| 필터 | `Complaint Type Top 15` 또는 대표 유형 | 차원형 |
| 마크 | 막대 | 나란한 막대 |

### 만드는 법

1. `Complaint Type`을 행에 넣는다.
2. `온라인 비율`, `전화 비율`, `모바일 비율`을 열 또는 측정값에 넣는다.
3. `측정값 이름`을 색상에 넣는다.
4. `측정값`을 라벨에 넣는다.

### 해석 문장

민원유형에 따라 시민이 선택하는 신고 경로가 다르며, 이는 민원의 긴급성, 현장성, 반복성 차이를 보여준다.

---

## 20 채널별 주요 민원유형

### 연결 가설

가설 7 보조 검증.

### Tableau 조작

| 위치 | 넣을 필드 | 형태 |
|---|---|---|
| 행 | `Open Data Channel Type` | 차원형 / 불연속형 |
| 열 | `민원 수` | 측정값 / 고유 카운트 |
| 색상 | `Complaint Type` | 차원형 |
| 라벨 | `민원 수` | 측정값 |
| 필터 | `Complaint Type Top 10` | 차원형 |
| 마크 | 막대 | 누적 막대 |

### 해석 문장

같은 상위 민원유형이라도 어떤 유형은 모바일 신고가 많고, 어떤 유형은 전화 신고가 많아 접수 방식의 차이가 확인된다.

---

## 21 민원량과 처리시간 산점도

### 연결 가설

가설 8. 많이 발생하는 민원과 오래 걸리는 민원은 일치하지 않을 것이다.

### Tableau 조작

| 위치 | 넣을 필드 | 형태 |
|---|---|---|
| 열 | `민원 수` | 측정값 / 고유 카운트 |
| 행 | `AVG(처리시간)` | 측정값 / 평균 |
| 세부 정보 | `Complaint Type` | 차원형 |
| 라벨 | `Complaint Type` | 차원형 |
| 크기 | `민원 수` | 측정값 |
| 필터 1 | `처리시간 유효 여부 = True` | 차원형 |
| 필터 2 | `Type Total Count >= 5000` | 측정값 필터 |
| 마크 | 원 | Scatter |

### 해석 기준

```text
오른쪽 = 많이 발생하는 민원
위쪽 = 평균 처리시간이 긴 민원
오른쪽 위 = 발생량과 처리 부담이 모두 큰 민원
```

### 해석 문장

발생량이 큰 민원과 처리시간이 긴 민원이 일치하지 않으면, 행정 부담은 단순 건수가 아니라 처리시간과 함께 평가해야 한다.

---

## 22 평균 처리시간 상위 유형

### 연결 가설

가설 8 보조 검증.

### Tableau 조작

| 위치 | 넣을 필드 | 형태 |
|---|---|---|
| 행 | `Complaint Type` | 차원형 / 불연속형 |
| 열 | `AVG(처리시간)` | 측정값 / 평균 |
| 라벨 | `AVG(처리시간)` | 측정값 / 평균 |
| 필터 1 | `처리시간 유효 여부 = True` | 차원형 |
| 필터 2 | `Type Total Count >= 5000` | 측정값 필터 |
| 마크 | 막대 | - |

### 정렬

`AVG(처리시간)` 내림차순.

### 해석 문장

처리시간이 긴 민원은 발생량 상위 유형과 다를 수 있으며, 이 차이가 행정 대응 우선순위를 정할 때 중요하다.

---

# 9. 최종 후보 선정 및 펄스맵 시트

## 23 월 시간 지역 격차 산점도

### 목적

월별 격차, 시간대별 격차, 지역보정 격차를 한 화면에서 비교한다.

### Tableau 조작

| 위치 | 넣을 필드 | 형태 |
|---|---|---|
| 열 | `Monthly Gap Ratio` | 측정값 / 연속형 |
| 행 | `Hourly Gap Ratio` | 측정값 / 연속형 |
| 색상 | `Borough Gap Ratio` | 측정값 / 연속형 |
| 크기 | `Type Total Count` | 측정값 |
| 세부 정보 | `Complaint Type` | 차원형 |
| 라벨 | `Complaint Type` | 차원형 |
| 필터 | `Type Total Count >= 20000` | 측정값 필터 |
| 마크 | 원 | Scatter |

### 기준선

```text
Monthly Gap Ratio = 2
Hourly Gap Ratio = 3
```

### 해석 문장

오른쪽으로 갈수록 월별 변동성이 크고, 위로 갈수록 시간대별 변동성이 크며, 색상이 진할수록 지역보정 격차가 큰 민원유형이다.

---

## 24 시간 지역 후보 민원유형

### 목적

시간대별 펄스맵에 사용할 후보를 정리한다.

### Tableau 조작

| 위치 | 넣을 필드 | 형태 |
|---|---|---|
| 행 | `Complaint Type` | 차원형 / 불연속형 |
| 열 | `Type Total Count` | 측정값 |
| 색상 | `펄스맵 후보 구분` | 차원형 |
| 라벨 | `Hourly Gap Ratio`, `Borough Gap Ratio` | 측정값 |
| 필터 | `시간 지역 후보 여부 = True` | 차원형 |
| 마크 | 막대 | - |

### 해석 문장

시간대별 격차와 지역보정 격차를 동시에 만족하는 유형을 시간대별 Density Pulse Map 후보로 선정한다.

---

## 25 월 지역 후보 민원유형

### 목적

월별 펄스맵에 사용할 후보를 정리한다.

### Tableau 조작

| 위치 | 넣을 필드 | 형태 |
|---|---|---|
| 행 | `Complaint Type` | 차원형 / 불연속형 |
| 열 | `Type Total Count` | 측정값 |
| 색상 | `펄스맵 후보 구분` | 차원형 |
| 라벨 | `Monthly Gap Ratio`, `Borough Gap Ratio` | 측정값 |
| 필터 | `월 지역 후보 여부 = True` | 차원형 |
| 마크 | 막대 | - |

### 해석 문장

월별 격차와 지역보정 격차를 동시에 만족하는 유형을 월별 Density Pulse Map 후보로 선정한다.

---

## 26 Density Pulse Map 템플릿

### 목적

가설 검증을 통해 선정한 후보를 실제 공간 밀도 변화로 시각화한다.

### Tableau 조작: 시간대별 밀도지도

| 위치 | 넣을 필드 | 형태 |
|---|---|---|
| 열 | `Longitude` | 측정값 / 좌표 |
| 행 | `Latitude` | 측정값 / 좌표 |
| 마크 | `밀도` | Density |
| 필터 1 | `지도 유효 여부 = True` | 차원형 |
| 필터 2 | `시간 지역 후보 여부 = True` | 차원형 |
| 필터 3 | `Complaint Type` 후보 1개 선택 | 차원형 |
| 페이지 또는 필터 | `접수 시간` | 차원형 / 불연속형 |

### Tableau 조작: 월별 밀도지도

| 위치 | 넣을 필드 | 형태 |
|---|---|---|
| 열 | `Longitude` | 측정값 / 좌표 |
| 행 | `Latitude` | 측정값 / 좌표 |
| 마크 | `밀도` | Density |
| 필터 1 | `지도 유효 여부 = True` | 차원형 |
| 필터 2 | `월 지역 후보 여부 = True` | 차원형 |
| 필터 3 | `Complaint Type` 후보 1개 선택 | 차원형 |
| 페이지 또는 필터 | `접수 월` | 차원형 / 불연속형 |

### 필수 확인

```text
분석 → 측정값 집계 → 체크 해제
```

### 페이지 보정용 Complaint Type

페이지에서 월 또는 시간이 스킵될 경우 보정용으로 다음 유형을 함께 필터에 넣을 수 있다.

```text
Tattooing
```

이 유형은 연간 총량이 작고 모든 월·시간대에 존재하여 페이지 스킵 방지용으로 적합하다. 단, 완전히 깨끗한 지도 표현을 원하면 `표시용 위도`, `표시용 경도` 계산 필드를 사용한다.

---

# 10. 대시보드 구성

## 대시보드 1. 데이터 구조 대시보드

### 포함 시트

```text
01 데이터 규모 요약
03 전체 월별 민원 추세
04 전체 시간대별 민원 분포
05 자치구별 전체 민원 분포
06 전체 민원 밀도 지도
```

### 설명 문장

2025년 NYC 311 민원은 약 365만 건 규모이며, 월·시간·자치구·공간 좌표를 기준으로 분석 가능하다. 이 대시보드는 이후 가설 검증의 기본 분포를 제시한다.

---

## 대시보드 2. 상위 민원 집중 구조

### 포함 시트

```text
07 상위 민원유형 집중도
08 상위 민원유형 누적 비중
19 민원유형별 접수채널 비율
```

### 설명 문장

민원은 모든 유형에 고르게 분포하지 않고 상위 유형에 집중된다. 따라서 상위 유형을 중심으로 시간·월·지역 패턴을 검증할 필요가 있다.

---

## 대시보드 3. 소음과 차량 민원의 시간·지역성

### 포함 시트

```text
09 소음유형 시간대 히트맵
10 소음유형 평일·주말 비교
11 차량 주차 민원유형 비교
12 차량 주차 자치구 비율 히트맵
```

### 설명 문장

소음 민원은 시간대와 생활 리듬의 영향을 받고, 차량·주차 민원은 자치구별 공간 구조와 연결된다. 이 대시보드는 민원유형이 시간성과 지역성을 동시에 가진다는 점을 보여준다.

---

## 대시보드 4. 주거 설비와 공공공간 문제

### 포함 시트

```text
13 주거 설비 월별 패턴
14 주거 설비 자치구 비율
15 공공질서 위생 월별 패턴
16 공공질서 위생 지역 집중도
```

### 설명 문장

주거 설비 민원은 노후 주거환경과 연결되고, 공공질서·위생 민원은 공공공간의 체감 문제와 연결된다. 두 묶음은 서로 다른 도시 문제의 층위를 보여준다.

---

## 대시보드 5. 계절성과 처리 부담

### 포함 시트

```text
17 겨울형 여름형 월별 비교
18 월별 격차 TOP
21 민원량과 처리시간 산점도
22 평균 처리시간 상위 유형
```

### 설명 문장

겨울형 민원과 야외활동형 민원은 서로 다른 계절성을 보이며, 발생량이 많은 민원과 처리시간이 긴 민원은 반드시 일치하지 않는다. 따라서 민원 분석은 양과 부담을 함께 고려해야 한다.

---

## 대시보드 6. 최종 Pulse Map 후보 선정

### 포함 시트

```text
23 월 시간 지역 격차 산점도
24 시간 지역 후보 민원유형
25 월 지역 후보 민원유형
26 Density Pulse Map 템플릿
```

### 설명 문장

월별 격차, 시간대별 격차, 지역보정 격차를 종합하여 최종 Density Pulse Map 후보를 선정한다. 후보 유형은 단순히 많이 발생한 민원이 아니라, 시간·월·지역 변동성이 뚜렷한 민원이다.

---

# 11. PPT 발표 흐름

## 1장. 분석 목적

```text
NYC 311 민원 데이터를 활용해 도시 민원이 시간, 계절, 지역, 처리 부담에 따라 어떻게 다르게 나타나는지 분석하였다.
```

## 2장. 데이터 구조

사용 시트:

```text
01 데이터 규모 요약
03 전체 월별 민원 추세
05 자치구별 전체 민원 분포
```

## 3장. 가설 1: 상위 민원 집중

사용 시트:

```text
07 상위 민원유형 집중도
08 상위 민원유형 누적 비중
```

## 4장. 가설 2~3: 소음과 차량 민원

사용 시트:

```text
09 소음유형 시간대 히트맵
12 차량 주차 자치구 비율 히트맵
```

## 5장. 가설 4~5: 주거 설비와 공공공간

사용 시트:

```text
13 주거 설비 월별 패턴
14 주거 설비 자치구 비율
15 공공질서 위생 월별 패턴
```

## 6장. 가설 6: 계절성

사용 시트:

```text
17 겨울형 여름형 월별 비교
18 월별 격차 TOP
```

## 7장. 가설 7~8: 접수채널과 처리 부담

사용 시트:

```text
19 민원유형별 접수채널 비율
21 민원량과 처리시간 산점도
22 평균 처리시간 상위 유형
```

## 8장. 최종 후보 선정

사용 시트:

```text
23 월 시간 지역 격차 산점도
24 시간 지역 후보 민원유형
25 월 지역 후보 민원유형
```

## 9장. Density Pulse Map

사용 시트:

```text
26 Density Pulse Map 템플릿
시간대별 후보 지도 4개
월별 후보 지도 4개
```

## 10장. 결론

```text
NYC 311 민원은 단순히 발생량이 많은 유형만 중요한 것이 아니라, 시간대별·월별·지역별 변동성이 큰 유형이 도시 변화의 신호로 활용될 수 있다. 따라서 최종 시각화에서는 상위 민원과 변동성이 큰 후보를 중심으로 Density Pulse Map을 제작하였다.
```

---

# 12. 작업 순서 체크리스트

## 1단계. 계산 필드 생성

```text
민원 수
접수 월
접수 시간
접수 요일
접수 요일 순서
주말 여부
처리시간
처리시간 유효 여부
자치구 유효 여부
지도 유효 여부
Type Total Count
Type Month Count
Type Month Max
Type Month Min
Monthly Gap Ratio
Type Hour Count
Type Hour Max
Type Hour Min
Hourly Gap Ratio
Borough Total Count
Type Borough Count
Borough Type Share
Borough Type Share Max
Borough Type Share Min
Borough Gap Ratio
온라인 비율
전화 비율
모바일 비율
민원 묶음
시간 지역 후보 여부
월 지역 후보 여부
펄스맵 후보 구분
```

## 2단계. 데이터 구조 시트 제작

```text
01 데이터 규모 요약
02 분석 가능 데이터 현황
03 전체 월별 민원 추세
04 전체 시간대별 민원 분포
05 자치구별 전체 민원 분포
06 전체 민원 밀도 지도
```

## 3단계. 가설 검증 시트 제작

```text
07 상위 민원유형 집중도
08 상위 민원유형 누적 비중
09 소음유형 시간대 히트맵
10 소음유형 평일·주말 비교
11 차량 주차 민원유형 비교
12 차량 주차 자치구 비율 히트맵
13 주거 설비 월별 패턴
14 주거 설비 자치구 비율
15 공공질서 위생 월별 패턴
16 공공질서 위생 지역 집중도
17 겨울형 여름형 월별 비교
18 월별 격차 TOP
19 민원유형별 접수채널 비율
20 채널별 주요 민원유형
21 민원량과 처리시간 산점도
22 평균 처리시간 상위 유형
```

## 4단계. 최종 시각화 시트 제작

```text
23 월 시간 지역 격차 산점도
24 시간 지역 후보 민원유형
25 월 지역 후보 민원유형
26 Density Pulse Map 템플릿
```

## 5단계. 대시보드 제작

```text
데이터 구조 대시보드
상위 민원 집중 구조
소음과 차량 민원의 시간·지역성
주거 설비와 공공공간 문제
계절성과 처리 부담
최종 Pulse Map 후보 선정
```

---

# 13. 최종 제출물 권장 구성

Tableau 파일은 반드시 `.twbx`로 저장한다.

```text
파일 → 다른 이름으로 저장 → Tableau 패키지 통합 문서 (*.twbx)
```

최종 제출 폴더 구성:

```text
NYC311_Tableau_Project
├─ NYC311_2025_Analysis.twbx
├─ 발표자료.pptx
├─ 분석계획서.md
└─ README.txt
```

PPT에는 모든 시트를 넣을 필요가 없다. Tableau 파일에는 26개 시트를 모두 남기고, PPT에는 핵심 시트만 선택한다.

추천 PPT 포함 시트:

```text
01 데이터 규모 요약
07 상위 민원유형 집중도
09 소음유형 시간대 히트맵
12 차량 주차 자치구 비율 히트맵
13 주거 설비 월별 패턴
17 겨울형 여름형 월별 비교
19 민원유형별 접수채널 비율
21 민원량과 처리시간 산점도
23 월 시간 지역 격차 산점도
26 Density Pulse Map 템플릿
```
