# Prompt Engineering: Prompts and Sample Solutions

Each section below shows the **prompt** and a **sample AI response** (the "solution"), followed by a short observation.

---

## 1. Basic Prompt Writing: "Electricity"

**Vague prompt:** *"Tell me about electricity."*

**Sample response (vague):**
Electricity is a form of energy caused by the movement of charged particles, usually electrons. It powers lights, appliances and machines. It can be generated from coal, water, wind and sun, and it is used in homes, industry and transport. It was studied by scientists such as Faraday, Franklin and Edison.

**Clear and specific prompt:** *"Explain how electricity is generated in power plants and distributed to homes, using simple language suitable for high school students."*

**Sample response (specific):**

1. **Generation:** A power plant spins a turbine. Steam (coal, nuclear), flowing water (hydro) or wind turns it.
2. **Generator:** The turbine rotates a magnet inside coils of wire. This creates a flow of electrons (electromagnetic induction).
3. **Step-up:** A transformer raises the voltage (for example to 400 kV) so power can travel long distances with little loss.
4. **Transmission:** High-voltage lines carry the power across the country.
5. **Step-down:** Substations lower the voltage in stages.
6. **Distribution:** Local lines bring about 230 V to homes, where it reaches your sockets through the meter.

**Comparison:** The specific prompt gave the better answer. It was focused, ordered and pitched at the right level. The vague prompt gave a broad overview with no depth, because the AI had to guess what you wanted.

---

## 2. Zero-Shot Prompting: Ohm's Law

**Zero-shot prompt:** *"Explain Ohm's Law."*

**Sample response:**
Ohm's Law states that the current through a conductor between two points is directly proportional to the voltage across them and inversely proportional to the resistance: **V = I × R**, where V is voltage (volts), I is current (amperes) and R is resistance (ohms).

**Evaluation:** The definition is correct but abstract. There is no real-life example, so beginners may not connect it to anything familiar.

**Improved prompt:** *"Explain Ohm's Law in simple words. Give a real-life example, like how current, voltage, and resistance work in a household bulb circuit. Also, provide the mathematical formula with a short explanation."*

**Sample response (improved):**
Think of water in a pipe. Voltage is the water pressure, current is the flow rate and resistance is how narrow the pipe is. More pressure means more flow, and a narrower pipe means less flow.

**Formula:** V = I × R, so I = V / R and R = V / I

**Bulb example:** A bulb connected to a 230 V supply has a resistance of 460 Ω.
I = V / R = 230 / 460 = **0.5 A**
If the resistance doubled, the current would halve.

---

## 3. One-Shot and Few-Shot Prompting

### One-shot

**Prompt:**
```
Example: In a circuit with 10 V voltage and 2 A current, resistance = V/I = 10/2 = 5 Ω.
Now, calculate the resistance if the voltage is 12 V and the current is 3 A.
```

**Solution:** R = V / I = 12 / 3 = **4 Ω**

### Few-shot

**Prompt:**
```
Example 1: Voltage = 10 V, Current = 2 A → Resistance = 10/2 = 5 Ω.
Example 2: Voltage = 15 V, Current = 3 A → Resistance = 15/3 = 5 Ω.
Example 3: Voltage = 20 V, Current = 4 A → Resistance = 20/4 = 5 Ω.
Now, calculate the resistance if the voltage is 18 V and the current is 6 A.
```

**Solution:** R = V / I = 18 / 6 = **3 Ω**

**Observation:**
- One-shot: the AI picks up the V/I pattern from one example.
- Few-shot: the AI follows the same format more closely and reliably.
- Tip: all three examples above give 5 Ω, which could bias the AI toward answering 5 Ω. Use varied results in your examples (for instance 5 Ω, 4 Ω, 2.5 Ω) for a fairer test.

---

## 4. Chain-of-Thought Prompting: Series Circuit

**Prompt:**
```
Use Ohm's Law to find current in a series circuit. Output only these 4 bullets:
1. Known values
2. Equivalent resistance Req = R1 + R2 + … (show the sum)
3. Compute I = V/Req (show numbers)
4. Final answer with units (round to 2 decimals).
Data: V = 24 V; R1 = 3 Ω, R2 = 5 Ω, R3 = 4 Ω
```

**Solution:**
1. **Known values:** V = 24 V, R1 = 3 Ω, R2 = 5 Ω, R3 = 4 Ω
2. **Equivalent resistance:** Req = 3 + 5 + 4 = 12 Ω
3. **Compute current:** I = V / Req = 24 / 12
4. **Final answer:** I = **2.00 A**

**Final question:** *"Now solve another one using the same 4-bullet format: V = 18 V; R1 = 2 Ω, R2 = 2 Ω, R3 = 1 Ω, R4 = 3 Ω. What is I?"*

**Solution:**
1. **Known values:** V = 18 V, R1 = 2 Ω, R2 = 2 Ω, R3 = 1 Ω, R4 = 3 Ω
2. **Equivalent resistance:** Req = 2 + 2 + 1 + 3 = 8 Ω
3. **Compute current:** I = 18 / 8
4. **Final answer:** I = **2.25 A**

**Observation:** Forcing the steps (sum the resistances first, then divide) prevents skipped or wrong steps and makes the answer easy to verify.

---

## 5. Prompt Refinement and Role-Based Prompting

### 5A. Prompt Refinement: Water Cycle

| Version | Prompt | Sample response |
|---|---|---|
| 1. Ambiguous | "Tell me about the water cycle." | A long, general essay on how water moves around Earth, covering the oceans, clouds, rain, rivers and the climate. It is unfocused and the length is unpredictable. |
| 2. Refined | "Explain the water cycle briefly with its main stages." | Evaporation → Condensation → Precipitation → Collection, with one or two lines on each stage. |
| 3. More refined | "Explain the water cycle in 4–5 short bullet points for 8th grade students, using simple words." | See below. |

**Sample response to version 3:**
- The sun heats water in oceans, rivers and lakes, and it turns into invisible vapor (**evaporation**).
- Plants also release water vapor from their leaves (**transpiration**).
- High in the sky, the vapor cools and forms tiny droplets that make clouds (**condensation**).
- When the droplets get heavy, they fall as rain, snow or hail (**precipitation**).
- The water flows into rivers, lakes and the ground, and the cycle starts again (**collection**).

**Observation:** Each refinement removed vagueness by adding scope, then format, then audience.

### 5B. Role-Based Prompting: Newton's Laws of Motion

**(a) Expert engineer.** Prompt: *"You are an expert mechanical engineer. Explain Newton's Laws of Motion with technical depth and real-world engineering applications."*

> **First Law (inertia):** A body keeps its state of motion unless a net external force acts on it. This defines inertial reference frames and is the basis of static equilibrium analysis (ΣF = 0), as in truss and bridge design.
> **Second Law:** ΣF = dp/dt, which reduces to F = ma for constant mass. It is used in vehicle dynamics, vibration analysis and rocket thrust calculations (where mass varies).
> **Third Law:** Forces occur in equal and opposite pairs. It governs reaction forces at supports, jet and rocket propulsion, and joint loading in machines.

**(b) High school teacher.** Prompt: *"You are a high school physics teacher. Explain Newton's Laws of Motion simply with everyday life examples for students."*

> **First Law:** Things don't change their motion by themselves. When a bus brakes suddenly, you lurch forward because your body wants to keep moving.
> **Second Law:** The harder you push, the faster something speeds up, and heavier things need more force (F = m × a). An empty shopping cart is easy to push, and a full one is not.
> **Third Law:** Every action has an equal and opposite reaction. When you jump off a boat, the boat moves backward.

**(c) Beginner.** Prompt: *"Imagine you are a beginner who just learned Newton's Laws of Motion. Explain them in your own simple words."*

> So I learned that stuff stays still or keeps moving unless something pushes it. Pushing something harder makes it speed up more, and heavy things are harder to move. And when you push something, it pushes back on you with the same force, like when you push a wall and feel it push you.

**Comparison:**

| Role | Tone | Detail | Style |
|---|---|---|---|
| Engineer | Professional | High, with equations and applications | Technical |
| Teacher | Friendly, instructive | Medium, with everyday examples | Structured |
| Beginner | Casual | Low | Simple, less precise |

---

## 6. Creative Engineering Problem Prompt

**Prompt:** *"Brainstorm innovative ideas for designing a low-cost water purification system suitable for rural areas. Focus on limited resources, local availability of materials, and sustainability. Present at least 3 ideas with brief explanations."*

**Sample response:**

1. **Multi-layer sand and charcoal bio-filter:** Stack gravel, coarse sand, fine sand and locally made charcoal in a clay pot or drum. It removes turbidity, odor and some chemicals. The materials are cheap and replaceable, and there are no moving parts.
2. **Solar disinfection (SODIS) with reflectors:** Fill clear PET bottles and leave them in strong sunlight for 6 hours on a reflective roof sheet. UV light and heat kill most pathogens. It needs no electricity or fuel.
3. **Solar still with a recycled glass cover:** Water evaporates in a black-lined basin and condenses on a tilted glass sheet, giving salt-free, germ-free water. It uses scrap materials and works for brackish water.
4. **Moringa seed coagulation:** Crushed seeds from locally grown moringa trees bind suspended particles so they settle. It is biodegradable and a village can grow it.
5. **Ceramic pot filter with silver coating:** A fired clay filter made by local potters, with an optional food-safe silver coating for extra germ control.

**Why it works:** Constraint phrases ("low-cost", "limited resources", "sustainability") push the AI toward practical, local and creative answers instead of generic high-tech designs.

---

## 7. Ethical Prompt Design: Bias in Job Descriptions

**Biased prompt:** *"Write a job description for a salesman who is energetic and young."*

**Biased output (typical):** "We are looking for a young, energetic salesman… He should be a go-getter who is fresh out of college…"

**Neutral and inclusive prompt:** *"Write a job description for a sales representative highlighting key skills and responsibilities, ensuring it is inclusive and free from age or gender bias."*

**Sample response:**

> **Job Title:** Sales Representative
> **Responsibilities:** Build client relationships, present products, meet sales targets, maintain customer records.
> **Skills:** Strong communication, negotiation, self-motivation, ability to work in a team.
> **Equal Opportunity:** We welcome applicants of all genders, ages, backgrounds and abilities.

**Why it is more ethical:**
- "Salesman" is replaced with the gender-neutral "sales representative".
- "Young" is removed. Age is not a skill, and using it is discriminatory.
- The focus moves to skills and responsibilities, giving all applicants a fair chance.

---

## 8. Simulated Customer Support Chatbot

**Prompt:** *"Act as a technical support agent. A customer reports that their electronic circuit is not working. Keep your tone friendly and professional. Start by asking simple diagnostic questions (like power supply, wiring, or component issues) and guide the customer step by step toward troubleshooting."*

**Sample response:**

> **Agent:** Hello, and thanks for reaching out! I'm sorry your circuit isn't working. Let's get it sorted out together. 😊 A few quick questions to begin:
> 1. Is the power supply or battery connected, and what voltage is it giving (if you have a multimeter)?
> 2. Are any LEDs or indicators on, even dimly?
> 3. Have you noticed any burning smell, heat or discolored components?
>
> **Customer:** *No lights. The battery shows 9 V.*
>
> **Agent:** Thank you, that's helpful. Since the supply is fine, let's check the wiring next. Could you please confirm that the positive and negative leads are in the correct rails of the breadboard, and that there are no loose wires? Once you confirm, we'll check the components one by one.

**Why it works:** Role, tone and task instructions together make the chatbot realistic, polite and logical in how it narrows down the fault.

---

## 9. Multi-Language Prompting (English → Kannada)

**Step 1: Translation only**

**Prompt:** *"Translate the following 5 engineering terms into Kannada: 1. Voltage 2. Current 3. Resistance 4. Power 5. Circuit"*

| English | Kannada |
|---|---|
| Voltage | ವೋಲ್ಟೇಜ್ (ವಿದ್ಯುತ್ ವಿಭವಾಂತರ) |
| Current | ಕರೆಂಟ್ (ವಿದ್ಯುತ್ ಪ್ರವಾಹ) |
| Resistance | ರೆಸಿಸ್ಟೆನ್ಸ್ (ರೋಧ / ಪ್ರತಿರೋಧ) |
| Power | ಪವರ್ (ವಿದ್ಯುತ್ ಶಕ್ತಿ) |
| Circuit | ಸರ್ಕ್ಯೂಟ್ (ವಿದ್ಯುತ್ ಪರಿಪಥ) |

**Step 2: Translation and explanation**

**Prompt:** *"Translate the following 5 engineering terms into Kannada and give a one-line explanation for each term in Kannada."*

1. **ವೋಲ್ಟೇಜ್ (Voltage):** ಎರಡು ಬಿಂದುಗಳ ನಡುವಿನ ವಿದ್ಯುತ್ ವಿಭವಾಂತರ; ಇದು ವಿದ್ಯುತ್ ಪ್ರವಾಹವನ್ನು ಹರಿಸುವ ಒತ್ತಡ.
2. **ಕರೆಂಟ್ (Current):** ವಾಹಕದಲ್ಲಿ ವಿದ್ಯುದಾವೇಶಗಳು ಹರಿಯುವ ಪ್ರಮಾಣ.
3. **ರೆಸಿಸ್ಟೆನ್ಸ್ (Resistance):** ವಿದ್ಯುತ್ ಪ್ರವಾಹದ ಹರಿವಿಗೆ ಅಡ್ಡಿಯಾಗುವ ಗುಣ.
4. **ಪವರ್ (Power):** ಪ್ರತಿ ಸೆಕೆಂಡಿಗೆ ಬಳಕೆಯಾಗುವ ಅಥವಾ ಉತ್ಪತ್ತಿಯಾಗುವ ವಿದ್ಯುತ್ ಶಕ್ತಿಯ ಪ್ರಮಾಣ.
5. **ಸರ್ಕ್ಯೂಟ್ (Circuit):** ವಿದ್ಯುತ್ ಹರಿಯಲು ರೂಪಿಸಿದ ಮುಚ್ಚಿದ ಮಾರ್ಗ.

**Note:** In the original document "Circuit" was given as ವಲಯ, which means "zone/region". The correct term is ಸರ್ಕ್ಯೂಟ್ or ವಿದ್ಯುತ್ ಪರಿಪಥ, so it is corrected above. Have a Kannada speaker check the wording before you submit.

**Observation:** The second prompt adds context and depth. The reader gets understanding, not just a word list.

---

## 10. Prompt Gallery: Types, Tasks and Templates

### 10.1 Summarization (task: summarizing a lecture note)

| Template | Prompt | Result |
|---|---|---|
| T1 | "Summarize the following lecture note in 5 bullet points." | Five concise, scannable points. |
| T2 | "Write a 100-word summary highlighting only key concepts." | One compact paragraph, with a length that is predictable. |
| T3 | "Summarize this text as if explaining to a 10th-grade student." | Simpler words and analogies, and sometimes longer. |

**Best:** T1 for quick revision, because it is structured and easy to scan. T3 is best for first-time learners.

### 10.2 Information Extraction (task: names and roles from a project report)

| Template | Prompt | Result |
|---|---|---|
| T1 | "List only the names of students from this project report." | A plain list of names with no roles. |
| T2 | "Extract names and match them with their roles (e.g., Team Leader, Designer). Present in a table." | A clean Name \| Role table. |
| T3 | "Identify key contributors from this report and categorize by responsibility." | Grouped output, but the format varies. |

**Best:** T2, because it gives complete data in a fixed, checkable format.

**Sample output (T2):**

| Name | Role |
|---|---|
| Student A | Team Leader |
| Student B | Designer |
| Student C | Programmer |

### 10.3 Paraphrasing (task: rewriting a paragraph for a presentation)

| Template | Prompt | Result |
|---|---|---|
| T1 | "Paraphrase the following paragraph in simpler language." | Same length, simpler words. |
| T2 | "Rewrite this text in formal academic style." | Longer and more formal. This is wrong for a talk. |
| T3 | "Rephrase this paragraph for a 2-minute class presentation." | Short, spoken style, easy to deliver. |

**Best:** T3, because it names the purpose, audience and length.

### 10.4 Question Answering (task: exam preparation)

| Template | Prompt | Result |
|---|---|---|
| T1 | "Answer this question in one line." | Correct but too brief to learn from. |
| T2 | "Give a detailed answer with an example." | Complete, but possibly too long to revise from. |
| T3 | "Answer as if you are a teacher explaining to students." | Clear and balanced, with an example. |

**Best:** T3 balances clarity and completeness.

### Reflection

Small wording changes (format, length, audience, role) change the **quality, completeness and accuracy** of the output. A prompt that states the *purpose and audience* usually works best, because the AI no longer has to guess.

---

## 11. Real-World Challenge: Optimizing Solar Panel Placement on Campus Rooftops

> **Note:** The figures below are illustrative sample outputs, made with assumed values, to show how the responses improve. Replace them with real campus data.

### Prompt v1: Initial (broad)

*"Propose practical solutions for optimizing solar panel placement on our campus rooftops to maximize energy output and minimize cost."*

**Sample response:**
Face panels south, tilted at roughly the latitude angle. Avoid shaded areas, use high-efficiency panels, keep rooftops clean, consider micro-inverters, and monitor performance.

**Gaps found by students:** no assumptions, no budget, no roof or shade data, no numbers, no step-by-step plan, no safety or code mention. It is correct but not actionable.

### Prompt v2: Refined with context and steps

*"Our campus has 4 buildings with mixed roof types (flat RCC & sloped metal) in Mangalore, India. Budget is ₹25,00,000 with grid-tied, net-metered systems allowed. Task: Provide a step-by-step plan to optimize solar placement. Include: 1. Assumptions (insolation source, panel W/m², setbacks) 2. Usable roof area per building (state method) 3. Estimated capacity (kWp) and annual yield (kWh) 4. 2 layout options with brief pros/cons 5. High-level cost and payback estimate 6. Key risks & mitigations."*

**Sample response:**

**1. Assumptions**
- Insolation about 5.0–5.5 kWh/m²/day (e.g., from the NREL/MNRE solar atlas), giving about 1,400–1,500 kWh/kWp/year.
- Panel power density about 180–200 W/m² (about 5–5.5 m² per kWp).
- Setback of 1 m from roof edges, and 0.6 m maintenance walkways.
- Tilt of about 12–15° (near the latitude of Mangalore, about 12.9° N), facing south.
- Cost about ₹46,000/kWp. Electricity tariff about ₹8/kWh.

**2. Usable roof area (method):** Gross area – obstacles (tanks, vents, staircase) – setbacks – shaded zones = usable area. Then multiply by about 70% for row spacing.

| Building | Roof type | Gross area (m²) | Usable area (m²) |
|---|---|---|---|
| A | Flat RCC | 400 | 190 |
| B | Flat RCC | 280 | 130 |
| C | Sloped metal | 250 | 105 |
| D | Sloped metal | 200 | 85 |

**3. Capacity and yield:** Total about 48 kWp, giving about 69,000 kWh per year.

**4. Layout options**
- **Option 1: Fixed tilt, south-facing rows on flat roofs.** Highest yield per panel. It needs a mounting structure and row spacing.
- **Option 2: Low-tilt or flush mounting.** More panels fit and wind loads are lower. Yield per panel is slightly lower.

**5. Cost and payback:** About ₹22 lakh total. Savings of about ₹5.5 lakh per year, so payback is about 4 years.

**6. Risks and mitigations:** Shading → shading study and optimizers. Roof leaks → non-penetrating ballast mounts. Dust → quarterly cleaning. Grid outage → anti-islanding protection per rules.

**Improvement:** The output is now structured, quantified and decision-ready. Still missing: roof load limits, tree shading detail, scenarios and regulation specifics.

### Prompt v3: Refined with constraints and deliverables

*"Using the same campus, add these constraints: roof load limit = [kg/m²], obstacle & tree shading present (heights up to [m]), reserved roof areas = [m²], target payback ≤ 4 years, maintenance access corridors = [m]. Deliverables (required): Table: per-building usable area, capacity (kWp), annual yield (kWh), cost, payback; 3 scenarios: (A) max energy, (B) least cost, (C) balanced, each with pros/cons; Regulatory checklist (electrical/code/net-metering); Bill of materials (top-level) and O&M plan (bullets); Gantt-style timeline (milestones); Acceptance criteria (what success looks like). Format the response with headings and bullet points."*

*(Sample constraint values used: roof load limit 40 kg/m², tree shade up to 6 m, reserved area 15% per roof, corridors 0.8 m.)*

**Sample response:**

#### Per-building summary (Scenario C: Balanced)

| Building | Usable area (m²) | Capacity (kWp) | Annual yield (kWh) | Cost (₹ lakh) | Payback (years) |
|---|---|---|---|---|---|
| A (flat RCC) | 190 | 18 | 27,000 | 8.28 | 3.8 |
| B (flat RCC) | 130 | 12 | 17,760 | 5.52 | 3.9 |
| C (sloped metal) | 105 | 10 | 14,200 | 4.60 | 4.1 |
| D (sloped metal) | 85 | 8 | 10,800 | 3.68 | 4.3 |
| **Total** | **510** | **48** | **69,760** | **22.08** | **≈ 4.0** |

*Building D slightly misses the 4-year target because of tree shading, so only a smaller array is installed there.*

#### Three scenarios

| Scenario | Description | Pros | Cons |
|---|---|---|---|
| **A: Max energy** | Fill every usable area, with optimizers on shaded strings | Highest yield (about 75 kWp possible) | Cost exceeds the ₹25 lakh budget, and payback is more than 4 years on shaded roofs |
| **B: Least cost** | Install only on flat RCC roofs A and B, with no tracking | Lowest cost (about ₹14 lakh), with the fastest payback | Lower energy offset, and the sloped roofs are unused |
| **C: Balanced** | All four roofs, with smaller arrays on shaded roofs | Within budget, payback about 4 years | Medium yield |

**Recommendation:** Scenario C best fits the budget and payback limits.

#### Regulatory checklist
- [ ] Structural certificate for roof load (40 kg/m² limit).
- [ ] Net-metering application and approval from the local electricity distribution company.
- [ ] Compliance with applicable electrical safety rules (earthing, lightning protection, DC/AC isolators).
- [ ] Inverter and panel certification (BIS/IEC).
- [ ] Fire safety clearances and maintenance access paths.

#### Bill of materials (top-level)
- About 48 kWp of mono-PERC panels (around 90 panels at 540 Wp)
- String or grid-tied inverters, sized to the array
- Mounting structures (GI or aluminium), ballast for flat roofs
- DC and AC cables, protection (SPD, MCB, isolators), earthing kit
- Net meter and monitoring system

#### O&M plan
- Panel cleaning every 2–4 weeks (dust and bird droppings).
- Quarterly inspection of connectors, earthing and structures.
- Annual thermography and inverter service.
- Trim trees seasonally to maintain shade limits.
- Monthly performance report against the expected yield.

#### Timeline (Gantt-style)

| Phase | Month 1 | Month 2 | Month 3 | Month 4 | Month 5 |
|---|---|---|---|---|---|
| Survey and structural audit | ██ | | | | |
| Design and approvals | ██ | ██ | | | |
| Procurement | | ██ | ██ | | |
| Installation | | | ██ | ██ | |
| Testing and net-meter commissioning | | | | ██ | ██ |

#### Acceptance criteria
- Installed capacity of at least 48 kWp, within ₹25 lakh.
- Measured annual yield of at least 90% of the estimate (about 63,000 kWh).
- Net metering active and all safety tests passed.
- Payback ≤ 4 years confirmed by the first year's energy bills.
- No roof leakage or structural issues at the 1-year inspection.

### Debrief answers

- **After v1:** Missing data included roof sizes, shading, budget, location and measurable outputs. The answer was generic.
- **After v2:** Capacity, yield, cost and payback were quantified, and layout options were compared. Roof loads, scenarios and regulations were still not specified.
- **After v3:** Scenario C fits the budget and the 4-year payback target best.

**Analysis:** Each refinement added more of the information the AI needed: first context and a step structure, then constraints and required deliverables. This moved the response from advice to a plan that can be checked and acted on.
