# Python Day 2 실습 정리 (2026.12.23)

> 원본 노트북: [Python_Day2_실습.ipynb](../practice/Python_Day2_실습.ipynb)
> 주제: 자료형 · 사칙연산 · 연산자 우선순위 · 복합 대입 · 문자열 · 입력과 형 변환 · 인덱싱 · 슬라이싱 · 문자열 메서드

---

## [실습 2-1] 자료형 맞히기

`int`, `float`, `str`, `bool` 중 알맞은 자료형을 고르는 문제.

```python
name = "홍길동"          # str
age = 25                # int
temperature = 36.5      # float
took_medicine = True    # bool
water_ml = 500          # int
health_score = 87.5     # float

# assert: 내가 예상한 조건이 맞는지 확인하고, 틀리면 오류를 발생시키는 명령어
assert type(name) == str
assert type(age) == int
assert type(temperature) == float
assert type(took_medicine) == bool
assert type(water_ml) == int
assert type(health_score) == float

print("✅ 통과!")
```

```
✅ 통과!
```

### 숫자와 문자열은 다르다

```python
print(45 + 1)          # 46   (숫자 더하기)
print("45" + "1")      # 451  (글자 이어 붙이기)
print(type(45))        # <class 'int'>
print(type("45"))      # <class 'str'>
print("45" + 1)        # ❌ TypeError
```

```
TypeError: can only concatenate str (not "int") to str
```

> 문자열과 숫자는 `+`로 더할 수 없다.

---

## [실습 2-2] 사칙연산 연습하기

```python
heart_rate = 72         # int
temperature = 36.5      # float

# 아주 큰 수, 작은 수는 e(10의 거듭제곱)로 나타냄
wbc = 7.5e3             # 7.5 × 10³ = 7500.0 (float)
learning_rate = 1e-4    # 1 × 10⁻⁴ = 0.0001 (float)
```

> - 나누기(`/`)의 결과는 **항상 float**
> - int와 float를 계산하면 결과는 **float**

### 하루 물 섭취량 기록하기

```python
goal = 2000        # 하루 목표 섭취량 (mL)
morning = 300
afternoon = 500
evening = 400

total = morning + afternoon + evening   # 1. 덧셈
remaining = goal - total                # 2. 뺄셈
weekly = total * 7                      # 3. 곱셈
average = weekly / 7                    # 4. 나눗셈
cups = total // 250                     # 5. 몫
leftover = total % 250                  #    나머지
```

```
하루 물 섭취량: 1200 mL
목표까지 남은 양: 800 mL
일주일 목표 섭취량: 8400 mL
하루 평균: 1200.0 mL      ← 나누기 결과라 float
채운 컵 수: 4 컵
남은 물: 200 mL
```

---

## [실습 2-3] 연산자 우선순위와 복합 대입

```python
print(2 + 3 * 4)       # 14  (곱하기 먼저)
print((2 + 3) * 4)     # 20  (괄호 먼저)
```

> `*` `/` `//` `%`가 `+` `-`보다 먼저 계산된다.

### 평균 동맥압(MAP) = 이완기 혈압 + (수축기 혈압 − 이완기 혈압) ÷ 3

```python
sbp, dbp = 120, 80

map_wrong = dbp + sbp - dbp / 3     # ❌ 괄호가 없어서 dbp / 3 을 먼저 계산
map_right = dbp + (sbp - dbp) / 3
```

```
173.3   ← 오답
93.3    ← 정답
```

### 복합 대입 연산자

```python
point = 1000
point += 500       # 1500 (적립)
point -= 300       # 1200 (사용)

price = 20000
price *= 0.8       # 16000.0 (20% 할인)
price /= 2         # 8000.0  (1/N 결제)
```

| 줄여 쓴 것 | 같은 뜻 |
|---|---|
| `a += 5` | `a = a + 5` |
| `a -= 5` | `a = a - 5` |
| `a *= 5` | `a = a * 5` |
| `a /= 5` | `a = a / 5` |

---

## [실습 2-4] 소수 계산의 오차 round로 해결하기

```python
print(0.1 + 0.2)                    # 0.30000000000000004
print(0.1 + 0.2 == 0.3)             # False
print(round(0.1 + 0.2))             # 0
print(round(0.1 + 0.2, 2) == 0.3)   # True
```

> 컴퓨터는 소수를 2진수로 저장해서 아주 작은 오차가 생긴다 → `round()`로 정리 후 비교.

### round()는 0.5일 때 가까운 짝수로

```python
print(round(1.5))   # 2
print(round(2.5))   # 2  (3이 아님!)
```

### 참고: 다른 방법

```python
import math
math.isclose(0.1 + 0.2, 0.3)             # True — 오차 범위 안에서 같은지 비교

from decimal import Decimal
print(Decimal("0.1") + Decimal("0.2"))   # 0.3 — 금액·약물 용량처럼 정확성이 중요할 때
```

---

## [실습 2-5] 문자열 만들기

```python
note1 = "환자가 '숨이 차요' 라고 호소함"   # 큰따옴표 안에 작은따옴표

note2 = """첫번째줄
두번째줄
세번째줄"""                              # 여러 줄 문자열: """ """

note3 = note1 + note2                    # 문자열 더하기
```

```
환자가 '숨이 차요' 라고 호소함
첫번째줄
두번째줄
세번째줄
환자가 '숨이 차요' 라고 호소함첫번째줄    ← + 는 띄어쓰기 없이 바로 붙음
두번째줄
세번째줄
```

```python
report = """[흉부 X-ray 판독]
소견: 우하엽에 경화 소견
결론 : 폐렴 의심"""
```

---

## [실습 2-6] 사용자 입력 받기

```python
name = input("환자 이름")
age = input("환자 나이")
temp = input("환자 체온:")

print(f"{name}님 {age}세, 체온 {temp}℃ 접수 완료")
print(name, type(name))
print(age, type(age))
print(temp, type(temp))
```

```
홍길녀님 90세, 체온 36.5℃ 접수 완료
홍길녀 <class 'str'>
90 <class 'str'>      ← 숫자를 입력해도 str
36.5 <class 'str'>
```

> ⚠️ **`input()`은 항상 문자열을 돌려준다!**

```python
print(age + 1)           # ❌ TypeError: can only concatenate str (not "int") to str
print(int(age) + 1)      # ✅ 91

# 처음부터 숫자로 받기
age = int(input("나이: "))
```

---

## [실습 2-7] 형 변환

```python
temp = float("37.9")          # 37.9   문자열 → 실수
hr = int("88") + 10           # 98     문자열 → 정수
message = str(64) + "세"      # 64세   정수 → 문자열

tablets = 7.8
tablets_floor = int(tablets)      # 7  버림
tablets_round = round(tablets)    # 8  반올림
```

| 함수 | 하는 일 |
|---|---|
| `int()` | 정수로 (소수점 아래는 **버림**) |
| `float()` | 실수로 |
| `str()` | 문자열로 |
| `round()` | 반올림 |

---

## [실습 2-8] 임상 계산기 만들기

```python
age = 65
weight_kg = 72
height_m = 1.68
creatinine = 1.4
sbp, dbp = 150, 95

bmi = weight_kg / height_m ** 2                        # BMI = 몸무게 ÷ 키²
mean_ap = dbp + (sbp - dbp) / 3                        # 평균 동맥압
crcl = (140 - age) * weight_kg / (72 * creatinine)     # Cockcroft-Gault 크레아티닌 청소율
fluid_need = weight_kg * 30                            # 하루 수분 요구량
```

```
BMI   : 25.5
MAP   : 113.3 mmHg
CrCl  : 53.6 mL/min
수분  : 2160 mL/day
✅ 통과!
```

> 제곱은 `**` (`height_m * 2`는 곱하기 2라서 틀림)

---

## [실습 2-9] 문자열 만들기와 연산

```python
health_status = "오늘의 건강 상태:" + "양호"     # 이어 붙이기
line = "-" * 30                                 # 반복
has_exercise = "운동" in diary                  # 포함 여부
id_length = len("HC20261001")                   # 글자 수
```

```
오늘의 건강 상태:양호
------------------------------
운동 기록 포함: True
검진 번호 길이: 10
```

| 연산 | 뜻 |
|---|---|
| `+` | 이어 붙이기 |
| `*` | 반복 |
| `in` | 들어 있는지 (`True` / `False`) |
| `len()` | 글자 수 |

---

## [실습 2-10] 인덱싱 — 한 글자 꺼내기

```python
text = "안녕 파이썬"
print(text[0])     # 안
print(text[-6])    # 안
print(text[2])     # (빈칸) ← 띄어쓰기도 한 칸
print(text[5])     # 썬
# text[6] → 없음! 인덱스는 0~5, 뒤에서는 -1~-6
```

```python
reservation_id = "H20261019-3"

reservation_type = reservation_id[0]          # H  (첫 글자)
reservation_round = reservation_id[-1]        # 3  (마지막 글자)
next_round = int(reservation_round) + 1       # 4

last_index = len(reservation_id) - 1          # 10
reservation_last = reservation_id[last_index] # 3
```

> 글자 수가 `n`이면 인덱스는 `0` ~ `n-1`. 넘어가면 `IndexError: string index out of range`

---

## [실습 2-12] 슬라이싱 — 파일명에서 정보 꺼내기

```python
filename = "HEALTH_U023_20261231.pdf"

document_type = filename[0:6]     # HEALTH
member_id = filename[7:11]        # U023
exam_date = filename[12:20]       # 20261231
year = exam_date[:4]              # 2026
month = exam_date[4:6]            # 12
extension = filename[-3:]         # pdf
```

```
문서: HEALTH / 회원: U023 / 검사 날짜: 2026 년 12 월 / 형식: pdf
```

> `[시작:끝]` — 시작은 포함, **끝은 포함하지 않음**. 표의 "12~19" → `[12:20]`

---

## [실습 2-13] f-string으로 결과 문장 만들기

> ⏳ 아직 풀지 않음 (빈칸 남아 있음)

```python
title = f"{___}님({___}세)"
bmi_text = f"BMI {___}"
prob_text = f"당뇨망막병증 확률: {___}"
diff_text = f"정상 상한보다 {___} mg/dL 높음"
```

---

## [실습 2-14] 문자열 메서드로 데이터 정리하기

```python
a1 = "Abcd"
print(a1.lower())   # abcd
print(a1)           # Abcd  ← 원본은 그대로!
```

> 문자열 메서드는 원본을 바꾸지 않는다. 결과를 쓰려면 변수에 다시 저장해야 한다.

```python
clean = "   COVID-19 Pneumonia  ".strip().lower()          # covid-19 pneumonia
sbp, dbp = "142/91".split("/")                             # '142', '91'
hb = float("13.5g/dL".replace("g/dL", ""))                 # 13.5
nodule_count = report.count("결절")                         # 3
is_dicom = "MRI_brain_T1_0042.dcm".endswith(".dcm")        # True
date = "-".join(["2026", "12", "31"])                      # 2026-12-31
```

```python
doctor1 = "Pneumonia"
doctor2 = "PNEUMONIA"
print(doctor1 == doctor2)                          # False
print(doctor1.lower() == doctor2.lower())          # True
```

| 메서드 | 하는 일 |
|---|---|
| `strip()` | 양쪽 공백 제거 |
| `lower()` / `upper()` | 소문자 / 대문자로 |
| `split("기준")` | 기준으로 잘라서 리스트로 |
| `replace("A", "B")` | A를 B로 바꾸기 |
| `count("단어")` | 단어가 몇 번 나오는지 |
| `endswith("끝")` | 그 글자로 끝나는지 |
| `"연결".join(리스트)` | 리스트를 하나의 문자열로 |

---

## [종합 실습] 검사 결과 문자열 해석하기

> ⏳ 아직 완성하지 않음 (빈칸 남아 있음)

```
"P0812|홍길동|F|1979-04-12|BP=128/84|GLU=  132 |HbA1c=7.1"
```

- `split("|")`로 쪼갠 뒤 인덱스로 꺼내고, `replace()` · `strip()` · `int()` · `float()`로 정리해서 결과지를 만드는 문제
