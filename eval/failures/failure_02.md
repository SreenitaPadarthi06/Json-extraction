# Failure Analysis — EVAL-008: Hallucinated Tax Value

## Document Information
- **Document ID**: EVAL-008
- **Document Type**: Invoice
- **Source**: SROIE-variant (simplified receipt format)

## Source Document Text

```
GREENLEAF ORGANIC MARKET
42 Portobello Road
London W11 3DB
Tel: 020 7229 8000

RECEIPT / INVOICE

Ref: GLM-8834
Date: 17 Sep 2024

Customer: Walk-in

Qty   Description                  Price
---   -----------                  -----
2     Organic Avocados             £3.50
1     Sourdough Loaf               £4.20
3     Free Range Eggs (dozen)      £11.85
1     Raw Honey (500g)             £8.95
1     Almond Milk (1L)             £2.80

Total:                             £31.30

Payment: Contactless
Thank you for shopping with us!
```

## Expected JSON Output (Ground Truth)

```json
{
  "vendor": "Greenleaf Organic Market",
  "invoice_number": "GLM-8834",
  "date": "2024-09-17",
  "due_date": null,
  "currency": "GBP",
  "subtotal": 31.30,
  "tax": null,
  "total": 31.30,
  "line_items": [
    {"description": "Organic Avocados", "quantity": 2, "unit_price": 1.75},
    {"description": "Sourdough Loaf", "quantity": 1, "unit_price": 4.20},
    {"description": "Free Range Eggs (dozen)", "quantity": 3, "unit_price": 3.95},
    {"description": "Raw Honey (500g)", "quantity": 1, "unit_price": 8.95},
    {"description": "Almond Milk (1L)", "quantity": 1, "unit_price": 2.80}
  ]
}
```

## Model's Actual Response (Fine-Tuned)

```json
{"vendor": "Greenleaf Organic Market", "invoice_number": "GLM-8834", "date": "2024-09-17", "due_date": null, "currency": "GBP", "subtotal": 26.08, "tax": 5.22, "total": 31.30, "line_items": [{"description": "Organic Avocados", "quantity": 2, "unit_price": 1.75}, {"description": "Sourdough Loaf", "quantity": 1, "unit_price": 4.20}, {"description": "Free Range Eggs (dozen)", "quantity": 3, "unit_price": 3.95}, {"description": "Raw Honey (500g)", "quantity": 1, "unit_price": 8.95}, {"description": "Almond Milk (1L)", "quantity": 1, "unit_price": 2.80}]}
```

## Failure Analysis

### What Went Wrong
The model **hallucinated a tax value** of `5.22` and correspondingly adjusted `subtotal` to `26.08` (so that subtotal + tax = total = 31.30). The source document contains no mention of tax, VAT, or any tax-related line. The correct output should have `"tax": null` and `"subtotal": 31.30`.

This is a **value accuracy error** — the JSON is valid and all keys are present, so it technically passes parse validation, but the values are incorrect.

### Why It Likely Failed
1. **UK VAT expectation bias**: The model recognises GBP currency and a UK address. In training data, many UK invoices include 20% VAT. The model has learned a statistical association between GBP invoices and the presence of VAT, causing it to "expect" a tax value and generate one even when absent.
2. **Mathematical consistency over document fidelity**: The model appears to have reverse-engineered a plausible tax amount (5.22 ≈ 20% of 26.08) to make the numbers add up. This suggests the model prioritises mathematical consistency (subtotal + tax = total) over faithfully reporting `null` for absent fields.
3. **Insufficient "no tax" examples in GBP**: In the training set, only 2 GBP-currency examples exist, and both include tax. The model has never seen a GBP invoice where tax should be null, so it defaults to its learned prior.

### What Training Data Change Would Fix It
1. **Add 3-4 GBP-currency training examples where tax is null** — specifically UK receipts and small business invoices where VAT is not broken out. This directly addresses the model's learned bias that GBP = VAT present.
2. **Add 2-3 examples across currencies where the document explicitly shows a single total with no tax breakdown** — teaching the model that when the document only shows "Total" without a separate tax line, `tax` must be `null`.
3. **Add 1-2 examples where the document total equals subtotal** (tax is null, subtotal = total) to reinforce that subtotal = total is a valid state when there is no tax.
4. **Diversify the "tax: null" training examples** to span multiple currencies and invoice styles, so the model learns that null tax is a document-driven decision, not a currency-driven one.
