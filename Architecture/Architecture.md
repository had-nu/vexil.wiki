# Architecture

A custom *vertical slice architecture* was adopted for CLI tools in Go, focused on the engine's standard library and firmly separating specialisations by packages.

```text
cmd/
└── vexil/
    └── main.go           # Global CLI: flag parser, pipeline builder and exit codes (-1, 0, 1)
internal/
├── scanner/              # File system abstraction: reading concurrency and bounded reads (10MB)
├── compliance/           # NEW: Mapping findings to ISO27001, NIS2, DORA
├── detector/             # Core path: regex eval, shannon math filter and redactor manipulation
├── reporter/             # Output gateway: converts final listings to plaintext, SARIF or JSON
└── types/                # Passive domain contract: isolated structures for cross-import
```

### v3.0.0 Multidimensional Risk Architecture

The v3.0 release evolves the engine to a multidimensional model:
- **`internal/classifier`**: Implements **Spatial Exposure**. It classifies file paths (e.g., `infra_config`, `test_fixture`) to provide context-aware risk levels.
- **`internal/gitscanner`**: Adds **Temporal Exposure**. Streams git history to detect deleted secrets and previous leaks.
- **ValueHash (internal/detector)**: Adds **Lateral Exposure**. Truncated SHA256 hashes allow detecting credential reuse across files without leaking the secret.

```text
internal/
├── classifier/           # NEW: File path risk classification
├── gitscanner/           # NEW: Git history streaming engine
├── compliance/           # NEW: Compliance enrichment layer (v2.6.0)
├── scanner/              # File system abstraction
├── detector/             # Core path: regex, shannon math, ValueHash
├── reporter/             # Output gateway: JSON, SARIF, Text
└── types/                # Passive domain contract
```
