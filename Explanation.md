## What was the bug?
When `Client.oauth2_token` was a dict, the `request` method did not refresh the token or set the `Authorization` header, so API requests missed the bearer token.

## Why did it happen?
The code only handled `OAuth2Token` objects and ignored dicts, so the header logic was skipped for dict tokens.

## Why does your fix solve it?
The fix treats dict tokens as expired/missing, forcing a refresh and ensuring the header is set for all API requests.

## What’s one realistic edge case not covered?
If a dict token is valid and not expired, it will still be refreshed, even if it could be used as-is.