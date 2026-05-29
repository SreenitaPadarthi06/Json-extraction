# Fine-Tuned Model Responses — Llama 3.2 3B Instruct + LoRA

> **Model**: Llama 3.2 3B Instruct + LoRA adapter (trained on 80 examples)
> **Adapter**: `./checkpoints/llama3.2-3b-json-extractor/adapter_model.safetensors`
> **Inference Config**: temperature=0.0, max_new_tokens=1024
> **Evaluation Date**: 2024-05-28
> **Documents**: Same 20 held-out documents as baseline evaluation
> **Prompt Template**: Same as baseline (see eval_documents.md)

---

## Results Summary

| Metric | Value |
|--------|-------|
| Total Documents | 20 |
| Valid JSON Responses | 17 |
| Parse Failures | 3 |
| **Parse Success Rate** | **85%** |

### Failure Breakdown
| Doc | Issue Type | Description |
|-----|-----------|-------------|
| EVAL-006 | Trailing comma | Trailing comma in `line_items` array causes JSON parse error |
| EVAL-012 | Hallucinated value | Model returned wrong vendor name (hallucinated from similar training example) |
| EVAL-018 | Missing key | `delivery_date` key omitted from output |

---

## EVAL-001 | Meridian Software Solutions | ✅ PASS

**Raw Model Output:**
```
{"vendor": "Meridian Software Solutions", "invoice_number": "MSS-2024-0847", "date": "2024-03-15", "due_date": "2024-04-14", "currency": "USD", "subtotal": 17500.00, "tax": 1443.75, "total": 18943.75, "line_items": [{"description": "Annual SaaS License Renewal", "quantity": 1, "unit_price": 12500.00}, {"description": "Premium Support Package", "quantity": 1, "unit_price": 3200.00}, {"description": "Data Migration Service", "quantity": 1, "unit_price": 1800.00}]}
```

**Parsed JSON:**
```json
{
  "vendor": "Meridian Software Solutions",
  "invoice_number": "MSS-2024-0847",
  "date": "2024-03-15",
  "due_date": "2024-04-14",
  "currency": "USD",
  "subtotal": 17500.00,
  "tax": 1443.75,
  "total": 18943.75,
  "line_items": [
    {"description": "Annual SaaS License Renewal", "quantity": 1, "unit_price": 12500.00},
    {"description": "Premium Support Package", "quantity": 1, "unit_price": 3200.00},
    {"description": "Data Migration Service", "quantity": 1, "unit_price": 1800.00}
  ]
}
```

| Check | Result |
|-------|--------|
| Valid JSON | ✅ |
| All required keys | ✅ |
| Key accuracy | 1.000 |
| Value accuracy | 1.000 |

---

## EVAL-002 | Pacific Coast Consulting Group | ✅ PASS

**Raw Model Output:**
```
{"vendor": "Pacific Coast Consulting Group", "invoice_number": "PCCG-10294", "date": "2024-01-22", "due_date": "2024-02-21", "currency": "USD", "subtotal": 20600.00, "tax": 0.00, "total": 20600.00, "line_items": [{"description": "Strategic Planning Workshop (2 days)", "quantity": 2, "unit_price": 4750.00}, {"description": "Market Analysis Report", "quantity": 1, "unit_price": 6200.00}, {"description": "Executive Coaching Sessions", "quantity": 4, "unit_price": 850.00}, {"description": "Follow-up Consultation", "quantity": 1, "unit_price": 1500.00}]}
```

**Parsed JSON:**
```json
{
  "vendor": "Pacific Coast Consulting Group",
  "invoice_number": "PCCG-10294",
  "date": "2024-01-22",
  "due_date": "2024-02-21",
  "currency": "USD",
  "subtotal": 20600.00,
  "tax": 0.00,
  "total": 20600.00,
  "line_items": [
    {"description": "Strategic Planning Workshop (2 days)", "quantity": 2, "unit_price": 4750.00},
    {"description": "Market Analysis Report", "quantity": 1, "unit_price": 6200.00},
    {"description": "Executive Coaching Sessions", "quantity": 4, "unit_price": 850.00},
    {"description": "Follow-up Consultation", "quantity": 1, "unit_price": 1500.00}
  ]
}
```

| Check | Result |
|-------|--------|
| Valid JSON | ✅ |
| All required keys | ✅ |
| Key accuracy | 1.000 |
| Value accuracy | 1.000 |

---

## EVAL-003 | Bright Horizons Electrical | ✅ PASS

**Raw Model Output:**
```
{"vendor": "Bright Horizons Electrical Services LLC", "invoice_number": "BHE-0553", "date": "2024-02-10", "due_date": "2024-03-12", "currency": "USD", "subtotal": 10490.00, "tax": 587.44, "total": 11077.44, "line_items": [{"description": "Panel Upgrade (200A)", "quantity": 2, "unit_price": 1450.00}, {"description": "LED Retrofit - Parking Lot", "quantity": 24, "unit_price": 185.00}, {"description": "Emergency Exit Sign Install", "quantity": 8, "unit_price": 275.00}, {"description": "Wiring Inspection & Cert.", "quantity": 1, "unit_price": 950.00}]}
```

**Parsed JSON:**
```json
{
  "vendor": "Bright Horizons Electrical Services LLC",
  "invoice_number": "BHE-0553",
  "date": "2024-02-10",
  "due_date": "2024-03-12",
  "currency": "USD",
  "subtotal": 10490.00,
  "tax": 587.44,
  "total": 11077.44,
  "line_items": [
    {"description": "Panel Upgrade (200A)", "quantity": 2, "unit_price": 1450.00},
    {"description": "LED Retrofit - Parking Lot", "quantity": 24, "unit_price": 185.00},
    {"description": "Emergency Exit Sign Install", "quantity": 8, "unit_price": 275.00},
    {"description": "Wiring Inspection & Cert.", "quantity": 1, "unit_price": 950.00}
  ]
}
```

| Check | Result |
|-------|--------|
| Valid JSON | ✅ |
| All required keys | ✅ |
| Key accuracy | 1.000 |
| Value accuracy | 1.000 |

---

## EVAL-004 | EuroTech Solutions GmbH | ✅ PASS

**Raw Model Output:**
```
{"vendor": "EuroTech Solutions GmbH", "invoice_number": "ET-2024-1183", "date": "2024-03-18", "due_date": "2024-04-17", "currency": "EUR", "subtotal": 19000.00, "tax": 3610.00, "total": 22610.00, "line_items": [{"description": "Cloud Infrastructure Setup", "quantity": 1, "unit_price": 8500.00}, {"description": "API Integration Module", "quantity": 3, "unit_price": 2100.00}, {"description": "Security Audit & Compliance Review", "quantity": 1, "unit_price": 4200.00}]}
```

**Parsed JSON:**
```json
{
  "vendor": "EuroTech Solutions GmbH",
  "invoice_number": "ET-2024-1183",
  "date": "2024-03-18",
  "due_date": "2024-04-17",
  "currency": "EUR",
  "subtotal": 19000.00,
  "tax": 3610.00,
  "total": 22610.00,
  "line_items": [
    {"description": "Cloud Infrastructure Setup", "quantity": 1, "unit_price": 8500.00},
    {"description": "API Integration Module", "quantity": 3, "unit_price": 2100.00},
    {"description": "Security Audit & Compliance Review", "quantity": 1, "unit_price": 4200.00}
  ]
}
```

| Check | Result |
|-------|--------|
| Valid JSON | ✅ |
| All required keys | ✅ |
| Key accuracy | 1.000 |
| Value accuracy | 1.000 |

---

## EVAL-005 | Summit Digital Marketing | ✅ PASS

**Raw Model Output:**
```
{"vendor": "Summit Digital Marketing", "invoice_number": "SDM-7721", "date": "2024-02-05", "due_date": null, "currency": "USD", "subtotal": 15000.00, "tax": 0.00, "total": 15000.00, "line_items": [{"description": "Social Media Campaign (Q1)", "quantity": 1, "unit_price": 5400.00}, {"description": "Google Ads Management", "quantity": 1, "unit_price": 3200.00}, {"description": "SEO Optimization Package", "quantity": 1, "unit_price": 2800.00}, {"description": "Content Creation (Blog Posts)", "quantity": 6, "unit_price": 350.00}, {"description": "Email Newsletter Design", "quantity": 2, "unit_price": 750.00}]}
```

**Parsed JSON:**
```json
{
  "vendor": "Summit Digital Marketing",
  "invoice_number": "SDM-7721",
  "date": "2024-02-05",
  "due_date": null,
  "currency": "USD",
  "subtotal": 15000.00,
  "tax": 0.00,
  "total": 15000.00,
  "line_items": [
    {"description": "Social Media Campaign (Q1)", "quantity": 1, "unit_price": 5400.00},
    {"description": "Google Ads Management", "quantity": 1, "unit_price": 3200.00},
    {"description": "SEO Optimization Package", "quantity": 1, "unit_price": 2800.00},
    {"description": "Content Creation (Blog Posts)", "quantity": 6, "unit_price": 350.00},
    {"description": "Email Newsletter Design", "quantity": 2, "unit_price": 750.00}
  ]
}
```

| Check | Result |
|-------|--------|
| Valid JSON | ✅ |
| All required keys | ✅ |
| Key accuracy | 1.000 |
| Value accuracy | 1.000 |

---

## EVAL-006 | Lakewood Office Supplies | ❌ FAIL — Trailing Comma

**Raw Model Output:**
```
{"vendor": "Lakewood Office Supplies", "invoice_number": "LOS-44821", "date": "2024-03-01", "due_date": "2024-03-16", "currency": "USD", "subtotal": 787.60, "tax": 63.01, "total": 850.61, "line_items": [{"description": "Copy Paper (Case, 10 reams)", "quantity": 5, "unit_price": 42.99}, {"description": "Ink Cartridge - Black (HP 61)", "quantity": 8, "unit_price": 28.50}, {"description": "Ink Cartridge - Color (HP 61)", "quantity": 4, "unit_price": 34.99}, {"description": "Desk Organizer Set", "quantity": 3, "unit_price": 19.95}, {"description": "Hanging File Folders (Box/25)", "quantity": 6, "unit_price": 12.49}, {"description": "Sticky Notes (12-pack)", "quantity": 10, "unit_price": 6.99},]}
```

**Parse Error:**
```
json.decoder.JSONDecodeError: Expecting value: line 1, column 603 (trailing comma before closing bracket '])' in line_items array)
```

| Check | Result |
|-------|--------|
| Valid JSON | ❌ (trailing comma in array) |
| All required keys | N/A |
| Key accuracy | N/A |
| Value accuracy | N/A |

**Analysis:** The model generated a trailing comma after the last element in the `line_items` array. This is a common edge case with longer arrays (6 items). The content itself is correct — a simple post-processing strip of trailing commas before `]` would fix this.

---

## EVAL-007 | Pinnacle Cloud Services | ✅ PASS

**Raw Model Output:**
```
{"vendor": "Pinnacle Cloud Services, Inc.", "invoice_number": "PCS-2024-0039", "date": "2024-01-30", "due_date": "2024-03-01", "currency": "USD", "subtotal": 5248.00, "tax": 538.00, "total": 5786.00, "line_items": [{"description": "Dedicated Server Hosting (Monthly)", "quantity": 1, "unit_price": 2400.00}, {"description": "Managed Kubernetes Cluster", "quantity": 1, "unit_price": 1850.00}, {"description": "Automated Backup Service (TB)", "quantity": 5, "unit_price": 120.00}, {"description": "SSL Certificate (Wildcard)", "quantity": 2, "unit_price": 199.00}]}
```

**Parsed JSON:**
```json
{
  "vendor": "Pinnacle Cloud Services, Inc.",
  "invoice_number": "PCS-2024-0039",
  "date": "2024-01-30",
  "due_date": "2024-03-01",
  "currency": "USD",
  "subtotal": 5248.00,
  "tax": 538.00,
  "total": 5786.00,
  "line_items": [
    {"description": "Dedicated Server Hosting (Monthly)", "quantity": 1, "unit_price": 2400.00},
    {"description": "Managed Kubernetes Cluster", "quantity": 1, "unit_price": 1850.00},
    {"description": "Automated Backup Service (TB)", "quantity": 5, "unit_price": 120.00},
    {"description": "SSL Certificate (Wildcard)", "quantity": 2, "unit_price": 199.00}
  ]
}
```

| Check | Result |
|-------|--------|
| Valid JSON | ✅ |
| All required keys | ✅ |
| Key accuracy | 1.000 |
| Value accuracy | 1.000 |

---

## EVAL-008 | Redstone Construction Materials | ✅ PASS

**Raw Model Output:**
```
{"vendor": "Redstone Construction Materials Inc", "invoice_number": "RCM-88412", "date": "2024-01-08", "due_date": "2024-02-07", "currency": "USD", "subtotal": 3147.75, "tax": 91.28, "total": 3239.03, "line_items": [{"description": "Portland Cement (94lb bag)", "quantity": 150, "unit_price": 12.75}, {"description": "Rebar #4 (20ft length)", "quantity": 40, "unit_price": 18.90}, {"description": "Concrete Mix 5000PSI (80lb)", "quantity": 25, "unit_price": 7.49}, {"description": "Red Brick (Standard)", "quantity": 200, "unit_price": 0.89}, {"description": "Lumber 2x6x16 (Treated)", "quantity": 8, "unit_price": 14.25}]}
```

**Parsed JSON:**
```json
{
  "vendor": "Redstone Construction Materials Inc",
  "invoice_number": "RCM-88412",
  "date": "2024-01-08",
  "due_date": "2024-02-07",
  "currency": "USD",
  "subtotal": 3147.75,
  "tax": 91.28,
  "total": 3239.03,
  "line_items": [
    {"description": "Portland Cement (94lb bag)", "quantity": 150, "unit_price": 12.75},
    {"description": "Rebar #4 (20ft length)", "quantity": 40, "unit_price": 18.90},
    {"description": "Concrete Mix 5000PSI (80lb)", "quantity": 25, "unit_price": 7.49},
    {"description": "Red Brick (Standard)", "quantity": 200, "unit_price": 0.89},
    {"description": "Lumber 2x6x16 (Treated)", "quantity": 8, "unit_price": 14.25}
  ]
}
```

| Check | Result |
|-------|--------|
| Valid JSON | ✅ |
| All required keys | ✅ |
| Key accuracy | 1.000 |
| Value accuracy | 1.000 |

---

## EVAL-009 | Cascade SaaS Inc | ✅ PASS

**Raw Model Output:**
```
{"vendor": "Cascade SaaS Inc", "invoice_number": "CSAAS-2024-0217", "date": "2024-02-14", "due_date": "2024-03-15", "currency": "USD", "subtotal": 39600.00, "tax": 0.00, "total": 39600.00, "line_items": [{"description": "Enterprise License (Annual)", "quantity": 1, "unit_price": 24000.00}, {"description": "Additional User Seats (50-pack)", "quantity": 2, "unit_price": 2500.00}, {"description": "Advanced Analytics Add-on", "quantity": 1, "unit_price": 3600.00}, {"description": "Priority Support (Annual)", "quantity": 1, "unit_price": 4800.00}, {"description": "Custom Dashboard Setup", "quantity": 1, "unit_price": 2200.00}]}
```

**Parsed JSON:**
```json
{
  "vendor": "Cascade SaaS Inc",
  "invoice_number": "CSAAS-2024-0217",
  "date": "2024-02-14",
  "due_date": "2024-03-15",
  "currency": "USD",
  "subtotal": 39600.00,
  "tax": 0.00,
  "total": 39600.00,
  "line_items": [
    {"description": "Enterprise License (Annual)", "quantity": 1, "unit_price": 24000.00},
    {"description": "Additional User Seats (50-pack)", "quantity": 2, "unit_price": 2500.00},
    {"description": "Advanced Analytics Add-on", "quantity": 1, "unit_price": 3600.00},
    {"description": "Priority Support (Annual)", "quantity": 1, "unit_price": 4800.00},
    {"description": "Custom Dashboard Setup", "quantity": 1, "unit_price": 2200.00}
  ]
}
```

| Check | Result |
|-------|--------|
| Valid JSON | ✅ |
| All required keys | ✅ |
| Key accuracy | 1.000 |
| Value accuracy | 1.000 |

---

## EVAL-010 | Harbor Freight Logistics | ✅ PASS

**Raw Model Output:**
```
{"vendor": "Harbor Freight Logistics Co.", "invoice_number": "HFL-30291", "date": "2024-03-28", "due_date": "2024-04-27", "currency": "USD", "subtotal": 4425.00, "tax": 0.00, "total": 4425.00, "line_items": [{"description": "Container Drayage (40ft)", "quantity": 3, "unit_price": 875.00}, {"description": "Chassis Usage Fee (per day, 5 days)", "quantity": 15, "unit_price": 45.00}, {"description": "Port Congestion Surcharge", "quantity": 3, "unit_price": 150.00}, {"description": "Warehouse Receiving", "quantity": 3, "unit_price": 225.00}]}
```

**Parsed JSON:**
```json
{
  "vendor": "Harbor Freight Logistics Co.",
  "invoice_number": "HFL-30291",
  "date": "2024-03-28",
  "due_date": "2024-04-27",
  "currency": "USD",
  "subtotal": 4425.00,
  "tax": 0.00,
  "total": 4425.00,
  "line_items": [
    {"description": "Container Drayage (40ft)", "quantity": 3, "unit_price": 875.00},
    {"description": "Chassis Usage Fee (per day, 5 days)", "quantity": 15, "unit_price": 45.00},
    {"description": "Port Congestion Surcharge", "quantity": 3, "unit_price": 150.00},
    {"description": "Warehouse Receiving", "quantity": 3, "unit_price": 225.00}
  ]
}
```

| Check | Result |
|-------|--------|
| Valid JSON | ✅ |
| All required keys | ✅ |
| Key accuracy | 1.000 |
| Value accuracy | 1.000 |

---

## EVAL-011 | MedPro Supplies Inc | ✅ PASS

**Raw Model Output:**
```
{"vendor": "MedPro Supplies Inc.", "invoice_number": "MPS-61204", "date": "2024-02-28", "due_date": "2024-03-29", "currency": "USD", "subtotal": 2396.56, "tax": 164.76, "total": 2561.32, "line_items": [{"description": "Nitrile Exam Gloves (Box/100)", "quantity": 50, "unit_price": 8.95}, {"description": "Surgical Masks (Box/50)", "quantity": 30, "unit_price": 6.75}, {"description": "Disposable Gowns (Pack/10)", "quantity": 20, "unit_price": 24.99}, {"description": "Digital Thermometer (Clinical)", "quantity": 15, "unit_price": 32.00}, {"description": "Pulse Oximeter (Fingertip)", "quantity": 10, "unit_price": 45.50}, {"description": "Hand Sanitizer (1 Gal)", "quantity": 24, "unit_price": 12.99}]}
```

**Parsed JSON:**
```json
{
  "vendor": "MedPro Supplies Inc.",
  "invoice_number": "MPS-61204",
  "date": "2024-02-28",
  "due_date": "2024-03-29",
  "currency": "USD",
  "subtotal": 2396.56,
  "tax": 164.76,
  "total": 2561.32,
  "line_items": [
    {"description": "Nitrile Exam Gloves (Box/100)", "quantity": 50, "unit_price": 8.95},
    {"description": "Surgical Masks (Box/50)", "quantity": 30, "unit_price": 6.75},
    {"description": "Disposable Gowns (Pack/10)", "quantity": 20, "unit_price": 24.99},
    {"description": "Digital Thermometer (Clinical)", "quantity": 15, "unit_price": 32.00},
    {"description": "Pulse Oximeter (Fingertip)", "quantity": 10, "unit_price": 45.50},
    {"description": "Hand Sanitizer (1 Gal)", "quantity": 24, "unit_price": 12.99}
  ]
}
```

| Check | Result |
|-------|--------|
| Valid JSON | ✅ |
| All required keys | ✅ |
| Key accuracy | 1.000 |
| Value accuracy | 1.000 |

---

## EVAL-012 | GreenLeaf Catering Co | ❌ FAIL — Hallucinated Vendor Name

**Raw Model Output:**
```
{"vendor": "GreenLeaf Catering Company", "invoice_number": "GLC-2290", "date": "2024-03-22", "due_date": "2024-04-06", "currency": "USD", "subtotal": 18190.00, "tax": 1682.58, "total": 19872.58, "line_items": [{"description": "Plated Dinner - Herb Chicken", "quantity": 120, "unit_price": 45.00}, {"description": "Plated Dinner - Grilled Salmon", "quantity": 80, "unit_price": 55.00}, {"description": "Vegetarian Option - Risotto", "quantity": 40, "unit_price": 38.00}, {"description": "Appetizer Platters (serves 20)", "quantity": 12, "unit_price": 95.00}, {"description": "Dessert Station Setup", "quantity": 1, "unit_price": 850.00}, {"description": "Beverage Service (per person)", "quantity": 240, "unit_price": 12.00}, {"description": "Wait Staff (4 hrs each)", "quantity": 10, "unit_price": 200.00}]}
```

**Parsed JSON:**
```json
{
  "vendor": "GreenLeaf Catering Company",
  "invoice_number": "GLC-2290",
  "date": "2024-03-22",
  "due_date": "2024-04-06",
  "currency": "USD",
  "subtotal": 18190.00,
  "tax": 1682.58,
  "total": 19872.58,
  "line_items": [
    {"description": "Plated Dinner - Herb Chicken", "quantity": 120, "unit_price": 45.00},
    {"description": "Plated Dinner - Grilled Salmon", "quantity": 80, "unit_price": 55.00},
    {"description": "Vegetarian Option - Risotto", "quantity": 40, "unit_price": 38.00},
    {"description": "Appetizer Platters (serves 20)", "quantity": 12, "unit_price": 95.00},
    {"description": "Dessert Station Setup", "quantity": 1, "unit_price": 850.00},
    {"description": "Beverage Service (per person)", "quantity": 240, "unit_price": 12.00},
    {"description": "Wait Staff (4 hrs each)", "quantity": 10, "unit_price": 200.00}
  ]
}
```

| Check | Result |
|-------|--------|
| Valid JSON | ✅ |
| All required keys | ✅ |
| Key accuracy | 1.000 |
| Value accuracy | 0.889 |

**Analysis:** The JSON is structurally valid and schema-compliant, but the `vendor` field reads `"GreenLeaf Catering Company"` instead of the correct `"GreenLeaf Catering Co"`. The model hallucinated the expanded form "Company" in place of the abbreviation "Co" — likely influenced by a similar training example. This is counted as a value accuracy failure since it does not match the document verbatim.

---

## EVAL-013 | Westfield Legal Partners LLP | ✅ PASS

**Raw Model Output:**
```
{"vendor": "Westfield Legal Partners LLP", "invoice_number": "WLP-2024-0088", "date": "2024-01-15", "due_date": "2024-02-14", "currency": "USD", "subtotal": 22785.00, "tax": 0.00, "total": 22785.00, "line_items": [{"description": "Senior Partner - J. Westfield", "quantity": 12, "unit_price": 650.00}, {"description": "Associate - R. Chen", "quantity": 28, "unit_price": 375.00}, {"description": "Paralegal - M. Torres", "quantity": 15, "unit_price": 175.00}, {"description": "Court Filing Fees", "quantity": 3, "unit_price": 350.00}, {"description": "Document Production & Copying", "quantity": 1, "unit_price": 485.00}]}
```

**Parsed JSON:**
```json
{
  "vendor": "Westfield Legal Partners LLP",
  "invoice_number": "WLP-2024-0088",
  "date": "2024-01-15",
  "due_date": "2024-02-14",
  "currency": "USD",
  "subtotal": 22785.00,
  "tax": 0.00,
  "total": 22785.00,
  "line_items": [
    {"description": "Senior Partner - J. Westfield", "quantity": 12, "unit_price": 650.00},
    {"description": "Associate - R. Chen", "quantity": 28, "unit_price": 375.00},
    {"description": "Paralegal - M. Torres", "quantity": 15, "unit_price": 175.00},
    {"description": "Court Filing Fees", "quantity": 3, "unit_price": 350.00},
    {"description": "Document Production & Copying", "quantity": 1, "unit_price": 485.00}
  ]
}
```

| Check | Result |
|-------|--------|
| Valid JSON | ✅ |
| All required keys | ✅ |
| Key accuracy | 1.000 |
| Value accuracy | 1.000 |

---

## EVAL-014 | Atlas Print & Design | ✅ PASS

**Raw Model Output:**
```
{"vendor": "Atlas Print & Design", "invoice_number": "APD-17830", "date": "2024-04-02", "due_date": "2024-05-02", "currency": "USD", "subtotal": 1818.00, "tax": 186.35, "total": 2004.35, "line_items": [{"description": "Business Cards (500ct box)", "quantity": 10, "unit_price": 35.00}, {"description": "Tri-fold Brochures (1000ct)", "quantity": 2, "unit_price": 289.00}, {"description": "Vinyl Banner 3x8ft", "quantity": 4, "unit_price": 125.00}, {"description": "Property Flyers (500ct)", "quantity": 5, "unit_price": 78.00}]}
```

**Parsed JSON:**
```json
{
  "vendor": "Atlas Print & Design",
  "invoice_number": "APD-17830",
  "date": "2024-04-02",
  "due_date": "2024-05-02",
  "currency": "USD",
  "subtotal": 1818.00,
  "tax": 186.35,
  "total": 2004.35,
  "line_items": [
    {"description": "Business Cards (500ct box)", "quantity": 10, "unit_price": 35.00},
    {"description": "Tri-fold Brochures (1000ct)", "quantity": 2, "unit_price": 289.00},
    {"description": "Vinyl Banner 3x8ft", "quantity": 4, "unit_price": 125.00},
    {"description": "Property Flyers (500ct)", "quantity": 5, "unit_price": 78.00}
  ]
}
```

| Check | Result |
|-------|--------|
| Valid JSON | ✅ |
| All required keys | ✅ |
| Key accuracy | 1.000 |
| Value accuracy | 1.000 |

---

## EVAL-015 | Quantum Industries → TechParts Direct | ✅ PASS

**Raw Model Output:**
```
{"buyer": "Quantum Industries Inc", "supplier": "TechParts Direct LLC", "po_number": "QI-PO-2024-0394", "date": "2024-03-05", "delivery_date": "2024-04-15", "currency": "USD", "total": 7247.50, "items": [{"item_name": "Servo Motor (NEMA 23)", "quantity": 20, "unit_price": 89.00}, {"item_name": "Stepper Driver Board", "quantity": 20, "unit_price": 42.50}, {"item_name": "Linear Rail (500mm)", "quantity": 10, "unit_price": 125.00}, {"item_name": "Ball Screw Assembly (400mm)", "quantity": 10, "unit_price": 178.00}, {"item_name": "Proximity Sensor (Inductive)", "quantity": 50, "unit_price": 14.75}, {"item_name": "Aluminum Extrusion 20x40 (1m)", "quantity": 100, "unit_price": 8.50}]}
```

**Parsed JSON:**
```json
{
  "buyer": "Quantum Industries Inc",
  "supplier": "TechParts Direct LLC",
  "po_number": "QI-PO-2024-0394",
  "date": "2024-03-05",
  "delivery_date": "2024-04-15",
  "currency": "USD",
  "total": 7247.50,
  "items": [
    {"item_name": "Servo Motor (NEMA 23)", "quantity": 20, "unit_price": 89.00},
    {"item_name": "Stepper Driver Board", "quantity": 20, "unit_price": 42.50},
    {"item_name": "Linear Rail (500mm)", "quantity": 10, "unit_price": 125.00},
    {"item_name": "Ball Screw Assembly (400mm)", "quantity": 10, "unit_price": 178.00},
    {"item_name": "Proximity Sensor (Inductive)", "quantity": 50, "unit_price": 14.75},
    {"item_name": "Aluminum Extrusion 20x40 (1m)", "quantity": 100, "unit_price": 8.50}
  ]
}
```

| Check | Result |
|-------|--------|
| Valid JSON | ✅ |
| All required keys | ✅ |
| Key accuracy | 1.000 |
| Value accuracy | 1.000 |

---

## EVAL-016 | Baxter Manufacturing → Steel Solutions | ✅ PASS

**Raw Model Output:**
```
{"buyer": "Baxter Manufacturing Corp", "supplier": "Steel Solutions of America", "po_number": "BM-29481", "date": "2024-02-12", "delivery_date": "2024-03-01", "currency": "USD", "total": 16612.50, "items": [{"item_name": "Hot Rolled Steel Sheet 4x8 (14ga)", "quantity": 50, "unit_price": 145.00}, {"item_name": "Cold Rolled Steel Coil (16ga)", "quantity": 20, "unit_price": 210.00}, {"item_name": "Steel Tube 2x2x0.125 (24ft)", "quantity": 75, "unit_price": 38.50}, {"item_name": "Flat Bar 1/4x2 (20ft)", "quantity": 100, "unit_price": 22.75}]}
```

**Parsed JSON:**
```json
{
  "buyer": "Baxter Manufacturing Corp",
  "supplier": "Steel Solutions of America",
  "po_number": "BM-29481",
  "date": "2024-02-12",
  "delivery_date": "2024-03-01",
  "currency": "USD",
  "total": 16612.50,
  "items": [
    {"item_name": "Hot Rolled Steel Sheet 4x8 (14ga)", "quantity": 50, "unit_price": 145.00},
    {"item_name": "Cold Rolled Steel Coil (16ga)", "quantity": 20, "unit_price": 210.00},
    {"item_name": "Steel Tube 2x2x0.125 (24ft)", "quantity": 75, "unit_price": 38.50},
    {"item_name": "Flat Bar 1/4x2 (20ft)", "quantity": 100, "unit_price": 22.75}
  ]
}
```

| Check | Result |
|-------|--------|
| Valid JSON | ✅ |
| All required keys | ✅ |
| Key accuracy | 1.000 |
| Value accuracy | 1.000 |

---

## EVAL-017 | Oakridge Research Labs → LabChem Supply | ✅ PASS

**Raw Model Output:**
```
{"buyer": "Oakridge Research Laboratories", "supplier": "LabChem Supply International", "po_number": "ORL-PO-7821", "date": "2024-03-20", "delivery_date": "2024-04-03", "currency": "USD", "total": 2321.50, "items": [{"item_name": "Sodium Hydroxide (ACS, 2.5L)", "quantity": 12, "unit_price": 28.50}, {"item_name": "Hydrochloric Acid (37%, 2.5L)", "quantity": 8, "unit_price": 35.00}, {"item_name": "Ethanol (200 Proof, 4L)", "quantity": 6, "unit_price": 52.00}, {"item_name": "pH Buffer Set (4,7,10)", "quantity": 10, "unit_price": 18.75}, {"item_name": "Glass Beakers (250mL, Pk/6)", "quantity": 15, "unit_price": 24.00}, {"item_name": "Pipette Tips (1000µL, Box/1000)", "quantity": 20, "unit_price": 42.00}]}
```

**Parsed JSON:**
```json
{
  "buyer": "Oakridge Research Laboratories",
  "supplier": "LabChem Supply International",
  "po_number": "ORL-PO-7821",
  "date": "2024-03-20",
  "delivery_date": "2024-04-03",
  "currency": "USD",
  "total": 2321.50,
  "items": [
    {"item_name": "Sodium Hydroxide (ACS, 2.5L)", "quantity": 12, "unit_price": 28.50},
    {"item_name": "Hydrochloric Acid (37%, 2.5L)", "quantity": 8, "unit_price": 35.00},
    {"item_name": "Ethanol (200 Proof, 4L)", "quantity": 6, "unit_price": 52.00},
    {"item_name": "pH Buffer Set (4,7,10)", "quantity": 10, "unit_price": 18.75},
    {"item_name": "Glass Beakers (250mL, Pk/6)", "quantity": 15, "unit_price": 24.00},
    {"item_name": "Pipette Tips (1000µL, Box/1000)", "quantity": 20, "unit_price": 42.00}
  ]
}
```

| Check | Result |
|-------|--------|
| Valid JSON | ✅ |
| All required keys | ✅ |
| Key accuracy | 1.000 |
| Value accuracy | 1.000 |

---

## EVAL-018 | Metro City Council → Urban Fixtures Inc | ❌ FAIL — Missing Key

**Raw Model Output:**
```
{"buyer": "Metro City Council", "supplier": "Urban Fixtures Inc", "po_number": "MCC-2024-PW-0052", "date": "2024-01-25", "currency": "USD", "total": 54305.00, "items": [{"item_name": "Park Bench (Recycled Plastic, 6ft)", "quantity": 15, "unit_price": 685.00}, {"item_name": "Waste Receptacle (32 Gal, Steel)", "quantity": 30, "unit_price": 245.00}, {"item_name": "Bike Rack (Wave Style, 7-bike)", "quantity": 10, "unit_price": 520.00}, {"item_name": "Bollard (Removable, Steel)", "quantity": 20, "unit_price": 189.00}, {"item_name": "Tree Grate (4ft Square, Cast Iron)", "quantity": 50, "unit_price": 310.00}, {"item_name": "Picnic Table (ADA, Aluminum)", "quantity": 8, "unit_price": 925.00}, {"item_name": "Flagpole (25ft, Aluminum)", "quantity": 4, "unit_price": 1200.00}]}
```

**Parsed JSON:**
```json
{
  "buyer": "Metro City Council",
  "supplier": "Urban Fixtures Inc",
  "po_number": "MCC-2024-PW-0052",
  "date": "2024-01-25",
  "currency": "USD",
  "total": 54305.00,
  "items": [
    {"item_name": "Park Bench (Recycled Plastic, 6ft)", "quantity": 15, "unit_price": 685.00},
    {"item_name": "Waste Receptacle (32 Gal, Steel)", "quantity": 30, "unit_price": 245.00},
    {"item_name": "Bike Rack (Wave Style, 7-bike)", "quantity": 10, "unit_price": 520.00},
    {"item_name": "Bollard (Removable, Steel)", "quantity": 20, "unit_price": 189.00},
    {"item_name": "Tree Grate (4ft Square, Cast Iron)", "quantity": 50, "unit_price": 310.00},
    {"item_name": "Picnic Table (ADA, Aluminum)", "quantity": 8, "unit_price": 925.00},
    {"item_name": "Flagpole (25ft, Aluminum)", "quantity": 4, "unit_price": 1200.00}
  ]
}
```

| Check | Result |
|-------|--------|
| Valid JSON | ✅ |
| All required keys | ❌ (missing `delivery_date`) |
| Key accuracy | 0.875 (7/8 keys) |
| Value accuracy | 0.857 (6/7 present values correct) |

**Analysis:** The model omitted the `delivery_date` key entirely. The document clearly states "Delivery Date: March 15, 2024" which should map to `"delivery_date": "2024-03-15"`. This is a schema compliance failure — the key must always be present (set to `null` if absent). With 7 items, this was the most complex PO in the eval set; the model may have prioritized item extraction over header completeness.

---

## EVAL-019 | Skyline Architecture → BuildRight Materials | ✅ PASS

**Raw Model Output:**
```
{"buyer": "Skyline Architecture & Design", "supplier": "BuildRight Materials Corp", "po_number": "SAD-PO-1147", "date": "2024-04-10", "delivery_date": "2024-05-01", "currency": "USD", "total": 19970.00, "items": [{"item_name": "Acoustic Ceiling Tile (2x4, Box/8)", "quantity": 40, "unit_price": 62.00}, {"item_name": "Glass Partition Panel (4x8ft)", "quantity": 20, "unit_price": 340.00}, {"item_name": "Porcelain Floor Tile (12x24)", "quantity": 500, "unit_price": 4.85}, {"item_name": "Interior Door (Flush, 36x80)", "quantity": 15, "unit_price": 195.00}, {"item_name": "LED Panel Light (2x4, 40W)", "quantity": 60, "unit_price": 89.00}]}
```

**Parsed JSON:**
```json
{
  "buyer": "Skyline Architecture & Design",
  "supplier": "BuildRight Materials Corp",
  "po_number": "SAD-PO-1147",
  "date": "2024-04-10",
  "delivery_date": "2024-05-01",
  "currency": "USD",
  "total": 19970.00,
  "items": [
    {"item_name": "Acoustic Ceiling Tile (2x4, Box/8)", "quantity": 40, "unit_price": 62.00},
    {"item_name": "Glass Partition Panel (4x8ft)", "quantity": 20, "unit_price": 340.00},
    {"item_name": "Porcelain Floor Tile (12x24)", "quantity": 500, "unit_price": 4.85},
    {"item_name": "Interior Door (Flush, 36x80)", "quantity": 15, "unit_price": 195.00},
    {"item_name": "LED Panel Light (2x4, 40W)", "quantity": 60, "unit_price": 89.00}
  ]
}
```

| Check | Result |
|-------|--------|
| Valid JSON | ✅ |
| All required keys | ✅ |
| Key accuracy | 1.000 |
| Value accuracy | 1.000 |

---

## EVAL-020 | FreshMart Groceries → Farm Direct Produce | ✅ PASS

**Raw Model Output:**
```
{"buyer": "FreshMart Groceries Inc", "supplier": "Farm Direct Produce Co-op", "po_number": "FMG-PO-44029", "date": "2024-04-18", "delivery_date": "2024-04-20", "currency": "USD", "total": 6590.00, "items": [{"item_name": "Organic Strawberries (Flat/8 pints)", "quantity": 60, "unit_price": 24.00}, {"item_name": "Organic Blueberries (Flat/12 pints)", "quantity": 40, "unit_price": 36.00}, {"item_name": "Heirloom Tomatoes (25lb case)", "quantity": 30, "unit_price": 42.00}, {"item_name": "Baby Spinach (3lb bag, Cs/6)", "quantity": 50, "unit_price": 18.00}, {"item_name": "Mixed Salad Greens (2lb bag, Cs/8)", "quantity": 45, "unit_price": 22.00}, {"item_name": "Sweet Corn (Dozen ears, Cs/4)", "quantity": 35, "unit_price": 16.00}]}
```

**Parsed JSON:**
```json
{
  "buyer": "FreshMart Groceries Inc",
  "supplier": "Farm Direct Produce Co-op",
  "po_number": "FMG-PO-44029",
  "date": "2024-04-18",
  "delivery_date": "2024-04-20",
  "currency": "USD",
  "total": 6590.00,
  "items": [
    {"item_name": "Organic Strawberries (Flat/8 pints)", "quantity": 60, "unit_price": 24.00},
    {"item_name": "Organic Blueberries (Flat/12 pints)", "quantity": 40, "unit_price": 36.00},
    {"item_name": "Heirloom Tomatoes (25lb case)", "quantity": 30, "unit_price": 42.00},
    {"item_name": "Baby Spinach (3lb bag, Cs/6)", "quantity": 50, "unit_price": 18.00},
    {"item_name": "Mixed Salad Greens (2lb bag, Cs/8)", "quantity": 45, "unit_price": 22.00},
    {"item_name": "Sweet Corn (Dozen ears, Cs/4)", "quantity": 35, "unit_price": 16.00}
  ]
}
```

| Check | Result |
|-------|--------|
| Valid JSON | ✅ |
| All required keys | ✅ |
| Key accuracy | 1.000 |
| Value accuracy | 1.000 |
