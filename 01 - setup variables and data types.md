# Lecture 1: Setup, Variables and Data Types

**After this lecture you can**

- Run Python from a script and from a Jupyter notebook
- Store engineering quantities in variables with suitable data types
- Convert between types and take input from a user
- Turn a formula into a working calculation

---

## 1. Running Python

**Concept.** A computer cannot act on Python text directly. A program called the *interpreter* reads your code, translates it and executes it, one statement after another from the top. If line 5 fails while running, lines 1 to 4 have already done their work and nothing after line 5 runs. A grammar mistake (a *syntax error*) is different: Python finds it before running, so no line of that script executes.

You can talk to the interpreter in three ways. The `>>>` prompt suits a quick check. A script suits a job you will repeat, such as a monthly meter report. A notebook suits exploration, where you want to see each result before deciding the next step. The language is the same in all three.

| Tool | What it is | Use it for |
|---|---|---|
| Interpreter (`>>>`) | Type one line, see the result | Quick checks |
| Script (`.py` file) | A saved program, run as a whole | Repeatable jobs |
| Jupyter notebook (`.ipynb`) | Code cells, output and notes together | Data exploration, lab records |
| VS Code | Editor that runs both scripts and notebooks | Daily work |

**Setup**

1. Install Python 3.12 or newer from python.org. On Windows, tick "Add python.exe to PATH".
2. Install VS Code and its *Python* and *Jupyter* extensions.
3. Create a folder for the course and open it in VS Code.

Check the installation in a terminal (use `python3` on macOS or Linux):

```text
python --version
```

`print()` displays values. Text goes in quotes. Items separated by commas are printed with a space between them. A line starting with `#` is a comment, which Python ignores.

The examples move from a single statement to a short program. Watch the order of the output: it follows the order of the lines.

**Example 1: one line**

```python
print("Site survey started")
```

Output:

```text
Site survey started
```

**Example 2: a calculation**

```python
# area of a 5 m x 4 m room
print("Area (sq m):", 5 * 4)
```

Output:

```text
Area (sq m): 20
```

**Example 3: a script with several lines, run top to bottom**

```python
print("Project: Staff quarters")
print("Columns:", 24)
print("Concrete per column (cum):", 0.45)
print("Total concrete (cum):", 24 * 0.45)
```

Output:

```text
Project: Staff quarters
Columns: 24
Concrete per column (cum): 0.45
Total concrete (cum): 10.8
```

**Common mistake: missing quotes around text**

```python
print(Site survey)
```

Output:

```text
SyntaxError: invalid syntax. Perhaps you forgot a comma?
```

Python reads `Site survey` as code, not text. Corrected:

```python
print("Site survey")
```

Output:

```text
Site survey
```

---

## 2. Variables

**Concept.** A spreadsheet formula such as `=B2*C2` is hard to read because the cells have no meaning. A variable gives a value a meaningful name, so `length_m * width_m` explains itself. You also change a figure in one place, and every later calculation uses the new one.

Think of a variable as a label tied to a value, not a fixed box. Assigning again moves the label to a new value. Python does not remember formulas: if you compute `area` and later change `length_m`, `area` keeps its old value until you calculate it again.

```text
name = value
```

The right side is evaluated first, then the name on the left refers to the result. `=` means "assign", not "is equal to".

**Naming rules**

| Rule | Valid | Invalid |
|---|---|---|
| Letters, digits, `_` only | `beam_length` | `beam-length` |
| Cannot start with a digit | `load_2` | `2_load` |
| Case matters | `Temp` and `temp` differ | |
| Not a reserved word | `class_name` | `class` |

Put units in the name: `span_m`, `load_kn`, `temp_c`.

In the examples, read each assignment as "compute the right side, then give the result this name".

**Example 1: store and use**

```python
length_m = 6.0
width_m = 4.5
area_sqm = length_m * width_m
print("Floor area (sq m):", area_sqm)
```

Output:

```text
Floor area (sq m): 27.0
```

**Example 2: a variable can change**

```python
meter_reading_kwh = 1520
print("Start:", meter_reading_kwh)
meter_reading_kwh = meter_reading_kwh + 85
print("After one day:", meter_reading_kwh)
meter_reading_kwh += 90      # short form of x = x + 90
print("After two days:", meter_reading_kwh)
```

Output:

```text
Start: 1520
After one day: 1605
After two days: 1695
```

**Example 3: formula with several variables**

Stress on a bar:

$$\sigma = \frac{F}{A}, \qquad A = \frac{\pi d^2}{4}$$

```python
force_n = 50000
diameter_mm = 20
area_sqmm = 3.14159 * diameter_mm ** 2 / 4
stress_mpa = force_n / area_sqmm
print("Area (sq mm):", round(area_sqmm, 2))
print("Stress (MPa):", round(stress_mpa, 2))
```

Output:

```text
Area (sq mm): 314.16
Stress (MPa): 159.16
```

`round(value, 2)` keeps two decimal places.

**Common mistake: using a name before assigning it, or misspelling it**

```python
beam_span = 8
print(beam_spam)
```

Output:

```text
NameError: name 'beam_spam' is not defined
```

Corrected:

```python
beam_span = 8
print(beam_span)
```

Output:

```text
8
```

---

## 3. Data types

**Concept.** To the computer, `25` (a number) and `"25"` (two text characters) are different things. The *type* of a value tells Python how to store it and which operations make sense. Numbers can be divided; text can be joined; a yes/no value can answer a condition.

You do not declare types in Python. The type comes from the value you write, and the same name can later refer to a value of another type. This is convenient, but it means you must know what a variable holds, especially when data comes from a user or a file. `None` is useful for "not measured yet", which is not the same as a reading of zero.

| Type | Holds | Engineering example |
|---|---|---|
| `int` | Whole numbers | Number of columns: `24` |
| `float` | Decimal numbers | Cube strength: `27.4` |
| `str` | Text | Alloy grade: `"SS304"` |
| `bool` | `True` or `False` | Pump running: `True` |
| `None` | No value yet | Test result not received |

`type()` tells you the type of a value.

First ask Python what type it sees, then see why the answer matters.

**Example 1: the five types**

```python
print(type(24))
print(type(27.4))
print(type("SS304"))
print(type(True))
print(type(None))
```

Output:

```text
<class 'int'>
<class 'float'>
<class 'str'>
<class 'bool'>
<class 'NoneType'>
```

**Example 2: a furnace record**

```python
furnace_id = "F-02"
charges_today = 6
temperature_c = 1540.5
is_running = True
lab_result = None
print(furnace_id, charges_today, temperature_c, is_running, lab_result)
print(type(temperature_c))
```

Output:

```text
F-02 6 1540.5 True None
<class 'float'>
```

**Example 3: the same operator behaves differently by type**

```python
print(12 + 8)          # adds numbers
print("12" + "8")      # joins text
print("-" * 20)        # repeats text
```

Output:

```text
20
128
--------------------
```

Floats are stored approximately, so round them when you display them:

```python
print(0.1 + 0.2)
print(round(0.1 + 0.2, 2))
```

Output:

```text
0.30000000000000004
0.3
```

**Common mistake: mixing text and numbers**

```python
floors = 5
print("Floors: " + floors)
```

Output:

```text
TypeError: can only concatenate str (not "int") to str
```

Corrected, using a comma or `str()`:

```python
floors = 5
print("Floors:", floors)
print("Floors: " + str(floors))
```

Output:

```text
Floors: 5
Floors: 5
```

---

## 4. Operators

**Concept.** An operator combines values to produce a new value, and an *expression* is any such combination. Python evaluates an expression in a fixed order of precedence, much like school algebra. When a formula has a fraction, the whole numerator and the whole denominator usually need brackets, because on paper the fraction bar does that job and in code nothing does.

`//` and `%` answer the two questions of packing problems: how many whole pieces fit, and how much is left over.

| Operator | Meaning | Example | Result |
|---|---|---|---|
| `+` `-` `*` | Add, subtract, multiply | `7 * 3` | `21` |
| `/` | Divide, always gives `float` | `7 / 2` | `3.5` |
| `//` | Floor division | `7 // 2` | `3` |
| `%` | Remainder | `7 % 2` | `1` |
| `**` | Power | `7 ** 2` | `49` |

Order: brackets, then `**`, then `* / // %`, then `+ -`.

Each example below starts from a practical question. Decide the formula first, then write it as an expression.

**Example 1: cutting reinforcement bars**

```python
bar_length_m = 12
piece_m = 2.5
pieces = bar_length_m // piece_m
waste_m = bar_length_m % piece_m
print("Pieces:", pieces)
print("Offcut (m):", waste_m)
```

Output:

```text
Pieces: 4.0
Offcut (m): 2.0
```

**Example 2: minutes to hours**

```python
pump_minutes = 437
print(pump_minutes // 60, "h", pump_minutes % 60, "min")
```

Output:

```text
7 h 17 min
```

**Example 3: electrical power and monthly energy**

$$P = V I \cos\phi, \qquad E = \frac{P t}{1000}$$

```python
voltage_v = 230
current_a = 8.5
power_factor = 0.85
hours = 6 * 30
power_w = voltage_v * current_a * power_factor
energy_kwh = power_w * hours / 1000
print("Power (W):", round(power_w, 1))
print("Monthly energy (kWh):", round(energy_kwh, 1))
```

Output:

```text
Power (W): 1661.8
Monthly energy (kWh): 299.1
```

**Common mistake: missing brackets**

Average of two readings:

```python
print(30 + 34 / 2)      # wrong: divides only 34
print((30 + 34) / 2)    # correct
```

Output:

```text
47.0
32.0
```

---

## 5. Type conversion and input

**Concept.** `input()` pauses the program, waits for the user to type and press Enter, and hands back what was typed. It **always returns a `str`**, even when the user types digits, because Python cannot guess whether `560001` is a quantity or a postal code.

*Conversion* creates a new value of another type from an existing one. A safe habit is to convert at the moment of reading, so the rest of the program works only with numbers. Conversion fails with an error if the text is not a valid number, such as `12 kN`.

| Function | Converts to | Example | Result |
|---|---|---|---|
| `int()` | whole number | `int("42")` | `42` |
| `float()` | decimal | `float("2.5")` | `2.5` |
| `str()` | text | `str(42)` | `"42"` |
| `bool()` | True/False | `bool(0)`, `bool("")` | `False` |

Note how each conversion changes what the next operation does.

**Example 1: conversion**

```python
print(int("25") + 5)
print(float("7.85") * 2)
print(int(9.9))          # cuts the decimal part, does not round
print(round(9.9))
print(bool(0), bool(3), bool(""), bool("No"))
```

Output:

```text
30
15.7
9
10
False True False True
```

**Example 2: read a name**

```python
name = input("Engineer name: ")
print("Report prepared by", name)
```

Output:

```text
Engineer name: Asha
Report prepared by Asha
```

**Example 3: read numbers**

```python
wall_length_m = float(input("Wall length (m): "))
thickness_m = float(input("Thickness (m): "))
height_m = 3.0
volume_cum = wall_length_m * height_m * thickness_m
print("Masonry volume (cum):", round(volume_cum, 2))
```

Output:

```text
Wall length (m): 10
Thickness (m): 0.23
Masonry volume (cum): 6.9
```

**Common mistake: calculating with unconverted input**

```python
load1 = input("Load 1 (kN): ")
load2 = input("Load 2 (kN): ")
print("Total:", load1 + load2)
```

Output:

```text
Load 1 (kN): 12
Load 2 (kN): 15
Total: 1215
```

The text was joined, with no error message. Corrected:

```python
load1 = float(input("Load 1 (kN): "))
load2 = float(input("Load 2 (kN): "))
print("Total:", load1 + load2)
```

Output:

```text
Load 1 (kN): 12
Load 2 (kN): 15
Total: 27.0
```

---

## In-class build: unit converter and area calculator

**Problem.** Read a room's length and width in feet. Report the area in sq ft and sq m, and the flooring cost at a rate per sq m.

**Steps**

1. Read three values and convert them to `float`.
2. Area: $A_{ft} = L \times W$
3. Convert: $A_m = A_{ft} \times 0.3048^2$
4. Cost: $C = A_m \times r$
5. Print rounded results.

```python
FT_TO_M = 0.3048      # capitals mark a constant

length_ft = float(input("Length (ft): "))
width_ft = float(input("Width (ft): "))
rate = float(input("Flooring rate (Rs per sq m): "))

area_sqft = length_ft * width_ft
area_sqm = area_sqft * FT_TO_M ** 2
cost = area_sqm * rate

print("-" * 30)
print("Area (sq ft):", round(area_sqft, 2))
print("Area (sq m):", round(area_sqm, 2))
print("Cost (Rs):", round(cost, 2))
```

Output:

```text
Length (ft): 15
Width (ft): 12
Flooring rate (Rs per sq m): 850
------------------------------
Area (sq ft): 180.0
Area (sq m): 16.72
Cost (Rs): 14214.17
```

---

## Sample exercises

All values are sample data.

### E1. Weight of a steel plate
Read length, width and thickness in metres. Density is 7850 kg/m³. Print the mass: $m = \rho L W t$.

```python
length = float(input("Length (m): "))
width = float(input("Width (m): "))
thickness = float(input("Thickness (m): "))
mass_kg = 7850 * length * width * thickness
print("Mass (kg):", round(mass_kg, 2))
```

Output:

```text
Length (m): 2
Width (m): 1
Thickness (m): 0.01
Mass (kg): 157.0
```

### E2. Temperature conversion
Read a temperature in °C and print it in °F and K.

```python
temp_c = float(input("Temperature (C): "))
temp_f = temp_c * 9 / 5 + 32
temp_k = temp_c + 273.15
print("F:", round(temp_f, 2))
print("K:", round(temp_k, 2))
```

Output:

```text
Temperature (C): 1540
F: 2804.0
K: 1813.15
```

### E3. Electricity bill
Read previous and present meter readings (kWh). The rate is Rs 7.50 per unit and the fixed charge is Rs 120.

```python
previous = int(input("Previous reading: "))
present = int(input("Present reading: "))
units = present - previous
bill = units * 7.50 + 120
print("Units:", units)
print("Bill (Rs):", bill)
```

Output:

```text
Previous reading: 4520
Present reading: 4815
Units: 295
Bill (Rs): 2332.5
```

### E4. Bricks for a wall
A wall is 8 m long, 3 m high and 0.23 m thick. One brick with mortar occupies 0.20 × 0.10 × 0.10 m. Estimate the number of bricks with 5% wastage.

```python
wall_volume = 8 * 3 * 0.23
brick_volume = 0.20 * 0.10 * 0.10
bricks = wall_volume / brick_volume
with_wastage = bricks * 1.05
print("Bricks:", round(bricks))
print("With 5% wastage:", round(with_wastage))
```

Output:

```text
Bricks: 2760
With 5% wastage: 2898
```

### E5. Alloy composition
Read the masses (kg) of iron, chromium and nickel in a melt. Print the percentage of chromium and nickel.

```python
iron = float(input("Iron (kg): "))
chromium = float(input("Chromium (kg): "))
nickel = float(input("Nickel (kg): "))
total = iron + chromium + nickel
print("Cr %:", round(chromium / total * 100, 2))
print("Ni %:", round(nickel / total * 100, 2))
```

Output:

```text
Iron (kg): 370
Chromium (kg): 90
Nickel (kg): 40
Cr %: 18.0
Ni %: 8.0
```

---

## Challenge exercises

### C1. Conductor resistance and voltage drop
Read the one-way length (m), cross-section (sq mm) and current (A) of a copper cable. Use $\rho = 0.0172\ \Omega\,mm^2/m$.

$$R = \frac{\rho \cdot 2L}{A}, \quad V_d = IR, \quad \%V_d = \frac{V_d}{230} \times 100, \quad P_{loss} = I^2 R$$

```python
length_m = float(input("Length (m): "))
area_sqmm = float(input("Cross-section (sq mm): "))
current_a = float(input("Current (A): "))

resistance = 0.0172 * 2 * length_m / area_sqmm
drop_v = current_a * resistance
drop_pct = drop_v / 230 * 100
loss_w = current_a ** 2 * resistance

print("Resistance (ohm):", round(resistance, 3))
print("Voltage drop (V):", round(drop_v, 2))
print("Drop (%):", round(drop_pct, 2))
print("Power loss (W):", round(loss_w, 1))
```

Output:

```text
Length (m): 40
Cross-section (sq mm): 4
Current (A): 18
Resistance (ohm): 0.344
Voltage drop (V): 6.19
Drop (%): 2.69
Power loss (W): 111.5
```

### C2. Concrete materials
For a slab, read length, width and thickness (m). Dry volume is 1.54 × wet volume. The mix is 1 : 1.5 : 3 (cement : sand : aggregate). One cement bag is 0.0347 m³. Print whole bags to buy, and the sand and aggregate volumes.

```python
length = float(input("Length (m): "))
width = float(input("Width (m): "))
thickness = float(input("Thickness (m): "))

dry_volume = length * width * thickness * 1.54
parts = 1 + 1.5 + 3
cement = dry_volume * 1 / parts
sand = dry_volume * 1.5 / parts
aggregate = dry_volume * 3 / parts

bags = cement / 0.0347
whole_bags = int(-(-bags // 1))     # rounds up

print("Cement bags:", whole_bags)
print("Sand (cum):", round(sand, 2))
print("Aggregate (cum):", round(aggregate, 2))
```

Output:

```text
Length (m): 5
Width (m): 4
Thickness (m): 0.125
Cement bags: 21
Sand (cum): 1.05
Aggregate (cum): 2.1
```

`-(-x // 1)` rounds up, because floor division always rounds downwards.

### C3. Project time and cost
An excavation is read in m³. One machine digs 18 m³ per hour, 8 hours a day, at Rs 1400 per hour. Print full days, remaining hours and total cost.

```python
volume = float(input("Excavation (cum): "))
hours = volume / 18
full_days = int(hours // 8)
extra_hours = hours % 8
cost = hours * 1400

print("Machine hours:", round(hours, 2))
print("Full days:", full_days)
print("Extra hours:", round(extra_hours, 2))
print("Cost (Rs):", round(cost))
```

Output:

```text
Excavation (cum): 950
Machine hours: 52.78
Full days: 6
Extra hours: 4.78
Cost (Rs): 73889
```

---

## Quick reference

| Task | Code |
|---|---|
| Show output | `print("Area:", area)` |
| Assign | `span_m = 8` |
| Update | `total += value` |
| Find type | `type(x)` |
| Text input | `name = input("Name: ")` |
| Number input | `x = float(input("x: "))` |
| Round | `round(x, 2)` |
| Quotient, remainder | `a // b`, `a % b` |
| Power, square root | `a ** 2`, `a ** 0.5` |
| Comment | `# note` |

---

## Questions

**Q1.** How does running a script differ from running cells in a Jupyter notebook?

**Q2.** What does `=` do in Python? Why is `x = x + 1` valid?

**Q3.** Name the data type you would use for each: number of piles, soil density, rebar grade "Fe500", whether a test passed.

**Q4.** Why must the result of `input()` often be converted?

**Q5.** Differentiate `/`, `//` and `%` with one example.

**Q6.** (Coding) Read the radius and height of a cylindrical water tank in metres. Print its capacity in litres.

**Q7.** (Coding) Read the distance (km) and fuel used (litres) by a site vehicle. Print km per litre and the fuel cost at Rs 94 per litre.

**Q8.** (Coding) Read a duration in seconds and print it as hours, minutes and seconds.

**Q9.** (Find the error) The program should print the total load. It fails. Why, and how do you fix it?

```python
dead_load = input("Dead load (kN): ")
live_load = 12.5
total = dead_load + live_load
print("Total:", total)
```

**Q10.** (What does this code do?) Explain it and give the output.

```python
mass_g = 790
volume_cc = 100
density = mass_g / volume_cc
print("Density (g/cc):", density)
print(int(density), round(density))
```

<div style="page-break-after: always"></div>

---

## Instructor key (remove before sharing)

**A1.** A script runs the whole file from the top each time. Notebook cells run one at a time, in any order, and keep variables in memory.

**A2.** It assigns. The right side is computed using the old value of `x`, then `x` is bound to the result.

**A3.** `int`, `float`, `str`, `bool`.

**A4.** It always returns text, so arithmetic fails or joins the text.

**A5.** `7 / 2` is `3.5`, `7 // 2` is `3`, `7 % 2` is `1`.

**A6.**

```python
r = float(input("Radius (m): "))
h = float(input("Height (m): "))
litres = 3.14159 * r ** 2 * h * 1000
print("Capacity (L):", round(litres))
```

Output:

```text
Radius (m): 1.5
Height (m): 2
Capacity (L): 14137
```

**A7.**

```python
distance = float(input("Distance (km): "))
fuel = float(input("Fuel (L): "))
print("km per litre:", round(distance / fuel, 2))
print("Fuel cost (Rs):", round(fuel * 94, 2))
```

Output:

```text
Distance (km): 240
Fuel (L): 16
km per litre: 15.0
Fuel cost (Rs): 1504.0
```

**A8.**

```python
total = int(input("Seconds: "))
hours = total // 3600
minutes = total % 3600 // 60
seconds = total % 60
print(hours, "h", minutes, "min", seconds, "s")
```

Output:

```text
Seconds: 7384
2 h 3 min 4 s
```

**A9.** `dead_load` is a `str`, and text cannot be added to a `float` (`TypeError`). Use `dead_load = float(input("Dead load (kN): "))`.

**A10.** It computes density from mass and volume. `int()` cuts the decimals and `round()` goes to the nearest whole number.

```python
mass_g = 790
volume_cc = 100
density = mass_g / volume_cc
print("Density (g/cc):", density)
print(int(density), round(density))
```

Output:

```text
Density (g/cc): 7.9
7 8
```
