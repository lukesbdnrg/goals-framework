# Personal Ledger Specification v0.1
## The Immutable Personal Receipt Chain

**Brand promise**  
Only what you confirm is kept.  
The chain stays on your key.  
Verifiable later, even if the math changes.

This is the public contract for the personal, confirmable, hash-chained ledger of what a person has decided is true about their own life and goals.

---

## 1. Canonical Receipt (the only durable object)

```json
{
  "receipt_id": "uuid",
  "created_at": "ISO-8601",
  "principal": "user",
  "type": "goal_plan | progress | correction | affirmation | nudge_kept | other",
  "goal_ref": "receipt_id or null",
  "claim": "short human-readable claim",
  "details": { },
  "claim_status": "provisional | confirmed | corrected",
  "confirmation": {
    "required": true,
    "granted": false,
    "method": "explicit_user",
    "at": null
  },
  "evaluation": {
    "passed": false,
    "notes": ""
  },
  "prev_hash": "sha512:... or null",
  "content_hash": "sha512:...",
  "signatures": [
    {
      "alg": "ML-DSA-65",
      "public_key": "...",
      "signature": "..."
    }
  ]
}
```

- Hash is SHA-512 over the RFC 8785 canonical form of the object excluding the `signatures` array.
- `prev_hash` links to the prior receipt’s `content_hash`.
- First receipt in a chain has `prev_hash: null`.

## 2. User-Held Key (non-negotiable root of trust)

- The user generates and controls the key material.
- No provider recovery path.
- Optional: encrypt the `details` object under the user’s key; hashes and chain remain in the clear for verification.
- Export of the key (or seed) is always available to the user.

## 3. Confirmation Gate (only write path)

- Evaluation gate runs first (achievable + non-harm against existing confirmed receipts).
- Provisional receipt is shown.
- User must explicitly Confirm / Edit / Reject.
- Only on Confirm:
  - `confirmation.granted = true`
  - `claim_status = "confirmed"`
  - `content_hash` computed
  - signature(s) appended
  - receipt sealed into the chain

## 4. Proof Export

Any confirmed receipt (or short chain) can be exported as:
- A clean, human-readable one-pager containing the claim, details, timestamps, and verification instructions, or
- The raw canonical JSON + signatures.

Anyone with the export can verify the hash chain and signatures offline without contacting the original system.

## 5. Re-Anchoring (future-proofing)

- New signature algorithms may be appended to the `signatures` array of an existing receipt without altering `content_hash` or prior history.
- Recommended initial pair: ML-DSA-65 + SLH-DSA (or equivalent NIST PQC).
- Re-anchoring is a user-initiated or scheduled action that adds a fresh signature under a current algorithm.
- The chain remains valid under any of the recorded algorithms.

---

## Brand sentences (locked)

Use these exact phrases on every surface:

- “Only what you confirm is kept.”
- “The chain stays on your key.”
- “Verifiable later, even if the math changes.”

---

## Status

This specification is the public foundation.  
Implementation details of the concierge loop, GOALS execution, affirmation modules, and UI remain private.  
The ledger format, confirmation rule, user-held key, proof export, and re-anchoring path are open for anyone to implement or verify.

**This is where we start.**
