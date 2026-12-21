---
{"slug": "slippage-explained", "date": "2026-12-21", "minutes": 6,
 "title": "Slippage explained: why your stop filled worse than planned, and how to plan for it",
 "seo_title": "Slippage in trading explained: stop orders, news and how to size for it",
 "description": "What slippage is, why stop orders and market orders are exposed to it, how a fast market around news turns a 4-point stop into a bigger loss, and practical ways to plan and size for bad fills.",
 "faq": [
  ["What is slippage in trading?", "Slippage is the difference between the price you expected to trade at and the price you actually got. It happens when the market moves, or the available liquidity runs out, between the moment your order is triggered or sent and the moment it is filled. It can be negative (a worse price) or, less often, positive (a better price)."],
  ["Why did my stop loss fill below my stop price?", "A standard stop order becomes a market order once price touches the stop level. A market order takes the best price available at that moment, not the stop price. If the market gaps or moves fast, as it often does around scheduled news, the next available price can be several ticks or points past your stop."],
  ["Can a stop-limit order prevent slippage?", "A stop-limit order sets the worst price you will accept, so it caps slippage. The trade-off is that in a fast market it may not fill at all, which leaves you holding a losing position with no exit. Many traders accept some slippage on exits because a guaranteed exit matters more than a perfect price."]
 ]}
---
You placed a long with a **4-point stop**. Price hit it, the trade closed, and the loss was **7 points**. Nothing was broken. That gap between the price you planned and the price you got is **slippage**, and every trader who uses stop or market orders meets it sooner or later. This guide explains where it comes from, when it tends to be worst, and how to build it into your risk before it surprises you.

## What slippage actually is

Slippage is the difference between the **expected price** of an order and the **fill price**:

<div class="formula">Slippage = Fill price − Expected price (in the direction that hurts you)</div>

It happens because a market is a queue of resting orders at different prices. When you send an order that has to trade **now**, it takes whatever is resting at the best price. If there isn't enough size there, or the price moves before your order arrives, the rest fills at the next prices in the queue.

Slippage isn't always negative. Occasionally a market order fills at a better price than expected. But on **stops during fast moves**, it is almost always against you, because you are trading in the same direction as everyone else who is rushing for the exit.

## Why stops are exposed

A standard **stop order** is a trigger, not a price guarantee. When price touches the stop level, the order becomes a **market order** and fills at the best available price at that moment.

In a calm market the next price is usually one tick away, so the slippage is tiny. In a fast market the next traded price can be much further away. Using the example above:

- Entry **long** with the stop **4 points** below.
- A scheduled data release makes price jump straight through the stop.
- The stop triggers and the market order fills **3 points** past it.
- Planned risk: **4 points**. Actual loss: **4 + 3 = 7 points**.

On a futures contract the points convert to dollars with the contract's point value. On a micro contract worth $5 per point, 4 points is $20 of planned risk per contract and 7 points is $35. Multiply by your size and the difference adds up quickly.

{{app}}

## When slippage tends to be worst

- **Scheduled news.** Economic releases, central bank decisions and earnings can make the order book thin out just before the number, and price can jump several levels in a second.
- **Opens and gaps.** If a market opens far from the previous close, a stop that sat in between fills at the open price, not at the stop.
- **Thin hours and thin markets.** Overnight sessions, holidays and less liquid contracts have fewer resting orders, so the same order size moves further through the queue.
- **Large size.** A big market order can consume several price levels on its own.

## Market, stop and stop-limit orders

- **Market order:** fills immediately at the best available prices. Certain fill, uncertain price.
- **Stop order:** becomes a market order at the trigger. Same trade-off once triggered.
- **Limit order:** fills only at your price or better. Certain price, uncertain fill.
- **Stop-limit order:** becomes a limit order at the trigger. It caps slippage but may **not fill at all** if price runs past the limit, which can leave a losing position open.

For exits, many traders prefer a plain stop because getting out matters more than the exact price. For entries, a limit order avoids paying up in a fast move, at the cost of sometimes missing the trade.

## How to plan for it

1. **Know the calendar.** Check the economic calendar before the session and decide in advance whether you are flat, reduced or holding through each release.
2. **Trade liquid hours.** The same setup tends to fill better when the main session is open and volume is high.
3. **Size for a bad fill.** If your rule is to risk a fixed amount per trade, calculate size with a few extra ticks added to the stop distance. The [position size calculator](/tools/position-size-calculator/) makes this quick.
4. **Log the expected and the actual price.** Record both for every exit. After a few weeks you'll know your real average slippage, and whether it's concentrated around certain times or setups.
5. **Measure results in R using the actual fill.** A 1R planned loss that became 1.75R is information. [R multiples](/learn/r-multiple-explained/) only tell the truth if they use real fills.

## Why it matters for your stats

Slippage quietly changes your numbers. A strategy with a small edge can lose it entirely once realistic fills are applied, which is why backtests that assume perfect fills at the stop often look better than live results. If you trade a prop account, slippage on a news spike can also be the difference between staying inside a [trailing drawdown](/learn/prop-firm-trailing-drawdown-explained/) and breaching it.

Recalculate your [expectancy](/learn/trading-expectancy-explained/) with the fills you actually got, not the ones you planned. A stop limits the loss. It can't fix the price.

*Educational content, not financial advice.*
