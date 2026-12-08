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
- `POST /auth/refresh-auth` swaps the refresh token for new tokens, and `GET /auth/sign-out` revokes the refresh token and clears the cookies.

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
    val refreshTokenMaxAgeSeconds: Long = 2592000L,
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

`issuer` is what the tokens are checked against. `baseUrl` is the provider's domain for the endpoints the plugin doesn't call itself, such as userinfo, token refresh and logout. The two secrets come from the environment. `refreshTokenMaxAgeSeconds` is the refresh cookie's lifetime, `2592000` by default. This corresponds to 30 days, Cognito's default refresh token validity. Match it to your provider's setting (see [Refresh and sign out](#refresh-and-sign-out)).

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
        authCookies.write(call, oidcId.accessToken, toMaxAge(oidcId.claims), oidcId.refreshToken)
        call.respondRedirect("/")
    }
}

private fun toMaxAge(claims: TokenClaims): Long {
    val expiresAt = claims.expiresAt!!.toJavaInstant()
    val issuedAt = claims.issuedAt!!.toJavaInstant()
    return Duration.between(issuedAt, expiresAt).seconds
}
```

`OidcAuthCookies` writes the two cookies with different lifetimes. The access token cookie expires together with the ID token. The refresh token cookie lives for `refreshTokenMaxAgeSeconds`, and is only written when the provider returned a refresh token:

```kotlin
fun write(call: ApplicationCall, accessToken: String, accessTokenMaxAgeSeconds: Long, refreshToken: String?) {
    append(call, props.accessTokenCookieName, accessToken, accessTokenMaxAgeSeconds)
    if (!refreshToken.isNullOrBlank()) {
        append(call, props.refreshTokenCookieName, refreshToken, props.refreshTokenMaxAgeSeconds)
    }
}

private fun append(call: ApplicationCall, name: String, value: String, maxAgeSeconds: Long) {
    call.response.cookies.append(
        name,
        value,
        maxAge = maxAgeSeconds,
        secure = call.request.origin.scheme == "https",  // the browser's scheme, see below
        httpOnly = true,                                 // no access from JavaScript
        path = "/",
        extensions = mapOf("SameSite" to "Lax")          // not sent on cross-site POSTs
    )
}
```

The `Secure` flag follows the scheme the browser used. On plain-HTTP local development, the cookies go out without it, so `http://localhost:8080` keeps working in every browser.

### Behind a reverse proxy

In production, a load balancer or ingress usually terminates TLS and forwards plain HTTP. Without help, the application sees `http`, the cookies go out without `Secure`, and the browser would also send them over an unencrypted connection to the same host. `call.request.origin` only reports the browser's scheme when Ktor's `XForwardedHeaders` plugin reads it from the proxy's `X-Forwarded-Proto` header:

```kotlin
dependencies {
    implementation(ktorLibs.server.forwardedHeader)
}
```

```kotlin
configureKtorServer { ktorApp, koinApp, profiles ->
    // ...
    install(XForwardedHeaders) {
        useLastProxy()
    }
}
```

The same fix applies to the login itself. Ktor's `Oidc` plugin builds the callback URL it sends to the provider from `request.origin`. Behind a proxy without the plugin, that's `http://<internal host>/oidc/cognito/callback`, which doesn't match the URL registered at the provider, so the provider refuses the login with a redirect mismatch error.

`useLastProxy()` takes the last value of each `X-Forwarded-*` header, the one appended by the proxy closest to the application. That's right for exactly one proxy. With a chain, such as a CDN in front of a load balancer, see Ktor's [forwarded headers documentation](https://ktor.io/docs/server-forward-headers.html) for `skipLastProxies` and `skipKnownProxies`.

**The plugin trusts whoever sends the headers.** If the application's port is reachable without the proxy, a client can claim any scheme and host, and `origin.remoteHost`, which logs and metrics may use, becomes whatever it puts in `X-Forwarded-For`. Keep the port reachable only through the proxy, for example with a Kubernetes `NetworkPolicy` or a security group.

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

**Refreshing** is a `POST` to `/auth/refresh-auth`. It swaps the refresh token for new tokens and rewrites the cookies:

```kotlin
override suspend fun refreshAuth(): AckDto {
    val call = currentRoutingCall()
    val refreshToken = authCookies.readRefreshToken(call.request)
        ?: throw ErrorCodeException(OidcErrorCode.REFRESH_TOKEN_MISSING)

    val tokens = idpClient.refreshTokens(refreshToken)

    authCookies.write(call, tokens.accessToken, tokens.expiresIn, tokens.refreshToken)

    return AckDto(ok = true)
}
```

Without a refresh cookie, the response is `422` with the code `REFRESH_TOKEN_MISSING`. A `GET` answers `405`. Refreshing sets new cookies, so it's kept off `GET`, where a link on another site could trigger it (see [Security notes](#security-notes)).

The refresh cookie outlives the access token. When the access token cookie has expired, the browser still holds the refresh token for up to 30 days and can get a new access token without a new login. The example's `/auth/user-info` response reports `soonToExpire` five minutes before expiry, and its profile page shows an "Expiring soon" badge and a **Refresh session** button.

Cognito doesn't rotate refresh tokens by default, so its refresh response contains no new refresh token. The refresh cookie then isn't rewritten and keeps the expiry from the login. After 30 days, the refresh token and its cookie expire together, and the user logs in again. If `refreshTokenMaxAgeSeconds` is longer than the provider's refresh token validity, the cookie outlives the token, and a refresh with it fails with `401`.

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
            log.warn("Identity provider call failed for {}: {}", call.request.uri, cause.message, cause)
            call.respond(
                HttpStatusCode.Unauthorized,
                ProblemDetail(
                    type = "ACCESS_TOKEN_INVALID",
                    title = "Unauthorized",
                    status = 401,
                    detail = "Authentication with the identity provider failed",  // never the provider's text
                    instance = call.request.uri
                )
            )
        }
    }
}
```

The client sees the same fixed `detail` whatever went wrong. The provider's status, and why parsing failed, go to the log at WARN. The exception message carries only the status, such as `Failed to refresh tokens: status=400 Bad Request`, never the provider's response body.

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

Set the two secrets, then start the dependencies and the example from the repository root:

```bash
export COGNITO_CLIENT_SECRET=...
export OIDC_STATE_ENCRYPTION_KEY=...   # 32 characters
docker-compose up -d postgres redis
./gradlew :ktor-batterypack-example:run
```

The example's `main` also loads a `.env` file from the working directory, if there is one, into system properties, so the two values can live there during development. The `run` task's working directory is the repository root, so that's where the file goes.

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

- **Keep state-changing routes off `GET`.** `SameSite=Lax` keeps the cookies off cross-site `POST`, `PUT` and `DELETE` requests, which protects against cross-site request forgery. It still sends them when a user follows a link from another site, which is a `GET`. A `GET` that changes data can be triggered by a link on any page. That's why the example's token refresh and wallet top-up are `POST`s. Its sign-out is still a `GET`, so a link on another site can sign a user out.
- **`Secure` cookies behind a proxy need `XForwardedHeaders`, and that plugin needs a closed port.** Without the plugin, cookies go out without `Secure` behind a TLS-terminating proxy. With it, anyone who reaches the application directly can forge the forwarded headers. See [Behind a reverse proxy](#behind-a-reverse-proxy).
- **Keep the refresh cookie no longer than the refresh token.** It's the long-lived credential: anyone holding it gets new access tokens until it expires or is revoked. The 30-day default matches Cognito's default; shorten both together if your users sign in on shared devices.
- **Signing out doesn't invalidate the access token.** It's a self-contained JWT, verified locally, so a copy of it stays valid until it expires. Revoking the refresh token stops new access tokens, not the current one. Keep access token lifetimes short.
- **The client secret and the state key are secrets.** Load them from the environment or a secret store, as the example does, and never commit them. The test profile's values are throwaway keys for a host that doesn't exist.
- **Check what the provider puts in error bodies before logging them.** The `401` response never contains the provider's text, but `OidcIdpClient` still logs the full response body at ERROR when a call fails. Make sure your log pipeline may hold whatever your provider returns there.

## Summary

This recipe covered:

1. registering an OpenID Connect provider with Ktor's `Oidc` plugin and logging in through the authorization code flow,
2. keeping the tokens in `HttpOnly`, `SameSite=Lax` cookies and reading the access token from them,
3. mapping the verified token to `JwtAuth` and checking permissions with `ktor-batterypack-authz`,
4. setting `Secure` cookies and the right callback URL behind a TLS-terminating proxy,
5. refreshing tokens, signing out, and mapping provider errors to `401`,
6. testing protected routes with locally signed tokens and no network.

## See also

- [Authorization](/security/authz): the permission model and its configuration
- [Exception Handling](/core/exceptions): how `401`, `403` and `422` responses are produced
- [HTTP Client](/core/http-client): the client the example uses to call the provider
- [Example Application](/example/): the full source this recipe is based on
