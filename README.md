# Crypto Tamagotchi (PoC)

This PoC is live and wired to AppsFun on Sepolia.

- Repo: https://github.com/numbergroup/crypto-tamagotchi (private)
- Core loop: health decays → “Feed” executes `quote → swapExactETHForTokens(0.001 ETH)` → evolution tiers from `balanceOf`

## Sepolia contracts (known-good)
- AppsFun: `0xfffFFffFfC46005C01b7a9022FD7D689463d8C39`
- FeeHolder: `0xe50D2949a4E8939813A4d65E7FF12c2d28b294bB`

## Pet token (PET)
- PET token: `0x212d6133ab8E4279c5cBA5Fb2fBDF195Ae3c4E65`
- Pair: `0xa63F7A0418Dcb36dE2D88f0a7A958540A2430446`

## Quick run
See that repo’s README. This folder exists to keep the launches index complete.
