# CI/CD Integration

The `vexil` was designed with the "Fail-Fast" pipeline in mind. The CLI evaluates everything and returns one of four universal exit codes:
* **0 (Clean)**: Scan completed. No secrets were found.
* **1 (Warn)**: Findings exist, but they are below the `--block-at` threshold.
* **2 (Block)**: Findings were detected that meet or exceed the `--block-at` threshold.
* **3 (Error)**: Tool error, filesystem failure, or IO permission denied.

### GitHub Actions Workflow Example

To block a merge if secrets are detected, add this step before lint and build:

```yaml
name: Security Scan PR
on: [pull_request]

jobs:
  scan-secrets:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
        with:
          fetch-depth: 0 # Full analysis
          
      - name: Install Secret Detector
        run: go install github.com/myorg/vexil/cmd/vexil@latest
      
      - name: Scan Diff for Hardcoded Secrets
        run: vexil --block-at High
        
      - name: Parse to JSON downstream (Optional)
        if: failure()
        run: vexil -format json > report.json
```

If you need to forward the report to a metrics aggregator or SIEM (like DefectDojo or Splunk), the `--output json` flag emits a traceable payload.
