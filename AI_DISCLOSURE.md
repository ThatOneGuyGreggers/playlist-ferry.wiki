# AI usage disclosure

AI-assisted development has been a substantial part of Playlist Ferry. This page describes that use plainly so contributors and users can judge the project with the right context.

## Where AI was used

Under human direction, AI coding assistants contributed to:

- SwiftUI and Python implementation.
- Test design and regression coverage.
- Bug diagnosis and fixes.
- Build, packaging, and GitHub release automation.
- Documentation, screenshots, release notes, and Wiki organization.
- Code review and security-oriented reasoning.

The dated [changelog](CHANGELOG) records the disclosed model for each meaningful change when that information was available. Older entries use **Model not disclosed** rather than guessing. Recent work was performed with GPT-5 (Codex) or the exact model recorded in its entry.

## Human role

The project owner chooses features, supplies real-world failures and test cases, approves external actions, and decides what is published. Automated tests and packaging audits verify specific behavior, but neither AI generation nor passing tests guarantee that the software is defect-free.

Some code and documentation have received repeated AI review and practical user testing. That should not be read as a claim that every line has received independent human expert review. The [historical code review](CODE_REVIEW) is preserved for transparency and is clearly separated from current guidance.

## Runtime behavior

Playlist Ferry does not embed an AI model and does not send playlist data to an AI service as part of normal operation. At runtime it uses deterministic application code and the third-party media stack described in [Dependencies and references](DEPENDENCIES_AND_REFERENCES).

AI services used during development may process repository context according to the developer's tool configuration and provider policies. That development-time fact is separate from what the shipped app does on a user's Mac.

## Review expectations

AI-generated changes are treated like any other untrusted contribution: they should be read, scoped, tested, and checked against primary documentation. Maintainers should:

1. Keep changes small enough to review.
2. Add regression tests for fixes where practical.
3. Run the relevant build and test suites.
4. Verify release assets after extraction.
5. Record meaningful work and the model used in the changelog.
6. Avoid claiming certainty where only sample testing exists.

## Reporting concerns

If a passage overstates verification, hides an important limitation, or appears mechanically generated and unclear, open a documentation issue. Clear corrections are welcome regardless of whether the original text came from a person or an AI system.
