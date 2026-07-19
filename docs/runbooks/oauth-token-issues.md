# OAuth Token Issues

## Symptoms

OAuth/token issues usually appear as login failures, repeated redirects, `401 Unauthorized`, downstream service authentication failures or user details lookup failures.

## Quick Triage

| Symptom | First Check |
|---|---|
| Browser loops between app and login | Gateway session cookie and Redis session storage |
| Login fails after auth-server callback | Registered client redirect URI and gateway redirect URI |
| Gateway returns 401 for API call | `/bff/auth-status` and browser session cookie |
| Downstream service returns 401 | TokenRelay and service JWT issuer/JWK config |
| `/authorization-server/getUserDetails` returns 401 | Gateway authorized client and bearer token forwarding |
| `/authorization-server/getUserDetails` returns 502 | Authorization Server availability from gateway |
| Token accepted by one service but rejected by another | Resource-server issuer/JWK mismatch in the failing service |

## Check Authorization Server

| Check | Expected Result |
|---|---|
| `http://<auth-host>:9000/login` | Login page renders |
| `http://<auth-host>:9000/oauth2/jwks` | JWK set returns JSON keys |
| `app.issuer-url` | Matches gateway/provider and resource-server issuer configuration |
| `oauth2_registered_client` for `mga-react` | Contains gateway callback redirect URI |
| Token settings | Access token 1 hour, refresh token 30 days, refresh rotation enabled |

## Check API Gateway

| Check | Expected Result |
|---|---|
| `GET /bff/auth-status` | Shows current session authentication status |
| `GET /bff/login` | Redirects to `/oauth2/authorization/mga-react` |
| Redis | Stores gateway session entries under `spring:session` namespace |
| Route config | Target route has `TokenRelay` filter |
| Gateway logs | OAuth2 success/failure and user details proxy logs are visible |

## Check Downstream Services

| Check | Expected Result |
|---|---|
| `spring.security.oauth2.resourceserver.jwt.issuer-uri` | Same issuer as Authorization Server |
| `spring.security.oauth2.resourceserver.jwt.jwk-set-uri` | Points to Authorization Server `/oauth2/jwks` |
| Gateway target | Service route uses correct Eureka `spring.application.name` |
| Roles/authorities | Service expects claims emitted by Authorization Server: `roles` / `authorities` |

## Common Fixes

| Finding | Fix |
|---|---|
| Redirect URI mismatch | Update `oauth2_registered_client.redirect_uris` or gateway/client redirect configuration |
| JWK endpoint unavailable | Start/fix Authorization Server and verify `/oauth2/jwks` |
| Issuer mismatch | Align `app.issuer-url`, gateway provider issuer and service resource-server issuer |
| Missing gateway session | Check Redis, cookies, CORS credentials and frontend origin |
| Missing token relay | Add/restore route-level `TokenRelay` filter |
| User details 404 | Ensure JWT `username` maps to `app_user.username` |
| Auth-admin 403 | Confirm caller sends `X-UNIF-Service-Secret` matching `auth-admin.shared-secret` |

## Escalation Notes

Do not log or paste access tokens, refresh tokens, database passwords, client secrets or auth-admin shared secrets into tickets or documentation. Use masked values and configuration property names.
