# How Spring Security Derives `{baseUrl}` and `{registrationId}`

## 1. Introduction

Spring Security OAuth2 Client supports the following redirect URI template:

```text
{baseUrl}/login/oauth2/code/{registrationId}
```

Spring Security automatically replaces the placeholders when creating an OAuth2 authorization request.

There are two important placeholders:

- **`{baseUrl}`** - Derived from the incoming HTTP request received by the Gateway.
- **`{registrationId}`** - Derived from the OAuth2 client registration name configured in the application.

For our project, the final redirect URI is:

```text
http://localhost:8080/login/oauth2/code/oidc-client
```

## 2. OAuth2 Client Configuration

The following configuration is defined in `application.yml`:

```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          oidc-client:
            client-name: "Continue with Spring Authorization Server"
            client-id: "oidc-client"
            client-secret: "${OIDC_CLIENT_SECRET}"
            provider: "spring"
            scope:
              - "openid"
            redirect-uri: "{baseUrl}/login/oauth2/code/{registrationId}"
            client-authentication-method: "client_secret_basic"
            authorization-grant-type: "authorization_code"
```

The important configuration is:

```yaml
registration:
  oidc-client:
    client-id: "oidc-client"
    redirect-uri: "{baseUrl}/login/oauth2/code/{registrationId}"
```

Here, `oidc-client` is the registration ID.

## 3. How Is `{baseUrl}` Derived?

The `{baseUrl}` placeholder is resolved using information from the incoming HTTP request that starts the OAuth2 login process.

Suppose our Spring Cloud Gateway is running at:

```text
http://localhost:8080
```

When the browser sends a request, the Gateway receives information such as:

- Scheme: `http`
- Host: `localhost`
- Port: `8080`

Spring Security uses the request information to determine the application's base URL.

Therefore:

```text
baseUrl = http://localhost:8080
```

### 3.1 Examples

- Application URL: `http://localhost:8080`
  - Base URL: `http://localhost:8080`

- Application URL: `https://example.com`
  - Base URL: `https://example.com`

- Application URL: `https://example.com:8443`
  - Base URL: `https://example.com:8443`

The base URL represents the application's external origin and includes its context path when applicable. It does not include an individual resource path such as `/cashcards/123`.

### 3.2 What Happens Behind a Reverse Proxy?

In production, the Gateway may run behind a reverse proxy or load balancer.

For example:

Browser accesses:

```text
https://api.example.com
```

Reverse proxy forwards the request internally to:

```text
http://gateway:8080
```

If forwarded headers are not configured correctly, the Gateway might generate this incorrect redirect URI:

```text
http://gateway:8080/login/oauth2/code/oidc-client
```

But the expected public redirect URI is:

```text
https://api.example.com/login/oauth2/code/oidc-client
```

To solve this:

- Configure the reverse proxy to send `Forwarded` or `X-Forwarded-*` headers.
- Configure Spring Boot to process forwarded headers.
- Trust forwarded headers only from known reverse proxies.
- Ensure the generated redirect URI matches the URI registered at the Authorization Server.

## 4. How Is `{registrationId}` Derived?

The registration ID comes from the key defined under:

```yaml
spring:
  security:
    oauth2:
      client:
        registration:
```

Consider this configuration:

```yaml
registration:
  oidc-client:
    client-id: "oidc-client"
    client-secret: "${OIDC_CLIENT_SECRET}"
```

Here:

```text
registrationId = oidc-client
```

Spring Security uses this registration ID to identify the corresponding OAuth2 client configuration.

### 4.1 Registration ID vs Client ID

These two values may look identical, but they serve different purposes.

**Registration ID**

- Defined as the YAML configuration key.
- Used internally by Spring Security to identify the client registration.
- Used in the login initiation URL and redirect URI.

**Client ID**

- Represents the OAuth2 client registered with the Authorization Server.
- Used when the client authenticates with the Authorization Server.

For example:

```yaml
registration:
  company-login:
    client-id: "web-portal-client"
    client-secret: "${WEB_PORTAL_CLIENT_SECRET}"
```

In this example:

```text
Registration ID = company-login
Client ID       = web-portal-client
```

The redirect URI will use the registration ID:

```text
{baseUrl}/login/oauth2/code/company-login
```

It will not use the client ID.

## 5. How Does Spring Security Construct the Final Redirect URI?

Our configured redirect URI is:

```text
{baseUrl}/login/oauth2/code/{registrationId}
```

Spring Security replaces both placeholders.

### Step 1: Resolve Base URL

```text
baseUrl = http://localhost:8080
```

### Step 2: Resolve Registration ID

```text
registrationId = oidc-client
```

### Step 3: Replace Placeholders

Original template:

```text
{baseUrl}/login/oauth2/code/{registrationId}
```

Resolved redirect URI:

```text
http://localhost:8080/login/oauth2/code/oidc-client
```

This is the redirect URI included in the OAuth2 authorization request.

The Authorization Server must have this URI registered for the corresponding client.

## 6. How Does the Login Button Trigger This Process?

Our custom login page contains the following link:

```text
/oauth2/authorization/oidc-client
```

This is the Spring Security OAuth2 Client authorization initiation endpoint.

When the user clicks the login button, the following process happens:

1. Browser sends a request to `/oauth2/authorization/oidc-client`.
2. Spring Security identifies the registration ID `oidc-client`.
3. Spring Security loads the corresponding client configuration.
4. Spring Security derives the base URL from the incoming request.
5. Spring Security resolves the redirect URI template.
6. Spring Security creates the OAuth2 authorization request.
7. Browser is redirected to the Authorization Server.

## 7. What Happens After Successful Authentication?

After successful authentication, the Authorization Server redirects the browser to the configured callback URL.

For our application:

```text
/login/oauth2/code/oidc-client
```

The complete callback URL is:

```text
http://localhost:8080/login/oauth2/code/oidc-client
```

The callback contains an authorization code and state parameter.

Spring Security processes the callback:

1. Receives the authorization response.
2. Identifies the client registration using the callback path.
3. Retrieves the corresponding OAuth2 client configuration.
4. Validates the authorization response and state.
5. Exchanges the authorization code for tokens.
6. Validates the OIDC identity response, including the ID token.
7. Establishes the authenticated user session.

In a reactive Spring Cloud Gateway application, Spring Security's reactive OAuth2 login support processes this callback.

## 8. Default OAuth2 Login Callback Endpoint

Spring Security provides the default callback URI pattern:

```text
/login/oauth2/code/{registrationId}
```

This pattern allows multiple OAuth2 client registrations to use the same callback structure.

For example:

**OIDC Client**

```text
/login/oauth2/code/oidc-client
```

**Another Login Client**

```text
/login/oauth2/code/another-login
```

The registration ID identifies which client configuration should be used when processing the callback.

## 9. Complete OAuth2 Redirect Flow

```text
                Browser / User
                       |
                       |
                       v
             Spring Cloud Gateway
                  Port 8080
                       |
                       v
                  Login Page
                       |
                       v
        /oauth2/authorization/oidc-client
                       |
                       v
              Spring Security
                       |
                       v
           Identify Registration ID
                 oidc-client
                       |
                       v
             Resolve Base URL
           http://localhost:8080
                       |
                       v
            Construct Redirect URI
                       |
                       v
 http://localhost:8080/login/oauth2/code/oidc-client
                       |
                       v
       Spring Authorization Server
                  Port 9000
                       |
                       v
              User Authentication
                       |
                       v
              Authorization Code
                       |
                       v
              Gateway Callback
                       |
                       v
                Token Exchange
                       |
                       v
          Access Token and ID Token
                       |
                       v
            Authenticated Session
```

## 10. Troubleshooting

### 10.1 Redirect URI Contains an Internal Hostname

**Possible cause:**

The Gateway is behind a reverse proxy and forwarded headers are not being processed correctly.

**Solution:**

- Check the proxy forwarded headers.
- Check Spring Boot forwarded-header configuration.
- Verify that only trusted proxies can supply forwarded headers.

### 10.2 Redirect URI Mismatch

**Possible cause:**

The redirect URI generated by the Gateway does not match the URI registered at the Authorization Server.

**Check the following:**

- HTTP vs HTTPS.
- Hostname.
- Port.
- Application context path.
- Callback path.
- Registration ID.

### 10.3 Login Initiation Endpoint Returns 404

**Possible cause:**

The registration ID is incorrect or OAuth2 Client login support is not configured.

Verify:

```text
/oauth2/authorization/oidc-client
```

Also verify the registration key:

```yaml
registration:
  oidc-client:
```

### 10.4 Wrong Client Registration Is Selected

**Possible cause:**

The registration ID in the login URL does not match the intended client registration.

Verify the registration key in `application.yml` and the registration ID in the login URL.

## 11. Final Summary

Spring Security automatically resolves the redirect URI template:

```text
{baseUrl}/login/oauth2/code/{registrationId}
```

The two placeholders have different sources:

- `{baseUrl}` comes from the incoming HTTP request's externally visible origin and application context path, where applicable.
- `{registrationId}` comes from the client registration key under `spring.security.oauth2.client.registration`.

For our project:

```text
baseUrl        = http://localhost:8080
registrationId = oidc-client
```

Therefore, the final redirect URI is:

```text
http://localhost:8080/login/oauth2/code/oidc-client
```

**Key Takeaway:**

- `baseUrl` identifies where the Gateway is externally accessible.
- `registrationId` identifies which OAuth2 client configuration Spring Security should use.
- The resolved redirect URI tells the Authorization Server where to redirect the browser after authentication.
- Spring Security processes the callback and completes the OAuth2/OIDC login process.