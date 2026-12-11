# Academy isolated write-safety evidence

Date: 2026-12-12 Asia/Riyadh. Repository: smart-accounting-hub only.

- Main baseline and initial test head A: 1d1813a5516f123d7fc47bb673fb995590cd1205.
- Candidate B (direct descendant with synthetic marker): 8e38af62a83fe582cb0f67ed7c24fbd4f9694755.
- Negative control: update test branch to B with expected_sha=B and force=false while head=A. Connector returned generic Action failed; subsequent read confirmed head=A.
- Positive control: identical target B, expected_sha=A, force=false. Connector returned success=true; subsequent read confirmed test head=B.
- Main was reread and remained A. No production deployment or Muktasab access.
- Conclusion: observed mismatched expected SHA rejection and matching SHA fast-forward acceptance in isolated test; generic error does not identify exact backend cause. This is not a proof of atomic behavior under simultaneous races. Never force or overwrite competing writes. Re-read on conflict and verify new head after each write.
