# Expense Claim Autopilot — Patram 1.5 (Track 1: Paperwork on Autopilot)

An automated, **no-formula** Travel & Expense Reimbursement Audit workflow built in the **BharatGen Playground** using **Patram 1.5**. It parses, extracts, validates, and routes multi-page Indian office travel packets (**Form TRV-01**, **GST Hotel Tax Invoice**, and **Event/Cab Receipt**) across English and Hindi/Devanagari bills.

---

## Problem Statement

Reimbursing an employee's business trip in most Indian offices still requires an accounts clerk to manually cross-check three structurally different documents inside a single PDF:
1. Internal Travel Authorization & Expense Claim Form (**Form TRV-01**)
2. GST **Hotel Tax Invoice**
3. Secondary **Event, Conference, or Cab Receipt**

Unlike uniform PO/GRN procurement matching, travel packets are messy: GST slabs vary, receipts arrive faded/skewed/blurred, regional bills appear in **Hindi/Devanagari** (including Devanagari numerals `०–९` and written Hindi month names), manager signatures are occasionally omitted, and unrelated bills (such as domestic electricity bills) get uploaded by mistake.

---

## Workflow Architecture

Pipeline:
`Doc2Markup (Parse)` -> `All Fields (Extract)` -> `Check Fields (14 Built-in Rules)` -> `Review (Human Gate)`

| Stage | Block Name | Purpose |
| :--- | :--- | :--- |
| **1. Parse** | `Doc2Markup` | Converts multi-page PDFs (including image-only scans and Devanagari Hindi bills) into structured Markdown. |
| **2. Extract** | `All Fields` | Extracts one unified set of cross-document fields across all pages (`employee_name`, `company_name`, `manager_approved`, `docs_present`, `guest_name`, `check_in_date`, `check_out_date`, `base_amount_inr`, `gst_amount_inr`, `grand_total_inr`, `attendee_name`, `receipt_date`, `total_paid_inr`, `approved_budget_cap`). |
| **3. Validate** | `Check Fields` | Runs **14 deterministic, no-formula built-in checks** (`was read`, `contains`, `equals`, `is the same name as`, `is between`, `is at most`). |
| **4. Route** | `Review` | Escalates missing, redacted, or unreadable fields to a human accounts reviewer instead of guessing or auto-rejecting. |

---

## Repository Structure

- `01_workflow/`
  - `Expense_Claim_Autopilot_Workflow.json` — Exported BharatGen Playground workflow
- `02_test_cases/`
  - `TC01/` to `TC29/` — Each folder contains the packet PDF plus `TCxx-Result.json`, `TCxx-result.csv`, and `TCxx-result.xlsx`
- `03_results_table/`
  - `travel_expense_audit_final_results_tc01_tc29_6col.xlsx`
  - `travel_expense_audit_final_results_tc01_tc29_6col.md`
  - `travel_expense_audit_final_results_tc01_tc29_6col.csv`
- `04_writeup/`
  - `Expense_Claim_Autopilot_Writeup.pdf` — 2-page Track 1 submission write-up
- `05_demo_video/`
  - `Expense_Claim_Autopilot_Demo.mp4` (or `DEMO_LINK.txt` if hosted on YouTube/Drive)
- `README.md`

---

## Evaluation Summary (`TC01`–`TC29`)

All **29 synthetic test packets** were evaluated with expected outcomes defined before running. Full per-case logs live in `03_results_table/travel_expense_audit_final_results_tc01_tc29_6col.xlsx` (and `.md` / `.csv`).

- **Overall Accuracy:** **19 / 29 Passed (65.5%)** | **10 / 29 Failed (34.5%)**
- **Hindi & Devanagari Suite (`TC24`–`TC29`):** **6 / 6 Passed (100.0%)**
  - Bilingual Hindi/English packets (`TC24`), full Devanagari packets (`TC25`), Hindi guest-name mismatches (`TC26`), unreadable Hindi receipt totals (`TC27`), Devanagari numerals `०–९` (`TC28`), and written Hindi month dates (`TC29`).
- **Clean & Fuzzy-Match Baselines (`TC01`–`TC05`, `TC20`):** **6 / 6** auto-approved.
- **Policy & Missing/Wrong Document Rejections (`TC08`, `TC14`–`TC16`):** **4 / 4** caught and rejected.
- **Missing / Heavily Blurred Escalations (`TC09`, `TC11`, `TC22`, `TC27`):** **4 / 4** routed safely to **Human Review**.

### Key Limitations & Honest Failures
1. **4-page limit on image-only PDFs (`TC19`, `TC23`):** Only 2 of 29 runs hit a block-level error—both in `All Fields` (`extract`) with: *"A question can include up to 4 pages. Each page uses a lot of the model's memory."* Stripping blank pages prior to extraction prevents both failures.
2. **Degraded scans read through instead of escalating (`TC12`, `TC13`, `TC18`):** Rubber stamps, faded/skewed receipts, and combined blur+skew were still read by Patram and auto-approved rather than flagged for `Human Review`.
3. **Page-order sensitivity & rule gaps (`TC06`, `TC07`, `TC10`, `TC17`, `TC21`):** Reversed page order (`TC17`) broke extraction for `company_name` and `employee_name`. Removing custom arithmetic formulas also allowed over-budget claims (`TC06`) and certain date/receipt mismatches (`TC07`, `TC10`, `TC21`) to pass as `Approve`.

---

## How to Reproduce

1. Open the **BharatGen Playground**.
2. Import `01_workflow/Expense_Claim_Autopilot_Workflow.json`.
3. Upload any packet PDF from `02_test_cases/TCxx/`.
4. Run the workflow and compare the output badge (`Approve`, `Reject`, or `Human Review`) and rule trace against `03_results_table/travel_expense_audit_final_results_tc01_tc29_6col.md`.

---

## Demo Walkthrough

- **0:00–0:30:** Problem overview & 3-document packet structure (`TC01`).
- **0:30–1:15:** Workflow blocks walkthrough (`Doc2Markup` → `All Fields` → `Check Fields` → `Review`).
- **1:15–2:15:** Three runs: `TC01` (**Approve**), `TC15` electricity bill (**Reject**), and `TC11` blurred hotel total (**Human Review**).
- **2:15–2:45:** Results table summary (`19/29` passed, `6/6` Hindi/Devanagari) and honest limitations.

---

## Next Steps

- **Tighten the Rule Gate:** Add explicit built-in checks for `receipt_date`, `attendee_name`, and single-invoice budget caps, plus lightweight deterministic `base + GST = grand_total` reconciliation outside the LLM.
- **Pre-Processing Hygiene:** Auto-strip blank pages and detect skew/blur before `All Fields` to avoid 4-page memory errors (`TC19`, `TC23`) and reversed-page misses (`TC17`).
- **Production Extensions:** Add batch-level duplicate invoice detection (GSTIN + invoice number), additional Indian regional scripts, multi-currency trips, and CSV/JSON export to Tally, Zoho Books, or SAP.