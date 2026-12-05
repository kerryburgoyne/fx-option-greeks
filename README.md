# FX Option Greeks and Scenario Grid

A small Python tool that prices a vanilla FX option using the Garman-Kohlhagen model,
calculates delta, gamma and vega, and runs a spot and volatility scenario grid.

## What it shows
- A 3-month at-the-money GBP/USD call on £1m costs about $20,800 at 8% vol.
- Delta is about 0.52 and vega about $2,500 per vol point.
- A dealer short this option loses about $52,000 if spot rises 5% and vol rises 4 points;
  losses accelerate as spot rises because of gamma.

## Checks
Put-call parity holds, and the formula delta matches a bumped-spot delta.

## Next steps
Add a book of several options, risk reversals and butterflies, and limit checks.

Built as part of my return to market risk, using Python and an AI coding assistant.
