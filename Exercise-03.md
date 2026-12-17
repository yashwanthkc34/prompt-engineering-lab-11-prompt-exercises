# Exercise 03: One-Shot and Few-Shot Prompting

## 1. One-Shot Prompting (1 Example)
**Prompt:**
> Example: In a circuit with 10 V voltage and 2 A current, resistance = V/I = 10/2 = 5 Ω.
> Now, calculate the resistance if the voltage is 12 V and the current is 3 A.

**AI Output:**
In a circuit with 12 V voltage and 3 A current, resistance = V/I = 12/3 = 4 Ω.

---

## 2. Few-Shot Prompting (3 Examples)
**Prompt:**
> Example 1: Voltage = 10 V, Current = 2 A → Resistance = 10/2 = 5 Ω.
> Example 2: Voltage = 15 V, Current = 3 A → Resistance = 15/3 = 5 Ω.
> Example 3: Voltage = 20 V, Current = 4 A → Resistance = 20/4 = 5 Ω.
> Now, calculate the resistance if the voltage is 18 V and the current is 6 A.

**AI Output:**
Voltage = 18 V, Current = 6 A → Resistance = 18/6 = 3 Ω.

---

## 3. Observation & Comparison
* **One-Shot Prompting:** The AI picked up the basic formula and unit ($\Omega$) from the single example and solved the problem accurately.
* **Few-Shot Prompting:** Giving three consistent examples locked in the exact arrow formatting (`→`), brevity, and structure without any extra conversational filler. Few-shot prompting is much more reliable when you need strict, uniform formatting across multiple calculations.
