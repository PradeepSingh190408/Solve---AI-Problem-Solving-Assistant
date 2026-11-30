/* ==========================================================================
   SOLVE. — AI PROBLEM-SOLVING ASSISTANT STYLESHEET (styles.css)
   Author: Pradeep Singh Parmar (Roll/ID: 150096726191)
   ========================================================================== */

/* ==========================================================================
   1. GLOBAL RESET, TYPOGRAPHY & NON-BLOCKING GUARANTEES
   ========================================================================== */
*, *::before, *::after {
  box-sizing: border-box;
}

*::before, *::after {
  pointer-events: none;
}

[hidden] {
  display: none !important;
}

html, body {
  margin: 0;
  padding: 0;
  font-family: 'Inter', 'Plus Jakarta Sans', system-ui, -apple-system, sans-serif;
  color: #141B29;
  -webkit-font-smoothing: antialiased;
}

svg {
  pointer-events: none;
  flex-shrink: 0;
}

/* ==========================================================================
   2. SPACIOUS OUTER VIEWPORT & CENTERED APP SHELL
   ========================================================================== */
.viewport-backdrop {
  min-height: 100vh;
  background: linear-gradient(135deg, #0047CC 0%, #1A75FF 48%, #003399 100%);
  position: relative;
  overflow-x: hidden;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 28px 0;
}

.app-shell {
  width: 96%;
  max-width: 1380px;
  min-height: 88vh;
  margin: 0 auto;
  background: #F5F7FB;
  border-radius: 24px;
  box-shadow: 0 24px 60px rgba(10, 35, 90, 0.18);
  display: flex;
  overflow: hidden;
  position: relative;
  z-index: 10;
}

@media (max-width: 1023px) {
  .viewport-backdrop {
    padding: 0;
  }
  .app-shell {
    width: 100%;
    border-radius: 0;
    min-height: 100vh;
  }
}

/* ==========================================================================
   3. UNIFIED BUTTON & SELECT ALIGNMENT SYSTEM
   ========================================================================== */
.ui-btn,
.ui-select {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  line-height: 1;
  white-space: nowrap;
  font-family: inherit;
  cursor: pointer;
  transition: background-color 0.2s ease, color 0.2s ease, border-color 0.2s ease, transform 0.15s ease;
}

.ui-btn:active {
  transform: scale(0.985);
}

.ui-btn:disabled {
  opacity: 0.65;
  cursor: not-allowed;
}

/* Standardized Height Tiers */
.h-btn-30 { height: 30px; padding: 0 12px; border-radius: 8px; font-size: 12px; font-weight: 600; }
.h-btn-34 { height: 34px; padding: 0 14px; border-radius: 999px; font-size: 12.5px; font-weight: 600; }
.h-select-36 { height: 36px; padding: 0 14px; border-radius: 10px; font-size: 12.5px; font-weight: 600; min-width: 210px; }
.h-btn-36 { height: 36px; padding: 0 14px; border-radius: 999px; font-size: 12.5px; font-weight: 600; }
.h-btn-38 { height: 38px; padding: 0 16px; border-radius: 10px; font-size: 12.5px; font-weight: 600; }
.h-btn-40 { height: 40px; padding: 0 16px; border-radius: 12px; font-size: 12.5px; font-weight: 600; }
.h-btn-44 { height: 44px; padding: 0 22px; border-radius: 14px; font-size: 13.5px; font-weight: 600; }

/* ==========================================================================
   4. LEFT SIDEBAR (230px FIXED ON DESKTOP, RESPONSIVE DRAWER ON MOBILE)
   ========================================================================== */
.sidebar {
  width: 230px;
  flex-shrink: 0;
  background: #F3F6FB;
  border-right: 1px solid #E8EDF5;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  padding: 28px 20px;
  z-index: 40;
}

.nav-list {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.nav-item {
  height: 44px;
  border-radius: 12px;
  padding: 0 14px;
  display: flex;
  align-items: center;
  justify-content: flex-start;
  gap: 12px;
  width: 100%;
  border: none;
  cursor: pointer;
  font-size: 13.5px;
  font-weight: 500;
  line-height: 1;
  white-space: nowrap;
  background: transparent;
  color: #6E7B91;
  transition: background-color 0.2s ease, color 0.2s ease;
}

.nav-item:hover {
  background: #E8EEF8;
  color: #141B29;
}

.nav-item.active {
  background: #0066FF !important;
  color: #FFFFFF !important;
  font-weight: 600;
}

/* Brand Logo Container Hover & Depth */
.brand-logo-box {
  overflow: hidden;
  flex-shrink: 0;
  box-shadow: 0 4px 12px rgba(0, 102, 255, 0.16);
  transition: transform 0.22s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.22s ease;
}

.brand-logo-box:hover {
  transform: scale(1.04);
  box-shadow: 0 6px 16px rgba(0, 102, 255, 0.24);
}

@media (max-width: 1023px) {
  .sidebar {
    position: fixed;
    top: 0;
    bottom: 0;
    left: 0;
    transform: translateX(-100%);
    transition: transform 0.25s cubic-bezier(0.22, 1, 0.36, 1);
  }
  .sidebar.mobile-open {
    transform: translateX(0);
  }
}

/* ==========================================================================
   5. MAIN WORKSPACE, HEADER BAR & AIRY ONBOARDING STRIP
   ========================================================================== */
.main-workspace {
  flex: 1;
  min-width: 0;
  display: flex;
  flex-direction: column;
  background: #F5F7FB;
  padding: 28px 32px;
  gap: 24px;
  overflow-y: auto;
}

@media (max-width: 767px) {
  .main-workspace {
    padding: 20px 18px;
    gap: 20px;
  }
}

.top-header-bar {
  min-height: 48px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 20px;
}

.search-solve-form {
  flex: 1;
  min-width: 280px;
  max-width: 600px;
  display: flex;
  align-items: center;
  gap: 10px;
}

.search-input-wrap {
  flex: 1;
  height: 44px;
  background: #FFFFFF;
  border: 1px solid #E5EAF2;
  border-radius: 14px;
  padding: 0 16px;
  display: flex;
  align-items: center;
  gap: 10px;
  transition: border-color 0.2s ease;
}

.search-input-wrap:focus-within {
  border-color: #0066FF;
}

.header-right-cluster {
  display: flex;
  align-items: center;
  gap: 16px;
  flex-shrink: 0;
  flex-wrap: wrap;
}

.profile-chip-btn {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  background: transparent;
  border: 1px solid transparent;
  border-radius: 14px;
  padding: 4px 8px;
  cursor: pointer;
  transition: background-color 0.2s ease, border-color 0.2s ease;
}

.profile-chip-btn:hover {
  background: #FFFFFF;
  border-color: #E5EAF2;
}

.onboarding-strip {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 14px 24px;
}

/* ==========================================================================
   6. ZERO-WRAP, ULTRA-CLEAN 4-COLUMN KPI STRIP
   ========================================================================== */
.saas-card {
  background: #FFFFFF;
  border: 1px solid #EEF2F6;
  border-radius: 20px;
  box-shadow: 0 4px 20px rgba(15, 23, 42, 0.025);
}

.kpi-strip-card {
  background: #FFFFFF;
  border: 1px solid #EEF2F6;
  border-radius: 20px;
  padding: 22px 28px;
  box-shadow: 0 4px 20px rgba(15, 23, 42, 0.025);
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
}

.kpi-cell {
  display: flex;
  align-items: center;
  gap: 14px;
  min-width: 0;
  padding: 0 24px;
}

.kpi-cell:first-child {
  padding-left: 0;
}

.kpi-cell:last-child {
  padding-right: 0;
}

.kpi-cell + .kpi-cell {
  border-left: 1px solid #EEF2F6;
}

@media (max-width: 1160px) {
  .kpi-strip-card {
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 20px 0;
  }
  .kpi-cell:nth-child(odd) {
    padding-left: 0;
    padding-right: 24px;
  }
  .kpi-cell:nth-child(even) {
    padding-left: 24px;
    padding-right: 0;
    border-left: 1px solid #EEF2F6;
  }
  .kpi-cell:nth-child(3) {
    border-left: none;
  }
}

@media (max-width: 719px) {
  .kpi-strip-card {
    grid-template-columns: 1fr;
    gap: 18px;
    padding: 20px;
  }
  .kpi-cell,
  .kpi-cell:nth-child(odd),
  .kpi-cell:nth-child(even) {
    padding: 0;
    border-left: none;
  }
  .kpi-cell + .kpi-cell {
    padding-top: 16px;
    border-top: 1px solid #EEF2F6;
  }
}

.kpi-icon-circle {
  width: 44px;
  height: 44px;
  border-radius: 999px;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.kpi-content {
  min-width: 0;
  flex: 1;
}

.kpi-label {
  font-size: 13px;
  font-weight: 500;
  color: #6E7B91;
  white-space: nowrap;
  margin-bottom: 6px;
  line-height: 1.2;
}

.kpi-metric-row {
  display: flex;
  align-items: center;
  gap: 10px;
  flex-wrap: nowrap;
}

.kpi-primary-value {
  font-size: 26px;
  font-weight: 700;
  color: #141B29;
  line-height: 1.1;
  white-space: nowrap;
  letter-spacing: -0.02em;
}

.kpi-trend-pill {
  height: 24px;
  padding: 0 9px;
  border-radius: 999px;
  font-size: 11.5px;
  font-weight: 600;
  display: inline-flex;
  align-items: center;
  gap: 3px;
  white-space: nowrap;
  flex-shrink: 0;
  line-height: 1;
}

/* ==========================================================================
   7. MIDDLE ROW (1.65fr CHART / 1fr FEATURED COBALT CARD) & BOTTOM ROW
   ========================================================================== */
.overview-stack {
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.middle-row-grid {
  display: grid;
  grid-template-columns: 1.65fr 1fr;
  gap: 24px;
}

.bottom-row-grid {
  display: grid;
  grid-template-columns: 1fr 1.55fr;
  gap: 24px;
}

@media (max-width: 1100px) {
  .middle-row-grid,
  .bottom-row-grid {
    grid-template-columns: 1fr;
  }
}

/* Interactive 6-Column Bar Chart */
.chart-columns-area {
  height: 195px;
  display: grid;
  grid-template-columns: repeat(6, minmax(0, 1fr));
  gap: 18px;
  align-items: end;
  padding-top: 44px;
}

.chart-col-btn {
  height: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: flex-end;
  background: transparent;
  border: none;
  padding: 0;
  cursor: pointer;
}

.chart-col-bar {
  width: 100%;
  max-width: 44px;
  border-radius: 10px 10px 6px 6px;
  background: #E6EAF2;
  transform-origin: bottom;
  animation: barGrow 0.45s cubic-bezier(0.22, 1, 0.36, 1) forwards;
  transition: background-color 0.2s ease, height 0.32s cubic-bezier(0.22, 1, 0.36, 1);
}

.chart-col-btn:hover .chart-col-bar {
  background: #CBD5E1;
}

.chart-col-btn.active .chart-col-bar {
  background: #0066FF !important;
}

.chart-tooltip-pill {
  position: absolute;
  left: 50%;
  transform: translateX(-50%);
  background: #1E2430;
  color: #FFFFFF;
  border-radius: 10px;
  padding: 6px 11px;
  font-size: 11.5px;
  font-weight: 700;
  white-space: nowrap;
  pointer-events: none;
  z-index: 12;
  box-shadow: 0 6px 16px rgba(15, 23, 42, 0.14);
}

.chart-tooltip-pill::after {
  content: '';
  position: absolute;
  bottom: -5px;
  left: 50%;
  transform: translateX(-50%);
  border-width: 5px 5px 0 5px;
  border-style: solid;
  border-color: #1E2430 transparent transparent transparent;
}

/* Featured Solid Cobalt Blue Card (Zero Neon Glow) */
.featured-report-card {
  background: #0066FF;
  border-radius: 20px;
  padding: 28px;
  color: #FFFFFF;
  position: relative;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

/* Breathable Candidate Solutions Table */
.solutions-table {
  width: 100%;
  border-collapse: collapse;
}

.solutions-table th {
  padding: 0 10px 12px 10px;
  font-size: 11.5px;
  font-weight: 600;
  color: #8E9BAE;
  text-align: left;
  white-space: nowrap;
  border-bottom: 1px solid #EEF2F6;
}

.solutions-table th:first-child,
.solutions-table td:first-child {
  padding-left: 0;
}

.solutions-table th:last-child,
.solutions-table td:last-child {
  padding-right: 0;
  text-align: right;
}

.solutions-table td {
  padding: 14px 10px;
  font-size: 13px;
  vertical-align: middle;
  border-bottom: 1px solid #F1F5F9;
}

.solutions-table tbody tr:last-child td {
  border-bottom: none;
  padding-bottom: 4px;
}

/* ==========================================================================
   8. MODAL & MOBILE DRAWER BACKDROPS (NON-BLOCKING WHEN CLOSED)
   ========================================================================== */
.modal-backdrop {
  display: none;
  pointer-events: none;
  position: fixed;
  inset: 0;
  z-index: 60;
  background: rgba(15, 23, 42, 0.35);
  align-items: center;
  justify-content: center;
  padding: 20px;
}

.modal-backdrop.open {
  display: flex;
  pointer-events: auto;
}

.mobile-drawer-backdrop {
  display: none;
  pointer-events: none;
  position: fixed;
  inset: 0;
  z-index: 35;
  background: rgba(15, 23, 42, 0.3);
}

.mobile-drawer-backdrop.open {
  display: block;
  pointer-events: auto;
}

/* ==========================================================================
   9. SUBTLE STAGGERED ENTRANCE & BAR ANIMATIONS
   ========================================================================== */
@keyframes fadeInUp {
  0% {
    opacity: 0;
    transform: translateY(10px);
  }
  100% {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes barGrow {
  0% {
    transform: scaleY(0.18);
  }
  100% {
    transform: scaleY(1);
  }
}

.anim-up {
  animation: fadeInUp 0.4s cubic-bezier(0.22, 1, 0.36, 1) both;
}

.view-panel.is-active {
  animation: fadeInUp 0.3s cubic-bezier(0.22, 1, 0.36, 1) both;
}

/* Clean Scrollbar */
::-webkit-scrollbar {
  width: 6px;
  height: 6px;
}
::-webkit-scrollbar-track {
  background: transparent;
}
::-webkit-scrollbar-thumb {
  background: #CBD5E1;
  border-radius: 999px;
}

/* ==========================================================================
   10. PRINT / SAVE PDF STYLING
   ========================================================================== */
@media print {
  .no-print {
    display: none !important;
  }
  .viewport-backdrop {
    background: #FFFFFF !important;
    padding: 0 !important;
  }
  .app-shell {
    width: 100% !important;
    max-width: 100% !important;
    box-shadow: none !important;
    border-radius: 0 !important;
    background: #FFFFFF !important;
  }
  .main-workspace {
    padding: 0 !important;
    overflow: visible !important;
  }
  #view-report {
    display: block !important;
  }
  #printableReportSheet {
    border: none !important;
    box-shadow: none !important;
    padding: 0 !important;
  }
  .print-break-avoid {
    break-inside: avoid;
    page-break-inside: avoid;
  }
}