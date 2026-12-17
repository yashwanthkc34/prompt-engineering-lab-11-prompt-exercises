# Exercise 02: Zero-Shot Prompting (Topic: Ohm’s Law)

## 1. Basic Zero-Shot Prompt
**Prompt:**
> Explain Ohm’s Law.

**AI Output:**
Ohm’s Law states that the electric current ($I$) flowing through a conductor between two points is directly proportional to the voltage ($V$) across the two points and inversely proportional to the resistance ($R$) of the conductor, provided the temperature and physical conditions remain constant. Mathematically, it is expressed as:

$$V = I \times R$$

Where:
* $V$ = Voltage in volts ($\text{V}$)
* $I$ = Current in amperes ($\text{A}$)
* $R$ = Resistance in ohms ($\Omega$)

**Evaluation:**
Because no examples or target audience were provided, the AI gave a strictly textbook definition. While technically accurate, it feels abstract for a beginner trying to visualize how electricity behaves.

---

## 2. Improved Zero-Shot Prompt
**Prompt:**
> Explain Ohm’s Law in simple words. Give a real-life example, like how current, voltage, and resistance work in a household bulb circuit. Also, provide the mathematical formula with a short explanation.

**AI Output:**
**Simple Explanation:**
Ohm’s Law describes the relationship between three things in an electrical circuit:
* **Voltage ($V$):** The electrical "push" or pressure that moves electrons.
* **Current ($I$):** The actual flow of electrons through the wire.
* **Resistance ($R$):** Anything that slows down or opposes that flow.

**Real-Life Example (Household Bulb Circuit):**
Imagine a simple circuit with a battery, wires, and a light bulb:
* The **battery** provides the **voltage** (the push).
* The **filament inside the bulb** creates **resistance** because it is very thin and resists the flow of electricity, heating up and glowing as a result.
* The **current** is the stream of electricity flowing through the wires and bulb.
* If you use a higher-voltage battery (more push), more current flows and the bulb glows brighter. If you switch to a bulb with higher resistance, less current can get through and the bulb glows dimmer.

**Mathematical Formula:**
$$V = I \times R$$
* **Voltage = Current × Resistance**
* You can rearrange it to find current ($I = \frac{V}{R}$) or resistance ($R = \frac{V}{I}$).

---

## 3. Observation
Even without providing examples inside the prompt (zero-shot), explicitly asking the AI for **simple language**, a **specific real-world analogy** (household bulb), and a **formula breakdown** transforms an abstract definition into an intuitive, beginner-friendly explanation.
