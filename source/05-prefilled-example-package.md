# Pre-Filled Example Package (Sample Numbers)

> This file uses sample values from our earlier example. Replace with real rates for production use.

## Example Inputs
- Legacy per-show rate (`PS`): `$400`
- Legacy non-show hourly rate (`HR`): `$30`
- Remaining shows: `22`
- Estimated non-show hours: `10`
- Remaining months: `3`
- Stability premium: `7%`
- Completion bonus (example): `$500`

## Example Calculations
```text
Expected Tour Pay = (400 x 22) + (30 x 10)
                  = 8,800 + 300
                  = 9,100

Monthly Base (before premium) = 9,100 / 3
                              = 3,033.33

Proposed Monthly Base = 3,033.33 x 1.07
                      = 3,245.66
Rounded Monthly Base  = $3,246.00
```

## Example Overage Settings
- Extra show rate: `$440` per show (1.10 x legacy show rate)
- Extra non-show hourly rate: `$30` per hour above included hours
- True-up: compare monthly model vs legacy model on actuals; pay difference if monthly is lower

## Example Term Sheet Snapshot
- Monthly base wage: `$3,246.00` gross per month
- Included scope: `22` shows and `10` non-show hours over term
- Overage: `$440/show` beyond 22 and `$30/hour` beyond 10 non-show hours
- Completion bonus: `$500`
- True-up window: payment within `10` business days after term end

## Example Amendment Values to Drop In
- `[MONTHLY_BASE]`: `$3,246.00`
- `[EXTRA_SHOW_RATE]`: `$440.00`
- `[EXTRA_HOURLY_RATE]`: `$30.00`
- `[BONUS_AMOUNT]`: `$500.00`
- `[EFFECTIVE DATE]`: `[INSERT DATE]`
- `[END DATE]`: `[INSERT DATE]`
- `[STATE]`: `[INSERT STATE]`

## Quick Manager Script (Example Numbers)
"For the final 3 months, your pay moves to a monthly base of `$3,246` gross. This includes the planned 22 shows plus about 10 non-show hours. If we exceed that, you get `$440` per additional show and `$30` per additional non-show hour. At the end, we true-up to make sure you are not below what legacy terms would have paid, and we include a `$500` completion bonus if you finish the term in good standing."

