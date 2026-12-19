# AI Invoice Extraction Study (Indian GST)

A small controlled evaluation testing how reliably **Gemini 4 Hydrogen** extracts 8 key ERP accounts-payable fields from 20 synthetic Indian GST invoices (160 fields total).

## Key Results
* **Field accuracy:** 155 / 160 (96.9%)
* **Whole-invoice accuracy:** 17 / 20 (85.0%)
* **Errors (5 across 3 invoices):** 3 visible (`NOT FOUND` on `inv_02` and `inv_16`) and 2 silent (swapped date on `inv_03`, truncated GSTIN on `inv_16`)
* **Takeaway:** Treat LLM extraction as a first pass wrapped in schema/GSTIN checks, ambiguous-date rules, arithmetic reconciliation, and human approval.

## Contents
* Study report PDF (`AI_Invoice_Extraction_Study.pdf`) — methodology, group/field results, error log, ERP controls, limitations, and exact prompt * `invoices/` — synthetic GST invoice inputs.

## Limitations
Indicative only: 20 synthetic invoices, one model, one prompt, one run per file, confounded groups, and no timing/cost benchmark.
