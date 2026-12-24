# Python Day 3 실습 정리 (2026.12.24)

> 원본 노트북: [Python_Day3_실습.ipynb](../practice/Python_Day3_실습.ipynb)
> 주제: 리스트 · 리스트 메서드 · 내장함수 · 중첩 리스트(이미지) · 튜플 · 딕셔너리 · 집합

---

## 한눈에 보는 자료형 4가지

| 자료형 | 모양 | 순서 | 수정 | 중복 | 꺼내는 법 |
|---|---|:-:|:-:|:-:|---|
| **리스트** `list` | `[1, 2, 3]` | ✅ | ✅ | ✅ | 인덱스 `a[0]` |
| **튜플** `tuple` | `(1, 2, 3)` | ✅ | ❌ | ✅ | 인덱스 `t[0]` |
| **딕셔너리** `dict` | `{"키": 값}` | ✅ | ✅ | 키는 ❌ | 키 `d["키"]` |
| **집합** `set` | `{1, 2, 3}` | ❌ | ✅ | ❌ | 꺼낼 수 없음 (`in`으로 확인) |

---

## [실습 3-1] 리스트 만들기

```python
heart_rates = [78, 82, 95, 118, 124, 101]
print(heart_rates)          # [78, 82, 95, 118, 124, 101]
print(type(heart_rates))    # <class 'list'>
```

---

## [실습 3-2] 리스트 수정하기와 리스트 메서드

```python
sbp_list = [128, 132, 1350, 141]

sbp_list[2] = 135            # 값 수정        → [128, 132, 135, 141]
sbp_list.append(138)         # 맨 뒤에 추가    → [128, 132, 135, 141, 138]
sbp_list.insert(0, 150)      # 0번 자리에 끼워 넣기 → [150, 128, 132, 135, 141, 138]
sbp_list.remove(141)         # 값으로 삭제     → [150, 128, 132, 135, 138]
latest = sbp_list.pop()      # 맨 뒤 값 꺼내면서 삭제 → latest = 138
position = sbp_list.index(135)   # 135의 위치 → 3
count_132 = sbp_list.count(132)  # 132의 개수 → 1
sbp_list.sort()                  # 오름차순 → [128, 132, 135, 150]
sbp_list.sort(reverse=True)      # 내림차순 → [150, 135, 132, 128]
sbp_list.reverse()               # 순서 뒤집기 → [128, 132, 135, 150]
```

| 메서드 | 하는 일 |
|---|---|
| `append(값)` | 맨 뒤에 추가 |
| `insert(위치, 값)` | 원하는 위치에 끼워 넣기 |
| `remove(값)` | 값을 찾아 삭제 (**첫 번째로 일치하는 것만**, 중복은 다 지우지 않음) |
| `pop()` | 맨 뒤 값을 **꺼내면서** 삭제 |
| `index(값)` | 값이 몇 번 인덱스에 있는지 |
| `count(값)` | 값이 몇 번 나오는지 |
| `sort()` / `sort(reverse=True)` | 오름차순 / 내림차순 정렬 |
| `reverse()` | 순서 뒤집기 |

> 💡 셀 마지막 줄에 변수만 쓰면 `print` 없이도 결과가 나온다. 단, **마지막 줄 하나만** 나오니까 여러 개를 보려면 `print()`를 써야 한다.

---

## [실습 3-3] 내장함수로 리스트 통계 내기

```python
glucose = [95, 132, 88, 210, 101, 126, 99, 145]

n = len(glucose)                     # 8      개수
highest = max(glucose)               # 210    최댓값
lowest = min(glucose)                # 88     최솟값
average = sum(glucose) / n           # 124.5  평균 = 합계 ÷ 개수
sorted_glucose = sorted(glucose)     # [88, 95, 99, 101, 126, 132, 145, 210]
median = (sorted_glucose[3] + sorted_glucose[4]) / 2    # 113.5  중앙값
```

```
✅ 통과!
n=8, 평균=124.5, 중앙값=113.5, 범위=88~210
```

### ⭐ `.sort()` vs `sorted()`

```python
a = [3, 1, 2, 1]
a1 = a.sort()
print(a)     # [1, 1, 2, 3]  ← 원본이 바뀜
print(a1)    # None          ← 돌려주는 값 없음!

b = [3, 1, 2, 1]
b1 = sorted(b)
print(b)     # [3, 1, 2, 1]  ← 원본 그대로
print(b1)    # [1, 1, 2, 3]  ← 정렬된 새 리스트
```

| | `리스트.sort()` | `sorted(리스트)` |
|---|---|---|
| 원본 | **바뀜** | 그대로 |
| 돌려주는 값 | `None` | 정렬된 **새 리스트** |

---

## [실습 3-4] 리스트 인덱싱과 슬라이싱

```python
temps = [36.5, 36.8, 37.4, 38.2, 38.6, 37.9]

print(temps[0])      # 36.5               첫 번째
print(temps[-1])     # 37.9               마지막
print(temps[1::2])   # [36.8, 38.2, 37.9] 1번부터 2칸씩 (짝수 번째)
```

> `[시작:끝:간격]` — `temps[::2]`는 0번부터(0, 2, 4), `temps[1::2]`는 1번부터(1, 3, 5)

```python
symptoms = ["발열", "기침", "호흡곤란", "충혈", "두통"]
print("두통" in symptoms)    # True
print("콧물" in symptoms)    # False
```

---

## [실습 3-5] 🎯 중첩 리스트로 이미지 다루기

> 흑백 이미지 = **숫자(밝기)가 담긴 2차원 리스트**. 0은 검정, 255는 흰색.

```python
image = [
    [60,  10,  10,  10,  10],
    [10,  20,  40,  40,  20],
    [10,  40, 200, 250,  40],    # ← 가운데 밝은 부분 = 염증
    [10,  40, 210, 240,  40],
    [10,  20,  40,  40,  20],
    [10,  10,  10,  10,  10],
]

height = len(image)                  # 6   세로 = 행 개수
width = len(image[0])                # 5   가로 = 한 행의 길이
row2 = image[2]                      # [10, 40, 200, 250, 40]  2번 행
brightest = image[2][3]              # 250  [행][열]
lesion_row = image[2][2:4]           # [200, 250]  행 안에서 슬라이싱
image[0][0] = 0                      # 노이즈 제거 (픽셀 값 수정)
row2_mean = sum(image[2]) / len(image[2])   # 108.0  평균 밝기
```

> `image[행][열]` — 먼저 몇 번째 줄인지, 그다음 그 줄의 몇 번째 칸인지

---

## [실습 3-6~3-7] 튜플 만들기와 인덱싱

```python
image_shape = (1024, 1024, 3)     # (높이, 너비, 채널)
print(type(image_shape))          # <class 'tuple'>

vitals = (120, 80, 72, 36.5)      # (수축기, 이완기, 맥박, 체온)
print(vitals[0])                  # 120
print(vitals[-1])                 # 36.5
print(len(vitals))                # 4
print(vitals + (98,))             # (120, 80, 72, 36.5, 98)  새 튜플을 만듦
print(vitals)                     # (120, 80, 72, 36.5)      원본은 그대로
```

> - 튜플은 **수정할 수 없다** → 바뀌면 안 되는 값(이미지 크기, 정상 범위 등)에 사용
> - 값이 하나인 튜플은 쉼표 필수: `(98,)`
> - ⚠️ 인덱싱은 `vitals[0]` (대괄호). `vitals(0)`은 함수 호출이라 `TypeError`

---

## [실습 3-8] 튜플 언패킹

```python
normal_range = (36.1, 37.2)
low, high = normal_range                 # low = 36.1, high = 37.2

shape = (450, 600, 3)
height, width, channels = shape          # 450, 600, 3
num_values = height * width * channels   # 810000

ct_shape = (120, 512, 512)
num_slices = ct_shape[0]                 # 120
```

> **언패킹** = 튜플 안의 값을 변수 여러 개에 한 번에 나눠 담기. 변수 개수와 값 개수가 같아야 한다.

---

## [실습 3-9] 딕셔너리로 환자 기록부 만들기

```python
patient = {
    "id": "P0733",
    "name": "홍길동",
    "height": 170,
    "weight": 68,
    "age": 61,
    "diagnosis": "제2형 당뇨병",
}

name = patient["name"]                        # 키로 꺼내기
patient["blood_type"] = "A+"                  # 새 키 → 추가
patient["weight"] = 65                        # 있는 키 → 수정
has_allergy_info = "allergy" in patient       # False  키가 있는지
allergy = patient.get("allergy", "없음")       # "없음"  키가 없으면 기본값
num_fields = len(patient)                     # 항목 개수
patient.keys()                                # 모든 키
patient.values()                              # 모든 값
patient.update({"age": 62, "department": "내분비내과"})   # 한 번에 추가·수정

for key, value in patient.items():            # 키와 값을 같이 꺼내기
    print(f"{key}: {value}")
```

```
========== 환자기록부 ==========
id: P0733
name: 홍길동
height: 170
weight: 65
age: 62
diagnosis: 제2형 당뇨병
blood_type: A+
department: 내분비내과
==============================
```

| 방법 | 키가 없을 때 |
|---|---|
| `patient["allergy"]` | ❌ `KeyError` |
| `patient.get("allergy", "없음")` | ✅ `"없음"` 돌려줌 |

---

## [실습 3-10] 딕셔너리 안에 여러 자료형 넣기

```python
patient = {
    "name": "김철수",                              # str
    "age": 35,                                   # int
    "height": 175.5,                             # float
    "is_smoker": False,                          # bool
    "allergies": ["꽃가루", "땅콩"],                 # list
    "vitals": {"sbp": 120, "dbp": 80, "hr": 72},  # dict
    "diseases": ("고혈압", "당뇨"),                  # tuple
    "medications": {"혈압약", "당뇨약"},              # set
}

print(patient["name"])               # 김철수
print(patient["allergies"][1])       # 땅콩   키 → 리스트 인덱스
print(patient["vitals"]["dbp"])      # 80     키 → 안쪽 딕셔너리의 키
print(patient["diseases"][1])        # 당뇨   키 → 튜플 인덱스
```

> 안쪽으로 들어갈 때마다 `[ ]`를 하나씩 이어 붙인다.

---

## [실습 3-11] 검사 결과표와 AI 분류 결과 다루기

```python
cbc = {
    "WBC": [13.8, 4.0, 10.0],     # [결과, 정상 하한, 정상 상한]
    "Hb":  [10.9, 12.0, 16.0],
    "PLT": [245, 150, 400],
}

wbc = cbc["WBC"][0]                  # 13.8
hb_low = cbc["Hb"][1]                # 12.0
test_names = list(cbc.keys())        # ['WBC', 'Hb', 'PLT']
cbc["CRP"] = [5.2, 0.0, 0.5]         # 새 검사 추가

# 🎯 AI 분류 결과: 번호 → 진단명
class_names = {0: "정상", 1: "폐렴", 2: "결핵", 3: "폐암"}
diagnosis = class_names[2]           # 결핵

# 🎯 진단별 확률
probs = {"정상": 0.05, "폐렴": 0.82, "결핵": 0.10, "폐암": 0.03}
print(f"폐렴 확률: {probs['폐렴']:.0%}")    # 폐렴 확률: 82%
```

> AI 모델은 결과를 **숫자(0, 1, 2…)**로 내놓는다 → 딕셔너리로 사람이 읽는 진단명으로 바꾼다.

---

## [실습 3-12] 집합으로 증상과 진단 정리하기

```python
complaints = ["두통", "복통", "두통", "기침", "복통", "어지럼", "두통"]
unique_complaints = set(complaints)      # {'기침', '어지럼', '복통', '두통'} → 4가지

ward_a = {"발열", "기침", "호흡곤란", "흉통"}
ward_b = {"발열", "복통", "기침", "설사"}

ward_a & ward_b      # 교집합: {'기침', '발열'}           둘 다 있는 것
ward_a - ward_b      # 차집합: {'호흡곤란', '흉통'}        A에만 있는 것
ward_a | ward_b      # 합집합: 6개                         전부 (중복 없이)

allergies = {"penicillin", "aspirin"}
allergies.add("contrast")                # 집합에 추가는 add (리스트는 append)
"contrast" in allergies                  # True → CT 조영 검사 전 주의!
```

| 연산 | 기호 | 뜻 |
|---|:-:|---|
| 교집합 | `&` | 공통으로 있는 것 |
| 차집합 | `-` | 앞에만 있는 것 |
| 합집합 | `\|` | 모두 합친 것 (중복 제거) |

> 집합은 **순서가 없어서** 출력할 때마다 순서가 달라질 수 있다 → 정렬해서 보려면 `sorted()`

---

## [종합 실습 1] 환자 기록부 만들기

```python
record = {
    "id": "P1024",
    "name": "오세린",
    "age": 72,
    "allergies": {"penicillin"},           # 집합
    "normal_temp": (36.1, 37.2),           # 튜플
    "temps": [36.9, 37.5, 38.3],           # 리스트
    "labs": {"WBC": 14.2, "CRP": 8.7},     # 딕셔너리
}

record["temps"].append(38.8)               # 리스트 → append
record["allergies"].add("contrast")        # 집합 → add
record["labs"]["PCT"] = 2.4                # 딕셔너리 → 키로 추가
latest_temp = record["temps"][-1]          # 38.8
low, high = record["normal_temp"]          # 튜플 언패킹
max_temp = max(record["temps"])            # 38.8
contrast_allergy = "contrast" in record["allergies"]   # True
```

```
✅ 통과!
[P1024] 오세린 (72세)
체온 기록  : [36.9, 37.5, 38.3, 38.8]
최근 체온  : 38.8℃
최고 체온  : 38.8℃
검사 결과  : {'WBC': 14.2, 'CRP': 8.7, 'PCT': 2.4}
알레르기   : ['contrast', 'penicillin']
조영제 주의: True
```

> 💡 f-string 바깥이 큰따옴표(`"`)면 안쪽 키는 작은따옴표(`'`)로: `f"{record['id']}"`

### 자료형별 "추가하기" 정리

| 자료형 | 추가 방법 |
|---|---|
| 리스트 | `리스트.append(값)` |
| 집합 | `집합.add(값)` |
| 딕셔너리 | `딕셔너리[키] = 값` |
| 튜플 | ❌ 수정 불가 (새 튜플을 만들어야 함) |
