awesome — here’s a clean, **end-to-end workflow** you can follow to go from a fresh Okta app → rendering the user’s **name + profile image** in your React (Vite + HashRouter) app.

---

# 1) Okta — one-time setup

1. **Create a dev org** (if you don’t have one).
2. **Create App Integration**

   * *Applications → Create App Integration*
   * **Sign-in method**: OIDC – OpenID Connect
   * **Application type**: **Single-Page Application (SPA)**
3. **General settings**

   * **Sign-in redirect URIs**:
     `http://localhost:5173/#/login/callback`
   * **Sign-out redirect URIs**:
     `http://localhost:5173/#/`
   * **Controlled access**: choose who can use (assign later).
4. **Trusted Origins**

   * *Security → API → Trusted Origins → Add Origin*

     * Origin URL: `http://localhost:5173`
     * Check **CORS** and **Redirect**.
5. **Assign users/groups** to the app (Applications → your app → Assignments).
6. **(Optional but recommended) Add `picture` claim**
   If your users have a picture in their Okta Profile and you want it in tokens:

   * *Security → API → Authorization Servers → default → Claims → Add Claim*

     * **Name**: `picture`
     * **Include in token type**: **ID Token** (and **UserInfo** via access token)
     * **Value type**: **Expression**
     * **Value**: `user.profile.picture`
     * **Include in**: **Any scope** (or at least **profile**)

   > If you skip this, `oktaAuth.getUser()` still often returns `picture` when present, but adding the claim makes it explicit/predictable.

---

# 2) React — dependencies

```bash
npm i @okta/okta-auth-js @okta/okta-react
```

---

# 3) React — Okta config (TypeScript)

`src/shared/services/okta/oktaConfig.ts`

```ts
import { OktaAuth } from '@okta/okta-auth-js';

export const oktaAuth = new OktaAuth({
  issuer: 'https://{yourOktaDomain}/oauth2/default',  // e.g. https://dev-123456.okta.com/oauth2/default
  clientId: '{yourClientId}',
  redirectUri: `${window.location.origin}/#/login/callback`,
  postLogoutRedirectUri: `${window.location.origin}/#/`,
  scopes: ['openid', 'profile', 'email'],             // <- needed for name/picture/email
  tokenManager: {
    storage: 'localStorage', // good for Vite dev reloads; switch to 'sessionStorage' if you prefer
  },
  pkce: true, // default true for SPA, included for clarity
});
```

---

# 4) React — Router & Security wrapper (HashRouter)

### `src/main.tsx` (yours is fine; just ensure HashRouter + Security tree exists in App)

```tsx
import { createRoot } from 'react-dom/client'
import './index.css'
import App from './App.tsx'
import { HashRouter as Router } from 'react-router-dom'
import "react-datepicker/dist/react-datepicker.css";
import LoaderModal from './shared/modals/loader/Loader.tsx';
import Modal from 'react-modal';
Modal.setAppElement('#root');

createRoot(document.getElementById('root')!).render(
  <>
    <LoaderModal />
    <Router>
      <App />
    </Router>
  </>
)
```

### `src/App.tsx` — add **dedicated** callback route

```tsx
import { Navigate, Route, Routes, useNavigate } from 'react-router-dom';
import './App.css';
import { Modules } from './shared/constants/exports/exports';
import 'ag-grid-community/styles/ag-grid.css';
import 'ag-grid-community/styles/ag-theme-alpine.css';

import { AllCommunityModule, ModuleRegistry } from 'ag-grid-community';
import { AllEnterpriseModule } from 'ag-grid-enterprise';
import { useEffect, type JSX } from 'react';
import { LoginCallback, Security } from '@okta/okta-react';
import { oktaAuth } from './shared/services/okta/oktaConfig';

function App(): JSX.Element {
  useEffect(() => {
    ModuleRegistry.registerModules([AllCommunityModule, AllEnterpriseModule]);
  }, []);

  const navigate = useNavigate();
  const restoreOriginalUri = async (_oktaAuth: any, originalUri?: string) => {
    // After Okta finishes, go back to the route the user wanted (or home)
    navigate(originalUri || '/main/home', { replace: true });
  };

  return (
    <Security oktaAuth={oktaAuth} restoreOriginalUri={restoreOriginalUri}>
      <Routes>
        {/* 👇 critical: dedicated callback route for HashRouter */}
        <Route path="/login/callback" element={<LoginCallback />} />

        <Route path="/" element={<Navigate to="/main" />} />
        <Route path="/main/*" element={<Modules.Layout />} />
      </Routes>
    </Security>
  );
}

export default App;
```

---

# 5) React — Guard and routes (Layout)

### `src/shared/modules/layout/Layout.tsx` (key parts)

```tsx
import { Navigate, Route, Routes } from 'react-router-dom';
import Styles from './Layout.module.css';
import { Modules } from '../../constants/exports/exports';
import { useOktaAuth } from '@okta/okta-react';
import { useEffect } from 'react';

const RequireAuth = ({ children }: { children: React.ReactElement }) => {
  const { authState, oktaAuth } = useOktaAuth();

  useEffect(() => {
    if (authState && authState.isAuthenticated === false) {
      oktaAuth.signInWithRedirect();
    }
  }, [authState, oktaAuth]);

  if (!authState) return <div>Loading...</div>;       // transient while tokens load

  return authState.isAuthenticated ? children : null; // signInWithRedirect will handle unauth
};

const Layout: React.FC = () => {
  return (
    <div className={Styles.mainContainer}>
      <div className={Styles.contentMainContainer}>
        <div className={Styles.contentContainer}>
          <Routes>
            <Route path="/" element={<Navigate to="/main/home" />} />
            <Route
              path="/home"
              element={
                <RequireAuth>
                  <Modules.Dashboard />
                </RequireAuth>
              }
            />
            <Route
              path="/renewal-tracker-form"
              element={
                <RequireAuth>
                  <Modules.RenewalTrackerForm />
                </RequireAuth>
              }
            />
          </Routes>
        </div>
      </div>
      <Modules.Footer />
    </div>
  );
};

export default Layout;
```

---

# 6) React — Getting **name** & **image** after login

### Minimal user widget that prefers `/userinfo` (works regardless of ID token contents)

```tsx
import { useOktaAuth } from '@okta/okta-react';
import { useEffect, useState } from 'react';

type UserInfo = {
  name?: string;
  email?: string;
  picture?: string;
  [k: string]: any;
};

export default function UserBadge() {
  const { oktaAuth, authState } = useOktaAuth();
  const [user, setUser] = useState<UserInfo | null>(null);

  useEffect(() => {
    let isMounted = true;
    const load = async () => {
      if (!authState?.isAuthenticated) return;
      // Preferred: always up-to-date claims from /userinfo
      const info = await oktaAuth.getUser();
      if (isMounted) setUser(info);
    };
    load();
    return () => { isMounted = false; };
  }, [authState, oktaAuth]);

  if (!authState || !authState.isAuthenticated) return null;
  if (!user) return <span>Loading user…</span>;

  const initials = (user.name || user.email || 'U')
    .split(' ')
    .map(s => s[0])
    .join('')
    .slice(0, 2)
    .toUpperCase();

  return (
    <div style={{ display: 'flex', alignItems: 'center', gap: 8 }}>
      {user.picture ? (
        <img
          src={user.picture}
          alt="avatar"
          width={32}
          height={32}
          style={{ borderRadius: '50%' }}
          referrerPolicy="no-referrer"
        />
      ) : (
        <div style={{
          width: 32, height: 32, borderRadius: '50%',
          display: 'grid', placeItems: 'center', border: '1px solid #ddd'
        }}>
          {initials}
        </div>
      )}
      <div style={{ display: 'flex', flexDirection: 'column', lineHeight: 1.2 }}>
        <strong>{user.name || user.email}</strong>
        <small>{user.email}</small>
      </div>
    </div>
  );
}
```

> Drop `<UserBadge />` in your header after the user is authenticated.

**Alternative** (ID token claims only):

```ts
// const claims = authState?.idToken?.claims; // may contain name/picture if scope+claim configured
```

…but `getUser()` is safer/consistent.

---

# 7) Scopes recap (critical)

* In `oktaConfig.ts` you **must** request:

  * `openid` (required by OIDC)
  * `profile` (to get name + picture)
  * `email` (if you want email)
* If you created a **custom claim** (e.g., `picture`) and tied it to `profile`, requesting `profile` delivers it.

---

# 8) Logout (optional)

```tsx
import { useOktaAuth } from '@okta/okta-react';

function LogoutButton() {
  const { oktaAuth } = useOktaAuth();
  return (
    <button onClick={() => oktaAuth.signOut()}>Logout</button>
  );
}
```

Okta will send you to `postLogoutRedirectUri` (`/#/`).

---

# 9) Test flow (quick checklist)

1. Start app on `http://localhost:5173`.
2. Navigate to `/#/main/home` → you should be redirected to Okta.
3. Login → redirected to `/#/login/callback?code=...&state=...`.
4. `LoginCallback` exchanges tokens → `restoreOriginalUri` returns you to `/main/home`.
5. Dashboard renders; UserBadge shows name + picture (or initials).

---

That’s it. If you plug these pieces in as shown, you’ll have a stable HashRouter + Okta flow with user **name + avatar** rendered in your UI.
