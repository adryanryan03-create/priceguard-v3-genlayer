# PriceGuard v3 — Deviation History & Per-Asset Stats (Milestone)

Milestone upgrade of PriceGuard (cross-venue price deviation attestation for
the Polyester testnet DEX vs Kraken, deterministic bps core, 48h challenge
lifecycle). v3 adds a per-asset deviation history: every attestation is
indexed by asset, and anyone can read deterministic aggregates —
`get_asset_stats` (checks, inside-band / flagged / extraction-failed counts,
max and last deviation) and `get_deviation_series` (full time series) —
computed in contract code from stored records, no LLM involved.

## Live deployment (StudioNet)

- Contract: `0x10f275BaeE9c787DF08C2cd6F97F268c079Cbd96`
- Explorer: https://explorer-studio.genlayer.com/address/0x10f275BaeE9c787DF08C2cd6F97F268c079Cbd96
- Previous version (accepted Project): https://github.com/adryanryan03-create/priceguard-genlayer
