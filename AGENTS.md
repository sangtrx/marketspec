# Maintainer and AI-assisted contribution guidance

- The code and tests in this repository define public behavior; verify against the current revision before changing them.
- Use scoped branches and preserve contributor attribution. Review diffs and run the applicable checks from `CONTRIBUTING.md`.
- Keep internal project coordination, private datasets, credentials, infrastructure details and unpublished research outside public files, issues and commit messages.
- Keep event-contract schemas and settlement decisions deterministic, typed, independently verifiable and fail-closed when evidence is incomplete.
- Do not invent settlement evidence, external users, adoption, returns or successful releases.
- Follow `docs/RELEASING.md` for maintainer-controlled releases. A source merge does not establish that a package was published.
