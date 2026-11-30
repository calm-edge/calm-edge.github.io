---
{"slug": "bollinger-band-squeeze-explained", "date": "2026-11-30", "minutes": 6,
 "title": "The Bollinger Band squeeze explained: when quiet markets get loud",
 "seo_title": "Bollinger Band squeeze explained: how to read low volatility",
 "description": "What Bollinger Bands measure, how to spot a squeeze step by step, why it warns of a bigger move without telling you the direction, and how traders wait for a breakout, place a stop and size the trade.",
 "faq": [
  ["Does a Bollinger Band squeeze tell you which way price will break?", "No. A squeeze only shows that volatility is unusually low, and low volatility tends to be followed by higher volatility. The direction is decided by the breakout itself, which is why most traders wait for a close outside the bands or outside the range before acting."],
  ["What are the standard Bollinger Band settings?", "The classic settings from John Bollinger are a 20-period simple moving average with bands two standard deviations above and below it. Many traders keep these defaults so their observations stay comparable across markets and timeframes."],
  ["How do you measure how tight the bands are?", "A common way is Bandwidth: the distance between the upper and lower band divided by the middle band. When Bandwidth drops to its lowest reading in roughly the last six months of bars, many traders call it a squeeze."]
 ]}
---
Some of the biggest moves on a chart start from the quietest stretches. Candles get small, price drifts sideways, and the Bollinger Bands pinch together until they look like a narrow tube. That pinch is called the **squeeze**, and it's one of the most popular ideas in volatility trading. It's also easy to misread, because the squeeze tells you something is likely to change, not which way.

## What Bollinger Bands measure

Bollinger Bands, created by John Bollinger in the 1980s, have three lines:

- A **middle band**: a 20-period simple moving average.
- An **upper band**: the middle band plus two standard deviations of price.
- A **lower band**: the middle band minus two standard deviations.

<div class="formula">Upper = SMA(20) + 2 × σ &nbsp;&nbsp; Lower = SMA(20) − 2 × σ</div>

Standard deviation measures how spread out recent closes are. When price swings widely, the bands widen. When price goes quiet, they contract. So the distance between the bands is a live picture of **volatility**.

## What the squeeze is

Volatility tends to move in cycles. Calm periods are often followed by active ones, and active periods by calm ones. A squeeze is the calm part of that cycle made visible: the bands are as narrow as they've been in a long time.

To make "narrow" objective, many traders use **Bandwidth**:

<div class="formula">Bandwidth = (Upper − Lower) ÷ Middle</div>

A classic rule of thumb is to call it a squeeze when Bandwidth falls to its **lowest level in about six months** of bars on the timeframe you trade. Eyeballing works too, but a number keeps you honest.

## How to spot it step by step

1. **Add Bollinger Bands (20, 2)** to your chart and leave the defaults alone.
2. **Look for a stretch where the bands narrow clearly** compared with the recent past, with small candles and overlapping bars.
3. **Mark the range** that price built during the squeeze: the highest high and lowest low of those quiet bars.
4. **Wait.** Nothing has happened yet. The squeeze is a setup, not a signal.

## Why it doesn't give you a direction

This is the part most people skip. A squeeze says volatility is low and likely to expand. Expansion can be up or down, and it's common to see a **head fake**: price pokes out of one side, traps the early traders, then reverses and runs hard the other way.

That's why most squeeze traders let the market show its hand first:

- **A close outside the bands or outside the squeeze range**, not just an intrabar poke.
- **Volume picking up** on the breakout bar, compared with the quiet bars before it.
- **The bands starting to widen** in the breakout direction.

Some traders also check the higher timeframe trend and only take breakouts in that direction, accepting fewer trades in exchange for less noise.

{{app}}

## Where the stop goes

The squeeze range gives you a natural invalidation point. For an upside breakout, a common approach is to place the stop **below the middle band or below the squeeze range**. If price falls back inside the range and keeps going, the breakout idea is wrong.

Because the range was tight, the stop is often close, which makes the trade look attractive. Size it properly anyway: decide your dollar risk first, then let the stop distance decide the position size. The [position size calculator](/tools/position-size-calculator/) does the arithmetic, and the [ATR stop guide](/learn/atr-stop-loss-explained/) shows how to keep the stop wider than normal noise once volatility picks up.

For exits, some traders use a fixed multiple of their risk, measured in [R](/learn/r-multiple-explained/). Others trail the stop along the middle band and exit when price closes back through it, which lets an expansion run while it lasts.

## What can go wrong

- **Head fakes.** The first break is often false. Waiting for a close and a retest filters some of them, at the cost of a worse entry.
- **Squeezes that last.** Low volatility can stay low for a long time, especially before holidays or major news. A squeeze has no timer.
- **News gaps.** Quiet markets before a scheduled announcement can gap straight past your stop. Check the calendar before holding a squeeze trade into a release.
- **Hindsight.** The squeezes that led to big moves are memorable. The ones that fizzled are forgotten. Judge the setup on a full sample, not on the best examples.

## How to test it on your own trades

Before trading the squeeze, check whether it helps on your market and timeframe:

1. Mark the last 30 to 50 squeezes in real-time order, using the same Bandwidth rule each time.
2. For each, note the first close outside the range, whether it held or reversed, and how far price travelled.
3. Record every hypothetical trade in R, using the same entry, stop and exit rules.

If the results only look good on hand-picked charts, the squeeze isn't adding much on its own. If confirmed breakouts show a positive [expectancy](/learn/trading-expectancy-explained/) over a decent sample, it's worth logging live and reviewing trade by trade, with your [maximum drawdown](/learn/max-drawdown-explained/) in view so a run of head fakes doesn't surprise you.

*Educational content, not financial advice.*
