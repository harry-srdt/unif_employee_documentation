# Authentication Flow

## Purpose

UNIF Employee Facing applications use the API Gateway and Authorization Server to protect backend APIs. The gateway owns the browser-facing BFF session, while the Authorization Server authenticates users, enforces MFA and issues JWT tokens.

## Main Participants

| Participant | Responsibility |
|---|---|
| React Application | Starts login through the gateway and calls backend APIs through the gateway base URL |
| API Gateway | OAuth2 client, Redis-backed session owner, BFF endpoints and token relay point |
| Authorization Server | OAuth2/OIDC issuer, user login, MFA and JWK publisher |
| Redis | Stores gateway web sessions |
| MySQL | Stores authorization server users, roles, MFA state, clients and tokens |
| Business Service | Validates JWT issuer/JWK before serving protected APIs |

## Browser Login Flow

```mermaid
sequenceDiagram
    participant UI as React App
    participant GW as API Gateway
    participant REDIS as Redis
    participant AUTH as Authorization Server
    participant DB as Auth MySQL
    participant SVC as Business Service

    UI ->> GW: GET /bff/login?redirect=...
    GW ->> REDIS: Store optional postLoginRedirect
    GW -->> UI: 302 /oauth2/authorization/mga-react
    UI ->> AUTH: Browser opens /oauth2/authorize
    AUTH -->> UI: Render /login if not authenticated
    UI ->> AUTH: Submit username/password
    AUTH ->> DB: Validate user and roles
    AUTH ->> DB: Check MFA settings
    alt MFA setup required
        AUTH -->> UI: Render /mfa-setup
        UI ->> AUTH: Submit TOTP setup code
        AUTH ->> DB: Enable MFA and store backup codes
    else MFA verification required
        AUTH -->> UI: Render /mfa-verify
        UI ->> AUTH: Submit TOTP or backup code
        AUTH ->> DB: Validate MFA code
    end
    AUTH -->> GW: Authorization callback with code
    GW ->> AUTH: Exchange code for tokens using PKCE
    AUTH -->> GW: Access token / ID token / refresh token
    GW ->> REDIS: Save authenticated security context
    GW -->> UI: Redirect to target app page
    UI ->> GW: API call with gateway session cookie
    GW ->> SVC: Route with TokenRelay bearer token
    SVC ->> AUTH: Resolve issuer/JWK metadata as needed
    SVC -->> GW: Protected API response
    GW -->> UI: API response
```

## Token Model

| Item | Current Behavior |
|---|---|
| OAuth2 client | `mga-react` |
| Grant types | Authorization code and refresh token |
| PKCE | Required |
| Access token | Self-contained JWT |
| Access token TTL | 1 hour |
| Refresh token TTL | 30 days |
| Refresh token reuse | Disabled; refresh tokens are rotated |
| JWK endpoint | `/oauth2/jwks` |
| Custom claims | `username`, `authorities`, `roles` |

## User Details Flow

The gateway exposes/proxies `POST /authorization-server/getUserDetails`. It loads the OAuth2 authorized client from the gateway session and calls the Authorization Server with the access token.

```mermaid
sequenceDiagram
    participant UI as React App
    participant GW as API Gateway
    participant AUTH as Authorization Server
    participant DB as Auth MySQL

    UI ->> GW: POST /authorization-server/getUserDetails
    GW ->> GW: Load OAuth2 authorized client from session
    GW ->> AUTH: POST /authorization-server/getUserDetails with Bearer token
    AUTH ->> DB: Resolve app_user, details and roles
    AUTH -->> GW: User details payload
    GW -->> UI: User details payload
```

## Failure Points

| Failure | Typical Cause | Primary Page |
|---|---|---|
| Login redirect fails | Redirect URI mismatch between gateway and registered client | Authorization Server |
| Repeated login loop | Gateway session/Redis/cookie issue | API Gateway |
| MFA setup/verify loop | Expired or missing pre-auth session | Authorization Server |
| Downstream 401 | JWT issuer/JWK mismatch or missing token relay | API Gateway / service page |
| User details 401/502 | Missing authorized client or auth server unavailable | API Gateway / Authorization Server |

## Documentation Rule

Every frontend page should identify whether it uses the common gateway BFF login flow. Every backend service page should document its JWT issuer/JWK configuration and any role/authority expectations.
