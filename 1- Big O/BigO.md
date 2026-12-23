# Big O Notation

- [Introduction](#introduction)
- [1. Common Big O Complexities](#1-common-big-o-complexities)
- [2. Simplify BigO](#2-simplify-bigo)
- [3. Example](#3-example)


## Introduction

**Definition:**
Big O Notation is a mathematical notation used to describe the growth rate of an algorithm's time or space complexity as the input size increases.

**Explanation:**
Big O helps us understand how an algorithm's execution time or memory usage grows as the input size increases.



### Important Note
Big O focuses on the growth rate of an algorithm, not its actual execution time.

---

### **Time Complexity**

Is the computational complexity that describes the amount of computer time it takes to run an algorithm.

Time complexity is commonly estimated by counting the number of elementary operations performed by the algorithm, supposing that each elementary operation takes a fixed amount of time to perform.

The time complexity is commonly expressed using Big O notation, typically O(n), O(n log n), O(n^2), etc., where n is the input size.

---

### **Space Complexity**

Is the amount of memory required by an algorithm until it executes completely, such as:

1. Variables
2. Data Structures
3. Allocations

Similar to time complexity, space complexity is often expressed asymptotically in Big O notation, such as O(n), O(n log n), O(n^2), etc., where n is a characteristic of the input influencing space complexity.



## **1. Common Big O Complexities**


| Big O      | Name         | Description                                                        |
| ---------- | ------------ | ------------------------------------------------------------------ |
| O(1)       | Constant     | Execution time remains constant regardless of input size.          |
| O(log n)   | Logarithmic  | Execution time grows logarithmically as input size increases.      |
| O(n)       | Linear       | Execution time grows proportionally to input size.                 |
| O(n log n) | Linearithmic | Execution time grows faster than linear but slower than quadratic. |
| O(n²)      | Quadratic    | Execution time grows quadratically with input size.                |
| O(2ⁿ)      | Exponential  | Execution time grows exponentially with input size.                |
| O(n!)      | Factorial    | Execution time grows factorially with input size.                  |





```mermaid
xychart-beta
    title "(Time Complexity Growth)"
    x-axis "Input Size (n)" [1, 2, 4, 8, 16]
    y-axis "(Operations)" 0 --> 100
    line "O(1) Constant" [1, 1, 1, 1, 1]
    line "O(log n) Logarithmic" [0, 1, 2, 3, 4]
    line "O(n) Linear" [1, 2, 4, 8, 16]
    line "O(n log n) Linearithmic" [0, 2, 8, 24, 64]
    line "O(n²) Quadratic" [1, 4, 16, 64, 100]
```



### O(1)	Constant

<p align="center">
  <img src="./Slides/1-CommonBigOComplexities/1.1.PNG" alt="Common Big O Complexities">
  <img src="./Slides/1-CommonBigOComplexities/1.2.PNG" alt="Common Big O Complexities">
  <img src="./Slides/1-CommonBigOComplexities/1.3.PNG" alt="Common Big O Complexities">
</p>

---

### O(n)	Linear
<p align="center">
  <img src="./Slides/1-CommonBigOComplexities/2.1.PNG" alt="Common Big O Complexities">
</p>

### O(n²) | Quadratic 
<p align="center">
  <img src="./Slides/1-CommonBigOComplexities/3.1.PNG" alt="Common Big O Complexities">
</p>

---

### O(n!) (Factorial)
<p align="center">
  <img src="./Slides/1-CommonBigOComplexities/4.1.PNG" alt="Common Big O Complexities">
  <img src="./Slides/1-CommonBigOComplexities/4.2.PNG" alt="Common Big O Complexities">
</p>

---

### O(2ⁿ) (Exponential)
<p align="center">
  <img src="./Slides/1-CommonBigOComplexities/5.1.PNG" alt="Common Big O Complexities">
</p>

---

### O(log n)
<p align="center">
  <img src="./Slides/1-CommonBigOComplexities/6.1.PNG" alt="Common Big O Complexities">
  <img src="./Slides/1-CommonBigOComplexities/6.2.PNG" alt="Common Big O Complexities">
</p>

---

### O(n log n) 
<p align="center">  
  <img src="./Slides/1-CommonBigOComplexities/7.1.PNG" alt="Common Big O Complexities">
  <img src="./Slides/1-CommonBigOComplexities/7.2.PNG" alt="Common Big O Complexities">
  <img src="./Slides/1-CommonBigOComplexities/7.3.PNG" alt="Common Big O Complexities">
</p>


## **2. Simplify BigO**
<p align="center">  
  <img src="./Slides/2-Simplify BigO/0.1.PNG" alt="Simplify BigO">
  <img src="./Slides/2-Simplify BigO/1.1.PNG" alt="Simplify BigO">
  <img src="./Slides/2-Simplify BigO/2.1.PNG" alt="Simplify BigO">
  <img src="./Slides/2-Simplify BigO/3.1.PNG" alt="Simplify BigO">
  <img src="./Slides/2-Simplify BigO/4.1.PNG" alt="Simplify BigO">
</p>

## **3. Example**
<p align="center">  
  <img src="./Slides/3-Example/1.1.PNG" alt="Example">
  <img src="./Slides/3-Example/1.2.PNG" alt="Example">
</p>


