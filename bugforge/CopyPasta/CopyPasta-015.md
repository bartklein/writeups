
Daily challenge.
Hint: *Is the token valid?*

In publicly available snippets, there is one made by jeremy, named *# Deploy dashboard login (quick smoke test)*. Inside of it credentials to his account were present.
`jeremy:Rel3ase!Deploy2024`
First I sent `POST` request to `/api/login` endpoint with his credentials. The response contained `mfa_token`, so I copied it into `GET /api/snippets` request to get all jeremy's snippets.
The response contained private snippet where the flag was.

![](Images/copypasta-015.png)