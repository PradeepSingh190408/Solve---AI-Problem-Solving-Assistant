# Technical Documentation — Solve. AI Problem-Solving Assistant

**Author:** Pradeep Singh Parmar (`150096726191`)  
**Application:** `Solve. — AI Problem-Solving Assistant`

---

## 1. System Architecture

The application follows a client-side **Model–State–View** architecture organized across three core layers:

1. **Presentation Layer (`styles.css` & HTML Views):**
   - Centered application shell (`max-width: 1380px`, `border-radius: 24px`) framed inside a gradient viewport backdrop.
   - Fixed `230px` sidebar on desktop viewports (`>= 1024px`) with a slide-over drawer and backdrop overlay on mobile/tablet screens.
   - Five mutually exclusive `.view-panel` sections (`overview`, `trace`, `blueprint`, `report`, `settings`) toggled via HTML `[hidden]` attributes and `.is-active` entrance animations.
2. **State & Data Layer (`state`, `FRAMEWORKS`, `PRESETS` in `app.js`):**
   - Centralized `state` object tracking `activeView`, `selectedPresetId`, `frameworkId`, `apiKey`, `modelId`, `reasoningDepth`, `showNaiveComparison`, `highlightedTraceStep`, and the active problem dataset `state.data`.
3. **AI Inference & Resilience Layer (`callGeminiLiveAPI`, `mergeLivePayload`, `synthesizeCustomFallback`):**
   - Compiles structured prompts dynamically based on the active framework and reasoning depth, queries the Gemini REST API, normalizes the JSON response, and falls back gracefully if offline.

---

## 2. Application State Schema

```javascript
const state = {
  activeView: 'overview',          // 'overview' | 'trace' | 'blueprint' | 'report' | 'settings'
  selectedPresetId: 'canteen',     // 'canteen' | 'burnout' | 'commute' | 'wifi' | null
  frameworkId: 'cot',              // 'cot' | 'roses' | 'tot' | 'five-whys'
  apiKey: '...',                   // Loaded from local config.js or entered in Settings
  modelId: 'gemini-4-hydrogen',    // 'gemini-4-hydrogen' | 'gemini-3.8-flash'
  reasoningDepth: 'HIGH',          // 'MEDIUM' | 'HIGH' | 'XHIGH'
  showNaiveComparison: false,      // Controls Naive vs. Structured comparison panel
  highlightedTraceStep: null,      // Step number (1-5) highlighted when clicked from Overview
  data: { /* Active problem KPIs, chartBars, tracePreview, steps, solutions, risks */ }
};
```

---

## 3. Prompt Engineering Pipeline

When a problem is analyzed, `getPromptBlueprintModules()` and `callGeminiLiveAPI()` assemble five structured prompt sections:

| Module Tag | Purpose | Source Data |
| :--- | :--- | :--- |
| `[ROLE]` | Establishes analytical persona and student ownership | `FRAMEWORKS[state.frameworkId].role` |
| `[CONTEXT]` | Binds the target problem, domain, and operational guardrails | `state.data.problem`, `domain`, `constraintsSummary` |
| `[FRAMEWORK]` | Injects the cognitive reasoning methodology and depth setting | `FRAMEWORKS[state.frameworkId].directive`, `reasoningDepth` |
| `[STEPS]` | Enforces 5-stage sequential deduction without skipping steps | *Problem Framing → Root-Cause → Constraints → Scoring → Plan* |
| `[SCHEMA]` | Enforces strict JSON output matching the UI data contract | `generationConfig.responseMimeType = "application/json"` |

---

## 4. Gemini REST API Integration

### Endpoint & Request Configuration

- **Endpoint:**  
  `POST https://generativelanguage.googleapis.com/v1beta/models/{modelId}:generateContent?key={apiKey}`
- **Payload Structure:**
  ```json
  {
    "contents": [
      {
        "role": "user",
        "parts": [{ "text": "<Structured 5-Module Prompt>" }]
      }
    ],
    "generationConfig": {
      "responseMimeType": "application/json",
      "thinkingConfig": {
        "thinkingLevel": "HIGH"
      }
    }
  }
  ```

### Error Handling & Automatic Retry

1. **Primary Request:** Sends `generationConfig` with `thinkingConfig.thinkingLevel` set to `MEDIUM`, `HIGH`, or `XHIGH`.
2. **HTTP 400 Fallback Retry:** If the endpoint returns status `400` (for example, if a specific model build does not accept `thinkingConfig`), `callGeminiLiveAPI()` automatically retries the request without `thinkingConfig`.
3. **Offline / Network Fallback:** If the request fails due to network unavailability or an invalid key, `synthesizeCustomFallback(problemText)` constructs a complete 5-step reasoning trace, 3 ranked solutions, and a 30-day action plan locally.

---

## 5. UI Components & Print Architecture

- **Unified Button Alignment System (`.ui-btn`, `.ui-select`):** Standardizes button heights across tiers (`h-btn-30`, `h-btn-34`, `h-select-36`, `h-btn-36`, `h-btn-38`, `h-btn-40`, `h-btn-44`) using `inline-flex`, `align-items: center`, and `white-space: nowrap`.
- **Zero-Wrap 4-Column KPI Strip (`.kpi-strip-card`):** Uses CSS Grid (`repeat(4, minmax(0, 1fr))`) with responsive breakpoints at `1160px` (2 columns) and `719px` (1 column) and `white-space: nowrap` metric rows to prevent number wrapping.
- **Print / Save PDF Media Rules (`@media print`):** Hides `.no-print` navigation, toolbars, and backdrops while expanding `#printableReportSheet` cleanly across printed pages using `break-inside: avoid`.