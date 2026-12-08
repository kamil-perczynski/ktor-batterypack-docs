# OIDC Browser Login

This recipe adds "Sign in with your identity provider" to a Batterypack application. Users log in in the browser through OpenID Connect, the application keeps their tokens in `HttpOnly` cookies, and API routes check the token and the caller's permissions on every request.

It follows the example application's `infra/oidc` package, which logs in against Amazon Cognito. Every piece of it is your application's code, built on Ktor's `ktor-server-auth-oidc` plugin and [`ktor-batterypack-authz`](/security/authz). Batterypack doesn't ship a login module, so copy the parts you need and adapt them.

## What you will build

```
browser                     your application                       identity provider
   │  GET /oidc/cognito/login  │                                            │
   │──────────────────────────►│ 302 to /authorize, with state, nonce, PKCE │
   │◄──────────────────────────│                                            │
   │  sign in ─────────────────────────────────────────────────────────────►│
   │  GET /oidc/cognito/callback?code=…                                     │
   │──────────────────────────►│ exchange code, verify ID token ───────────►│
   │                           │◄───────────────────────────────────────────│
   │  302 to /, Set-Cookie: access_token, refresh_token                     │
   │◄──────────────────────────│                                            │
   │  GET /api/plants  (Cookie: access_token=…)                             │
   │──────────────────────────►│ verify JWT, check plant:list ──► 200 / 401 / 403
```

- `/oidc/cognito/login` and `/oidc/cognito/callback` are routes installed by Ktor's `Oidc` plugin.
- After the callback, the access token lives in an `HttpOnly` cookie. JavaScript can't read it, and the browser sends it with every same-site request.
- API routes read the token from that cookie, verify it locally against the provider's keys, and check a permission from [`authz.groups`](/security/authz#configuration).
- `/auth/refresh-auth` swaps the refresh token for new tokens, and `/auth/sign-out` revokes the refresh token and clears the cookies.

## What you need

- An OpenID Connect provider with an app client that has a client secret. The example uses Amazon Cognito; any provider with a discovery document at `<issuer>/.well-known/openid-configuration` works for the login itself.
- The callback URL registered at the provider, by default `http://localhost:8080/oidc/cognito/callback`.
- The provider configured to put the caller's groups into the access token, and your API's identifier into its `aud` claim.

The dependencies:

```kotlin
dependencies {
    implementation(ktorLibs.server.auth.oidc)
    implementation("io.github.ktor_batterypack:ktor-batterypack-authz:0.0.14-alpha")
}

kotlin {
    compilerOptions.freeCompilerArgs.add("-Xcontext-parameters")  // for call.principal
}
```

Ktor's `Oidc` plugin, `authenticateWith` and `mapPrincipal` are marked `@ExperimentalKtorApi` in Ktor 3.6, so the code below opts in, and it may need changes in a later Ktor release.

## Configure the provider

Start with the settings. `OidcProps` is the example's own class, loaded like any other part of the [`ConfigMap`](/core/config#recommended-usage-the-configmap-pattern):

```kotlin
data class OidcProps(
    val issuer: String,
    val audience: List<String> = emptyList(),
    val clientId: String,
    val clientSecret: String,
    val baseUrl: String,
    val signOutRedirectUri: String = "http://localhost:8080/oidc/cognito/logout",
    val connectTimeoutMs: Long = 250L,
    val readTimeoutMs: Long = 1000L,
    val stateEncryptionKey: String? = null,
    val accessTokenCookieName: String = "access_token",
    val refreshTokenCookieName: String = "refresh_token",
)
```

```yaml
oidc:
  issuer: "https://cognito-idp.eu-north-1.amazonaws.com/eu-north-1_SyYIRtySr"
  baseUrl: "https://eu-north-1syyirtysr.auth.eu-north-1.amazoncognito.com"
  clientId: "2srdne4f5vdutrcbuo7p7iucr5"
  audience:
    - "http://localhost:8080"
  stateEncryptionKey: "${OIDC_STATE_ENCRYPTION_KEY:-}"
  clientSecret: "${COGNITO_CLIENT_SECRET:-}"
```

`issuer` is what the tokens are checked against. `baseUrl` is the provider's domain for the endpoints the plugin doesn't call itself, such as userinfo, token refresh and logout. The two secrets come from the environment.

Then register the provider. `OidcProviderFactory` installs the `Oidc` plugin on the Ktor `Application` and configures one identity provider named `cognito`:

```kotlin
@Singleton
class OidcProviderFactory(
    private val props: OidcProps,
    private val callbacks: OidcCallbacks,
    private val app: Application,
    private val customizer: OidcProviderCustomizer?  // (1)
) {

    @OptIn(ExperimentalKtorApi::class)
    fun create(): OidcProvider = runBlocking {
        app.install(Oidc).identityProvider("cognito") {
            issuer = props.issuer

            bearer {
                audience = props.audience.toSet()
                tokenExtractor = { call.request.cookies[props.accessTokenCookieName] }  // (2)
            }

            oauth {
                clientId = props.clientId
                clientSecret = props.clientSecret
                resourceIndicators = props.audience  // (3)
                stateEncryptionKey =
                    props.stateEncryptionKey?.let { OidcStateEncryptionKey.of(it.toByteArray()) }
                disableSessions()  // (4)

                onAuthenticated { oidcId ->
                    callbacks.onAuthenticated(call, oidcId)
                }
            }

            customizer?.customize(this)
        }
    }
}
```

1. A hook for tests to replace discovery and signing keys. Production has no such bean, so it's `null`. See [Testing without the provider](#testing-without-the-provider).
2. The bearer scheme reads the access token from the cookie instead of the `Authorization` header.
3. Asks the provider to issue access tokens for the API's audience, so that the bearer check below accepts them.
4. No server-side sessions: the tokens live in the browser's cookies, so any instance can serve any request.

Publish the provider as a bean, so that it's created once:

```kotlin
@OptIn(ExperimentalKtorApi::class)
@Singleton
fun oidcProvider(oidcProviderFactory: OidcProviderFactory): OidcProvider = oidcProviderFactory.create()
```

`identityProvider` fetches the discovery document before it returns, which is why the factory wraps it in `runBlocking`. The provider is created when the first controller that needs it is registered, during bootstrap. If the provider's discovery document can't be fetched, registration fails with an `OidcDiscoveryException`, and the application doesn't start.

**With a custom `tokenExtractor`, the `Authorization` header is ignored.** Ktor reads the token only from the extractor, so an API client that sends `Authorization: Bearer …` gets `401`. If the same routes serve browsers and API clients, read both:

```kotlin
tokenExtractor = {
    call.request.cookies[props.accessTokenCookieName]
        ?: call.request.headers[HttpHeaders.Authorization]?.removePrefix("Bearer ")
}
```

**Set `stateEncryptionKey` in production.** Between the login redirect and the callback, Ktor keeps `state`, `nonce` and the PKCE verifier in an encrypted cookie that lives for ten minutes. Without a configured key, each process generates its own and logs a warning. A login that starts on one instance and returns to another, or spans a restart, then fails its callback with `401`. The key is used for AES-256-GCM, so it must be exactly 32 bytes; the example passes a 32-character ASCII string.

## Store the tokens in cookies

After the callback has verified the ID token, Ktor calls `onAuthenticated` with an `OidcToken.Id`. The example writes the access and refresh tokens into cookies and sends the browser home:

```kotlin
@Singleton
class OidcCallbacks(private val authCookies: OidcAuthCookies) {
    suspend fun onAuthenticated(call: RoutingCall, oidcId: OidcToken.Id) {
        authCookies.write(call, oidcId.accessToken, oidcId.refreshToken, toMaxAge(oidcId.claims))
        call.respondRedirect("/")
    }
}

private fun toMaxAge(claims: TokenClaims): Long {
    val expiresAt = claims.expiresAt!!.toJavaInstant()
    val issuedAt = claims.issuedAt!!.toJavaInstant()
    return Duration.between(issuedAt, expiresAt).seconds
}
```

The cookies expire together with the ID token. `OidcAuthCookies` sets the same attributes on both cookies:

```kotlin
private fun append(call: ApplicationCall, name: String, value: String, maxAgeSeconds: Long) {
    call.response.cookies.append(
        name,
        value,
        maxAge = maxAgeSeconds,
        secure = call.request.local.scheme == "https",
        httpOnly = true,                            // no access from JavaScript
        path = "/",
        extensions = mapOf("SameSite" to "Lax")     // not sent on cross-site POSTs
    )
}
```

**`secure` follows the scheme the application sees.** Behind a load balancer that terminates TLS, the application receives plain HTTP, `local.scheme` is `http`, and the cookies go out without the `Secure` flag. Use `call.request.origin.scheme` together with Ktor's `XForwardedHeaders` plugin, or set `secure = true` outside local development.

When the callback fails, for example because the state cookie expired or the code was already used, Ktor answers `401`, and core's [401 status mapping](/core/exceptions#the-built-in-mappings) turns it into the `UNAUTHORIZED` problem detail.

## Protect routes with permissions

The bearer scheme produces an `OidcToken.Access`. Map it to a `JwtAuth`, which carries the caller's id and groups, once for the whole application:

```kotlin
@OptIn(ExperimentalKtorApi::class)
@Singleton
class OidcAuthScheme(oidcProvider: OidcProvider, jwtAuthFactory: JwtAuthFactory) {

    val jwt: SimpleAuthenticationScheme<JwtAuth> =
        oidcProvider.jwtBearer.mapPrincipal { token -> jwtAuthFactory.create(token) }
}
```

Configure which claims hold the id and the groups, and what each group may do. Cognito puts groups into `cognito:groups`:

```yaml
authz:
  jwt:
    groupsClaim: "cognito:groups"
  groups:
    readers:
      permissions: ["plant:list", "plant:read", "wallet:read"]
    admins:
      permissions: ["plant:list", "plant:read", "wallet:read", "wallet:topup"]
```

Then wrap each controller's routes in `authenticateWith` and check a permission first thing in every handler:

```kotlin
@OptIn(ExperimentalKtorApi::class)
override fun register(routing: Routing) {
    routing.authenticateWith(authScheme.jwt) {
        get("/api/wallets/{id}") {
            permissionChecker.checkPermission(call.principal, WALLET_READ)
            // ...
        }
    }
}
```

A request without a valid cookie gets `401` before the handler runs. A request whose groups lack `wallet:read` gets `403 PERMISSION_DENIED`. Both responses are described in [Authorization](/security/authz#what-the-caller-sees).

## Refresh and sign out

The example's `OidcController` adds the endpoints around the login. They call the provider through an HTTP client from [`KtorHttpClientFactory`](/core/http-client), with timeouts of 250 milliseconds to connect and one second to read.

**Refreshing** swaps the refresh token for new tokens and rewrites both cookies:

```kotlin
override suspend fun refreshAuth(): AckDto {
    val call = currentRoutingCall()
    val refreshToken = authCookies.readRefreshToken(call.request)
        ?: throw ErrorCodeException(OidcErrorCode.REFRESH_TOKEN_MISSING)

    val tokens = idpClient.refreshTokens(refreshToken)

    authCookies.write(call, tokens.accessToken, tokens.refreshToken, tokens.expiresIn)

    return AckDto(ok = true)
}
```

The refresh token cookie gets the same lifetime as the access token, so it disappears at the same moment. The browser has to refresh *before* the access token expires. A user who comes back later has to log in again. The example's `/auth/user-info` response reports `soonToExpire` five minutes before expiry, and its profile page shows an "Expiring soon" badge and a **Refresh session** button. When the provider's refresh response contains no new refresh token, the refresh cookie isn't rewritten and keeps its original expiry, so the next refresh only works until then.

**Signing out** revokes the refresh token at the provider, clears the cookies, and redirects to the provider's logout page so that its own session ends too:

```kotlin
override suspend fun signOut() {
    val call = currentRoutingCall()
    val refreshToken = authCookies.readRefreshToken(call.request)

    if (refreshToken != null) {
        try {
            idpClient.revokeRefreshToken(refreshToken)
        } catch (e: IdpHttpClientException) {
            log.warn("Proceeding with local sign-out despite revocation failure: {}", e.message)
        }
    }

    authCookies.clear(call)
}
```

A failed revocation doesn't stop the sign-out. The user expects to be logged out either way, and the refresh token is gone from the browser.

The userinfo, token and revoke paths (`/oauth2/userInfo`, `/oauth2/token`, `/oauth2/revoke`) and the logout URL are Cognito's. Other providers name them differently; their discovery document lists them.

### Errors from the provider

`OidcIdpClient` throws `IdpHttpClientException` when the provider answers with an error or with a body it can't parse. A dedicated [`KtorExceptionHandler`](/core/exceptions#adding-your-own-mappings) turns it into a `401`, because a rejected token is the usual cause:

```kotlin
@Singleton
class IdpHttpClientExceptionHandler : KtorExceptionHandler {

    override fun register(it: StatusPagesConfig) {
        it.exception<IdpHttpClientException> { call, cause ->
            call.respond(
                HttpStatusCode.Unauthorized,
                ProblemDetail(
                    type = "ACCESS_TOKEN_INVALID",
                    title = "Unauthorized",
                    status = 401,
                    detail = cause.message,
                    instance = call.request.uri
                )
            )
        }
    }
}
```

A missing cookie is reported differently: `ErrorCodeException(OidcErrorCode.ACCESS_TOKEN_MISSING)` maps to [`422`](/core/exceptions#business-rules-errorcode-and-errorcodeexception) with the code as `type`.

## Testing without the provider

Integration tests shouldn't depend on a real identity provider. Ktor's `OpenIdTestKeys` generates an RSA key pair in memory and signs tokens with it. The example's test module publishes one for the configured issuer and audience:

```kotlin
@OptIn(ExperimentalKtorApi::class)
@Singleton
fun openIdTestKeys(props: OidcProps): OpenIdTestKeys =
    OpenIdTestKeys.rsa(issuer = props.issuer, audience = props.audience.first())
```

A test-only `OidcProviderCustomizer` replaces discovery with static metadata and the provider's keys with the test keys. With `metadata` set, the plugin makes no HTTP calls at startup:

```kotlin
@OptIn(ExperimentalKtorApi::class)
@Singleton
class TestOidcProviderCustomizer(
    private val props: OidcProps,
    private val keys: OpenIdTestKeys
) : OidcProviderCustomizer {

    override fun customize(config: OidcProviderConfig) {
        config.metadata = OpenIdProviderMetadata(
            issuer = props.issuer,
            authorizationEndpoint = "${props.issuer}/authorize",
            tokenEndpoint = "${props.issuer}/token",
            jwksUri = "${props.issuer}/jwks",
        )
        config.jwt(keys)
    }
}
```

The test profile points the issuer at `https://idp.test`, a reserved name that never resolves, and sets throwaway secrets:

```yaml
# application-test.yaml
oidc:
  issuer: "https://idp.test"
  audience:
    - "http://localhost:8080"
  stateEncryptionKey: "1684ADF98BE625CA0CC2BC38CDFC8C61"
  clientSecret: "1684ADF98BE625CA0CC2BC38CDFC8C61"
```

Tests then sign their own tokens, with whatever groups the case needs, and send them as the cookie:

```kotlin
fun accessToken(vararg groups: String): String =
    openIdTestKeys.accessToken {
        subject = "test-user"
        claim("cognito:groups", groups.toList())
    }

@Test
fun `should return 403 problem detail when group lacks permission`() = runTest {
    val user = userRepo.create(User(id = 0u, name = "Grace", age = 33))

    val response = httpClient.delete("/users/${user.id}") {
        cookie(ACCESS_TOKEN_COOKIE, accessToken(READERS))
    }

    assertThat(response.status).isEqualTo(HttpStatusCode.Forbidden)
}
```

The tokens go through the real verification: signature, issuer, audience and expiry. That's what makes the negative cases meaningful. The example's `AuthorizationIT` also checks a missing token, an expired one (`expiresAt` in the past) and one signed with a different `OpenIdTestKeys` instance, all expecting `401`.

## Running the application

Set the two secrets, start the dependencies and the application:

```bash
export COGNITO_CLIENT_SECRET=...
export OIDC_STATE_ENCRYPTION_KEY=...   # 32 characters
docker-compose up -d
./gradlew run
```

The example's `main` also loads a `.env` file, if there is one, into system properties, so the two values can live there during development.

Open `http://localhost:8080/login.html` and choose **Continue with Cognito**, which links to `/oidc/cognito/login`. After signing in, the provider redirects back to the callback, the cookies are set, and you land on `/`. Call a protected route from the same browser:

```bash
curl -i http://localhost:8080/api/plants
# HTTP/1.1 401 Unauthorized
# WWW-Authenticate: Bearer
```

Without the cookie, curl gets `401`. Copy the `access_token` cookie from the browser's developer tools and send it to see the `200` or the `403`:

```bash
curl -i --cookie "access_token=eyJ..." http://localhost:8080/api/plants
```

## Security notes

- **Keep state-changing routes off `GET`.** `SameSite=Lax` keeps the cookies off cross-site `POST`, `PUT` and `DELETE` requests, which protects against cross-site request forgery. It still sends them when a user follows a link from another site, which is a `GET`. A `GET` that changes data, such as the example's `/api/wallets/topup`, can be triggered by a link on any page.
- **Signing out doesn't invalidate the access token.** It's a self-contained JWT, verified locally, so a copy of it stays valid until it expires. Revoking the refresh token stops new access tokens, not the current one. Keep access token lifetimes short.
- **The client secret and the state key are secrets.** Load them from the environment or a secret store, as the example does, and never commit them. The test profile's values are throwaway keys for a host that doesn't exist.
- **Check what the provider puts in error bodies before logging them.** `OidcIdpClient` logs the full response body at ERROR when a call fails, and the exception message, which carries the same body, ends up in the `401` response's `detail`.

## Summary

This recipe covered:

1. registering an OpenID Connect provider with Ktor's `Oidc` plugin and logging in through the authorization code flow,
2. keeping the tokens in `HttpOnly`, `SameSite=Lax` cookies and reading the access token from them,
3. mapping the verified token to `JwtAuth` and checking permissions with `ktor-batterypack-authz`,
4. refreshing tokens, signing out, and mapping provider errors to `401`,
5. testing protected routes with locally signed tokens and no network.

## See also

- [Authorization](/security/authz): the permission model and its configuration
- [Exception Handling](/core/exceptions): how `401`, `403` and `422` responses are produced
- [HTTP Client](/core/http-client): the client the example uses to call the provider
- [Example Application](/example/): the full source this recipe is based on
