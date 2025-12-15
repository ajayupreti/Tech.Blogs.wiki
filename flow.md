┌─────────────────────────────────────────────────────────────────────────────┐
│                         USER INITIATES REQUEST                               │
│                  https://www.1mg.com/care-plan/savings                      │
└───────────────────────────────────┬─────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                          BROWSER / CLIENT                                    │
│  ┌────────────────────────────────────────────────────────────────────┐    │
│  │  GET /care-plan/savings HTTP/1.1                                   │    │
│  │  Host: www.1mg.com                                                 │    │
│  │  Cookie: loggedIn=true; user_id=12345; auth_token=xxx             │    │
│  └────────────────────────────────────────────────────────────────────┘    │
└───────────────────────────────────┬─────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                         NODE.JS EXPRESS SERVER                               │
│                         (dweb/server/server.js)                             │
│                                                                              │
│  ┌──────────────────────────────────────────────────────────────────┐     │
│  │  1. Receives HTTP Request                                         │     │
│  │  2. Middleware Pipeline:                                          │     │
│  │     - Cookie Parser                                               │     │
│  │     - Body Parser                                                 │     │
│  │     - CSRF Protection                                             │     │
│  │     - Session Management                                          │     │
│  │     - Authentication                                              │     │
│  └──────────────────────────────────────────────────────────────────┘     │
└───────────────────────────────────┬─────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                         ROUTER / SSR FRAMEWORK                               │
│                    (@tata1mg/router or similar)                             │
│                                                                              │
│  ┌──────────────────────────────────────────────────────────────────┐     │
│  │  1. Match URL pattern: /care-plan/savings                         │     │
│  │  2. Find Component: SavingsPage                                   │     │
│  │  3. Check for serverFetcher: ✅ EXISTS                            │     │
│  │  4. Call serverFetcher BEFORE rendering                           │     │
│  └──────────────────────────────────────────────────────────────────┘     │
└───────────────────────────────────┬─────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    SAVINGSPAGE.SERVERFETCHER                                 │
│         (dweb/src/js/pages/SavingsPage/SavingsPage.js:963)                 │
│                                                                              │
│  ┌──────────────────────────────────────────────────────────────────┐     │
│  │  SavingsPage.serverFetcher = ({ req, res }, { store }) => {      │     │
│  │                                                                    │     │
│  │    // Parse query params                                          │     │
│  │    const queryString = req.originalUrl.split("?")[1] || ""        │     │
│  │    const queryParams = Object.fromEntries(                        │     │
│  │      new URLSearchParams(queryString)                             │     │
│  │    )                                                               │     │
│  │                                                                    │     │
│  │    // Setup Redux store                                           │     │
│  │    store.dispatch(setShowCategoryTree(false))                     │     │
│  │    store.dispatch(addRequiredReducers({ savingsPageReducer }))   │     │
│  │                                                                    │     │
│  │    // Dispatch async thunk ──────────────────────────┐           │     │
│  │    return store.dispatch(                             │           │     │
│  │      fetchSavingsData({ queryParams })                │           │     │
│  │    )                                                  │           │     │
│  └────────────────────────────────────────────────────────┼──────────┘     │
└─────────────────────────────────────────────────────────┼──────────────────┘
                                                           │
                                                           ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    REDUX THUNK: fetchSavingsData                             │
│              (dweb/src/js/pages/SavingsPage/reducer.js:86)                  │
│                                                                              │
│  ┌──────────────────────────────────────────────────────────────────┐     │
│  │  export const fetchSavingsData = createAsyncThunk(               │     │
│  │    "savingsPage/fetchData",                                       │     │
│  │    async (_arg, { extra, dispatch, rejectWithValue }) => {       │     │
│  │                                                                    │     │
│  │      const { api } = extra  // Axios instance                     │     │
│  │      const { queryParams } = _arg || {}                           │     │
│  │      const onServer = typeof window === "undefined" // true      │     │
│  │                                                                    │     │
│  │      try {                                                         │     │
│  │        // Make API call ────────────────────────────┐            │     │
│  │        const res = await api().get(                 │            │     │
│  │          "/api/v4/savings",                         │            │     │
│  │          { params: queryParams }                    │            │     │
│  │        )                                            │            │     │
│  │                                                     │            │     │
│  └─────────────────────────────────────────────────────┼────────────┘     │
└───────────────────────────────────────────────────────┼──────────────────┘
                                                         │
                                                         ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                         API PROXY MIDDLEWARE                                 │
│        (dweb/server/middleware/api_proxy_middleware/api.js)                 │
│                                                                              │
│  ┌──────────────────────────────────────────────────────────────────┐     │
│  │  1. Add headers from request:                                     │     │
│  │     - x-authorization: <auth_token>                               │     │
│  │     - x-visitor-id: <visitor_id>                                  │     │
│  │     - x-city: <user_city>                                         │     │
│  │     - Cookie: <session_cookies>                                   │     │
│  │                                                                    │     │
│  │  2. Forward to Backend API ────────────────────────┐             │     │
│  └────────────────────────────────────────────────────┼─────────────┘     │
└─────────────────────────────────────────────────────┼─────────────────────┘
                                                       │
                                                       ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                         BACKEND API SERVER                                   │
│                    GET /api/v4/savings                                       │
│                                                                              │
│  ┌──────────────────────────────────────────────────────────────────┐     │
│  │  1. Authenticate user from auth_token                             │     │
│  │  2. Check user's subscription status                              │     │
│  │  3. Query database:                                               │     │
│  │     - Does user have active care plan?                            │     │
│  │     - Is subscription expired?                                    │     │
│  │     - What benefits does user have?                               │     │
│  │                                                                    │     │
│  │  4. Decision Logic:                                               │     │
│  └──────────────────────────────────────────────────────────────────┘     │
│                                                                              │
│         ┌────────────────────┐              ┌────────────────────┐         │
│         │  HAS ACTIVE PLAN?  │              │   NO ACTIVE PLAN   │         │
│         └────────┬───────────┘              └─────────┬──────────┘         │
│                  │                                     │                    │
│                  │ YES                                 │ NO                 │
│                  ▼                                     ▼                    │
│         ┌─────────────────────┐            ┌──────────────────────┐       │
│         │  Return Savings     │            │  Return Redirect     │       │
│         │  Page Data          │            │  Information         │       │
│         └──────────┬──────────┘            └──────────┬───────────┘       │
└────────────────────┼──────────────────────────────────┼───────────────────┘
                     │                                   │
                     │                                   │
        ┌────────────▼──────────┐         ┌─────────────▼──────────┐
        │                       │         │                         │
        │  RESPONSE A:          │         │  RESPONSE B:            │
        │  Care Plan User       │         │  Non-Care Plan User     │
        │                       │         │                         │
        │  {                    │         │  {                      │
        │    "data": {          │         │    "data": {            │
        │      "widgets": [...],│         │      "page_properties": {│
        │      "meta_data": {   │         │        "slug": "/sub...",│
        │        "title": "..."  │         │        "redirection_..": 302│
        │      },               │         │      }                  │
        │      "savings": {...} │         │    },                   │
        │    },                 │         │    "is_success": true,  │
        │    "is_success": true,│         │    "status_code": 200   │
        │    "status_code": 200 │         │  }                      │
        │  }                    │         │                         │
        └───────────┬───────────┘         └──────────┬──────────────┘
                    │                                │
                    │                                │
                    └────────────┬───────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    BACK TO REDUX THUNK (continued)                           │
│              (dweb/src/js/pages/SavingsPage/reducer.js:93)                  │
│                                                                              │
│  ┌──────────────────────────────────────────────────────────────────┐     │
│  │        // res = API response from backend                         │     │
│  │                                                                    │     │
│  │        // Client-side redirect check (not executed on server)     │     │
│  │        if (res?.data?.page_properties && !onServer) {             │     │
│  │          const { slug } = res?.data?.page_properties || {}        │     │
│  │          if (slug) {                                              │     │
│  │            window.location.href = slug  // Client-side redirect   │     │
│  │          }                                                         │     │
│  │        }                                                           │     │
│  │                                                                    │     │
│  │        // Return data to Redux store                              │     │
│  │        return Promise.resolve(res.data)                           │     │
│  │      }                                                             │     │
│  │    }                                                               │     │
│  │  )                                                                 │     │
│  └──────────────────────────────────────────────────────────────────┘     │
└───────────────────────────────────────┬─────────────────────────────────────┘
                                        │
                                        ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│              BACK TO SERVERFETCHER .then() HANDLER                           │
│         (dweb/src/js/pages/SavingsPage/SavingsPage.js:969)                 │
│                                                                              │
│  ┌──────────────────────────────────────────────────────────────────┐     │
│  │    .then((response) => {                                          │     │
│  │      // response.meta.requestStatus = "fulfilled"                 │     │
│  │      // response.payload = API response data                      │     │
│  │                                                                    │     │
│  │      if (response.meta.requestStatus === "fulfilled") {           │     │
│  │                                                                    │     │
│  │        // Check for redirect info                                 │     │
│  │        if (response?.payload?.page_properties) { ◄────────────┐  │     │
│  │                                                                │  │     │
│  │          const { slug, redirection_status_code } =             │  │     │
│  │            response.payload.page_properties                    │  │     │
│  │                                                                │  │     │
│  │          // slug = "/subscription-plan/subscriptions"          │  │     │
│  │          // redirection_status_code = 302                      │  │     │
│  │                                                                │  │     │
│  │          const redirectUrl = queryString                       │  │     │
│  │            ? slug + "?" + queryString                          │  │     │
│  │            : slug                                              │  │     │
│  │                                                                │  │     │
│  │          // 🔥 KEY: Call Express res.redirect()               │  │     │
│  │          res.redirect(redirection_status_code, redirectUrl) ──┼──┼─┐  │
│  │        }                                                       │  │ │  │
│  │                                                                │  │ │  │
│  │        return Promise.resolve(response.payload)                │  │ │  │
│  │      }