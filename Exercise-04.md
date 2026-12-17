# Exercise 04: Chain-of-Thought Prompting (Series Circuit)

## 1. Reasoning-Guided Prompt (Initial Problem)
**Prompt:**
> Use Ohm’s Law to find current in a series circuit. Output only these 4 bullets:
> - Known values
> - Equivalent resistance Req = R1 + R2 + … (show the sum)
> - Compute I = V / Req (show numbers)
> - Final answer with units (round to 2 decimals).
> Data: V = 24 V; R1 = 3 Ω, R2 = 5 Ω, R3 = 4 Ω

**AI Output:**
* **Known values:** $V = 24\text{ V}$, $R_1 = 3\ \Omega$, $R_2 = 5\ \Omega$, $R_3 = 4\ \Omega$
* **Equivalent resistance:** $R_{\text{eq}} = 3 + 5 + 4 = 12\ \Omega$
* **Compute current:** $I = \frac{24}{12} = 2$
* **Final answer:** $2.00\text{ A}$

---

## 2. Follow-Up Problem (Same Format)
**Prompt:**
> Now solve another one using the same 4-bullet format:
> V = 18 V; R1 = 2 Ω, R2 = 2 Ω, R3 = 1 Ω, R4 = 3 Ω. What is I?

**AI Output:**
* **Known values:** $V = 18\text{ V}$, $R_1 = 2\ \Omega$, $R_2 = 2\ \Omega$, $R_3 = 1\ \Omega$, $R_4 = 3\ \Omega$
* **Equivalent resistance:** $R_{\text{eq}} = 2 + 2 + 1 + 3 = 8\ \Omega$
* **Compute current:** $I = \frac{18}{8} = 2.25$
* **Final answer:** $2.25\text{ A}$

---

## 3. Analysis & Observation
Breaking the calculation into explicit intermediate steps (listing knowns → summing series resistances → dividing voltage by total resistance → rounding with units) prevents arithmetic shortcuts and reduces errors. It also produces clean, verifiable steps that are easy for an instructor or peer to grade.
