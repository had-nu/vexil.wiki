# Detection Patterns

The injectable patterns in the tool. Only mature rules with a minuscule false-positive rate join the master library.

| Pattern Name | Context Regex (Summary) | Entropy Filter? | Justification |
|---|---|---|---|
| AWS Access Key | `(A3T[A-Z0-9]\|AKIA\|AGPA\|AIDA\|AROA)[A-Z0-9]{16}` | No | Locked prefix of the Amazon foundation. False matches are irrelevant. |
| AWS Secret Key | `(?i)aws_secret.*['"][a-zA-Z0-9/+]{40}['"]` | Yes | These are literal 40-position Base64 pieces. The risk of crossing with dummy CA certificates and blowing up pipelines is colossal without Entropy. |
| GitHub Token | `(gh[pousr]_[A-Za-z0-9_]{36,255})` | No | Highly predictable structure implemented in Github v2 key rotation. |
| Generic Secret | `(?i)(password\|secret\|key).*?=.*?['"](.*?)['"]` | Yes | Massive false-positive factor. Entropy must compellingly be above 3.5. |
| RSA Private Key| `-----BEGIN RSA PRIVATE KEY-----` | No | The header by itself is an assertive and conclusive statement. |

### Pattern Injection via Custom Lib

In customized on-premise architectures, the user can add internal *compliance patterns* without forking the original repository. Simply initialize the detection engine by passing a customised slice through `detector.New([]types.Pattern{...})` containing your business rules.
