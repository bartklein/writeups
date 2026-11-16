
Daily challenge.
Hint: *Can you clone private decks?*

In the *Community* tab there is a deck posted by admin. After clicking *Clone to My Library* it was cloned and I was able to view it in my *Decks* tab.
In Burp Suite the request that cloned deck was `POST /api/decks/4/clone`. The integer in the request indicates that there might be other decks, that I couldn't see in the *Community* tab, so there were private. I changed it and sent a request `/api/decks/5/clone`. The response was `200` and in the body was a message saying that deck was cloned to my library. I went to *Decks* tab, and there was new deck with the flag.

![](Images/tanuki-013.png)