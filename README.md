Overview
Demonstrated complete OIDC (OpenID Connect) authentication flow using Auth0 as the Identity Provider and oidcdebugger.com as the testing tool. Successfully obtained, decoded, and validated JWT (JSON Web Token) tokens including ID Token and Access Token.
Key Achievement: Understand modern web authentication using JSON Web Tokens instead of XML-based SAML.

What I Built
OIDC Authentication Flow
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  User (oidcdebugger.com)                               │
│     ↓                                                   │
│  1. Click "SEND REQUEST"                               │
│     ↓                                                   │
│  Auth0 Authorization Endpoint                          │
│  (dev-s6ejznhiqqfh38eh.ca.auth0.com/authorize)        │
│     ↓                                                   │
│  2. User authenticates (email + password)              │
│     ↓                                                   │
│  3. Auth0 generates JWT tokens:                        │
│     - ID Token (user identity)                         │
│     - Access Token (authorization)                     │
│     ↓                                                   │
│  4. Auth0 redirects back to oidcdebugger.com          │
│     ↓                                                   │
│  5. Tokens received and decoded                        │
│     ↓                                                   │
│  User authenticated ✓ (no password re-entry)          │
│                                                         │
└─────────────────────────────────────────────────────────┘

Configuration Details
ComponentValueIdentity Provider (IdP)Auth0IdP Domaindev-s6ejznhiqqfh38eh.ca.auth0.comAuthorization Endpointhttps://dev-s6ejznhiqqfh38eh.ca.auth0.com/authorizeTesting Tool (SP)oidcdebugger.comRedirect URIhttps://oidcdebugger.com/debugClient IDcw4F3CZSOFL2a2IieQNDWy85Cghdpgk6Scope Requestedopenid email profileResponse Typecode token id_tokenPKCESHA-256 (Proof Key for Code Exchange)ProtocolOAuth 2.0 + OpenID Connect

OIDC Protocol Explained
The Flow
Step 1: Authorization Request
GET https://dev-s6ejznhiqqfh38eh.ca.auth0.com/authorize
  ?client_id=cw4F3CZSOFL2a2IieQNDWy85Cghdpgk6
  &redirect_uri=https://oidcdebugger.com/debug
  &scope=openid email profile
  &response_type=code token id_token
  &code_challenge=rN_DDVpEjI4jdqw2L8cice25AmJqzHiQKXp9b9amMYM
  &code_challenge_method=S256
  &state=vxr2qmtz1h
  &nonce=9gqs6gcwgjd
Step 2: User Authenticates at Auth0

Email: testuser@example.com
Password: TestPassword123!

Step 3: Authorization Server Response
Auth0 generates and sends back:

Authorization Code: ey... (temporary, used to obtain tokens)
ID Token: JWT containing user identity
Access Token: JWT containing authorization scopes

Step 4: Browser Auto-Posts Tokens Back

Response arrives at oidcdebugger.com
Tokens decoded and displayed


JWT Token Structure
What is a JWT?
A JWT is three Base64-encoded strings separated by dots:
eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9
.
eyJzdWIiOiJhdXRoMHx1c2VyX2lkIiwib...
.
TJVA95U_eW77ALA4Faa9Q8LJr5N0X2kY2...
Breaking it down:

Header (first part) — Token metadata
Payload (second part) — User claims and data
Signature (third part) — Cryptographic proof

ID Token Payload Example
json{
  "sub": "auth0|65a0f1d3c2b4a8e0f1234567",
  "email": "testuser@example.com",
  "email_verified": true,
  "name": "Test User",
  "picture": "https://s.gravatar.com/avatar/...",
  "updated_at": "2026-05-22T14:30:45.123Z",
  "iss": "https://dev-s6ejznhiqqfh38eh.ca.auth0.com/",
  "aud": "cw4F3CZSOFL2a2IieQNDWy85Cghdpgk6",
  "iat": 1716355845,
  "exp": 1716442245
}
Key Claims:

sub (subject): Unique user identifier
email: User's email address
email_verified: Whether email is verified
name: User's full name
iss (issuer): Who created the token (Auth0)
aud (audience): Who token is for (your app's Client ID)
iat (issued at): Unix timestamp when created
exp (expiration): Unix timestamp when it expires

Access Token Payload Example
json{
  "iss": "https://dev-s6ejznhiqqfh38eh.ca.auth0.com/",
  "sub": "auth0|65a0f1d3c2b4a8e0f1234567",
  "aud": "GoogleCalendarAPI",
  "iat": 1716355845,
  "exp": 1716442245,
  "scope": "openid profile email",
  "gty": "authorization_code"
}
Key Differences from ID Token:

aud is the API identifier, not the app
Contains scope (what you're authorized to do)
No personal user details (email, name)
Used for API calls, not authentication


JWT Signature Validation
How It Works

Auth0 signs the JWT using its private key (RS256 algorithm)
Your app receives the JWT
Your app verifies the signature using Auth0's public certificate
If signature is valid → Token came from Auth0 and wasn't tampered with
If signature is invalid → Token is rejected (security violation)

Why It Matters
Without signature validation:

❌ Attacker could send fake JWT saying "user is admin"
❌ Attacker could modify claims (change email, name, etc.)
❌ No way to verify token came from Auth0

With signature validation:

✅ Proof that Auth0 created the token
✅ Proof that claims haven't been modified
✅ Complete trust in user identity


SAML vs OIDC Comparison
AspectSAML (Lab 2)OIDC (Lab 3)FormatXMLJSON Web Token (JWT)Token SizeLarge (1-5 KB)Small (0.5-2 KB)ComplexityComplexSimpleUse CaseEnterprise SSOModern web/mobileExampleOkta, Azure AD, SalesforceAuth0, Google, MicrosoftBest ForLarge organizationsSaaS, startupsConfigurationMany optionsStandardizedMobile SupportDifficultNative supportWhen to UseEnterprise requirementDefault choice
Real-World Example
SAML (Enterprise):
A Fortune 500 company uses SAML for SSO across 100+ internal apps through Okta.
OIDC (SaaS):
A startup uses OIDC for authentication via Auth0, easily integrating web and mobile apps.

Token Expiration & Refresh
Why Tokens Expire

Security: Stolen token has limited window of use
Compliance: Regulations require session limits
Freshness: User's permissions might have changed

ID Token Expiration

Typically: 1 hour
Purpose: Identify who you are
When expired: User must re-authenticate

Access Token Expiration

Typically: 1 hour (short) or 24 hours (longer)
Purpose: Call APIs on user's behalf
When expired: Use refresh token to get new one

Refresh Token

Long-lived (days or months)
Purpose: Get new access tokens without re-login
Secure storage: Must be stored securely (not in localStorage)


PKCE: Extra Security Layer
PKCE = Proof Key for Code Exchange
Why It's Needed
In Authorization Code flow:

App gets authorization code
But if attacker intercepts it, they can exchange it for tokens
PKCE prevents this

How It Works
App generates: code_verifier = "random_string_43_chars"
App hashes it: code_challenge = SHA256(code_verifier)

App sends authorization request with code_challenge
Auth0 stores code_challenge

User authenticates
Auth0 returns authorization code

App exchanges code for tokens
App includes code_verifier in request

Auth0 verifies: SHA256(code_verifier) == code_challenge
If match → tokens are valid
If no match → tokens rejected
Result: Even if attacker gets the code, they can't use it without the code_verifier.

Interview Q&A
Q: What's the difference between SAML and OIDC?
A: SAML is older and XML-based, mostly used in enterprise (Okta, Azure AD). OIDC is modern and JSON-based, used in SaaS and startups (Auth0, Google). Both solve authentication, but OIDC is lighter weight and easier to work with on web/mobile. SAML has bigger payloads and more complexity.
Q: Walk me through OIDC flow.
A: User clicks login on your app. App redirects to Auth0 with an OIDC request including client ID, scopes, and redirect URI. User authenticates with username/password at Auth0. Auth0 verifies credentials and generates JWT tokens (ID Token for identity, Access Token for authorization). Auth0 redirects back to your app with the tokens in the URL. Your app extracts the tokens, validates signatures, and creates a session. User is logged in without ever re-entering password.
Q: What's in a JWT?
A: A JWT has three parts: Header (algorithm info like RS256), Payload (user claims like email, name, expiration), and Signature (cryptographic proof). The header and payload are Base64-encoded (readable), but the signature proves Auth0 created it. The payload contains claims like sub (user ID), email, iss (issuer), aud (audience), iat (issued at), and exp (expiration).
Q: How do you validate a JWT?
A: First, check the signature using the issuer's public certificate. If signature is valid, the token came from Auth0 and wasn't tampered with. Then check the claims: verify aud matches your app's Client ID (proves token is for you), check exp hasn't passed (token not expired), verify iss is Auth0 (correct issuer). Finally, extract user data from payload.
Q: What's PKCE and why is it important?
A: PKCE adds extra security to the Authorization Code flow. Your app generates a random code_verifier, hashes it as code_challenge, and sends that to Auth0. When trading the authorization code for tokens, you send the original code_verifier. Auth0 verifies the hash matches. This prevents attackers from using intercepted authorization codes because they don't have the original verifier.
Q: Why do tokens expire?
A: Security and compliance. If a token is stolen, the thief can only use it until expiration (usually 1 hour). After that, a new token is needed. This limits damage from token theft. Also, if user's permissions change (promotions, role changes), expired tokens force a re-authentication that picks up the changes.
Q: What's the difference between ID Token and Access Token?
A: ID Token proves "this is who you are"—it contains user identity info like email and name, used for authentication. Access Token proves "you can do this"—it contains scopes/permissions, used for calling APIs. Example: ID Token says you're john@example.com, Access Token says you can read their Google Calendar.
Q: How would you troubleshoot a failed OIDC login?
A: First, check Auth0 is up and responding. Then check the OIDC request parameters—client ID must match, redirect URI must be in whitelist, scopes must be valid. In browser DevTools, capture the request and response. Decode any returned tokens using jwt.io. Check the signature validates. Verify the aud claim matches your Client ID. Check the exp claim hasn't passed. If all else fails, check Auth0 logs for the specific error.

Key Technical Concepts
Hybrid Flow (code token id_token)
Response type code token id_token means:

code: Authorization code (for backend to exchange for fresh tokens)
token: Access token (JWT for API calls)
id_token: ID token (JWT with user identity)

This is called "Hybrid Flow"—you get code for backend security, and tokens immediately in response for frontend use.
Scope Requests
Scopes define what data you're asking permission for:

openid: Request ID Token
email: Request user's email in claims
profile: Request user's name, picture, etc.

These are standardized OIDC scopes. Custom scopes can also be defined for APIs.
State & Nonce

state: Prevents CSRF attacks (cross-site request forgery). Your app generates it, Auth0 echoes it back. If mismatch, reject response.
nonce: Prevents token replay attacks. Your app generates it, Auth0 includes in ID Token. Verify it matches.


Lessons Learned
1. JSON vs XML
JWT is much simpler to work with than SAML. No complex XML parsing needed—just Base64 decode the payload.
2. Cryptographic Signatures
Both SAML and OIDC use digital signatures to prove authenticity. Understanding signature validation is critical for security.
3. Token Expiration
Tokens aren't permanent. They expire for security. Applications need refresh token logic to get new tokens without re-authentication.
4. Scope-Based Authorization
Scopes let you request only what you need. User can see what you're asking for and grant/deny access.
5. Standards Matter
OIDC and SAML are standards. Building on standards means better interoperability and security.

Portfolio Value
This lab demonstrates:

✅ Understanding of OIDC protocol (modern standard)
✅ Understanding of JWT structure and validation
✅ Knowledge of authorization vs authentication
✅ Ability to troubleshoot token issues
✅ Understanding of cryptographic signatures
✅ Knowledge of modern vs legacy authentication

Why it matters: Modern web apps use OIDC/OAuth 2.0. This lab proves you understand real-world authentication, not just theory.

Lab Details
Duration: ~1 hour (testing + documentation)
Tools Used:

Auth0 (OIDC Identity Provider)
oidcdebugger.com (OIDC testing tool)
jwt.io (JWT decoding)
Browser DevTools (traffic capture)

Testing Date: May 22, 2026
Documentation Date: May 22-23, 2026

Next Steps in IAM Journey
After OIDC, related concepts to learn:

Refresh Tokens — Getting new access tokens without re-login
JWT Rotation — Issuing new tokens before old ones expire
Introspection — Validating tokens with the IdP
Device Authorization Grant — Authentication on devices without keyboards
FAPI — Financial API (highly secured OIDC variant)
Mutual TLS — Certificate-based authentication for APIs


Files in This Repository

README.md — This file (complete documentation)
docs/screenshots/ — 6 screenshots showing the complete flow
docs/oidc-tokens-example.txt — Example ID and Access tokens


How to Use This Repository

For Learning: Read this README to understand OIDC and JWT
For Interviews: Reference the Q&A section and explain OIDC flow
For Portfolio: Show this to recruiters to prove modern auth knowledge
For Reference: Use as reference when implementing OIDC in future projects


Last Updated: May 22, 2026
Status: ✅ Complete and tested
Next Lab: GitHub Portfolio Assembly (Lab 4)

Attribution
Testing Tool: oidcdebugger.com — Created by Nate Barbettini
Token Decoder: jwt.io — Auth0
IdP: Auth0
Standards: OpenID Connect | OAuth 2.0 | RFC 7519 (JWT)
