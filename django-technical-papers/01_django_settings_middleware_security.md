# Django Settings, Middleware, and Security

## 1. Introduction

A Django project is configured through its settings module. The settings module tells Django which applications are installed, which middleware should process requests, how the database is configured, where static files live, and which security-related options are enabled.

This paper explains the settings file, Django's default applications, middleware, common web security risks, and WSGI.

> **Version note:** The examples and terminology are aligned primarily with Django 4.0 documentation, as referenced in the review checklist. Some defaults and recommendations can differ in later Django versions. Always compare security settings with the documentation for the version actually deployed.

## 2. The Django settings file

A newly created project normally contains a `settings.py` module inside the project package. It is a Python module containing configuration variables used by Django.

Common settings include:

- `SECRET_KEY`
- `DEBUG`
- `ALLOWED_HOSTS`
- `INSTALLED_APPS`
- `MIDDLEWARE`
- `ROOT_URLCONF`
- `TEMPLATES`
- `DATABASES`
- `AUTH_PASSWORD_VALIDATORS`
- `STATIC_URL`

### 2.1 What is `SECRET_KEY`?

`SECRET_KEY` is a secret value used by Django's cryptographic signing mechanisms. Django uses it in features such as signed cookies, password-reset tokens, and other security-sensitive operations.

Important points:

- It should be long, random, and difficult to guess.
- It must be kept private.
- It should not be committed to a public Git repository.
- Production deployments should load it from an environment variable or a secret-management service.
- If it is exposed, an attacker may be able to forge values protected by Django's signing mechanisms.
- Rotating the key can invalidate existing signed values, so rotation should be planned.

Example configuration:

```python
import os

SECRET_KEY = os.environ["DJANGO_SECRET_KEY"]
```

This example expects the environment variable to be configured before Django starts. Do not put the real production key directly in source code.

### 2.2 `DEBUG` and `ALLOWED_HOSTS`

`DEBUG` controls whether Django displays detailed debugging information when an error occurs.

- During local development, `DEBUG = True` is useful.
- In production, set `DEBUG = False`.
- Debug pages can expose settings, source details, local paths, and other information useful to an attacker.

When `DEBUG = False`, configure `ALLOWED_HOSTS` with the hostnames that should be allowed to serve the project. This helps protect against attacks that rely on an attacker-controlled `Host` header.

## 3. Default Django applications

A standard Django project created with `startproject` commonly includes these entries in `INSTALLED_APPS`:

| Application | Purpose |
|---|---|
| `django.contrib.admin` | Django's built-in administration site |
| `django.contrib.auth` | Users, groups, permissions, and authentication |
| `django.contrib.contenttypes` | Tracks models installed in the project; used by permissions and generic relations |
| `django.contrib.sessions` | Stores session data between requests |
| `django.contrib.messages` | Temporary messages for users, such as success or error notifications |
| `django.contrib.staticfiles` | Helps manage and serve static files during development and collect them for deployment |

These are the default applications in a typical generated project, not the only applications Django supports.

You can add:

1. **Your own apps**, such as an `ipl` app containing `Match` and `Delivery` models.
2. **Third-party apps**, installed with pip and added to `INSTALLED_APPS`.
3. **Other Django contrib apps**, such as `django.contrib.sites`, `django.contrib.humanize`, `django.contrib.sitemaps`, and `django.contrib.flatpages`, when your project needs them.

Only install applications that your project needs. Each installed app can add models, migrations, commands, templates, or other behavior.

## 4. What is middleware?

Middleware is a framework of hooks that process requests and responses globally.

A simplified request/response flow is:

```text
Browser
  |
  v
Request
  |
  v
Middleware 1
  |
  v
Middleware 2
  |
  v
URL resolver -> View -> Response
  ^
  |
Middleware 2
  |
Middleware 1
  |
  v
Browser
```

Middleware can inspect or modify an incoming request before it reaches a view. It can also inspect or modify the response before it is sent to the browser. Middleware may short-circuit processing by returning a response without calling the view.

Middleware is configured in the `MIDDLEWARE` list in `settings.py`. Order matters: request processing generally follows the listed order, while response processing unwinds in reverse order. Some middleware have ordering requirements because they depend on other middleware.

### 4.1 Common middleware in a generated project

| Middleware | Main responsibility |
|---|---|
| `SecurityMiddleware` | Applies security-related response behavior, such as HTTPS redirects and security headers when configured |
| `SessionMiddleware` | Enables session support and attaches session data to the request |
| `CommonMiddleware` | Provides common conveniences, including URL normalization and some host-related checks |
| `CsrfViewMiddleware` | Helps protect unsafe requests against Cross-Site Request Forgery |
| `AuthenticationMiddleware` | Associates the current user with the request, using session information |
| `MessageMiddleware` | Enables the messages framework |
| `XFrameOptionsMiddleware` | Adds protection against other sites embedding pages in frames, helping mitigate clickjacking |

This is the typical generated list in Django 4.0. A project can add, remove, or reorder middleware, but changes should be made only with an understanding of the behavior being changed.

## 5. Important web security risks

### 5.1 Cross-Site Request Forgery (CSRF)

**CSRF** is an attack in which a malicious website causes a user's browser to send an unwanted request to another site where the user is already authenticated.

For example, a user is signed in to a banking website. The user then visits a malicious website. That site attempts to make the browser submit a request to the bank. Because the browser may automatically include the bank's session cookie, the request could appear authenticated.

Django's `CsrfViewMiddleware` helps defend against this by checking a CSRF token on unsafe requests.

Common protections:

- Keep `CsrfViewMiddleware` enabled.
- Include `{% csrf_token %}` inside POST forms rendered by Django templates.
- For JavaScript requests, send the CSRF token using the expected request header.
- Do not treat GET requests as operations that change important state.
- Do not disable CSRF protection merely to make a form or API request work; understand the authentication and request design first.

Example Django template:

```html
<form method="post">
    {% csrf_token %}
    <button type="submit">Save</button>
</form>
```

CSRF protection is not a substitute for authentication or authorization. It helps establish that an unsafe browser request originated from a page that could access the CSRF token.

### 5.2 Cross-Site Scripting (XSS)

**XSS** occurs when an attacker manages to inject executable script content into a page viewed by other users.

For example, an application displays a user-submitted comment without escaping it. An attacker submits HTML containing JavaScript. If the browser executes that script when another user opens the page, the attacker may be able to perform actions in that user's browser context.

Django's template engine escapes many variable values by default:

```django
<p>{{ comment }}</p>
```

If `comment` contains HTML-like text, Django normally escapes it instead of interpreting it as markup.

Important practices:

- Keep Django template autoescaping enabled.
- Avoid using the `safe` filter or `{% autoescape off %}` with untrusted content.
- Validate and sanitize rich HTML when users are intentionally allowed to submit HTML.
- Do not assume that validation alone prevents XSS; output encoding is essential.
- Treat data from users and external services as untrusted.

### 5.3 Clickjacking

**Clickjacking** is an attack in which a malicious site places a legitimate website inside a hidden or disguised frame. The user believes they are clicking something harmless, but the click may activate a control on the framed site.

Django's `XFrameOptionsMiddleware` can add the `X-Frame-Options` response header. Common values include:

- `DENY`: do not allow the page to be displayed in a frame.
- `SAMEORIGIN`: allow framing only by pages from the same origin.

Django's setting is commonly configured with `X_FRAME_OPTIONS`. Use a restrictive setting unless the application has a real requirement to be framed. For more flexible modern policies, Content Security Policy's `frame-ancestors` directive is also relevant.

### 5.4 Other security concerns

Security is broader than CSRF, XSS, and clickjacking. Django's security documentation also discusses several important areas:

| Risk or concern | Explanation | Defensive approach |
|---|---|---|
| SQL injection | Untrusted input changes the meaning of a database query | Prefer Django ORM parameterized operations; avoid building SQL by string concatenation |
| HTTPS and transport security | HTTP traffic can be read or modified in transit | Use HTTPS; configure secure cookies and HTTPS-related settings correctly |
| Host header attacks | An attacker supplies an unexpected `Host` header | Configure `ALLOWED_HOSTS`; review host-dependent redirects and absolute URLs |
| Session and cookie theft | A stolen session cookie may allow account impersonation | Use HTTPS and secure cookie settings; protect the user's device and browser |
| Password attacks | Weak or reused passwords can be guessed or reused from breaches | Use Django authentication, password validators, rate limiting where appropriate, and secure password practices |
| File upload risks | Uploaded files may contain malicious content or be served unsafely | Validate uploads, limit size, store safely, and avoid trusting file extensions or MIME types alone |
| Information disclosure | Error pages or responses expose internal details | Disable debug mode in production and avoid returning secrets or sensitive data |
| Cross-site scripting through unsafe output | Untrusted content is interpreted as executable browser content | Use output escaping and carefully sanitize intentionally supported HTML |

### 5.5 Security-related settings worth recognizing

The following settings are useful to understand. They should be selected according to the deployment architecture rather than copied blindly.

- `SECURE_SSL_REDIRECT`: redirects eligible requests to HTTPS.
- `SESSION_COOKIE_SECURE`: sends the session cookie only over HTTPS.
- `CSRF_COOKIE_SECURE`: sends the CSRF cookie only over HTTPS.
- `SESSION_COOKIE_HTTPONLY`: prevents ordinary JavaScript from reading the session cookie.
- `SECURE_HSTS_SECONDS`: controls the HTTP Strict Transport Security duration.
- `SECURE_HSTS_INCLUDE_SUBDOMAINS`: includes subdomains in HSTS policy when enabled.
- `SECURE_CONTENT_TYPE_NOSNIFF`: adds a header that helps prevent MIME-type sniffing.
- `X_FRAME_OPTIONS`: controls the X-Frame-Options response header.

Be careful with proxy and load-balancer deployments. HTTPS-related settings must reflect the actual trusted network configuration. A wrong proxy configuration can cause redirect loops or make Django misunderstand whether a request is secure.

## 6. What is WSGI?

**WSGI** stands for **Web Server Gateway Interface**. It is a Python standard that defines how a web server communicates with a Python web application.

A Django project exposes a WSGI application through the project's `wsgi.py` file. In a typical project, that file sets the default settings module and creates the application object:

```python
os.environ.setdefault("DJANGO_SETTINGS_MODULE", "config.settings")

application = get_wsgi_application()
```

A production WSGI server, such as Gunicorn or uWSGI, can load this application and communicate with Django.

Simplified architecture:

```text
Browser
   |
   v
Web server / reverse proxy
   |
   v
WSGI server
   |
   v
Django WSGI application
   |
   v
URL -> View -> Model / Database
```

WSGI is the interface standard; it is not itself a web server. It is traditionally used for synchronous Python web applications. ASGI is a newer interface that supports asynchronous application patterns and protocols such as WebSockets.


## 7. References

- [Django 4.0 settings](https://docs.djangoproject.com/en/4.0/ref/settings/)
- [Django 4.0 middleware](https://docs.djangoproject.com/en/4.0/topics/http/middleware/)
- [Django 4.0 security](https://docs.djangoproject.com/en/4.0/topics/security/)
- [Django 4.0 deployment checklist](https://docs.djangoproject.com/en/4.0/howto/deployment/checklist/)
- [Django 4.0 WSGI deployment](https://docs.djangoproject.com/en/4.0/howto/deployment/wsgi/)
- [Web Server Gateway Interface (WSGI)](https://en.wikipedia.org/wiki/Web_Server_Gateway_Interface)
