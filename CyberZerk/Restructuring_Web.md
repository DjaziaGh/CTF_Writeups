![alt text](images/image-9.png)

# Restructuring

**Category:** Web  
**Vulnerability:** Server-Side Request Forgery (SSRF)  
**Platform:** CyberZerk  


---

## 1. Challenge Description

The application provided a Report Preview Generator that allowed users to submit a URL and retrieve its content.

![alt text](images/image-10.png)

The objective was to exploit this functionality to access an internal HR resource named `internal.php`, which was not supposed to be accessible from outside the application's internal network.

The expression "Make the waiter speak for you" was an important hint: instead of accessing the internal resource directly, we needed to make the application server perform the request on our behalf.

This suggested a Server-Side Request Forgery (SSRF) vulnerability.

## 2. Understanding the Vulnerability

Server-Side Request Forgery (SSRF) occurs when an application fetches a URL supplied by a user without properly validating or restricting the destination.

In this case, the Report Preview Generator acted as an HTTP client.

The normal request flow was:

1. The user submits a URL.
2. The application server receives the URL.
3. The server sends an HTTP request to that URL.
4. The server retrieves the requested content.
5. The application displays the response to the user.

The security problem is that the server may have access to internal resources that external users cannot reach directly.

Therefore, if we could manipulate the URL, we could potentially make the application access its own internal services.

## 3. Initial Reconnaissance

I started by exploring the Report Preview Generator and understanding how it processed submitted URLs.

I tested different types of URLs to observe the application's behavior.

My initial tests included:

- Public URLs.
- The application's own hostname.
- Localhost addresses.
- Alternative loopback addresses.

During this process, we noticed that the application accepted only HTTP and HTTPS URLs.

I also encountered fetch errors when testing several destinations.

This suggested that the application implemented some restrictions on the URLs it could retrieve.

## 4. Identifying the SSRF Protection

During my investigation, I discovered that the application explicitly blocked common localhost representations.

The following values were rejected:

```text
http://localhost/
http://127.0.0.1/
```

This indicated that the application probably used a basic blacklist to prevent requests to the local machine.

However, blocking only the literal strings `localhost` and `127.0.0.1` is insufficient.

The IPv4 loopback network is not limited to the single address `127.0.0.1`.

Other addresses in the `127.0.0.0/8` range also refer to loopback interfaces.

This gave us a potential way to bypass the application's filtering mechanism.

## 5. Bypassing the Localhost Restriction

Instead of using the blocked address `127.0.0.1`, we identified an alternative loopback address:

```text
127.0.0.2
```

Unlike the explicitly blocked values, this address was not part of the literal blacklist we had identified.

The important distinction was:

| Address | Meaning |
|---|---|
| `127.0.0.1` | Standard IPv4 loopback address |
| `127.0.0.2` | Another address in the IPv4 loopback range |
| `localhost` | Hostname commonly resolving to the loopback interface |

The application could therefore potentially accept `127.0.0.2` even though it rejected `127.0.0.1`.

## 6. Accessing the Internal HR Vault

The challenge description identified the internal resource as:

```text
internal.php
```

Our investigation identified the following target URL as the intended SSRF bypass:

```text
http://127.0.0.2:8080/internal.php
```

The URL contained three important elements:

- `127.0.0.2`: Alternative loopback address used to bypass the literal localhost restriction.
- `8080`: Internal service port.
- `/internal.php`: Path to the internal HR resource.

The intended request flow was:

```text
Attacker
   |
   | Submit crafted URL
   v
Report Preview Generator
   |
   | HTTP request to 127.0.0.2:8080
   v
Internal Application Service
   |
   | Request /internal.php
   v
Internal HR Vault
   |
   | Return internal content
   v
Report Preview Generator
   |
   | Display fetched response
   v
Attacker
```

The key idea was that the request originated from the application server, not from our external machine.

This allowed the application to act as a proxy to an internal resource.

## 7. Vulnerability Analysis

The challenge demonstrated how insufficient URL validation can expose internal services.

### 7.1. Server-Side Request Forgery

The application trusted user-controlled URLs and fetched their contents on the server side.

This created an opportunity to make requests to destinations that were not directly accessible to external users.

### 7.2. Weak Blacklist-Based Filtering

The application blocked specific localhost representations instead of validating the actual destination IP address.

By using another address from the IPv4 loopback range, we identified a potential bypass.

### 7.3. Internal Service Exposure

The internal HR resource was accessible through the application's network.

The application therefore became an intermediary between an external user and an internal service.

## 8. Recommended Mitigations

To prevent SSRF vulnerabilities, developers should implement the following protections:

1. **Use URL allowlisting:** Restrict the application to fetching URLs from explicitly trusted domains whenever possible.
2. **Validate resolved IP addresses:** Resolve hostnames and reject private, loopback, link-local, and other restricted IP ranges.
3. **Prevent DNS rebinding:** Validate the resolved destination and ensure the actual connection uses the validated address.
4. **Restrict network access:** Configure firewall rules so that the application server cannot freely access sensitive internal services.
5. **Control redirects:** Validate every redirect destination instead of automatically following redirects.
6. **Use dedicated services:** Separate URL-fetching functionality from sensitive internal infrastructure.
7. **Apply least privilege:** Ensure that the application server has access only to the internal resources it genuinely needs.

## 9. Conclusion

This challenge demonstrated a classic Server-Side Request Forgery vulnerability.

The Report Preview Generator allowed users to make the application server retrieve arbitrary URLs. By investigating its URL filtering mechanism, we identified that common localhost representations were blocked.

We then identified an alternative loopback address, `127.0.0.2`, as a potential way to bypass the literal blacklist and reach the internal HR service.

The central lesson is that filtering a few known localhost strings is not sufficient protection against SSRF. Applications must validate the actual destination IP address and enforce network-level restrictions.

**Key takeaway:** An application that fetches user-controlled URLs can become a gateway to internal infrastructure. Always validate destinations and restrict server-side network access.
