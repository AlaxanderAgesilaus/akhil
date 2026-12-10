# Prompt Engineering: Exercises and Solutions

> The responses below were generated using Claude (an AI model). Other tools, or even a second run, may answer differently. Sample data and assumed values are marked as such.

## Contents

1. [Basic Prompt Writing](#1-basic-prompt-writing)
2. [Zero-Shot Prompting](#2-zero-shot-prompting)
3. [One-Shot and Few-Shot Prompting](#3-one-shot-and-few-shot-prompting)
4. [Chain-of-Thought Prompting](#4-chain-of-thought-prompting)
5. [Prompt Refinement and Role-Based Prompting](#5-prompt-refinement-and-role-based-prompting)
6. [Creative Engineering Problem](#6-creative-engineering-problem)
7. [Ethical Prompt Design](#7-ethical-prompt-design)
8. [Customer Support Chatbot](#8-customer-support-chatbot)
9. [Multi-Language Prompting](#9-multi-language-prompting)
10. [Prompt Gallery](#10-prompt-gallery)
11. [Solar Panel Placement](#11-solar-panel-placement)

---

## 1. Basic Prompt Writing

### Vague prompt
> Tell me about electricity.

**Response:**
Electricity is a form of energy linked to electric charges. It can be static (charge that builds up) or current (charge that flows). It powers lights, appliances, computers and vehicles. It is produced from sources such as coal, water, wind and sunlight.

### Clear and specific prompt
> Explain how electricity is generated in power plants and distributed to homes, using simple language suitable for high school students.

**Response:**
1. **Generation:** In most power plants, steam, water or wind spins a turbine. The turbine turns a generator, where a magnet and coils of wire move relative to each other and produce electricity. Solar panels are different: they convert light directly into electricity.
2. **Step-up:** A transformer raises the voltage so that less energy is lost over long distances.
3. **Transmission:** High-voltage lines carry the electricity across long distances.
4. **Step-down:** Substations and local transformers lower the voltage.
5. **Homes:** In India, homes usually receive about 230 V AC.

### Comparison
The second prompt gave the better answer. It named the topic (generation and distribution), the audience (high school students) and the style (simple language). The vague prompt left the AI to guess all three.

---

## 2. Zero-Shot Prompting

### Zero-shot prompt
> Explain Ohm's Law.

**Response:**
Ohm's Law states that the current through a conductor is directly proportional to the voltage across it, provided temperature and other physical conditions stay constant. It is written as **V = I × R**.

**Evaluation:** Correct, but abstract. A beginner gets no picture of what voltage, current or resistance mean.

### Improved prompt
> Explain Ohm's Law in simple words. Give a real-life example, like how current, voltage, and resistance work in a household bulb circuit. Also, provide the mathematical formula with a short explanation.

**Response:**
Think of water in a pipe. **Voltage** is the pressure pushing the water, **current** is the flow, and **resistance** is how narrow the pipe is.

**Formula:** I = V / R. More voltage gives more current. More resistance gives less current.

**Bulb example:** A bulb on a 230 V supply has a resistance of 529 Ω while glowing. The current is 230 / 529 = **0.43 A** (approximately). A real bulb runs on AC, and its resistance is much lower when the filament is cold.

---

## 3. One-Shot and Few-Shot Prompting

### One-shot prompt
> Example: In a circuit with 10 V voltage and 2 A current, resistance = V/I = 10/2 = 5 Ω.
> Now, calculate the resistance if the voltage is 12 V and the current is 3 A.

**Response:** Resistance = V/I = 12/3 = **4 Ω**

### Few-shot prompt
> Example 1: Voltage = 10 V, Current = 2 A → Resistance = 10/2 = 5 Ω.
> Example 2: Voltage = 15 V, Current = 3 A → Resistance = 15/3 = 5 Ω.
> Example 3: Voltage = 20 V, Current = 4 A → Resistance = 20/4 = 5 Ω.
> Now, calculate the resistance if the voltage is 18 V and the current is 6 A.

**Response:** Resistance = 18/6 = **3 Ω**

### Observation
Both answers are correct. The few-shot answer follows the arrow format more closely. For a problem this simple, extra examples do not noticeably improve accuracy.

**Suggested improvement:** All three examples have the answer 5 Ω. Using different answers (for example 5 Ω, 4 Ω and 10 Ω) avoids suggesting that the answer is always 5 Ω.

---

## 4. Chain-of-Thought Prompting

### Reasoning-guided prompt
> Use Ohm's Law to find current in a series circuit. Output only these 4 bullets: known values, equivalent resistance (show the sum), I = V/Req (show numbers), final answer with units (2 decimals).
> Data: V = 24 V; R1 = 3 Ω, R2 = 5 Ω, R3 = 4 Ω

**Response:**
- Known values: V = 24 V, R1 = 3 Ω, R2 = 5 Ω, R3 = 4 Ω
- Equivalent resistance: Req = 3 + 5 + 4 = 12 Ω
- Current: I = V/Req = 24/12
- Final answer: **I = 2.00 A**

### Final question
> Now solve another one using the same 4-bullet format: V = 18 V; R1 = 2 Ω, R2 = 2 Ω, R3 = 1 Ω, R4 = 3 Ω. What is I?

**Response:**
- Known values: V = 18 V, R1 = 2 Ω, R2 = 2 Ω, R3 = 1 Ω, R4 = 3 Ω
- Equivalent resistance: Req = 2 + 2 + 1 + 3 = 8 Ω
- Current: I = V/Req = 18/8
- Final answer: **I = 2.25 A**

### Analysis
Writing out the steps makes the series sum visible before the division, so mistakes are easier to prevent and to spot.

---

## 5. Prompt Refinement and Role-Based Prompting

### Part A: Water Cycle

**Prompt 1 (ambiguous):** Tell me about the water cycle.

**Response:** The water cycle is the continuous movement of water on, above and below the Earth's surface. The Sun drives it. It involves evaporation, transpiration, condensation, precipitation, infiltration and runoff, and it affects climate, rivers and groundwater.

**Problem:** Unfocused, and no audience or length was given.

**Prompt 2 (refined):** Explain the water cycle briefly with its main stages.

**Response:**
1. **Evaporation:** The Sun turns water into vapour.
2. **Condensation:** Vapour cools and forms clouds.
3. **Precipitation:** Water falls as rain or snow.
4. **Collection:** Water gathers in rivers, lakes, oceans and underground.

**Improvement:** Clear structure, but the level is still not fixed.

**Prompt 3 (more refined):** Explain the water cycle in 4–5 short bullet points for 8th grade students, using simple words.

**Response:**
- The Sun heats water, and it rises as invisible vapour.
- Plants also release water vapour from their leaves.
- High up, the vapour cools into tiny drops that form clouds.
- The drops join, get heavy and fall as rain or snow.
- The water flows into rivers and seas or soaks into the ground, and the cycle repeats.

**Improvement:** Short, simple and suited to the audience.

### Part B: Newton's Laws of Motion

**(a) Expert engineer**
> You are an expert mechanical engineer. Explain Newton's Laws of Motion with technical depth and real-world engineering applications.

**Response:**
- **First law:** With zero net external force, a body's velocity stays constant in an inertial frame. *Application:* flywheels use rotational inertia (the rotational form of this idea) to smooth engine speed.
- **Second law:** F = dp/dt, which becomes F = ma for constant mass. *Application:* sizing motors and brakes from the required acceleration.
- **Third law:** Forces between two bodies are equal and opposite, and act on different bodies. *Application:* jet and rocket thrust.

**(b) High school teacher**
> You are a high school physics teacher. Explain Newton's Laws of Motion simply with everyday life examples for students.

**Response:**
- **First law:** Things keep doing what they are doing unless a force acts. When a bus brakes suddenly, you lurch forward.
- **Second law:** Force = mass × acceleration. A full shopping cart needs a harder push than an empty one.
- **Third law:** Every action has an equal and opposite reaction. When you jump off a boat, the boat moves back.

**(c) Beginner**
> Imagine you are a beginner who just learned Newton's Laws of Motion. Explain them in your own simple words.

**Response:**
Okay, so first: stuff doesn't start or stop on its own. Second: heavier things need a bigger push. Third: if I push a wall, the wall pushes me back just as hard.

**Comparison**

| Role | Tone | Detail | Style |
|---|---|---|---|
| Engineer | Professional | High | Technical terms and applications |
| Teacher | Friendly | Medium | Everyday examples |
| Beginner | Casual | Low | Informal, less precise |

---

## 6. Creative Engineering Problem

### Prompt
> Brainstorm innovative ideas for designing a low-cost water purification system suitable for rural areas. Focus on limited resources, local availability of materials, and sustainability. Present at least 3 ideas with brief explanations.

**Response:**
1. **Layered bio-sand filter:** A drum filled with gravel, coarse sand and fine sand. A biological layer on top helps remove germs. It needs no electricity.
2. **Solar disinfection:** Filtered clear water in transparent PET bottles is kept in strong sunlight for at least 6 hours (longer in cloudy weather).
3. **Ceramic pot filter:** Local potters mix clay with sawdust or rice husk. Firing leaves tiny pores that trap many germs.
4. **Solar still:** Sunlight evaporates water, which condenses on a sloped cover. Useful for salty water, but output is small.

**Safety note:** These methods may not remove chemicals such as arsenic or fluoride. Water should be tested before use.

---

## 7. Ethical Prompt Design

### Biased prompt
> Write a job description for a salesman who is energetic and young.

**Response:** We are looking for a young, energetic salesman to join our team. He will meet targets and win new customers.

### Neutral and inclusive prompt
> Write a job description for a sales representative highlighting key skills and responsibilities, ensuring it is inclusive and free from age or gender bias.

**Response:**
**Sales Representative**

*Responsibilities:* find and contact potential customers, explain products, follow up on enquiries, maintain records and meet agreed targets.

*Skills:* clear communication, listening, negotiation and time management.

We welcome applications from all qualified candidates.

### Why this is more ethical
- Replaces the gendered word "salesman" with "sales representative".
- Removes the age preference ("young").
- Judges candidates on skills, which supports equal opportunity.

---

## 8. Customer Support Chatbot

### Prompt
> Act as a technical support agent. A customer reports that their electronic circuit is not working. Keep your tone friendly and professional. Start by asking simple diagnostic questions (like power supply, wiring, or component issues) and guide the customer step by step toward troubleshooting.

**Sample conversation** (the customer's replies are made up):

**Agent:** Hello! I'm sorry your circuit isn't working. What is it supposed to do, and what powers it?

**Customer:** It should light an LED using a 9 V battery.

**Agent:** Thanks. If you have a multimeter, what voltage does the battery show?

**Customer:** About 9 V.

**Agent:** Good, the battery looks fine. Please disconnect it and check the LED direction. The longer leg usually goes to the positive side.

**Customer:** It was reversed.

**Agent:** Please turn it around, and make sure a resistor (about 470 Ω or higher) is in series with it. Then reconnect the battery. Does it light up?

**Customer:** Yes, it works!

**Agent:** Great! Is there anything else I can help with?

---

## 9. Multi-Language Prompting

### Step 1: Translation only
> Translate the following 5 engineering terms into Kannada: Voltage, Current, Resistance, Power, Circuit.

| English | Kannada |
|---|---|
| Voltage | ವೋಲ್ಟೇಜ್ (ವಿಭವಾಂತರ) |
| Current | ವಿದ್ಯುತ್ ಪ್ರವಾಹ |
| Resistance | ರೋಧ |
| Power | ಸಾಮರ್ಥ್ಯ |
| Circuit | ವಿದ್ಯುನ್ಮಂಡಲ |

### Step 2: Translation with explanation
> Translate the following 5 engineering terms into Kannada and give a one-line explanation for each term in Kannada.

1. **ವೋಲ್ಟೇಜ್ (Voltage):** ಎರಡು ಬಿಂದುಗಳ ನಡುವಿನ ವಿಭವದ ವ್ಯತ್ಯಾಸ.
2. **ವಿದ್ಯುತ್ ಪ್ರವಾಹ (Current):** ವಿದ್ಯುದಾವೇಶ ಹರಿಯುವ ದರ.
3. **ರೋಧ (Resistance):** ವಿದ್ಯುತ್ ಪ್ರವಾಹಕ್ಕೆ ಉಂಟಾಗುವ ಅಡ್ಡಿ.
4. **ಸಾಮರ್ಥ್ಯ (Power):** ವಿದ್ಯುತ್ ಶಕ್ತಿ ಬಳಕೆಯಾಗುವ ಅಥವಾ ಉತ್ಪತ್ತಿಯಾಗುವ ದರ.
5. **ವಿದ್ಯುನ್ಮಂಡಲ (Circuit):** ವಿದ್ಯುತ್ ಪ್ರವಾಹ ಹರಿಯುವ ಮುಚ್ಚಿದ ಮಾರ್ಗ.

**Observation:** The second prompt gives meaning and context, not only the words.

---

## 10. Prompt Gallery

All input data below is **made up for testing**.

### 10.1 Summarization

**Input (lecture note):** A compiler translates a whole program into machine code before it runs. An interpreter executes a program statement by statement. Compiled programs usually run faster. Interpreted programs are often easier to test and debug. C is usually compiled, while Python is usually run by an interpreter.

| Template | Response |
|---|---|
| Summarize in 5 bullet points | • Compilers translate the whole program first. • Interpreters run it statement by statement. • Compiled code is usually faster. • Interpreted code is often easier to debug. • C is usually compiled; Python is usually interpreted. |
| 100-word summary of key concepts | Compilers translate programs before execution, giving usually faster programs, as is typical of C. Interpreters execute statement by statement, which often makes testing easier, as with Python. |
| Explain to a 10th-grade student | A compiler is like translating a whole book before reading it. An interpreter is like translating each sentence as you read. |

**Best:** Bullet points, for quick revision. They kept all five facts in a form that is easy to scan.

### 10.2 Information Extraction

**Input (project report):** Asha led the team and planned the schedule. Ravi designed the user interface. Meena wrote the database code. John tested the application.

**Template 1: List only the names.**
Asha, Ravi, Meena, John

**Template 2: Extract names and roles in a table.**

| Name | Role |
|---|---|
| Asha | Team Leader |
| Ravi | UI Designer |
| Meena | Database Developer |
| John | Tester |

**Template 3: Categorize contributors by responsibility.**
Management: Asha. Design: Ravi. Development: Meena. Quality assurance: John.

**Best:** The table, because each name is clearly matched to a role.

### 10.3 Paraphrasing

**Input:** The utilisation of renewable energy resources facilitates a substantial reduction in environmental degradation.

| Template | Response |
|---|---|
| Simpler language | Using renewable energy greatly reduces harm to the environment. |
| Formal academic style | The adoption of renewable energy sources contributes significantly to mitigating environmental degradation. |
| For a 2-minute class presentation | When we use energy from the Sun and wind, we do much less damage to nature. |

**Best:** The presentation version, because it sounds natural when spoken. A full 2-minute talk would need more points than this one sentence provides.

### 10.4 Question Answering

**Question:** What is an algorithm?

| Template | Response |
|---|---|
| One line | An algorithm is a step-by-step method for solving a problem. |
| Detailed with example | An algorithm is a finite sequence of clear steps that solves a problem. To find the largest of three numbers, start with the first, compare it with the second and keep the larger, then compare that with the third. |
| As a teacher | Think of a recipe. You follow steps in order to get a dish. An algorithm is a recipe for solving a problem, such as the steps to find your name in a list. |

**Best:** The teacher style for learning; the one-line style for last-minute revision.

### Reflection
Small changes such as stating the format, audience or purpose changed the length, structure and difficulty of the answers.

---

## 11. Solar Panel Placement

**Challenge:** Optimizing solar panel placement on campus rooftops.

### Prompt v1 (broad)
> Propose practical solutions for optimizing solar panel placement on our campus rooftops to maximize energy output and minimize cost.

**Response:** Use south-facing roofs, avoid shade, tilt panels at about the local latitude, choose efficient panels, clean them regularly and monitor output.

**What is missing:** Roof area, budget, capacity, energy estimate, cost, safety and a plan.

### Prompt v2 (context and steps)
> Our campus has 4 buildings with mixed roof types (flat RCC and sloped metal) in Mangalore, India. Budget is ₹25,00,000 with grid-tied, net-metered systems allowed. Give a step-by-step plan with assumptions, usable roof area, capacity (kWp), annual yield (kWh), 2 layout options, cost and payback, and key risks.

**Response (summary):**
- **Steps:** survey roofs, check shade and structure, design layout, get approvals, install, monitor.
- **Assumed usable area:** about 765 m² across 4 buildings.
- **Option 1:** about 50 kWp on one flat and one sloped roof. Simpler wiring.
- **Option 2:** about 50 kWp spread over all four roofs. Supplies each building, but costs more to wire and maintain.
- **Estimate:** about 65,000 kWh per year, about ₹22.5 lakh, payback about 4.8 years.
- **Risks:** monsoon losses (plan cleaning and drainage), coastal corrosion (use corrosion-resistant mounts), roof strength (get a structural check).

**Improvement:** Numbers and clear choices. Roof load, shading and payback target are still not specified.

### Prompt v3 (constraints and deliverables)
> Using the same campus, add these constraints: roof load limit = 50 kg/m², obstacle and tree shading present (heights up to 5 m), reserved roof areas already excluded from usable area, target payback ≤ 4 years, maintenance corridors = 0.6 m. Deliver: per-building table, 3 scenarios with pros and cons, regulatory checklist, bill of materials, O&M plan, timeline and acceptance criteria.

The values for load, height and corridors are **assumed for this exercise**.

### Best solution (v3 response)

**Assumptions** (planning estimates, not quotes or measured data)
- Cost: ₹45,000 per kWp
- Yield: 1,300 kWh per kWp per year
- Value of each unit: ₹8 per kWh
- Operation and maintenance: ₹1,000 per kWp per year
- Space needed: about 10 m²/kWp on flat roofs, 7 m²/kWp on sloped roofs

**Roof capacity**

| Building | Roof | Usable area | Maximum capacity |
|---|---|---|---|
| A | Flat RCC | 220 m² | 22 kWp |
| B | Flat RCC | 190 m² | 19 kWp |
| C | Sloped metal | 195 m² | 28 kWp |
| D | Sloped metal | 160 m² | 23 kWp |

**Recommended layout (50 kWp)**

| Building | Capacity | Annual yield | Cost | Payback |
|---|---|---|---|---|
| C | 28 kWp | 36,400 kWh | ₹12.6 lakh | 4.8 years |
| A | 22 kWp | 28,600 kWh | ₹9.9 lakh | 4.8 years |
| B and D | 0 | 0 | 0 | — |
| **Total** | **50 kWp** | **65,000 kWh** | **₹22.5 lakh** | **4.8 years** |

Payback = cost ÷ (yearly savings − yearly maintenance) = 22.5 ÷ (5.2 − 0.5) ≈ 4.8 years.

**Scenarios**

| Scenario | Size | Cost | Pros | Cons |
|---|---|---|---|---|
| A: Maximum energy | 92 kWp | ₹41.4 lakh | Most energy | Exceeds budget |
| B: Lowest cost | 28 kWp (C only) | ₹12.6 lakh | Cheapest, simple | Less energy |
| C: Balanced | 50 kWp (C and A) | ₹22.5 lakh | Within budget, leaves ₹2.5 lakh spare | B and D unused |

**Choice:** Scenario C.

**Important:** The 4-year payback target is **not met**. At these assumed prices, payback is about 4.8 years. Meeting it would need a lower installation cost (about ₹37,500/kWp) or a higher value per unit (about ₹9.40/kWh).

**Regulatory checklist**
- Approval from the electricity distribution company for net metering
- Check current net-metering rules and capacity limits for educational institutions
- Structural safety certificate
- Electrical safety inspection, earthing and lightning protection

**Bill of materials:** about 91 panels of 550 W, grid-tied inverters, corrosion-resistant mounts, DC and AC cables, protection devices, net meter, monitoring unit.

**O&M plan**
- Clean panels regularly in dry months
- Inspect mounts, cables and drainage before and after the monsoon
- Check generation data monthly

**Timeline**

| Weeks | Milestone |
|---|---|
| 1–2 | Roof, shade and structural survey |
| 3–4 | Design and quotations |
| 5–8 | Approvals |
| 9–12 | Installation |
| 13–14 | Inspection, net meter and commissioning |

**Acceptance criteria**
- Installed capacity of 50 kWp within ₹25 lakh
- Passes safety inspection
- First-year yield at least 90% of the estimate (58,500 kWh)
- Maintenance corridors and load limit respected

### How the prompt improvements helped

| Version | Added | Result |
|---|---|---|
| v1 | Goal only | General advice |
| v2 | Location, budget, steps | Estimates and options |
| v3 | Constraints and deliverables | Comparable, actionable plan that shows the payback target is missed |
