# FlapJax Treasury Outflow Audit — 2026-12-09 COT (UTC-5)

Independent on-chain audit for FlapJax Series 3 task Q118 (Taskmarket TSK-P0BQJJQS).
Audit only; no token promotion. All figures re-checkable on BscScan or any public BSC node.

- Token: FLAPJAX `0x90c8889f428F9Ebb77BB8f15CAD3a50a9aC680df` (18 decimals)
- Treasury: `0x7C34E9e21eE28A49Ff0b84B61774119E6633359f`
- Day window: 2026-12-09 00:00:00–23:59:59 COT (UTC-5) = 2026-12-09 05:00:00 UTC to 2026-12-10 04:59:59 UTC
- First block of day: **138278882** (2026-12-09 05:00:00 UTC)
- Last block of day: **138470760** (2026-12-10 04:59:59 UTC)
- Method: `eth_getLogs` over every block in range (500-block chunks, public BSC RPC), Transfer events from treasury; first-BNB-funder found by archive `eth_getBalance` binary search to first non-zero balance block, then the direct BNB transfer in that block.

## Every FLAPJAX transfer out of the treasury that day (4 total)

| # | Block | Time COT (UTC-5) | Tx hash | Recipient | Amount FLAPJAX |
|---|---|---|---|---|---|
| 1 | 138310464 | 2026-12-09 03:57:14 | `0x6000dd68be1284db2a704d20450aa4b920e154e659edf7aa93afe9ec1b60153d` | `0xaf7f0f0fe64e4304a6e48f89b714b21746f0c0f6` | 25,000 |
| 2 | 138310486 | 2026-12-09 03:57:24 | `0x228fb5d5351c7d164b8b8ce2ec697ba8700e06f90f6f5ed60ec6ae2f0f54ab0c` | `0xfb200657f7266157a45dfcc6c09690726daa24e6` | 25,000 |
| 3 | 138387731 | 2026-12-09 13:37:03 | `0x5a6c38b80c2a6ea511751a3b001ddeaef827f8983f2a44f75279af421a118d3c` | `0xa15c58e7008fc7a0331cfcc86a28af99fd21b93c` | 25,000 |
| 4 | 138435882 | 2026-12-09 19:38:17 | `0x494d26693997baf2ff429f16115545ca4540ae1d318a11158a23401495884ce2` | `0x97cd18b8bbb629b17675d868259ea84c0a2a5a9c` | 25,000 |

Raw amount each: 25000000000000000000000 (25,000 × 10^18).

**Total sent: 100,000 FLAPJAX. Distinct recipients: 4.**

## First BNB funder per recipient

| Recipient | First BNB tx | Block | Time UTC | Funder | BNB |
|---|---|---|---|---|---|
| `0xaf7f0f0fe64e4304a6e48f89b714b21746f0c0f6` | `0x04edd9211c191e75ffb828bd4c2a70160836723dadc2e6d997a0a7e78c2f3783` | 137527805 | 2026-12-05 07:04:15 | `0x7C34E9e21eE28A49Ff0b84B61774119E6633359f` (the treasury itself) | 0.00003 |
| `0xfb200657f7266157a45dfcc6c09690726daa24e6` | `0xa3d7042983f4f2352b9b8f324414688db10887e2b2b2a125deca9a8bec6624e7` | 126835408 | 2026-10-10 13:25:31 | `0x7C34E9e21eE28A49Ff0b84B61774119E6633359f` (the treasury itself) | 0.0005 |
| `0xa15c58e7008fc7a0331cfcc86a28af99fd21b93c` | `0x9a2aad5e93baea6dbee144b4a9615172a6dd82eddd26007186436a39caa27639` | 132005597 | 2026-11-06 12:04:40 | `0xa5a5491bca93dd4c076e4906e79e7673f4a5a142` | 0.000193009353538407 |
| `0x97cd18b8bbb629b17675d868259ea84c0a2a5a9c` | — | — | — | never funded: BNB balance 0 at day end and now, nonce 0, so no BNB was ever received | 0 |

## Funder groups / implied operators

- **Group A (treasury-funded):** `0xaf7f…0f6` and `0xfb20…a24e6` — both first funded directly by the treasury itself (gas-key style amounts 0.00003 / 0.0005 BNB). Shared first funder = treasury, so by the task's grouping rule they form one group; this is consistent with FlapJax's own gas-key practice and does not by itself prove one operator.
- **Group B:** `0xa15c…1b93c` alone, first funder `0xa5a5491bca93dd4c076e4906e79e7673f4a5a142`, unrelated to treasury or others.
- **Group C:** `0x97cd…a9c` alone, never BNB-funded (cannot move the tokens without gas).

**Implied distinct operators by first-funder grouping: 3 groups for 4 recipients** (2 treasury-funded recipients grouped, 1 independently funded, 1 unfunded). No recipient pair shares a non-treasury first funder.

## Unexplained transfers

None. All 4 transfers are equal 25,000 FLAPJAX payouts; total 100,000 adds up. The only anomaly is recipient `0x97cd…a9c` holding tokens with zero BNB ever received.
