# 0004. Separate hash domains for Merkle leaves and nodes

Date: 2026-12-24
Status: accepted — implemented 2026-12-24, amends the tree formula in
[0003](0003-per-attendee-claim-codes.md)

## Context

ADR 0003 used `SHA-256(code)` both as the value a claim presents and as the
leaf stored in the tree, and hashed leaves and inner nodes the same way. A
proof is public once its claim is submitted, and its first element is a
neighbour's leaf. So after one honest claim, anyone could:

- present the neighbour's leaf as their own claim, taking that attendee's
  place and leaving them with `ClaimCodeUsed`; or
- present an inner node as if it were a leaf, with a shorter proof.

Neither needs a claim code. Both spend a place against `max_claims`.

## Decision

Put a one-byte tag in front of what is hashed, and hash the presented value
once more to get the leaf:

- **Presented value**: `leaf_hash = SHA-256(code)`, unchanged.
- **Leaf node**: `SHA-256(0x00 || leaf_hash)`.
- **Inner node**: `SHA-256(0x01 || min(a, b) || max(a, b))`.

Proofs now carry only leaf nodes and inner nodes, and no `leaf_hash` can be
recovered from either. The spent-leaf record stays keyed on `leaf_hash`. The
entrypoints, argument types, errors and events do not change.

## Consequences

- **Easy:** the raw code still never enters a transaction, and tickets keep
  their format and length.
- **Hard / accepted:** roots built with the old formula do not verify. The
  contract at the address in
  [TESTNET_DEMONSTRATION.md](../TESTNET_DEMONSTRATION.md) runs the old formula
  until a maintainer redeploys it, and `eventbadges-app` must build trees with
  the formula of the contract it points at.
- **Not fixed:** a leaked code still works for whoever holds it first, as ADR
  0003 records.
