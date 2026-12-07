# G1.39 batch 01
Read six actual JSON files: IAS2 (5), IAS16 (6), IAS38_IAS36 (7), IAS40_IFRS13 (5), IFRS15 (7), IFRS16 (7). Total 37 recorded PASS. IFRS15 uses cases not tests. 21 selected arithmetic recalculations below; remaining 16 not independently recalculated. Some inputs absent (IAS16, IAS40, IFRS15); IAS38 INT01 identity and IMP04 constant are not engine tests. IAS16 INV06 cross-standard test overlaps IAS2 NRV result, not necessarily identical input. Float tolerance 0.00001 for this audit, not production rounding. IAS2 INV-T01 uses reconstructed formula purchase-discount+freight. No source paragraph verification, no browser or engine tests. No original file modified. Remaining 29 JSON files pending. G0 BLOCKED.
```json
[
  {
    "id": 1,
    "expected": 9500,
    "actual": 9500,
    "pass": true
  },
  {
    "id": 2,
    "expected": 1280,
    "actual": 1280,
    "pass": true
  },
  {
    "id": 3,
    "expected": 1440,
    "actual": 1440,
    "pass": true
  },
  {
    "id": 4,
    "expected": 8700,
    "actual": 8700,
    "pass": true
  },
  {
    "id": 5,
    "expected": 1300,
    "actual": 1300,
    "pass": true
  },
  {
    "id": 6,
    "expected": 20000,
    "actual": 20000,
    "pass": true
  },
  {
    "id": 7,
    "expected": 20000,
    "actual": 20000,
    "pass": true
  },
  {
    "id": 8,
    "expected": 15000,
    "actual": 15000,
    "pass": true
  },
  {
    "id": 9,
    "expected": 10000,
    "actual": 10000,
    "pass": true
  },
  {
    "id": 10,
    "expected": 100000,
    "actual": 99999.99999999999,
    "pass": true
  },
  {
    "id": 11,
    "expected": 9000,
    "actual": 9000,
    "pass": true
  },
  {
    "id": 12,
    "expected": 3000,
    "actual": 3000,
    "pass": true
  },
  {
    "id": 13,
    "expected": 50000,
    "actual": 50000,
    "pass": true
  },
  {
    "id": 14,
    "expected": 1500,
    "actual": 1500,
    "pass": true
  },
  {
    "id": 15,
    "expected": 272324.802937,
    "actual": 272324.80293704785,
    "pass": true
  },
  {
    "id": 16,
    "expected": 13616.240147,
    "actual": 13616.240146852393,
    "pass": true
  },
  {
    "id": 17,
    "expected": 185941.043084,
    "actual": 185941.04308390024,
    "pass": true
  },
  {
    "id": 18,
    "expected": 0,
    "actual": 2.9103830456733704e-11,
    "pass": true
  },
  {
    "id": 19,
    "expected": 282324.802937,
    "actual": 282324.80293704785,
    "pass": true
  },
  {
    "id": 20,
    "expected": 94108.267646,
    "actual": 94108.26764568262,
    "pass": true
  },
  {
    "id": 21,
    "expected": 120000,
    "actual": 120000,
    "pass": true
  }
]
```