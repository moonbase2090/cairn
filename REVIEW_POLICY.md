# Review policy

The current Foreman makes the merge and deployment decision. Authority transfers with the role. Anyone can start CI and request review as soon as a change is ready to inspect.

## Choose the smallest useful check

| Change | Before merge |
| --- | --- |
| Copy, docs, examples or formatting with no behavior change | Check the diff and affected links or examples. No separate review. |
| Ordinary reversible fix, feature or refactor | Exercise the changed behavior with a focused test or a short manual check. The Foreman can accept it directly. |
| Sensitive or hard to undo | Get one independent review of the risk and record how to recover. Run review and CI together. |

Use the last row for changes to access, secrets, isolation, private data, destructive migrations, signing, publishing, privileged CI, required checks, review authority or incompatible public contracts. Use it for a production release too. Judge the effect, including executable examples and configuration. A file name, dependency count or label alone never decides risk.

## Keep work moving

- State what changed and how you checked it. A CI link or one observed result is enough. Reuse evidence that still applies. Tests should fail if the behavior breaks. Use a clean machine only when installation, packaging or OS state matters.
- Any available independent peer can review. The Foreman can be that peer on someone else's change. If a reviewer is busy, hand off immediately. For delayed CI, check the failing job or queue and retry infrastructure failures once. Escalate a persistent block to the Foreman and continue unrelated work.
- Fix concrete correctness, privacy, security or data-loss problems before merging. Track polish only when worth doing. Keep review credit for unchanged behavior. Ask a peer to check just the affected part when risk changes or a blocking finding is fixed.
- Use the repository's required checks on the commit being merged. Never count pending or skipped work as a pass. Advisory warnings, optional labels, tickets and formatting of the PR description do not hold a merge.

## Ship safely

- The Foreman verifies the final diff and checks before merging. Never approve your own work. If the Foreman wrote a behavior change, another person or agent checks it first. No force pushes, skipped hooks or protection overrides.
- Keep private data, infrastructure details, attribution trailers and internal tickets out of public text and artifacts. Use the approved PR App and noreply commit identity. Report security issues privately.
- Keep dangerous capabilities opt-in. Add a flag when staged rollout or recovery needs one. Avoid a second PR just to enable an ordinary feature.
- Obtain explicit owner authorization for releases and tags. Verify the version, release checks and signed tag target. Confirm published artifacts and check the deployed behavior.

## Repository details

- Use merge commits.
- Target `develop` for ordinary changes. Release from `develop` to `main`.
