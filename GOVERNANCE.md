# Governance

Tasc is a founder-led open-source project. The founder sets direction, appoints
maintainers in public and resolves disagreements after hearing affected contributors.
A delegated maintainer can decide within their published scope. Anyone can
propose changes, review a patch or challenge a decision with new evidence.

## How decisions are made

- Track concrete work in one issue in its owning repository. Link dependent
  issues instead of copying them. The [roadmap](https://github.com/tasc-run/specs/blob/main/docs/roadmap.md)
  summarizes sequencing. Maintainers explain priority changes on the related issue.
- Propose public contracts and architecture changes through the
  [RFC process](https://github.com/tasc-run/specs/tree/main/rfcs). Document
  alternatives, unresolved concerns and the decision in public. Accepting a
  proposal does not imply that it has shipped.
- Record durable choices in [architecture decision records](https://github.com/tasc-run/specs/tree/main/decisions).
  Link the RFC and consequences. Supersede an earlier decision with a new record
  so readers can trace the original reasoning.

## Review and accountability

Changes proposed by pull request require an approving review from someone other
than the author, including when the founder is the author. If no independent
reviewer is available, the pull request stays open. Maintainers check the
evidence and record the resolution of objections before merging. These are
project rules. Repository settings may vary.

Reserve `good first issue` for bounded tasks with setup instructions, a clear
acceptance check and someone available to help. Mark blocked work with its
dependency. Handle [security reports](SECURITY.md) privately until coordinated disclosure.
