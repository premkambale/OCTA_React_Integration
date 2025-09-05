Perfect! Let’s go **step by step from scratch** to integrate **Okta OIDC SPA** with your **React + Vite app** using **HashRouter**. I’ll keep it clear and actionable.

---

## **Step 0: Prerequisites**

Make sure you have:

* React + Vite app ready
* Okta SPA app created with:

  * **Client ID**
  * **Issuer URL**
  * **Redirect URI** (e.g., `http://localhost:5173/#/login/callback`)
  * **Okta Domain**

---

## **Step 1: Install Dependencies**

```bash
npm install @okta/okta-auth-js @okta/okta-react react-router-dom
```

* `@okta/okta-auth-js` → handles authentication & tokens
* `@okta/okta-react` → React integration
* `react-router-dom` → routing (HashRouter in your case)

---

## **Step 2: Create Okta Configuration**

Create `src/oktaConfig.js`:

```javascript
import { OktaAuth } from "@okta/okta-auth-js";

const oktaAuth = new OktaAuth({
  issuer: "YOUR_ISSUER_URL",         // e.g., https://dev-123456.okta.com/oauth2/default
  clientId: "YOUR_CLIENT_ID",        // Okta Client ID
  redirectUri: "YOUR_REDIRECT_URI",  // e.g., http://localhost:5173/#/login/callback
  scopes: ["openid", "profile", "email"], // user info
});

export default oktaAuth;
```

---

## **Step 3: Setup Routing with HashRouter**

In `main.jsx` or `App.jsx`:

```jsx
import React from "react";
import ReactDOM from "react-dom/client";
import { HashRouter, Routes, Route } from "react-router-dom";
import { Security, LoginCallback } from "@okta/okta-react";
import oktaAuth from "./oktaConfig";
import Home from "./pages/Home";
import Protected from "./pages/Protected";

ReactDOM.createRoot(document.getElementById("root")).render(
  <React.StrictMode>
    <HashRouter>
      <Security oktaAuth={oktaAuth}>
        <Routes>
          <Route path="/" element={<Home />} />
          <Route path="/protected" element={<Protected />} />
          <Route path="/login/callback" element={<LoginCallback />} />
        </Routes>
      </Security>
    </HashRouter>
  </React.StrictMode>
);
```

* `HashRouter` handles routing without server-side configuration
* `/login/callback` must **match Redirect URI in Okta**

---

## **Step 4: Create Protected Route**

`Protected.jsx`:

```jsx
import React from "react";
import { useOktaAuth } from "@okta/okta-react";

export default function Protected() {
  const { authState, oktaAuth } = useOktaAuth();

  if (!authState) return <div>Loading...</div>;

  if (!authState.isAuthenticated) {
    oktaAuth.signInWithRedirect();
    return null;
  }

  return (
    <div>
      <h1>Protected Page</h1>
      <button onClick={() => oktaAuth.signOut()}>Logout</button>
    </div>
  );
}
```

* Checks if the user is authenticated
* Redirects to Okta login if not
* Provides a logout button

---

## **Step 5: Get User Info**

Anywhere in your app:

```javascript
const user = await oktaAuth.getUser();
console.log(user); // {name, email, etc.}
```

* Works with scopes: `openid`, `profile`, `email`

---

## **Step 6: Call Backend API (Optional)**

```javascript
const accessToken = await oktaAuth.getAccessToken();

fetch("http://localhost:5000/api/protected", {
  headers: {
    Authorization: `Bearer ${accessToken}`,
  },
});
```

* Your .NET backend validates the token using **Issuer URL + JWKS**

---

## **Step 7: Test Flow**

1. Start React app: `npm run dev`
2. Navigate to `/protected` → redirected to Okta login
3. After login → redirected to `/login/callback`
4. Access **protected routes** and **API calls**

---

### ✅ **Key Notes**

* `Redirect URI` must **match exactly** in Okta (hash included)
* SPA **does not need Client Secret**
* `HashRouter` prevents 404 issues on static hosting
* Scopes define **what user info** you can get

---

Prem, if you want, I can make a **ready-to-use React + HashRouter + Okta SPA template** with all these steps already implemented so you just plug in your values.

Do you want me to do that?
