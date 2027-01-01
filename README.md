# FrogVu Asset Studio

[![GitHub Actions CI](https://github.com/FrogVu/frogvu-asset-studio/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/FrogVu/frogvu-asset-studio/actions/workflows/test.yml)

[Official FrogVu website](https://frogvu.com/) · [Download v0.2.0 preview](https://github.com/FrogVu/frogvu-asset-studio/releases/tag/v0.2.0) · [Development roadmap](https://github.com/FrogVu/frogvu-asset-studio/issues/1) · [FrogVu project directory](https://github.com/FrogVu/ForexfactoryVietnam)

**Catch incomplete or duplicate NFT metadata before publication.** A local-first, dependency-free browser preflight tool for Solana and Metaplex Core creators. Built as a developer tooling prototype for the 2027 Build Station Winter Challenge.

## What it does

- Loads local metadata JSON and media files without sending them to a server.
- Checks required fields, referenced media, filename ambiguity, image signatures and duplicate asset names/content.
- Groups diagnostic codes with concrete remediation guidance.
- Creates repeatable SHA-256 snapshots of canonical metadata and exact media bytes; compares a trusted prior manifest against the current audit to identify changed, missing and added records.
- Exports a machine-readable evidence report, candidate batch separated into local and public-URI candidates, and individual candidate Metaplex Core off-chain JSON.
- Optionally checks the fixed official Metaplex Core program account on Solana devnet, using one explicit read-only RPC request. No wallet connection, credentials, signing, transaction, minting or token issuance.

## Quickstart

Install Python 3 and use a current browser. From the repository directory:

```sh
python3 -m http.server 8080
```

Open `http://localhost:8080`. Click **Chạy bộ mẫu 12 tài sản** to load the public sample: eight procedurally generated geometric PNGs and twelve synthetic JSON records. Two deliberately fail and ten require review. No real creator artwork, wallet information or token data is distributed.

To audit your own collection, select metadata JSON (individual files or array) and corresponding media together. Keep filenames unique. Export a manifest and keep a trusted copy; compare it against a later audit. The tool does not change original files. Review diagnostics and supply durable public image URLs before considering publication.

## Development

Node.js 22+ is required for tests; there are no npm dependencies. The package is marked private to prevent unintended npm publication.

```sh
npm run check
npm test
```

Local reference run: **21/21 tests passed**. Tests include order-independent snapshots, changed metadata/media, added/deleted records, filename ambiguity, image signature mismatch, malformed records/manifests, remote/local separation and a mocked read-only public program RPC. The workflow runs these tests on pushes and pull requests; no secrets are required. CI status is not claimed before a workflow actually runs. A one-off official devnet RPC response is recorded in `DEVNET-EVIDENCE.json`.

## Hướng dẫn tiếng Việt

1. Mở thư mục dự án, chạy `python3 -m http.server 8080`.
2. Truy cập `http://localhost:8080`, bấm **Chạy bộ mẫu 12 tài sản** hoặc chọn tệp JSON và ảnh riêng.
3. Xem nhóm lỗi/cảnh báo, sửa metadata rồi kiểm tra lại. Xuất SHA-256 manifest để lưu bản gốc đáng tin cậy; nhập manifest cũ để phát hiện thay đổi.
4. Xuất báo cáo hoặc danh sách tài sản ứng viên. Ảnh có đường dẫn cục bộ vẫn cần lưu trữ công khai nếu muốn phát hành NFT. Không cần ví, không mint, không phát sinh giao dịch.

## Scope and limitations

This is an MVP, not an independent security audit, authenticity certificate or publication instruction. Public URI accessibility and persistence are unverified. Hashes identify content relative to a trusted baseline, not copyright or ownership. Matching signatures are only a quick format check, not full media decoding. The program account lookup is not proof of an individual asset, collection, owner or mint. Browser CORS and RPC availability may prevent the optional request; the UI reports unavailable. Browser visual QA remains pending; unit and static HTTP checks are documented separately.

## References and design

- [Metaplex Core metadata JSON](https://www.metaplex.com/docs/smart-contracts/core/json-schema)
- [Preparing Core assets](https://www.metaplex.com/docs/smart-contracts/core-candy-machine/preparing-assets)
- [Core asset account](https://www.metaplex.com/docs/smart-contracts/core/what-is-an-asset)
- [Metaplex official program addresses](https://www.metaplex.com/docs/official-links)
- [Solana getAccountInfo](https://solana.com/developers/docs/rpc/http/getaccountinfo)
- [Design notes and 90-second demo](DESIGN-NOTES.md)

## Source availability

The code is made available for review and evaluation. No open-source software license has been selected yet; public availability is not a grant of redistribution, modification or commercial rights. The sample images are synthetic technical fixtures, not the original FrogVu collection or licensed NFT artwork. The public source package includes no original collection assets. A code license and separate asset terms may be added when the owner explicitly chooses them.
