# Canadian CARs 702 & 705 Flight Duty Time Tracker (Excel Template) — Prevent Pilot Fatigue & Dispatch Violations

<img width="1929" height="1228" alt="Canadian CARs 702 and 705 Flight Duty Time Tracker Excel Workbook Overview" src="https://github.com/user-attachments/assets/25d05ab4-4c7e-4523-868a-1194b4f4d307" />

![License](https://img.shields.io/badge/license-Apache%202.0-blue)
![Platform](https://img.shields.io/badge/platform-Microsoft%20Excel-217346)
![Regulation](https://img.shields.io/badge/regulation-CARs%20702%2F705-red)

An automated **Canadian Aviation Regulations (CARs) Part 702 and Part 705 Flight and Duty Time Tracking Excel Workbook** designed for small and mid-sized commercial air operators. Built for flight dispatchers, crew schedulers, and Chief Pilots, this workbook helps track **rolling flight time limits (28-, 90-, and 365-day windows)**, validate **Flight Duty Period (FDP) maximums**, monitor **mandatory rest intervals**, pool mixed **Subpart 702 and 705 flight hours**, and catch potential **Transport Canada compliance violations** before flight release.

**Try the workflow:** [Open the interactive browser trial experience](https://hyvoid.github.io/flight-duty-tracker/) — Explore a representative single-assignment CARs 702/705 legality check in your browser. This interactive walkthrough demonstrates the pre-dispatch decision logic; it does not include multi-pilot history, persistent audit logs, or the full analysis capabilities of the Excel workbook.

**Use the Excel workbook:** [Get the Full Multi-Pilot CARs 702 & 705 Excel Workbook](https://www.theseusworkshop.com/l/dutytracker?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=cars-flight-duty-tracker) — Download the reusable local `.xlsx` workbook built for ongoing fleet tracking, cross-subpart hour pooling, and Transport Canada audit-ready record keeping.

<img width="1672" height="941" alt="Canadian CARs 702 and 705 Flight Duty Time Tracker Excel Template Dashboard for Pilot Scheduling and Transport Canada Compliance" src="https://github.com/user-attachments/assets/cc792931-2477-40d4-9bd7-e92418817c77" />

---

## Browser Demo vs. Full Excel Workbook at a Glance

This product is delivered as one reusable **Microsoft Excel workbook (`.xlsx`)** for operational fleet tracking, paired with a lightweight **GitHub Pages browser demo** so you can experience the core pre-dispatch check before downloading. The browser demo illustrates a simplified, single-assignment workflow and is not an online equivalent or replacement for the Excel workbook.

| Capability / Component | Browser Demo (Trial Experience) | Full Excel Workbook (`.xlsx`) |
|---|---|---|
| **Best For** | Exploring a representative CARs 702/705 legality check before buying | Running ongoing multi-pilot compliance tracking and pre-dispatch checks |
| **Privacy & Offline Use** | Runs in browser; resets when closed (no permanent storage) | Runs 100% locally in Microsoft Excel; operational data stays on your device |
| **Save & Reuse Operational Records** | — (single-session trial only) | Included — persistent, multi-year reusable fleet ledger |
| **Fleet / Pilot Capacity** | Single-pilot, single-assignment walkthrough | Designed for 3–30 active commercial pilots in one unified workbook |
| **Rolling 28 / 90 / 365-Day Windows** | Representative single-check preview | Automated sliding-window calculations across continuous historical logs |
| **CARs 702 & 705 Cross-Subpart Pooling** | — (demonstrates rule selection only) | Included — automatically pools Part 702 and Part 705 flight hours per pilot |
| **CARs Part 705 FDP Matrix (Report Time x Sectors)** | Representative lookup preview | Full embedded regulatory matrix linked directly to pilot assignment logs |
| **Pre-Dispatch Go / No-Go Alerts** | Basic status demonstration | Real-time Warning (near limit) and Violation (blocked) flags across the fleet |
| **Transport Canada Audit-Ready Logs** | — | Included — structured, filterable compliance history ready for review or export |
| **Access / Delivery** | Free browser walkthrough via GitHub Pages | One-time purchase `.xlsx` download via Theseus Workshop |

- **Explore the logic first:** [Launch the Interactive Workflow Demo](https://hyvoid.github.io/flight-duty-tracker/)
- **Deploy for fleet operations:** [Get the Full Multi-Pilot Excel Workbook](https://www.theseusworkshop.com/l/dutytracker?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=cars-flight-duty-tracker)

---

## What It Helps You Track

Rather than acting as a passive digital logbook, the full Excel workbook functions as a structured pre-dispatch compliance check for mixed CARs Part 702 and Part 705 operations. *(Note: Multi-pilot history, continuous rolling lookbacks, cross-subpart pooling, and audit-ready logs require the Excel workbook.)*

| Operational Pain Point | Compliance Metric Tracked | How the Excel Workbook Handles It |
|---|---|---|
| **Manual Rolling Window Math:** Counting back 28, 90, and 365 days across multiple pilots every morning. | **Rolling Cumulative Flight Time Limits** (`100h / 28d`, `300h / 90d`, `1,000h / 365d`) | Date-bounded formulas automatically slide the 28-, 90-, and 365-day lookback windows forward each day and show exact remaining legal hours. |
| **Complex FDP Table Lookups:** Cross-referencing pilot report times against scheduled sectors in PDF manuals under dispatch pressure. | **CARs Part 705 Flight Duty Period (FDP) Matrix** (Report Time x Sector Count) | Pre-encoded regulatory lookup tables determine the pilot's **Maximum Legal FDP** automatically once report time and sector count are entered. |
| **Siloed Multi-Subpart Flying:** Forgetting to combine Tuesday's Part 702 aerial work hours with Friday's Part 705 charter limits. | **Cross-Subpart (CARs 702 & 705) Hour Pooling** | A unified ledger tags each flight by subpart (702 or 705) while aggregating all flight and duty hours into one master compliance profile per pilot. |
| **Last-Minute Schedule Changes:** Adding extra legs mid-day without knowing whether the crew will breach duty caps. | **Pre-Dispatch Go / No-Go Legality Status** | Conditional formatting triggers **Warning (Near Limit)** and **Violation (Blocked)** flags before the flight release is signed. |
| **Rest & Time-Free-From-Duty Oversight:** Missing cumulative rest intervals during high-tempo seasonal peaks. | **Mandatory Rest & Time-Free-From-Duty Tracking** | Logs duty end and next report times together so dispatchers can verify rest intervals alongside cumulative duty exposure. |
| **Scrambled Audit Preparation:** Spending days reconciling broken spreadsheets ahead of a Transport Canada inspection. | **Transport Canada Audit-Ready Historical Logs** | Maintains a clean, filterable ledger exportable by pilot, aircraft registration, date range, or compliance status. |

---

## Quick Start Workflow

The full Excel workbook is structured around a repeatable pre-dispatch workflow:

1. **Configure Pilot & Operational Context:** Set up your active pilot roster and select the operating context (**CARs Part 702** aerial work or **CARs Part 705** airline/charter).
2. **Enter Planned Assignment Details:** Log the pilot's scheduled local **report time**, **planned flight hours**, **duty duration**, and **number of flight sectors** in the unified Flight & Duty Log.
3. **Review Automated Rolling Totals & FDP Limits:** The workbook automatically pulls that pilot's continuous 28-, 90-, and 365-day flight history across both Part 702 and Part 705, evaluates the **Part 705 FDP matrix** for circadian report time and sector count, and checks the projected total against regulatory limits.
4. **Act on Pre-Dispatch Go / No-Go Flags:** Check the compliance dashboard for clear, warning, or violation indicators before signing the Operational Flight Plan (OFP).
5. **Preserve Audit-Ready Records:** Retain each logged assignment in the longitudinal ledger for Chief Pilot oversight, SMS review, and Transport Canada Program Validation Inspections (PVIs).

> **Want to preview the decision logic before downloading?** You can try a simplified version of **Steps 2 and 3** for a single hypothetical assignment in the [**Browser Demo**](https://hyvoid.github.io/flight-duty-tracker/). Saving pilot histories, pooling multi-subpart hours, and managing a 3–30 pilot fleet require the **Full Excel Workbook**.

---

## The Business Logic & Methodology

Small and mid-sized Canadian air operators (typically 3–30 pilots) face a structural squeeze. **Transport Canada's flight and duty time regulations** carry strict accountability regardless of fleet size, yet enterprise crew management suites (such as Navblue, Jeppesen, or FL3XX enterprise modules) often carry steep annual fees and heavy IT overhead. Many smaller Air Operator Certificate (AOC) holders fall back on homemade spreadsheets—introducing silent formula drift and retroactive compliance risk.

Transport Canada regulates flight crew fatigue because fatigue is an operational safety hazard, not merely an administrative quota. Two schedules with identical total flight hours can create very different fatigue risk depending on circadian timing, sector workload, rest opportunity, and prior accumulation.

**Official Transport Canada references:**
- [Transport Canada: Flight and duty time regulations](https://tc.canada.ca/en/aviation/commercial-air-services/fatigue-management-aviation/flight-duty-time-regulations-prescriptive-vs-performance-based-options)
- [Transport Canada Advisory Circular AC 700-047](https://tc.canada.ca/en/aviation/reference-centre/advisory-circulars/advisory-circular-ac-no-700-047)
- [Canadian Aviation Regulations SOR/96-433](https://tc.canada.ca/en/corporate-services/acts-regulations/list-regulations/canadian-aviation-regulations-sor-96-433)

---

### The Industry Logic Behind CARs 702 & 705 Compliance (and 3 Costly Blind Spots)

> **Operational principle:** Legal crew dispatch depends on rolling historical exposure, circadian timing, and multi-subpart accumulation evaluated *before* release—never on calendar-month totals reconciled after the fact.

Most CARs duty-time exceedances happen during routine morning dispatch because manual spreadsheets hide three recurring blind spots:

#### Blind Spot 1 — The Calendar-Month Reset Illusion (Rolling Windows Misread as Months)
- **What happens in practice:** Under Transport Canada CARs, the **28-, 90-, and 365-consecutive-day flight time limits** slide forward every 24 hours—not at the start of a new calendar month.
- **Why the common approach fails:** Monthly tabs or mental month-end resets erase flights logged during the prior month that are still inside the active 28-day window.
- **Illustrative example:** A pilot has **92 hours** in their active 28-day window on June 15 (May 19 – June 15) and is scheduled for **10 hours** on June 16:

| Date | Active 28-Day Window | Net Calculation |
|---|---|---|
| June 15 | May 19 – June 15 | 92 h in window |
| June 16 | May 20 – June 16 | `92 - (hours flown May 19) + 10` |
| June 17 | May 21 – June 17 | Continues sliding forward |

  - If the pilot flew **4 hours** on May 19: `92 - 4 + 10 = 98 h` — **within the 100-hour limit**.
  - If the pilot flew **0 hours** on May 19: `92 - 0 + 10 = 102 h` — **exceeds the 100-hour limit**.
- **Consequence:** A monthly-reset mental model approves both assignments, unknowingly dispatching a non-compliant flight.
- **How this workbook addresses it:** Every logged row evaluates continuous date-bounded 28-, 90-, and 365-day lookbacks automatically across a single multi-year ledger rather than isolated monthly tabs.

#### Blind Spot 2 — The Two-File Subpart Silo (Unpooled CARs 702 & 705 Hours)
- **What happens in practice:** A commercial pilot flies an **aerial work or survey mission under CARs Part 702** on Monday and a **passenger charter under CARs Part 705** on Wednesday.
- **Why the common approach fails:** Operators often keep separate Excel trackers for each AOC subpart. Each file looks compliant on its own, while total pooled hours quietly cross regulatory caps.
- **Consequence:** Systematic undercounting of cumulative pilot fatigue exposure and audit discrepancies during Transport Canada inspections.
- **How this workbook addresses it:** Both Part 702 and Part 705 assignments are recorded in one unified schema, tagged by subpart for filtering while pooled automatically into each pilot's cumulative totals.

#### Blind Spot 3 — Post-Flight Discovery (Auditing After Release)
- **What happens in practice:** Duty hours are tallied when flight logs return or when monthly payroll is processed.
- **Why the common approach fails:** Traditional spreadsheet workflows check legality *after* the flight has already flown:

```text
Traditional Manual Workflow (Post-Flight Discovery)
Pilot assigned to flight
-> Manual check across separate 702 and 705 spreadsheets
-> Rolling 28-day / 90-day boundary or FDP table misread
-> Exceedance discovered retroactively during payroll or a Transport Canada PVI / Audit
```

- **Consequence:** Once an exceedance of Maximum FDP, rolling flight time, or mandatory rest occurs in flight, it cannot be undone—exposing the AOC holder to **Transport Canada administrative monetary penalties (AMPs)** and safety findings.
- **How this workbook addresses it:** Applies a **Shift-Left pre-dispatch gate**, testing `Historical Rolling Total + Planned Duty Input` before flight release:

```text
Workbook Pre-Dispatch Workflow (Interception Before Release)
Pilot considered for flight assignment
-> Planned duty & sector details entered once in the unified tracker
-> Rolling CARs 702/705 limits & Part 705 FDP matrix validated automatically
-> Non-compliant assignment flagged BEFORE flight release
```

---

### Why Understanding Rolling Limits Is Easy — But Applying Them Manually Breaks Down

Individually, the numbers (`100h / 28d`, `300h / 90d`, `1,000h / 365d`) sound simple. In live flight operations, they break down because **six variables interact simultaneously** across every crew member: for a 15-pilot fleet, every dispatch cycle requires **45 live rolling calculations** looking back up to 365 days, paired with time-of-day FDP adjustments and multi-subpart pooling.

| Interacting Factor | What Goes Wrong in a DIY Spreadsheet / Manual Process | How This Workbook Handles It |
|---|---|---|
| **Three Simultaneous Rolling Windows (28 / 90 / 365 Days)** | Monthly `SUM` ranges break at month-end; manual date counting across 15+ pilots invites off-by-one-day errors. | Dynamic date-bounded formulas continuously evaluate all three lookback horizons per pilot on every entry. |
| **Circadian Report Time (02:00–05:59 Window)** | A duty starting at 09:00 may allow up to 13 hours, while a 01:00 report drops near 11 hours; a 30-minute shift can change legal FDP by up to 2 hours and is easy to misread in a PDF table. | Embedded Part 705 FDP reference table automatically maps local report time to the correct circadian time band. |
| **Scheduled Sector Count** | Each additional takeoff and landing adds cognitive fatigue and steps down maximum permitted FDP; manual lookups often forget to adjust when legs are added. | Two-dimensional lookup combines report-time bands with sector count to recalculate legal FDP immediately. |
| **Mixed Part 702 & Part 705 Flying** | Maintaining separate files or tabs per subpart requires manual copy-pasting at week's end, leaving mid-week blind spots. | Single normalized ledger tags subpart (`702` / `705`) while pooling all hours into one master pilot profile. |
| **Mandatory Rest & Time Free From Duty** | Checking rest intervals and 36-hour / 7-day time-free-from-duty rules separately from flight hours leads to fragmented oversight. | Captures duty start, duty end, and rest intervals alongside rolling flight hours for unified pre-dispatch review. |
| **Last-Minute Charter Additions** | When a client adds two sectors mid-day, dispatchers under time pressure rarely re-run every rolling window and FDP matrix lookup by hand. | Entering the updated planned sectors immediately recalculates projected totals and triggers visual Warning/Violation flags. |

---

### Disconnected Manual Spreadsheets vs. This Workbook

**Illustrative Operational Profile:** A 12-pilot Canadian AOC operating mixed **CARs Part 702 (Aerial Work)** and **Part 705 (Airline/Charter)** flights from a central dispatch desk. In a typical disconnected spreadsheet setup, dispatchers spend substantial morning prep time cross-checking separate 702 and 705 files, manually counting rolling dates, and consulting PDF FDP tables—risking rolling exceedances being caught only after departure.

| Real-World Challenge | Disconnected Manual Spreadsheets | Unified CARs 702/705 Compliance Workbook |
|---|---|---|
| **Flight & Duty Record Architecture** | Split across separate 702 and 705 files or monthly tabs that break continuous rolling lookbacks. | Single unified Excel ledger maintaining continuous multi-year longitudinal pilot records. |
| **Morning Pre-Dispatch Legality Check** | Time-intensive manual date-counting and calculator checks across the daily roster. | Immediate automated pre-dispatch dashboard flags per pilot once assignment inputs are entered. |
| **Multi-Subpart (702/705) Hour Pooling** | Manual end-of-week reconciliation and copy-pasting between files. | Automatic real-time pooling across Part 702 and Part 705 records upon data entry. |
| **FDP Matrix & Sector Validation** | Manual lookup in PDF regulatory tables with risk of misreading circadian bands or sector columns. | Embedded dynamic FDP lookup linked directly to report time and scheduled sector count. |
| **Violation Detection Timing** | Often discovered post-flight during monthly tallies or audit preparation. | Flagged pre-dispatch while the assignment is still hypothetical, supporting earlier intervention. |
| **Operational Control & Responsibility** | Relies entirely on dispatcher memory and manual formula upkeep. | Automates routine regulatory math while leaving data accuracy, edge-case interpretation, and final dispatch authority with the operator. |

*The operational value is not that Microsoft Excel replaces a Chief Pilot's compliance judgment. The value is that routine **CARs 702/705 regulatory math** stops depending on human memory, manual calendar counting, and fragmented spreadsheets.*

---

## Who This Tool Is Built For & Supported Scenarios

### Target Aviation Roles & Use Cases

| Aviation Role | Operational Workflow & Scenario | Primary Compliance Benefit |
|---|---|---|
| **Flight Dispatchers** | Verifying pilot legality during morning flight releases or last-minute charter requests. | Immediate **Go / No-Go compliance flags** before signing the Operational Flight Plan. |
| **Crew Schedulers & Planners** | Building monthly rosters while keeping rolling 28-, 90-, and 365-day totals within limits. | Clear visibility into **remaining legal flight capacity** per pilot across the fleet. |
| **Chief Pilots & Directors of Flight Operations (DFOs)** | Overseeing crew workload, monitoring high-utilization pilots, and reviewing duty extensions. | Centralized dashboard combining **CARs 702 & 705 hour pooling** with warning alerts. |
| **Aviation SMS & Safety Managers** | Preparing historical crew duty records for Transport Canada Program Validation Inspections (PVIs) and SMS audits. | Standardized, filterable compliance records without manual end-of-month cleanup. |
| **Small-to-Midsize Canadian AOC Operators** | Regional, medevac, bush, aerial work, and charter operators (3–30 pilots) seeking a lightweight Excel alternative to enterprise crew software. | Replaces fragile DIY sheets with one deterministic **Microsoft Excel compliance workbook**. |

### Supported Scope & Important Limitations

This workbook is a **decision-support and analysis tool**. It does not replace the operator's legal responsibility to interpret and apply current CARs, the Company Operations Manual (COM), approved exemptions, or Fatigue Risk Management System (FRMS) procedures.

- **Scope: CARs Part 702 and Part 705 only** — Operators under **Part 703 (air taxi)** or **Part 704 (commuter)** operate under specific limits not encoded in this version.
- **Fleet scale ceiling (3–30 pilots)** — Designed for small-to-midsize fleets; beyond approximately 30 active pilots, calculation depth may degrade Microsoft Excel performance.
- **Data integrity dependency** — Outputs are only as accurate as the logged entries; late, missing, or erroneous duty records will produce inaccurate compliance flags without warning.
- **Not a legal opinion** — The workbook reflects the author's structured implementation of the regulations; Transport Canada's official guidance governs, and edge cases should be verified with your Transport Canada Principal Operations Inspector (POI) or legal counsel.
- **Regulatory amendment lag** — Future CARs amendments are not updated automatically; operators remain responsible for monitoring regulatory changes and updating parameters accordingly.
- **Edge cases requiring dispatcher judgment** — Augmented crew provisions, split-duty rules, and certain rest extensions depend on operational conditions that are not fully automated in this version.
- **Platform compatibility** — Built for **Microsoft Excel 2016 or later on Windows**. Behavior in Excel for Mac or Excel for the Web (Office 365 browser) may differ.

---

## Technical Details

<details>
<summary>Expand for workbook architecture, calculation methodology, and browser demo technical scope</summary>

### 1. Deterministic Pre-Dispatch Interception Architecture
The Excel workbook implements four structural principles natively inside Microsoft Excel's calculation engine (no external database or cloud subscription required):

1. **Single-Entry Relational Data Normalization:** Rather than splitting records by calendar month or by CARs subpart (which breaks longitudinal rolling windows), all operational inputs live in a single normalized transaction ledger (`Flight & Duty Log`). Each entry is indexed by `Pilot_ID`, `UTC/Local_Date`, `Subpart_Tag` (`702` / `705`), `Report_Time`, and `Sector_Count`.
2. **Sliding-Window Temporal Array Modeling:** Replaces static monthly ranges (`SUM(B2:B31)`) with dynamic date-bounded lookbacks (`[Current_Assignment_Date - N_Days, Current_Assignment_Date]`). Every row evaluates its own historical context across 28-, 90-, and 365-day horizons simultaneously, keeping historical audits and forward schedule checks mathematically consistent.
3. **Two-Dimensional Regulatory Matrix Encoding:** The **CARs Part 705 FDP Table** is stored in a dedicated reference matrix. Multi-criteria lookup formulas (`INDEX/MATCH` across circadian report-time brackets and sector counts) return the applicable maximum legal FDP automatically.
4. **Shift-Left Compliance Gatekeeping:** Evaluates `Projected_Accumulation = Historical_Rolling_Total + Planned_Duty_Input` at the pre-assignment stage, driving conditional formatting flags (Clear / Warning / Violation) prior to dispatch release.

### 2. Core Workflow Data Flow
1. User enters pilot ID, date, subpart (`702` / `705`), report time, planned flight/duty hours, and sector count.
2. Lookup engine filters prior rows for that `Pilot_ID` within the 28-, 90-, and 365-day sliding windows across both subparts.
3. Regulatory matrix evaluates report time and sector count against Part 705 FDP thresholds (and applicable Part 702 limits).
4. Compliance gate compares projected flight time, FDP, and rest intervals against configured limits and surfaces status flags on the dispatch dashboard.

### 3. Browser Demo vs. Excel Workbook Technical Boundary
- **GitHub Pages Browser Demo:** A static client-side HTML/JS walkthrough designed strictly to demonstrate single-assignment FDP and rolling-limit calculation logic in the browser. It stores no backend data, resets on page refresh, and omits multi-pilot relational logs, cross-subpart longitudinal pooling, and audit exports.
- **Full Excel Workbook (`.xlsx`):** Contains the complete normalized multi-pilot ledger, embedded regulatory matrices, rolling-window formulas, dashboard indicators, and filterable audit history for offline Windows Excel use.

</details>

---

## Questions, Feedback & Ongoing Product Updates

This product is maintained and improved through practical operational use and user feedback. If you use the workbook or browser demo, you can ask questions, suggest workflow improvements, report bugs, or follow updates through the links below:

- **Questions & workflow fit:** [Ask a question](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/questions)
- **Ideas & improvements:** [Suggest an improvement](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/ideas)
- **Report a bug or calculation issue:** [Open the product issue form](https://github.com/HyVoid/cars-702-705-flight-duty-time-tracker-excel/issues/new?template=bug-report.yml) *(include workbook version, affected workflow area, expected vs. actual result, and reproducible steps)*
- **Product updates & changelog:** [Follow product updates](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/product-updates)

_Privacy reminder: Share anonymized or sample flight duty logs only. Do not upload real pilot names, Transport Canada license numbers, employee IDs, AOC numbers, aircraft tail registrations, confidential Company Operations Manuals, or live crew rosters._

---

## About Theseus Workshop

**Practical industry frameworks, simplified into everyday Excel tools.**

Theseus Workshop turns established business and operational logic into practical, lightweight decision tools. Our focus is to make useful analysis accessible through familiar spreadsheets, with clear workflows and without unnecessary software complexity.

- **Get this tool:** [Canadian CARs 702 & 705 Flight Duty Time Tracker Product Page](https://www.theseusworkshop.com/l/dutytracker?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=cars-flight-duty-tracker)
- **Browse all toolkits:** [Theseus Workshop](https://theseusworkshop.com)

### Companion Tools

- **[eu-ppwr-compliance-tracker](https://github.com/HyVoid/eu-ppwr-compliance-tracker)** — Verifies supplier packaging declarations against EU PPWR regulatory thresholds and mass-balance tolerances to gate technical-file and DoC sign-off.
- **[shopify-etsy-vat-calculator](https://github.com/HyVoid/shopify-etsy-vat-calculator)** — Calculates and validates monthly multi-country VAT liabilities across Shopify and Etsy transaction records before filing.
- **[Reckon-IIF-Converter](https://github.com/HyVoid/Reckon-IIF-Converter)** — Converts CRM invoice exports into validated, import-ready accounting file formats to reduce bookkeeping migration errors.

---

## License

The documentation, README, and public browser demo source files in this repository are distributed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).

The downloadable **Full Multi-Pilot Excel Workbook (`.xlsx`)** distributed via [Theseus Workshop](https://www.theseusworkshop.com/l/dutytracker?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=cars-flight-duty-tracker) is a separate commercial deliverable governed by the license and usage terms provided at purchase.

---

## Stay Connected with Theseus Workshop

This workbook is part of a wider collection of practical tools for recurring business decisions. **Theseus Workshop** turns established business and industry logic into straightforward Excel tools that everyday operators can use—without unnecessary software complexity.

If you would like to hear about new tools, practical workflow ideas, and updates from our work, you are welcome to follow along *(completely optional)*:

1. **Browse all toolkits:** [Theseus Workshop](https://theseusworkshop.com)
2. **Read the Journal:** [learn the magic here](https://blog.theseusworkshop.com/)
3. **subscribe to our latest updates:** [let's see what's cool next](https://theseusworkshop.com/subscribe)

Thank you again for being part of **Theseus Workshop**. We hope this workbook makes your flight crew compliance and scheduling clearer, smoother, and more rewarding.
