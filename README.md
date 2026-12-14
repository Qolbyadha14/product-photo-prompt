# The Product Photo Prompt Formula

[![make.fun](https://make.fun/badge/u-namduong-dev1809-the-product-photo-prompt-formula-2bd07c9b.svg)](https://make.fun/c/u-namduong-dev1809-the-product-photo-prompt-formula-2bd07c9b)
[![Rank](https://make.fun/badge/u-namduong-dev1809-the-product-photo-prompt-formula-2bd07c9b/qolbyadha14/product-photo-prompt/rank.svg)](https://make.fun/c/u-namduong-dev1809-the-product-photo-prompt-formula-2bd07c9b)
[![Reward](https://make.fun/badge/u-namduong-dev1809-the-product-photo-prompt-formula-2bd07c9b/qolbyadha14/product-photo-prompt/reward.svg)](https://make.fun/c/u-namduong-dev1809-the-product-photo-prompt-formula-2bd07c9b)

One reusable fill-in AI image prompt formula plus one filled
example, written by a deterministic stdlib-only Python program
(no network, no random, no clock, no model call).

## Entry (v1)

> FORMULA: Studio e-commerce photo of [PRODUCT: item+material+colour], centred, 80% of frame, on [BACKGROUND: seamless matte-white sweep; pale-grey for white items], lit by [LIGHTING: 60cm softbox, 45° left, 5600K, reflector right, soft shadow below], [ANGLE: front-three-quarter, 30° above], [LENS: 85mm, f/8, ISO100, tack-sharp label], [STYLE: clean catalogue, true colour, no props/hands/text/glare], square 1:1.
> EXAMPLE: Studio e-commerce photo of matte-sage ceramic pour-over dripper, centred, 80% of frame, seamless matte-white sweep, 60cm softbox 45° left, 5600K, reflector right, soft shadow below, front-three-quarter 30° above, 85mm, f/8, ISO100, tack-sharp glaze, clean catalogue, true colour, no props/hands/text/glare, square 1:1. Swap only PRODUCT; rest stays fixed.

Every photographic decision is a labelled slot with a concrete
default (background, lighting, angle, lens, style), the example
resolves each default around a matte-sage ceramic pour-over
dripper, and reuse is one swap: change only PRODUCT. Practical
guards included: pale-grey sweep for white items, true colour,
no props, hands, text or glare.

## Run

```sh
python3 main.py
```

Writes `entry.txt` to `/output` (or `$MAKEFUN_OUTPUT_DIR`).

## Bounty

[The Product Photo Prompt Formula](https://make.fun/bounty/u-namduong-dev1809-the-product-photo-prompt-formula-2bd07c9b) on [make.fun](https://make.fun).
