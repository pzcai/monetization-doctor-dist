# monetguard-dist

Public distribution channel for [MonetGuard](https://monetguard-web.vercel.app) — prebuilt binaries only. Source repository is private.

## Install

### Homebrew (macOS, Linux)

```
brew install pzcai/tap/monetguard
```

### One-line install script

```
curl -fsSL https://github.com/pzcai/monetguard-dist/releases/latest/download/install.sh | bash
```

### Manual

See the [latest release](https://github.com/pzcai/monetguard-dist/releases/latest) for tarballs and `SHA256SUMS`.

| Target                       | Asset                                                                      |
| ---------------------------- | -------------------------------------------------------------------------- |
| `aarch64-apple-darwin`       | `monetguard-vX.Y.Z-aarch64-apple-darwin.tar.gz`                            |
| `x86_64-apple-darwin`        | `monetguard-vX.Y.Z-x86_64-apple-darwin.tar.gz`                             |
| `x86_64-unknown-linux-gnu`   | `monetguard-vX.Y.Z-x86_64-unknown-linux-gnu.tar.gz`                        |

Verify with `shasum -a 256 -c SHA256SUMS` (macOS) or `sha256sum -c SHA256SUMS` (Linux).
