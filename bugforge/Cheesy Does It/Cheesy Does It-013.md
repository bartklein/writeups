
Daily challenge.
Hint: *My favourite bug is mass assignment.*

After creating an order, I could view it by sending `GET` request to the `/api/orders/1`.
In the response there are JSON keys `created_at` and `updated_at`, suggesting that there may be a possibility of changing something in order after placing it.
I sent `OPTIONS` request to this endpoint to find out what methods can be used, and the response contains: `GET,HEAD,PUT,PATCH,POST,DELETE`.
I tested `PUT`, `POST`, and `PATCH`, because those are methods that can make changes, and after sending `PATCH` request, I got an error in the response: `"error":"No changes provided"`.
I added `Content-Type: application/json` header, and started testing keys, that I could change.
Finally, I found out that the `total_price` value can be changed.

![](Images/cheesy-013.png)