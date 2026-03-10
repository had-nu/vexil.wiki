# Testing

Testing regex and entropy is not optional. The test package holds the isolated responsibility of ensuring that `Vexil` is reliable.

### Category Separation

1. **True Positives (`TestTruePositives`)**: Verifies if legitimate secrets activate the triggers as intended.
2. **False Positives (`TestFalsePositives`)**: Ensures the scanner does not hinder developers by blocking `fake_passwords_in_tests`. At least one test case is required for each viable trap.
3. **Entropy Boundary (`TestEntropyBoundary`)**: Checks the bordering sub-ranges, testing exact density values of `3.49` vs `3.51` to attest that the strict engine threshold is secure.

### How to run locally

In the Go ecosystem:
```bash
go test -v -race -cover ./...
```

### How to write new Tests

If the `Stripe Secret Key` pattern from the previous section is added, a Table-Driven-Test patch must be submitted in `detector_test.go` requiring the precise capture of `sk_live_...` and ensuring that the mock `sk_live_aaabbbccc` is bypassed and rejected due to low entropy.
