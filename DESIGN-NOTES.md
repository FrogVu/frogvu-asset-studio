# Ecosystem learning and demo

This independent, dependency-free prototype takes workflow inspiration from established Solana developer tools. No upstream code is copied.

| Source | Existing strength | Design lesson |
| --- | --- | --- |
| [Metaplex CLI](https://github.com/metaplex-foundation/cli) | Asset workflows and validation | Present errors with fixes before publication; preserve original inputs. |
| [Metaboss](https://github.com/samuelvanderwaal/metaboss) | Metadata decoding and snapshot tools | Provide repeatable local integrity snapshots with change/missing/new checks in a browser. |
| [Metaplex Core](https://github.com/metaplex-foundation/mpl-core) | On-chain asset protocol and SDK | Use official off-chain metadata guidance, avoid unsupported on-chain claims. |
| [Solana Radar winners](https://solana.com/news/solana-radar-winners) | Workflow-oriented developer tools | Make repeatable runbooks and understandable failure evidence visible. |

These are design lessons, not claims of feature parity or endorsement.

## 90-second demo

- 0–12s: explain why metadata and media preflight matters before publication, with no wallet.
- 12–28s: load the 12 synthetic records; show two intended errors and ten records needing review.
- 28–42s: inspect the grouped fix queue and repeated asset fingerprint.
- 42–61s: export and re-import a trusted manifest; modify a local fixture or metadata field, reload and detect the changed digest. Tests cover additions/deletions.
- 61–75s: export candidate groups, differentiate local references, public URIs and blockers.
- 75–90s: optional read-only official Core devnet program check, clarify it is not NFT verification; show tests and next milestone.

## Roadmap

- Browser visual and keyboard/screen-reader testing; full image decoding, expanded schema checks.
- Optional public URI availability check with explicit consent; read-only public asset lookup using official SDK and test fixtures.
- Creator usability pilot; measure time saved and false positives; publish reproducible demo evidence.

No transaction, minting, token issuance or wallet interaction is required to evaluate the prototype.
