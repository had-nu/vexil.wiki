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

### When to Bypass Entropy

Certain patterns completely ignore the mathematical filter. For example, `-----BEGIN RSA PRIVATE KEY-----` is a dense and fixed format. When we spot this, we know exactly what it is; wasting time checking entropy and risking false negatives would be a design flaw.
