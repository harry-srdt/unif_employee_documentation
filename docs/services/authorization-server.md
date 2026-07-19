# Authorization Server

## Purpose

The Authorization Server is the central OAuth2/OIDC identity service for the UNIF Employee Facing stack. It authenticates users, handles MFA, issues JWT access tokens, stores OAuth2 clients/authorizations in MySQL and publishes JWK metadata used by the API Gateway and downstream resource services.

## Runtime Details

| Property | Value |
|---|---|
| Service Directory | `Java/authorization-server` |
| Artifact | `oauth2-authz-server` |
| Spring Application Name | `oauth2-authz-server` |
| Port | `9000` |
| Java Version | `21` |
| Spring Boot Version | `3.5.10` |
| Spring Authorization Server Version | `1.3.0` |
| Database | MySQL |
| Login View | Thymeleaf templates |
| MFA | TOTP with backup codes |
| Issuer URL | `http://<auth-host>:9000` |
| JWK Endpoint | `/oauth2/jwks` |

## Technology Stack

| Dependency | Purpose |
|---|---|
| Spring Authorization Server | OAuth2/OIDC authorization server endpoints |
| Spring Security | Form login, API security, logout and password hashing |
| Spring Data JPA | User, role and MFA persistence |
| Spring OAuth2 Resource Server | JWT validation for protected auth-server APIs |
| Thymeleaf | Login, MFA setup and MFA verification pages |
| MySQL Connector/J | MySQL connectivity |
| TOTP library | Time-based MFA code generation/validation |
| ZXing | QR code generation for MFA setup |
| Lombok | Boilerplate reduction |

## Responsibilities

| Responsibility | Description |
|---|---|
| OAuth2 authorization | Serves `/oauth2/authorize` and completes authorization-code flow |
| Token issuing | Issues JWT access tokens, ID tokens and refresh tokens |
| OIDC metadata | Enables OpenID Connect support for the gateway/client flow |
| JWK publishing | Publishes signing keys through `/oauth2/jwks` |
| Client persistence | Loads OAuth2 clients from `oauth2_registered_client` |
| Authorization persistence | Stores OAuth2 grants/tokens in `oauth2_authorization` |
| User authentication | Authenticates users from `app_user` using BCrypt password hashes |
| MFA enforcement | Handles TOTP setup/verification and backup code validation |
| User details | Returns profile/role details to the gateway through `/authorization-server/getUserDetails` |
| Auth admin integration | Provides shared-secret guarded APIs for service-driven user provisioning |

## OAuth2 Endpoints

| Endpoint | Purpose |
|---|---|
| `/oauth2/authorize` | Authorization endpoint |
| `/oauth2/token` | Token endpoint |
| `/oauth2/jwks` | JWK set endpoint |
| `/oauth2/revoke` | Token revocation endpoint |
| `/oauth2/introspect` | Token introspection endpoint |

## Client Configuration

The primary client registration is `mga-react`, used by the API Gateway OAuth2 client configuration.

| Setting | Value/Pattern |
|---|---|
| Client ID | `mga-react` |
| Grant Types | `authorization_code`, `refresh_token` |
| Scopes | `openid`, `profile`, `email`, `offline_access` |
| Client Authentication | `client_secret_basic`, `client_secret_post` |
| PKCE | Required |
| Authorization Consent | Disabled |
| Access Token TTL | 1 hour |
| Refresh Token TTL | 30 days |
| Refresh Token Reuse | Disabled; refresh token rotation enabled |
| Access Token Format | Self-contained JWT |
| ID Token Signature Algorithm | `RS256` |

## JWT Claims

Access tokens are customized with identity and authority claims consumed by downstream services.

| Claim | Purpose |
|---|---|
| `username` | Authenticated principal username |
| `authorities` | Granted authorities from the authenticated user |
| `roles` | Same authority list exposed for role-based consumers |

## Security Filter Chains

| Order | Scope | Purpose |
|---:|---|---|
| 1 | OAuth2 Authorization Server endpoints | Enables OAuth2/OIDC endpoints and JWT resource server support |
| 2 | `/api/**`, `/authorization-server/**` | Protects REST APIs; permits selected login/MFA/auth-admin endpoints |
| 3 | Web login/MFA pages | Handles form login, MFA handoff and logout |

## Public and Protected Paths

| Path | Access |
|---|---|
| `/login` | Public login page |
| `/logout` | Public GET logout route |
| `/mfa-verify`, `/mfa-verify-submit` | Public during pre-auth MFA flow |
| `/mfa-setup`, `/mfa-setup-submit` | Public during pre-auth MFA setup flow |
| `/css/**`, `/js/**`, `/images/**`, `/fonts/**`, `/favicon.ico` | Public static assets |
| `/api/auth/login` | Public REST login |
| `/api/auth/mfa/verify` | Public REST MFA verification |
| `/api/auth-admin/users/**` | Permitted by Spring Security, guarded by `X-UNIF-Service-Secret` in controller |
| `/api/mfa/**` | Currently permitted for testing according to source comments |
| `/authorization-server/**` | Authenticated |
| Other application paths | Authenticated |

## MFA Flow

```mermaid
sequenceDiagram
    participant User
    participant AUTH as Authorization Server
    participant DB as MySQL
    participant GW as API Gateway

    User ->> AUTH: Submit username/password on /login
    AUTH ->> DB: Validate user credentials
    AUTH ->> DB: Check MFA settings
    alt MFA not enabled
        AUTH ->> DB: Create pre-auth session and enroll MFA
        AUTH -->> User: Show /mfa-setup with QR code
        User ->> AUTH: Submit TOTP setup code
        AUTH ->> DB: Enable MFA and create backup codes
    else MFA enabled
        AUTH -->> User: Show /mfa-verify
        User ->> AUTH: Submit TOTP or backup code
        AUTH ->> DB: Validate code and close pre-auth session
    end
    AUTH -->> GW: Continue OAuth2 authorization flow
```

## REST and Integration Endpoints

| Method | Endpoint | Purpose | Auth |
|---|---|---|---|
| POST | `/api/auth/login` | REST username/password login | Public |
| POST | `/api/auth/mfa/verify` | REST MFA verification | Public |
| POST | `/api/auth/logout?userId=<id>` | REST logout/token revocation flow | Protected by API security chain |
| POST | `/api/mfa/enroll?userId=<id>` | Enroll user for MFA and generate QR/secret | Currently permitted in source for testing |
| POST | `/api/mfa/enable?userId=<id>` | Enable MFA after TOTP verification | Currently permitted in source for testing |
| POST | `/api/mfa/disable?userId=<id>` | Disable MFA after TOTP verification | Currently permitted in source for testing |
| GET | `/api/auth-admin/users/{username}` | Service-to-service lookup for auth user | Header secret required |
| POST | `/api/auth-admin/users/from-employee` | Create/enable auth user from employee data | Header secret required |
| POST | `/authorization-server/getUserDetails` | Return user profile and roles to gateway | Authenticated JWT/session |

## User Details Contract

`/authorization-server/getUserDetails` is called by the API Gateway proxy endpoint with a bearer token. It resolves the username from the JWT `username` claim when present, then falls back to the authentication name.

| Response Field | Description |
|---|---|
| `userName` | Login username |
| `fullName` | User full name from `app_user_details` |
| `email` | Email from `app_user_details` |
| `phone` | Phone from `app_user_details` |
| `authority` | Normalized role names with `ROLE_` prefix where needed |
| `roles` | Role objects with `name` |
| `userType`, `designationName`, `departmentId`, `departmentName`, `countryCode` | Compatibility fields returned for UI expectations |

## Database Ownership

| Table | Purpose |
|---|---|
| `app_user` | User account and password hash |
| `user_role` | User role assignments |
| `app_user_details` | Profile details linked to auth users |
| `mfa_settings` | TOTP secret and MFA enabled flag |
| `mfa_backup_code` | Hashed backup recovery codes |
| `pre_auth_session` | Temporary MFA pre-authentication sessions |
| `oauth2_registered_client` | OAuth2 client registrations |
| `oauth2_authorization` | Authorization codes, access tokens, ID tokens, refresh tokens and related metadata |
| `oauth2_authorization_consent` | OAuth2 consent records |

## Related Components

| Component | Relationship |
|---|---|
| API Gateway | OAuth2 client, BFF session owner and user details proxy caller |
| React Applications | Authenticate indirectly through the gateway |
| Business Services | Validate JWT issuer/JWK metadata from this service |
| MySQL | Stores users, roles, MFA data and OAuth2 clients/authorizations |
| SCM onboarding/integration | Uses auth-admin APIs with `X-UNIF-Service-Secret` |

## Configuration Notes

| Property | Purpose |
|---|---|
| `app.issuer-url` | Public issuer URL used in tokens and metadata |
| `app.client-url` | Default client redirect/fallback URL |
| `app.client-redirect-uris` | Allowed redirect URI list used by client initialization/update logic |
| `spring.datasource.*` | MySQL connection settings |
| `spring.jpa.hibernate.ddl-auto=validate` | Schema is expected to exist through migrations |
| `mfa.issuer` | TOTP issuer label |
| `mfa.totp.time-step` | TOTP period in seconds |
| `mfa.totp.code-digits` | Number of TOTP digits |
| `mfa.totp.clock-skew` | Accepted time-window skew |
| `security.cors.allowed-origins` | Allowed frontend/gateway origins |
| `auth-admin.shared-secret` | Shared secret used by auth-admin endpoints |

## Operational Checks

| Check | URL/Action | Expected Result |
|---|---|---|
| Login page | `http://<auth-host>:9000/login` | Login page renders |
| Authorization endpoint | `/oauth2/authorize` via gateway login flow | Redirects to login or continues OAuth2 flow |
| JWK endpoint | `http://<auth-host>:9000/oauth2/jwks` | JWK set is returned |
| Token endpoint | `/oauth2/token` | Returns tokens for valid authorization-code exchange |
| User details endpoint | `POST /authorization-server/getUserDetails` with valid bearer token | Returns user profile and roles |
| Database schema | MySQL schema contains app and OAuth2 tables | Service starts with JPA validate |

## Common Issues

| Symptom | Likely Cause | What To Check |
|---|---|---|
| Gateway login fails after redirect | Redirect URI mismatch | `oauth2_registered_client.redirect_uris`, gateway redirect URI and `app.client-redirect-uris` |
| Downstream service rejects token | Issuer/JWK mismatch | `app.issuer-url`, resource-server `issuer-uri`, `/oauth2/jwks` |
| MFA page loops back to login | Missing/expired pre-auth session | `pre_auth_session`, browser session, auth-server logs |
| `/authorization-server/getUserDetails` returns 401 | Missing/invalid bearer token from gateway | Gateway authorized client, TokenRelay/proxy logs |
| User details returns 404 | JWT username does not map to `app_user.username` | Token `username` claim and `app_user` data |
| Auth-admin endpoint returns 403 | Missing or wrong `X-UNIF-Service-Secret` | `auth-admin.shared-secret` and caller header |
| Service fails at startup | Schema mismatch with `ddl-auto=validate` | MySQL migration status and table definitions |

## Implementation Snippets

This section anchors the service behavior to real implementation points in the Authorization Server codebase. Snippets are shortened to the lines that explain the task. Each provenance block identifies the repository-relative location in an authorized source checkout.

### Configure OAuth2/OIDC Endpoints

> **Source provenance**  
> Repository: `authorization-server`  
> File: `src/main/java/in/co/srdt/authserver/config/AuthorizationServerConfig.java`  
> Starts near line: `108`  
> Last verified: `2026-07-10`

```java
@Bean
public AuthorizationServerSettings authorizationServerSettings() {
    return AuthorizationServerSettings.builder()
            .issuer(issuerUrl)
            .authorizationEndpoint("/oauth2/authorize")
            .tokenEndpoint("/oauth2/token")
            .jwkSetEndpoint("/oauth2/jwks")
            .tokenRevocationEndpoint("/oauth2/revoke")
            .tokenIntrospectionEndpoint("/oauth2/introspect")
            .build();
}
```

Why it matters: this is the source of truth for the public OAuth2 endpoints consumed by the gateway and resource services.

### Set Token Lifetime and Refresh Rotation

> **Source provenance**  
> Repository: `authorization-server`  
> File: `src/main/java/in/co/srdt/authserver/config/AuthorizationServerConfig.java`  
> Starts near line: `124`  
> Last verified: `2026-07-10`

```java
@Bean
public TokenSettings tokenSettings() {
    return TokenSettings.builder()
            .accessTokenTimeToLive(Duration.ofHours(1))
            .refreshTokenTimeToLive(Duration.ofDays(30))
            .reuseRefreshTokens(false)
            .build();
}
```

Why it matters: access tokens are short-lived, while refresh tokens are valid for 30 days and are rotated instead of reused.

### Require PKCE for the Client Flow

> **Source provenance**  
> Repository: `authorization-server`  
> File: `src/main/java/in/co/srdt/authserver/config/AuthorizationServerConfig.java`  
> Starts near line: `137`  
> Last verified: `2026-07-10`

```java
@Bean
public ClientSettings clientSettings() {
    return ClientSettings.builder()
            .requireProofKey(true)
            .requireAuthorizationConsent(false)
            .build();
}
```

Why it matters: the gateway authorization-code flow is expected to use PKCE.

### Persist OAuth2 Clients and Authorizations in MySQL

> **Source provenance**  
> Repository: `authorization-server`  
> File: `src/main/java/in/co/srdt/authserver/config/AuthorizationServerConfig.java`  
> Starts near line: `149`  
> Last verified: `2026-07-10`

```java
@Bean
public RegisteredClientRepository registeredClientRepository() {
    return new JdbcRegisteredClientRepository(jdbcTemplate);
}

@Bean
public OAuth2AuthorizationService authorizationService(
        RegisteredClientRepository registeredClientRepository) {
    return new JdbcOAuth2AuthorizationService(jdbcTemplate, registeredClientRepository);
}
```

Why it matters: OAuth2 clients and issued authorizations are database-backed, not in-memory.

### Add Application Claims to JWT Access Tokens

> **Source provenance**  
> Repository: `authorization-server`  
> File: `src/main/java/in/co/srdt/authserver/config/AuthorizationServerConfig.java`  
> Starts near line: `188`  
> Last verified: `2026-07-10`

```java
@Bean
public OAuth2TokenCustomizer<JwtEncodingContext> tokenCustomizer() {
    return context -> {
        if (context.getTokenType().getValue().equals("access_token")) {
            List<String> authorities = new ArrayList<>();
            context.getPrincipal().getAuthorities().stream()
                    .map(GrantedAuthority::getAuthority)
                    .forEach(authorities::add);

            context.getClaims().claim("username", context.getPrincipal().getName());
            context.getClaims().claim("authorities", authorities);
            context.getClaims().claim("roles", authorities);
        }
    };
}
```

Why it matters: downstream services should read `username`, `authorities` and `roles` from JWT access tokens.

### Route Web Login Through MFA

> **Source provenance**  
> Repository: `authorization-server`  
> File: `src/main/java/in/co/srdt/authserver/config/SecurityConfig.java`  
> Starts near line: `69`  
> Last verified: `2026-07-10`

```java
.formLogin(form -> form
        .loginPage("/login")
        .successHandler((request, response, authentication) ->
            applicationContext.getBean(MfaAuthenticationSuccessHandler.class)
                .onAuthenticationSuccess(request, response, authentication))
        .permitAll()
)
```

Why it matters: successful username/password authentication does not simply complete login; it hands off to the MFA success handler.

### Protect API Endpoints as Stateless Resource Server APIs

> **Source provenance**  
> Repository: `authorization-server`  
> File: `src/main/java/in/co/srdt/authserver/config/SecurityConfig.java`  
> Starts near line: `100`  
> Last verified: `2026-07-10`

```java
@Bean
@Order(2)
public SecurityFilterChain apiSecurityFilterChain(HttpSecurity http) throws Exception {
    http
        .securityMatcher("/api/**", "/authorization-server/**")
        .authorizeHttpRequests(authorize -> authorize
                .requestMatchers("/api/auth/login").permitAll()
                .requestMatchers("/api/auth/mfa/verify").permitAll()
                .requestMatchers("/api/auth-admin/users/**").permitAll()
                .requestMatchers("/api/mfa/**").permitAll()
                .requestMatchers("/api/**", "/authorization-server/**").authenticated()
        )
        .csrf(csrf -> csrf.disable())
        .sessionManagement(session -> session
                .sessionCreationPolicy(SessionCreationPolicy.STATELESS)
        )
        .oauth2ResourceServer(oauth2 -> oauth2.jwt(Customizer.withDefaults()));

    return http.build();
}
```

Why it matters: API calls are treated differently from the browser login/MFA pages and validate JWTs as resource-server requests.

### Complete MFA Verification and Resume OAuth2 Flow

> **Source provenance**  
> Repository: `authorization-server`  
> File: `src/main/java/in/co/srdt/authserver/auth/controller/MfaVerificationController.java`  
> Starts near line: `120`  
> Last verified: `2026-07-10`

```java
if (!preAuthSessionManager.validateSession(preAuthSessionId)) {
    throw new PreAuthSessionExpiredException(
            "Pre-authentication session is invalid or expired");
}

boolean isValid = mfaService.validateTotp(userId, code);
if (!isValid) {
    isValid = mfaService.validateBackupCode(userId, code);
}

if (!isValid) {
    model.addAttribute("error", "Invalid verification code");
    model.addAttribute("preAuthSessionId", preAuthSessionId);
    return "mfa-verify";
}

preAuthSessionManager.invalidateSession(preAuthSessionId);
authenticateUser(session, username);
```

Why it matters: MFA supports both TOTP and backup codes, then writes the authenticated user into the Spring Security context so the saved OAuth2 authorization request can continue.

### Resolve User Details for the Gateway

> **Source provenance**  
> Repository: `authorization-server`  
> File: `src/main/java/in/co/srdt/authserver/controller/UserDetailsController.java`  
> Starts near line: `30`  
> Last verified: `2026-07-10`

```java
@PostMapping("/getUserDetails")
public ResponseEntity<?> getUserDetails(Authentication auth) {
    if (auth == null || !auth.isAuthenticated()) {
        return ResponseEntity.status(401).body(Map.of("message", "Unauthorized"));
    }

    String username = resolveUsername(auth);
    return userRepository.findByUsername(username)
            .map(user -> {
                Map<String, Object> response = new HashMap<>();
                response.put("userName", user.getUsername());
                response.put("authority", user.getRoles().stream()
                        .map(r -> normalizeAuthority(r.getRole()))
                        .collect(Collectors.toList()));
                response.put("roles", user.getRoles().stream()
                        .map(r -> Map.of("name", r.getRole()))
                        .collect(Collectors.toList()));
                return ResponseEntity.ok(response);
            })
            .orElseGet(() -> ResponseEntity.status(404)
                    .body(Map.of("message", "User not found")));
}
```

Why it matters: the gateway depends on this endpoint to build the frontend user/session profile after login.

### Prefer the JWT `username` Claim When Present

> **Source provenance**  
> Repository: `authorization-server`  
> File: `src/main/java/in/co/srdt/authserver/controller/UserDetailsController.java`  
> Starts near line: `78`  
> Last verified: `2026-07-10`

```java
private String resolveUsername(Authentication auth) {
    if (auth instanceof JwtAuthenticationToken jwtAuthentication) {
        Jwt jwt = jwtAuthentication.getToken();
        String username = jwt.getClaimAsString("username");
        if (username != null && !username.isBlank()) {
            return username;
        }
    }
    return auth.getName();
}
```

Why it matters: user lookup is stable for JWT-authenticated calls where the principal name may differ from the application username.

### Guard Auth-Admin APIs with Shared Secret

> **Source provenance**  
> Repository: `authorization-server`  
> File: `src/main/java/in/co/srdt/authserver/authadmin/controller/AuthAdminUserController.java`  
> Starts near line: `33`  
> Last verified: `2026-07-10`

```java
@GetMapping("/{username}")
public ResponseEntity<AuthAdminUserResponse> getUser(
        @RequestHeader("X-UNIF-Service-Secret") String secret,
        @PathVariable String username) {
    requireSecret(secret);
    AuthAdminUserResponse user = service.getUser(username);
    return user == null ? ResponseEntity.noContent().build() : ResponseEntity.ok(user);
}

private void requireSecret(String secret) {
    if (!StringUtils.hasText(sharedSecret)) {
        throw new ResponseStatusException(HttpStatus.FORBIDDEN,
                "Auth admin shared secret is not configured");
    }
    if (!sharedSecret.equals(secret)) {
        throw new ResponseStatusException(HttpStatus.FORBIDDEN,
                "Invalid auth admin shared secret");
    }
}
```

Why it matters: Spring Security permits the auth-admin route, but the controller still enforces service-to-service authorization with `X-UNIF-Service-Secret`.

## Documentation Notes

Do not copy plaintext client secrets, database passwords or shared secrets into documentation. Document secret names and usage only.
