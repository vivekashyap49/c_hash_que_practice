# 08 — Stock Trading State-Machine DP

Stock problems are easier when each DP state describes what you are allowed to do after a day.

## 1. Unlimited transactions
When there is no fee or cooldown, add every positive adjacent price difference. This can be solved greedily.

## 2. Transaction fee
Maintain:
- `cash`: maximum profit while not holding stock.
- `hold`: maximum profit while holding stock.

~~~csharp
public int MaxProfit(int[] prices, int fee)
{
    int cash = 0;
    int hold = -prices[0];

    for (int i = 1; i < prices.Length; i++)
    {
        int oldCash = cash;
        cash = Math.Max(cash, hold + prices[i] - fee);
        hold = Math.Max(hold, oldCash - prices[i]);
    }

    return cash;
}
~~~
Time O(n), space O(1). Assumes prices is non-empty.

## 3. Cooldown
Use three states:
- hold: holding a stock after today.
- sold: sold today.
- rest: not holding and not selling today.

Transitions:
- hold = max(oldHold, oldRest - price)
- sold = oldHold + price
- rest = max(oldRest, oldSold)

The next buy can use rest, which enforces the cooldown after selling.

## 4. At most two transactions
Maintain four values:
- buy1, sell1, buy2, sell2.
Update them in order for each price. Initialize buys to a very negative value and sells to zero.

## 5. At most k transactions
Use `buy[t]` and `sell[t]` for transaction counts. If k >= n/2, the limit is non-binding and unlimited-transactions logic applies. Otherwise, update states for each day.

## 6. State-machine checklist
- Does the problem limit transactions?
- Is there a cooldown?
- Is there a transaction fee?
- Can you buy and sell on the same day?
- Does the answer require holding or not holding at the end?
- Are updates based on the previous day or the current update?

## 7. Common bug
Updating `cash` and then using the new cash to update `hold` can accidentally permit same-day transitions. Save old state values before updating.
