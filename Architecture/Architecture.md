# Architecture

Vexil uses a custom *vertical slice architecture* in Go, strictly separating concerns while maintaining zero external dependencies—a hard requirement for air-gapped operational integrity.

```text
cmd/
└── vexil/
    └── main.go           # CLI logic: flag parsing, pipeline orchestration, exit code discipline
internal/
├── classifier/           # Spatial Exposure: path-based risk classification
├── compliance/           # Compliance Mapping: ISO27001, NIS2, DORA (v2.6.0)
├── detector/             # Detection Core: dual-class engine (token/credential), entropy, value hashing
├── gitscanner/           # Temporal Exposure: git history streaming
├── scanner/              # I/O System: bounded concurrent file walking
├── reporter/             # Output System: JSON, SARIF, Text
└── types/                # Domain Logic: shared contracts
```

### v3.0.0 Exposure Model

The architecture is built around three dimensions of exposure:
- **Spatial Exposure (`internal/classifier`)**: Understands *where* a finding is (e.g., `infra_config` vs. `test_fixture`) and scales risk accordingly.
- **Temporal Exposure (`internal/gitscanner`)**: Understands *when* a secret was introduced or deleted by streaming the git history.
- **Lateral Exposure (`internal/detector`)**: Uses `ValueHash` (truncated SHA256) to identify credential reuse across the codebase without leaking the secret value itself.

This multidimensional approach allows Vexil to generate high-confidence compliance evidence without ever leaving the local environment or making a network call.
