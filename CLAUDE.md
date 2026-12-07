## PR and production routing

At the start of work that may produce a PR, immediately before opening or merging it, and again immediately before dispatching a production deployment, fetch this repository's live route:

```sh
gh variable get AICOUNTLY_RELEASE_ROUTE --repo aicountly/voice-aicountly
```

* `github` — open the primary PR on GitHub. Use this repo's existing GitHub production workflow after its normal approvals. S0 pairs eligible GitHub PRs into private Forgejo.
* `forgejo` — open the primary PR on AICOUNTLY Dev Lab. Use only its approved production workflow. During the dual-forge period confirm the matching GitHub PR and merge receipt.
* `hold`, a missing or unexpected value, or an unreadable result — pause PR merges and production deployments. Retry the lookup. Never fall back to a cached value or infer authority from the clone URL.

If the route changes mid-task, reconcile the existing PR pair and recheck the release status on both platforms before proceeding. Never dispatch a second deployment for a mirrored merge. AICOUNTLY uses single-maintainer review. The owner `aicountly` may author and review the same change. Record the review on the primary PR against its exact head with the line `AIC-OWNER-REVIEW <full commit SHA>`. A new head needs a new review. Preserve each platform's required checks. Only the cutover operator changes the route.
