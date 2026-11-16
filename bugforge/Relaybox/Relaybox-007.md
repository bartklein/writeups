
Daily challenge.
Hint: *Regex*

The `POST /api/receipts/check` endpoint is vulnerable to NoSQL injection and allows guessing of shipment code.
I added another JSON to the `code` key - `"$regex":"^RBX-*"`, which allows to guess the rest of the code.
After I obtained the code, I sent request to `POST /api/receipts/open` and response contained the flag.

![](Images/relaybox-007.png)