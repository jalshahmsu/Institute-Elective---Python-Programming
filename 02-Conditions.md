# Lecture 2: Conditions

**After this lecture you can**

- Compare values and combine comparisons
- Make a program choose between actions with `if`, `elif` and `else`
- Handle a decision that depends on an earlier decision
- Write a short two-way choice in one line

---

## 1. Comparisons and boolean values

**Concept.** Engineering work is full of yes/no questions: is the stress within the limit, has the furnace reached temperature, is the bill above the budget? A *comparison* asks such a question and produces a `bool`, either `True` or `False`. You met this type in Lecture 1; now it starts doing work.

The answer is an ordinary value. You can print it, store it in a variable and reuse it. A well-named boolean, such as `is_safe`, makes the next line of code read like a sentence.

| Operator | Meaning | Example | Result |
|---|---|---|---|
| `==` | equal to | `5 == 5.0` | `True` |
| `!=` | not equal to | `"Fe415" != "Fe500"` | `True` |
| `>` `<` | greater, less | `27 > 30` | `False` |
| `>=` `<=` | at least, at most | `30 >= 30` | `True` |

**Example 1: simple comparisons**

```python
print(28 > 25)
print(28 == 25)
print("steel" == "Steel")     # case matters
```

Output:

```text
True
False
False
```

**Example 2: store the answer**

```python
stress_mpa = 142
allowable_mpa = 165
is_safe = stress_mpa <= allowable_mpa
print("Within limit:", is_safe)
print(type(is_safe))
```

Output:

```text
Within limit: True
<class 'bool'>
```

**Example 3: comparing decimal results**

Decimals are stored approximately, so test whether two values are close enough instead of exactly equal.

```python
total = 0.1 + 0.2
print(total == 0.3)
print(abs(total - 0.3) < 0.001)
```

Output:

```text
False
True
```

**Common mistake: `=` in place of `==`**

```python
temperature_c = 1500
print(temperature_c = 1500)
```

Output:

```text
TypeError: print() got an unexpected keyword argument 'temperature_c'
```

`=` assigns and `==` asks. Corrected:

```python
temperature_c = 1500
print(temperature_c == 1500)
```

Output:

```text
True
```

---

## 2. Logical operators

**Concept.** Real rules often have more than one part. A pump should run when the tank is low **and** the power supply is healthy. An alarm should sound when the temperature **or** the pressure is too high. Logical operators join boolean values into one answer.

| `a` | `b` | `a and b` | `a or b` | `not a` |
|---|---|---|---|---|
| True | True | True | True | False |
| True | False | False | True | False |
| False | True | False | True | True |
| False | False | False | False | True |

Python reads `not` first, then `and`, then `or`. Use brackets when you mix them, so the reader does not have to remember this.

**Example 1: both must hold**

```python
tank_level_pct = 22
power_ok = True
print("Start pump:", tank_level_pct < 30 and power_ok)
```

Output:

```text
Start pump: True
```

**Example 2: either is enough**

```python
temperature_c = 1620
pressure_bar = 2.1
print("Alarm:", temperature_c > 1600 or pressure_bar > 3)
```

Output:

```text
Alarm: True
```

**Example 3: a range check**

A value inside a band can be written as it is in mathematics:

$$18 \le T \le 26$$

```python
room_temp_c = 24
print(18 <= room_temp_c <= 26)
print(not (18 <= room_temp_c <= 26))
```

Output:

```text
True
False
```

**Common mistake: an incomplete second condition**

```python
grade = "Fe415"
print(grade == "Fe500" or "Fe550")
```

Output:

```text
Fe550
```

This does not print `False`. Python reads it as `(grade == "Fe500") or "Fe550"`, and non-empty text counts as true. Each side needs a full comparison:

```python
grade = "Fe415"
print(grade == "Fe500" or grade == "Fe550")
```

Output:

```text
False
```

---

## 3. if, elif, else

**Concept.** So far every line of a program ran, in order. An `if` statement lets the program **choose**: a block of code runs only when its condition is `True`. This is the step from a calculator to a program that makes decisions.

```text
if condition:
    statements when True
elif another_condition:
    statements when the first is False and this is True
else:
    statements when all are False
```

Two points of grammar carry meaning. Each condition line ends with a colon. The lines belonging to it are **indented** by four spaces, and indentation is how Python knows where the block ends.

In an `if`/`elif`/`else` chain, conditions are tested from the top and **only the first true one runs**. The order therefore matters: put the strictest limit first.

**Example 1: act only when needed**

```python
deflection_mm = 14
limit_mm = 12
if deflection_mm > limit_mm:
    print("Deflection exceeds limit")
print("Check complete")
```

Output:

```text
Deflection exceeds limit
Check complete
```

**Example 2: two outcomes**

```python
power_factor = 0.82
if power_factor >= 0.9:
    print("Power factor acceptable")
else:
    print("Consider capacitor correction")
```

Output:

```text
Consider capacitor correction
```

**Example 3: several bands**

A sample classification of furnace temperature:

```python
temp_c = float(input("Furnace temperature (C): "))
if temp_c >= 1600:
    status = "Overheated"
elif temp_c >= 1500:
    status = "Ready to tap"
elif temp_c >= 1200:
    status = "Heating"
else:
    status = "Cold"
print("Status:", status)
```

Output:

```text
Furnace temperature (C): 1480
Status: Heating
```

**Common mistake: wrong order of conditions**

```python
marks = 82
if marks >= 40:
    print("Pass")
elif marks >= 75:
    print("Distinction")
```

Output:

```text
Pass
```

82 passes the first test, so the second is never reached. Corrected:

```python
marks = 82
if marks >= 75:
    print("Distinction")
elif marks >= 40:
    print("Pass")
else:
    print("Fail")
```

Output:

```text
Distinction
```

---

## 4. Nested conditions

**Concept.** Some questions make sense only after another is answered. There is no point judging insulation resistance if the equipment was never tested. A *nested* condition places one `if` inside another, and the inner test runs only when the outer one is true.

Use nesting when the second question depends on the first. If the two are simply both required, `and` is shorter and clearer. More than two levels is usually hard to read.

**Example 1: check availability first**

```python
tested = True
resistance_mohm = 0.6
if tested:
    if resistance_mohm >= 1:
        print("Insulation OK")
    else:
        print("Insulation weak")
else:
    print("Test pending")
```

Output:

```text
Insulation weak
```

**Example 2: guard against division by zero**

```python
cost = float(input("Cost (Rs): "))
area = float(input("Area (sq m): "))
if area > 0:
    print("Rate:", round(cost / area, 2))
else:
    print("Area must be positive")
```

Output:

```text
Cost (Rs): 45
Area (sq m): 0
Area must be positive
```

**Example 3: rule depends on category**

```python
room_type = "office"
lux = 280
if room_type == "office":
    if lux >= 300:
        print("Lighting adequate")
    else:
        print("Add lighting")
else:
    if lux >= 100:
        print("Lighting adequate")
    else:
        print("Add lighting")
```

Output:

```text
Add lighting
```

**Common mistake: wrong indentation**

```python
load_kn = 90
if load_kn > 80:
print("High load")
```

Output:

```text
SyntaxError: expected an indented block after 'if' statement on line 2
```

Corrected:

```python
load_kn = 90
if load_kn > 80:
    print("High load")
```

Output:

```text
High load
```

---

## 5. Conditional expression

**Concept.** Often a decision only picks one of two values. A *conditional expression* does this in one line. It produces a value, so it can sit on the right of `=` or inside `print()`.

```text
value_if_true if condition else value_if_false
```

Use it for short choices. When there are several bands or several actions, the full `if` statement is easier to read.

**Example 1: label a result**

```python
strength = 27.5
result = "Pass" if strength >= 25 else "Fail"
print(result)
```

Output:

```text
Pass
```

**Example 2: apply a penalty rate**

```python
units = 620
rate = 9.0 if units > 500 else 7.5
print("Bill (Rs):", units * rate)
```

Output:

```text
Bill (Rs): 5580.0
```

**Example 3: cap a value**

```python
efficiency = 104
reported = 100 if efficiency > 100 else efficiency
print("Reported efficiency:", reported)
```

Output:

```text
Reported efficiency: 100
```

**Common mistake: leaving out `else`**

```python
load = 40
status = "High" if load > 50
```

Output:

```text
SyntaxError: expected 'else' after 'if' expression
```

Both outcomes are required:

```python
load = 40
status = "High" if load > 50 else "Normal"
print(status)
```

Output:

```text
Normal
```

---

## In-class build: grade a concrete cube strength reading

**Problem.** A 150 mm cube is crushed in a testing machine. Read the failure load and the required strength, compute the compressive strength and report a result.

$$f = \frac{P \times 1000}{150 \times 150} \;\; \text{MPa, with } P \text{ in kN}$$

The bands below are a classroom rule, not a design code provision.

| Strength | Result |
|---|---|
| at least required + 4 | Good |
| at least required | Acceptable |
| below required | Rejected |

**Steps**

1. Read both values and convert them.
2. Reject impossible input.
3. Compute the strength.
4. Test the strictest band first.

```python
load_kn = float(input("Failure load (kN): "))
required = float(input("Required strength (MPa): "))

if load_kn <= 0:
    print("Invalid load")
else:
    strength = load_kn * 1000 / (150 * 150)
    if strength >= required + 4:
        result = "Good"
    elif strength >= required:
        result = "Acceptable"
    else:
        result = "Rejected"
    print("Strength (MPa):", round(strength, 2))
    print("Result:", result)
```

Output:

```text
Failure load (kN): 680
Required strength (MPa): 25
Strength (MPa): 30.22
Result: Good
```

---

## Sample exercises

All limits are sample values for practice.

### E1. Voltage check
Supply should be within 230 V ± 6%. Read a voltage and report whether it is within limits.

```python
voltage = float(input("Voltage (V): "))
if 230 * 0.94 <= voltage <= 230 * 1.06:
    print("Within limits")
else:
    print("Outside limits")
```

Output:

```text
Voltage (V): 247
Outside limits
```

### E2. Soil description
Read the percentage of particles finer than 75 micron. Above 50 is fine-grained, otherwise coarse-grained.

```python
fines = float(input("Fines (%): "))
kind = "Fine-grained" if fines > 50 else "Coarse-grained"
print(kind)
```

Output:

```text
Fines (%): 62
Fine-grained
```

### E3. Electricity slab
Units up to 100 cost Rs 4, above 100 and up to 300 cost Rs 6, above 300 cost Rs 8. The rate of the slab reached applies to all units.

```python
units = int(input("Units: "))
if units <= 100:
    rate = 4
elif units <= 300:
    rate = 6
else:
    rate = 8
print("Bill (Rs):", units * rate)
```

Output:

```text
Units: 240
Bill (Rs): 1440
```

### E4. Room area rule
A bedroom must be at least 9.5 sq m in area and 2.4 m in width. Read length and width.

```python
length = float(input("Length (m): "))
width = float(input("Width (m): "))
if length * width >= 9.5 and width >= 2.4:
    print("Satisfies the rule")
else:
    print("Does not satisfy the rule")
```

Output:

```text
Length (m): 4
Width (m): 2.2
Does not satisfy the rule
```

### E5. Stainless steel check
A sample is treated as stainless if chromium is at least 10.5% and carbon at most 1.2%.

```python
chromium = float(input("Cr (%): "))
carbon = float(input("C (%): "))
if chromium >= 10.5 and carbon <= 1.2:
    print("Stainless")
else:
    print("Not stainless")
```

Output:

```text
Cr (%): 18
C (%): 0.08
Stainless
```

---

## Challenge exercises

### C1. Cable selection check
Read current (A) and one-way length (m) of a 4 sq mm copper cable rated 32 A. Voltage drop is $V_d = I \cdot \rho \cdot 2L / A$ with $\rho = 0.0172$. Accept only if current is within rating and drop is at most 3% of 230 V. State the reason for rejection.

```python
current = float(input("Current (A): "))
length = float(input("Length (m): "))
drop_pct = current * 0.0172 * 2 * length / 4 / 230 * 100
print("Drop (%):", round(drop_pct, 2))

if current > 32:
    print("Rejected: current exceeds rating")
elif drop_pct > 3:
    print("Rejected: voltage drop too high")
else:
    print("Accepted")
```

Output:

```text
Current (A): 28
Length (m): 40
Drop (%): 4.19
Rejected: voltage drop too high
```

### C2. Beam stress report
Read a point load $W$ (kN) at mid-span, span $L$ (m), width $b$ and depth $d$ (mm). Compute

$$M = \frac{WL}{4}, \quad Z = \frac{bd^2}{6}, \quad \sigma = \frac{M}{Z}$$

Allowable stress is 10 MPa. Report "Safe", "Safe but near limit" (above 90% of allowable) or "Unsafe". Reject non-positive inputs.

```python
load = float(input("Load (kN): "))
span = float(input("Span (m): "))
b = float(input("Width (mm): "))
d = float(input("Depth (mm): "))

if load <= 0 or span <= 0 or b <= 0 or d <= 0:
    print("All values must be positive")
else:
    moment = load * 1000 * span * 1000 / 4    # N mm
    z = b * d ** 2 / 6                        # mm cubed
    stress = moment / z
    print("Stress (MPa):", round(stress, 2))
    if stress > 10:
        print("Unsafe")
    elif stress > 9:
        print("Safe but near limit")
    else:
        print("Safe")
```

Output:

```text
Load (kN): 12
Span (m): 3
Width (mm): 100
Depth (mm): 200
Stress (MPa): 13.5
Unsafe
```

### C3. Project status
Read planned cost, actual cost and percentage of work completed. Expected cost so far is planned × completed / 100. Report "Over budget" if actual exceeds expected by more than 5%, "Under budget" if below expected by more than 5%, otherwise "On budget". If over budget and more than half complete, also print "Escalate".

```python
planned = float(input("Planned cost (Rs): "))
actual = float(input("Actual cost (Rs): "))
done = float(input("Work completed (%): "))

expected = planned * done / 100
if actual > expected * 1.05:
    print("Over budget")
    if done > 50:
        print("Escalate")
elif actual < expected * 0.95:
    print("Under budget")
else:
    print("On budget")
```

Output:

```text
Planned cost (Rs): 5000000
Actual cost (Rs): 3400000
Work completed (%): 60
Over budget
Escalate
```

---

## Quick reference

| Need | Code |
|---|---|
| Equal, not equal | `a == b`, `a != b` |
| Range | `low <= x <= high` |
| Both, either, opposite | `and`, `or`, `not` |
| One action | `if c:` |
| Two outcomes | `if c:` ... `else:` |
| Several bands | `if` ... `elif` ... `else` |
| Pick a value | `a if c else b` |
| Close decimals | `abs(a - b) < 0.001` |

---

## Questions

**Q1.** What is the difference between `=` and `==`?

**Q2.** Why does the order of conditions matter in an `if`/`elif` chain?

**Q3.** How does an `if`/`elif` chain differ from two separate `if` statements?

**Q4.** What role does indentation play in Python?

**Q5.** When is a conditional expression preferable to an `if` statement?

**Q6.** (Coding) Read a water pH value. Print "Acidic" below 6.5, "Alkaline" above 8.5, otherwise "Acceptable".

**Q7.** (Coding) Read three daily temperatures and print the highest without using `max()`.

**Q8.** (Coding) Read a motor's rated and measured current. Print "Overload" if measured exceeds rated by more than 10%.

**Q9.** (Find the error)

```python
load = float(input("Load (kN): "))
if load > 50
    print("Heavy")
```

**Q10.** (What does this code do?) Give the output and explain.

```python
reading = 75
if reading > 50:
    print("Check")
if reading > 70:
    print("Alert")
else:
    print("Normal")
```

<div style="page-break-after: always"></div>

---

## Instructor key (remove before sharing)

**A1.** `=` assigns a value to a name. `==` compares two values and gives a `bool`.

**A2.** Only the first true branch runs, so a loose condition placed first hides stricter ones.

**A3.** A chain runs at most one branch. Separate `if` statements are each tested.

**A4.** It defines which lines belong to a block.

**A5.** When the only job is to choose between two values.

**A6.**

```python
ph = float(input("pH: "))
if ph < 6.5:
    print("Acidic")
elif ph > 8.5:
    print("Alkaline")
else:
    print("Acceptable")
```

Output:

```text
pH: 5.9
Acidic
```

**A7.**

```python
a = float(input("Day 1: "))
b = float(input("Day 2: "))
c = float(input("Day 3: "))
highest = a
if b > highest:
    highest = b
if c > highest:
    highest = c
print("Highest:", highest)
```

Output:

```text
Day 1: 38
Day 2: 41
Day 3: 39
Highest: 41.0
```

**A8.**

```python
rated = float(input("Rated (A): "))
measured = float(input("Measured (A): "))
if measured > rated * 1.10:
    print("Overload")
else:
    print("Normal load")
```

Output:

```text
Rated (A): 10
Measured (A): 11.5
Overload
```

**A9.** The colon is missing after `if load > 50`.

**A10.** The two `if` statements are independent, and `else` belongs only to the second.

```python
reading = 75
if reading > 50:
    print("Check")
if reading > 70:
    print("Alert")
else:
    print("Normal")
```

Output:

```text
Check
Alert
```
