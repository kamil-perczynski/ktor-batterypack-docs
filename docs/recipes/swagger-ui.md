# Swagger UI

This recipe serves [Swagger UI](https://swagger.io/tools/swagger-ui/) for the OpenAPI spec your controllers are generated from. The spec file that the [OpenAPI Generator](/core/openapi-generator) reads at build time is the one the page displays, so the documentation can't drift from the code. The [example application](/example/) is the reference implementation.

Batterypack has no Swagger module. The recipe uses two existing pieces: Ktor's `Webjars` plugin, which serves the Swagger UI files from a jar, and Ktor's `staticResources`, which serves the spec and one HTML page from the classpath.

## What you will build

Three kinds of URLs, all served by the application itself:

| URL | Content |
|-----|---------|
| `/swagger-ui.html` | the Swagger UI page |
| `/schema/api.yaml` | the OpenAPI spec |
| `/webjars/swagger-ui/...` | Swagger UI's JavaScript and CSS, from the `org.webjars:swagger-ui` jar |

Once it runs, the spec is a request away:

```bash
curl -s http://localhost:8080/schema/api.yaml | head -4
```

```text
openapi: 3.0.0
info:
  version: 0.0.1
  title: ktor-batterypack API
```

Opening `http://localhost:8080/swagger-ui.html` in a browser shows every operation of the spec, grouped by tag, with "Try it out" sending real requests to the running application.

## What you need

- A project generating its controller interfaces with the [OpenAPI Generator](/core/openapi-generator).
- The spec file on the classpath, under `src/main/resources/static/`. If it lives somewhere else, move it there in [step 2](#step-2-put-the-spec-on-the-classpath).

## Step 1: add the dependencies

```kotlin
dependencies {
    implementation(ktorLibs.server.webjars)          // Ktor's Webjars plugin
    implementation(batterypackLibs.webjars.swagger.ui)
}
```

The Batterypack [version catalog](/version-catalog/) pins Swagger UI, 5.32.15 in 0.0.15-alpha. Ktor's own catalog provides the plugin.

## Step 2: put the spec on the classpath

Point the generator at a file under `src/main/resources/static/`. The example keeps it at `static/schema/api.yaml`:

```kotlin
openApiGenerate {
    inputSpec.set("$projectDir/src/main/resources/static/schema/api.yaml")
    // ...
}
```

The generator reads the file at build time, and the jar ships it as a resource, so the spec you serve is always the spec your interfaces were generated from. A spec kept in a separate location and copied for serving can be forgotten in one place, and then the page documents an API that no longer exists.

## Step 3: serve the static files and the webjar

Install `Webjars` and map the `static` resource folder to `/` in the `configureKtorServer` lambda:

```kotlin{14,17}
import io.ktor.server.application.install
import io.ktor.server.http.content.staticResources
import io.ktor.server.routing.routing
import io.ktor.server.webjars.Webjars

fun Application.configureServer() {
    configureKtorServer { ktorApp, koinApp, profiles ->
        koinApp.modules(module {
            single { loadConfig<ConfigMap>(profiles) }
            single { ktorApp }
        })
        koinApp.withConfiguration<MyApp>()

        install(Webjars)

        routing {
            staticResources(remotePath = "/", basePackage = "static")
        }
    }
}
```

`Webjars` answers every `GET` under `/webjars/` with a file from a webjar on the classpath. `staticResources` serves `src/main/resources/static/` at `/`, so `static/schema/api.yaml` becomes `/schema/api.yaml`, and `static/index.html`, if you have one, answers `/`.

Your controllers keep their routes. `staticResources` matches with a catch-all path segment, which Ktor ranks below every literal route, so `/users` still reaches the `UserController` rather than looking for a file named `users`.

## Step 4: write the page

Create `src/main/resources/static/swagger-ui.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Swagger UI</title>
    <link rel="stylesheet" href="webjars/swagger-ui/swagger-ui.css"/>  <!-- (1) -->
    <link rel="stylesheet" href="webjars/swagger-ui/index.css"/>
</head>
<body>
<div id="swagger-ui"></div>
<script src="webjars/swagger-ui/swagger-ui-bundle.js"></script>
<script src="webjars/swagger-ui/swagger-ui-standalone-preset.js"></script>
<script>
    window.onload = function () {
        window.ui = SwaggerUIBundle({
            urls: [{ url: "schema/api.yaml", name: "ktor-batterypack API" }],  // (2)
            validatorUrl: null,                                             // (3)
            defaultModelsExpandDepth: 0,
            docExpansion: "list",
            displayRequestDuration: true,
            deepLinking: true,
            dom_id: "#swagger-ui",
            presets: [SwaggerUIBundle.presets.apis, SwaggerUIStandalonePreset],
            plugins: [SwaggerUIBundle.plugins.DownloadUrl],
            layout: "StandaloneLayout"
        });
    };
</script>
</body>
</html>
```

1. Asset paths without the version. The `Webjars` plugin looks up a file by the end of its path, so `swagger-ui/swagger-ui.css` finds `swagger-ui/5.32.15/swagger-ui.css`. A path that spells out `5.32.15` works only until the catalog moves to a new Swagger UI version: then every asset answers `404`, and the page stays blank.
2. The spec, relative to the page. `urls` takes a list, so one page can offer several specs in a drop-down.
3. Turns off the validator badge. By default, Swagger UI asks `validator.swagger.io` to validate your spec, which sends the spec's URL to a third party.

The webjar also contains `swagger-initializer.js`, the script of Swagger UI's own `index.html`. Don't load it from your page. It sets its own `window.onload`, which opens the Swagger Petstore demo spec, and whichever of the two scripts assigns `window.onload` last decides which spec the page shows.

The example's page is the same, plus favicons and one more display option. Its `SwaggerUiPageTest` loads the page and requests every `webjars/` path it references, so a broken asset path fails the build instead of blanking the page.

## Step 5: run it

For the example application, from the library repository's root:

```bash
docker-compose up -d postgres redis
./gradlew :ktor-batterypack-example:run
```

Then open `http://localhost:8080/swagger-ui.html`. The example also needs its OIDC secrets to start; see [Running the example](/example/#running-the-example).

### "Try it out" and authentication

"Try it out" sends requests from the browser to the same origin as the page, so the browser attaches the application's cookies. In the example, the API authenticates with an `httpOnly` access-token cookie set by the browser login. Sign in through `/login.html` first, and every "Try it out" request runs as that user. Without signing in, protected operations answer `401`.

Declare the authentication your server actually uses. The example's spec declares a `CookieAuth` scheme, an `apiKey` in the `access_token` cookie:

```yaml
components:
  securitySchemes:
    CookieAuth:
      type: apiKey
      in: cookie
      name: access_token
```

Swagger UI lists it under "Authorize", but can't send it: requests go out through the browser's `fetch`, which isn't allowed to set a `Cookie` header, so a value typed there has no effect. The browser's own cookie from the login is what authenticates the requests. A spec that declared a bearer scheme instead would offer a token field that does nothing, because the example's OIDC provider reads the token only from the cookie (see [OIDC Browser Login](/recipes/oidc-browser-login#configure-the-provider)). If your application takes bearer tokens from the `Authorization` header, declare `type: http` with `scheme: bearer`, and "Authorize" works as Swagger UI intends.

Swagger UI shows every operation in the spec, whether a controller implements it or not. Keep the spec to what the application serves, or say in an operation's `summary` that it isn't implemented, as the example does for a few plant and care-task operations. The example's routed but unimplemented `/auth/*` operations answer `501`.

## Security notes

- **The page and the spec are public.** `staticResources` sits outside any authentication block, so anyone who can reach the application can download the spec. It lists every operation, including internal and admin endpoints. That's useful to an attacker mapping your API. If that's not acceptable in production, serve the page and the spec only under a profile that production doesn't load, or move them into a separate resource folder served inside your authentication block.
- **"Try it out" acts as the signed-in user.** Requests carry the user's cookie and run with all of their permissions. Against production, a `DELETE` tried out of curiosity is a real `DELETE`.
- **The assets come from your jar, not from a CDN.** No third-party script runs on the page. Keep it that way: replacing the webjar with a CDN link adds a script that could be changed under you, running on your origin.
- **A strict Content Security Policy needs one change.** The page configures Swagger UI in an inline `<script>`. A policy without `'unsafe-inline'` blocks it and leaves the page blank. Move the script to a file under `static/` and load it with `<script src>`.

## Summary

This document covered:

1. adding the `Webjars` plugin and the Swagger UI webjar from the version catalog,
2. serving the generator's input spec and a static page with `staticResources`,
3. a version-independent Swagger UI page,
4. how "Try it out" authenticates with the browser's cookie, and declaring the scheme the server actually uses.

## See also

- [OpenAPI Generator](/core/openapi-generator): generating controller interfaces from the spec
- [htmx UI](/recipes/htmx-ui): a browser UI on top of the same API
- [Ktor Plugins](/core/ktor-plugins): installing `Webjars` as a plugin bean instead of in the lambda
- [Example Application](/example/)
