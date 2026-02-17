## What was the bug?
When `Client.oauth2_token` was provided as a dictionary, the `request` method did not refresh the token or set the `Authorization` header, resulting in API requests being sent without a bearer token.

## Why did it happen?
The implementation only handled `OAuth2Token` instances. When a dictionary was passed instead, the token refresh and header-setting logic was skipped.

## Why does your fix solve it?
The fix treats dictionary-based tokens as requiring refresh, ensuring a valid access token is obtained and the `Authorization` header is consistently set for all requests.

## What’s one realistic edge case not covered?
If a dictionary token is already valid and unexpired, it will still be refreshed even though it could potentially be reused as-is.
