# Solve. — AI Problem-Solving Assistant

**Student Name:** Pradeep Singh Parmar  
**Roll / ID Number:** `150096726191`  
**Mini-Project Topic:** Apply step-by-step and structured prompting to solve a selected real-world problem and generate a formal problem-solving report.

---

## Overview

**Solve.** is an interactive, student-friendly web application that transforms open-ended real-world problems into structured, step-by-step action plans and publication-ready reports using Google's **Gemini API**.

Instead of relying on vague single-line ("naive") prompts, the application wraps every problem inside a modular 5-stage prompt engineering pipeline (`[ROLE]`, `[CONTEXT]`, `[FRAMEWORK]`, `[STEPS]`, and `[SCHEMA]`), forcing the AI model to respect operational budgets, timelines, and feasibility trade-offs.

---

## Key Features

- **1-Step Problem Onboarding:** Type any custom real-world problem into the top search bar or select one of four built-in campus presets (*Canteen Waste*, *Exam Burnout*, *Campus Parking*, *Hostel Wi-Fi*).
- **4 Structured Prompting Frameworks:**
  - **CoT + RISEN:** Chain-of-Thought step-by-step deductions paired with Role, Instructions, Steps, End Goal, and Narrowing constraints.
  - **ROSES + Least-to-Most:** Progressive sub-problem decomposition from simplest constraint to full operational architecture.
  - **Tree-of-Thoughts (ToT):** Multi-branch candidate exploration that scores competing paths and prunes high-CapEx options.
  - **5-Whys + STAR:** Root-cause causal drilling paired with Situation, Task, Action, and Result planning.
- **5-View Dashboard Workspace:**
  1. **Overview:** 4-column KPI strip (*Solution Score*, *Reasoning Steps*, *Constraint Fit*, *Action Plan*), interactive 6-column confidence bar chart, 4-step reasoning trace feed, and a Candidate Solutions table with an **Inspect** detail modal.
  2. **Step Trace:** Detailed 5-stage breakdown displaying *Input Focus*, *Reasoning Logic*, and *Structured Output* for each step.
  3. **Prompt Blueprint:** Modular prompt inspector with a side-by-side **Naive vs. Structured** prompt comparison toggle and one-click copy.
  4. **Final Report:** Formal 7-section academic report with **Copy Report**, **Download .MD**, and **Print / Save PDF** export.
  5. **Settings:** Live Gemini API key manager, model switcher (**Gemini 4 Hydrogen** & **Gemini 3.8 Flash**), reasoning depth selector (`MEDIUM`, `HIGH`, `XHIGH`), and connection tester.
- **Offline & Fault-Tolerant Fallback:** Includes automatic HTTP 400 parameter retry and local structured synthesis so live demonstrations work smoothly even without network connectivity.

---

## Project File Structure

```text
solve-ai-problem-solver/
├── index.html                  # Main application markup (links styles.css and app.js)
├── styles.css                  # Complete layout, responsive grid, animation, and print stylesheet
├── app.js                      # Frameworks, preset datasets, UI renderers, and Gemini API integration
├── config.example.js           # Safe template for local API key configuration
├── .gitignore                  # Excludes local config.js and environment files from Git
├── project_report.html         # Formal printable mini-project report document
├── PROJECT_DOCUMENTATION.md    # Technical architecture and API schema documentation
└── README.md                   # Project overview and quick-start guide
```

---

## Quick Start

1. Place `index.html`, `styles.css`, and `app.js` in the same folder.
2. *(Optional)* Copy `config.example.js` to `config.js` and paste your Gemini API key locally, or enter it inside the **Settings** tab in the app.
3. Open `index.html` in any modern web browser (Chrome, Edge, Safari, or Firefox).
4. Click any **Quick Scenario** pill (e.g., **Canteen Waste**) or enter a custom real-world problem in the top bar and click **Solve**.
5. Navigate through **Overview**, **Step Trace**, **Prompt Blueprint**, and **Final Report** using the left sidebar, and click **Print / Save PDF** to export your completed report.

---

## Technologies Used

- **Frontend:** HTML5, CSS3 (`styles.css`), Tailwind CSS utilities, Vanilla JavaScript (`app.js`)
- **AI Integration:** Google Generative Language REST API (`gemini-4-hydrogen` and `gemini-3.8-flash`) with structured JSON output enforcement