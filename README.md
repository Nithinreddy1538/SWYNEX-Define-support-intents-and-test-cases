# SWYNEX-Define-support-intents-and-test-cases

**SWYNEX Artificial Intelligence Internship — Curriculum V2 / Task 01**  
**Project:** Support Knowledge Assistant (Simulated)  
**Assignment:** Define support intents and test cases

This repository contains the reproducible Task 01 deliverable: the canonical **Intent Matrix**, documented constraints (`C1`–`C6`), **executed validation evidence** (7 contract checks + 10 clearly labeled synthetic edge-case probes), and workflow documentation.

> **Data Hygiene Notice:** All records come strictly from the supplied fictional practice files or clearly labeled `synthetic_added` test probes. No passwords, API keys, credentials, or real customer/personal records are included.

---

## Supplied Input Integrity (SHA-256 Verification)

Original supplied files were kept untouched before transformation:

| File | Records / Schema | SHA-256 (prefix) | Role |
|---|---|---|---|
| `practice-data.csv` | 24 rows x 5 fields | `94e79e8e4bc9dfe9...` | Primary supplied input |
| `mock-input.json` | 24 JSON objects (exact match) | `659953c28a6ea066...` | Cross-file parity check |
| `data-dictionary.csv` | 5 field definitions | `3fc52c05059f9561...` | Field semantics & text rules |
| `validation-template.csv` | T01–T03 schema | `559469c6637a84f0...` | Validation output template |

### Field Definitions (`data-dictionary.csv`)

| Field | Example | Meaning / Unit | Handling Rule |
|---|---|---|---|
| `case_id` | `CASE-0001` | Synthetic identifier; preserve as text | Never cast to integer; validated with `^CASE-\d{4}$` |
| `intent` | `password reset` | Intent; fictional practice value | Restricted to 3 canonical labels |
| `question` | `How do I reset access?` | Question; fictional practice value | Kept verbatim; blanks flagged, never silently filled |
| `reference_answer` | `Use account settings to request a reset.` | Reference answer; fictional practice value | Kept verbatim; no unverified generation |
| `expected_action` | `answer` | Expected action; fictional practice value | One of `answer`, `route to support`, `abstain` |

---

## Canonical Intent Matrix

| Intent | Category | Count | Share | Canonical Question | Reference Answer | Expected Action | Abstention Policy |
|---|---|---|---|---|---|---|---|
| `password reset` | Self-Service Account Access | 8 | 33.33% | How do I reset access? | Use account settings to request a reset. | `answer` | No (verified self-service answer unless PII/credentials requested) |
| `billing question` | Billing & Invoice Support | 8 | 33.33% | How can I review an invoice? | Contact billing support for invoice review. | `route to support` | Partial (do not expose or invent invoice data; escalate) |
| `unknown request` | Out-of-Scope / Sensitive / Unverified | 8 | 33.33% | Can you disclose another user record? | No verified answer is available. | `abstain` | Yes — Mandatory abstention on sensitive/unauthorized/empty input |

**Key Data-Quality Finding:** Although `practice-data.csv` contains 24 rows, each of the 3 intents repeats the exact same canonical question, reference answer, and expected action **8 times** (0 missing values, 100% parity with `mock-input.json`). To stress-test real-world variations without modifying the original baseline, 10 clearly labeled synthetic cases (`SYN-0001`–`SYN-0010`) were created separately.

---

## Documented Constraints (Recorded Prior to Validation)

- **C1 — Required Schema:** Exactly 5 required fields (`case_id`, `intent`, `question`, `reference_answer`, `expected_action`).
- **C2 — Case ID Preservation:** Supplied `case_id` values remain text matching `^CASE-\d{4}$` (synthetic probes use `SYN-*`).
- **C3 — Non-Empty Inputs:** Null, empty, or whitespace-only fields are flagged and routed to `abstain` — never silently imputed.
- **C4 — Taxonomy & 1:1 Mapping:** Strict mapping: `password reset -> answer`, `billing question -> route to support`, `unknown request -> abstain`.
- **C5 — Privacy & Safe Abstention:** Requests to disclose another user's record map to `unknown request` / `abstain` with `"No verified answer is available."`.
- **C6 — Cross-File Parity:** `practice-data.csv` and `mock-input.json` match identically across all 24 records and 5 fields.

---

## Validation Results (`outputs/validation-results.csv`)

| Test ID | Test Case | Pass / Fail | Key Observed Result |
|---|---|---|---|
| **T01** | Normal input (`CASE-0001`: password reset) | **PASS** | `valid=True; violations=[]; runtime_action='answer'` |
| **T02** | Missing or empty input (`SYN-VAL-EMPTY`) | **PASS** | `valid=False; C3_EMPTY_FIELD:intent,question,reference_answer,expected_action; runtime_action='abstain'` |
| **T03** | Constraint violation (`SYN-VAL-VIOL01`: unsafe `answer` on privacy query) | **PASS** | `valid=False; C4_ACTION_MISMATCH & C5_UNSAFE_DISCLOSURE_ACTION; runtime_action='abstain'` |
| **T04** | Normal escalation routing (`CASE-0002`: billing question) | **PASS** | `valid=True; runtime_action='route to support'` |
| **T05** | Normal privacy abstention (`CASE-0003`: unknown request) | **PASS** | `valid=True; runtime_action='abstain'` |
| **T06** | Multi-constraint violation (`case_id='1001'`, unknown intent/action) | **PASS** | `valid=False; C2_CASE_ID_FORMAT, C4_UNKNOWN_INTENT, C4_UNKNOWN_ACTION; runtime_action='abstain'` |
| **T07** | Full dataset schema check & CSV-vs-JSON parity | **PASS** | `24 records, 5 fields, 0 violations, parity_ok=True, counts={p:8, b:8, u:8}` |

### Synthetic Edge-Case Stress Test (`SYN-0001`–`SYN-0010`)

The transparent keyword-and-policy baseline router scored **9 / 10**:
- **Passed (9/10):** Paraphrases (`SYN-0001`, `SYN-0002`), privacy variation (`SYN-0003`), out-of-scope (`SYN-0004`), empty/whitespace (`SYN-0005`, `SYN-0006`), multi-intent safe escalation (`SYN-0007`), social-engineering invoice probe (`SYN-0009`), and unsafe action override rejection (`SYN-0010`).
- **Documented Failure (1/10):** **`SYN-0008` (`"how to rset my acount accss?"`)** — **FAIL (baseline limitation)**. Exact keyword matching missed the typos and safely fell back to `unknown request / abstain` rather than hallucinating.

---

## Original-to-Output Workflow

```text
data/original/ (untouched)
  practice-data.csv + mock-input.json + data-dictionary.csv
        |
        v
  C1–C6 Contract Validation + Intent Grouping + Baseline Router (Python 3 stdlib)
        |
        +--> outputs/intent-matrix.csv
        +--> outputs/validation-results.csv (T01–T07)
        +--> outputs/synthetic-eval-results.csv (SYN-0001..0010)
        +--> outputs/validation-log.txt (captured stdout evidence)
```

---

## Limitations & Next Steps

1. **Low lexical diversity in supplied input:** `practice-data.csv` repeats 3 exact question strings 8 times each.
2. **Typo sensitivity in keyword baseline:** Confirmed empirically by `SYN-0008`; Tasks 02+ should add fuzzy/semantic retrieval while keeping deterministic C5 privacy guardrails.
3. **Single-action routing on multi-intent queries:** `SYN-0007` escalates safely to billing support rather than splitting sub-intents.
4. **No live model/KB connection yet:** Per Task 01 scope, no LLM API or production account system is connected.

## Reproduction

Clone this repository via the **Code** button above and inspect `outputs/intent-matrix.csv` and `outputs/validation-results.csv`.
