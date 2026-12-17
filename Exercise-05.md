# Exercise 05: Prompt Refinement & Role-Based Prompting

## Part A: Prompt Refinement (Topic: Water Cycle)

### 1. Ambiguous Prompt
**Prompt:**
> Tell me about the water cycle.

**AI Output:**
The water cycle, also known as the hydrologic cycle, describes the continuous movement of water on, above, and below the surface of the Earth. Water changes states between liquid, vapor, and ice at various places in the water cycle. Driven by solar energy and gravity, the cycle involves processes like evaporation from oceans, transpiration from plants, condensation into clouds, precipitation as rain or snow, surface runoff, infiltration into groundwater, and subsurface flow back to bodies of water. It is essential for maintaining life and ecosystems on Earth.

### 2. Refined Prompt
**Prompt:**
> Explain the water cycle briefly with its main stages.

**AI Output:**
The water cycle is the continuous movement of water across Earth through four main stages:
1. **Evaporation:** Heat from the sun turns liquid water from oceans, rivers, and lakes into water vapor, which rises into the air.
2. **Condensation:** As water vapor rises and cools, it turns back into tiny water droplets, forming clouds.
3. **Precipitation:** When clouds become heavy with water droplets, the water falls back to Earth as rain, snow, sleet, or hail.
4. **Collection:** Fallen water gathers in oceans, rivers, lakes, and underground aquifers, where the cycle begins again.

### 3. More Refined Prompt
**Prompt:**
> Explain the water cycle in 4–5 short bullet points for 8th grade students, using simple words.

**AI Output:**
* **Evaporation:** The sun heats up water in rivers, lakes, and oceans, turning it into invisible gas (water vapor) that floats up into the sky.
* **Condensation:** High up in the cold air, the water vapor cools down and turns back into tiny water drops that group together to make clouds.
* **Precipitation:** When the clouds get too heavy with water drops, the water falls back to the ground as rain, snow, or hail.
* **Collection:** The rain and melted snow flow back into oceans, rivers, and underground soil, ready to start the journey all over again.

### Observation (Part A)
Each refinement reduced vagueness and improved readability. The first prompt gave a dense paragraph, the second organized the stages into a numbered list, and the third adjusted the vocabulary and length specifically for an 8th-grade audience.

---

## Part B: Role-Based Prompting (Topic: Newton’s Laws of Motion)

### (a) As an Expert Engineer
**Prompt:**
> You are an expert mechanical engineer. Explain Newton’s Laws of Motion with technical depth and real-world engineering applications.

**AI Output:**
From a mechanical engineering perspective, Newton’s three laws form the foundation of classical mechanics and rigid-body dynamics:
1. **First Law (Law of Inertia):** An inertial reference frame is one in which a body maintains constant velocity unless acted upon by a net external force ($\sum \vec{F} = 0 \Rightarrow \vec{a} = 0$). In automotive safety design, engineers account for passenger inertia by designing crumple zones and pretensioned seatbelts to dissipate kinetic energy during sudden deceleration.
2. **Second Law (Momentum Principle):** The net external force acting on a system equals the time rate of change of its linear momentum ($\sum \vec{F} = \frac{d\vec{p}}{dt} = m\vec{a}$ for constant mass). Aerospace engineers use this governing equation to calculate thrust-to-weight ratios and structural load tolerances during rocket staging.
3. **Third Law (Action-Reaction):** Every mechanical interaction involves equal and opposite force vectors ($\vec{F}_{AB} = -\vec{F}_{BA}$) acting on distinct bodies. Turbomachinery and jet propulsion systems rely directly on this principle, accelerating exhaust gases rearward to generate forward thrust.

### (b) As a High School Teacher
**Prompt:**
> You are a high school physics teacher. Explain Newton’s Laws of Motion simply with everyday life examples for students.

**AI Output:**
Newton’s Laws of Motion explain how and why things move in our everyday lives:
1. **First Law (Inertia):** Things like to keep doing what they are already doing. A book on a desk stays still until you push it, and a soccer ball keeps rolling until grass and friction slow it down.
2. **Second Law ($F = ma$):** Heavier objects need more force to move. Pushing an empty shopping cart is easy, but pushing a full shopping cart takes much more effort to reach the same speed.
3. **Third Law (Action & Reaction):** For every push, there is an equal push back. When you jump off a small boat onto a dock, you push the boat backward as it pushes you forward.

### (c) As a Beginner
**Prompt:**
> Imagine you are a beginner who just learned Newton’s Laws of Motion. Explain them in your own simple words.

**AI Output:**
Okay, so I just learned about Newton's three laws, and basically they are rules about how stuff moves:
* **First rule:** Nothing moves or stops by itself. If something is sitting there, it stays there unless someone kicks or pushes it.
* **Second rule:** Big, heavy things are harder to push than light things, and the harder you push something, the faster it goes.
* **Third rule:** Whenever you push on something, it pushes back on you just as hard—like when you bounce a ball on the floor and it pops back up.

### Observation (Part B)
Assigning a role directly controlled the vocabulary, technical depth, and tone:
* **Expert Engineer:** Used vector notation, formulas, and industrial applications (aerospace, automotive).
* **High School Teacher:** Balanced clarity with relatable, structured classroom examples.
* **Beginner:** Used casual, conversational language without technical jargon.
