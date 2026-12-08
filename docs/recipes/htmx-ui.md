# htmx UI

This recipe builds a browser UI from static HTML pages that call your JSON API with [htmx](https://htmx.org/) and render the responses in the browser with [Mustache](https://github.com/janl/mustache.js) templates. The [example application](/example/)'s UI, under `src/main/resources/static/`, is the reference implementation.

One thing to know before you start: htmx is usually paired with a server that returns HTML fragments. This UI doesn't do that. The server returns the same JSON, and the same [problem details](/core/exceptions) on errors, as it does for any other client, and a small htmx extension turns the JSON into HTML in the browser. The API stays the only way into the application. Every request from the UI goes through the same generated contract, validation and permission checks as a request from `curl`. There are no extra endpoints just for the UI, and no server-side templating dependency.

The cost is that the rendering logic lives in JavaScript, and every page carries its own templates. For a large UI with complex state, a frontend framework or server-side rendering is the better fit. For an admin or back-office UI over an API you already have, this approach needs a few hundred lines in total.

## What you will build

The example's UI has one page per area, each a plain HTML file served as a static resource:

| File | Purpose |
|------|---------|
| `static/plants.html`, `users.html`, `wallets.html`, ... | one page per area, with its own Mustache templates |
| `static/ui/app.js` | the `json-view` htmx extension, shared templates and helpers |
| `static/ui/nav.html` | the header, loaded into every page |
| `static/ui/app.css` | styles |

When `users.html` creates a user, the browser sends this request, which is exactly what any API client would send:

```http
POST /users HTTP/1.1
Content-Type: application/json
Cookie: access_token=...

{"name":"Jane Doe","age":30}
```

The `201` response's JSON is rendered through the page's `tpl-user-created` template into a success box. A `400` with validation errors is rendered as an error box listing the failed constraints.

## What you need

- JSON endpoints, ideally [generated from an OpenAPI spec](/core/openapi-generator).
- Static resources served at `/`. That's one line in the `configureKtorServer` lambda, shown in [the Swagger UI recipe](/recipes/swagger-ui#step-3-serve-the-static-files-and-the-webjar): `staticResources(remotePath = "/", basePackage = "static")`.
- For protected endpoints, authentication that a browser sends on its own. The example uses an `httpOnly` access-token cookie set by its OIDC login.
- htmx 2 and Mustache 4. The example loads htmx 2.0.4 and Mustache 4.2.0 from unpkg, pinned with `integrity` hashes. See [Security notes](#security-notes) for what that does and doesn't protect.

## Step 1: a page

Every page has the same head and a placeholder for the shared header:

```html
<head>
    <meta charset="UTF-8">
    <link rel="stylesheet" href="/ui/app.css">
    <script src="https://unpkg.com/htmx.org@2.0.4/dist/htmx.min.js"
            integrity="sha384-HGfztofotfshcF7+8n44JQL2oJmowVChPTg48S+jvZoztPfvwD79OC/LTtG6dMp+"
            crossorigin="anonymous"></script>
    <script src="https://unpkg.com/mustache@4.2.0/mustache.min.js"
            integrity="sha384-WASZCYHGuIg0bwkJEH65mhmbKS1x4/VKI2bzElPKmL5B3e0UaH45nIdqOm+BUuRA"
            crossorigin="anonymous"></script>
    <script src="/ui/app.js"></script>
</head>
<body>
<div class="header-placeholder" hx-get="/ui/nav.html" hx-trigger="load" hx-swap="outerHTML"></div>
```

The `integrity` attribute holds the SHA-384 hash of the exact file. The browser refuses to run a script whose content doesn't match, so the URL must point at one fixed file: a full version and a file path, not `htmx.org@2` or a bare package name that redirects. `crossorigin="anonymous"` is required for the check on a cross-origin script; without it, the browser blocks the script. When you upgrade, compute the new hash from the new file:

```bash
curl -s https://unpkg.com/htmx.org@2.0.4/dist/htmx.min.js | openssl dgst -sha384 -binary | openssl base64 -A
```

When the page loads, htmx fetches `/ui/nav.html` and replaces the placeholder with it. That static fragment is the only HTML htmx ever fetches. Everything else is JSON.

## Step 2: load JSON and render it

The plants page loads the list when it opens:

```html
<div id="plants" hx-get="/api/plants" hx-trigger="load"
     hx-ext="json-view" data-template="tpl-plants" data-prepare="plants">  <!-- (1) -->
    <div class="skeleton"></div>                                            <!-- (2) -->
</div>

<script type="text/x-mustache" id="tpl-plants">                            <!-- (3) -->
    {{#data}}
    {{#items}}
    <a href="/plant.html?id={{id}}" class="card card-link">
        <h2 class="card-title">{{name}}</h2>
        <p class="muted small">{{subtitle}}</p>
    </a>
    {{/items}}
    {{/data}}
</script>
```

1. `hx-ext="json-view"` hands the response to the extension from [step 3](#step-3-the-json-view-extension). `data-template` names the template to render, and `data-prepare` an optional JavaScript function that derives display fields, such as `name` and `subtitle`, from the raw DTO.
2. The placeholder shows until the response replaces it.
3. A Mustache template in a `<script>` tag of an unknown type, which the browser doesn't run. The JSON response is available as `data`.

## Step 3: the `json-view` extension

The extension in `ui/app.js` is the piece that makes JSON endpoints work with htmx. Trimmed to its core:

```js
htmx.defineExtension("json-view", {
    transformResponse: function (text, xhr, elt) {
        const data = parseJson(text);

        if (xhr.status >= 400) {                                         // (1)
            if (data && data.validation) {
                data.validationJson = JSON.stringify(data.validation, null, 2);
            }
            return renderTemplate(elt.dataset.errorTemplate || "tpl-error", data || { title: xhr.statusText });
        }

        const prepare = preparers[elt.dataset.prepare];                  // (2)
        return renderTemplate(elt.dataset.template, prepare ? prepare(data) : data);
    }
});

function renderTemplate(templateId, data) {
    const template = document.getElementById(templateId);
    const source = template ? template.innerHTML : sharedTemplates[templateId];  // (3)
    return Mustache.render(source, Object.assign({}, viewHelpers, { data: data }));
}
```

1. Error responses are problem details. They render through the element's `data-error-template`, or the shared `tpl-error`, which shows `title`, `detail` and the `validation` tree.
2. Successful responses go through the preparer, if the element names one, and then the template.
3. Templates are looked up in the page first, then in a few shared ones defined in `app.js`: the error box and the header's signed-in and signed-out states.

By default, htmx 2 doesn't swap `4xx` and `5xx` responses into the page. Without a change, a validation error would come back and nothing on the page would change. `app.js` changes that once, for every page:

```js
htmx.config.responseHandling = [
    { code: "204", swap: false },     // nothing to render, keep the page as it is
    { code: "[2345]..", swap: true }
];
```

## Step 4: send JSON

htmx sends forms as `application/x-www-form-urlencoded`, which JSON endpoints reject. The extension switches a form to a JSON body when it carries `data-json-body`:

```html{3}
<form hx-post="/users" hx-target="#created-user"
      hx-ext="json-view"
      data-json-body
      data-template="tpl-user-created"
      hx-on::after-request="if (event.detail.successful) this.reset()">
    <input name="name" type="text" minlength="2" maxlength="64" required>
    <input name="age" type="number" min="1" max="99" required>
    <button type="submit">Create user</button>
</form>
<div id="created-user"></div>
```

The extension builds a JSON object from the form fields, converts the values of `type="number"` inputs to numbers, and sets `Content-Type: application/json`. Without the number conversion, `age` would arrive as the string `"30"`, and an API validating its types would reject it.

The browser checks `minlength`, `min` and `max` before sending, which saves a round trip. The API checks them again, because anyone can send a request without the form. The server's validation is the one that counts.

Path parameters are set just before the request is sent. The user lookup builds `/users/{id}` from an input:

```html
<form hx-get="/users/" hx-target="#user" hx-ext="json-view" data-template="tpl-user"
      hx-on::config-request="event.detail.path = '/users/' + encodeURIComponent(this.elements.id.value);
                             event.detail.parameters = {}">
    <input name="id" type="number" min="0" required>
    <button type="submit">Find</button>
</form>
```

Clearing `parameters` stops htmx from also appending `?id=...` to the URL.

## Step 5: signed in or not

The shared header asks the API who the user is:

```html
<div hx-get="/auth/user-info" hx-trigger="load" hx-swap="outerHTML" hx-ext="json-view"
     data-template="tpl-nav-auth" data-error-template="tpl-nav-anon" data-prepare="auth">
</div>
```

The browser sends the access-token cookie with every same-origin request, so htmx needs no token handling. A signed-in user gets a `200` with their profile, rendered as an avatar menu. Without the cookie, the example answers `422` with the code `ACCESS_TOKEN_MISSING`. Any error status renders `data-error-template`, so the header shows a "Sign in" button instead.

The same mechanism handles permissions. A user without the right permission who submits a form gets a `403` problem detail, rendered in the form's result box. The UI doesn't hide buttons by permission. The server checks every request, and hiding a button wouldn't stop anyone from sending the request by hand.

## Running the application

From the library repository's root:

```bash
docker-compose up -d postgres redis
./gradlew :ktor-batterypack-example:run
```

Then open `http://localhost:8080/`. Pages that call protected endpoints need a signed-in user, which in the example requires its OIDC configuration. See [Running the example](/example/#running-the-example).

## Security notes

- <span v-pre>**Mustache escapes HTML, but not JavaScript.** `{{name}}` escapes `<`, `>`, `&` and quotes, so an API value can't inject markup. Never use `{{{name}}}` or `{{& name}}` for data from the API, because those skip escaping. Escaping doesn't protect event handler attributes, though. The browser decodes `&#39;` back to `'` before running `onclick="showUser('{{id}}')"`, so a string value placed there can break out of the quotes and run code. The example only puts numeric IDs in such attributes. For strings, put the value in a `data-*` attribute and read it from code.</span>
- **Keep state changes off `GET`.** The access-token cookie is `SameSite=Lax`. Browsers don't send it on cross-site `POST`, `PUT` or `DELETE` requests, and a cross-site page can't send a JSON body without a CORS preflight. Writes through the API are therefore safe from cross-site request forgery. A cross-site link, however, is a top-level `GET` navigation, and Lax cookies go with it. Any `GET` endpoint that changes data can be triggered by a link on another site. That's why the example's wallet page sends the top-up as `POST /api/wallets/topup` with a JSON body, through the same `data-json-body` form as in [step 4](#step-4-send-json).
- **Scripts from a CDN run with your users' sessions.** A replaced script would run on your origin. It can't read the `httpOnly` cookie, but it can send any request the user is allowed to. The `integrity` hashes from [step 1](#step-1-a-page) stop that: the browser refuses a file that changed. They don't stop the CDN from seeing your users' IP addresses, or an outage there from breaking the UI. To avoid both, copy the two files into `static/ui/` and serve them yourself.
- **A strict Content Security Policy breaks this UI.** `hx-on::*` attributes are evaluated by htmx with the equivalent of `eval`, and the pages use inline scripts and `onclick` handlers. That needs `'unsafe-inline'` and `'unsafe-eval'`. To run under a strict policy, move the inline code into `app.js` and replace `hx-on` with event listeners there.
- **The pages are public, the data isn't.** Static files are served without authentication, so anyone can read the HTML and the templates. That's fine, as long as no secret ends up in a static file. Data only comes from API calls, which check authentication and permissions on every request.

## Summary

This document covered:

1. serving a UI as static pages next to a JSON API,
2. rendering JSON responses and problem details with an htmx extension and Mustache templates,
3. sending JSON bodies and path parameters from htmx forms,
4. showing the signed-in state from the API's success and error responses.

## See also

- [Swagger UI](/recipes/swagger-ui): the API documentation page served the same way
- [OpenAPI Generator](/core/openapi-generator): the contract the UI calls
- [Exception Handling](/core/exceptions): the problem details the error template renders
- [Example Application](/example/)
