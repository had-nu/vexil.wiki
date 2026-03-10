# Architecture

A custom *vertical slice architecture* was adopted for CLI tools in Go, focused on the engine's standard library and firmly separating specialisations by packages.

```text
cmd/
└── cicd-secret-detector/
    └── main.go           # Global CLI: flag parser, pipeline builder and exit codes (-1, 0, 1)
internal/
├── scanner/              # File system abstraction: reading concurrency, vendor/ restriction, max bytes
├── detector/             # Core path: regex eval, shannon math filter and redactor manipulation
├── reporter/             # Output gateway: converts final listings to plaintext, github actions warning or JSON
└── types/                # Passive domain contract: isolated structures for cross-import
```

### Component Flow

1. **`main`**: Reads environment definitions and passes them to the initialisation interface.
2. **`scanner`**: Crawls the entire workspace distributing the global work via Goroutines to partial atomic buffers, discarding raw binaries.
3. **`detector`**: Analyses line by line, instantiating the Patterns. If `context` matches, it extracts the `value`, checks entropy. Reaching the *trigger-level*, it dispatches a fleshed-out `Finding` model.
4. **`reporter`**: Drains the entire stream of Findings from the project, composing readable reports or JSON-structs for upstream downstream CI.

### The `types` Contract

Following native Go conventions, shared models (such as `Pattern` and `Finding`) were isolated in `internal/types`. This creates the foundation that `detector` and `reporter` can share instances without triggering the dangerous scenario of refactoring loops by *circular imports*.
