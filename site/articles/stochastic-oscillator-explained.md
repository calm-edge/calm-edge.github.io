---
{"slug": "stochastic-oscillator-explained", "date": "2026-12-07", "minutes": 6,
 "title": "The stochastic oscillator explained: where the close sits in the range",
 "seo_title": "Stochastic oscillator explained: %K, %D, overbought and oversold",
 "description": "What the stochastic oscillator measures, how %K and %D are calculated, why overbought does not mean sell, and how traders use stochastic crosses in the direction of the trend with a stop and proper sizing.",
 "faq": [
  ["What are the standard stochastic settings?", "The most common settings are 14, 3, 3: a 14-period lookback for %K, %K smoothed over 3 periods (the slow stochastic), and %D as a 3-period moving average of %K. Readings above 80 are usually called overbought and readings below 20 oversold."],
  ["Does an overbought stochastic mean price will fall?", "No. Overbought only means the close is near the top of the recent range. In a strong uptrend the stochastic can stay above 80 for a long time while price keeps rising, so selling every overbought reading tends to fight the trend."],
  ["What is the difference between the stochastic and the RSI?", "Both are momentum oscillators from 0 to 100, but they measure different things. The RSI compares the size of recent up moves with recent down moves. The stochastic measures where the latest close sits inside the high-low range of the lookback period, so it usually reacts faster and gives more signals, including more false ones."]
 ]}
---
Every candle closes somewhere. In a healthy uptrend, closes tend to land near the top of the recent range. When a move runs out of steam, closes start slipping toward the middle, even before price itself turns. The **stochastic oscillator** turns that simple observation into a line between 0 and 100. It's one of the oldest momentum indicators on any charting platform, and one of the easiest to misuse.

## What the stochastic measures

The stochastic oscillator was popularised by George Lane in the 1950s. It answers one question: **where did the latest close land inside the high-low range of the last N bars?**

- A reading of **100** means the close was at the highest high of the lookback.
- A reading of **0** means the close was at the lowest low.
- A reading of **50** means the close sat right in the middle.

It doesn't care how far price moved, only where it closed relative to the range.

## How %K and %D are calculated

The main line is called **%K**. With the classic 14-period lookback:

<div class="formula">%K = (Close − Lowest low of 14) ÷ (Highest high of 14 − Lowest low of 14) × 100</div>

A quick example: if the 14-bar range runs from 100 to 110 and the last close is 108, %K is (108 − 100) ÷ (110 − 100) × 100 = **80**.

The second line, **%D**, is a 3-period simple moving average of %K. It moves more slowly and acts as a signal line.

Most platforms default to the **slow stochastic (14, 3, 3)**: %K is first smoothed over 3 periods, and %D is a 3-period average of that smoothed line. The raw "fast" version is noisier, which is why most traders leave the slow settings alone.

## Overbought and oversold, read correctly

The usual levels are **80** (overbought) and **20** (oversold). The mistake is treating them as sell and buy buttons.

In a strong uptrend, closes keep landing near the top of the range, so the stochastic can sit above 80 for days. Selling every overbought reading means fighting the trend again and again. The same is true for oversold readings in a downtrend.

A more useful way to read the levels:

- **Above 80** means momentum is strong to the upside right now.
- **Below 20** means momentum is strong to the downside right now.
- **Leaving** one of those zones is often more informative than being in it.

## A common way to use it: crosses with the trend

Many traders use the stochastic for timing pullbacks inside a trend rather than for calling tops and bottoms:

1. **Define the trend first**, for example price above a rising 50-period moving average, or a clear sequence of higher highs and higher lows.
2. **Wait for a pullback** that pushes the stochastic below 20 while the trend is still intact.
3. **Look for %K crossing back above %D** and the lines climbing out of the oversold zone.
4. **Enter on confirmation**, such as a candle closing above the previous bar's high, rather than on the cross alone.

The mirror version works for downtrends: rallies that push the stochastic above 80, then a cross down out of the zone.

{{app}}

## Where the stop goes

The pullback gives you a natural invalidation point: a common choice is **below the pullback's swing low** for a long trade. If price breaks that low, the pullback has become something bigger and the idea is wrong.

Decide your dollar risk first and let the stop distance decide the size. The [position size calculator](/tools/position-size-calculator/) does the arithmetic, and the [ATR stop guide](/learn/atr-stop-loss-explained/) helps keep the stop outside normal noise. Many traders measure the exit in [R multiples](/learn/r-multiple-explained/), for example a target at 2R, or trail the stop under each new swing low.

## What can go wrong

- **Choppy markets.** In a sideways range with no trend, %K and %D cross constantly. Each cross looks like a signal and most go nowhere.
- **Embedded readings.** In strong trends the oscillator can stay pinned near 100 or 0, and counter-trend signals keep failing.
- **Too many settings.** Changing the lookback until past charts look perfect is curve fitting. Pick one setting and test it.
- **Divergence overload.** Like the [RSI](/learn/rsi-divergence-explained/), the stochastic shows divergences, but in a trend they can appear several times before anything turns.

## How to test it on your own trades

1. Pick one market, one timeframe and one rule set, for example the trend filter and cross rule above.
2. Scroll back and mark every signal in real-time order, including the ugly ones.
3. Record each hypothetical trade in R with the same entry, stop and exit.

After 30 to 50 signals you'll know whether the rule has a positive [expectancy](/learn/trading-expectancy-explained/) on your market or only looks good on hand-picked examples. If it holds up, trade it small, log every trade, and compare live results with the test.

*Educational content, not financial advice.*
