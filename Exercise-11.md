# Exercise 11: Iterative Prompt Refinement (Campus Solar Optimization)

## Problem Statement
Optimizing solar panel placement on campus rooftops to maximize energy generation while staying within structural, shading, and budget constraints.

---

## Iteration 1: Initial Prompt (Broad)
**Prompt v1:**
> Propose practical solutions for optimizing solar panel placement on our campus rooftops to maximize energy output and minimize cost.

**AI Output (Summary):**
The AI gave generic textbook advice: face panels south, tilt them at the local latitude angle, avoid shadows from trees or water tanks, clean the panels regularly, and use high-efficiency monocrystalline modules.

**Critique (What Was Missing):**
* No building dimensions, roof types, or load limits were considered.
* No budget ceiling or financial payback calculation was provided.
* Not actionable for an actual campus engineering proposal.

---

## Iteration 2: Refined Prompt (Context + Structured Steps)
**Prompt v2:**
> Our campus has 4 buildings with mixed roof types (flat RCC & sloped metal) in Mangalore, India. Budget is ₹25,00,000 with grid-tied, net-metered systems allowed.
> Task: Provide a step-by-step plan to optimize solar placement.
> Include:
> 1. Assumptions (insolation source, panel W/m², setbacks)
> 2. Usable roof area per building (state method)
> 3. Estimated capacity (kWp) and annual yield (kWh)
> 4. 2 layout options with brief pros/cons
> 5. High-level cost and payback estimate
> 6. Key risks & mitigations.

**AI Output (Summary):**
The AI factored in Mangalore's coastal solar insolation (~5.2 kWh/m²/day) and monsoon wind loads, estimated roughly 45–50 kWp total capacity within ₹25,00,000, compared flush-mounted sloped layouts against ballasted RCC tilt racks, and estimated a ~4.2-year payback period.

**Critique (What Still Needed Specification):**
* Structural load limits (kg/m²), tree shading heights, and walkway clearances were still assumed rather than constrained.
* Lacked a bill of materials, timeline, and formal acceptance criteria.

---

## Iteration 3: Final Refined Prompt (Constraints + Engineering Deliverables)
**Prompt v3:**
> Using the same campus in Mangalore (4 buildings: 2 flat RCC, 2 sloped metal; budget ₹25,00,000), add these constraints: roof load limit = 150 kg/m², obstacle & tree shading present (heights up to 3 m), reserved roof areas = 50 m², target payback ≤ 4 years, maintenance access corridors = 1.2 m.
> Deliverables (required):
> 1. Table: per-building usable area, capacity (kWp), annual yield (kWh), cost, payback
> 2. 3 scenarios: (A) max energy, (B) least cost, (C) balanced — each with pros/cons
> 3. Regulatory checklist (electrical/code/net-metering)
> 4. Bill of materials (top-level) and O&M plan (bullets)
> 5. Gantt-style timeline (milestones)
> 6. Acceptance criteria (what success looks like)
> Format the response with headings and bullet points.

**AI Output (Best Solution Generated):**

### 1. Per-Building Solar Allocation Table (Balanced Scenario C)
*Assumptions: 550 Wp monocrystalline panels (~2.58 m² each), 1.2 m perimeter/walkway setbacks, 3 m shade buffer, ₹50,000/kWp turnkey cost, ₹7.50/kWh grid tariff, 1,450 kWh/kWp/year specific yield in Mangalore.*

| Building | Roof Type | Usable Area (m²) | Capacity (kWp) | Annual Yield (kWh) | Est. Cost (₹) | Payback (Years) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **Block A (Admin)** | Flat RCC | 140 | 16.5 | 23,925 | ₹8,25,000 | 3.7 yrs |
| **Block B (Labs)** | Flat RCC | 120 | 14.0 | 20,300 | ₹7,00,000 | 3.7 yrs |
| **Block C (Workshop)**| Sloped Metal | 110 | 12.0 | 17,400 | ₹5,40,000 | 3.3 yrs |
| **Block D (Library)** | Sloped Metal | 70 | 7.5 | 10,875 | ₹3,37,500 | 3.3 yrs |
| **Total** | **Mixed** | **440 m²** | **50.0 kWp** | **72,500 kWh** | **₹24,02,500** | **3.55 yrs** |

### 2. Scenario Comparison
* **Scenario A (Max Energy — 55 kWp, ₹27.5L):** Uses east-west aerodynamic racking on RCC roofs to pack more panels. *Pros:* Highest annual generation (~79,750 kWh). *Cons:* Exceeds the ₹25,00,000 budget cap.
* **Scenario B (Least Cost — 42 kWp, ₹19.5L):** Prioritizes only sloped metal roofs (no tilt frames needed). *Pros:* Fastest payback (~3.2 years), lowest structural load. *Cons:* Leaves prime RCC roof space unused.
* **Scenario C (Balanced — 50 kWp, ₹24.02L) [Recommended]:** Combines flush-mounted arrays on sloped roofs with 12° south-tilted ballasted frames on RCC roofs (staying well under the 150 kg/m² load limit). *Pros:* Fits within ₹25L budget and achieves a 3.55-year payback (≤ 4-year target).

### 3. Regulatory & Safety Checklist
* MESCOM (Mangalore Electricity Supply Company) net-metering feasibility approval and bidirectional meter installation.
* Chief Electrical Inspector to Government (CEIG) drawing approval for >10 kWp installation.
* Anti-islanding protection compliance (IEEE 1547 / IEC 62116) and dedicated DC/AC surge protection devices (SPDs) with copper earthing pits.

### 4. Top-Level Bill of Materials (BOM) & O&M Plan
* **BOM:** 91 × 550 Wp Mono-PERC Half-Cut Modules, 2 × 25 kW String Inverters (IP65 rated for coastal humidity), Hot-dip galvanized mounting structures (80-micron coating), UV-resistant 4 sq.mm DC solar cables, AC/DC distribution boxes, and lightning arrestors.
* **O&M Plan:** Bi-weekly water cleaning during dry months (post-monsoon dust removal), quarterly torque and earthing resistance checks, and continuous inverter app monitoring for string faults.

### 5. Implementation Timeline (10 Weeks)
* **Weeks 1–2:** Structural audit, shade simulation, and MESCOM net-metering application.
* **Weeks 3–4:** Procurement of modules, inverters, and galvanized mounting hardware.
* **Weeks 5–8:** Mechanical mounting installation, DC string wiring, and earthing pit construction.
* **Weeks 9–10:** Inverter commissioning, CEIG safety inspection, bidirectional meter sync, and handover.

### 6. Acceptance Criteria
* Demonstrated peak generation efficiency ≥ 80% Performance Ratio (PR) under standard irradiance.
* Zero roof waterproofing penetrations on RCC blocks and full compliance with 1.2 m maintenance corridors.
* Successful bidirectional export test verified on MESCOM net meter.

---

## Analysis of Improvement
Moving from **v1** to **v3** transformed the AI from a generic encyclopedia into an engineering planning tool. Specifying local geography (Mangalore), exact budget (₹25,00,000), physical constraints (150 kg/m² load limit, 1.2 m corridors), and structured deliverables (comparison table, scenarios, BOM, and timeline) forced the model to perform quantitative trade-offs rather than giving vague suggestions.
