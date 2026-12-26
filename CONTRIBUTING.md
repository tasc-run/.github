# Contributing to Tasc

Start with the [contributors and first tasks](https://tasc.run/contributors/), the [roadmap](https://github.com/tasc-run/specs/blob/main/docs/roadmap.md)
and the affected repository’s README. Corrections, reproductions and hardware
observations are useful even when you cannot provide a patch.

1. Search existing issues and [Discussions](https://github.com/tasc-run/.github/discussions).
   Open a focused issue for a reproducible problem or a scoped task. Use the
   [private reporting process](https://github.com/tasc-run/.github/blob/main/SECURITY.md)
   for potential vulnerabilities.
2. For a public interface, protocol or cross-repository design change, start a
   [public RFC](https://github.com/tasc-run/specs/tree/main/rfcs) before implementation.
3. Fork the affected repository, create a branch and follow its development
   instructions. Keep the change focused. Add a regression test for a bug or
   a reproducible check for a documentation or design change.
4. Open a pull request linking the issue or RFC. Include commands, results and
   limitations. Separate host tests from observations on a named board revision.
   Redact private data from logs and screenshots.
5. Request review from someone who did not author the change. Address comments,
   rerun affected checks and wait for independent approval before merging.

Follow the [code of conduct](https://github.com/tasc-run/.github/blob/main/CODE_OF_CONDUCT.md)
and [governance process](https://github.com/tasc-run/.github/blob/main/GOVERNANCE.md).

## Recognition

Each repository has a `CONTRIBUTORS.md` with a first exercise and a snapshot of public GitHub accounts credited for commits. The [project directory](https://tasc.run/contributors/#people) lists each account once. Maintainers [refresh the lists](https://github.com/tasc-run/workspace/blob/main/tools/github/README.md#contributor-credits) during releases.

Testing, design, translation and review also count. To request credit without a commit, link your public contribution in the relevant issue or pull request and give the handle or name you want shown. A maintainer can add an **Acknowledgements** section after the generated credits in that repository’s `CONTRIBUTORS.md`. Ask before naming another person. Leave out email addresses, private reports and device identifiers.

## Licensing contributions

Only submit work you can share under the terms in the target repository’s
README. Original Core code and examples use MPL 2.0. Other original code
and examples use Apache 2.0. Original documentation and specifications use
CC BY 4.0. Code excerpts retain the applicable code license.

CC0 applies only to original metadata in Registry’s `index.json` and
`cartridges/field-notes.json`. Identify third-party material, its source and
terms in the pull request. Preserve existing notices and flag any change to
[reserved brand assets](https://github.com/tasc-run/.github/blob/main/BRAND.md)
for separate rights review.
