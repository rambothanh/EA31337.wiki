
## Parameters

The EA provides the following basic input parameters.

### Common

The following common parameters are shared across all versions.

-   *Strategy on M(X)* (enum) - Activates the selected strategy on the given timeframe.
-   *Lot size* (float) - Sets a size for each newly opened orders/positions (trading volume).
    Default 0 for auto calculation based on the available account's margin.
-   *Max margin to risk* (float) - Sets percentage of account's margin to risk. When reached, no new orders are opened.
-   *Log level* (enum) - Sets verbosity level of printed/logged messages.
-   *Display EA details on chart* - Whether to print EA's messages on the current chart.
-   *EA's magic number* - Unique number assigned to EA's strategies. Change this when running multiple EAs on the same account.

### Filters (Advanced & Rider)

The following shared parameters are mostly used in *Advanced* and *Rider*.

-   *Signal open filter* (int) - Sets a trading open signal filter for all strategies.

    - 0 - disabled
    - 1 - avoid opening multiple trades in the same strategy's candle
    - 2 - open trades only with the main trend
    - 4 - open trades when price is above pivot point of the current strategy's candle
    - 8 - do not open trades when there are opposite active trades (hedging)
    - 16 - open trades only on candle's peak prices
    - 32 - do not open trades when there are better one already opened in the same direction
    - 64 - do not open trades when account's equity is lower than 1%
    - -64 - do not open trades when account's equity is higher than 1%
    - Note: When combining filters by a sum, AND operation applies. Negative values will negate filter.

-   *Signal close filter* (int) - Sets a trading close signal filter for all strategies.

    - 0 - disabled
    - 1 - avoid closing multiple trades in the same strategy's candle
    - 2 - avoid closing trades in the direction with the main trend
    - 4 - avoid closing trades when price is above pivot point of the current strategy's candle
    - 8 - close trades only when open price is below or above the previous highs/lows
    - 16 - close trades only on candle's peak prices
    - 32 - avoid closing trades when there are better one already opened in the same direction
    - 64 - avoid closing trades when account's equity is not higher than 1%
    - -64 - avoid closing trades when account's equity is not lower than 1%
    - Note: When combining filters by a sum, OR operation applies. Negative values will negate filter.

-   *Signal time filter* (int) - Sets a market hours trading filter for all strategies. When 0, filter is disabled.

    - 0 - disabled
    - 1 - Chicago's trading hours (14-23 GMT)
    - 2 - Frankfurt's trading hours (7-16 GMT)
    - 4 - Hong Kong's trading hours (1-10 GMT)
    - 8 - London's trading hours (8-17 GMT)
    - 16 - New York's trading hours (13-22 GMT)
    - 32 - Sydney's trading hours (22-7 GMT)
    - 64 - Tokyo's trading hours (0-9 GMT)
    - 128 - Wellington's trading hours (22-6 GMT)
    - Note: When combining filters by a sum, OR operation applies. Negative values will negate filter.

-   *Signal strategy filter* (int) - Sets a strategy filter for additional signal verification.

    - 0 - disabled
    - 1 - on multiple signals per timestamp, only first is processed
    - 2 - minute-based strategies can only open trades on confirmed signal from any of hour-based strategies

-   *Signal tick filter* (int) - Sets a tick filter (which ticks should be processed). When 0, filter is disabled.

    - 0 - process all ticks
    - 1 - ticks on every each minute are processed
    - 2 - low and high ticks of the bar are processed
    - 4 - peak prices of each minute are processed
    - 8 - unique ticks are processed (avoid duplicates)
    - 16 - ticks in the middle of the bar/candle
    - 32 - bar open price ticks
    - 64 - every 10th of the bar/candle
    - 128 - process tick on every 10 second
    - Note: When combining filters by a sum, OR operation applies for positive values, AND for negative.

Notes:

- To combine filters, set the sum (e.g. 3 will apply 1 and 2 at once). 
- Signal filters applies to each strategy separately.
- To negate open and close filters, set the negative number instead.

### Tasks (Advanced & Rider)

The following condition-action based tasks parameters are used in *Advanced* and *Rider*.

-   *X: Task's condition* (enum) - Sets a condition to check.
-   *X: Task's to execute* (enum) - Sets an action to execute when the above condition is met.

For example, you can configure a task to close all active trades when EA's equity reaches certain %.

### Advanced specific

The following parameters are *Advanced* specific.

-   *EA's Stops on M(X)* (enum) - Overrides trailing stop method to be controlled by the given strategy for the given timeframe.
-   *Close loss* (float) - Sets a maximum fixed closing loss (in pips) for all open orders
    (not related to stop-loss dynamic values).
-   *Close profit* (float) - Sets a maximum fixed closing profit (in pips) for all open orders
    (not related to take-profit dynamic values).
-   *Close time* (int) - Sets a closing time for all opened orders. When value is positive, the value is set in minutes,
    when negative - in number of bars.

### Rider specific

The following parameters are *Rider* specific.

-   *Stop loss strategy* (enum) - Sets trailing stop method to be controlled by the given strategy.
-   *Stop loss timeframe* (enum) - Sets a timeframe for the selected trailing stop.