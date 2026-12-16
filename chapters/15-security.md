# 15. Security

Cross-site scripting (XSS) and how to prevent it, Content Security Policy basics, Trusted Types, prototype pollution, where to store tokens, CSRF, and what CORS does and does not protect.

[Back to contents](../README.md#contents)

---

### 1. What is cross-site scripting (XSS), and what are its main types? `Junior`

<details>
<summary>Show answer</summary>

XSS is an attack where an attacker gets **their JavaScript to run in your page**, in your users' browsers, with your origin's privileges. The script can read data on the page, call your APIs as the user, read non-HttpOnly cookies and `localStorage`, change the UI to phish credentials, or log keystrokes.

The main types:

- **Stored XSS**: the payload is saved on the server (a comment, a profile name, a product review) and served to every visitor.
- **Reflected XSS**: the payload is in the request (a URL parameter, a form field) and the server echoes it into the response.
- **DOM-based XSS**: the vulnerability is entirely in client-side code, which takes data from a source the attacker controls (`location.hash`, `location.search`, `postMessage`, `document.referrer`) and passes it to a dangerous **sink** (`innerHTML`, `outerHTML`, `insertAdjacentHTML`, `document.write`, `eval`, `setTimeout` with a string, `javascript:` URLs in `href`).

```js
// DOM-based XSS: https://example.com/#<img src=x onerror=alert(1)>
document.querySelector('#welcome').innerHTML = `Hello ${decodeURIComponent(location.hash.slice(1))}`;
```

</details>

### 2. How do you prevent XSS in front-end code? `Mid`

<details>
<summary>Show answer</summary>

1. **Treat data as text, not code.** Use `textContent`, `setAttribute` for normal attributes, `createElement` and `append`. These never parse HTML.
2. **Let your framework escape output.** React, Vue, Angular and server-side template engines escape interpolated values by default. Their escape hatches (`dangerouslySetInnerHTML`, `v-html`, `{!! !!}` in Blade, `|safe` in many template languages) are where XSS comes back.
3. **Sanitize when you must render user HTML** (rich-text comments, Markdown output) with a maintained sanitizer such as DOMPurify, configured with an allow-list. Do not write your own HTML sanitizer with regular expressions.
4. **Validate URLs** before putting them in `href` or `src`: allow only `https:` (and maybe `mailto:`), because `javascript:` URLs execute code.
5. **Never pass strings to code-evaluating APIs**: `eval`, `new Function`, `setTimeout('code')`.
6. **Add defence in depth**: a strict Content Security Policy, Trusted Types, and `HttpOnly` cookies.

Escaping must match the **context**. HTML-escaping is correct for element content and quoted attributes, but not for URLs, inline JavaScript or CSS:

```js run
function escapeHtml(value) {
  return String(value)
    .replaceAll('&', '&amp;')
    .replaceAll('<', '&lt;')
    .replaceAll('>', '&gt;')
    .replaceAll('"', '&quot;')
    .replaceAll("'", '&#39;');
}

function isSafeUrl(value) {
  try {
    const url = new URL(value, 'https://example.com');
    return ['https:', 'mailto:'].includes(url.protocol);
  } catch {
    return false;
  }
}

console.log(escapeHtml('<img src=x onerror="alert(1)">')); // → &lt;img src=x onerror=&quot;alert(1)&quot;&gt;
console.log(isSafeUrl('javascript:alert(1)'));            // → false
console.log(isSafeUrl('JaVaScRiPt:alert(1)'));            // → false
console.log(isSafeUrl('/profile/42'));                    // → true
console.log(isSafeUrl('https://www.asimsaleem.dev'));     // → true
```

Note that `&` must be replaced first, otherwise you would double-escape the entities you just created.

</details>

### 3. What is a Content Security Policy (CSP), and how do you start using one? `Mid`

<details>
<summary>Show answer</summary>

A CSP is an HTTP response header (`Content-Security-Policy`) that tells the browser **which sources of scripts, styles, images, frames and connections are allowed** on a page. If an attacker manages to inject a `<script>` or an inline event handler, the browser refuses to run it. It is a second line of defence against XSS, not a replacement for escaping.

A modern, **strict CSP** is based on nonces (or hashes) rather than long domain allow-lists, which are often bypassable:

```http
Content-Security-Policy:
  script-src 'nonce-R4nd0mPerRequest' 'strict-dynamic';
  object-src 'none';
  base-uri 'none';
  frame-ancestors 'self'
```

```html
<script nonce="R4nd0mPerRequest" src="/js/app.js"></script>
```

- `'nonce-...'` allows only scripts carrying that nonce. The server must generate a **new, unpredictable nonce for every response**.
- `'strict-dynamic'` lets those trusted scripts load further scripts they create.
- Inline event handlers (`onclick="..."`) and `javascript:` URLs are blocked, so move them into script files.
- `object-src 'none'` blocks plugins, and `base-uri 'none'` stops attackers from changing relative script URLs with an injected `<base>` tag.
- `frame-ancestors` controls who may embed your page in a frame (clickjacking protection, the modern replacement for `X-Frame-Options`).

Roll it out safely with **`Content-Security-Policy-Report-Only`** plus a reporting endpoint first, fix the violations, then enforce. (The header is written on several lines here for readability; send it on one line.)

</details>

### 4. What are Trusted Types? `Senior`

<details>
<summary>Show answer</summary>

Trusted Types is a browser API that locks down DOM XSS sinks. With the CSP directive `require-trusted-types-for 'script'`, sinks such as `innerHTML`, `outerHTML`, `insertAdjacentHTML`, `document.write`, `eval` and script `src` assignments **reject plain strings**. They only accept special objects created by a **policy** that you define and review in one place.

```js
// Content-Security-Policy: require-trusted-types-for 'script'; trusted-types sanitize-html

const policy = trustedTypes.createPolicy('sanitize-html', {
  createHTML: (input) => DOMPurify.sanitize(input),
});

element.innerHTML = policy.createHTML(userComment); // allowed
element.innerHTML = userComment;                    // throws a TypeError
```

This turns "every `innerHTML` in the codebase might be a vulnerability" into "only the policies need review". Trusted Types originated in Chromium-based browsers; check current support for the browsers you target, and note that the CSP directive is simply ignored where it is not supported, so it is safe to deploy as an extra layer. Start in report-only mode to find violations.

</details>

### 5. What is prototype pollution, and how do you prevent it? `Senior`

<details>
<summary>Show answer</summary>

Prototype pollution happens when attacker-controlled keys such as `__proto__`, `constructor` or `prototype` reach code that recursively merges, clones or sets nested properties. Writing to `obj.__proto__.isAdmin` modifies **`Object.prototype`**, so **every object** in the process suddenly has `isAdmin`. This can lead to authorization bypasses, denial of service, or remote code execution when a polluted property reaches a dangerous option in a library.

```js run
function unsafeMerge(target, source) {
  for (const key of Object.keys(source)) {
    if (typeof source[key] === 'object' && source[key] !== null) {
      target[key] ??= {};
      unsafeMerge(target[key], source[key]);
    } else {
      target[key] = source[key];
    }
  }
  return target;
}

const payload = JSON.parse('{"__proto__": {"isAdmin": true}}'); // e.g. a request body
unsafeMerge({}, payload);

const user = {};
console.log(user.isAdmin); // → true
delete Object.prototype.isAdmin; // undo the damage for this demo

const BLOCKED = new Set(['__proto__', 'constructor', 'prototype']);
function safeMerge(target, source) {
  for (const key of Object.keys(source)) {
    if (BLOCKED.has(key)) continue;
    const value = source[key];
    if (typeof value === 'object' && value !== null) {
      if (!Object.hasOwn(target, key)) target[key] = {};
      safeMerge(target[key], value);
    } else {
      target[key] = value;
    }
  }
  return target;
}

safeMerge({}, JSON.parse('{"__proto__": {"isAdmin": true}}'));
console.log({}.isAdmin); // → undefined
```

`JSON.parse` creates `__proto__` as a normal own property, which is why the payload survives parsing and only becomes dangerous when copied with `target[key] = ...`.

Defences: block those keys in merge, clone and "set by path" helpers; use `Map` or `Object.create(null)` for dictionaries built from user input; validate request bodies against a schema that rejects unknown keys; keep dependencies updated (many advisories concern this); and in Node consider `--disable-proto=delete` or freezing `Object.prototype` in hardened services.

</details>

### 6. Where should you store authentication tokens in the browser, and what is CSRF? `Mid`

<details>
<summary>Show answer</summary>

**`localStorage` / `sessionStorage`**: readable by any JavaScript on the origin, so a single XSS bug can steal the token and use it from anywhere.

**Cookies with `HttpOnly; Secure; SameSite`**: JavaScript cannot read an `HttpOnly` cookie, so XSS cannot exfiltrate the token (although it can still make requests as the user while the page is open). For browser-based apps talking to their own backend, this is usually the safer default:

```http
Set-Cookie: session=abc123; HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=3600
```

Cookies bring a different risk: **CSRF (cross-site request forgery)**. Browsers attach cookies automatically, so a malicious site could make the user's browser send a request (a form `POST` to `/transfer`) that carries their session cookie. Defences:

- **`SameSite=Lax`** or `Strict` stops cookies from being sent on most cross-site requests. Set it explicitly: Chromium-based browsers treat a cookie without the attribute as `Lax`, but not every browser does;
- **CSRF tokens** for state-changing requests (frameworks like Laravel and Django include this);
- checking the `Origin` header (or `Sec-Fetch-Site`) on the server;
- never changing state with `GET` requests.

XSS and CSRF are different: **XSS runs the attacker's code inside your origin**; **CSRF tricks the browser into sending a request from another origin** without reading the response. A successful XSS defeats CSRF protections, so preventing XSS comes first.

</details>

### 7. Does CORS protect your API from attacks? `Mid`

<details>
<summary>Show answer</summary>

Not in the way many people think. CORS (Cross-Origin Resource Sharing) **relaxes** the browser's same-origin policy: by default, JavaScript on `site-a.com` cannot read responses from `api.site-b.com`, and CORS headers such as `Access-Control-Allow-Origin` let the API **allow** specific origins to read them.

What CORS does **not** do:

- It does not stop requests from `curl`, Postman, servers or scripts: **only browsers enforce it**.
- It does not authenticate users. Your API still needs authentication and authorization on every endpoint.
- It does not necessarily prevent a request from **being sent**. "Simple" requests (such as a form-style `POST`) reach the server, and only reading the response is blocked; that is why CSRF protection is still needed. Non-simple requests (custom headers, `PUT`, JSON content type) trigger a **preflight** `OPTIONS` request first.

Configuration mistakes to avoid:

```http
# Dangerous: reflecting any Origin while allowing credentials
Access-Control-Allow-Origin: https://evil.example
Access-Control-Allow-Credentials: true
```

Use an explicit allow-list of origins, only allow credentials when needed, and remember that `Access-Control-Allow-Origin: *` cannot be combined with credentials.

</details>

---

[&larr; Previous: Performance](14-performance.md) | [Next: Modern JavaScript Features &rarr;](16-modern-features.md)
