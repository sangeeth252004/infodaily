---
title: "How to Fix 'CORS Policy: No 'Access-Control-Allow-Origin' header is present' Error in Express and React"
date: "2026-12-24T04:55:08.199Z"
slug: "how-to-fix-cors-policy-no-access-control-allow-origin-header-is-present-error-in-express-and-react"
type: "how-to"
description: "Learn how to fix the CORS policy error in a React and Express application. Follow this step-by-step technical guide to configure CORS headers correctly."
keywords: "CORS policy error, Access-Control-Allow-Origin, Express CORS middleware, React fetch error, cross-origin resource sharing"
---

## Problem Explanation

When developing modern web applications with a decoupled architecture—such as a React frontend communicating with an Express backend—developers frequently run into a frustrating roadblock in the browser console. The application fails to fetch data, and the developer tools display a prominent red error message: 

`Access to fetch at 'http://localhost:5000/api/data' from origin 'http://localhost:3000' has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present on the requested resource.`

When this happens, users see empty UI states, broken data grids, or endless loading spinners. Network requests sent via the Fetch API or Axios fail completely, preventing the React frontend from consuming endpoints served by the Express backend, even though the backend server is running and fully functional when tested independently.

## Why It Happens

The root cause of this error is the Same-Origin Policy implemented natively by all modern web browsers. This security mechanism prevents a web page from making requests to a domain, protocol, or port different from the one that served the web page. 

By default, a React development server typically runs on `http://localhost:3000`, while an Express API server commonly runs on `http://localhost:5000`. Because the ports differ, the browser treats them as separate origins. When React attempts to fetch data from Express, the browser intercepts the request and demands proof that the server permits cross-origin communication. If the Express server does not explicitly respond with specific HTTP headers—most notably `Access-Control-Allow-Origin`—the browser blocks the response from reaching the React application, triggering the CORS error.

## Step-by-Step Solution

### Step 1: Install the CORS Package in Express
The most efficient way to handle Cross-Origin Resource Sharing in an Express application is by using the official `cors` middleware package. Open the terminal, navigate to the Express backend project directory, and install the package using npm:

```bash
npm install cors
```

### Step 2: Import and Configure CORS in the Express Server
Open the main entry file of the Express application (usually `server.js` or `app.js`). Import the newly installed `cors` module and mount it as middleware using `app.use()`. 

```javascript
const express = require('express');
const cors = require('cors');

const app = express();
const PORT = process.env.PORT || 5000;

// Enable CORS for all routes and origins
app.use(cors());

app.get('/api/data', (req, res) => {
  res.json({ message: 'CORS is configured correctly!' });
});

app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

### Step 3: Configure Specific Origins for Production Security
While `app.use(cors())` allows requests from any origin during development, production environments require strict security controls. Pass an options object to the `cors` middleware to restrict access to the specific domain hosting the React application.

```javascript
const corsOptions = {
  origin: 'http://localhost:3000', // Replace with production domain later
  methods: ['GET', 'POST', 'PUT', 'DELETE'],
  allowedHeaders: ['Content-Type', 'Authorization']
};

app.use(cors(corsOptions));
```

### Step 4: Handle Preflight OPTIONS Requests
Complex requests—such as those utilizing custom headers (like `Authorization`) or HTTP methods other than GET and POST—trigger an HTTP `OPTIONS` preflight request from the browser. Ensure the Express server handles these correctly by applying the CORS middleware globally before defining any API routes.

```javascript
// Ensure app.use(cors()) is placed at the top, before any routes
app.use(express.json());
app.use(cors(corsOptions));

app.post('/api/submit', (req, res) => {
  res.json({ status: 'Success' });
});
```

### Step 5: Test the Integration from the React Frontend
Verify the configuration by making a standard `fetch` or Axios request from the React application to the Express backend endpoint.

```javascript
import React, { useEffect, useState } from 'react';

function App() {
  const [data, setData] = useState(null);

  useEffect(() => {
    fetch('http://localhost:5000/api/data')
      .then((response) => response.json())
      .then((data) => setData(data.message))
      .catch((error) => console.error('Error fetching data:', error));
  }, []);

  return (
    <div>
      <h1>Backend Response:</h1>
      <p>{data}</p>
    </div>
  );
}

export default App;
```

### Step 6: Configure a Development Proxy (Alternative Approach)
Instead of enabling CORS on the Express server during local development, configure a proxy in the React application. Open the `package.json` file in the React project and add a proxy field pointing to the Express server:

```json
{
  "name": "my-react-app",
  "version": "0.1.0",
  "private": true,
  "proxy": "http://localhost:5000",
  "dependencies": {
    // ...
  }
}
```
When using a proxy, update the fetch URL in React to a relative path (`/api/data`), allowing the development server to forward requests seamlessly without triggering CORS checks.

## Common Mistakes

A frequent mistake is placing the `app.use(cors())` middleware *after* the API route definitions in the Express application. Express executes middleware in the order it is declared; if routes are defined before the CORS middleware, the browser's preflight requests will be rejected before the CORS headers can be attached. 

Another common error is appending a trailing slash to the origin string in the CORS configuration (e.g., `'http://localhost:3000/'` instead of `'http://localhost:3000'`). Browsers normalize origins without trailing slashes, causing strict origin matching to fail. Additionally, developers often forget that credentials (such as cookies or HTTP-only authentication tokens) require setting `credentials: true` in the CORS options and `Access-Control-Allow-Credentials: true` on the server, which also prohibits the use of a wildcard (`*`) for the allowed origin.

## Prevention Tips

To prevent CORS issues from recurring as the application scales, establish a centralized configuration management system. Store allowed origins in environment variables using a `.env` file, allowing seamless transitions between local development, staging, and production environments without modifying codebase logic. 

```javascript
const whitelist = process.env.ALLOWED_ORIGINS ? process.env.ALLOWED_ORIGINS.split(',') : ['http://localhost:3000'];

const corsOptions = {
  origin: function (origin, callback) {
    if (!origin || whitelist.indexOf(origin) !== -1) {
      callback(null, true);
    } else {
      callback(new Error('Not allowed by CORS'));
    }
  }
};

app.use(cors(corsOptions));
```

Always test API endpoints using tools like Postman or cURL during backend development. Because these API testing clients do not enforce the Same-Origin Policy, they help isolate whether a broken request stems from a true server-side logic bug or a browser-enforced CORS policy restriction.