# OAuth 2.0 & OpenID Connect (OIDC)

## What is OAuth 2.0?

**OAuth 2.0** is an **authorization framework** that allows a user to grant a third-party application **limited access** to their resources **without sharing their password**.

**Remember:**

> OAuth answers **"What can this application access?"**

Example:

- Yelp can access your contacts
- Yelp never knows your Google password

---

## What is OpenID Connect (OIDC)?

**OpenID Connect (OIDC)** is an **identity layer built on top of OAuth 2.0** that standardizes user authentication.

It tells the client **who the user is** by issuing an **ID Token (JWT)**.

**Remember:**

> OIDC answers **"Who is the user?"**

---

## OAuth Components

| Component            | Meaning                                   | Example                     |
| -------------------- | ----------------------------------------- | --------------------------- |
| Resource Owner       | User who owns the resource                | You                         |
| Client               | Application requesting access             | Yelp                        |
| Authorization Server | Authenticates user & issues tokens        | Google Accounts             |
| Resource Server      | Stores protected resources                | Google Contacts API         |
| Authorization Grant  | Temporary credential (Authorization Code) | `code=abc123`               |
| Redirect URI         | Callback URL after login                  | `https://yelp.com/callback` |
| Access Token         | Used to access Resource Server            | Bearer Token                |
| Scope                | Requested permissions                     | `profile contacts email`    |
| Consent              | User approval screen                      | Allow / Deny                |

---

# Authorization Code Flow (Most Important)

```text
                           OAuth 2.0 Authorization Code Flow

 Resource Owner                         Client (Yelp)                    Authorization Server                 Resource Server
      │                                      │                                    │                                  │
      │ Click "Connect with Google"          │                                    │                                  │
      ├─────────────────────────────────────►│                                    │                                  │
      │                                      │                                    │                                  │
      │                                      │ Redirect User                      │                                  │
      │                                      ├───────────────────────────────────►│                                  │
      │                                      │ response_type=code                 │                                  │
      │                                      │ redirect_uri                       │                                  │
      │                                      │ scope=profile contacts             │                                  │
      │                                      │                                    │                                  │
      │                                      │                                    │ User Login                       │
      │                                      │                                    │ Consent                          │
      │                                      │                                    │                                  │
      │                                      │◄───────────────────────────────────┤                                  │
      │                                      │ Redirect back with                 │                                  │
      │                                      │ Authorization Code                 │                                  │
      │                                      │                                    │                                  │
      │                                      │==== Back Channel (HTTPS) =========►│                                  │
      │                                      │ POST /token                        │                                  │
      │                                      │ Authorization Code                 │                                  │
      │                                      │ Client Secret / PKCE               │                                  │
      │                                      │                                    │                                  │
      │                                      │◄===================================┤                                  │
      │                                      │ Access Token                       │                                  │
      │                                      │                                    │                                  │
      │                                      │──────────────────────────────────────────────────────────────────────►│
      │                                      │ Authorization: Bearer <AccessToken>                                   │
      │                                      │                                                                       │
      │                                      │◄──────────────────────────────────────────────────────────────────────│
      │                                      │ Protected Resource                                                    │
```

### Flow Summary

1. User clicks **Login with Google**
2. Client redirects user to Authorization Server.
3. User logs in.
4. User gives consent.
5. Authorization Server redirects back with **Authorization Code**.
6. Backend exchanges Authorization Code for **Access Token**.
7. Backend calls Resource Server using Access Token.

---

## Why Authorization Code AND Access Token?

### Front Channel (Browser)

- Browser redirects
- Visible in Network tab
- JavaScript can inspect it
- Browser extensions exist
- Less trusted

➡️ Only **Authorization Code** travels here.

---

### Back Channel (Server ↔ Server)

- HTTPS
- SSL/TLS
- Client Secret / PKCE
- No browser involved
- Highly trusted

➡️ **Access Token** is obtained here.

---

## Why not directly return Access Token?

❌ Bad

```text
Browser
   │
Access Token
```

If token leaks, attacker immediately gains access.

---

✅ Good

```text
Browser
   │
Authorization Code
   │
Backend
   │
Access Token
```

Only backend ever sees the Access Token.

---

## PKCE (Proof Key for Code Exchange)

Purpose:

Prevent stolen Authorization Codes from being exchanged. (Used in moible and in absense of backend server)

```text
Client

Generate random:

code_verifier
      │
SHA256
      │
code_challenge

        │
        ▼

Authorization Server

        │
Returns Authorization Code
        │
        ▼

Backend sends

Authorization Code
+
code_verifier

        │
        ▼

Authorization Server

SHA256(code_verifier)
       ==
code_challenge ?

YES → Access Token

NO  → Reject
```

### Remember

> Authorization Code **alone is useless** without the matching `code_verifier`.

---

# OAuth Grant Types

| Grant                   | Channel      | Usage              |
| ----------------------- | ------------ | ------------------ |
| Authorization Code      | Front + Back | ✅ Recommended     |
| Implicit                | Front only   | ❌ Deprecated      |
| Resource Owner Password | Back only    | Legacy             |
| Client Credentials      | Back only    | Machine-to-Machine |

---

# OpenID Connect Adds

OAuth only provides **Authorization**.

OIDC adds **Authentication**.

### Adds

✅ ID Token (JWT)

- User identity
- Email
- Name
- Subject ID

---

✅ UserInfo Endpoint

Additional user information after login.

---

✅ Standard Scopes

```text
openid
profile
email
phone
address
offline_access
```

---

✅ Standardized Login

Works consistently with:

- Google
- Microsoft
- Auth0
- Keycloak
- Strivacity
- Okta

---

# OAuth vs OIDC

| OAuth                 | OpenID Connect               |
| --------------------- | ---------------------------- |
| Authorization         | Authentication               |
| Access Token          | Access Token + ID Token      |
| Resource Access       | User Login + Resource Access |
| Doesn't identify user | Identifies user              |
| No UserInfo endpoint  | UserInfo endpoint            |

---

# Frequently Asked Interview Questions

### What is OAuth?

Authorization framework for delegated access.

---

### What is OIDC?

Identity layer built on OAuth.

---

### Why Authorization Code?

Because browsers are less trusted than servers.

---

### Why PKCE?

Prevents Authorization Code interception attacks.

---

### Difference between ID Token and Access Token?

**ID Token**

- For Client
- Contains User Identity
- JWT

**Access Token**

- For Resource Server
- Grants API access

---

### What is Scope?

Permissions being requested.

Example:

```text
profile
contacts
email
```

---

### What is Consent?

Screen where user approves requested scopes.

---

### Best flow for modern applications?

> **Authorization Code + PKCE + OpenID Connect**

---

# 30-Second Interview Recap

- OAuth = **Authorization Framework**
- OIDC = **Identity Layer over OAuth**
- Resource Owner = User
- Client = Application
- Authorization Server = Issues Tokens
- Resource Server = Stores APIs/Data
- Authorization Code = Temporary Credential
- Access Token = Access Resource
- Scope = Permissions
- Consent = User Approval
- PKCE = Protects Authorization Code
- ID Token = User Identity (OIDC)
- Authorization Code + PKCE = **Industry Standard**
