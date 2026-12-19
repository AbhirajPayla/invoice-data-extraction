# AI Invoice Extraction Study (Indian GST)

A small controlled evaluation testing how reliably **Gemini 4 Hydrogen** extracts 8 key ERP accounts-payable fields from 20 synthetic Indian GST invoices (160 fields total).

## Key Results
* **Field accuracy:** 155 / 160 (96.9%)
* **Whole-invoice accuracy:** 17 / 20 (85.0%)
* **Errors (5 across 3 invoices):** 3 visible (`NOT FOUND` on `inv_02` and `inv_16`) and 2 silent (swapped date on `inv_03`, truncated GSTIN on `inv_16`)
* **Takeaway:** Use AI extraction only as a first pass, backed by GSTIN/format checks, date-ambiguity rules, math reconciliation, and human sign-off.

## Contents
* Study report PDF (`Abhiraj_Payla_GST_Invoice_Study.pdf`) — methodology, group/field results, error log, ERP controls, limitations, and exact prompt:

`Extract the following fields from this invoice and return them as a JSON object:
supplier_name, supplier_gstin, invoice_number, invoice_date (as written),
line_items (list of description, quantity, rate), tax_amount, total_amount,
payment_terms.
If a field is not present or unreadable, write "NOT FOUND". Do not guess.`

Synthetic Data: [MockDataFaker Sample Invoice Generator](https://mockdatafaker.com/sample/sample-invoice-data.html#cfg=eyJkb21haW4iOiJiMmIiLCJuIjo4MCwic2VlZCI6Imludm9pY2UtZGVtbyIsImFub21hbGllcyI6ZmFsc2UsInRyZW5kIjowLCJzZWFzb25hbGl0eSI6MSwibWVzc3kiOmZhbHNlfQ==)

## Limitations
Indicative only: 20 synthetic invoices, one model, one prompt, one run per file, confounded groups, and no timing/cost benchmark.
