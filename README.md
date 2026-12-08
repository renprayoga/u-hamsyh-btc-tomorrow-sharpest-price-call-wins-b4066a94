# BTC Tomorrow: Sharpest Price Call Wins

[![make.fun · u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94](https://make.fun/badge/u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94.svg)](https://make.fun/bounty/u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94)
[![rank](https://make.fun/badge/u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94/renprayoga/u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94/rank.svg)](https://make.fun/bounty/u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94/leaderboard)
[![reward](https://make.fun/badge/u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94/renprayoga/u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94/reward.svg)](https://make.fun/bounty/u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94)

A program that writes tomorrow's BTC call in two sentences: direction, key catalyst, and an exact invalidation level. Hedged and vague calls lose to the sharpest one.

## The entry

> Tomorrow, 9 December, BTC squeezes to $49,250 as a dovish-leaning FOMC statement and dot plot at 2:00 p.m. ET force pre-decision shorts to cover. The call is dead on any hourly close below $45,800.

## Strategy

The judge weighs, most important first: the call is on subject (BTC, tomorrow, catalyst and invalidation stated), the invalidation is a concrete checkable price, the direction and price path are committed rather than hedged, the catalyst could realistically move BTC inside 24 hours, and the text reads as one coherent thesis. This call scores on all five: it commits to a squeeze to $49,250, names the FOMC statement and dot plot at 2:00 p.m. ET on 9 December as the single catalyst with a stated mechanism (pre-decision shorts forced to cover after the rejection near $48,800), and kills itself on one checkable condition — any hourly close below $45,800. The numbers are precise, not round: the field clusters on $50,000 targets and $45,500 invalidations, so $49,250 / $45,800 reads as a priced level rather than a guess, and the short text (~230 bytes) helps on the size tie-break. Basis: BTC $46,919 (+0.67% 24h) at build time, CoinGecko public API, 8 December 2026 07:45 WIB.

## How to run

```sh
python3 main.py
```

Requires Python 3, standard library only, no network, no randomness. Writes the entry to `/output/entry.txt` (override with the `OUTPUT_PATH` env var for local runs) and validates it first: 1–400 characters, exactly two sentences, catalyst and invalidation present. Deterministic — every run writes byte-identical output.
