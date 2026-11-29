# Contributing to Nectar

Every change follows **issue → branch → PR → squash merge → issue closed**.

1. **Issue first.** Use a template (Task, Bug, Decision). Add type, area and priority labels and a milestone.
2. **Branch** `<type>/<issue#>-<slug>`, e.g. `feat/12-pool-tranches`.
3. **PR** titled in conventional-commit style, e.g. `feat(pool): tranche ledgers (#12)`. Fill in the template and include `Closes #12`.
4. **CI green**, then a review, then a **squash merge**. The `Closes #` line closes the issue.
5. Issues are only closed by the merged PR, or with a comment explaining why (duplicate, won't do, superseded).

Contracts: `cargo fmt --check`, `cargo clippy -- -D warnings`, `cargo test` and Scout must pass. After the
`audit-freeze-v2` tag, only audit-remediation PRs are accepted.
