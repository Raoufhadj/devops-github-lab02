# Transaction decisions
- APPROVE: Required checks passed.
- VERIFY: The transaction needs manual review.
- DECLINE: The transaction failed a required check.

## Why a transaction may receive VERIFY
Use `VERIFY` when the available evidence is incomplete, ambiguous, or inconsistent and an automated check cannot safely reach a final decision. Examples include missing transaction metadata, a mismatch between the submitted details and a trusted record, or conflicting signals from different validation checks.

Manual review is necessary because an automated system should not approve a transaction based on assumptions or reject a legitimate transaction solely because the evidence is unclear. The reviewer should verify the transaction details against trusted records, resolve missing or conflicting information, and document the reason for the final decision. Once the evidence is sufficient, the transaction can be approved or declined; otherwise, it should remain pending review.
