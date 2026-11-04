# Spring Security OAuth2, OpenID Connect (OIDC) and Spring Cloud Gateway

## 1. Introduction

This wiki explains how OAuth2 and OpenID Connect (OIDC) authentication work in the Spring Boot microservices project.

The application uses the following components:

- **Spring Authorization Server** - Authenticates users and issues authorization codes and tokens.
- **Spring Cloud Gateway** - Provides the entry point for client requests and routes requests to downstream services.
- **Spring Security OAuth2 Client** - Starts OAuth2 login and manages authorized clients.
- **OpenID Connect (OIDC)** - Adds user authentication and identity information on top of OAuth2.
- **Token Relay** - Forwards an authorized client's access token to a downstream service.
- **CashCard Service** - Handles cash card operations.
- **Purchase Service** - Handles purchase operations.

The main objective is to understand how a user logs in, how Spring Security manages authentication, and how the gateway communicates with downstream microservices.

## 2. Project Architecture

### 2.1 Application Components

- **Spring Cloud Gateway**
  - Port: `8080`
  - Responsibility: Entry point for client requests.

- **Spring Authorization Server**
  - Port: `9000`
  - Responsibility: User authentication and token issuing.

- **CashCard Service**
  - Port: `8090`
  - Responsibility: Cash card operations.

- **Purchase Service**
  - Port: `8091`
  - Responsibility: Purchase operations.

### 2.2 High-Level Architecture

```text
Browser / User
      |
      v
Spring Cloud Gateway (8080)
      |
      v
Custom Login Page
      |
      v
OAuth2 Authorization Request
      |
      v
Spring Authorization Server (9000)
      |
      v
User Authentication and Consent
      |
      v
Authorization Code
      |
      v
Token Exchange
      |
      v
Access Token and ID Token
      |
      v
Authenticated Gateway Session
      |
      v
Spring Cloud Gateway
      |
      +------------------------+
      |                        |
      v                        v
CashCard Service (8090)   Purchase Service (8091)
```

### 2.3 Authentication Flow

1. The user opens a protected application URL through the gateway.
2. Spring Security checks whether the user is authenticated.
3. If the user is not authenticated, the gateway displays the login page.
4. The user clicks **Continue with Spring Authorization Server**.
5. The browser is redirected to the Authorization Server.
6. The user authenticates and grants consent when required.
7. The Authorization Server redirects the browser to the gateway with an authorization code.
8. The gateway exchanges the authorization code for tokens.
9. Spring Security validates the OIDC response and establishes the authenticated session.
10. The gateway routes subsequent requests to the appropriate downstream service.

## 3. Custom Login Page

The custom login page provides a user interface for starting the OAuth2 login process.

The page contains:

- A user icon.
- A `LOG IN` heading.
- A **Continue with Spring Authorization Server** button.
- Bootstrap styling.
- Font Awesome icons.

### 3.1 Login Button

The login button points to this Spring Security endpoint:

```text
/oauth2/authorization/oidc-client
```

The URL is:

```text
/oauth2/authorization/oidc-client
```

This is the Spring Security OAuth2 Client authorization endpoint.

When the user clicks the link:

1. Spring Security identifies the client registration named `oidc-client`.
2. Spring Security creates an OAuth2 authorization request.
3. The browser is redirected to the Authorization Server.
4. The Authorization Server handles user authentication.

**Important:** The custom login page does not authenticate the user itself. It only starts the OAuth2 login process. The user's credentials are entered at the Authorization Server.

### 3.2 Login Callback

After successful authentication, the Authorization Server redirects the browser to the gateway callback:

```text
/login/oauth2/code/oidc-client
```

This matches the configured redirect URI:

```text
{baseUrl}/login/oauth2/code/{registrationId}
```

Spring Security processes the callback, exchanges the authorization code for tokens, validates the OIDC response, and establishes the authenticated session.

## 4. Gateway Session Configuration

The gateway uses the following configuration:

```yaml
server:
  reactive:
    session:
      cookie:
        name: "GATEWAYSESSIONID"
```

### 4.1 Explanation

- `server.reactive.session` configures the reactive web session.
- `cookie.name` sets the session cookie name.
- `GATEWAYSESSIONID` is the custom cookie name sent by the browser.

After successful login, Spring Security maintains the authenticated session. The browser sends the session cookie with subsequent requests to the gateway.

**Important:** The session cookie is not an OAuth2 access token or an OIDC ID token. It identifies the user's gateway session.

For production, use HTTPS and configure appropriate secure cookie attributes and session protections.

## 5. Spring Security Logging

The configuration enables detailed Spring Security logging:

```yaml
logging:
  level:
    org.springframework.security: TRACE
```

TRACE logging can help developers investigate:

- Authentication processing.
- OAuth2 authorization requests.
- Security filter execution.
- Authentication success and failure.
- Security context management.
- OAuth2 callback processing.

**Note:** TRACE logging produces a large amount of detail. Use it for local development and troubleshooting, not as a default production logging level. Avoid logging credentials, authorization codes, access tokens, refresh tokens, or session identifiers.

## 6. OAuth2 Client Registrations

The gateway defines four client registrations. Each registration has a different purpose.

### 6.1 OIDC Client

```yaml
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

**Purpose:** This registration is used to sign users in through OpenID Connect.

Important properties:

- `client-name`: Friendly name of the login provider.
- `client-id`: Client identifier registered at the Authorization Server.
- `client-secret`: Secret used by the gateway to authenticate as this client.
- `provider`: References the provider configuration named `spring`.
- `scope`: Requests the `openid` scope.
- `redirect-uri`: Callback URL used after authentication.
- `client-authentication-method`: Uses HTTP Basic client authentication at the token endpoint.
- `authorization-grant-type`: Uses the Authorization Code grant.

#### Why is the `openid` scope required?

```yaml
scope:
  - "openid"
```

The `openid` scope makes the authorization request an OpenID Connect request.

The Authorization Server returns an ID token containing identity claims about the authenticated user.

- The **ID token** provides identity information to the client.
- The **access token** is used to access protected resources.

### 6.2 Gateway Client

```yaml
gateway-client:
  client-name: "Gateway Client"
  client-id: "gateway-client"
  client-secret: "${GATEWAY_CLIENT_SECRET}"
  provider: "spring"
  scope:
    - "cashcard:read"
    - "cashcard:write"
    - "purchase:read"
  client-authentication-method: "client_secret_basic"
  authorization-grant-type: "client_credentials"
```

**Purpose:** This registration represents the gateway application when it needs an access token for service-to-service communication.

The Client Credentials flow works as follows:

1. The gateway authenticates using its client ID and client secret.
2. The Authorization Server validates the client.
3. The Authorization Server issues an access token.
4. The gateway uses that token when making requests to downstream services.

There is no interactive user login in the Client Credentials grant.

The token represents the gateway application, not the currently logged-in user.

### 6.3 CashCard Client

```yaml
cashcard-client:
  client-name: "CashCard Client"
  client-id: "cashcard-client"
  client-secret: "${CASHCARD_CLIENT_SECRET}"
  provider: "spring"
  scope:
    - "cashcard:read"
    - "cashcard:write"
  redirect-uri: "{baseUrl}/authorize/{registrationId}"
  client-authentication-method: "client_secret_basic"
  authorization-grant-type: "authorization_code"
```

**Purpose:** This registration is intended for obtaining authorization for cash card operations on behalf of a signed-in user.

Requested scopes:

- `cashcard:read` - Read cash card information.
- `cashcard:write` - Create or update cash card information.

The Authorization Server must allow the client and grant the requested scopes.

The configured redirect URI is different from the default OAuth2 login callback. The application must implement and configure the corresponding callback handling for this URI.

### 6.4 Purchase Client

```yaml
purchase-client:
  client-name: "Purchase Client"
  client-id: "purchase-client"
  client-secret: "${PURCHASE_CLIENT_SECRET}"
  provider: "spring"
  scope:
    - "purchase:read"
  redirect-uri: "{baseUrl}/authorize/{registrationId}"
  client-authentication-method: "client_secret_basic"
  authorization-grant-type: "authorization_code"
```

**Purpose:** This registration is intended for obtaining authorization for purchase operations on behalf of a signed-in user.

Requested scope:

- `purchase:read` - Read purchase information.

The Authorization Server must allow this client and grant the requested scope.

## 7. OAuth2 Grant Types

The application uses two OAuth2 grant types.

### 7.1 Authorization Code Grant

Configuration:

```yaml
authorization-grant-type: "authorization_code"
```

The Authorization Code grant is used when an application needs authorization on behalf of a user.

The flow is:

1. The user starts login.
2. The browser is redirected to the Authorization Server.
3. The user authenticates and grants consent when required.
4. The Authorization Server returns an authorization code.
5. The gateway exchanges the code for tokens.

This is the grant used by the OIDC login registration.

### 7.2 Client Credentials Grant

Configuration:

```yaml
authorization-grant-type: "client_credentials"
```

The Client Credentials grant is used when an application communicates with another service using its own identity.

The flow is:

1. The gateway sends its client ID and client secret to the token endpoint.
2. The Authorization Server authenticates the client.
3. The Authorization Server issues an access token.
4. The gateway uses the token for service-to-service requests.

No browser login or user authorization is involved.

### 7.3 Main Difference

- **Authorization Code:** Represents access authorized by a user.
- **Client Credentials:** Represents the client application itself.

Use Authorization Code when downstream access must be associated with the signed-in user. Use Client Credentials when the gateway is acting as itself.

## 8. Authorization Server Provider Configuration

The provider configuration is:

```yaml
spring:
  security:
    oauth2:
      client:
        provider:
          spring:
            issuer-uri: "http://localhost:9000"
```

The client registrations reference this provider using:

```yaml
provider: "spring"
```

### 8.1 OIDC Discovery

Spring Security can use the issuer URI to discover the Authorization Server metadata.

The discovery URL is:

```text
http://localhost:9000/.well-known/openid-configuration
```

The metadata describes endpoints and capabilities such as:

- Authorization endpoint.
- Token endpoint.
- UserInfo endpoint.
- JWK Set endpoint.
- Supported scopes.
- Supported response types.
- Supported client authentication methods.

This discovery process avoids manually configuring every endpoint.

### 8.2 Optional Endpoint Configuration

The following values can be configured manually when required:

```yaml
authorization-uri: "${spring.security.oauth2.client.provider.spring.issuer-uri}/oauth2/authorize"
token-uri: "${spring.security.oauth2.client.provider.spring.issuer-uri}/oauth2/token"
user-info-uri: "${spring.security.oauth2.client.provider.spring.issuer-uri}/userinfo"
user-name-attribute: "sub"
```

When the provider discovery metadata supplies these values, manual configuration is generally unnecessary.

**Important:** The issuer URI must match the issuer published by the Authorization Server. In a containerized deployment, `localhost` may refer to the gateway container itself. Use a hostname reachable from the gateway.

## 9. Spring Cloud Gateway Routes

Spring Cloud Gateway forwards requests to the appropriate downstream microservice.

The application defines two routes:

- Purchase Service route.
- CashCard Service route.

### 9.1 Purchase Service Route

```yaml
- id: "purchases"
  uri: "http://localhost:8091"
  predicates:
    - "Path=/cashcards/*/purchases"
  filters:
    - "TokenRelay=gateway-client"
```

Explanation:

- `id`: Unique route identifier.
- `uri`: Purchase Service destination.
- `Path`: Matches purchase-related requests.
- `TokenRelay`: Configures access token relay.

Example request:

```text
GET /cashcards/123/purchases
```

The gateway forwards matching requests to Purchase Service.

### 9.2 CashCard Service Route

```yaml
- id: "cashcards"
  uri: "http://localhost:8090"
  predicates:
    - "Path=/cashcards/**"
  filters:
    - "TokenRelay=gateway-client"
```

Explanation:

- `id`: Unique route identifier.
- `uri`: CashCard Service destination.
- `Path`: Matches cash card-related requests.
- `TokenRelay`: Configures access token relay.

Example request:

```text
GET /cashcards/123
```

The gateway forwards matching requests to CashCard Service.

### 9.3 Why is the Purchase Route First?

The purchase path is more specific than the general cash card path.

The purchase route is placed first so that purchase requests are matched by the intended route before the broader cash card route.

## 10. Understanding TokenRelay

TokenRelay is a Spring Cloud Gateway filter that forwards an OAuth2 access token to a downstream service.

Configuration:

```yaml
filters:
  - "TokenRelay=gateway-client"
```

### 10.1 How TokenRelay Works

1. The gateway identifies the configured OAuth2 client registration.
2. It obtains the associated authorized client's access token.
3. It adds the token to the downstream HTTP request.
4. The downstream service receives the bearer token.
5. The downstream service validates the token.
6. The downstream service checks the required permissions.

Conceptually, the downstream request contains:

```http
Authorization: Bearer <access-token>
```

### 10.2 Important TokenRelay Consideration

The current routes use:

```yaml
TokenRelay=gateway-client
```

This references the Gateway Client registration, which uses the Client Credentials grant.

Therefore, the token represents the gateway application, not the currently logged-in user.

If the intention is to access downstream services on behalf of the signed-in user, verify the TokenRelay registration and authorized-client configuration. The gateway must use the user's authorized access token or an explicitly configured token-exchange mechanism.

Defining `cashcard-client` and `purchase-client` does not automatically make the routes use those registrations.

## 11. Complete End-to-End Authentication Flow

### Step 1: User Opens the Application

The user accesses the gateway:

```text
http://localhost:8080
```

### Step 2: Login Page Appears

If authentication is required and the user is not authenticated, the gateway displays the custom login page.

### Step 3: User Clicks Login

The browser requests:

```text
/oauth2/authorization/oidc-client
```

### Step 4: Gateway Creates Authorization Request

Spring Security identifies the OIDC client registration and creates the authorization request.

### Step 5: Authorization Server Authentication

The browser is redirected to the Authorization Server:

```text
http://localhost:9000
```

The user authenticates at the Authorization Server.

### Step 6: Authorization Code Is Returned

After successful authentication, the Authorization Server redirects the browser to:

```text
/login/oauth2/code/oidc-client
```

The redirect contains an authorization code.

### Step 7: Token Exchange

The gateway exchanges the authorization code for tokens through the token endpoint.

### Step 8: Authentication Is Established

Spring Security validates the OIDC response and establishes the authenticated session.

### Step 9: Gateway Routes Requests

The gateway matches incoming requests to the configured route and applies the route filters.

### Step 10: Downstream Service Receives the Request

The gateway forwards the request with the configured access token.

The downstream service validates the token and checks authorization permissions.

## 12. Security Considerations

- Store client secrets in environment variables or a secret manager.
- Never commit real client secrets to Git.
- Rotate any credentials that have been exposed.
- Use HTTPS in production.
- Avoid TRACE logging in production.
- Do not log authorization codes, access tokens, refresh tokens, client secrets, or session cookies.
- Validate access tokens in downstream services.
- Enforce scope-based authorization.
- Register the correct redirect URIs at the Authorization Server.
- Give each client only the scopes it needs.
- Protect session cookies with appropriate security attributes.
- Confirm whether each downstream route should use a client token or a user-delegated token.

## 13. Troubleshooting

### Login Page Does Not Open

Possible causes:

- OAuth2 Client dependency is missing.
- Client registration is not loaded.
- Login page or security configuration is incorrect.

Check the gateway security configuration and the `oidc-client` registration.

### Login Button Returns 404

Verify the authorization endpoint:

```text
/oauth2/authorization/oidc-client
```

Make sure the registration ID is exactly `oidc-client`.

### Invalid Client Error

Check:

- Client ID.
- Client secret.
- Client authentication method.
- Registered grant type.

### Redirect URI Mismatch

Compare the gateway redirect URI with the redirect URI registered at the Authorization Server.

Expected callback:

```text
/login/oauth2/code/oidc-client
```

### OIDC Discovery Failure

Check:

- Issuer URI.
- Authorization Server availability.
- Network connectivity.
- Discovery endpoint response.
- Issuer value in the metadata.

### 401 Unauthorized

Check whether:

- The gateway sends a bearer token.
- The token is valid.
- The token issuer and signature are accepted by the downstream service.
- TokenRelay is configured correctly.

### 403 Forbidden

Check whether:

- The token contains the required scopes.
- The downstream service maps scopes to authorities correctly.
- The service authorization rules permit the request.

### Wrong Downstream Service

Check route predicates, route order, and destination URIs.

### Wrong Identity Used for a Request

Check the TokenRelay registration and confirm whether the token represents the gateway client or the signed-in user.

## 14. Final Summary

The application uses Spring Security OAuth2 Client and OpenID Connect to authenticate users through Spring Authorization Server.

The custom login page provides the login interface, while Spring Security manages the actual authentication protocol.

The `oidc-client` registration uses the Authorization Code grant with the `openid` scope to authenticate users and obtain an ID token.

The `gateway-client` registration uses Client Credentials to obtain an access token for service-to-service communication.

The CashCard and Purchase client registrations define separate client configurations for user-delegated authorization.

Spring Cloud Gateway routes requests to CashCard Service and Purchase Service. TokenRelay forwards an authorized client's access token to downstream services.

The most important concepts are:

- **Authentication:** Identifies who the user is.
- **Authorization:** Determines what the user or client can access.
- **OAuth2 Access Token:** Grants access to protected resources.
- **OIDC ID Token:** Provides authenticated user identity information.
- **Gateway Session:** Maintains the user's authenticated session.
- **TokenRelay:** Forwards the configured authorized client's access token.

Together, these components provide centralized authentication and API gateway functionality for Spring Boot microservices.
