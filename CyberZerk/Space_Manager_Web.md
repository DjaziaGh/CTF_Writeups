
# Space manager - Web CTF Challenge
![alt text](images/image-12.png)
## 1. Challenge Overview

**Objective:** Gain administrator access to Tricatel's manager area and retrieve the confidential CODIR bonus table.

**Vulnerability:** JWT Authentication Bypass (`alg: none`).

The challenge provides an employee account with restricted privileges. The manager area is protected by a JSON Web Token (JWT), and the objective is to exploit an improper token verification mechanism to escalate privileges.

## 2. Reconnaissance and Analysis
![alt text](images/image-13.png)
After authenticating with the provided employee account, I inspected the application's session cookies and identified a JWT named `session`.

A JWT consists of three components:

- **Header:** Specifies the token type and signing algorithm.
- **Payload:** Contains claims such as the username and role.
- **Signature:** Ensures the token's integrity and authenticity.

Decoding the token revealed that the user's role was stored in the JWT payload.

This suggested that modifying the role claim could potentially provide elevated privileges if the server did not properly validate the token's signature.

## 3. Vulnerability Identification

The challenge description mentioned that a developer had implemented JWT verification incorrectly.

The main vulnerability was the acceptance of the `none` signing algorithm.

This algorithm allows a JWT to be created without a cryptographic signature. A properly configured server must reject unsigned tokens when authentication requires a signed JWT.

## 4. Exploitation – JWT Forgery

I constructed a new JWT with the following header:

```json
{
  "alg": "none",
  "typ": "JWT"
}
```

I then modified the payload to assign administrator privileges:

```json
{
  "user": "employee8472",
  "role": "admin"
}
```

The resulting forged JWT was:

```text
eyJhbGciOiJub25lIiwidHlwIjoiSldUIn0.eyJ1c2VyIjoiZW1wbG95ZWU4NDcyIiwicm9sZSI6ImFkbWluIn0.
```

The signature component was left empty, as required by the `none` algorithm.

## 5. Privilege Escalation

I replaced the original `session` cookie with the forged JWT.

After sending requests with the modified cookie, I attempted to access the protected manager interface.

Because the application accepted the unsigned token and trusted the modified role claim, it treated the employee account as an administrator.

This allowed access to the restricted manager functionality.

## 6. Objective Completion

The final objective was to access the CODIR bonus table, which was restricted to administrators.

![alt text](images/image-14.png)

## 7. Root Cause and Mitigation

The root cause was improper JWT signature verification and the failure to enforce an explicit signing algorithm.

To prevent this vulnerability:

- Reject tokens using `alg: none`.
- Enforce an explicit cryptographic signing algorithm.
- Verify JWT signatures on every authenticated request.
- Validate token claims and expiration.
- Implement server-side authorization checks rather than blindly trusting user-controlled claims.

## 8. Conclusion

This challenge demonstrated how improper JWT validation can lead to authentication bypass and privilege escalation.

By modifying the JWT header and payload and exploiting the application's acceptance of unsigned tokens, it was possible to escalate an employee account to administrator privileges without knowing the signing secret.
