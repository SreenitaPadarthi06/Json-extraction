# Failure Analysis — EVAL-015: Quantity Type Error (Float Instead of Integer)

## Document Information
- **Document ID**: EVAL-015
- **Document Type**: Purchase Order
- **Source**: Synthetic PO (food service bulk order)

## Source Document Text

```
HAMPTON HOSPITALITY GROUP
Purchase Order

PO#: HHG-PO-2024-0567
Order Date: October 3, 2024
Requested Delivery: October 18, 2024

Vendor:
Continental Food Distributors
2300 Market Street
Philadelphia, PA 19103

Order Details:
------------------------------------------------------------------------
Product                          Qty        Unit       Price/Unit    Total
------------------------------------------------------------------------
Prime Ribeye Steak 12oz         100.0      pcs        $28.50     $2,850.00
Atlantic Salmon Fillet 8oz      150.0      pcs        $18.75     $2,812.50
Organic Mixed Greens 1kg         75.0      bags       $12.00       $900.00
Truffle Oil 250ml                24.0      bottles    $45.00     $1,080.00
------------------------------------------------------------------------
                                                  ORDER TOTAL: $7,642.50

Approved by: Sarah Chen, F&B Director
```

## Expected JSON Output (Ground Truth)

```json
{
  "buyer": "Hampton Hospitality Group",
  "supplier": "Continental Food Distributors",
  "po_number": "HHG-PO-2024-0567",
  "date": "2024-10-03",
  "delivery_date": "2024-10-18",
  "currency": "USD",
  "total": 7642.50,
  "items": [
    {"item_name": "Prime Ribeye Steak 12oz", "quantity": 100, "unit_price": 28.50},
    {"item_name": "Atlantic Salmon Fillet 8oz", "quantity": 150, "unit_price": 18.75},
    {"item_name": "Organic Mixed Greens 1kg", "quantity": 75, "unit_price": 12.00},
    {"item_name": "Truffle Oil 250ml", "quantity": 24, "unit_price": 45.00}
  ]
}
```

## Model's Actual Response (Fine-Tuned)

```json
{"buyer": "Hampton Hospitality Group", "supplier": "Continental Food Distributors", "po_number": "HHG-PO-2024-0567", "date": "2024-10-03", "delivery_date": "2024-10-18", "currency": "USD", "total": 7642.50, "items": [{"item_name": "Prime Ribeye Steak 12oz", "quantity": 100.0, "unit_price": 28.50}, {"item_name": "Atlantic Salmon Fillet 8oz", "quantity": 150.0, "unit_price": 18.75}, {"item_name": "Organic Mixed Greens 1kg", "quantity": 75.0, "unit_price": 12.00}, {"item_name": "Truffle Oil 250ml", "quantity": 24.0, "unit_price": 45.00}]}
```

## Failure Analysis

### What Went Wrong
All `quantity` values are floats (`100.0`, `150.0`, `75.0`, `24.0`) instead of integers (`100`, `150`, `75`, `24`). The schema specifies `quantity` must be `int`. While `100.0` and `100` represent the same mathematical value, they are **different JSON types**. A strict type-checking parser (e.g., JSON Schema validation with `"type": "integer"`) would reject these values. In many production pipelines, `quantity: 100.0` would cause a type error when inserted into a database column defined as `INTEGER`.

### Why It Likely Failed
1. **Source document format influence**: The document itself lists quantities as `100.0`, `150.0`, `75.0`, `24.0` (with decimal points). The model is performing extraction — copying values from the source — and faithfully reproduced the `.0` decimal suffix. This is technically "accurate extraction" but violates the schema's type constraint.
2. **Token-level ambiguity**: In the model's tokenizer, `100` and `100.0` share the token `100`. The `.0` is an additional token. When the model sees `100.0` in the input context, the `.0` token has high probability in the output because it was present in the preceding input. The model's extraction behaviour (copying from source) conflicts with the schema requirement (converting to int).
3. **Insufficient type-coercion examples in training**: While training examples use integer quantities, the source texts in training may not have had quantities written as `100.0` — the model never learned that `100.0` in the document should become `100` (no decimal) in the output.

### What Training Data Change Would Fix It
1. **Add 5 training examples where the source document contains decimal quantities (e.g., "100.0", "50.00") but the output uses integers** (`100`, `50`). This explicitly teaches the model to perform type coercion from float-formatted input to integer output.
2. **Include a variety of decimal representations**: `100.0`, `100.00`, `100.000` — all mapping to `100` in the output.
3. **Add a training example where some items have fractional quantities** (e.g., `2.5 kg`) that genuinely need float representation, while others in the same document have whole-number quantities — teaching the model to distinguish genuine floats from integer values with `.0` suffixes.
4. **Consider adding a post-processing step** that casts all `quantity` values to integers if they are whole numbers: `int(x) if x == int(x) else x`.
