---
title: Homework 4 -- Ukrainian School Math with Small LLMs
author: Olesia Hapiuk
course: Artificial Intelligence · UCU
date: 2026-13-12
---

## Introduction
### Огляд даних датасету
<img width="1189" height="889" alt="image" src="https://github.com/user-attachments/assets/e7a7c049-eab2-463a-a131-6052244fe5a3" />

| Навичка | К-сть (%) | Навичка | К-сть (%) | Навичка | К-сть (%) |
| :--- | :---: | :--- | :---: | :--- | :---: |
| `AVG` | 60 (3.93%) | `N-DIVTEST` | 60 (3.93%) | `D-ADD` | 55 (3.60%) |
| `D-MUL10` | 60 (3.93%) | `MOTION` | 59 (3.87%) | `N-GCD` | 51 (3.34%) |
| `D-SUB` | 60 (3.93%) | `P-PCT` | 59 (3.87%) | `U-TIME` | 51 (3.34%) |
| `EQ-ADD-SUB` | 60 (3.93%) | `WORD-1` | 59 (3.87%) | `N-LCM` | 43 (2.82%) |
| `N-ADD-MULTI` | 60 (3.93%) | `N-DIV-MULTI` | 58 (3.80%) | `G-VOL` | 43 (2.82%) |
| `N-ROUND` | 60 (3.93%) | `N-DIVREM` | 58 (3.80%) | `N-POWER` | 42 (2.75%) |
| `N-ORDER` | 60 (3.93%) | `U-MASS` | 56 (3.67%) | `F-MIXED` | 34 (2.23%) |
| `WORD-2` | 60 (3.93%) | `F-REDUCE` | 56 (3.67%) | `G-AREA` | 16 (1.05%) |
| `N-SUB-MULTI` | 60 (3.93%) | `U-LEN` | 56 (3.67%) | `G-PERIM` | 15 (0.98%) |
| `N-MUL-MULTI` | 60 (3.93%) | `EQ-MUL` | 55 (3.60%) | **Всього (29)** | **1527 (100%)** |

| Навичка (`skill`) | AVG, D-MUL10, D-SUB, EQ-ADD-SUB, N-ADD-MULTI, N-ROUND, N-ORDER, WORD-2, N-SUB-MULTI, N-MUL-MULTI, N-DIVTEST (11 навичок) | MOTION, P-PCT, WORD-1 | N-DIV-MULTI, N-DIVREM | U-MASS, F-REDUCE, U-LEN | EQ-MUL, D-ADD | N-GCD, U-TIME | N-LCM, G-VOL, N-POWER, F-MIXED | G-AREA, G-PERIM |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **К-сть (шт.)** | по 60 | по 59 | по 58 | по 56 | по 55 | по 51 | 43, 43, 42, 34 | 16, 15 |
| **Частка (%)** | по 3.93% | по 3.87% | по 3.80% | по 3.67% | по 3.60% | по 3.34% | 2.82%–2.23% | 1.05%, 0.98% |
## Method

Inline math works with single dollars: $f(x) = \sigma(Wx + b)$. Display math uses double dollars:

$$
\mathcal{L}(\theta) = -\frac{1}{N}\sum_{i=1}^{N} y_i \log \hat{y}_i
$$

Code blocks are highlighted:

```python
def accuracy(y_true, y_pred):
    return (y_true == y_pred).mean()
```

## Results

| Model    | Accuracy | F1   |
|----------|----------|------|
| Baseline | 0.71     | 0.68 |
| Ours     | 0.84     | 0.82 |

Images go into the `images/` folder:

<!-- ![Training loss](images/loss.png) -->

## Conclusion

> Summarize your findings here.
