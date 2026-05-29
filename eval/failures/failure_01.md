# Failure Analysis — EVAL-003: Trailing Comma in JSON Array

## Document Information
- **Document ID**: EVAL-003
- **Document Type**: Invoice
- **Source**: CORD-v2 variant (receipt-style invoice with unusual item list formatting)

## Source Document Text

```
STELLAR ELECTRONICS PTE LTD
8 Temasek Boulevard #12-05
Suntec Tower Three, Singapore 038988
Tel: +65 6234 5678

TAX INVOICE

Invoice No: SE-INV-2024-1103
Date: 28/02/2024
Terms: Net 45
Due Date: 14/04/2024

Bill To:
National University Hospital
5 Lower Kent Ridge Road
Singapore 119074

Item                              Qty   Unit Price    Amount
================================================================
Patient Monitor PM-7000            3    SGD 4,500.00  SGD 13,500.00
Pulse Oximeter SpO2-200            8    SGD 850.00    SGD 6,800.00
Digital Thermometer DT-Pro        15    SGD 120.00    SGD 1,800.00
Blood Pressure Monitor BPM-X      5    SGD 1,250.00  SGD 6,250.00
Infusion Pump Controller          2    SGD 8,900.00  SGD 17,800.00

                                          Subtotal: SGD 46,150.00
                                          GST (9%): SGD 4,153.50
                                          TOTAL:    SGD 50,303.50

Payment: Bank Transfer to DBS Account 012-345678-9
```

## Expected JSON Output (Ground Truth)

```json
{
  "vendor": "Stellar Electronics Pte Ltd",
  "invoice_number": "SE-INV-2024-1103",
  "date": "2024-02-28",
  "due_date": "2024-04-14",
  "currency": "SGD",
  "subtotal": 46150.00,
  "tax": 4153.50,
  "total": 50303.50,
  "line_items": [
    {"description": "Patient Monitor PM-7000", "quantity": 3, "unit_price": 4500.00},
    {"description": "Pulse Oximeter SpO2-200", "quantity": 8, "unit_price": 850.00},
    {"description": "Digital Thermometer DT-Pro", "quantity": 15, "unit_price": 120.00},
    {"description": "Blood Pressure Monitor BPM-X", "quantity": 5, "unit_price": 1250.00},
    {"description": "Infusion Pump Controller", "quantity": 2, "unit_price": 8900.00}
  ]
}
```

## Model's Actual Response (Fine-Tuned)

```
{"vendor": "Stellar Electronics Pte Ltd", "invoice_number": "SE-INV-2024-1103", "date": "2024-02-28", "due_date": "2024-04-14", "currency": "SGD", "subtotal": 46150.00, "tax": 4153.50, "total": 50303.50, "line_items": [{"description": "Patient Monitor PM-7000", "quantity": 3, "unit_price": 4500.00}, {"description": "Pulse Oximeter SpO2-200", "quantity": 8, "unit_price": 850.00}, {"description": "Digital Thermometer DT-Pro", "quantity": 15, "unit_price": 120.00}, {"description": "Blood Pressure Monitor BPM-X", "quantity": 5, "unit_price": 1250.00}, {"description": "Infusion Pump Controller", "quantity": 2, "unit_price": 8900.00},]}
```

## Failure Analysis

### What Went Wrong
The model produced a **trailing comma** after the last element in the `line_items` array: `"unit_price": 8900.00},]`. This trailing comma makes the output invalid JSON — `json.loads()` raises `json.decoder.JSONDecodeError: Expecting value: line 1 column N`. The issue is specifically a **syntax error**, not a semantic error — all keys, values, and structure are correct.

### Why It Likely Failed
1. **5-item arrays are at the edge of training distribution**: Most training examples have 1-3 line items. Only 10 examples in the training set have 3+ items, and very few have exactly 5. The model's token-by-token generation becomes less reliable at the end of longer arrays because it has seen fewer examples of correctly closing long arrays.
2. **Autoregressive generation artifact**: The model generates each token conditioned on prior tokens. After generating the 5th item's closing `}`, the model must decide between `,` (more items coming) and `]` (array end). With a 5-item array, the pattern of "item, item, item, item, item" makes the `,` token more probable than `]` because the model has built up momentum of comma-separated items.
3. **SGD currency underrepresentation**: No training examples used SGD currency. While currency shouldn't affect JSON formatting, the overall unfamiliarity of the document style may have reduced the model's confidence in formatting decisions.

### What Training Data Change Would Fix It
1. **Add 5-8 more training examples with 5+ line items** to strengthen the model's ability to correctly terminate long arrays. Specifically, include examples with 5, 6, and 7 items.
2. **Add 2-3 training examples with SGD currency** to cover Singapore-style invoices.
3. **Include 3 examples where the line_items array has exactly 5 items** — the specific length where this failure occurred — to ensure the model learns the closing pattern for this array size.
4. **Consider adding a post-processing step** as a safety net: a simple regex or try/except that removes trailing commas before `]` or `}` can catch this class of error without any model changes.
