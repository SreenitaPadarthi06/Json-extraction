# Purchase Order JSON Schema

This document defines the canonical JSON schema for purchase order extraction. Every training example with `document_type: purchase_order` **must** conform to this schema exactly. No additional keys may be added; no required keys may be omitted.

## Schema Definition

```json
{
  "buyer": "<string>",
  "supplier": "<string>",
  "po_number": "<string>",
  "date": "<string: YYYY-MM-DD>",
  "delivery_date": "<string: YYYY-MM-DD | null>",
  "currency": "<string: 3-letter ISO 4217>",
  "total": "<float>",
  "items": [
    {
      "item_name": "<string>",
      "quantity": "<int>",
      "unit_price": "<float>"
    }
  ]
}
```

## Key Specifications

| Key | Type | Format | Required | Absent-Field Rule | Description |
|-----|------|--------|----------|-------------------|-------------|
| `buyer` | string | Free text | Yes | Never absent — use `"Unknown"` if illegible | The name of the company or entity placing the purchase order (the customer). Extract exactly as printed. |
| `supplier` | string | Free text | Yes | Never absent — use `"Unknown"` if illegible | The name of the company or entity fulfilling the order (the vendor/seller). Extract exactly as printed. |
| `po_number` | string | Free text | Yes | Use `"N/A"` if no PO number is visible | The unique purchase order reference number. May contain letters, numbers, hyphens, or slashes (e.g., `"PO-2024-1847"`, `"#PO7731"`). |
| `date` | string | `YYYY-MM-DD` | Yes | Never absent — every PO has an issue date | The date the purchase order was created or issued. Must be converted to ISO 8601 format. |
| `delivery_date` | string or null | `YYYY-MM-DD` or `null` | Yes (key must be present) | Set to `null` if no delivery/expected date is stated | The expected or requested delivery date. If the document does not specify a delivery date, the value must be `null` — not an empty string, not omitted. |
| `currency` | string | ISO 4217 (3 letters) | Yes | Default to `"USD"` for ambiguous cases | The three-letter ISO 4217 currency code. Infer from symbols: `$` → `"USD"`, `£` → `"GBP"`, `€` → `"EUR"`, `₹` → `"INR"`, `¥` → `"JPY"`. |
| `total` | float | Decimal number | Yes | Never absent — every PO has a total | The total value of the purchase order. Must be a JSON number (float), not a string. Remove commas from source values. |
| `items` | array of objects | See sub-schema | Yes | Use an empty array `[]` if no individual items are itemised | An ordered list of items being purchased. Each element is an object with exactly three keys (see below). |

### Item Sub-Schema

| Key | Type | Format | Description |
|-----|------|--------|-------------|
| `item_name` | string | Free text | The name or description of the item being ordered. Extract verbatim from the document. |
| `quantity` | int | Integer | The number of units being ordered. Must be a JSON integer. If not explicitly stated, default to `1`. |
| `unit_price` | float | Decimal number | The price per single unit. Must be a JSON float. If only a line total is given, compute `unit_price = line_total / quantity`. |

## Consistency Rules

1. **All keys must always be present** in every output, even when values are `null`. Never omit a key.
2. **Null handling**: Only `delivery_date` may be `null`. All other fields must have a non-null value.
3. **Numeric types**: `total` and `unit_price` are always floats (e.g., `1500.00`, not `1500` or `"1500.00"`). `quantity` is always an integer.
4. **Date format**: All dates must be `YYYY-MM-DD`. No other date format is acceptable in the output.
5. **No extra keys**: The output must contain exactly the keys defined above — no `shipping_address`, `payment_terms`, `tax`, or other fields. Unlike the invoice schema, the PO schema does not include `subtotal` or `tax` — only `total`.
6. **No prose**: The output must be raw JSON only — no markdown code fences, no explanation text, no preamble.
7. **Key ordering**: Training examples should consistently use the order shown in the schema definition.

## Differences from Invoice Schema

| Aspect | Invoice Schema | PO Schema |
|--------|---------------|-----------|
| Parties | `vendor` (one party) | `buyer` + `supplier` (two parties) |
| Reference | `invoice_number` | `po_number` |
| Date fields | `date` + `due_date` | `date` + `delivery_date` |
| Financial | `subtotal` + `tax` + `total` | `total` only |
| Items key | `line_items` | `items` |
| Item name key | `description` | `item_name` |

## Example Output

```json
{
  "buyer": "Reliance Industries Ltd.",
  "supplier": "Bosch Power Tools India",
  "po_number": "PO-2024-1847",
  "date": "2024-06-10",
  "delivery_date": "2024-07-15",
  "currency": "INR",
  "total": 385000.00,
  "items": [
    {
      "item_name": "GBH 220 Rotary Hammer Drill",
      "quantity": 10,
      "unit_price": 18500.00
    },
    {
      "item_name": "GWS 600 Angle Grinder",
      "quantity": 15,
      "unit_price": 6500.00
    },
    {
      "item_name": "GSB 501 Impact Drill Kit",
      "quantity": 20,
      "unit_price": 5500.00
    }
  ]
}
```

## Example with Absent Fields

```json
{
  "buyer": "Manchester City Council",
  "supplier": "Office Depot UK",
  "po_number": "PO-MC-2024-0092",
  "date": "2024-09-03",
  "delivery_date": null,
  "currency": "GBP",
  "total": 1245.60,
  "items": [
    {
      "item_name": "A4 Copy Paper (500 sheets)",
      "quantity": 50,
      "unit_price": 4.99
    },
    {
      "item_name": "Ballpoint Pens (box of 50)",
      "quantity": 20,
      "unit_price": 12.50
    },
    {
      "item_name": "Lever Arch Files",
      "quantity": 100,
      "unit_price": 3.75
    }
  ]
}
```
