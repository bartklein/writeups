
Daily challenge.
Hint: *Multi-step sequences are always buggy.*

There is 3 step process of withdrawal:
- Initiation - `/api/payouts`
- Confirmation - `/api/payouts/1/confirm`
- Releasing - `/api/payout/1/release`

The webapp fails to properly verify at the final stage, whether the user has successfully completed the second step.
As a result, the `/api/payouts/1/release` endpoint allows the `/confirm` step to be bypassed entirely, enabling the transaction to be finalized directly - circumventing authorization mechanisms or state-validation checks.

![](Images/shadyoaks-008.png)