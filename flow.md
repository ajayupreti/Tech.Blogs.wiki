# SavingsPage Redirect Flow Documentation

## Overview
This document explains the complete architecture and flow for redirecting non-careplan users from the SavingsPage to the subscription plans page.

---

## Table of Contents
1. [Architecture Overview](#architecture-overview)
2. [Server-Side Rendering (SSR) Flow](#server-side-rendering-ssr-flow)
3. [Client-Side Navigation Flow](#client-side-navigation-flow)
4. [Code Components](#code-components)
5. [API Response Structure](#api-response-structure)
6. [Bug Fix Details](#bug-fix-details)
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
URL: https://www.1mg.com/care-plan/savings
```

### Step 2: Express Server Receives Request
```javascript
// File: dweb/server/server.js
app.get('/care-plan/savings', (req, res) => {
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
Route: /care-plan/savings → SavingsPage
Has serverFetcher: ✅ YES
Action: Execute serverFetcher before rendering
```

### Step 4: serverFetcher Execution
```javascript
// File: dweb/src/js/pages/SavingsPage/SavingsPage.js:963

SavingsPage.serverFetcher = ({ req, res }, { store }) => {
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
  
  // 3. Setup Redux store
  store.dispatch(setShowCategoryTree(false))
  store.dispatch(addRequiredReducers({ savingsPageReducer }))
  
  // 4. Dispatch async thunk
  return store.dispatch(fetchSavingsData({ queryParams }))
    .then((response) => {
      // Handle response (see Step 7)
    })
}
```

### Step 5: Redux Thunk Dispatches API Call
```javascript
// File: dweb/src/js/pages/SavingsPage/reducer.js:86

export const fetchSavingsData = createAsyncThunk(
  "savingsPage/fetchData",
  async (_arg, { extra, dispatch, rejectWithValue }) => {
    const { api } = extra  // Axios instance with middleware
    const { queryParams } = _arg || {}
    
    // Check if running on server
    const onServer = typeof window === "undefined"  // true
    
    try {
      // Make API call to backend
      const res = await api().get("/api/v4/savings", { 
        params: queryParams 
      })
      
      // Client-side redirect logic (skipped on server)
      if (res?.data?.page_properties && !onServer) {
        // This won't execute during SSR
        const { slug } = res?.data?.page_properties || {}
        if (slug) {
          window.location.href = slug
        }
      }
      
      // Return data to Redux
      return Promise.resolve(res.data)
      
    } catch (err) {
      // Error handling
      if (!onServer && (err.status_code === 400 || err.status_code === 401)) {
        window.location.href = "/subscription-plan/subscriptions"
      }
      return rejectWithValue(err)
    }
  }
)
```

### Step 6: Backend API Processing

```javascript
// Backend API: GET /api/v4/savings

// 1. Extract user info from headers/cookies
const userId = extractUserFromToken(req.headers['x-authorization'])

// 2. Query database
const subscription = await db.query(`
  SELECT * FROM user_subscriptions 
  WHERE user_id = ? AND status = 'active'
`, [userId])

// 3. Decision logic
if (subscription && subscription.plan_type === 'care_plan') {
  // User has active care plan
  return {
    data: {
      widgets: [...],  // Savings page widgets
      meta_data: {...},
      savings_data: {...}
    },
    is_success: true,
    status_code: 200
  }
} else {
  // User does NOT have care plan
  return {
    data: {
      page_properties: {
        slug: "/subscription-plan/subscriptions",
        redirection_status_code: 302
      }
    },
    is_success: true,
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
    if (response?.payload?.page_properties) {
      // Extract redirect details
      const { slug, redirection_status_code } = 
        response.payload.page_properties
      
      // slug = "/subscription-plan/subscriptions"
      // redirection_status_code = 302
      
      // Preserve query params
      const redirectUrl = queryString 
        ? slug + "?" + queryString 
        : slug
      
      // 🔥 CRITICAL: Send HTTP redirect
      res.redirect(redirection_status_code, redirectUrl)
      
      // Express sets HTTP response:
      // HTTP/1.1 302 Found
      // Location: /subscription-plan/subscriptions
    }
    
    // Return data for rendering (if no redirect)
    return Promise.resolve(response.payload)
  }
  
  else if (response.meta.requestStatus === "rejected") {
    // Handle errors
    if (response.payload.status_code === 400) {
      return Promise.reject(error400)
    }
    return Promise.reject(response.payload)
  }
})
```

### Step 8: Browser Receives Response

**Scenario A: Non-Careplan User (Redirect)**
```http
HTTP/1.1 302 Found
Location: /subscription-plan/subscriptions?utm_source=google
Set-Cookie: ...
```
Browser automatically navigates to new URL.

**Scenario B: Careplan User (Normal)**
```http
HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8

<!DOCTYPE html>
<html>
  <head>...</head>
  <body>
    <div id="root">
      <!-- Rendered SavingsPage component -->
    </div>
  </body>
</html>
```

---

## Client-Side Navigation Flow

### When Does This Happen?
- User is already on the website (SPA loaded)
- Clicks a link: `<Link to="/care-plan/savings">View Savings</Link>`
- Browser back/forward buttons (in some cases)

### Step 1: React Router Intercepts
```javascript
// React Router catches navigation
// Does NOT make HTTP request to server
// Updates browser URL using History API
window.history.pushState({}, '', '/care-plan/savings')
```

### Step 2: Component Mounts
```javascript
// File: dweb/src/js/pages/SavingsPage/SavingsPage.js:45

function SavingsPage() {
  const dispatch = useDispatch()
  const location = useLocation()
  const queryParams = getQueryObject(location.search)
  
  const { savingsPageData, isLoading } = useSelector(
    state => state.savingsPageReducer
  )
  
  // Effect runs on mount
  useEffect(() => {
    if (!savingsPageData) {
      // Fetch data from API
      dispatch(fetchSavingsData({ queryParams }))
    }
  }, [isFetched])
  
  // Render component
  return <div>...</div>
}
```

### Step 3: Redux Thunk Executes (Client-Side)
```javascript
// Same thunk, but now:
const onServer = typeof window === "undefined"  // false (client)

const res = await api().get("/api/v4/savings", { params: queryParams })

// Client-side redirect check NOW EXECUTES
if (res?.data?.page_properties && !onServer) {  // ✅ Condition is TRUE
  const { slug } = res?.data?.page_properties || {}
  if (slug) {
    // JavaScript redirect (full page reload)
    window.location.href = slug
    
    // Browser navigates to: /subscription-plan/subscriptions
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

### 1. SavingsPage Component
**File:** `dweb/src/js/pages/SavingsPage/SavingsPage.js`

```javascript
// Main React component
function SavingsPage() {
  // Component logic
}

// Server-side data fetcher (runs before rendering)
SavingsPage.serverFetcher = ({ req, res }, { store }) => {
  // Pre-render logic
}

export default SavingsPage
```

### 2. Redux Reducer
**File:** `dweb/src/js/pages/SavingsPage/reducer.js`

```javascript
// Async thunk for API call
export const fetchSavingsData = createAsyncThunk(
  "savingsPage/fetchData",
  async (_arg, { extra, dispatch, rejectWithValue }) => {
    // API call logic
  }
)

// Slice definition
export const savingsPageSlice = createSlice({
  name: "savingsPage",
  initialState,
  reducers: { /* ... */ },
  extraReducers: (builder) => {
    // Handle async thunk states
    builder.addCase(fetchSavingsData.fulfilled, (state, action) => {
      state.savingsPageData = parseWidgetData({ data: action?.payload })
    })
  }
})
```

### 3. API Proxy Middleware
**File:** `dweb/server/middleware/api_proxy_middleware/api.js`

```javascript
// Adds headers from request to API call
const requestInterceptor = (request, serviceHeaders = []) => {
  // Add auth token
  if (authToken) {
    request.headers['x-authorization'] = authToken
  }
  
  // Add cookies
  request.headers.cookie = cookieString
  
  return request
}
```

---

## API Response Structure

### Non-Careplan User Response
```json
{
  "data": {
    "page_properties": {
      "slug": "/subscription-plan/subscriptions",
      "redirection_status_code": 302
    }
  },
  "partial_complete": false,
  "is_success": true,
  "status_code": 200
}
```

### Careplan User Response
```json
{
  "data": {
    "widgets": [
      {
        "type": "savingsInformation",
        "widgetData": { /* ... */ }
      },
      {
        "type": "benefitsList",
        "widgetData": { /* ... */ }
      }
    ],
    "meta_data": {
      "title": "My Savings - 1mg",
      "description": "View your care plan savings"
    },
    "savings_data": {
      "total_saved": "₹5,420",
      "orders_count": 12
    }
  },
  "is_success": true,
  "status_code": 200
}
```

---

## Bug Fix Details

### The Problem

**Original Code:**
```javascript
// ❌ BROKEN
SavingsPage.serverFetcher = ({ req }, { store }) => {
  //                              Missing res parameter!
  
  return store.dispatch(fetchSavingsData({ queryParams }))
    .then((res) => {
      //    ^ This 'res' is the thunk result, not Express response
      
      if (res?.payload?.page_properties) {
        res.redirect(redirection_status_code, redirectUrl)
        // ❌ Trying to call .redirect() on wrong object
        // This fails silently - does nothing
      }
    })
}
```

**Issues:**
1. ❌ Missing `res` parameter in function signature
2. ❌ Variable name collision (`res` used for both Express response and thunk result)
3. ❌ Silent failure - no errors thrown, just doesn't redirect
4. ❌ Works in local but fails in production (different SSR behavior)

### The Solution

**Fixed Code:**
```javascript
// ✅ FIXED
SavingsPage.serverFetcher = ({ req, res }, { store }) => {
  //                              ✅ Added res parameter
  
  const queryString = req.originalUrl.split("?")[1] || ""
  const queryParams = Object.fromEntries(
    new URLSearchParams(queryString)
  )
  
  return store.dispatch(fetchSavingsData({ queryParams }))
    .then((response) => {
      //    ✅ Renamed to 'response' to avoid confusion
      
      if (response.meta.requestStatus === "fulfilled") {
        if (response?.payload?.page_properties) {
          const { slug, redirection_status_code } = 
            response.payload.page_properties
          
          const redirectUrl = queryString 
            ? slug + "?" + queryString 
            : slug
          
          // ✅ Now calls Express res.redirect() correctly
          res.redirect(redirection_status_code, redirectUrl)
        }
      }
    })
}
```

**Key Changes:**
1. ✅ Added `res` to destructured parameters
2. ✅ Renamed API response variable to `response`
3. ✅ Proper query parameter parsing
4. ✅ Correct redirect method called

---

## Testing Guide

### Test Scenarios

#### 1. SSR - Non-Careplan User
```bash
# Test command
curl -I https://www.1mg.com/care-plan/savings

# Expected response
HTTP/1.1 302 Found
Location: /subscription-plan/subscriptions
```

#### 2. SSR - Careplan User
```bash
# Test command (with auth)
curl -H "Cookie: auth_token=xxx" https://www.1mg.com/care-plan/savings

# Expected response
HTTP/1.1 200 OK
Content-Type: text/html
# ... HTML content with savings page
```

#### 3. CSR - Non-Careplan User
1. Load any page on 1mg.com
2. Open browser DevTools (Network tab)
3. Click link to `/care-plan/savings`
4. Should see:
   - XHR request to `/api/v4/savings`
   - Response with `page_properties`
   - Browser redirects to `/subscription-plan/subscriptions`

#### 4. Query Parameter Preservation
```bash
# Test with UTM parameters
curl -I "https://www.1mg.com/care-plan/savings?utm_source=google&utm_campaign=winter"

# Expected redirect
Location: /subscription-plan/subscriptions?utm_source=google&utm_campaign=winter
```

### Manual Testing Checklist

- [ ] Non-careplan user visits `/care-plan/savings` (initial load)
- [ ] Non-careplan user navigates to `/care-plan/savings` (client-side)
- [ ] Careplan user visits `/care-plan/savings` (sees savings page)
- [ ] Query parameters are preserved in redirect
- [ ] No console errors
- [ ] No infinite redirect loops
- [ ] Works in production environment
- [ ] Works in local development

### Debug Tips

1. **Check serverFetcher execution:**
```javascript
console.log("serverFetcher called:", { req: req.originalUrl, hasRes: !!res })
```

2. **Check API response:**
```javascript
console.log("API response:", response?.payload?.page_properties)
```

3. **Monitor redirects:**
```javascript
if (response?.payload?.page_properties) {
  console.log("Redirecting to:", slug, "with code:", redirection_status_code)
  res.redirect(redirection_status_code, redirectUrl)
}
```

4. **Browser DevTools:**
   - Network tab: Check for 302 responses
   - Console: Look for errors or warnings
   - Application tab: Check cookies and session

---

## Conclusion

The redirect system uses a dual approach:
- **Server-side**: HTTP 302 redirects via Express `res.redirect()`
- **Client-side**: JavaScript redirects via `window.location.href`

The critical fix was ensuring the Express `res` object is available in `serverFetcher` to enable proper HTTP redirects during server-side rendering.

---

## Related Files

- `dweb/src/js/pages/SavingsPage/SavingsPage.js` - Main component
- `dweb/src/js/pages/SavingsPage/reducer.js` - Redux logic
- `dweb/server/index.js` - SSR handler
- `dweb/server/middleware/api_proxy_middleware/api.js` - API proxy

---

**Last Updated:** December 15, 2025  
**Maintained By:** Engineering Team