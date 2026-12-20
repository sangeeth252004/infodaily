---
title: "How to Fix 'CORS Policy: No 'Access-Control-Allow-Origin' header is present' Error in Node.js and Express"
date: "2026-12-20T10:35:30.160Z"
slug: "how-to-fix-cors-policy-no-access-control-allow-origin-header-is-present-error-in-node-js-and-express"
type: "how-to"
description: "Learn how to fix the CORS Policy 'No Access-Control-Allow-Origin' header error in Node.js and Express with this step-by-step technical guide."
keywords: "CORS error, Access-Control-Allow-Origin, Node.js, Express, cors middleware, web development"
---

## Problem Explanation

When building modern web applications with a decoupled architecture—such as a React, Vue, or Angular frontend communicating with a Node.js and Express backend—developers frequently encounter a frustrating browser console error. The error message typically reads: 

`Access to fetch at 'http://localhost:5000/api/data' from origin 'http://localhost:3000' has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present on the requested resource.`

When this happens, the HTTP request fails entirely, and the client-side JavaScript receives a network error instead of the expected JSON payload. This issue halts communication between the frontend and backend, breaking application features that rely on data fetching.

## Why It Happens

The root cause of this error is the Same-Origin Policy implemented natively by web browsers. This security mechanism prevents a malicious website from reading sensitive data from another website without permission. Two URLs share the same origin if they have the same protocol, host, and port. 

When your frontend runs on `http://localhost:3000` and attempts to fetch data from your backend running on `http://localhost:5000`, the browser recognizes these as two different origins. By default, the browser blocks the response unless the server explicitly states—via specific HTTP headers—that it permits requests from the requesting origin. If the Node.js/Express server does not include the `Access-Control-Allow-Origin` header in its response, the browser blocks the client-side application from accessing the data.

## Step-by-Step Solution

### Step 1: Install the CORS Middleware Package
The most reliable and idiomatic way to handle Cross-Origin Resource Sharing in an Express application is by using the official `cors` package. Open your terminal, navigate to your Node.js project root directory, and install the package via npm:

```bash
npm install cors
```

### Step 2: Import and Initialize CORS in Your Express App
Open your main server file (typically named `server.js`, `app.js`, or `index.js`). Import the `cors` module and mount it as middleware in your Express application using `app.use()`. Ensure you place this middleware *before* you define your API routes.

```javascript
const express = require('express');
const cors = require('cors');

const app = express();

// Enable CORS for all routes and origins
app.use(cors());

app.get('/api/data', (req, res) => {
  res.json({ message: 'CORS is configured correctly!' });
});

app.listen(5000, () => {
  console.log('Server running on port 5000');
});
```

### Step 3: Configure Specific Allowed Origins for Production
Allowing all origins (`*`) is acceptable during local development, but it presents security risks in production. Configure the middleware to accept requests only from your trusted frontend domain by passing an options object:

```javascript
const corsOptions = {
  origin: 'https://your-frontend-domain.com',
  optionsSuccessStatus: 200
};

app.use(cors(corsOptions));
```

### Step 4: Handle Multiple Allowed Origins
If your application requires communication from multiple environments (such as a staging site, a local development server, and a mobile application), pass an array of allowed origins to the configuration object:

```javascript
const allowedOrigins = [
  'http://localhost:3000',
  'https://staging.yourdomain.com',
  'https://yourdomain.com'
];

const corsOptions = {
  origin: function (origin, callback) {
    // Allow requests with no origin (like mobile apps or curl requests)
    if (!origin) return callback(null, true);
    
    if (allowedOrigins.indexOf(origin) !== -1) {
      callback(null, true);
    } else {
      callback(new Error('Blocked by CORS policy: Origin not allowed by server.'));
    }
  }
};

app.use(cors(corsOptions));
```

### Step 5: Enable CORS for Specific Routes Only
If you only want to expose a specific subset of your API to external domains while keeping other endpoints private, apply the CORS middleware exclusively to those specific route handlers rather than globally:

```javascript
const cors = require('cors');

const publicCors = cors({ origin: 'https://trusted-partner.com' });

// This route is protected and cannot be accessed cross-origin via standard browser clients
app.get('/api/private', (req, res) => {
  res.json({ secret: 'internal data' });
});

// This specific route allows cross-origin requests
app.get('/api/public', publicCors, (req, res) => {
  res.json({ data: 'public data' });
});
```

### Step 6: Handle Preflight OPTIONS Requests
Browsers send an HTTP `OPTIONS` request (a preflight check) before sending the actual `GET`, `POST`, or `PUT` request when custom headers or complex methods are involved. The `cors` middleware automatically handles these preflight requests. However, if you are writing custom headers manually without the middleware, you must explicitly respond to `OPTIONS` verbs with a `204` status code and appropriate headers.

```javascript
// Manual header implementation (if not using the cors package)
app.use((req, res, next) => {
  res.header('Access-Control-Allow-Origin', 'http://localhost:3000');
  res.header('Access-Control-Allow-Headers', 'Origin, X-Requested-With, Content-Type, Accept, Authorization');
  res.header('Access-Control-Allow-Methods', 'GET, POST, PUT, DELETE, OPTIONS');
  
  if (req.method === 'OPTIONS') {
    return res.sendStatus(204);
  }
  next();
});
```

## Common Mistakes

A frequent mistake developers make is placing the `cors()` middleware *after* defining their API routes. Express executes middleware sequentially from top to bottom. If a request hits a route handler before the CORS middleware evaluates the origin, the response is sent without the required headers, triggering the browser error.

Another common pitfall involves credentialed requests. If your frontend application sends cookies or HTTP authentication headers (`credentials: 'include'` in Fetch API or `withCredentials: true` in Axios), setting `origin: '*'` will fail. Browsers strictly reject credentialed requests when the server wildcard matches the origin. You must specify the exact frontend origin string and explicitly set `credentials: true` inside your CORS configuration options.

## Prevention Tips

To prevent CORS issues from disrupting your development workflow, establish a standardized configuration pattern across all microservices and backend applications. Maintain environment variables (such as `CLIENT_URL`) in your `.env` files to dynamically inject allowed origins based on the deployment stage (development, staging, or production). 

Additionally, use browser developer tools to inspect the network tab rather than relying solely on the console error. Verifying the presence of `Access-Control-Allow-Origin` and `Access-Control-Allow-Credentials` in the HTTP response headers of an `OPTIONS` preflight request will quickly confirm whether your server middleware is properly evaluating incoming client requests.