# 🔐 Security

This page describes how security is designed and implemented in the project: how users are authenticated, how tokens are stored and renewed, how traffic is protected, and which classes of attacks the application defends against.

---

## 📋 Overview

| Area | Solution |
|------|----------|
| **Authentication** | Cookie-based JWT with short-lived access token + refresh token |
| **Framework** | Spring Security |
| **JWT library** | `io.jsonwebtoken` (JJWT) |
| **Transport** | HTTPS / SSL on both backend and frontend (secure connections only) |
| **Cookie protection** | `HttpOnly` + `Secure` + `SameSite=None` — not readable from JavaScript, sent over HTTPS only |
| **CSRF protection** | XSRF token read from cookie and sent in request header |
| **Cross-origin policy** | CORS configured on the backend |
| **Authorization** | Role-based access control (RBAC) enforced server-side |
| **Password storage** | Hashed with **BCrypt** — no plain-text passwords in the database |
| **Database access** | Parameterized queries via Spring Data JPA — no SQL string concatenation |
| **Token lifetime** | Access token: **5 minutes**; refresh token: **30 days**; automatic silent renewal |

---

## 🔑 Authentication

The application uses **stateless JWT authentication** delivered through cookies, with two token types:

| Token | Purpose | Lifetime | Storage |
|-------|---------|----------|---------|
| **Access token** | Authorizes API requests | **5 minutes** | `HttpOnly` cookie |
| **Refresh token** | Obtains a new access token | **30 days** | `HttpOnly` cookie |

### Why cookies instead of `localStorage`?

Tokens kept in `localStorage` can be read by any script running on the page. Tokens in `HttpOnly` cookies **cannot be accessed from JavaScript at all**, which removes the most common way of stealing a session through XSS.

### Cookie attributes

| Attribute | Value | Effect |
|-----------|-------|--------|
| `HttpOnly` | `true` | Cookie is invisible to JavaScript — protects tokens from XSS theft |
| `Secure` | `true` | Cookie is sent **only over HTTPS**, never over plain HTTP |
| `SameSite` | `None` | Cookie is sent on cross-site requests, which the separate frontend/backend origins require. Browsers only accept `SameSite=None` together with `Secure` |

> Since `SameSite=None` allows cookies on cross-site requests, the **CSRF token** (see below) is the key defense against forged requests.

### Why a 5-minute access token?

Short lifetime limits the damage window: even if an access token were somehow leaked, it becomes useless within minutes.

---

## 🔄 Authentication Flow

```mermaid
sequenceDiagram
    participant U as User / Frontend
    participant B as Backend (Spring Security)

    U->>B: POST /login (credentials) over HTTPS
    B-->>U: Set-Cookie: access token + refresh token (HttpOnly, Secure)
    U->>B: API request (cookies + XSRF header)
    B->>B: Validate JWT, CSRF token and role
    B-->>U: 200 OK / 401 / 403

    Note over U,B: Access token expires after 5 minutes
    U->>B: API request with expired access token
    B-->>U: 401 Unauthorized
    U->>B: Request new access token (refresh token cookie)
    B->>B: Validate refresh token
    B-->>U: Set-Cookie: new access token
    U->>B: Retry original request
    B-->>U: 200 OK
```

### Automatic token renewal

The frontend contains a mechanism that detects an expired access token, automatically requests a new one using the refresh token, verifies the user, and **retries the original request** — so users stay signed in without interruptions while the access token stays short-lived.

---

## 🌐 Transport Security (HTTPS)

- **SSL certificates** are used on both the **backend** and the **frontend**.
- Only **secure (HTTPS) connections** are used — traffic between client and server is encrypted.
- This protects credentials, cookies and tokens from being intercepted or modified in transit.

---

## 🛡️ CSRF Protection

Because authentication relies on cookies, which browsers attach to requests automatically, the application adds **CSRF protection**:

1. The server issues an **XSRF token** in a cookie.
2. The frontend reads this token and sends it in a **request header** with state-changing requests.
3. The backend compares the header value with the cookie value and **rejects requests where they do not match**.

This is especially important with `SameSite=None`, because the browser attaches cookies to cross-site requests. A malicious third-party site can trigger a browser to send cookies, but it cannot read the XSRF cookie or set the matching header — so forged requests fail.

---

## 🔀 CORS

Cross-Origin Resource Sharing (CORS) is configured on the backend so that only the intended frontend origin can make credentialed requests to the API. Requests from other origins are blocked by the browser.

---

## 👥 Authorization (Role-Based Access Control)

Authentication answers *"who are you?"*; authorization answers *"what are you allowed to do?"*.

The application defines four roles:

| Role | Description |
|------|-------------|
| `CUSTOMER` | Regular user placing orders |
| `COOK` | Prepares orders |
| `DELIVERYMAN` | Delivers orders |
| `ADMIN` | Full administrative access |

- Roles are **verified on the backend** for protected endpoints.
- Users without the required role receive **`403 Forbidden`**; unauthenticated requests receive **`401 Unauthorized`**.
- Access control never relies on the frontend alone — hiding a button in the UI is not treated as security.

| Response | Meaning |
|----------|---------|
| `401 Unauthorized` | Missing, invalid or expired credentials |
| `403 Forbidden` | Authenticated, but the role does not permit this action |

---

## 🎯 Attacks the Application Defends Against

| Attack | Protection | Mechanism |
|--------|-----------|-----------|
| **Token theft via XSS** | ✅ Mitigated | `HttpOnly` cookies — JavaScript cannot read the tokens |
| **Cookie leakage over insecure channels** | ✅ Protected | `Secure` flag — cookies are sent only over HTTPS |
| **CSRF (Cross-Site Request Forgery)** | ✅ Protected | XSRF token from cookie must match request header |
| **Man-in-the-Middle / eavesdropping** | ✅ Protected | HTTPS/SSL only — traffic is encrypted |
| **Session hijacking / token replay** | ✅ Limited | 5-minute access token; stolen tokens expire quickly |
| **Unauthorized cross-origin requests** | ✅ Protected | CORS restricts allowed origins |
| **Privilege escalation / broken access control** | ✅ Protected | Server-side role checks via Spring Security |
| **Forged or tampered tokens** | ✅ Protected | JWT signature is verified on every request |
| **Unauthenticated access to protected resources** | ✅ Protected | Spring Security filter chain rejects requests without a valid token |
| **SQL injection** | ✅ Protected | Spring Data JPA / Hibernate use parameterized queries; user input is never concatenated into SQL |
| **Password leakage from the database** | ✅ Mitigated | Passwords are stored as salted BCrypt hashes, not in plain text |

> **Note:** `HttpOnly` cookies do not prevent XSS itself — they prevent an XSS attack from *stealing the tokens*. Input sanitization and output encoding remain good practice as defense in depth.

---

## 🧰 Technology Summary

| Component | Technology |
|-----------|-----------|
| Backend security | Spring Security |
| Token handling | JJWT (`io.jsonwebtoken`) |
| Password hashing | BCrypt |
| Data access | Spring Data JPA (parameterized queries) |
| Session model | Stateless, cookie-based JWT |
| Encryption in transit | SSL/TLS (HTTPS) |
| Browser protections | `HttpOnly` / `Secure` / `SameSite=None` cookies, CORS, CSRF token |

---

## 🚧 Planned Improvements

| Improvement | Goal |
|-------------|------|
| **Rate limiting on login and auth endpoints** (reverse proxy such as NGINX/Apache, or application level) | Slow down brute-force and credential-stuffing attempts |
| **Account lockout / progressive delays** after repeated failed logins | Limit password guessing per account |

---

## ✅ Key Takeaways

- **Defense in depth** — multiple independent layers instead of a single protection.
- **Short-lived access tokens** with seamless refresh for a good user experience.
- **Tokens are never exposed to JavaScript.**
- **Authorization is enforced on the server**, where it cannot be bypassed from the client.
