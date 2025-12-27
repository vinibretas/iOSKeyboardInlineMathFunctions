# iOS Keyboard Inline Math — Hidden Unit Wrapper Functions

These functions are evaluated inline by the iOS keyboard when typing an expression followed by `=`.
They are **unit normalizers / converters** implemented by Apple’s internal parser (undocumented; subject to change).
Along side these there are also the math functions line `ln`, `sin` etc but the ones listed here aren't widely documented
but are neat and useful.

## Temperature

| Function | Domain (input unit) | Output          |
| -------- | ------------------- | --------------- |
| `f(x)`   | Celsius (°C)        | Fahrenheit (°F) |
| `C(x)`   | Fahrenheit (°F)     | Celsius (°C)    |
| `K(x)`   | Kelvin (K)          | Celsius (°C)    |

Examples:

```
f(212)=100 °C
C(36)=96.8 °F
K(273.15)=0 °C
```

---

## Time

### Wrapper functions (confirmed)

| Function | Domain       | Output behavior                       |
| -------- | ------------ | ------------------------------------- |
| `ns(x)`  | nanoseconds  | scales to nearby time unit (e.g., µs) |
| `μs(x)`  | microseconds | scales to nearby time unit (e.g., ns) |
| `ms(x)`  | milliseconds | scales to nearby time unit (e.g., µs) |
| `s(x)`   | seconds      | decomposes into minutes + seconds     |
| `h(x)`   | hours        | scales to days (fractional)           |
| `d(x)`   | days         | scales to weeks (fractional)          |
| `wk(x)`  | weeks        | scales to days                        |
| `yr(x)`  | years        | scales to weeks                       |

Examples (your verified results):

```
s(1863)=31 mins 3 secs
h(1.5)=0.625 days
d(1)=0.143 wk
wk(1)=7 days
yr(1)=52.143 wk
ms(1)=1000 μsecs
μs(1)=1000 nsecs
ns(1)=0.001 μsecs
```

### Notes

* `μs(x)` requires the **Greek mu** `μ` (ASCII `us(x)` may fail depending on keyboard/parser locale).
* Output unit labels are locale-dependent (`mins`, `secs`, decimal comma, etc.).
* I personally use the [The Math Keyboard](https://apps.apple.com/us/app/the-math-keyboard/id917470088) for typing greek letters such as `µ` and other math symbols
---

## Length

| Function | Domain | Output        |
| -------- | ------ | ------------- |
| `m(x)`   | meters | feet + inches |

Example:

```
m(1)=3 ft 3.37 in
```

---

## Power / Energy

| Function | Domain | Output  |
| -------- | ------ | ------- |
| `w(x)`   | watts  | BTU/min |

Example:

```
w(1)=0.0569 BTUs/min
```

---

## Unit tokens (not wrappers)

| Token | Meaning |
| ----- | ------- |
| `deg` | degrees |
| `rad` | radians |

Examples:

```
1 deg = 0.0175 rad
1 rad = 57.296 degs
```

---

## Observed heuristic (not guaranteed)

If a unit **appears as an output** of a wrapper (e.g., `wk` appears in `d(1)=... wk`), there is **often** a corresponding wrapper of the form `unit(x)` (e.g., `wk(1)=7 days`). This is an empirical pattern and may not hold for all units.

---

## Confirmed missing / not working (on your device)

These did not work in your tests:

* `y(x)` (use `yr(x)` instead)
* `rpm(x)`
* `Hz(x)`

(Keep this section per-device / per-iOS-version; it may vary.)

---

Here is the **corrected, GitHub-appropriate “Contributing” section**, aligned with what you just specified and clearly separating **suggestions vs. pull requests**.

This version removes the bogus probe examples and explicitly welcomes speculation **in issues only**.

---

## Contributing

This repository documents **empirically observed behavior** of the iOS keyboard inline math parser.
Because Apple provides **no official documentation** (as far as I'm aware), everything here is based on testing.

The current content reflects **my own verified findings** on my device and locale.
There are almost certainly **more wrappers, tokens, and edge cases** that have not yet been discovered.

### Suggestions (Issues)

If you **do not have an iOS device**, or if you are unsure whether something works:

* Speculation, guesses, and hypotheses are **welcome**
* Please open a **GitHub Issue**
* Suggestions for label:

  * *untested idea*
  * *suspected symmetry*
  * or *reported behavior from memory / third-party*

Even incorrect guesses are useful—they help guide future testing.

### Contributions (Pull Requests)

Pull requests are held to a **stricter standard**.

For a PR to be accepted, please include:

1. The exact input typed (e.g. `wk(1)=`)
2. The exact output produced by iOS
3. iOS version and locale (locale not absolutely required)

Only **directly observed, reproducible behavior** will be merged into the main tables.

### Scope rules for PRs

* No speculation or assumptions
* No symmetry-based inference (“if X exists, Y must exist”)
* No “should work” claims

If it didn’t evaluate on your device, it doesn’t go in the table.

I will happily review and merge verified additions. You don't need to worry about formatting neatly if you don't want to
if you find a confirmed working expression and want to make a pull request, do it as you see fit and I'll adjust the formatting if needed.

---

This cleanly communicates:

* **Ideas welcome**
* **Facts required for merge**
* **No gatekeeping for people without iOS**
* **No pollution of the core tables**

If you want, next I can:

* normalize naming (`μs` vs `us`) and add a locale note
* add a changelog section by iOS version
* or help you write a short intro explaining *why this feature exists at all* from a UX perspective

