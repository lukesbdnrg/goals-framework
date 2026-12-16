# Personal Ledger Specification
## Version 0.2
### The Immutable Personal Receipt Chain

**Genesis statement**  
FISA Section 702 in America and the UN Special Rapporteur report “Unmasking the Chilling Effects of the Digital Surveillance Ecosystem” —  
Clearly the Panopticon has arrived.  
You don’t own your data.  
You do here.  
Only what you confirm is kept.  
The chain stays on your key.  
Verifiable later, even if the math changes.  
Even if the world changes.

**Brand promise (locked)**  
Only what you confirm is kept.  
The chain stays on your key.  
Verifiable later, even if the math changes.

This document defines the public contract for a personal, confirmable, hash-chained ledger. It is the only durable record of what a person has explicitly decided is true about their own goals, decisions, and progress.

---

## 1. Design Principles

- The receipt is the only durable object.
- Confirmation by the user is the only write path.
- The user’s key is the only root of trust.
- History is append-only and verifiable offline.
- New cryptography can be added without rewriting the past.
- The format is open; the concierge behavior that produces receipts may remain private.

## 2. Canonical Receipt

```json
{
  "receipt_id": "uuid-v4",
  "created_at": "2026-12-16T05:38:00Z",
  "principal": "user",
  "type": "goal_plan | progress | correction | affirmation | nudge_kept | pause | other",
  "goal_ref": "uuid or null",
  "claim": "Short, human-readable statement of what was confirmed",
  "details": {},
  "claim_status": "provisional | confirmed | corrected",
  "confirmation": {
    "required": true,
    "granted": false,
    "method": "explicit_user",
    "at": null
  },
  "evaluation": {
    "passed": false,
    "notes": "Result of achievable + non-harm check"
  },
  "prev_hash": null,
  "content_hash": null,
  "signatures": []
}
```

### Hashing rules
- Canonicalize with RFC 8785 (JSON Canonicalization Scheme).
- Compute SHA-512 over the canonical bytes of the object with the `signatures` array removed (or empty).
- Store as `content_hash` in the form `sha512:<hex>`.
- `prev_hash` is the `content_hash` of the immediately prior receipt in the chain, or `null` for the first.

### Signature rules
- Each entry in `signatures` contains `alg`, `public_key`, and `signature`.
- Recommended initial algorithms: ML-DSA-65 and SLH-DSA (or current NIST equivalents).
- A receipt may carry multiple signatures.
- Adding a new signature never changes `content_hash` or prior links.

## 3. User-Held Key

- Key generation occurs on the user’s device or hardware enclave.
- The private key (or seed) is exportable by the user at any time.
- No provider, cloud, or recovery service holds a usable copy.
- The `details` object may be encrypted under the user’s key; the rest of the receipt (including hashes and signatures) remains in the clear so the chain can be verified without the key.

## 4. Confirmation & Evaluation Gates

### Evaluation (before provisional receipt is shown)
- The proposed claim must be concrete enough to act on.
- It must not conflict with any existing confirmed receipt in a way the user has previously marked as net-negative.
- Failure returns a single explanatory sentence and creates no provisional receipt.

### Confirmation (only path to seal)
- The provisional receipt is presented to the user.
- The user must choose one of: Confirm, Edit, Reject.
- Confirm:
  - Sets `confirmation.granted = true` and records the timestamp.
  - Sets `claim_status = "confirmed"`.
  - Computes and stores `content_hash`.
  - Appends one or more signatures.
  - Links `prev_hash`.
  - Seals the receipt into the chain.
- Edit produces a new provisional receipt and restarts confirmation.
- Reject discards the provisional; nothing is written.

## 5. Proof Export

A confirmed receipt or contiguous chain segment may be exported as:

- Human-readable one-pager (claim, key details, timestamps, verification steps), or
- Canonical JSON plus the signatures array.

Verification requires only the exported data and the public keys. No network call to the original system is needed.

## 6. Re-Anchoring

Re-anchoring adds a fresh signature under a newer algorithm to one or more existing receipts.

- The operation appends to the `signatures` array.
- `content_hash` and `prev_hash` links remain unchanged.
- The user initiates or approves the re-anchor.
- After re-anchoring, the chain is valid under any of the recorded algorithms.

## 7. Chain Rules

- Receipts form a linear hash chain via `prev_hash`.
- Corrections are new receipts of type `correction` that reference the prior receipt; they do not mutate history.
- Pause or abandonment of a goal is recorded as an explicit receipt, not by deletion.
- The chain is the sole source of durable memory for the concierge.

## 8. Brand Language (mandatory on all surfaces)

1. Only what you confirm is kept.
2. The chain stays on your key.
3. Verifiable later, even if the math changes.

These sentences are used verbatim. No synonyms or additional trust claims that dilute them.

## 9. What remains private

The following are outside this specification and may stay proprietary:

- The silent GOALS execution that produces a goal_plan.
- Affirmation phrasing and timing.
- Context-trigger logic.
- Momentum and drift behaviors.
- Any user interface beyond the confirmation choice itself.

## 10. Status

Version 0.2 — Final.  
Published.  
Core invariants (receipt as only durable object, confirmation as only write path, user-held key, offline-verifiable export, re-anchoring without rewrite) are fixed.

**This is the public foundation.**
