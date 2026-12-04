# Brief: Pool ranges update in place through named ranges

**Requirement**: REQ-000031 ([appvia/terraform-provider-ipam#31](https://github.com/appvia/terraform-provider-ipam/issues/31))
**Created**: 2026-12-04
**Status**: Draft

## Problem

Platform teams managing IPAM pools can currently add address space only by replacing a root pool. Terraform marks `ipam_pool.cidrs` as `RequiresReplace`, and replacement fails when the pool has allocations, leaving teams with no supported way to grow or change an exhausted pool.

## Outcome metric

- **OM-1**: Across 100 deterministic root-pool Terraform range changes covering additions, removals, CIDR changes and renames, the provider produces 0 replacements and 0 changes to existing allocation identities.
- **OM-2**: Across 100 deterministic upgrades of pre-named-range root and child pool state, 100% of plans contain 0 replacements and use the library's exact migrated default names.

## Users

- **Platform teams**: Add, remove, change or rename ranges on an existing root pool without replacement while preserving allocations and pool identity.
- **Terraform consumers**: Continue to read a flat CIDR set after named ranges are introduced, while using the named range set for range updates.
- **Operators managing child pools**: Receive a plan-time rejection for unsupported named range changes, with no replacement or state change proposed.

## Constraints

- The provider depends on a released `github.com/appvia/ipam` version that includes named ranges, `UpdatePoolRanges`, range migration and the default-name helper.
- State upgrades must use the library's migration helper and default-name helper so names match library migration exactly.
- Child-pool range changes must be rejected during planning without replacement.
- Removing a range containing used address space must report range-in-use, propose no replacement, perform no reconciliation and leave state unchanged.
- Provider outcomes and failure categories must match the library and CLI for equivalent range updates.
- New provider behavior must preserve existing pool identity and allocations for supported root-pool updates.

## Out of scope

- Library, CLI, storage and migration changes in `appvia/ipam#18`.
- Child-pool range updates.
- Moving allocations between ranges.

## Assumptions *(mandatory; may be empty)*

No assumptions are required for this brief. The Requirement provides the outcome, compatibility behavior, migration source, and out-of-scope boundaries.

## Open questions *(blockers only, at most 3)*

No blocking questions.
