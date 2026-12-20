---
title: "How to Fix 'CORS Policy: No 'Access-Control-Allow-Origin' Header is Present' Error in Nginx"
date: "2026-12-20T03:42:29.061Z"
slug: "how-to-fix-cors-policy-no-access-control-allow-origin-header-is-present-error-in-nginx"
type: "how-to"
description: "Learn how to resolve the CORS policy Access-Control-Allow-Origin error in Nginx with this step-by-step configuration guide and best practices."
keywords: "Nginx CORS fix, Access-Control-Allow-Origin, CORS policy error Nginx, add headers Nginx, cross-origin resource sharing"
---

## Problem Explanation

When developing modern web applications, frontend frameworks like React, Vue, or Angular frequently run on a different domain, port, or subdomain than the backend API. When the frontend attempts to fetch data from the Nginx-hosted backend via JavaScript's `fetch()` or `axios`, the browser often blocks the response. 

Developers encounter this frustrating issue in the browser's developer console as a red error message: `Access to fetch at 'http://api.example.com/data' from origin 'http://localhost:3000' has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present on the requested resource.` Even though the backend server successfully processes the request and returns data, the browser intercepts the response, hides it from the application, and throws this security exception.

## Why It Happens

The root cause of this error lies in the Same-Origin Policy, a fundamental security mechanism enforced by web browsers. This policy restricts scripts running on one origin from interacting with resources from another origin, unless the server explicitly grants permission. An "origin" is defined by the combination of the URI scheme, domain, and port number.

When an application makes a Cross-Origin Resource Sharing (CORS) request—such as a frontend on `localhost:3000` requesting data from `api.example.com`—the browser inspects the HTTP response headers. If the server does not include the `Access-Control-Allow-Origin` header indicating that the requesting origin is trusted, the browser blocks the JavaScript environment from reading the response. Nginx, acting as a reverse proxy or web server, does not inject these CORS headers by default; developers must explicitly configure Nginx to append them to incoming requests.

## Step-by-Step Solution

To resolve this error, configure Nginx to intercept client requests, append the appropriate CORS headers, and handle preflight `OPTIONS` requests correctly.

### Step 1: Locate your Nginx Configuration File
Access your server via SSH and locate the Nginx configuration file for your specific site or application. This file is typically found in `/etc/nginx/sites-available/` for Debian/Ubuntu systems or `/etc/nginx/conf.d/` for CentOS/RHEL systems. Open the file using a text editor like `nano` or `vim`:
```bash
sudo nano /etc/nginx/sites-available/default
```

### Step 2: Add Basic CORS Headers to the Server Block
Inside your `server` block, add the `add_header` directives to ensure Nginx includes the required CORS headers in every response. To allow requests from any origin during development, use a wildcard (`*`). Add the following lines inside the `location /` block:
```nginx
location / {
    add_header 'Access-Control-Allow-Origin' '*' always;
    add_header 'Access-Control-Allow-Methods' 'GET, POST, OPTIONS, PUT, DELETE' always;
    add_header 'Access-Control-Allow-Headers' 'DNT,User-Agent,X-Requested-With,If-Modified-Since,Cache-Control,Content-Type,Range,Authorization' always;
    
    # Existing proxy or root directives go here
    try_files $uri $uri/ =404;
}
```

### Step 3: Handle Preflight OPTIONS Requests
Browsers send an HTTP `OPTIONS` request (a preflight check) before sending the actual request for complex operations (like POST or PUT requests with custom headers). If Nginx does not handle this `OPTIONS` method, it will return a 405 Method Not Allowed error, keeping the CORS error active. Add a conditional block to intercept `OPTIONS` requests and return a 204 status immediately:
```nginx
location / {
    if ($request_method = 'OPTIONS') {
        add_header 'Access-Control-Allow-Origin' '*' always;
        add_header 'Access-Control-Allow-Methods' 'GET, POST, OPTIONS, PUT, DELETE' always;
        add_header 'Access-Control-Allow-Headers' 'DNT,User-Agent,X-Requested-With,If-Modified-Since,Cache-Control,Content-Type,Range,Authorization' always;
        add_header 'Access-Control-Max-Age' 1728000;
        add_header 'Content-Type' 'text/plain charset=UTF-8';
        add_header 'Content-Length' 0;
        return 204;
    }

    add_header 'Access-Control-Allow-Origin' '*' always;
    add_header 'Access-Control-Allow-Methods' 'GET, POST, OPTIONS, PUT, DELETE' always;
    add_header 'Access-Control-Allow-Headers' 'DNT,User-Agent,X-Requested-With,If-Modified-Since,Cache-Control,Content-Type,Range,Authorization' always;
    
    try_files $uri $uri/ =404;
}
```

### Step 4: Configure CORS for Reverse Proxy Setups
If Nginx acts as a reverse proxy passing traffic to an upstream application server (like Node.js, Python, or Ruby), ensure that Nginx preserves or properly injects headers. When using `proxy_pass`, Nginx sometimes drops headers unless explicitly handled. Ensure your block looks like this:
```nginx
location /api/ {
    if ($request_method = 'OPTIONS') {
        add_header 'Access-Control-Allow-Origin' '$http_origin' always;
        add_header 'Access-Control-Allow-Methods' 'GET, POST, OPTIONS, PUT, DELETE' always;
        add_header 'Access-Control-Allow-Headers' 'Authorization,Content-Type,Accept' always;
        add_header 'Access-Control-Allow-Credentials' 'true' always;
        add_header 'Content-Length' 0;
        add_header 'Content-Type' 'text/plain charset=UTF-8';
        return 204;
    }

    proxy_pass http://127.0.0.1:5000;
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    
    add_header 'Access-Control-Allow-Origin' '$http_origin' always;
    add_header 'Access-Control-Allow-Methods' 'GET, POST, OPTIONS, PUT, DELETE' always;
    add_header 'Access-Control-Allow-Headers' 'Authorization,Content-Type,Accept' always;
    add_header 'Access-Control-Allow-Credentials' 'true' always;
}
```

### Step 5: Test the Nginx Configuration
Before restarting the service, verify that your syntax is correct to avoid taking down your web server. Run the following command:
```bash
sudo nginx -t
```
If the output reports `syntax is ok` and `test is successful`, proceed to the next step.

### Step 6: Restart Nginx
Apply the changes by reloading or restarting the Nginx service:
```bash
sudo systemctl restart nginx
```

## Common Mistakes

A frequent error when fixing this issue is relying on a wildcard (`*`) for `Access-Control-Allow-Origin` while simultaneously trying to allow authenticated requests. Browsers strictly prohibit setting `Access-Control-Allow-Credentials: true` alongside a wildcard origin. If your application sends cookies or HTTP authentication tokens, you must dynamically map the origin using `$http_origin` instead of `*`.

Another common pitfall is placing `add_header` directives inside nested `location` blocks without realizing that Nginx does not inherit headers from surrounding blocks if any `add_header` directive is present in the child block. Always define your CORS headers explicitly within the specific operational block handling the traffic, or ensure header inheritance is managed cleanly.

## Prevention Tips

To maintain a secure and robust infrastructure, avoid using wildcard (`*`) origins in production environments unless the API is entirely public. Instead, write a map block in Nginx to check incoming origins against a whitelist of allowed domains. 

Example of a secure origin whitelist configuration:
```nginx
map $http_origin $cors_origin {
    default "";
    "~^https?://(www\.)?example\.com$" "$http_origin";
    "~^https?://(www\.)?staging\.example\.com$" "$http_origin";
}
```
Then, use `$cors_origin` in your `Access-Control-Allow-Origin` header directive. This ensures that only trusted client applications can read data from your Nginx server, preventing potential Cross-Site Scripting and data scraping vulnerabilities.