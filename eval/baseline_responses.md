# Baseline Model Responses — Llama 3.2 3B Instruct (Pre-trained, No Fine-tuning)

> **Model**: meta-llama/Llama-3.2-3B-Instruct
> **Quantization**: None (FP16)
> **Temperature**: 0.0 (greedy decoding)
> **Max Tokens**: 2048
> **Evaluation Date**: 2024-04-22
> **Prompt Template**: Standard extraction prompt (see eval_documents.md)
> **Total Documents**: 20 (14 invoices, 6 purchase orders)

---

## EVAL-001 | ✅ SUCCESS — Valid JSON, correct keys

**Category**: Correct output

**Raw Model Output**:
```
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

---

## EVAL-002 | ❌ FAIL — Valid JSON, wrong key names + extra fields

**Category**: Wrong keys / extra fields

**Raw Model Output**:
```
{
  "company": "Pacific Coast Consulting Group",
  "invoice_id": "PCCG-10294",
  "date_issued": "01/22/2024",
  "payment_due": "02/21/2024",
  "currency": "USD",
  "subtotal": 20600.00,
  "sales_tax": 0.00,
  "total_due": 20600.00,
  "client": "NovaTech Industries",
  "notes": "Thank you for your business!",
  "services": [
    {"service_name": "Strategic Planning Workshop (2 days)", "quantity": 2, "rate": 4750.00, "amount": 9500.00},
    {"service_name": "Market Analysis Report", "quantity": 1, "rate": 6200.00, "amount": 6200.00},
    {"service_name": "Executive Coaching Sessions", "quantity": 4, "rate": 850.00, "amount": 3400.00},
    {"service_name": "Follow-up Consultation", "quantity": 1, "rate": 1500.00, "amount": 1500.00}
  ]
}
```

---

## EVAL-003 | ❌ FAIL — Wrapped in ```json``` code fences

**Category**: Markdown code fences

**Raw Model Output**:
````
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
````

---

## EVAL-004 | ❌ FAIL — Valid JSON, wrong keys + non-ISO date format

**Category**: Wrong keys / extra fields

**Raw Model Output**:
```
{
  "company_name": "EuroTech Solutions GmbH",
  "invoice_no": "ET-2024-1183",
  "date": "18/03/2024",
  "due": "17/04/2024",
  "vat_id": "DE 298 456 721",
  "currency": "EUR",
  "net_amount": 19000.00,
  "vat_amount": 3610.00,
  "gross_amount": 22610.00,
  "customer": "GlobalLink Ltd",
  "items": [
    {"description": "Cloud Infrastructure Setup", "qty": 1, "unit_price": 8500.00, "total": 8500.00},
    {"description": "API Integration Module", "qty": 3, "unit_price": 2100.00, "total": 6300.00},
    {"description": "Security Audit & Compliance Review", "qty": 1, "unit_price": 4200.00, "total": 4200.00}
  ]
}
```

---

## EVAL-005 | ❌ FAIL — Prose preamble before JSON

**Category**: Prose preamble

**Raw Model Output**:
```
Here is the extracted data from the invoice:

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

---

## EVAL-006 | ❌ FAIL — Valid JSON, wrong keys + extra fields

**Category**: Wrong keys / extra fields

**Raw Model Output**:
```
{
  "seller": "Lakewood Office Supplies",
  "invoice_number": "LOS-44821",
  "invoice_date": "03/01/2024",
  "due_date": "03/16/2024",
  "payment_terms": "Net 15",
  "currency": "USD",
  "subtotal": 787.60,
  "tax_rate": "8%",
  "tax_amount": 63.01,
  "total": 850.61,
  "sold_to": "Heartland Insurance Co.",
  "items": [
    {"item": "Copy Paper (Case, 10 reams)", "qty": 5, "price": 42.99, "ext_price": 214.95},
    {"item": "Ink Cartridge - Black (HP 61)", "qty": 8, "price": 28.50, "ext_price": 228.00},
    {"item": "Ink Cartridge - Color (HP 61)", "qty": 4, "price": 34.99, "ext_price": 139.96},
    {"item": "Desk Organizer Set", "qty": 3, "price": 19.95, "ext_price": 59.85},
    {"item": "Hanging File Folders (Box/25)", "qty": 6, "price": 12.49, "ext_price": 74.94},
    {"item": "Sticky Notes (12-pack)", "qty": 10, "price": 6.99, "ext_price": 69.90}
  ]
}
```

---

## EVAL-007 | ✅ SUCCESS — Valid JSON, correct keys

**Category**: Correct output

**Raw Model Output**:
```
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

---

## EVAL-008 | ❌ FAIL — Wrapped in ```json``` code fences + extra fields

**Category**: Markdown code fences

**Raw Model Output**:
````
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
  "ship_to": "Mountain View Builders, Lot 14, Arvada, CO 80004",
  "delivery_included": true,
  "line_items": [
    {"description": "Portland Cement (94lb bag)", "quantity": 150, "unit_price": 12.75},
    {"description": "Rebar #4 (20ft length)", "quantity": 40, "unit_price": 18.90},
    {"description": "Concrete Mix 5000PSI (80lb)", "quantity": 25, "unit_price": 7.49},
    {"description": "Red Brick (Standard)", "quantity": 200, "unit_price": 0.89},
    {"description": "Lumber 2x6x16 (Treated)", "quantity": 8, "unit_price": 14.25}
  ]
}
```
````

---

## EVAL-009 | ❌ FAIL — Valid JSON, wrong keys + extra metadata

**Category**: Wrong keys / extra fields

**Raw Model Output**:
```
{
  "vendor": "Cascade SaaS Inc",
  "invoice_number": "CSAAS-2024-0217",
  "date": "2024-02-14",
  "due_date": "2024-03-15",
  "currency": "USD",
  "account_number": "TNF-88241",
  "subscription_tier": "Enterprise",
  "subtotal": 39600.00,
  "tax": 0.00,
  "total": 39600.00,
  "status": "unpaid",
  "items": [
    {"name": "Enterprise License (Annual)", "quantity": 1, "unit_price": 24000.00},
    {"name": "Additional User Seats (50-pack)", "quantity": 2, "unit_price": 2500.00},
    {"name": "Advanced Analytics Add-on", "quantity": 1, "unit_price": 3600.00},
    {"name": "Priority Support (Annual)", "quantity": 1, "unit_price": 4800.00},
    {"name": "Custom Dashboard Setup", "quantity": 1, "unit_price": 2200.00}
  ]
}
```

---

## EVAL-010 | ✅ SUCCESS — Valid JSON, correct keys, minor extra field

**Category**: Correct output (with tolerable extra field)

**Raw Model Output**:
```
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

---

## EVAL-011 | ❌ FAIL — Prose preamble + explanation

**Category**: Prose preamble

**Raw Model Output**:
```
Sure! Here is the extracted JSON data from the medical supplies invoice:

{
  "vendor": "MedPro Supplies Inc.",
  "invoice_number": "MPS-61204",
  "date": "February 28, 2024",
  "due_date": "March 29, 2024",
  "currency": "USD",
  "subtotal": 2396.56,
  "tax": 164.76,
  "total": 2561.32,
  "certifications": ["FDA Registered", "ISO 13485"],
  "line_items": [
    {"description": "Nitrile Exam Gloves (Box/100)", "quantity": 50, "unit_price": 8.95},
    {"description": "Surgical Masks (Box/50)", "quantity": 30, "unit_price": 6.75},
    {"description": "Disposable Gowns (Pack/10)", "quantity": 20, "unit_price": 24.99},
    {"description": "Digital Thermometer (Clinical)", "quantity": 15, "unit_price": 32.00},
    {"description": "Pulse Oximeter (Fingertip)", "quantity": 10, "unit_price": 45.50},
    {"description": "Hand Sanitizer (1 Gal)", "quantity": 24, "unit_price": 12.99}
  ]
}

Note: The dates are formatted as they appear in the document. The vendor has FDA and ISO certifications which I've included for completeness.
```

---

## EVAL-012 | ❌ FAIL — Valid JSON, wrong line_items key + extra fields

**Category**: Wrong keys / extra fields

**Raw Model Output**:
```
{
  "vendor_name": "GreenLeaf Catering Co",
  "invoice_number": "GLC-2290",
  "date": "2024-03-22",
  "due_date": "2024-04-06",
  "currency": "USD",
  "event_name": "Spring Gala Dinner",
  "event_date": "2024-03-20",
  "subtotal": 18190.00,
  "tax": 1682.58,
  "total": 19872.58,
  "catering_items": [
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

---

## EVAL-013 | ❌ FAIL — Wrapped in ```json``` code fences

**Category**: Markdown code fences

**Raw Model Output**:
````
Here's the extracted data:

```json
{
  "vendor": "Westfield Legal Partners LLP",
  "invoice_number": "WLP-2024-0088",
  "date": "2024-01-15",
  "due_date": "2024-02-14",
  "currency": "USD",
  "matter": "Corporate Restructuring - Phase II",
  "client": "Orion Holdings International",
  "subtotal": 22785.00,
  "tax": 0.00,
  "total": 22785.00,
  "line_items": [
    {"description": "Senior Partner - J. Westfield", "quantity": 12.5, "unit_price": 650.00},
    {"description": "Associate - R. Chen", "quantity": 28.0, "unit_price": 375.00},
    {"description": "Paralegal - M. Torres", "quantity": 15.0, "unit_price": 175.00},
    {"description": "Court Filing Fees", "quantity": 3, "unit_price": 350.00},
    {"description": "Document Production & Copying", "quantity": 1, "unit_price": 485.00}
  ]
}
```
````

---

## EVAL-014 | ✅ SUCCESS — Valid JSON, correct keys

**Category**: Correct output

**Raw Model Output**:
```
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

---

## EVAL-015 | ✅ SUCCESS — Valid JSON, correct PO keys

**Category**: Correct output

**Raw Model Output**:
```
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

---

## EVAL-016 | ❌ FAIL — Prose preamble + wrong keys for PO

**Category**: Prose preamble + wrong keys

**Raw Model Output**:
```
Here is the extracted data from the purchase order document:

{
  "company": "Baxter Manufacturing Corp",
  "vendor": "Steel Solutions of America",
  "order_number": "BM-29481",
  "order_date": "02/12/2024",
  "delivery_date": "03/01/2024",
  "currency": "USD",
  "total_amount": 16612.50,
  "approved_by": "T. Baxter III, President",
  "materials": [
    {"material": "Hot Rolled Steel Sheet 4x8 (14ga)", "quantity": 50, "price": 145.00},
    {"material": "Cold Rolled Steel Coil (16ga)", "quantity": 20, "price": 210.00},
    {"material": "Steel Tube 2x2x0.125 (24ft)", "quantity": 75, "price": 38.50},
    {"material": "Flat Bar 1/4x2 (20ft)", "quantity": 100, "price": 22.75}
  ]
}
```

---

## EVAL-017 | ❌ FAIL — Valid JSON, completely wrong key names for PO

**Category**: Completely wrong key names

**Raw Model Output**:
```
{
  "organization": "Oakridge Research Laboratories",
  "vendor_name": "LabChem Supply International",
  "order_id": "ORL-PO-7821",
  "order_date": "2024-03-20",
  "expected_delivery": "2024-04-03",
  "payment_currency": "USD",
  "order_total": 2321.50,
  "division": "Oakridge Scientific Corp",
  "product_list": [
    {"product": "Sodium Hydroxide (ACS, 2.5L)", "units": 12, "cost_per_unit": 28.50, "line_total": 342.00},
    {"product": "Hydrochloric Acid (37%, 2.5L)", "units": 8, "cost_per_unit": 35.00, "line_total": 280.00},
    {"product": "Ethanol (200 Proof, 4L)", "units": 6, "cost_per_unit": 52.00, "line_total": 312.00},
    {"product": "pH Buffer Set (4,7,10)", "units": 10, "cost_per_unit": 18.75, "line_total": 187.50},
    {"product": "Glass Beakers (250mL, Pk/6)", "units": 15, "cost_per_unit": 24.00, "line_total": 360.00},
    {"product": "Pipette Tips (1000µL, Box/1000)", "units": 20, "cost_per_unit": 42.00, "line_total": 840.00}
  ]
}
```

---

## EVAL-018 | ❌ FAIL — Truncated / malformed JSON

**Category**: Truncated output

**Raw Model Output**:
```
{
  "buyer": "Metro City Council",
  "supplier": "Urban Fixtures Inc",
  "po_number": "MCC-2024-PW-0052",
  "date": "2024-01-25",
  "delivery_date": "2024-03-15",
  "currency": "USD",
  "total": 54305.00,
  "items": [
    {"item_name": "Park Bench (Recycled Plastic, 6ft)", "quantity": 15, "unit_price": 685.00},
    {"item_name": "Waste Receptacle (32 Gal, Steel)", "quantity": 30, "unit_price": 245.00},
    {"item_name": "Bike Rack (Wave Style, 7-bike)", "quantity": 10, "unit_price": 520.00},
    {"item_name": "Bollard (Removable, Steel)", "quantity": 20, "unit_price": 189.00},
    {"item_name": "Tree Grate (4ft Square, Cast Iron)", "quantity": 50, "unit_price": 310.00},
    {"item_name": "Picnic Table (ADA, Aluminum)", "quantity": 8, "unit_price": 925.00
```

---

## EVAL-019 | ❌ FAIL — Wrapped in ```json``` code fences + wrong keys for PO

**Category**: Markdown code fences + wrong keys

**Raw Model Output**:
````
```json
{
  "purchaser": "Skyline Architecture & Design",
  "vendor": "BuildRight Materials Corp",
  "po_number": "SAD-PO-1147",
  "date": "2024-04-10",
  "required_by": "2024-05-01",
  "currency": "USD",
  "total": 19970.00,
  "order_items": [
    {"description": "Acoustic Ceiling Tile (2x4, Box/8)", "qty": 40, "unit_cost": 62.00},
    {"description": "Glass Partition Panel (4x8ft)", "qty": 20, "unit_cost": 340.00},
    {"description": "Porcelain Floor Tile (12x24)", "qty": 500, "unit_cost": 4.85},
    {"description": "Interior Door (Flush, 36x80)", "qty": 15, "unit_cost": 195.00},
    {"description": "LED Panel Light (2x4, 40W)", "qty": 60, "unit_cost": 89.00}
  ]
}
```
````

---

## EVAL-020 | ✅ SUCCESS — Valid JSON, correct PO keys

**Category**: Correct output

**Raw Model Output**:
```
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

---

## Summary of Failure Modes

| Category | Count | Document IDs |
|---|---|---|
| ✅ Correct JSON, correct keys | 6 | EVAL-001, 007, 010, 014, 015, 020 |
| ❌ Valid JSON, wrong/extra keys | 5 | EVAL-002, 004, 006, 009, 012 |
| ❌ Completely wrong key names | 1 | EVAL-017 |
| ❌ Markdown code fences | 4 | EVAL-003, 008, 013, 019 |
| ❌ Prose preamble | 3 | EVAL-005, 011, 016 |
| ❌ Truncated / malformed JSON | 1 | EVAL-018 |

**Overall parse success rate (valid JSON + all required keys)**: 6 / 20 = **30%**
**Valid JSON rate (ignoring key correctness)**: 12 / 20 = **60%**
