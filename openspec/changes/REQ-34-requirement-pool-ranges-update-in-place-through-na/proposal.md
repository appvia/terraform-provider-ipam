# REQ-34 Pool ranges update in place through named ranges

## Who is affected

Platform teams that manage Terraform `ipam_pool` root pools whose address space changes over time.

## Outcome

Terraform users can add, remove an unused range, rename or change a range on an existing root pool in place, with pool identity and allocations preserved. Removing a range that contains used address space reports `range-in-use`, performs no replacement and leaves state unchanged. Existing Terraform state upgrades to named ranges without replacement. Child-pool named range changes are rejected at planning time without replacement.

## Success measure

- AC-16, AC-17, AC-23, AC-25, AC-31, AC-32, AC-36 and AC-37 pass.
- Unused-range removals reconcile in place; used-range removals report `range-in-use` with no replacement or state change.
- FR-13, FR-26, FR-27 and FR-29 (Terraform part) pass.
- NFR-3 and NFR-7 hold across 100 deterministic cases.

## Constraints

- Use a released `github.com/appvia/ipam` version containing named ranges, `UpdatePoolRanges`, range migration and the default-name helper.
- Derive state-upgrade names with the library migration helper.
- Preserve the flat CIDR set as computed output after named ranges are introduced.
- Reject child-pool named range changes at plan time with no replacement or state change.
- Match the library and CLI accepted/rejected outcomes and failure categories for equivalent range updates (FR-18, AC-18, AC-19, NFR-2, NFR-5).

## Out of scope

- Library, CLI, storage and migration changes in appvia/ipam#18.
- Child-pool range updates.
- Moving allocations between ranges.

## Assumptions

- ASM-1: Reject child-pool named range changes during planning with no replacement or state change.

## Open questions

No blocking questions.
