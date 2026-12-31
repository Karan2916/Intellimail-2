# IntelliMail

IntelliMail is an email assistant with Gemini-powered email drafting,
summarization, image summarization, and semantic search. The React client uses
Google sign-in and the Gmail API; an Express server provides the Gemini-backed
API.

## Requirements

- Node.js 18 or later
- A Gemini API key
- A Google OAuth client ID configured for the local web application

## Run locally

Install the client and server workspace dependencies from the repository root:

```bash
npm install
```

Create `server/.env` and add the Gemini key:

```env
GEMINI_API_KEY=your_gemini_api_key
```

Create `client/.env.local` and add the Google OAuth client ID:

```env
VITE_GOOGLE_CLIENT_ID=your_google_oauth_client_id
```

Keep both files out of version control. The server loads `server/.env` at
startup. The Vite client proxies `/api` requests to the local server on port
`10000` during development.

Start both workspaces from the repository root:

```bash
npm run dev
```

Open the Vite URL printed in the terminal (normally
`http://localhost:5173`). The server listens on port `10000` by default.

To use a different API endpoint, set `VITE_API_BASE_URL` in the client
environment to a URL ending in `/api`. Production builds otherwise use the
configured hosted API endpoint.

## Available server routes

- `GET /api/health`
- `POST /api/generate`
- `POST /api/summarize-text`
- `POST /api/summarize-image`
- `POST /api/search`
