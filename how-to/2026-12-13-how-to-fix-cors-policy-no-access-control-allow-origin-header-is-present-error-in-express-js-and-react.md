---
title: "How to Fix 'CORS Policy: No 'Access-Control-Allow-Origin' Header is Present' Error in Express.js and React"
date: "2026-12-13T19:43:22.139Z"
slug: "how-to-fix-cors-policy-no-access-control-allow-origin-header-is-present-error-in-express-js-and-react"
type: "how-to"
description: "Learn how to fix the CORS 'Access-Control-Allow-Origin' header error between an Express.js backend and a React frontend with this step-by-step guide."
keywords: "CORS policy error, Access-Control-Allow-Origin, Express.js CORS fix, React fetch error, cross-origin resource sharing"
---

## Problem Explanation

If you are building a modern web application with a React frontend and an Express.js backend, you have likely run into a frustrating roadblock in your browser's developer console. The application suddenly stops communicating with the server, and the console lights up with a stark red error message: 

`Access to fetch at 'http://localhost:5000/api/data' from origin 'http://localhost:3000' has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present on the requested resource.`

When this happens, your frontend application cannot read the data returned by your backend API. Even though your server might be running perfectly fine and responding to requests (as seen when you visit the endpoint directly in a browser tab), your React app's `fetch()` or Axios requests are completely stonewalled. 

## Why It Happens

This error is caused by the Same-Origin Policy, a fundamental security mechanism implemented by modern web browsers. The Same-Origin Policy dictates that a web page loaded from one origin (for example, `http://localhost:3000` where your React development server runs) cannot make asynchronous HTTP requests to a different origin (such as `http://localhost:5000` where your Express API lives) unless the server explicitly grants permission. 

An "origin" is defined as a combination of the URI scheme (http or https), the domain (localhost or an IP address), and the port number. Because your React app and Express server are running on different ports, the browser treats them as completely separate entities. Cross-Origin Resource Sharing (CORS) is the mechanism that allows a server to relax this restriction. When your Express server fails to include the appropriate HTTP headers—specifically `Access-Control-Allow-Origin`—in its response, the browser blocks your React app from accessing the response data to protect the user from malicious scripts.

## Step-by-Step Solution

Fixing this issue requires configuring your Express.js backend to explicitly tell the browser that requests coming from your React application are trusted. 

### Step 1: Navigate to your Express project directory
Open your terminal and navigate to the root folder of your Express.js backend application. Ensure you are in the directory containing your main server file (usually `server.js` or `app.js`).

### Step 2: Install the CORS middleware package
Express does not handle CORS headers by default. Fortunately, the Node.js community provides a widely adopted middleware specifically for this purpose. Install the official `cors` package by running the following command in your terminal:

```bash
npm install cors
```

### Step 3: Import the CORS package in your server file
Open your main server file (`server.js`, `app.js`, or `index.js`) using your preferred code editor. Near the top of the file where you import your other dependencies like Express, require or import the `cors` package:

```javascript
const express = require('express');
const cors = require('cors'); // Import the cors middleware
const app = express();
```

### Step 4: Apply the CORS middleware to your Express app
Before you define your API routes, tell Express to use the CORS middleware globally by adding `app.use(cors())`. This tells your server to attach the necessary headers to every outgoing response, allowing requests from any origin by default.

```javascript
const express = require('express');
const cors = require('cors');

const app = express();

// Enable CORS for all routes
app.use(cors());

app.use(express.json());

app.get('/api/data', (req, res) => {
  res.json({ message: 'CORS is fixed!' });
});

app.listen(5000, () => {
  console.log('Server running on port 5000');
});
```

### Step 5: Configure specific origins for production security
While `app.use(cors())` is great for local development, it is insecure for production because it allows any website to talk to your API. To restrict access to only your React frontend, pass an options object specifying your frontend's domain:

```javascript
const corsOptions = {
  origin: 'http://localhost:3000', // Replace with your production domain later
  optionsSuccessStatus: 200
};

app.use(cors(corsOptions));
```

### Step 6: Restart your Express server
Stop your running Express server in the terminal by pressing `Ctrl + C`, and then start it again using your usual start command (e.g., `npm start` or `node server.js`). 

### Step 7: Test the connection from your React application
Return to your React application and trigger the API request again. Open your browser developer tools, check the network tab to ensure the request succeeds with a `200 OK` status, and verify that the error message has disappeared from the console.

## Common Mistakes

One of the most frequent mistakes developers make is placing the `app.use(cors())` line *after* their API route definitions. Express executes middleware in the order it is declared. If a route definition comes before the CORS middleware, the route handler will send a response before the CORS headers can be attached, resulting in the same browser error. 

Another common pitfall is forgetting to include the correct protocol (`http://` or `https://`) or including a trailing slash when configuring a restricted origin in the CORS options. For example, writing `origin: 'http://localhost:3000/'` with a trailing slash can sometimes cause the origin check to fail, depending on the exact version of the CORS package you are using.

## Prevention Tips

To prevent CORS issues from creeping back into your workflow, establish a clean environment configuration early in your project. Store your frontend origin URLs inside environment variables (`process.env.FRONTEND_URL`) rather than hardcoding them into your backend code. This allows your Express application to seamlessly switch between `http://localhost:3000` during local development and `https://your-react-domain.com` in production. 

Additionally, if your React application makes requests requiring cookies, HTTP authentication, or TLS client certificates, remember that simple CORS configurations will not be enough. You will need to set `credentials: true` in your Express CORS options and ensure your React `fetch()` requests include `credentials: 'include'`.