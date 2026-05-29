# Failure Analysis — EVAL-019: Truncated JSON Output (Incomplete Response)

## Document Information
- **Document ID**: EVAL-019
- **Document Type**: Invoice
- **Source**: DocVQA-variant (dense multi-page invoice format)

## Source Document Text

```
MARATHON ENGINEERING SERVICES PVT LTD
Registered Office: Plot 45, MIDC Industrial Area
Andheri East, Mumbai 400093, Maharashtra, India
GSTIN: 27AABCM1234F1Z5 | CIN: U74999MH2015PTC123456

                        PROFORMA INVOICE

Invoice No: MES/PI/2024-25/0892
Date: 18 December 2024
Due Date: 17 January 2025

Billed To:                              Shipped To:
Larsen & Toubro Limited                 L&T Construction Site
Powai Campus, Saki Vihar Road           NH-48, Km 234
Mumbai 400072                           Pune 411001

HSN Code    Description                              Qty    Rate (INR)    Amount (INR)
---------------------------------------------------------------------------------------
8430.10     Excavator Bucket Teeth (Set of 5)         12    ₹18,500.00    ₹2,22,000.00
8431.49     Hydraulic Cylinder Seal Kit                25    ₹4,200.00    ₹1,05,000.00
8483.40     Gear Box Assembly (Model GX-200)            3    ₹1,45,000.00  ₹4,35,000.00
7318.15     High-Tensile Bolts M24 (Pack of 100)       8    ₹6,800.00    ₹54,400.00
8413.50     Submersible Pump SP-500 (5HP)              4    ₹38,000.00   ₹1,52,000.00
4016.93     Rubber O-Ring Set (Industrial Grade)       50    ₹850.00      ₹42,500.00
7326.90     Steel Fabrication Brackets (Custom)        15    ₹12,500.00   ₹1,87,500.00

                                                    Subtotal:  ₹11,98,400.00
                                                    CGST (9%): ₹1,07,856.00
                                                    SGST (9%): ₹1,07,856.00
                                                    Total Tax: ₹2,15,712.00
                                                    ----------------------------------------
                                                    GRAND TOTAL: ₹14,14,112.00

Terms & Conditions:
1. Payment via NEFT/RTGS to Account No: 1234567890, IFSC: SBIN0001234
2. Delivery within 15 working days from order confirmation
3. Warranty: 12 months from date of installation
4. Subject to Mumbai jurisdiction

For Marathon Engineering Services Pvt Ltd

______________________
Authorized Signatory
```

## Expected JSON Output (Ground Truth)

```json
{
  "vendor": "Marathon Engineering Services Pvt Ltd",
  "invoice_number": "MES/PI/2024-25/0892",
  "date": "2024-12-18",
  "due_date": "2025-01-17",
  "currency": "INR",
  "subtotal": 1198400.00,
  "tax": 215712.00,
  "total": 1414112.00,
  "line_items": [
    {"description": "Excavator Bucket Teeth (Set of 5)", "quantity": 12, "unit_price": 18500.00},
    {"description": "Hydraulic Cylinder Seal Kit", "quantity": 25, "unit_price": 4200.00},
    {"description": "Gear Box Assembly (Model GX-200)", "quantity": 3, "unit_price": 145000.00},
    {"description": "Submersible Pump SP-500 (5HP)", "quantity": 4, "unit_price": 38000.00},
    {"description": "Rubber O-Ring Set (Industrial Grade)", "quantity": 50, "unit_price": 850.00},
    {"description": "Steel Fabrication Brackets (Custom)", "quantity": 15, "unit_price": 12500.00},
    {"description": "High-Tensile Bolts M24 (Pack of 100)", "quantity": 8, "unit_price": 6800.00}
  ]
}
```

## Model's Actual Response (Fine-Tuned)

```
{"vendor": "Marathon Engineering Services Pvt Ltd", "invoice_number": "MES/PI/2024-25/0892", "date": "2024-12-18", "due_date": "2025-01-17", "currency": "INR", "subtotal": 1198400.00, "tax": 215712.00, "total": 1414112.00, "line_items": [{"description": "Excavator Bucket Teeth (Set of 5)", "quantity": 12, "unit_price": 18500.00}, {"description": "Hydraulic Cylinder Seal Kit", "quantity": 25, "unit_price": 4200.00}, {"description": "Gear Box Assembly (Model GX-200)", "quantity": 3, "unit_price": 145000.00}, {"description": "High-Tensile Bolts M24 (Pack of 100)", "quantity": 8, "unit_price": 6800.00}, {"description": "Submersible Pump SP-500 (5HP)", "quantity": 4, "unit_price": 38000.
```

## Failure Analysis

### What Went Wrong
The model's response was **truncated** — it cuts off mid-number at `38000.` without completing the value, the remaining line items, or the closing brackets `}]}`. This produces invalid JSON that cannot be parsed. The response appears to have hit a **maximum token limit** during generation.

### Why It Likely Failed
1. **Document length exceeds training distribution**: This invoice has 7 line items with long descriptions, HSN codes, and Indian-format numbers (using commas as lakh separators: ₹11,98,400.00). The combined input + output tokens likely exceed the model's comfortable generation window. The input text alone is ~600 tokens, and the full correct output is ~400 tokens, totalling ~1000 tokens — near the boundary of many inference configurations.
2. **7 line items is well beyond training distribution**: The maximum number of line items in the training set is 5, with most examples having 1-3 items. A 7-item array pushes the model into extrapolation territory, where it generates items correctly but runs out of generation budget before completing the array.
3. **Indian number formatting complexity**: The lakh-system comma formatting (₹11,98,400.00 instead of ₹1,198,400.00) requires additional processing for each number. The model correctly converts to standard float format (1198400.00) but this conversion may slow its effective throughput, contributing to truncation.
4. **Max token setting too low**: The inference tab likely had `max_new_tokens` set to a value (e.g., 512) that was sufficient for most responses but not for this long document with many items.

### What Training Data Change Would Fix It
1. **Add 5 training examples with 6-8 line items** to extend the model's learned distribution for array lengths. Specifically, include dense invoices similar to this Indian engineering invoice format.
2. **Add 3 training examples with Indian-format numbers** (lakh/crore system) to familiarise the model with converting ₹11,98,400.00 to 1198400.00.
3. **Increase max_new_tokens at inference time** from 512 to 1024 or higher. This is an inference configuration fix, not a training data fix, but is essential for handling longer documents.
4. **Add 2 training examples with HSN/SAC codes** in the document text to ensure the model learns to ignore classification codes and focus on the extraction fields.
5. **Consider chunking long documents**: For production deployment, implement a pre-processing step that splits documents with >5 items into chunks, extracts each chunk, and merges results. This architectural change is more robust than hoping the model generates longer outputs.
