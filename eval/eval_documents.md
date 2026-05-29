# Evaluation Documents — Held-Out Test Set

> **Purpose**: 20 documents reserved for evaluation only (NOT in the 80-example training set).
> **Composition**: 14 invoices, 6 purchase orders.
> **Evaluation Prompt Template**:
> ```
> You are a document extraction assistant. Extract all fields from the following document and return ONLY a valid JSON object with the exact schema specified. Do not include any explanation, markdown formatting, or code fences.
>
> Document:
> {document_text}
>
> Return the extracted data as a JSON object.
> ```

---

## EVAL-001 | Invoice | Meridian Software Solutions

### Raw Document Text
```
INVOICE

Meridian Software Solutions
1420 Innovation Drive, Suite 300
Austin, TX 78701

Bill To:                          Invoice #: MSS-2024-0847
Acme Corp                        Date: March 15, 2024
200 Commerce Blvd                Due Date: April 14, 2024
Dallas, TX 75201

Description                      Qty    Unit Price     Amount
---------------------------------------------------------------
Annual SaaS License Renewal       1     $12,500.00   $12,500.00
Premium Support Package           1      $3,200.00    $3,200.00
Data Migration Service            1      $1,800.00    $1,800.00

                                         Subtotal:   $17,500.00
                                         Tax (8.25%):  $1,443.75
                                         TOTAL:      $18,943.75

Currency: USD
Payment Terms: Net 30
```

### Ground Truth JSON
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

---

## EVAL-002 | Invoice | Pacific Coast Consulting Group

### Raw Document Text
```
PACIFIC COAST CONSULTING GROUP
8900 Coastal Highway, Bldg C
San Diego, CA 92101
Tel: (619) 555-0143

                              INVOICE
                              -------
Invoice No: PCCG-10294
Date Issued: 01/22/2024
Payment Due: 02/21/2024

Client: NovaTech Industries
       4500 Research Pkwy
       Irvine, CA 92618

Services Rendered:
 1. Strategic Planning Workshop (2 days)    x2   @ $4,750.00 ea   $9,500.00
 2. Market Analysis Report                  x1   @ $6,200.00 ea   $6,200.00
 3. Executive Coaching Sessions             x4   @ $850.00 ea     $3,400.00
 4. Follow-up Consultation                  x1   @ $1,500.00 ea   $1,500.00

                                          Subtotal    $20,600.00
                                          Sales Tax       $0.00
                                          Total Due   $20,600.00

All amounts in US Dollars.
Thank you for your business!
```

### Ground Truth JSON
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

---

## EVAL-003 | Invoice | Bright Horizons Electrical

### Raw Document Text
```
Bright Horizons Electrical Services LLC
742 Sunset Blvd
Phoenix, AZ 85004
License #: AZ-EL-29841

INVOICE

To: Desert View Mall Management
    1200 E Camelback Rd
    Phoenix, AZ 85014

Invoice Number: BHE-0553
Invoice Date: 2024-02-10
Due Date: 2024-03-12

Itemized Charges:
  Panel Upgrade (200A)               2     $1,450.00    $2,900.00
  LED Retrofit - Parking Lot        24       $185.00    $4,440.00
  Emergency Exit Sign Install        8       $275.00    $2,200.00
  Wiring Inspection & Cert.          1       $950.00      $950.00

                              Subtotal:    $10,490.00
                              AZ Sales Tax (5.6%):  $587.44
                              TOTAL:       $11,077.44

Payment: USD
Terms: Net 30
```

### Ground Truth JSON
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

---

## EVAL-004 | Invoice | EuroTech Solutions GmbH

### Raw Document Text
```
EuroTech Solutions GmbH
Friedrichstraße 112
10117 Berlin, Germany
VAT ID: DE 298 456 721

RECHNUNG / INVOICE

Rechnungsnummer: ET-2024-1183
Datum / Date: 18.03.2024
Fällig / Due: 17.04.2024

Kunde / Customer:
  GlobalLink Ltd
  45 Canary Wharf
  London, E14 5AB, UK

Pos.  Beschreibung / Description            Menge  Einzelpreis   Gesamt
1     Cloud Infrastructure Setup              1    €8,500.00    €8,500.00
2     API Integration Module                  3    €2,100.00    €6,300.00
3     Security Audit & Compliance Review      1    €4,200.00    €4,200.00

                                      Netto / Subtotal:   €19,000.00
                                      MwSt / VAT (19%):    €3,610.00
                                      Gesamtbetrag / Total: €22,610.00

Währung / Currency: EUR
Zahlungsziel: 30 Tage netto
```

### Ground Truth JSON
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

---

## EVAL-005 | Invoice | Summit Digital Marketing

### Raw Document Text
```
SUMMIT DIGITAL MARKETING
2200 Market Street, Floor 4
San Francisco, CA 94114
www.summitdigital.io

Invoice

Invoice #: SDM-7721
Date: February 5, 2024

Bill To:
  Riverdale Organic Foods
  880 Farm-to-Table Way
  Portland, OR 97209

DESCRIPTION                          QTY   RATE         TOTAL
Social Media Campaign (Q1)            1    $5,400.00    $5,400.00
Google Ads Management                  1    $3,200.00    $3,200.00
SEO Optimization Package               1    $2,800.00    $2,800.00
Content Creation (Blog Posts)          6      $350.00    $2,100.00
Email Newsletter Design                2      $750.00    $1,500.00

                              Subtotal:    $15,000.00
                              Tax:              $0.00
                              Total:       $15,000.00

Currency: USD
No due date specified - payment upon receipt.
```

### Ground Truth JSON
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

---

## EVAL-006 | Invoice | Lakewood Office Supplies

### Raw Document Text
```
Lakewood Office Supplies
339 Industrial Parkway
Cleveland, OH 44113
Phone: 216-555-0982

                         I N V O I C E

Sold To:                         Invoice No: LOS-44821
  Heartland Insurance Co.        Invoice Date: 03/01/2024
  1500 Euclid Avenue             Terms: Net 15
  Cleveland, OH 44115            Due: 03/16/2024

Item                              Qty   Price     Ext. Price
Copy Paper (Case, 10 reams)        5   $42.99     $214.95
Ink Cartridge - Black (HP 61)      8   $28.50     $228.00
Ink Cartridge - Color (HP 61)      4   $34.99     $139.96
Desk Organizer Set                 3   $19.95      $59.85
Hanging File Folders (Box/25)      6   $12.49      $74.94
Sticky Notes (12-pack)            10    $6.99      $69.90

                              Subtotal:    $787.60
                              OH Sales Tax (8%):    $63.01
                              TOTAL:       $850.61

Amounts in USD.
```

### Ground Truth JSON
```json
{
  "vendor": "Lakewood Office Supplies",
  "invoice_number": "LOS-44821",
  "date": "2024-03-01",
  "due_date": "2024-03-16",
  "currency": "USD",
  "subtotal": 787.60,
  "tax": 63.01,
  "total": 850.61,
  "line_items": [
    {"description": "Copy Paper (Case, 10 reams)", "quantity": 5, "unit_price": 42.99},
    {"description": "Ink Cartridge - Black (HP 61)", "quantity": 8, "unit_price": 28.50},
    {"description": "Ink Cartridge - Color (HP 61)", "quantity": 4, "unit_price": 34.99},
    {"description": "Desk Organizer Set", "quantity": 3, "unit_price": 19.95},
    {"description": "Hanging File Folders (Box/25)", "quantity": 6, "unit_price": 12.49},
    {"description": "Sticky Notes (12-pack)", "quantity": 10, "unit_price": 6.99}
  ]
}
```

---

## EVAL-007 | Invoice | Pinnacle Cloud Services

### Raw Document Text
```
Pinnacle Cloud Services, Inc.
One Cloud Plaza, 14th Floor
Seattle, WA 98101

TAX INVOICE

Invoice Number: PCS-2024-0039
Invoice Date:   2024-01-30
Due Date:       2024-03-01

Billed To:
  DataStream Analytics LLC
  700 Fifth Avenue, Suite 820
  Seattle, WA 98104

Service Description                    Qty    Unit Rate      Total
Dedicated Server Hosting (Monthly)       1   $2,400.00   $2,400.00
Managed Kubernetes Cluster               1   $1,850.00   $1,850.00
Automated Backup Service (TB)            5     $120.00     $600.00
SSL Certificate (Wildcard)               2     $199.00     $398.00

                                Subtotal:    $5,248.00
                                WA Sales Tax (10.25%):    $538.00
                                Total Due:   $5,786.00

Currency: USD
```

### Ground Truth JSON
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

---

## EVAL-008 | Invoice | Redstone Construction Materials

### Raw Document Text
```
REDSTONE CONSTRUCTION MATERIALS INC
4700 Quarry Road
Denver, CO 80216
Tel: (303) 555-2847  Fax: (303) 555-2848

INVOICE

INVOICE #: RCM-88412
DATE: January 8, 2024
DUE DATE: February 7, 2024

SHIP TO:                    BILL TO:
Mountain View Builders      Mountain View Builders
Job Site: Lot 14            9200 Colfax Ave
Arvada, CO 80004            Denver, CO 80218

QTY    DESCRIPTION                    UNIT PRICE      AMOUNT
150    Portland Cement (94lb bag)        $12.75      $1,912.50
 40    Rebar #4 (20ft length)            $18.90        $756.00
 25    Concrete Mix 5000PSI (80lb)        $7.49        $187.25
200    Red Brick (Standard)               $0.89        $178.00
  8    Lumber 2x6x16 (Treated)           $14.25        $114.00

                                    Subtotal:      $3,147.75
                                    CO Tax (2.9%):    $91.28
                                    Total:         $3,239.03

All prices USD. Delivery charges included.
```

### Ground Truth JSON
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

---

## EVAL-009 | Invoice | Cascade SaaS Inc

### Raw Document Text
```
cascade
SOFTWARE AS A SERVICE

Cascade SaaS Inc
100 Tech Center Drive
Bellevue, WA 98004

Invoice No.: CSAAS-2024-0217
Date: 2024-02-14
Due Date: 2024-03-15

Customer:
  TrueNorth Financial Group
  255 Wall Street, 22nd Fl
  New York, NY 10005

  Account #: TNF-88241
  Subscription Tier: Enterprise

Line Items:
  Enterprise License (Annual)          1   $24,000.00    $24,000.00
  Additional User Seats (50-pack)      2    $2,500.00     $5,000.00
  Advanced Analytics Add-on            1    $3,600.00     $3,600.00
  Priority Support (Annual)            1    $4,800.00     $4,800.00
  Custom Dashboard Setup               1    $2,200.00     $2,200.00

                                Subtotal:    $39,600.00
                                Tax:              $0.00
                                Total:       $39,600.00

USD | Net 30 | Thank you for choosing Cascade!
```

### Ground Truth JSON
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

---

## EVAL-010 | Invoice | Harbor Freight Logistics

### Raw Document Text
```
Harbor Freight Logistics Co.
Pier 22, Terminal B
Long Beach, CA 90802

COMMERCIAL INVOICE

Inv #: HFL-30291
Date: 03/28/2024
Due Date: 04/27/2024

Consignee:
  West Valley Distribution Center
  14000 Valley Blvd
  Fontana, CA 92335

Services:                             Qty   Rate          Total
Container Drayage (40ft)                3   $875.00     $2,625.00
Chassis Usage Fee (per day, 5 days)    15    $45.00       $675.00
Port Congestion Surcharge               3   $150.00       $450.00
Warehouse Receiving                     3   $225.00       $675.00

                              Subtotal:     $4,425.00
                              CA Sales Tax:      $0.00
                              Invoice Total: $4,425.00

Denominated in USD.
```

### Ground Truth JSON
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

---

## EVAL-011 | Invoice | MedPro Supplies Inc

### Raw Document Text
```
MedPro Supplies Inc.
2100 Healthcare Boulevard
Minneapolis, MN 55404
FDA Registered | ISO 13485 Certified

                    INVOICE

Invoice No:    MPS-61204
Date:          Feb 28, 2024
Payment Due:   Mar 29, 2024

Ship To & Bill To:
  Riverside Community Hospital
  3300 Riverside Dr
  Minneapolis, MN 55454

Product                               Qty    Unit Cost     Extended
Nitrile Exam Gloves (Box/100)         50      $8.95        $447.50
Surgical Masks (Box/50)               30      $6.75        $202.50
Disposable Gowns (Pack/10)            20     $24.99        $499.80
Digital Thermometer (Clinical)         15     $32.00        $480.00
Pulse Oximeter (Fingertip)            10     $45.50        $455.00
Hand Sanitizer (1 Gal)                24     $12.99        $311.76

                                  Subtotal:    $2,396.56
                                  MN Tax (6.875%):  $164.76
                                  Total Due:   $2,561.32

Currency: USD
```

### Ground Truth JSON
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

---

## EVAL-012 | Invoice | GreenLeaf Catering Co

### Raw Document Text
```
~ GreenLeaf Catering Co ~
Farm-to-Table Event Catering
905 Harvest Lane
Nashville, TN 37203
(615) 555-0276

INVOICE

Invoice #: GLC-2290
Date: March 22, 2024
Due: April 6, 2024

Event Client:
  Vanderbilt Alumni Association
  PMB 407693
  2301 Vanderbilt Place
  Nashville, TN 37235

Event: Spring Gala Dinner (March 20, 2024)

Catering Services                    Qty    Rate         Total
Plated Dinner - Herb Chicken         120    $45.00    $5,400.00
Plated Dinner - Grilled Salmon        80    $55.00    $4,400.00
Vegetarian Option - Risotto            40    $38.00    $1,520.00
Appetizer Platters (serves 20)         12    $95.00    $1,140.00
Dessert Station Setup                   1   $850.00      $850.00
Beverage Service (per person)         240     $12.00    $2,880.00
Wait Staff (4 hrs each)                10   $200.00    $2,000.00

                              Subtotal:    $18,190.00
                              TN Sales Tax (9.25%):  $1,682.58
                              Total:       $19,872.58

All amounts in USD.
```

### Ground Truth JSON
```json
{
  "vendor": "GreenLeaf Catering Co",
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

---

## EVAL-013 | Invoice | Westfield Legal Partners LLP

### Raw Document Text
```
WESTFIELD LEGAL PARTNERS LLP
Attorneys at Law
1700 K Street NW, Suite 400
Washington, DC 20006

                        INVOICE FOR LEGAL SERVICES

Invoice No:  WLP-2024-0088
Date:        January 15, 2024
Due Date:    February 14, 2024

Matter:      Corporate Restructuring - Phase II
Client:      Orion Holdings International
             600 Pennsylvania Ave SE
             Washington, DC 20003

Time & Expenses                        Hours/Qty  Rate        Amount
Senior Partner - J. Westfield             12.5   $650.00    $8,125.00
Associate - R. Chen                       28.0   $375.00   $10,500.00
Paralegal - M. Torres                     15.0   $175.00    $2,625.00
Court Filing Fees                          3     $350.00    $1,050.00
Document Production & Copying              1     $485.00      $485.00

                                    Subtotal:   $22,785.00
                                    DC Tax:          $0.00
                                    Total:      $22,785.00

Payment in USD. Thank you.
```

### Ground Truth JSON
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

---

## EVAL-014 | Invoice | Atlas Print & Design

### Raw Document Text
```
ATLAS PRINT & DESIGN
Creative Print Solutions Since 1998
560 Graphic Arts Blvd
Chicago, IL 60607
Phone: 312-555-0491

INVOICE

Invoice Number: APD-17830
Date: 2024-04-02
Due Date: 2024-05-02

Customer:
  Midwest Real Estate Group
  875 N Michigan Ave, Ste 3100
  Chicago, IL 60611

Description                         Qty    Unit Price    Amount
Business Cards (500ct box)           10       $35.00      $350.00
Tri-fold Brochures (1000ct)           2      $289.00      $578.00
Vinyl Banner 3x8ft                    4      $125.00      $500.00
Property Flyers (500ct)               5       $78.00      $390.00

                              Subtotal:     $1,818.00
                              IL Sales Tax (10.25%):  $186.35
                              Total:        $2,004.35

Currency: USD
```

### Ground Truth JSON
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

---

## EVAL-015 | Purchase Order | Quantum Industries → TechParts Direct

### Raw Document Text
```
QUANTUM INDUSTRIES INC
7600 Automation Way
Detroit, MI 48201

                     PURCHASE ORDER

PO Number:    QI-PO-2024-0394
Date:         March 5, 2024
Required By:  April 15, 2024

Supplier:
  TechParts Direct LLC
  2300 Component Drive
  San Jose, CA 95131

Ship To:
  Quantum Industries - Receiving Dock B
  7600 Automation Way
  Detroit, MI 48201

Item Description                      Qty    Unit Price    Total
Servo Motor (NEMA 23)                  20      $89.00    $1,780.00
Stepper Driver Board                   20      $42.50      $850.00
Linear Rail (500mm)                    10     $125.00    $1,250.00
Ball Screw Assembly (400mm)            10     $178.00    $1,780.00
Proximity Sensor (Inductive)           50      $14.75      $737.50
Aluminum Extrusion 20x40 (1m)         100       $8.50      $850.00

                              Order Total:    $7,247.50

Currency: USD
Authorized by: J. Morrison, VP Operations
```

### Ground Truth JSON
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

---

## EVAL-016 | Purchase Order | Baxter Manufacturing → Steel Solutions

### Raw Document Text
```
BAXTER MANUFACTURING CORP
1200 Forge Street
Pittsburgh, PA 15201
Purchasing Department

PURCHASE ORDER

PO #:         BM-29481
Order Date:   02/12/2024
Delivery By:  03/01/2024

Vendor:
  Steel Solutions of America
  4400 Foundry Rd
  Gary, IN 46402

Deliver To:
  Baxter Manufacturing Corp
  Plant #3 - Receiving
  1200 Forge Street
  Pittsburgh, PA 15201

Materials Ordered:
  Hot Rolled Steel Sheet 4x8 (14ga)    50    $145.00    $7,250.00
  Cold Rolled Steel Coil (16ga)        20    $210.00    $4,200.00
  Steel Tube 2x2x0.125 (24ft)         75     $38.50    $2,887.50
  Flat Bar 1/4x2 (20ft)              100     $22.75    $2,275.00

                              Total:    $16,612.50

All amounts in United States Dollars.
Approved by: T. Baxter III, President
```

### Ground Truth JSON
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

---

## EVAL-017 | Purchase Order | Oakridge Research Labs → LabChem Supply

### Raw Document Text
```
OAKRIDGE RESEARCH LABORATORIES
A Division of Oakridge Scientific Corp
500 Discovery Lane
Research Triangle Park, NC 27709

Purchase Order

PO Number: ORL-PO-7821
Date Issued: 2024-03-20
Required Delivery: 2024-04-03

Supplier:
  LabChem Supply International
  1000 Reagent Way
  St. Louis, MO 63101

Item                                     Qty    Price/Unit    Total
Sodium Hydroxide (ACS, 2.5L)              12     $28.50      $342.00
Hydrochloric Acid (37%, 2.5L)              8     $35.00      $280.00
Ethanol (200 Proof, 4L)                    6     $52.00      $312.00
pH Buffer Set (4,7,10)                    10     $18.75      $187.50
Glass Beakers (250mL, Pk/6)               15     $24.00      $360.00
Pipette Tips (1000µL, Box/1000)           20     $42.00      $840.00

                                  Total:      $2,321.50

Currency: USD
```

### Ground Truth JSON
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

---

## EVAL-018 | Purchase Order | Metro City Council → Urban Fixtures Inc

### Raw Document Text
```
METRO CITY COUNCIL
Department of Public Works
City Hall, 100 Main Street
Metro City, OH 44101

                PURCHASE ORDER

PO Number:       MCC-2024-PW-0052
Date:            January 25, 2024
Delivery Date:   March 15, 2024

Supplier:
  Urban Fixtures Inc
  8800 Municipal Supply Rd
  Columbus, OH 43215

Qty    Item                                 Unit Price    Amount
  15   Park Bench (Recycled Plastic, 6ft)     $685.00   $10,275.00
  30   Waste Receptacle (32 Gal, Steel)       $245.00    $7,350.00
  10   Bike Rack (Wave Style, 7-bike)         $520.00    $5,200.00
  20   Bollard (Removable, Steel)             $189.00    $3,780.00
  50   Tree Grate (4ft Square, Cast Iron)     $310.00   $15,500.00
   8   Picnic Table (ADA, Aluminum)           $925.00    $7,400.00
   4   Flagpole (25ft, Aluminum)            $1,200.00    $4,800.00

                                      Order Total:    $54,305.00

Currency: USD
Requisition approved by City Manager on 01/20/2024.
```

### Ground Truth JSON
```json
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
    {"item_name": "Picnic Table (ADA, Aluminum)", "quantity": 8, "unit_price": 925.00},
    {"item_name": "Flagpole (25ft, Aluminum)", "quantity": 4, "unit_price": 1200.00}
  ]
}
```

---

## EVAL-019 | Purchase Order | Skyline Architecture → BuildRight Materials

### Raw Document Text
```
SKYLINE ARCHITECTURE & DESIGN
350 Blueprint Avenue, Penthouse
Miami, FL 33131
Tel: (305) 555-7200

Purchase Order

PO#: SAD-PO-1147
Date: April 10, 2024
Delivery Required: May 1, 2024

To Supplier:
  BuildRight Materials Corp
  6700 Warehouse District
  Jacksonville, FL 32202

Order Details:
  Qty   Description                          Unit Cost     Total
   40   Acoustic Ceiling Tile (2x4, Box/8)     $62.00    $2,480.00
   20   Glass Partition Panel (4x8ft)         $340.00    $6,800.00
  500   Porcelain Floor Tile (12x24)            $4.85    $2,425.00
   15   Interior Door (Flush, 36x80)          $195.00    $2,925.00
   60   LED Panel Light (2x4, 40W)             $89.00    $5,340.00

                                  PO Total:  $19,970.00

Currency: USD
```

### Ground Truth JSON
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

---

## EVAL-020 | Purchase Order | FreshMart Groceries → Farm Direct Produce

### Raw Document Text
```
FreshMart Groceries Inc
Corporate Procurement Office
2500 Retail Plaza Dr
Charlotte, NC 28202

Purchase Order

PO Number:  FMG-PO-44029
Date:       2024-04-18
Delivery:   2024-04-20

Supplier:
  Farm Direct Produce Co-op
  Route 7, Box 340
  Asheville, NC 28801

Item Ordered                           Qty (Cases)  Unit Price    Total
Organic Strawberries (Flat/8 pints)        60         $24.00    $1,440.00
Organic Blueberries (Flat/12 pints)        40         $36.00    $1,440.00
Heirloom Tomatoes (25lb case)              30         $42.00    $1,260.00
Baby Spinach (3lb bag, Cs/6)               50         $18.00      $900.00
Mixed Salad Greens (2lb bag, Cs/8)         45         $22.00      $990.00
Sweet Corn (Dozen ears, Cs/4)              35         $16.00      $560.00

                              Order Total:    $6,590.00

Currency: USD
Deliver to: FreshMart Distribution Center, Dock 4
```

### Ground Truth JSON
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
