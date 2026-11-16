
Daily challenge.
Hint: *Can you reuse a token?*

During ordering process, I noticed that response to the `/api/payment/validate` request has `payment_token` key. Which is later present in two subsequent request that were made - `POST /api/payment/process` and `POST /api/orders`.
First I tested `/api/payment/process` endpoint and I noticed that `payment_token` is related to paid price. I tried to swap tokens during ordering process, but it didn't work.
I took the last request from the ordering process - `/api/orders`, which has all the information needed for ordering to be successful, entirely skipping payment validation. I sent it to the Repeater (the request must be from already finalized order process) and I sent it again. The response contained flag.

![](Images/cheesy-014.png)