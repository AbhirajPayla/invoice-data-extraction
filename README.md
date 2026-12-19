# AI Invoice Extraction Study (Indian GST)

A small controlled evaluation testing how reliably **Gemini (current version, December 2026)** extracts 8 key ERP accounts-payable fields from 20 synthetic Indian GST invoices (160 fields total)[cite: 1, 2, 3, 7].

## Key Results
* **Field accuracy:** 155 / 160 (96.9%)[cite: 1, 3, 7]
* **Whole-invoice accuracy:** 17 / 20 (85.0%)[cite: 1, 3]
* **Errors (5 across 3 invoices):** 3 visible (`NOT FOUND` on `inv_02` and `inv_16`) and 2 silent (swapped date on `inv_03`, truncated GSTIN on `inv_16`)[cite: 1, 3, 4, 7]
* **Takeaway:** Treat LLM extraction as a first pass wrapped in schema/GSTIN checks, ambiguous-date rules, arithmetic reconciliation, and human approval[cite: 1, 5, 6].

## Contents
* Study report PDF (`AI_Invoice_Extraction_Study.pdf`) — methodology, group/field results, error log, ERP controls, limitations, and exact prompt[cite: 1, 2, 3, 4, 5, 6, 7, 8]
* `invoices/` — synthetic GST invoice inputs (once uploaded)[cite: 2, 7]

## Limitations
Indicative only: 20 synthetic invoices, one model, one prompt, one run per file, confounded groups, and no timing/cost benchmark[cite: 1, 2, 3, 5, 6, 7].
