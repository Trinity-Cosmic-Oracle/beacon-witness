# Trinity Cosmic Entropy Beacon — Public Witness

This public, branch-protected repository records independent hourly head checkpoints for the **Trinity Cosmic Entropy Beacon** (`cosmic-entropy-beacon/v1`).

- **Live Inspector & Zero-Trust Verifier:** https://trinityoracle.dev/beacon
- **Architecture & Boundaries:** https://trinityoracle.dev/architecture
- **Signing Identity (`key_id`):** `ed25519:35990a67d1f6e2a1`
- **Ed25519 Public Key (raw 32-byte base64):** `iExKEdaKdT/WSQ0XHqp+KwBLdzEocJTyIq0sK/8L9Y8=`
- **Public Witness Cutover Head:** Lifetime packet `#79331` (`9d40bab2c073886d502bbc7f548e6776ae15b81ab3168f8dc6b27ae4265d5b87`)
- **Preserved Mainnet Launch Chapter Boundary:** Lifetime packet `#59,478` (`4ccdedf07bc6b337d7f0c7992c7bb1e4a05af8af16e9a7f3b9b35f15bdc3df91`, Dec 3, 2026)

## Strict Security & Allowlist Rules

1. **Zero key material:** This repository never contains private keys, encrypted key backups, ciphertexts, credentials, or internal host details. Encrypted key backups remain strictly in a separate private repository.
2. **Allowlist-only paths:** Only `README.md`, `genesis_handoff.json`, `latest_head.json`, and monthly append-only logs under `checkpoints/YYYY-MM.jsonl` are permitted.
3. **Monotonic append-only history:** `main` is branch-protected against force-pushes and deletion. Checkpoints strictly advance lifetime sequence numbers and never rewrite prior heads.
4. **Two-system separation:** The Cosmic Beacon is a public 60-second signed provenance ledger (`os.urandom` + 7 NOAA SWPC feeds + `cosmic-quantization/v1`). Paid Base and Arbitrum mainnet randomness orders (`TrinityOracleV2` and `TrinityFastLaneV1`) use League of Entropy `drand` quicknet exclusively and never mix Beacon or NOAA telemetry into customer draws.

## Independent Verification

Verify any live or historical packet locally without trusting our server:

```bash
npx @trinity-cosmic-oracle/sdk verify-beacon
npx @trinity-cosmic-oracle/sdk verify-beacon 59478
```
