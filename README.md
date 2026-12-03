# PQ-HTV: historical verification across signature-algorithm retirement

Experimental test cases for witness quorums and suitability policies when a signature algorithm is retired.

- PQ_HTV_D026_Remediation.zip: verifier, signed fixtures (Ed25519, ECDSA, ML-DSA-65), preregistered expectations. Run: `python3 -I src/run26.py --run fixtures out` (65/65 expected).
- PQ-HTV-D026-IA04_Review_Bundle.zip: independent adversarial review (PASS on its stated scope).
- FREEZE*.json: freeze records committed before each run; GitHub commit times are the independent timestamps.

Limits: retirement is simulated by policy and attacker capability by key possession; nothing is cryptographically broken. Not a conformant SCITT, COSE, RFC 9942 or RFC 5698 implementation. No fuzzing or performance testing.

Author: Nicholas Michael Kornoelje (independent researcher)
