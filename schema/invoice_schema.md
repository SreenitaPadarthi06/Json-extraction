# Invoice JSON Schema

This document defines the canonical JSON schema for invoice extraction. Every training example with `document_type: invoice` **must** conform to this schema exactly. No additional keys may be added; no required keys may be omitted.

## Schema Definition

```json
{
  "vendor": "<string>",
  "invoice_number": "<string>",
  "date": "<string: YYYY-MM-DD>",
  "due_date": "<string: YYYY-MM-DD | null>",
  "currency": "<string: 3-letter ISO 4217>",
  "subtotal": "<float>",
  "tax": "<float | null>",
  "total": "<float>",
  "line_items": [
    {
      "description": "<string>",
      "quantity": "<int>",
      "unit_price": "<float>"
    }
  ]
}
```

## Key Specifications

| Key | Type | Format | Required | Absent-Field Rule | Description |
|-----|------|--------|----------|-------------------|-------------|
| `vendor` | string | Free text | Yes | Never absent — use `"Unknown"` if illegible | The name of the company or individual issuing the invoice. Extract exactly as printed on the document, preserving capitalisation. |
| `invoice_number` | string | Free text | Yes | Use `"N/A"` if no invoice number is visible | The unique identifier assigned to this invoice by the vendor. May contain letters, numbers, hyphens, or slashes (e.g., `"INV-2024-0381"`, `"#4472"`). |
| `date` | string | `YYYY-MM-DD` | Yes | Never absent — every invoice has a date | The date the invoice was issued. Must be converted to ISO 8601 format regardless of how it appears on the document (e.g., `"March 15, 2024"` → `"2024-03-15"`). |
| `due_date` | string or null | `YYYY-MM-DD` or `null` | Yes (key must be present) | Set to `null` if no due date is stated | The payment due date. If the document does not specify a due date, the value must be `null` — not an empty string, not omitted. |
| `currency` | string | ISO 4217 (3 letters) | Yes | Default to `"USD"` only if currency symbols/context clearly indicate US dollars; otherwise use `"USD"` as fallback for ambiguous cases | The three-letter ISO 4217 currency code. Infer from currency symbols: `$` → `"USD"` (unless context suggests otherwise), `£` → `"GBP"`, `€` → `"EUR"`, `₹` → `"INR"`, `¥` → `"JPY"`. |
| `subtotal` | float | Decimal number | Yes | If only total is given and no tax line exists, set `subtotal` equal to `total` | The pre-tax sum of all line items. Must be a JSON number (float), not a string. Do not include currency symbols. Commas in source (e.g., `"1,250.00"`) must be removed → `1250.00`. |
| `tax` | float or null | Decimal number or `null` | Yes (key must be present) | Set to `null` if no tax/VAT/GST line is present | The tax amount. If the document lists no tax, VAT, GST, or service charge, the value must be `null`. Do not hallucinate a tax amount. |
| `total` | float | Decimal number | Yes | Never absent — every invoice has a total | The final amount due. Must be a JSON number (float). This should match the document's stated total, not a recalculation of subtotal + tax. |
| `line_items` | array of objects | See sub-schema | Yes | Use an empty array `[]` if no individual items are listed (only a lump sum) | An ordered list of goods or services on the invoice. Each element is an object with exactly three keys (see below). |

### Line Item Sub-Schema

| Key | Type | Format | Description |
|-----|------|--------|-------------|
| `description` | string | Free text | The name or description of the product/service. Extract verbatim from the document. |
| `quantity` | int | Integer | The number of units. Must be a JSON integer, not a string or float. If not explicitly stated, default to `1`. |
| `unit_price` | float | Decimal number | The price per single unit. Must be a JSON float. If the document only shows a line total and quantity, compute `unit_price = line_total / quantity`. |

## Consistency Rules

1. **All keys must always be present** in every output, even when values are `null`. Never omit a key.
2. **Null handling**: Only `due_date` and `tax` may be `null`. All other fields must have a non-null value.
3. **Numeric types**: `subtotal`, `tax`, `total`, and `unit_price` are always floats (e.g., `100.00`, not `100` or `"100.00"`). `quantity` is always an integer.
4. **Date format**: All dates must be `YYYY-MM-DD`. No other date format is acceptable in the output.
5. **No extra keys**: The output must contain exactly the keys defined above — no `payment_method`, `address`, `notes`, or other fields.
6. **No prose**: The output must be raw JSON only — no markdown code fences, no explanation text, no preamble.
7. **Key ordering**: While JSON does not enforce key order, training examples should consistently use the order shown in the schema definition for consistency.

## Example Output

```json
{
  "vendor": "Tata Steel Ltd.",
  "invoice_number": "INV-2024-03815",
  "date": "2024-03-15",
  "due_date": "2024-04-14",
  "currency": "INR",
  "subtotal": 142500.00,
  "tax": 25650.00,
  "total": 168150.00,
  "line_items": [
    {
      "description": "Hot Rolled Steel Coil 3mm",
      "quantity": 50,
      "unit_price": 2500.00
    },
    {
      "description": "Cold Rolled Sheet 1.5mm",
      "quantity": 25,
      "unit_price": 700.00
    }
  ]
}
```

## Example with Absent Fields

```json
{
  "vendor": "QuickPrint Services",
  "invoice_number": "N/A",
  "date": "2024-11-02",
  "due_date": null,
  "currency": "USD",
  "subtotal": 45.00,
  "tax": null,
  "total": 45.00,
  "line_items": [
    {
      "description": "Color printing A4 (50 pages)",
      "quantity": 1,
      "unit_price": 45.00
    }
  ]
}
```
