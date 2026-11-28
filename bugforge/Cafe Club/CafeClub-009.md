
Daily challenge.
Hint: *Can you import some secrets?*

In the profile tab there is *import from URL* feature which allows to import a profile image from URL.
It only accepts http/https protocol, I tried `http://localhost:3000` and it went through. In the response there was a path to uploaded avatar in `.txt` format, I opened it in the browser but it was nothing important. So, I tried `/flag`, `/app/flag`, `/flag.txt` and finally `/admin` worked. After importing an image and sending `POST` `/api/profile/avatar/import` and in the body providing `http://localhost:3000/admin`, and then accessing uploaded file through web browser from the link in the response, I saw response from `cafeclub-admin-api`:
`{"service":"cafeclub-admin-api","version":"1.0","endpoints":["/admin/config","/admin/health"]}`

Next I imported profile image from `http://localhost:3000/admin/config`, and accessed a link provided in the response - there I found the flag for this challenge.

![](Images/cafeclub-009.png)