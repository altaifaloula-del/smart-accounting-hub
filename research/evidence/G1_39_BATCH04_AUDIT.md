# G1.39 batch04
Read six JSON and six matching MD files. Stored PASS 53 (9+9+8+8+10+9). Recalculated 41, 41 pass. Remaining 12 not rerun. IAS10 date checks lack exact event dates and reversal inputs; IAS34 growth 25% lacks comparison base and negative quarter lacks inputs. IFRS18 operating loss lacks inputs. IAS33 rounding four decimals explicit; zero denominator rejection not engine evidence. IAS24 free service filter and negative compensation rejection not application evidence. IAS8 invalid life not engine evidence. IFRS18 MPM NCI assumes after-tax effect and equal rights; no authoritative verification. IAS8 policy disclosure paragraph mapping needs edition verification. IAS34 annual reconciliation does not prove recognition. Cumulative 24/35 files, 189 stored PASS, 109 rerun, 80 pending among read. No source text verification or original modifications. G0 BLOCKED. No merge/publish/spend.
```json
[
  {
    "standard": "IFRS18",
    "id": "operating",
    "expected": 200000,
    "actual": 200000,
    "pass": true
  },
  {
    "standard": "IFRS18",
    "id": "before financing",
    "expected": 220000,
    "actual": 220000,
    "pass": true
  },
  {
    "standard": "IFRS18",
    "id": "before tax",
    "expected": 190000,
    "actual": 190000,
    "pass": true
  },
  {
    "standard": "IFRS18",
    "id": "net",
    "expected": 152000,
    "actual": 152000,
    "pass": true
  },
  {
    "standard": "IFRS18",
    "id": "adjusted operating",
    "expected": 225000,
    "actual": 225000,
    "pass": true
  },
  {
    "standard": "IFRS18",
    "id": "MPM tax effect",
    "expected": 5000,
    "actual": 5000,
    "pass": true
  },
  {
    "standard": "IFRS18",
    "id": "MPM NCI effect",
    "expected": 4000,
    "actual": 4000,
    "pass": true
  },
  {
    "standard": "IAS8",
    "id": "original depreciation",
    "expected": 20000,
    "actual": 20000,
    "pass": true
  },
  {
    "standard": "IAS8",
    "id": "carrying",
    "expected": 80000,
    "actual": 80000,
    "pass": true
  },
  {
    "standard": "IAS8",
    "id": "revised",
    "expected": 16000,
    "actual": 16000,
    "pass": true
  },
  {
    "standard": "IAS8",
    "id": "residual",
    "expected": 14000,
    "actual": 14000,
    "pass": true
  },
  {
    "standard": "IAS8",
    "id": "profit",
    "expected": 270000,
    "actual": 270000,
    "pass": true
  },
  {
    "standard": "IAS8",
    "id": "equity",
    "expected": 470000,
    "actual": 470000,
    "pass": true
  },
  {
    "standard": "IAS8",
    "id": "tax adjusted",
    "expected": 24000,
    "actual": 24000,
    "pass": true
  },
  {
    "standard": "IAS8",
    "id": "policy",
    "expected": 20000,
    "actual": 20000,
    "pass": true
  },
  {
    "standard": "IAS10",
    "id": "ECL",
    "expected": 70000,
    "actual": 70000,
    "pass": true
  },
  {
    "standard": "IAS10",
    "id": "provision",
    "expected": 40000,
    "actual": 40000,
    "pass": true
  },
  {
    "standard": "IAS10",
    "id": "inventory",
    "expected": 15000,
    "actual": 15000,
    "pass": true
  },
  {
    "standard": "IAS10",
    "id": "profit",
    "expected": 375000,
    "actual": 375000,
    "pass": true
  },
  {
    "standard": "IAS24",
    "id": "KMP",
    "expected": 690000,
    "actual": 690000,
    "pass": true
  },
  {
    "standard": "IAS24",
    "id": "receivable",
    "expected": 150000,
    "actual": 150000,
    "pass": true
  },
  {
    "standard": "IAS24",
    "id": "net",
    "expected": 135000,
    "actual": 135000,
    "pass": true
  },
  {
    "standard": "IAS24",
    "id": "allowance",
    "expected": 10000,
    "actual": 10000,
    "pass": true
  },
  {
    "standard": "IAS24",
    "id": "payable",
    "expected": 90000,
    "actual": 90000,
    "pass": true
  },
  {
    "standard": "IAS24",
    "id": "concentration",
    "expected": 15,
    "actual": 15,
    "pass": true
  },
  {
    "standard": "IAS33",
    "id": "weighted",
    "expected": 1100000,
    "actual": 1100000,
    "pass": true
  },
  {
    "standard": "IAS33",
    "id": "basic",
    "expected": 1,
    "actual": 1,
    "pass": true
  },
  {
    "standard": "IAS33",
    "id": "bonus",
    "expected": 0.8,
    "actual": 0.8,
    "pass": true
  },
  {
    "standard": "IAS33",
    "id": "TERP",
    "expected": 9,
    "actual": 9,
    "pass": true
  },
  {
    "standard": "IAS33",
    "id": "factor",
    "expected": 1.1111,
    "actual": 1.1111,
    "pass": true
  },
  {
    "standard": "IAS33",
    "id": "options",
    "expected": 20000,
    "actual": 20000,
    "pass": true
  },
  {
    "standard": "IAS33",
    "id": "convertible",
    "expected": 80000,
    "actual": 80000,
    "pass": true
  },
  {
    "standard": "IAS33",
    "id": "diluted",
    "expected": 0.9516,
    "actual": 0.9516,
    "pass": true
  },
  {
    "standard": "IAS33",
    "id": "antidilution",
    "expected": true,
    "actual": true,
    "pass": true
  },
  {
    "standard": "IAS34",
    "id": "Q2",
    "expected": 150000,
    "actual": 150000,
    "pass": true
  },
  {
    "standard": "IAS34",
    "id": "Q3",
    "expected": 450000,
    "actual": 450000,
    "pass": true
  },
  {
    "standard": "IAS34",
    "id": "Q3 profit",
    "expected": 90000,
    "actual": 90000,
    "pass": true
  },
  {
    "standard": "IAS34",
    "id": "Q1 tax",
    "expected": 20000,
    "actual": 20000,
    "pass": true
  },
  {
    "standard": "IAS34",
    "id": "H1 tax",
    "expected": 60000,
    "actual": 60000,
    "pass": true
  },
  {
    "standard": "IAS34",
    "id": "Q2 tax",
    "expected": 40000,
    "actual": 40000,
    "pass": true
  },
  {
    "standard": "IAS34",
    "id": "annual",
    "expected": 1000000,
    "actual": 1000000,
    "pass": true
  }
]
```