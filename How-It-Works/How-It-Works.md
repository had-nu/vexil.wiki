# How It Works

Detecting secrets is, fundamentally, a signal-to-noise problem. If the tool reports any random string, developers will simply ignore it or disable it. It was possible to resolve this with a *dual approach*: Contextual Regex + Entropy Filter.

1. **Contextual Regex**: We didn't just look for random strings. We looked for known assignment contexts, such as `AWS_SECRET_ACCESS_KEY = "..."`.
2. **Value Regex**: For known and deterministic formats (like RSA keys or Github tokens), the exact structure was mapped.
3. **Shannon Entropy**: For generic secrets (passwords and arbitrary base64 tokens), the value was isolated and a high cryptographic density was required.

### Isolation with `valueRegex`

Why not measure the entropy of the entire line of code? Because long declarations like `const aws_secret_access_key_development_env = "abc"` have their entropy artificially inflated by the syntax text. The primary pattern match was used only for context, and a secondary `valueRegex` was applied to extract *only* the core of the secret. The computational utility of the entropy falls exclusively on this isolated snippet.

### Entropy Examples

| Isolated String | Entropy | Flagged (Threshold 3.5)? | Reason |
|----------------|----------|--------------------------|--------|
| `password123` | ~2.5 | No | Too predictable, high pattern repetition. |
| `a1b2c3d4e5f6` | ~2.6 | No | Hex strings have a maximum entropy ceiling of 4.0; this specific one is short and has low variance. |
| `AKIAIOSFODNN7EXAMPLE` | ~3.8 | Yes | Sufficient entropy + identical formatting to a static AWS access key. |
| `p1_xZ39#kQ!Lc9mB@` | ~4.7 | Yes | High entropy, classic ciphertext behaviour generated cryptographically. |

### The Sequential Alphabet Trap

Configuration mock strings like `abcdefghijklmnopqrstuvwxyz` have high entropy (usually >4.5) due to the absurd fact that there are zero repeated characters. Obviously, they are not environment secrets. The engine addresses this by ignoring purely sequential targets.

### Temporal Risk with Git-Aware Scan (v3.0.0)
Secrets are often deleted in the latest commit but still exist in history. By streaming `git log -p`, Vexil identifies these findings and tags them with `git:commit/<sha>:<path>`.

### Detecting Credential Reuse
The same password reused in multiple configuration files represents a systemic rotation policy violation. Vexil v3.0 detects this by hashing the secret value and cross-referencing findings. If `credential_reuse_detected` is `true` in the JSON report, it signals that the security surface is shared across multiple domains.

### Air-Gap Guard: Bounded Scanning (v2.5.1)
To ensure operational integrity in air-gapped environments, Vexil implements two critical safety bounds:
1. **Memory Bound**: Files larger than **10 MiB** are truncated. Findings from the first 10MB are reported, and a `TruncationError` is logged.
2. **Symlink Guard**: Symlinks are skipped unconditionally to prevent cyclic I/O and potential Denial-of-Service attacks.
