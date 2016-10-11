
[From API v1 best practices documentation:](https://www.dropbox.com/developers-v1/core/bestpractices)
**Rate limiting**
The API limits the amount of calls your app can make per user. The limits are high enough that any reasonable use of the APIs shouldn't come close to hitting them. Apps that hit the rate limits will receive a 503 error which uses the Retry-After header to indicate exactly when it's okay to start making requests again. If your app uses OAuth 2.0, the error will be a 429 instead. If you keep hitting these limits, contact our developer support team and we'll work with you.

[rate limiting on dropbox developer community board](https://www.dropboxforum.com/hc/en-us/community/posts/210271906-Dropbox-API-rate-limits)