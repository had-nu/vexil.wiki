# CI/CD Integration

The `cicd-secret-detector` was designed with the "Fail-Fast" pipeline in mind. The CLI evaluates everything and returns one of three universal exit codes:
* **0 (Success)**: The parser ran. No secret exceeding the tolerances was found.
* **1 (Failure)**: Improper tokens, passwords or certificates were found. The CI must abort the main branch *immediately*.
* **-1 / Others (Error)**: Filesystem runtime failure, IO permission denied.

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
        run: go install github.com/myorg/cicd-secret-detector/cmd/cicd-secret-detector@latest
      
      - name: Scan Diff for Hardcoded Secrets
        run: cicd-secret-detector scan ./
        
      - name: Parse to JSON downstream (Optional)
        if: failure()
        run: cicd-secret-detector scan ./ --output json > report.json
```

If you need to forward the report to a metrics aggregator or SIEM (like DefectDojo or Splunk), the `--output json` flag emits a traceable payload.
