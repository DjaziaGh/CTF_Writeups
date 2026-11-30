# Offcut 

**Category:** Web  
**Vulnerability:** Client-Side Information Disclosure
![alt text](images/image5.png)
## 1. Challenge Overview

The challenge involved investigating the Offcut website, an online magazine displaying articles about cities, culture, and everyday life.

The objective was to inspect the client-side resources and identify sensitive information exposed by the application.

Rather than immediately attempting to exploit the website, I started by examining its source code and HTTP responses.
![alt text](images/image2.png)

## 2. Initial Reconnaissance

I opened the website and launched Firefox Developer Tools using `F12`.

I navigated to the **Network** tab and refreshed the page to capture the resources loaded by the application.

The following resources appeared in the request list:

| Resource | Description |
|---|---|
| `/` | Main HTML document |
| `site.css` | Website stylesheet |
| `main.js` | JavaScript application code |
| `favicon.ico` | Website favicon |

The `main.js` file and the main HTML response were particularly interesting because they could contain information not visible in the rendered interface.

![alt text](images/image4.png)

## 3. Inspecting the HTTP Response

I selected the main document request and opened the **Response** tab.

Instead of examining only the rendered webpage, I inspected the raw HTML returned by the server.

I noticed that the response contained additional configuration data, including a reference to a preview mechanism.

I searched the response for potentially interesting keywords:

```text
preview
token
draft
secret
flag
```

This led me to an exposed configuration object.

## 4. Discovering the Exposed Token

Inside the response, I discovered the following configuration:

```json
{
    "path": "/preview",
    "param": "token",
    "token": "pt_ab3bb87e4e8aa007ed2656601e749b54",
    "note": "draft preview mode - internal"
}
```

This discovery was important because it revealed:

- A preview-related endpoint.
- The parameter expected by the endpoint.
- A hardcoded token.
- An indication that the functionality was intended for internal draft previews.

The presence of this information in a publicly accessible response represented a potential information disclosure vulnerability.
![alt text](images/image1.png)

## 5. Investigating the JavaScript Resources

I continued investigating the JavaScript resources loaded by the website.

In particular, I inspected `main.js` and searched for interesting strings and configuration values.

Useful search terms included:

```text
preview
token
draft
flag
secret
api
```

JavaScript files are worth investigating during client-side CTF challenges because developers sometimes unintentionally expose:

- Hardcoded credentials or tokens.
- Hidden API endpoints.
- Internal application routes.
- Debugging information.
- Sensitive configuration values.

The important lesson was not to rely exclusively on what the browser displays. The underlying frontend resources can reveal additional information.

## 6. Vulnerability Analysis

The main security issue identified during the investigation was the exposure of internal preview-related configuration in client-accessible content.

Anything delivered to the browser can be inspected by users, regardless of whether it is displayed in the interface.

If a preview token is intended to provide access to unpublished content, exposing it publicly can undermine the security of that functionality.

The application should therefore avoid embedding sensitive secrets in HTML responses or JavaScript bundles.

## 7. Security Impact

This type of information disclosure can have several consequences:

1. Unauthorized discovery of internal application functionality.
2. Exposure of preview-related credentials.
3. Potential access to unpublished content if the token is accepted without additional authorization.
4. Disclosure of internal application architecture.

## 8. Tools Used

| Tool | Purpose |
|---|---|
| Firefox Developer Tools | Website inspection |
| Network tab | Monitoring HTTP requests |
| Response viewer | Inspecting raw HTML responses |
| JavaScript source inspection | Searching frontend resources for exposed information |

## 9. Key Takeaways

This challenge demonstrates the importance of client-side reconnaissance during web security assessments.

A website can appear completely normal while exposing sensitive information through its HTML responses or JavaScript resources.

The main lessons are:

- Always inspect the Network tab when investigating a web application.
- Examine raw HTTP responses, not just rendered pages.
- Inspect JavaScript files for hardcoded values and hidden functionality.
- Search for keywords such as `token`, `secret`, `preview`, and `flag`.
- Never consider client-side code a secure location for storing secrets.

---

**Note:** The exposed preview configuration and token above are the values recovered from the investigation screenshot. The exact final flag-retrieval request and flag value are not available in the recovered evidence, so they have not been fabricated.