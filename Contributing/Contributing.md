# Contributing

This project is open source and any contribution is welcome.

### How to Submit PRs

1. Fork and clone the repository.
2. Always update to the latest stable Go (1.21+).
3. **New Pattern:** Add the cases in `defaults.go`. *Unfailingly* add a mock in the `TestFalsePositives` test array of something that looks like your token, but is dummy, attesting that your Regex/Entropy works well.
4. Run `go test ./...` and ensure the Code Coverage does not drop (our CI will not approve).
5. The commit pattern must accompany the "boring architecture" style. Use concise and direct descriptions in English about *why* the changes were made.

We invite you to participate in continuous architectural discussions that may be opened in the Issues. We recommend looking at the `good first issue` tag to understand the syntax of the codebase.
