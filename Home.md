<p align="center">
  <img width="340" alt="Wanderwise logo" src="https://github.com/user-attachments/assets/ec4738db-64c4-4184-a0ff-306287adfbe3" />
</p>

**Wanderwise** turns a destination and a person's tastes into a **realistic, optimized day-by-day trip**:
real opening hours, real travel times, real costs, that the traveler can reshape in plain
language. The engine is a **recommendation model we train ourselves**, not an off-the-shelf
chatbot.

📦 **Code repository:** https://github.com/htmw/F2026-Team4 · **Current sprint:** Sprint 3

---

# Project Description

_(A description of **what the project is** (not a problem statement.)_

Two people going to the same city should get two different trips. Our system builds a
**personalized travel itinerary**: the traveler describes where they are going, how long,
their interests (food, history, nightlife, nature…), budget, pace, and walking tolerance, and
the system returns an hour-by-hour plan for each day that is actually executable. Nothing is
closed when you arrive, the day is not one long unrealistic march across the city, and the
cost stays within budget.

Three parts do three different jobs:

- A **trained machine-learning model** (learning-to-rank) scores and ranks candidate places
  *for that specific traveler*. This is the heart of the project.
- A **deterministic optimizer** packs the top-ranked places into a schedule that respects
  opening hours, travel time, budget, and energy.
- A **language model** turns the traveler's free text into structured preferences and writes
  the human-readable "why we picked this" explanations.

The traveler can then edit the plan conversationally ("less walking", "more nightlife",
"what if it rains tomorrow?") and the system re-optimizes the affected part.

---

# Team Members

<table>
<tr>
<td align="center" width="175">
<img src="https://github.com/user-attachments/assets/b9043c2a-6d41-4993-98c2-936127d721c7" width="110"><br>
<b>Syed Ali Ghazi</b><br>
Lead / Backend / LLM layer/AI<br>
<sub>Product Owner</sub><br>
<sub><a href="https://github.com/alighazi288">@alighazi288</a></sub>
</td>
<td align="center" width="175">
<img src="https://github.com/user-attachments/assets/0a7ce449-b6ed-45b6-af31-9e0e6749194a" 
width="110"><br>
<b>Sidhartha Boddupally</b><br>
Model & Ranking<br>
<sub>Developer</sub><br>
<sub><sub><a href="https://github.com/sid416">@sid416</a></sub></sub>
</td>
<td align="center" width="175">
<img src="https://github.com/user-attachments/assets/3b886fff-d643-42e6-b97b-4a1f07e64855"
 width="110"><br>
<b>Ramu kommu</b><br>
Optimizer<br>
<sub>Scoring + scheduling</sub><br>
<sub><a href="https://github.com/ram8k">@ram8k</a></sub>
</td>
<td align="center" width="175">
<img src="https://github.com/user-attachments/assets/7224d026-4517-434d-9d13-4bd38dd25192" width="110"><br>
<b>Bala Ravi Raja Polisetty</b><br>
Testing<br>
<sub></sub><br>
<sub><a href="https://github.com/Bala-Ravi-Raja-Polisetty">@Bala-Ravi-Raja-Polisetty</a></sub>
</td>
<td align="center" width="175">
<img src="https://github.com/user-attachments/assets/ea9e9e34-a157-4d51-bd0b-6bb7dc1c9295" width="110"><br>
<b>Sushma</b><br>
Data<br>
<sub>Confidence + cleaning</sub><br>
<sub><a href="https://github.com/Sushmakomakula">@Sushmakomakula</a></sub></td>
<td align="center" width="175">
<img src="https://github.com/user-attachments/assets/8c16f6ba-2a56-4dd7-b4cf-2452f518422c" width="110"><br>
<b>K.Srija</b><br>
Developer<br>
<sub>Scrum Master</sub><br>
<sub><a href="https://github.com/srija-2420">@srija-2420</a></sub>
</td>
</table>

---

# Project Design

_(An overview of **how** we implement the project.)_

![System architecture: how a traveler's request becomes a personalized, executable itinerary](architecture.png)

**The idea that lets 6 people build in parallel: data contracts.** Every part of the system
talks through three fixed data shapes (JSON Schemas), never by reaching into each other's
code. So each team builds and tests against these shapes independently:

- **TravelerProfile**: everything about the traveler (interest weights, pace, budget, walking
  tolerance). Produced by the form + the LLM; consumed by the ranker.
- **Place**: one visitable thing, with `confidence: known / inferred / unknown` on its hours
  and price. Produced by ingest, consumed by the ranker + scheduler.
- **Itinerary**: the finished day-by-day plan. Produced by the scheduler; consumed by the UI.

> 📖 Full architecture, the three schemas, and the ML approach live in the code repo:
> [DESIGN.md](https://github.com/htmw/F2026-Team4/blob/main/DESIGN.md).

**The machine-learning core.** The scorer is a model we *train* (LightGBM, learning-to-rank).
We evaluate it (NDCG@k) against baselines: popularity, a hand-coded scorer, and an
LLM-only recommender, to show a trained, personalized recommender produces better trips. See
the [Diagrams](#architecture-diagrams) below; full ML details are in
[DESIGN.md](https://github.com/htmw/F2026-Team4/blob/main/DESIGN.md).

---

# Languages and Tools

### Languages
<p>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/python/python-original.svg" width="45" height="45" title="Python"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/typescript/typescript-original.svg" width="45" height="45" title="TypeScript"/>
</p>

- **Python 3.11** — backend, ML, data
- **TypeScript** — frontend

### Frameworks & Libraries
<p>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/fastapi/fastapi-original.svg" width="45" height="45" title="FastAPI"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/react/react-original.svg" width="45" height="45" title="React"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/vitejs/vitejs-original.svg" width="45" height="45" title="Vite"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/numpy/numpy-original.svg" width="45" height="45" title="NumPy"/>
</p>

- **FastAPI** — the API service
- **React + Vite** — the frontend
- **LightGBM** — the trained learning-to-rank recommender (the ML core)
- **NumPy** — features & evaluation
- **Ollama** — local open-source LLM

### Data & Storage
<p>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/sqlite/sqlite-original.svg" width="45" height="45" title="SQLite"/>
</p>

- **SQLite** → Postgres only if we outgrow it
- **OpenStreetMap / Overpass** — real place data

### Dev, CI & Testing
<p>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/github/github-original.svg" width="45" height="45" title="GitHub"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/git/git-original.svg" width="45" height="45" title="Git"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/nodejs/nodejs-original.svg" width="45" height="45" title="Node.js"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/npm/npm-original-wordmark.svg" width="45" height="45" title="npm"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/pytest/pytest-original.svg" width="45" height="45" title="pytest"/>
</p>

- **GitHub + GitHub Actions** — version control + CI (lint + tests on every PR)
- **uv** — Python dependency management · **make** — one-command tasks
- **pytest** (Python) · **vitest** (web)

> **Why these:** Boring and reliable over clever.

---
# CS691 Deliverables

## Presentations (Sprint Reviews)

### Sprint 0
- Deliverable 1 presentation video — [YouTube](https://youtu.be/XsSy5EAeXis)
- Deliverable 1 presentation video — [GitHub (downloadable)](Sprint0-presentation.mp4)
- Slides: ([PowerPoint](Sprint0-Presentation.pptx)) · Slides: ([PDF](Sprint0-Presentation.pdf))

### Sprint 1

- **Sprint 1 Presentation (YouTube):** [Watch Recording](https://youtu.be/4wKwaMzufzI)
- **Sprint 1 Presentation (GitHub):** [Download Recording](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/Sprint-1/WanderWise_Sprint1_Presentation.mp4)
  
- **Sprint 1 Presentation (PowerPoint):** [Download PPT](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/Sprint-1/Sprint1_Presentation.pptx)
- **Sprint 1 Presentation (PDF):** [Download PDF](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/Sprint-1/Sprint1_Presentation.pdf)
- **Prototype:** [Open the live WanderWise app](https://wanderwise-web.onrender.com/)
  - Enter a destination, travel dates, interests, and budget. Click **Generate Itinerary** to see the day-by-day plan.
  - To explore or test the backend endpoints, open the [WanderWise API documentation](https://wanderwise-api-97zn.onrender.com/docs).
- **Sprint 1 Demo (YouTube):** [Watch Demo](https://youtu.be/lNkzOVFbzgg)
- **Sprint 1 Demo (GitHub):** [Download Demo](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/Sprint-1/WanderWise_Sprint1_Demo.mp4)
- **Sprint 1 Source Code:** [View Source Code](https://github.com/htmw/F2026-Team4)

### Sprint 2
- **Sprint 2 Presentation (YouTube):** [Watch Recording](https://youtu.be/vdT4frHneew)
- **Sprint 2 Presentation Video:** [Download Recording](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/Sprint-2/WanderWise_Sprint2_Presentation.mp4)

- **Slides (PowerPoint):** [Download Sprint 2 PowerPoint](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/Sprint-2/WanderWise_Sprint2_Final.pptx)

- **Slides (PDF):** [Download Sprint 2 PDF](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/Sprint-2/Wanderwise-Sprint2-ppt%20for%20presentation.pdf)

- **Sprint 2 Source Code:** [View Source Code](https://github.com/htmw/F2026-Team4)

- **Sprint 2 Demo:** [Watch on YouTube](https://youtu.be/2sTqkZ90e_w) · [Download recording](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/Sprint-2/WanderWise_Sprint2_Demo.mp4)
### Sprint 3
- **Deliverable 4 presentation video:** [Watch on YouTube](https://youtu.be/7XZKI62wInE) · [Download recording (GitHub)](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/WanderWise_Sprint3_Presentation.mp4)· [Download recording (GitHub)](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/WanderWise_Sprint3_Presentation.mp4)
- **Slides (PowerPoint):** [Download PowerPoint](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/Wanderwise-Sprint3-Presentation-Final.pptx) · **Slides (PDF):** [View PDF](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/Wanderwise-Sprint3-Presentation-Final.pdf)
- **Final MVP Demo:** [Watch on YouTube](https://youtu.be/FLT_mV23wEQ) · [Download recording](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/WanderWise_Sprint3_MVP_Demo.mp4)[Download recording](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/WanderWise_Sprint3_MVP_Demo.mp4) 
- **MVP Source Code:** [View WanderWise source code on GitHub](https://github.com/htmw/F2026-Team4/tree/main)

## Sprint Burndown Charts and Completed Tasks

_(One chart **per sprint**, showing only that sprint's tasks/stories.)_

- **Sprint 0** completed tasks + burndown:  _(due: Sprint 0)_
### Sprint 1 Burndown

- **Sprint 1 Burndown Chart (PDF):** [Download PDF](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/Sprint-1/Sprint1_Burndown.pdf)
- **Sprint 1 Burndown Chart (Excel):** [Download Excel](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/Sprint-1/Sprint1_Burndown.xlsx)

### Sprint 1 Completed Tasks
- **Sprint 1 Completed Stories (PDF):** [Download PDF](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/Sprint-1/Sprint1_Completed_Stories.pdf)
- **Sprint 1 Completed Stories (Excel):** [Download Excel](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/Sprint-1/Sprint1_Completed_Stories.xlsx)

### Sprint 2 Burndown

- **Excel:** [Download Sprint 2 Metrics Excel](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/Sprint-2/WanderWise_Sprint2_Metrics.xlsx)
- **PDF:** [Download Sprint 2 Metrics PDF](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/Sprint-2/Sprint2_Metrics.pdf)

### Sprint 2 Completed Tasks

- **Excel:** [Download Sprint 2 Completed Tasks Excel](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/Sprint-2/WanderWise_Sprint2_Completed_Tasks.xlsx)
- **PDF:** [Download Sprint 2 Completed Tasks PDF](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/Sprint-2/WanderWise_Sprint2_Completed_Tasks.pdf)
### Sprint 3 Burndown

- **Excel:** [Download Sprint 3 Burndown Chart Excel](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/WanderWise_Sprint3_Burndown.xlsx)
- **PDF:** [Download Sprint 3 Burndown Chart PDF](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/WanderWise_Sprint3_Burndown.pdf)

### Sprint 3 Completed Tasks

- **Excel:** [Download Sprint 3 Completed Tasks Excel](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/WanderWise_Sprint3_Completed_Tasks.xlsx)
- **PDF:** [Download Sprint 3 Completed Tasks PDF](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/WanderWise_Sprint3_Completed_Tasks.pdf)
## Sprint Planning

_(A recording of the planning event **before** the sprint's work - YouTube + downloadable.)_

- **Sprint 1 planning:** [Watch on YouTube](https://youtu.be/rKPDd_JMUxY) · [Download recording](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Sprint1-planning.mp4)
- **Sprint 2 planning:** [Watch on YouTube](https://youtu.be/vV4vsM2_OI4) · [Download recording](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/Sprint-2/WanderWise_Sprint2_Planning.mp4)
- **Sprint 3 planning:** [Watch on YouTube](https://youtu.be/M42FmJND2xQ) · [Download recording](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/WanderWise_Sprint3_Planning.mp4)

## Retrospectives

_(A recording of the retro for each sprint — YouTube + downloadable.)_


- **Sprint 0 retrospective:** [Watch on YouTube](https://youtu.be/W9WPLBnQMI0) · [Download recording](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Sprint0-retrospective.mp4)
- **Sprint 1 retrospective:** [Watch on YouTube](https://youtu.be/lgjurIbAln4) · [Download recording](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/Sprint-1/WanderWise_Sprint1_Retrospective.mp4)
- **Sprint 2 retrospective:** [Watch on YouTube](https://youtu.be/aE5YVyyYIHo) · [Download recording](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/Sprint-2/WanderWise_Sprint2_Retrospective.mp4)
- **Sprint 3 retrospective:** [Watch on YouTube](https://youtu.be/7PrqNggR9no) · [Download recording](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/WanderWise_Sprint3_Retrospective.mp4)[Download recording](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/WanderWise_Sprint3_Retrospective.mp4)

## Team Working Agreement

- **Meetings:** we meet in person every **Tuesday before class**, with day-to-day coordination async on **WhatsApp**.
- **Definition of done:** work is done when it's on a branch, passes CI, is reviewed by one
  teammate, and is merged — not "it works on my machine."
- **Deadlines:** each person's sprint work is committed **48 hours before** the deadline, not
  an hour before. No dumping everything on one person to assemble at the end.
- **Communication:** WhatsApp is our primary channel; reply within ~24h; flag blockers early; ask for help, don't go silent.
- **If someone can't deliver:** tell the team as soon as you know, so we can re-plan — not on
  the due date.
- **Reviews & reminders:** we review each other's PRs; we *do* remind each other, and nobody
  takes a nudge personally.

Full agreement: [Word](Team-Working-Agreement.docx) · [PDF](Team-Working-Agreement.pdf)

## Architecture Diagrams

**Conceptual architecture** _(draft below, refine by Sprint 1)_:

```mermaid
flowchart TD
    UI["Web frontend (React)"] --> API["API / Orchestrator (FastAPI)"]
    API --> LLMc["LLM layer (Ollama)"]
    API --> Ranker["Trained ranker (LightGBM)"]
    API --> Sched["Optimizer / scheduler"]
    Ranker --> Sched
    Ingest["Ingest (OSM)"] --> DB[("Places cache / state (SQLite)")]
    DB --> Ranker
    DB --> Sched
    API --> DB
```

**Sequence — planning a trip** _(draft below, refine by Sprint 1)_:

```mermaid
sequenceDiagram
    actor T as Traveler
    participant W as Frontend
    participant A as API
    participant R as Ranker
    participant S as Scheduler
    T->>W: enters destination, dates, interests
    W->>A: POST /plan (TravelerProfile)
    A->>R: score candidate places
    R-->>A: ranked places
    A->>S: schedule top places
    S-->>A: Itinerary
    A-->>W: Itinerary (JSON)
    W-->>T: day-by-day plan
```

## Architecture Diagram

### Conceptual Architecture Diagram
[View Conceptual Architecture Diagram](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/Sprint-2/WanderWise_Sprint2_Architecture_Diagram%20%281%29.png)

### Context Diagram
[View Context Diagram](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/Sprint-2/WanderWise_Sprint2_Context_Diagram%20%281%29.png)

### Sequence Diagram
[View Sequence Diagram](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/Sprint-2/WanderWise_Wiki_Sequence_Diagram.png)

### Class Diagram (UML)
[View Class Diagram](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/Sprint-2/WanderWise_Sprint2_Class_Diagram%20%281%29.png)

### Use-Case Diagram

[View Use-Case Diagram](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/WanderWise_UML_Use_Case_Diagram.png)

---

# Final Artifacts

_(Appears from Sprint 2 on. Keep as plain text until each file exists.)_

## Final MVP Demo
- **MVP demo video:** [Watch on YouTube](https://youtu.be/FLT_mV23wEQ) · [Download recording](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/WanderWise_Sprint3_MVP_Demo.mp4)
## Application Manuals
### Technical Paper

- **WanderWise IEEE Technical Paper:** [View / Download PDF](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/Technical-Paper/WanderWise_Technical_Paper.pdf) · [Download Word Document](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/Technical-Paper/WanderWise_Technical_Paper.docx)
- **Final Technical Paper (Sprint 3):** [View / Download PDF](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/Technical-Paper/WanderWise_Sprint3_Final_Technical_Paper.pdf) · [Download Word Document](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/Technical-Paper/WanderWise_Sprint3_Final_Technical_Paper.docx)
### User Manual
- [View / Download User Manual (PDF)](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/Wanderwise-User-Manual.pdf) · [Download User Manual (Word)](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/Wanderwise-User-Manual.docx)
### Deployment Manual
- [View / Download PDF](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/Wanderwise-Deployment-Manual.pdf) · [Download Word](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/Wanderwise-Deployment-Manual.docx)
### API Documentation
- **Live docs:** [Open WanderWise API Docs](https://wanderwise-api-97zn.onrender.com/docs)
- **PDF:** [View API Reference](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/WanderWise_API_Documentation.pdf)
- **Word:** [Download API Reference](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/WanderWise_API_Documentation.docx)

---

# Additional Project Artifacts

## Product Personas (at least 3)

![Arjun Mehta persona](https://github.com/htmw/F2026-Team4/blob/testing/Bala-sprint1-frontend/docs/Persona-1-Arjun-Mehta.png?raw=true)

![Sarah Johnson persona](https://github.com/htmw/F2026-Team4/blob/testing/Bala-sprint1-frontend/docs/Persona-2-Sarah-Johnson.png?raw=true)

![Michael Thompson persona](https://github.com/htmw/F2026-Team4/blob/testing/Bala-sprint1-frontend/docs/Persona-3-Michael-Thompson.png?raw=true)

_(Draft below so Sprint 1 is a head start: refine and add a photo/avatar for each. due: Sprint 1.)_

### Persona 1 — Arjun Mehta, 24 | Budget-Conscious Student Traveler

- **Age:** 24
- **Education:** MSc Computer Science (in progress)
- **Hometown:** Pune, India
- **Family:** Single
- **Occupation:** Graduate student and part-time teaching assistant
- **About:** Arjun travels between semesters on a tight budget. He spends hours researching attractions but wants to avoid backtracking and overspending.
- **Goals:**
  - Stay within a fixed trip budget.
  - Visit important tourist attractions.
  - Reduce travel time between stops.
- **Frustrations:**
  - Generic itineraries suggest expensive activities.
  - Attractions are too far apart.
  - Opening hours and prices may be outdated.
- **Quote:** *"I want to explore the city without exceeding my budget or wasting time between places."*
- **How WanderWise Helps:** Budget-aware ranking, verified hours and costs, and walking-limit preferences.

### Persona 2 — Sarah Johnson, 38 | Parent Planning a Family Vacation

- **Age:** 38
- **Education:** BBA, Marketing
- **Hometown:** Chicago, USA
- **Family:** Married, two children aged 7 and 10
- **Occupation:** Marketing manager
- **About:** Sarah plans family vacations and needs a flexible, comfortable schedule that works for both children and adults.
- **Goals:**
  - Find activities suitable for adults and children.
  - Keep each day comfortable and flexible.
  - Minimize travel between attractions.
- **Frustrations:**
  - Generic itineraries include too many activities.
  - Children get tired during long walks.
  - Delays can disrupt the whole day's schedule.
- **Quote:** *"I want my family to enjoy the trip without rushing, walking too much, or missing breaks."*
- **How WanderWise Helps:** Family-friendly filters, meal and rest breaks, and easy itinerary re-planning.

### Persona 3 — Michael Thompson, 63 | Traveler with Limited Mobility

- **Age:** 63
- **Education:** B.Ed, History
- **Hometown:** Manchester, UK
- **Family:** Married
- **Occupation:** Retired secondary-school teacher
- **About:** Michael enjoys visiting historical and cultural attractions but needs a physically manageable itinerary because walking long distances is difficult.
- **Goals:**
  - Visit historical and cultural attractions.
  - Avoid long walks and rushed schedules.
  - Access dependable accessibility information.
- **Frustrations:**
  - Generic itineraries assume visitors can walk long distances.
  - Accessibility information is often missing.
  - Overcrowded schedules cause exhaustion.
- **Quote:** *"I need to know my itinerary is physically manageable before I begin the trip."*
- **How WanderWise Helps:** Accessibility filters, shorter routes and rest time, and confidence warnings for unverified details.


## User Stories and Acceptance Criteria

_(Maintained as a spreadsheet; link the PDF + Excel exports here. Starter stories below.)_

| ID | As a… | I want… | so that… | Acceptance criteria |
|---|---|---|---|---|
| US-1 | traveler | to enter my destination, dates, and interests | I get a plan made for me | form validates input; a valid TravelerProfile is produced; an itinerary is returned |
| US-2 | traveler | to see a day-by-day schedule with times & cost | I know what to do and what it costs | each day lists timed stops; per-stop + total cost shown |
| US-3 | traveler | to see *why* each place was chosen | I trust the recommendation | every stop shows a short reason |
| US-4 | traveler | to see which info is estimated vs verified | I know what to double-check | stops with unverified hours/price are visibly marked |
| US-5 | traveler | to edit my plan in plain language | it fits how I feel today | _(Sprint 2+)_ a natural-language edit updates the affected day |

- **Sprint 1 User Stories and Acceptance Criteria:** [View PDF](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/Sprint-1/Sprint1_User_Stories.pdf) · [Download Excel](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/Sprint-1/Sprint1_User_Stories.xlsx)

- **Sprint 2 User Stories and Acceptance Criteria:** [Download PDF](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/Sprint-2/WanderWise_Sprint2_User_Stories_Acceptance_Criteria.pdf) · [Download Excel](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/Sprint-2/WanderWise_Sprint2_User_Stories_Acceptance_Criteria.xlsx)

### Sprint 3 User Stories and Acceptance Criteria

- **Excel:** [Download Sprint 3 User Stories and Acceptance Criteria](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/WanderWise_Sprint3_User_Stories_and_Acceptance_Criteria.xlsx)
- **PDF:** [View Sprint 3 User Stories and Acceptance Criteria](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/WanderWise_Sprint3_User_Stories_and_Acceptance_Criteria.pdf)

## Application Test Cases

_(Maintained as a spreadsheet; link the PDF + Excel exports. Starter cases below — the repo's
automated tests already cover several of these.)_

| ID | Story | Steps | Expected result |
|---|---|---|---|
| TC-1 | US-1 | POST `/plan` with a valid profile | 200 OK, response validates against the Itinerary schema |
| TC-2 | US-1 | POST `/plan` with empty interests | 422, request rejected with a clear error |
| TC-3 | US-2 | Request a 3-day trip | itinerary has 3 days, each with timed stops |
| TC-4 | US-4 | Include a place with unverified hours | the itinerary carries a confidence warning |

- **Test Cases (Sprint 1):**
  - **Excel:** [Download Test Cases](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/Sprint-1/Sprint1_Test_Cases.xlsx)
  - **PDF:** [View Test Cases](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/Sprint-1/Sprint1_Test_Cases.pdf)

- **Test Cases (Sprint 2):**
  - **Excel:** [Download Test Cases Excel](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/Sprint-2/WanderWise_Sprint2_Application_Test_Cases.xlsx)
  - **PDF:** [Download Test Cases PDF](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/Sprint-2/WanderWise_Sprint2_Application_Test_Cases.pdf)

  ### Sprint 3 Application Test Cases

- **Excel:** [Download Sprint 3 Test Cases Excel](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/WanderWise_Sprint3_Test_Cases.xlsx)
- **PDF:** [Download Sprint 3 Test Cases PDF](https://raw.githubusercontent.com/wiki/htmw/F2026-Team4/Documents/WanderWise_Sprint3_Test_Cases.pdf)
---

<sub>Structure follows the CS691 wiki checklist. Content is the team's own. Keep it cumulative:
add each sprint, never delete the last.</sub>
