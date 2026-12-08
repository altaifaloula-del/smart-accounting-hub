# G1.39 batch03
Read six JSON and six matching MD files. Stored PASS: IFRS3 7, IFRS10 9, IAS28 9, IFRS11 9, IFRS12 8, IAS7 9 = 51. Recalculated 21 using documented inputs; 30 not rerun. IFRS3 and IAS28 lack numeric inputs in both files; IFRS10 group profit and NCI base missing. IFRS12 checklist booleans not engine evidence. IAS7 noncash exclusion requires classification test, not constant. IAS7 CF-E1 paragraph 5 appears misassigned (definition normally paragraph 6); verify authoritative text before correction. IFRS10 CON06 month mismatch October vs September link requires verification. No source text verification. Cumulative 18/35 JSON read, 136 stored PASS, 68 arithmetic recalculations, 68 pending among read. G0 BLOCKED. No original modifications, merge, publish or spend.
```json
[
  {
    "standard": "IFRS10",
    "id": "internal profit",
    "expected": 10000,
    "actual": 10000,
    "pass": true
  },
  {
    "standard": "IFRS10",
    "id": "excess depreciation",
    "expected": 6000,
    "actual": 6000,
    "pass": true
  },
  {
    "standard": "IFRS10",
    "id": "remaining adjustment",
    "expected": 24000,
    "actual": 24000,
    "pass": true
  },
  {
    "standard": "IFRS10",
    "id": "loss of control",
    "expected": 150000,
    "actual": 150000,
    "pass": true
  },
  {
    "standard": "IFRS11",
    "id": "assets",
    "expected": 600000,
    "actual": 600000,
    "pass": true
  },
  {
    "standard": "IFRS11",
    "id": "liabilities",
    "expected": 240000,
    "actual": 240000,
    "pass": true
  },
  {
    "standard": "IFRS11",
    "id": "revenue",
    "expected": 480000,
    "actual": 480000,
    "pass": true
  },
  {
    "standard": "IFRS11",
    "id": "expense",
    "expected": 300000,
    "actual": 300000,
    "pass": true
  },
  {
    "standard": "IFRS11",
    "id": "profit",
    "expected": 180000,
    "actual": 180000,
    "pass": true
  },
  {
    "standard": "IFRS11",
    "id": "JV closing",
    "expected": 660000,
    "actual": 660000,
    "pass": true
  },
  {
    "standard": "IFRS12",
    "id": "net assets",
    "expected": 900000,
    "actual": 900000,
    "pass": true
  },
  {
    "standard": "IFRS12",
    "id": "NCI dividends",
    "expected": 20000,
    "actual": 20000,
    "pass": true
  },
  {
    "standard": "IFRS12",
    "id": "maximum exposure",
    "expected": 450000,
    "actual": 450000,
    "pass": true
  },
  {
    "standard": "IAS7",
    "id": "direct CFO",
    "expected": 150000,
    "actual": 150000,
    "pass": true
  },
  {
    "standard": "IAS7",
    "id": "indirect CFO",
    "expected": 150000,
    "actual": 150000,
    "pass": true
  },
  {
    "standard": "IAS7",
    "id": "methods reconcile",
    "expected": 0,
    "actual": 0,
    "pass": true
  },
  {
    "standard": "IAS7",
    "id": "CFI",
    "expected": -100000,
    "actual": -100000,
    "pass": true
  },
  {
    "standard": "IAS7",
    "id": "CFF",
    "expected": 40000,
    "actual": 40000,
    "pass": true
  },
  {
    "standard": "IAS7",
    "id": "closing cash",
    "expected": 190000,
    "actual": 190000,
    "pass": true
  },
  {
    "standard": "IAS7",
    "id": "debt",
    "expected": 260000,
    "actual": 260000,
    "pass": true
  },
  {
    "standard": "IAS7",
    "id": "FX",
    "expected": 195000,
    "actual": 195000,
    "pass": true
  }
]
```