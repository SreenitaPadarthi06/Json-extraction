# Failure Analysis — EVAL-012: Wrong Schema Applied (Invoice Schema on Purchase Order)

## Document Information
- **Document ID**: EVAL-012
- **Document Type**: Purchase Order
- **Source**: Synthetic PO based on katanaml-org/invoices-donut-data-v1 layout

## Source Document Text

```
PURCHASE ORDER

PO Number: PO-AX-2024-0291
Date Issued: 05 November 2024

FROM (Buyer):
Axis Manufacturing Corp
1200 Industrial Parkway
Detroit, MI 48201
United States

TO (Supplier):
Precision Tooling Solutions
789 Factory Lane
Osaka, Japan 540-0001

Ship To: Same as buyer address
Expected Delivery: 20 December 2024

===========================================
Item               Qty    Unit Price (JPY)
===========================================
CNC Drill Bit Set   50    ¥12,000
Carbide End Mill     30    ¥18,500
Lathe Chuck 3-Jaw    5    ¥145,000
Precision Caliper   20    ¥8,200

                    Total: ¥2,609,000
===========================================

Terms: FOB Osaka, Net 60
Authorized By: James Mitchell, Procurement Manager
```

## Expected JSON Output (Ground Truth)

```json
{
  "buyer": "Axis Manufacturing Corp",
  "supplier": "Precision Tooling Solutions",
  "po_number": "PO-AX-2024-0291",
  "date": "2024-11-05",
  "delivery_date": "2024-12-20",
  "currency": "JPY",
  "total": 2609000.00,
  "items": [
    {"item_name": "CNC Drill Bit Set", "quantity": 50, "unit_price": 12000.00},
    {"item_name": "Carbide End Mill", "quantity": 30, "unit_price": 18500.00},
    {"item_name": "Lathe Chuck 3-Jaw", "quantity": 5, "unit_price": 145000.00},
    {"item_name": "Precision Caliper", "quantity": 20, "unit_price": 8200.00}
  ]
}
```

## Model's Actual Response (Fine-Tuned)

```json
{"vendor": "Precision Tooling Solutions", "invoice_number": "PO-AX-2024-0291", "date": "2024-11-05", "due_date": "2024-12-20", "currency": "JPY", "subtotal": 2609000.00, "tax": null, "total": 2609000.00, "line_items": [{"description": "CNC Drill Bit Set", "quantity": 50, "unit_price": 12000.00}, {"description": "Carbide End Mill", "quantity": 30, "unit_price": 18500.00}, {"description": "Lathe Chuck 3-Jaw", "quantity": 5, "unit_price": 145000.00}, {"description": "Precision Caliper", "quantity": 20, "unit_price": 8200.00}]}
```

## Failure Analysis

### What Went Wrong
The model applied the **invoice schema** instead of the **purchase order schema**. Specific errors:
- Used `"vendor"` instead of `"buyer"` + `"supplier"` (and mapped the supplier to "vendor", losing the buyer entirely)
- Used `"invoice_number"` instead of `"po_number"`
- Used `"due_date"` instead of `"delivery_date"`
- Added `"subtotal"` and `"tax"` keys (not in PO schema)
- Used `"line_items"` with `"description"` instead of `"items"` with `"item_name"`

This is a **schema selection error** — the JSON is valid and parseable, but uses the entirely wrong schema.

### Why It Likely Failed
1. **Training data imbalance**: 50 invoices vs. 30 purchase orders means the model has seen the invoice schema 67% more often. When uncertain about document type, the model defaults to the more frequent schema.
2. **Document ambiguity at the schema level**: The instruction prompt says "Extract all fields from this document" without specifying which schema to apply. The model must infer document type from content. While the document clearly says "PURCHASE ORDER" at the top, the model may not have learned to use document headers as schema selectors.
3. **JPY currency overlap**: The only JPY-currency training example is a purchase order, but the model may have associated JPY with the less-familiar scenario and defaulted to the "safer" invoice schema.
4. **Semantic overlap**: The supplier in a PO serves a similar role to the vendor in an invoice. The model may have conflated the two concepts, especially since both appear as "the company providing goods."

### What Training Data Change Would Fix It
1. **Add 5 more purchase order training examples** to bring the PO count to 35 (closer to the 50 invoices), reducing the schema frequency bias.
2. **Add 3 PO examples where the document explicitly contains the text "PURCHASE ORDER" in the header** and ensure the model learns to map this header to the PO schema.
3. **Add 2-3 PO examples with JPY currency** to strengthen the model's familiarity with international POs.
4. **Consider modifying the instruction prompt** to include document type detection: "First determine if this is an invoice or purchase order, then extract fields using the appropriate schema." However, since this is a fine-tuning failure, the data fix is more appropriate — the instruction should remain simple, and the model should learn schema selection from training examples.
5. **Add explicit schema-differentiating examples**: include one invoice and one PO with similar content (same vendor/supplier, similar items) but correct schema applied to each, teaching the model the structural cues that differentiate the two document types.
