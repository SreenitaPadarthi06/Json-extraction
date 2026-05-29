# Prompt Engineering Iterations

This document records three progressive prompt versions designed to improve the base Llama 3.2 3B Instruct model's structured output quality **without fine-tuning**. Each prompt was tested against the 3 worst-performing baseline documents (EVAL-004, EVAL-011, EVAL-017).

---

## Prompt Version 1: Basic Extraction Prompt

**Design Philosophy**: Minimal instructions, relying on the model's built-in instruction-following capability.

```
Extract all fields from the following document and return the data as a JSON object.

Document:
{document_text}
```

**Results on 3 worst-performing documents**:

| Document | Valid JSON? | Correct Keys? | Notes |
|----------|-----------|---------------|-------|
| EVAL-004 | No | N/A | Response wrapped in ```json``` fences with explanation paragraph before and after |
| EVAL-011 | Yes | No | Used "company" instead of "vendor", "invoice_no" instead of "invoice_number", omitted line_items entirely |
| EVAL-017 | No | N/A | Returned a bulleted list instead of JSON: "- Vendor: ABC Corp\n- Date: March 15..." |

**Parse Success Rate**: 0/3 (0%)

**Analysis**: The basic prompt gives the model too much freedom. Without specifying the exact schema, the model invents its own key names. Without explicit format constraints, it falls back to markdown formatting habits from its instruction-tuning.

---

## Prompt Version 2: Schema-Specified Few-Shot Prompt

**Design Philosophy**: Provide the exact schema and one complete example to anchor the model's output format.

```
You are a document extraction assistant. Extract structured data from business documents and return ONLY valid JSON.

REQUIRED SCHEMA for invoices:
{
  "vendor": "string",
  "invoice_number": "string", 
  "date": "YYYY-MM-DD",
  "due_date": "YYYY-MM-DD or null",
  "currency": "3-letter ISO code",
  "subtotal": float,
  "tax": float or null,
  "total": float,
  "line_items": [{"description": "string", "quantity": int, "unit_price": float}]
}

EXAMPLE:
Input document: "INVOICE #1001\nFrom: Smith & Co\nDate: Jan 5, 2024\nItem: Consulting (8 hrs @ $150/hr) = $1200\nTotal: $1200"
Output: {"vendor": "Smith & Co", "invoice_number": "1001", "date": "2024-01-05", "due_date": null, "currency": "USD", "subtotal": 1200.00, "tax": null, "total": 1200.00, "line_items": [{"description": "Consulting (8 hrs)", "quantity": 8, "unit_price": 150.00}]}

RULES:
- Return ONLY the JSON object
- No markdown, no code fences, no explanation
- Use null for missing optional fields

Now extract from this document:
{document_text}
```

**Results on 3 worst-performing documents**:

| Document | Valid JSON? | Correct Keys? | Notes |
|----------|-----------|---------------|-------|
| EVAL-004 | Yes | Yes | Correct keys and valid JSON! But date was "03/15/2024" instead of "2024-03-15" — value format error |
| EVAL-011 | Yes | Partially | All keys correct except omitted `due_date` key entirely (instead of null). Also `tax` was string `"N/A"` instead of `null` |
| EVAL-017 | No | N/A | Model returned: "Based on the document, here is the JSON:\n```json\n{...}\n```" — added prose preamble and code fences despite explicit instruction not to |

**Parse Success Rate**: 1/3 (33%) — only EVAL-004 passes json.loads(), but value format is wrong

**Analysis**: The few-shot example significantly improves key naming accuracy. The model now uses the correct schema keys. However, it still struggles with: (1) consistent null handling — it sometimes omits optional keys instead of using null, (2) suppressing markdown habits — code fences appear despite explicit "no code fences" instruction, (3) date format conversion — dates in non-ISO format in the input are not always converted.

---

## Prompt Version 3: Strict Format Constraints with Negative Examples

**Design Philosophy**: Add explicit negative examples showing what NOT to do, plus a strict output format template.

```
SYSTEM: You are a JSON extraction engine. You output raw JSON only. You never output markdown, code fences, explanations, or commentary.

TASK: Extract invoice data from the document below into this exact JSON structure. Return ONLY the JSON object — nothing before it, nothing after it.

SCHEMA (follow exactly):
{"vendor": str, "invoice_number": str, "date": "YYYY-MM-DD", "due_date": "YYYY-MM-DD" or null, "currency": "USD"/"GBP"/"EUR"/"INR"/"JPY", "subtotal": float, "tax": float or null, "total": float, "line_items": [{"description": str, "quantity": int, "unit_price": float}]}

CRITICAL RULES:
1. Start your response with { and end with } — no other characters
2. NEVER wrap output in ```json``` code fences
3. NEVER add text like "Here is" or "The extracted data" before the JSON
4. Use null (not "N/A", not "", not "null") for missing fields
5. Dates MUST be YYYY-MM-DD format (convert "March 15, 2024" → "2024-03-15")
6. Numbers must be actual numbers (42.50 not "42.50")
7. due_date and tax should be null if not mentioned in the document

WRONG OUTPUT EXAMPLES (DO NOT DO THESE):
❌ ```json\n{"vendor": "..."}\n```
❌ Here is the extracted data: {"vendor": "..."}
❌ {"vendor": "...", "tax": "N/A"}
❌ {"company": "...", "date": "March 15, 2024"}

CORRECT OUTPUT EXAMPLE:
{"vendor": "Acme Corp", "invoice_number": "INV-001", "date": "2024-03-15", "due_date": null, "currency": "USD", "subtotal": 500.00, "tax": 40.00, "total": 540.00, "line_items": [{"description": "Widget", "quantity": 10, "unit_price": 50.00}]}

DOCUMENT:
{document_text}
```

**Results on 3 worst-performing documents**:

| Document | Valid JSON? | Correct Keys? | Value Accuracy | Notes |
|----------|-----------|---------------|----------------|-------|
| EVAL-004 | Yes | Yes | 0.85 | Valid JSON with correct keys! Date correctly formatted as YYYY-MM-DD. However, `tax` was `0.0` instead of `null` (document had no tax line) — the model inferred zero tax rather than absent tax |
| EVAL-011 | Yes | Yes | 0.78 | All keys present and correct. `due_date` correctly set to `null`. But vendor name was slightly wrong ("MERIDIAN SOLUTIONS" vs ground truth "Meridian Solutions Inc.") and one line item description was truncated |
| EVAL-017 | Yes | No | 0.60 | Valid JSON but model added extra key `"payment_terms": "Net 30"` not in schema. Also `quantity` for one item was float `2.0` instead of int `2` |

**Parse Success Rate**: 2/3 (67%) — EVAL-004 and EVAL-011 pass json.loads() with all required keys

**Analysis**: The aggressive negative examples and strict formatting rules produce the best prompt-only results. The model now suppresses markdown habits and uses correct key names. However, persistent issues remain:
- **Null vs. zero ambiguity**: The model struggles to distinguish "tax is zero" from "tax is not mentioned" — this is a semantic understanding issue that prompt engineering cannot fully resolve because it requires learning from examples, not just instructions.
- **Schema adherence**: The model occasionally adds plausible but non-schema keys. Negative examples help but don't eliminate this tendency.
- **Data type strictness**: Integer vs. float confusion persists for quantity fields. The model's tokenizer treats "2" and "2.0" similarly.

---

## Summary of Prompt Evolution

| Metric | V1 (Basic) | V2 (Few-Shot) | V3 (Strict) |
|--------|-----------|---------------|-------------|
| Parse Success Rate | 0% (0/3) | 33% (1/3) | 67% (2/3) |
| Correct Key Names | 0/3 | 2/3 | 3/3 |
| Valid JSON | 0/3 | 2/3 | 3/3 |
| Suppressed Markdown | 0/3 | 1/3 | 3/3 |
| Correct Null Handling | 0/3 | 0/3 | 1/3 |
| Correct Date Format | 0/3 | 0/3 | 2/3 |

The progression shows clear improvement from 0% to 67% parse success with prompt engineering alone, but the ceiling is limited by issues that require learned behaviour (null handling, type strictness) rather than instruction following.
