# G1.39 batch 02
Six JSON files read: IFRS9 7, IAS19 9, IAS37 7, IAS12 9, IAS21 8, IAS23 8; 48 stored PASS. 26 recalculated using saved inputs and explicit ordinary EOS assumptions (legal source not independently verified). Remaining 22 not rerun. Missing inputs include scenario shortfalls IFRS9, opening DBO IAS19, tax bases IAS12, transaction rates IAS21, provision rollforward IAS37. Boolean PASS records for invalid rates/loan are not proof of rejection by engine. IAS19 statutory benefit is not actuarial DBO. IAS12 illustrative tax not Saudi compliance. IAS23 zero expenditure calculation is boundary arithmetic only. Tolerance 0.00001. No engine or source verification. Cumulative 12/35 files read, 85 stored PASS, 47 recalculated. G0 BLOCKED; no merge/publish/spend.
```json
[
  {
    "standard": "IFRS9",
    "id": "ECL",
    "expected": 9900,
    "actual": 9900,
    "pass": true
  },
  {
    "standard": "IFRS9",
    "id": "adjustment",
    "expected": 3900,
    "actual": 3900,
    "pass": true
  },
  {
    "standard": "IFRS9",
    "id": "net",
    "expected": 190100,
    "actual": 190100,
    "pass": true
  },
  {
    "standard": "IFRS9",
    "id": "PV",
    "expected": 90909.090909,
    "actual": 90909.0909090909,
    "pass": true
  },
  {
    "standard": "IFRS9",
    "id": "interest",
    "expected": 9090.909091,
    "actual": 9090.90909090909,
    "pass": true
  },
  {
    "standard": "IFRS9",
    "id": "maturity",
    "expected": 110000,
    "actual": 110000,
    "pass": true
  },
  {
    "standard": "IAS19",
    "id": "full5",
    "expected": 25000,
    "actual": 25000,
    "pass": true
  },
  {
    "standard": "IAS19",
    "id": "full7",
    "expected": 45000,
    "actual": 45000,
    "pass": true
  },
  {
    "standard": "IAS19",
    "id": "fraction",
    "expected": 30000,
    "actual": 30000,
    "pass": true
  },
  {
    "standard": "IAS19",
    "id": "resign2",
    "expected": 3333.3333333333335,
    "actual": 3333.3333333333335,
    "pass": true
  },
  {
    "standard": "IAS19",
    "id": "resign5",
    "expected": 8333.333333333334,
    "actual": 8333.333333333334,
    "pass": true
  },
  {
    "standard": "IAS19",
    "id": "resign7",
    "expected": 30000,
    "actual": 30000,
    "pass": true
  },
  {
    "standard": "IAS19",
    "id": "resign10",
    "expected": 75000,
    "actual": 75000,
    "pass": true
  },
  {
    "standard": "IAS37",
    "id": "warranty",
    "expected": 40000,
    "actual": 40000,
    "pass": true
  },
  {
    "standard": "IAS37",
    "id": "onerous",
    "expected": 20000,
    "actual": 20000,
    "pass": true
  },
  {
    "standard": "IAS37",
    "id": "PV",
    "expected": 86383.759853,
    "actual": 86383.7598531476,
    "pass": true
  },
  {
    "standard": "IAS37",
    "id": "unwind",
    "expected": 4319.187993,
    "actual": 4319.18799265738,
    "pass": true
  },
  {
    "standard": "IAS12",
    "id": "current tax",
    "expected": 38000,
    "actual": 38000,
    "pass": true
  },
  {
    "standard": "IAS21",
    "id": "translation",
    "expected": 12000,
    "actual": 12000.000000000058,
    "pass": true
  },
  {
    "standard": "IAS23",
    "id": "specific",
    "expected": 65000,
    "actual": 65000,
    "pass": true
  },
  {
    "standard": "IAS23",
    "id": "rate",
    "expected": 0.07,
    "actual": 0.07,
    "pass": true
  },
  {
    "standard": "IAS23",
    "id": "expenditure",
    "expected": 1500000,
    "actual": 1500000,
    "pass": true
  },
  {
    "standard": "IAS23",
    "id": "capitalization",
    "expected": 105000,
    "actual": 105000.00000000001,
    "pass": true
  },
  {
    "standard": "IAS23",
    "id": "ceiling",
    "expected": 210000,
    "actual": 210000,
    "pass": true
  },
  {
    "standard": "IAS23",
    "id": "zero",
    "expected": 0,
    "actual": 0,
    "pass": true
  },
  {
    "standard": "IAS23",
    "id": "six months",
    "expected": 40000,
    "actual": 40000,
    "pass": true
  }
]
```