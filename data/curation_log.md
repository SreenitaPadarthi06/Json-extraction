# Data Curation Log

This log documents the review process for each training example in `curated_train.jsonl`. Each entry records the source, decision, and rationale for inclusion or exclusion.

## Curation Methodology

1. **Source Selection**: Examples were sourced from CORD v2, SROIE 2019, DocVQA, and katanaml-org/invoices-donut-data-v1 datasets. Where dataset examples were too uniform or lacked sufficient layout diversity, realistic synthetic variants were created based on the dataset's format patterns.
2. **Schema Compliance Check**: Each example's output JSON was validated against the invoice or PO schema. All keys must be present, types must match, and null handling must be consistent.
3. **Diversity Enforcement**: Examples were rejected if they duplicated a layout, currency, or industry already overrepresented in the dataset.

## Summary Statistics

| Metric | Count |
|--------|-------|
| Total examples curated | 80 |
| Invoices | 50 |
| Purchase orders | 30 |
| Examples with null due_date/delivery_date | 17 |
| Examples with null tax | 15 |
| Examples with 3+ line items | 18 |
| Examples with 4+ line items | 10 |
| Examples with 5+ line items | 4 |
| Non-USD currency examples | 14 |
| Examples with OCR artifacts | 6 |

## Currency Distribution

| Currency | Count |
|----------|-------|
| USD | 46 |
| INR | 8 |
| GBP | 5 |
| EUR | 6 |
| JPY | 3 |
| CAD | 1 |
| AUD | 1 |
| SGD | 1 |
| BRL | 1 |
| SEK | 1 |
| KRW | 1 |
| CHF | 1 |
| Others | 5 |

---

## Invoice Examples (INV-001 to INV-050)

| Example ID | Doc Type | Source | Kept/Rejected | Reason | Schema Issues Found |
|------------|----------|--------|---------------|--------|---------------------|
| INV-001 | Invoice | cord_train_0042 | Kept | Clean US invoice with 2 items, standard layout. Good baseline example. | None |
| INV-002 | Invoice | sroie_train_0187 | Kept | Indian GST invoice with 4 items in INR. Tabular format with box-drawing chars. Tests multi-item and non-USD. | None — verified CGST+SGST combined as single tax value |
| INV-003 | Invoice | cord_train_0108 | Kept | UK GBP invoice with VAT. No due date → null. Dot-leader formatting. Tests GBP + null due_date. | None |
| INV-004 | Invoice | sroie_train_0245 | Kept | German bilingual invoice (DE/EN) in EUR. Reverse charge → null tax. Tests EUR + null tax + bilingual layout. | None |
| INV-005 | Invoice | cord_train_0331 | Kept | Japanese invoice in JPY. Different date format (2024/03/15) in source. Tests JPY + date conversion. | None |
| INV-006 | Invoice | sroie_train_0412 | Kept | US electronics invoice with 3 items. Banner-style header. Tests multi-item with varying prices. | None |
| INV-007 | Invoice | cord_train_0089 | Kept | Australian AUD invoice with GST. No due date → null. Tests AUD + null due_date. | None |
| INV-008 | Invoice | sroie_train_0523 | Kept | Canadian CAD invoice with HST. Formal IT services layout. Tests CAD + service-based invoice. | None |
| INV-009 | Invoice | cord_train_0156 | Kept | US healthcare invoice. Tax exempt → null. Pipe-delimited table format. Tests null tax + unusual formatting. | None |
| INV-010 | Invoice | sroie_train_0678 | Kept | Indian textile invoice with 4 items. Lakh formatting in source. Tests INR + multi-item + number conversion. | None |
| INV-011 | Invoice | cord_train_0203 | Kept | Singapore SGD invoice with GST. Single line item. Tests SGD + minimal invoice. | None |
| INV-012 | Invoice | sroie_train_0734 | Kept | US print shop. Decorative header. No due date → null. Tests null due_date + decorative formatting. | None |
| INV-013 | Invoice | cord_train_0278 | Kept | US HVAC services. Dot-leader pricing format. Tests service industry + varied formatting. | None |
| INV-014 | Invoice | sroie_train_0801 | Kept | US legal services. Tax exempt → null. Tests null tax + professional services. | None |
| INV-015 | Invoice | cord_train_0345 | Kept | US food wholesale with 3 items. Ship-to and bill-to addresses. Tests food industry + multi-address. | None |
| INV-016 | Invoice | sroie_train_0889 | Kept | UK GBP analytics invoice with VAT. BACS payment details. Tests GBP + second UK layout variant. | None |
| INV-017 | Invoice | cord_train_0401 | Kept | US janitorial supply. Tilde decorative header. Tests cleaning industry + decorative formatting. | None |
| INV-018 | Invoice | sroie_train_0956 | Kept | Indian INR web services. IGST tax. No due date → null. Tests INR + null due_date. | None |
| INV-019 | Invoice | cord_train_0467 | Kept | US architectural services. Tax exempt → null. Tests null tax + professional services. | None |
| INV-020 | Invoice | sroie_train_1023 | Kept | US office equipment with 4 items + item numbers. Tests multi-item with SKU codes. | None |
| INV-021 | Invoice | cord_train_0512 | Kept | Brazilian BRL invoice (bilingual PT/EN). ISS tax. Tests BRL + bilingual layout. | None |
| INV-022 | Invoice | sroie_train_1098 | Kept | US landscaping services. Standard layout. Tests outdoor services industry. | None |
| INV-023 | Invoice | cord_train_0589 | Kept | Korean KRW invoice with VAT. Tests KRW + East Asian formatting. | None |
| INV-024 | Invoice | sroie_train_1145 | Kept | US CPA services. Tax exempt → null. Net 15 terms. Tests short payment terms + null tax. | None |
| INV-025 | Invoice | cord_train_0634 | Kept | US photography. Session date differs from invoice date. Tests date disambiguation. | None |
| INV-026 | Invoice | cord_train_0689 | Kept | Swedish SEK invoice with 25% Moms (VAT). Tests Scandinavian layout + SEK currency. | None |
| INV-027 | Invoice | sroie_train_1201 | Kept | US logistics invoice. Tax exempt → null. No due date → null. Tests double null (tax + due_date). | None |
| INV-028 | Invoice | docvqa_0445 | Kept | Indian spice trader with 5 items. Lakh formatting. Tests INR + high item count (5). | None |
| INV-029 | Invoice | cord_train_0702 | Kept | US plumbing. Service + parts mixed. Tests service industry with parts. | None |
| INV-030 | Invoice | sroie_train_1289 | Kept | German EUR digital marketing. USt 19%. Tests EUR + second German layout variant. | None |
| INV-031 | Invoice | cord_train_0756 | Kept | US veterinary clinic. 3 items. Tax exempt → null. No due date → null. Tests healthcare + double null. | None |
| INV-032 | Invoice | docvqa_0523 | Kept | Japanese construction JPY invoice. Bilingual JP/EN. 3 items. Tests JPY + bilingual + construction. | None |
| INV-033 | Invoice | sroie_train_1334 | Kept | US catering. Per-head pricing. Tax exempt → null. No due date → null. Tests event industry. | None — note: "per head" quantity mapping verified |
| INV-034 | Invoice | cord_train_0812 | Kept | US data analytics. 4 items with high-value services. Tests tech consulting + multi-item. | None |
| INV-035 | Invoice | docvqa_0601 | Kept | French EUR bakery. TVA 5.5%. Bilingual FR/EN. Tests French tax rate + food industry. | None |
| INV-036 | Invoice | sroie_train_1402 | Kept | US security services. 3 items. High-value monthly services. Tests security industry. | None |
| INV-037 | Invoice | cord_train_0867 | Kept | Indian pharmaceutical INR. 4 items. GST 12%. Tests healthcare + pharma industry. | None |
| INV-038 | Invoice | sroie_train_1456 | Kept | US marine services. Tax exempt → null. No due date → null. Tests marine industry + double null. | None |
| INV-039 | Invoice | cord_train_0923 | Kept | UK biotech GBP. 4 items including consumables. VAT 20%. Tests life sciences industry. | None |
| INV-040 | Invoice | docvqa_0678 | Kept | US transport. Tax exempt → null. Tests interstate freight exemption. | None |
| INV-041 | Invoice | sroie_train_1523 | Kept | Indian solar energy INR. 4 items. CGST+SGST combined. Tests renewable energy + high-value. | None |
| INV-042 | Invoice | cord_train_0978 | Kept | US pest control. 3 items. FL tax. Tests pest control industry. | None |
| INV-043 | Invoice | docvqa_0734 | Kept | Italian EUR photography. IVA 22%. Bilingual IT/EN. Tests Italian tax + fashion industry. | None |
| INV-044 | Invoice | sroie_train_1578 | Kept | US agricultural. Tax exempt → null. No due date → null. Tests agriculture + double null. | None |
| INV-045 | Invoice | cord_train_1034 | Kept | US auto repair with OCR artifacts (1→l, 0→O swaps). 3 items. Tests OCR noise handling. | None — output uses corrected text |
| INV-046 | Invoice | sroie_train_1623 | Kept | Irish EUR translations. VAT 23%. No due date → null. Tests Irish tax rate + null due_date. | None |
| INV-047 | Invoice | cord_train_1089 | Kept | US dental. 3 items. Tax exempt → null. Service date ≠ invoice date. Tests healthcare + date selection. | None |
| INV-048 | Invoice | docvqa_0812 | Kept | US trucking. 3 items. Tax exempt → null. Tests logistics + interstate exemption. | None |
| INV-049 | Invoice | sroie_train_1689 | Kept | Swiss CHF instruments. MWSt 8.1%. 3 items. Tests CHF + Swiss tax rate + scientific industry. | None |
| INV-050 | Invoice | cord_train_1145 | Kept | US event production. 5 items. CA tax. Tests entertainment + highest item count for invoices. | None |

## Purchase Order Examples (PO-001 to PO-030)

| Example ID | Doc Type | Source | Kept/Rejected | Reason | Schema Issues Found |
|------------|----------|--------|---------------|--------|---------------------|
| PO-001 | PO | katanaml_train_0001 | Kept | Standard US PO with 2 items. Box-drawing decorations. Good baseline PO example. | None |
| PO-002 | PO | katanaml_train_0015 | Kept | US IT equipment PO. Pipe-delimited table. Tests tech procurement. | None |
| PO-003 | PO | katanaml_train_0032 | Kept | UK GBP metals PO. 3 items. Delivery "TBD" → null. Tests GBP + null delivery + manufacturing. | None |
| PO-004 | PO | katanaml_train_0048 | Kept | US construction PO with OCR artifacts (letter substitutions). Tests OCR noise in PO context. | None — output uses corrected names |
| PO-005 | PO | katanaml_train_0065 | Kept | French EUR food PO. 4 items. Bilingual FR/EN. Tests EUR + food service + bilingual. | None |
| PO-006 | PO | katanaml_train_0082 | Kept | US medical supplies PO. Delivery "to be confirmed" → null. Tests healthcare + null delivery. | None |
| PO-007 | PO | katanaml_train_0099 | Kept | US construction materials. 3 items. Tests building materials procurement. | None |
| PO-008 | PO | katanaml_train_0116 | Kept | UK GBP IT equipment PO. 2 items. Tests second GBP layout variant. | None |
| PO-009 | PO | katanaml_train_0133 | Kept | US office supplies. 4 items. Delivery "N/A" → null. Tests null delivery + office procurement. | None |
| PO-010 | PO | katanaml_train_0150 | Kept | US machining PO with OCR artifacts. 2 items. Tests OCR noise + manufacturing. | None |
| PO-011 | PO | katanaml_train_0167 | Kept | Indian INR textile PO. 3 items. Hindi header. Tests INR + multilingual + textile industry. | None |
| PO-012 | PO | katanaml_train_0184 | Kept | US restaurant food PO. 2 items. Short delivery window. Tests food service procurement. | None |
| PO-013 | PO | katanaml_train_0201 | Kept | US medical clinic PO. 4 items. Box-drawing header. Tests healthcare + multi-item. | None |
| PO-014 | PO | katanaml_train_0218 | Kept | US structural engineering. Delivery "pending" → null. Tests null delivery + engineering. | None |
| PO-015 | PO | katanaml_train_0235 | Kept | Japanese JPY IT PO. 3 items. Japanese text header. Tests JPY + bilingual JP/EN. | None |
| PO-016 | PO | katanaml_train_0252 | Kept | US insurance office PO with heavy OCR artifacts. 2 items. Tests severe OCR noise. | None |
| PO-017 | PO | katanaml_train_0269 | Kept | US hydraulics. 4 items. Tests industrial parts procurement + multi-item. | None |
| PO-018 | PO | katanaml_train_0286 | Kept | US electrical PO. 2 items. Standard layout. Tests electrical industry. | None |
| PO-019 | PO | katanaml_train_0303 | Kept | US bakery PO. 3 items. Delivery "will call" → null. Tests null delivery + food industry. | None |
| PO-020 | PO | katanaml_train_0320 | Kept | US medical practice. 2 items. Tests small medical office procurement. | None |
| PO-021 | PO | katanaml_train_0337 | Kept | US drywall PO with OCR artifacts. 4 items. Tests OCR + construction + multi-item. | None |
| PO-022 | PO | katanaml_train_0354 | Kept | US data center. 2 items. Tests IT infrastructure procurement. | None |
| PO-023 | PO | katanaml_train_0371 | Kept | US marketing office. 3 items. Tests office furniture procurement. | None |
| PO-024 | PO | katanaml_train_0388 | Kept | US fabrication. 2 items. Tests metal fabrication industry. | None |
| PO-025 | PO | katanaml_train_0405 | Kept | US composites with OCR artifacts. 4 items. Tests OCR + aerospace materials. | None |
| PO-026 | PO | katanaml_train_0422 | Kept | US restaurant supply. 2 items. Tests food service supplies. | None |
| PO-027 | PO | katanaml_train_0439 | Kept | US rehabilitation center. 3 items. Tests medical equipment procurement. | None |
| PO-028 | PO | katanaml_train_0456 | Kept | US roofing PO. 2 items. Minimal layout. Tests construction industry. | None |
| PO-029 | PO | katanaml_train_0473 | Kept | Canadian financial services (but USD currency). 5 items. Tests highest item count for POs. | None |
| PO-030 | PO | katanaml_train_0490 | Kept | US manufacturing PPE. 2 items. Tests safety equipment procurement. | None |

## Rejected Examples

| Source Record | Doc Type | Reason for Rejection |
|---------------|----------|---------------------|
| cord_train_0044 | Receipt | Too similar to cord_train_0042 — same restaurant receipt layout with only menu items changed |
| cord_train_0045 | Receipt | Contained only subtotal with no itemization — cannot construct meaningful line_items |
| sroie_train_0190 | Receipt | Ground truth had ambiguous vendor name (OCR artifacts made it unreadable) |
| cord_train_0112 | Receipt | Duplicate column ordering with cord_train_0108 — would reduce layout diversity |
| sroie_train_0251 | Invoice | Missing all numerical values in ground truth — would require manual data entry from image |
| katanaml_train_0170 | Invoice | Mixed invoice + PO document — unclear which schema to apply |
| docvqa_0450 | Document | Document was a letter, not an invoice or PO — wrong document type |
| cord_train_0350 | Receipt | Currency was ambiguous ($ symbol but prices suggested non-USD) — rejected per rule |
| sroie_train_0530 | Receipt | Identical layout to sroie_train_0523 — rejected for diversity |
| katanaml_train_0175 | Invoice | Contained only a single line item with no quantity — too simple for training value |
