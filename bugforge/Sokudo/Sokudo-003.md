
Daily challenge.
Hint: *Can you find API endpoints on a different path?*

The app uses `/v2/` path when sending and receiving requests. I tried to change it to `/v1/` and server is accepting request.
I checked .js files in the debugger, and I found `/v2/admin/flag` path in the *AdminDashboard.js*. I tried to access it with changed path to `/v1/` but the app still wants to have valid admin token.
I forged JWT token, to look like one from the admin, the payload was:
```
{  
    "id": 1,  
    "username": "admin",  
    "role": "admin",  
    "iat": 1794839007  
}
```
and signing algorithm `none`. Path `/v1/admin/flag` accepted my forged token and I grabbed the flag.

![](Images/sokudo-003.png)