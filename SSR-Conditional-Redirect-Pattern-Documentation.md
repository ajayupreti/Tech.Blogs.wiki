# SSR Conditional Redirect Pattern Documentation

## Overview
This document explains a common architecture pattern for implementing conditional redirects in Server-Side Rendered (SSR) React applications with Redux. It demonstrates how to redirect users based on server-side API responses while maintaining proper SEO and user experience.

**Use Case:** Redirect unauthorized or non-subscribed users from protected pages to appropriate landing pages, while allowing authorized users to view the content.

---

## Table of Contents
1. [Architecture Overview](#architecture-overview)
2. [Server-Side Rendering (SSR) Flow](#server-side-rendering-ssr-flow)
3. [Client-Side Navigation Flow](#client-side-navigation-flow)
4. [Code Components](#code-components)
5. [API Response Structure](#api-response-structure)
6. [Common Bug Pattern](#common-bug-pattern)
7. [Testing Guide](#testing-guide)

---

## Architecture Overview

### System Components

```
┌─────────────┐
│   Browser   │
└──────┬──────┘
       │
       ▼
┌─────────────────┐
│  Express Server │
└──────┬──────────┘
       │
       ▼
┌─────────────────┐       ┌──────────────┐
│  SSR Framework  │──────▶│  serverFetcher│
└──────┬──────────┘       └──────┬───────┘
       │                         │
       ▼                         ▼
┌─────────────────┐       ┌──────────────┐
│ React Component │       │ Redux Thunk  │
└─────────────────┘       └──────┬───────┘
                                 │
                                 ▼
                          ┌──────────────┐
                          │ Backend API  │
                          └──────────────┘
```

### Request Types

| Type | Entry Point | Redirect Method | Use Case |
|------|------------|-----------------|----------|
| **SSR** | Initial page load | `res.redirect(302, url)` | First visit, Direct URL |
| **CSR** | Client navigation | `window.location.href` | SPA navigation |

---

## Server-Side Rendering (SSR) Flow

### Step 1: User Request
```
User Action: Types URL or clicks external link
URL: https://example.com/protected-page
```

### Step 2: Express Server Receives Request
```javascript
// File: server/server.js
app.get('/protected-page', (req, res) => {
  // Middleware stack:
  // - Cookie parser
  // - Session handler
  // - CSRF protection
  // - Authentication
})
```

### Step 3: Router Matches Route
```javascript
// SSR Framework finds component
Route: /protected-page → ProtectedPage
Has serverFetcher: ✅ YES
Action: Execute serverFetcher before rendering
```

### Step 4: serverFetcher Execution
```javascript
// File: src/pages/ProtectedPage/ProtectedPage.js

ProtectedPage.serverFetcher = ({ req, res }, { store }) => {
  // Parameters:
  // - req: Express request object
  // - res: Express response object ⭐ (Critical for redirect)
  // - store: Redux store instance
  
  // 1. Parse query string
  const queryString = req.originalUrl.split("?")[1] || ""
  // Example: "utm_source=google&utm_campaign=winter"
  
  // 2. Convert to object
  const queryParams = Object.fromEntries(
    new URLSearchParams(queryString)
  )
  // Result: { utm_source: "google", utm_campaign: "winter" }
  
  // 3. Setup Redux store state
  store.dispatch(initializePageState())
  store.dispatch(addRequiredReducers({ protectedPageReducer }))
  
  // 4. Dispatch async thunk to check user access
  return store.dispatch(fetchPageData({ queryParams }))
    .then((response) => {
      // Handle response (see Step 7)
    })
}
```

### Step 5: Redux Thunk Dispatches API Call
```javascript
// File: src/pages/ProtectedPage/reducer.js

export const fetchPageData = createAsyncThunk(
  "protectedPage/fetchData",
  async (_arg, { extra, dispatch, rejectWithValue }) => {
    const { api } = extra  // Axios instance with middleware
    const { queryParams } = _arg || {}
    
    // Check if running on server
    const onServer = typeof window === "undefined"  // true on server
    
    try {
      // Make API call to backend
      const res = await api().get("/api/v1/protected-data", { 
        params: queryParams 
      })
      
      // Client-side redirect logic (skipped on server)
      if (res?.data?.redirect_info && !onServer) {
        // This won't execute during SSR
        const { redirect_url } = res?.data?.redirect_info || {}
        if (redirect_url) {
          window.location.href = redirect_url
        }
      }
      
      // Return data to Redux
      return Promise.resolve(res.data)
      
    } catch (err) {
      // Error handling
      if (!onServer && (err.status_code === 401 || err.status_code === 403)) {
        window.location.href = "/login"
      }
      return rejectWithValue(err)
    }
  }
)
```

### Step 6: Backend API Processing

```javascript
// Backend API: GET /api/v1/protected-data

// 1. Extract user info from headers/cookies
const userId = extractUserFromToken(req.headers['authorization'])

// 2. Check user permissions/subscriptions
const hasAccess = await checkUserAccess(userId)

// 3. Decision logic
if (hasAccess) {
  // User has required access
  return {
    data: {
      content: {...},      // Page content
      user_info: {...},    // User details
      metadata: {...}      // Page metadata
    },
    success: true,
    status_code: 200
  }
} else {
  // User does NOT have access - send redirect info
  return {
    data: {
      redirect_info: {
        redirect_url: "/subscription-plans",
        status_code: 302
      }
    },
    success: true,
    status_code: 200
  }
}
```

### Step 7: serverFetcher Handles Response
```javascript
.then((response) => {
  // response structure:
  // {
  //   meta: { requestStatus: "fulfilled" },
  //   payload: { /* API response data */ }
  // }
  
  if (response.meta.requestStatus === "fulfilled") {
    
    // Check for redirect information
    if (response?.payload?.redirect_info) {
      // Extract redirect details
      const { redirect_url, status_code } = 
        response.payload.redirect_info
      
      // redirect_url = "/subscription-plans"
      // status_code = 302
      
      // Preserve query params
      const finalUrl = queryString 
        ? redirect_url + "?" + queryString 
        : redirect_url
      
      // 🔥 CRITICAL: Send HTTP redirect
      res.redirect(status_code, finalUrl)
      
      // Express sets HTTP response:
      // HTTP/1.1 302 Found
      // Location: /subscription-plans
    }
    
    // Return data for rendering (if no redirect)
    return Promise.resolve(response.payload)
  }
  
  else if (response.meta.requestStatus === "rejected") {
    // Handle errors
    if (response.payload.status_code === 401) {
      return Promise.reject({ redirect_url: "/login" })
    }
    return Promise.reject(response.payload)
  }
})
```

### Step 8: Browser Receives Response

**Scenario A: Unauthorized User (Redirect)**
```http
HTTP/1.1 302 Found
Location: /subscription-plans?utm_source=google
Set-Cookie: ...
```
Browser automatically navigates to new URL.

**Scenario B: Authorized User (Normal)**
```http
HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8

<!DOCTYPE html>
<html>
  <head>...</head>
  <body>
    <div id="root">
      <!-- Rendered protected page component -->
    </div>
  </body>
</html>
```

---

## Client-Side Navigation Flow

### When Does This Happen?
- User is already on the website (SPA loaded)
- Clicks an internal link: `<Link to="/protected-page">View Content</Link>`
- Browser back/forward buttons (in some cases)

### Step 1: React Router Intercepts
```javascript
// React Router catches navigation
// Does NOT make HTTP request to server
// Updates browser URL using History API
window.history.pushState({}, '', '/protected-page')
```

### Step 2: Component Mounts
```javascript
// File: src/pages/ProtectedPage/ProtectedPage.js

function ProtectedPage() {
  const dispatch = useDispatch()
  const location = useLocation()
  const queryParams = getQueryObject(location.search)
  
  const { pageData, isLoading } = useSelector(
    state => state.protectedPageReducer
  )
  
  // Effect runs on mount
  useEffect(() => {
    if (!pageData) {
      // Fetch data from API
      dispatch(fetchPageData({ queryParams }))
    }
  }, [])
  
  // Render component
  return <div>{/* Component content */}</div>
}
```

### Step 3: Redux Thunk Executes (Client-Side)
```javascript
// Same thunk, but now:
const onServer = typeof window === "undefined"  // false (client)

const res = await api().get("/api/v1/protected-data", { params: queryParams })

// Client-side redirect check NOW EXECUTES
if (res?.data?.redirect_info && !onServer) {  // ✅ Condition is TRUE
  const { redirect_url } = res?.data?.redirect_info || {}
  if (redirect_url) {
    // JavaScript redirect (full page reload)
    window.location.href = redirect_url
    
    // Browser navigates to: /subscription-plans
    // This triggers a new HTTP request (back to SSR flow)
  }
}
```

### Flow Comparison

| Aspect | SSR Flow | CSR Flow |
|--------|----------|----------|
| **Trigger** | Direct URL, External link | SPA navigation |
| **Entry Point** | Express server | React component |
| **serverFetcher** | ✅ Runs | ❌ Doesn't run |
| **API Call From** | Node.js server | Browser |
| **Redirect Method** | `res.redirect(302)` | `window.location.href` |
| **HTTP Response** | 302 redirect | 200 then JS redirect |
| **User Experience** | Immediate redirect | Brief flash possible |
| **SEO Impact** | Proper HTTP redirect | JavaScript redirect |

---

## Code Components

### 1. Protected Page Component
**File:** `src/pages/ProtectedPage/ProtectedPage.js`

```javascript
// Main React component
function ProtectedPage() {
  // Component logic
}

// Server-side data fetcher (runs before rendering)
ProtectedPage.serverFetcher = ({ req, res }, { store }) => {
  // Pre-render logic
}

export default ProtectedPage
```

### 2. Redux Reducer
**File:** `src/pages/ProtectedPage/reducer.js`

```javascript
// Async thunk for API call
export const fetchPageData = createAsyncThunk(
  "protectedPage/fetchData",
  async (_arg, { extra, dispatch, rejectWithValue }) => {
    // API call logic
  }
)

// Slice definition
export const protectedPageSlice = createSlice({
  name: "protectedPage",
  initialState,
  reducers: { /* ... */ },
  extraReducers: (builder) => {
    // Handle async thunk states
    builder.addCase(fetchPageData.fulfilled, (state, action) => {
      state.pageData = action.payload
    })
  }
})
```

### 3. API Proxy Middleware
**File:** `server/middleware/api_proxy.js`

```javascript
// Adds headers from request to API call
const requestInterceptor = (request, serviceHeaders = []) => {
  // Add auth token
  if (authToken) {
    request.headers['authorization'] = `Bearer ${authToken}`
  }
  
  // Add cookies
  request.headers.cookie = cookieString
  
  return request
}
```

---

## API Response Structure

### Unauthorized User Response (Redirect Required)
```json
{
  "data": {
    "redirect_info": {
      "redirect_url": "/subscription-plans",
      "status_code": 302,
      "reason": "subscription_required"
    }
  },
  "success": true,
  "status_code": 200
}
```

### Authorized User Response (Show Content)
```json
{
  "data": {
    "content": {
      "title": "Welcome Back!",
      "sections": [...]
    },
    "user_info": {
      "name": "John Doe",
      "subscription_status": "active"
    },
    "metadata": {
      "title": "Protected Content",
      "description": "Your personalized dashboard"
    }
  },
  "success": true,
  "status_code": 200
}
```

---

## Common Bug Pattern

### The Problem

This is a **very common bug** in SSR applications with Redux!

**Broken Code:**
```javascript
// ❌ BROKEN PATTERN
ProtectedPage.serverFetcher = ({ req }, { store }) => {
  //                              ⚠️ Missing res parameter!
  
  return store.dispatch(fetchPageData({ queryParams }))
    .then((res) => {
      //    ^ This 'res' is the thunk result, NOT Express response
      
      if (res?.payload?.redirect_info) {
        res.redirect(status_code, redirect_url)
        // ❌ Trying to call .redirect() on wrong object
        // This fails silently - does nothing!
      }
    })
}
```

**Why This Happens:**
1. ❌ Developer forgets to add `res` to destructured parameters
2. ❌ Variable name collision: `res` used for both Express response and API response
3. ❌ JavaScript doesn't throw error (no .redirect() method just returns undefined)
4. ❌ Silent failure - works in some environments, fails in others

**Symptoms:**
- ✅ Works in local development (might use different SSR behavior)
- ❌ Fails in production (strict SSR)
- ❌ Users see protected page when they shouldn't
- ❌ No errors in logs (silent failure)

### The Solution

**Fixed Code:**
```javascript
// ✅ CORRECT PATTERN
ProtectedPage.serverFetcher = ({ req, res }, { store }) => {
  //                              ✅ Added res parameter
  
  const queryString = req.originalUrl.split("?")[1] || ""
  const queryParams = Object.fromEntries(
    new URLSearchParams(queryString)
  )
  
  return store.dispatch(fetchPageData({ queryParams }))
    .then((response) => {
      //    ✅ Renamed to 'response' to avoid confusion
      
      if (response.meta.requestStatus === "fulfilled") {
        if (response?.payload?.redirect_info) {
          const { redirect_url, status_code } = 
            response.payload.redirect_info
          
          const finalUrl = queryString 
            ? redirect_url + "?" + queryString 
            : redirect_url
          
          // ✅ Now calls Express res.redirect() correctly
          res.redirect(status_code, finalUrl)
        }
      }
    })
}
```

**Key Fixes:**
1. ✅ Add `res` to destructured parameters
2. ✅ Rename thunk result variable to avoid collision
3. ✅ Properly parse and preserve query parameters
4. ✅ Call correct redirect method on Express response object

---

## Testing Guide

### Test Scenarios

#### 1. SSR - Unauthorized User
```bash
# Test command (no auth)
curl -I https://example.com/protected-page

# Expected response
HTTP/1.1 302 Found
Location: /subscription-plans
```

#### 2. SSR - Authorized User
```bash
# Test command (with auth)
curl -H "Authorization: Bearer <token>" https://example.com/protected-page

# Expected response
HTTP/1.1 200 OK
Content-Type: text/html
# ... HTML content with protected page
```

#### 3. CSR - Unauthorized User
1. Load any page on your site
2. Open browser DevTools (Network tab)
3. Click link to protected page
4. Should see:
   - XHR request to API endpoint
   - Response with `redirect_info`
   - Browser redirects to alternate page

#### 4. Query Parameter Preservation
```bash
# Test with tracking parameters
curl -I "https://example.com/protected-page?utm_source=email&campaign=spring"

# Expected redirect
Location: /subscription-plans?utm_source=email&campaign=spring
```

### Manual Testing Checklist

- [ ] Unauthorized user visits protected page (initial load) → redirects
- [ ] Unauthorized user navigates to protected page (client-side) → redirects
- [ ] Authorized user visits protected page → sees content
- [ ] Query parameters are preserved in redirect
- [ ] No console errors
- [ ] No infinite redirect loops
- [ ] Works in production environment
- [ ] Works in local development

### Debug Tips

1. **Check serverFetcher execution:**
```javascript
console.log("serverFetcher called:", { 
  url: req.originalUrl, 
  hasRes: !!res,
  resType: typeof res 
})
```

2. **Check API response:**
```javascript
console.log("API response:", {
  hasRedirectInfo: !!response?.payload?.redirect_info,
  redirectUrl: response?.payload?.redirect_info?.redirect_url
})
```

3. **Monitor redirects:**
```javascript
if (response?.payload?.redirect_info) {
  console.log("Redirecting:", {
    from: req.originalUrl,
    to: finalUrl,
    code: status_code
  })
  res.redirect(status_code, finalUrl)
}
```

4. **Browser DevTools:**
   - Network tab: Check for 302 responses
   - Console: Look for errors or warnings
   - Application tab: Check cookies and session

---

## Best Practices

### 1. Always Include Both req and res
```javascript
// ✅ Good
ComponentName.serverFetcher = ({ req, res }, { store }) => { }

// ❌ Bad
ComponentName.serverFetcher = ({ req }, { store }) => { }
```

### 2. Use Different Variable Names
```javascript
// ✅ Good - clear distinction
.then((response) => {
  res.redirect(302, url)  // Express response
})

// ❌ Bad - confusing
.then((res) => {
  res.redirect(302, url)  // Which res?
})
```

### 3. Preserve Query Parameters
```javascript
// ✅ Good
const finalUrl = queryString ? url + "?" + queryString : url
res.redirect(302, finalUrl)

// ❌ Bad - loses tracking data
res.redirect(302, url)
```

### 4. Handle Both SSR and CSR
```javascript
// ✅ Good - works in both contexts
const onServer = typeof window === "undefined"

if (redirectInfo && !onServer) {
  window.location.href = redirectUrl
}

// In serverFetcher
if (redirectInfo) {
  res.redirect(302, redirectUrl)
}
```

---

## Conclusion

This pattern demonstrates how to implement conditional redirects in SSR React applications:

- **Server-side**: Use HTTP 302 redirects via Express `res.redirect()`
- **Client-side**: Use JavaScript redirects via `window.location.href`

The critical implementation detail is ensuring the Express `res` object is properly available in `serverFetcher` to enable proper HTTP redirects during server-side rendering.

---

## Framework Compatibility

This pattern works with:
- ✅ React SSR with Express
- ✅ Next.js (with custom server)
- ✅ Remix (with loaders)
- ✅ After.js
- ✅ Razzle
- ✅ Any custom SSR React setup

Adapt the `serverFetcher` pattern to match your framework's data fetching conventions.

---

**Last Updated:** December 15, 2025  
**License:** MIT