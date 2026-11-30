# Backend Architecture

The Python backend is a URL-detection pipeline exposed through FastAPI:

```text
Request -> URL features -> ML + heuristic + HTTPS score
         -> trust/path adjustments -> deterministic rules
         -> uncertainty-aware verdict -> explanation + audit ledger
```

## Scoring and verdict

The base risk is `0.72 * ML probability + 0.23 * heuristic risk +
0.05 * HTTPS risk`. The scoring engine then applies trusted-domain weighting,
obfuscated-path adjustments, and deterministic rule overrides. The response
includes signal values and top reasons to make this hybrid decision
explainable.

The default verdict thresholds are `mid=0.45` and `high=0.90`, with a `0.03`
decision margin. Scores below `0.45` are safe; scores through `0.93` that are
not safe are suspicious; scores strictly above `0.93` are phishing. Model
metadata can override the default values. The response's `risk_level` is a
separate presentation band and does not determine the verdict.

## Audit ledger

Each block contains the SHA-256 digest of canonicalized record fields and the
previous block digest. Verification recomputes the digest chain beginning with
a 64-zero genesis value. The ledger retains up to 50 blocks and rebuilds the
chain when older records are trimmed, so it is a bounded tamper-evident audit
trail rather than a permanent archive.

See the root [README](../../README.md) for setup and API examples.
