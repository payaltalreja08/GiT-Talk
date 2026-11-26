# GitTalk AI

GitTalk AI (also referred to as RepoTalk) helps developers explore unfamiliar GitHub repositories. Add a repository and branch, then ask questions in natural language. The application retrieves relevant code snippets and uses Google Gemini to generate answers with source-file references.

## Features

- User registration and login with an HTTP-only JWT cookie.
- GitHub repository ingestion and code-aware chunking.
- Google Gemini embeddings and chat responses.
- MongoDB Atlas Vector Search for repository-scoped retrieval.
- Markdown answers with source files, and saved chat history.

## How it works

```text
React + Vite browser
        |
        | /api requests, auth cookie
        v
Node.js + Express backend ---- MongoDB Atlas
        |                    users and chat history
        | /ingest and /chat   code chunks and vectors
        v
Python + FastAPI AI service
        |                 |
        v                 v
 GitHub repository    Gemini API
```

The Python service clones the selected branch, loads supported files, splits them into chunks, embeds them, and stores them in MongoDB Atlas. For a question, it retrieves the most relevant chunks for that repository and sends the context to Gemini. The Express backend handles authentication and persists the conversation.

## Requirements

- Node.js 20 or later
- Python 3.11
- Git
- A MongoDB Atlas cluster and database user
- A Google AI API key with access to the Gemini models used by the app

## Configure MongoDB Atlas

1. Create a MongoDB Atlas cluster and database user.
2. Allow network access from your computer. For local development, add your current IP rather than allowing all IP addresses.
3. Use a connection URI that names the `github_explorer` database, for example:

   ```text
   mongodb+srv://<USERNAME>:<PASSWORD>@<CLUSTER-HOST>/github_explorer?retryWrites=true&w=majority
   ```

   URL-encode special characters in the username or password.
4. The application can create the database and collections when it first writes data. The MongoDB **Vector Search index is not created by the application**: create an Atlas Vector Search index named `autoembed_index` on `github_explorer.code_chunks`, configured for the embedding vectors and repository filter used by the app.

## Environment variables

For local development, create these files. Use the same MongoDB URI value in both services, under the same variable name.

### `app/.env`

```dotenv
MONGODB_ATLAS_URI=mongodb+srv://<USERNAME>:<PASSWORD>@<CLUSTER-HOST>/github_explorer?retryWrites=true&w=majority
GOOGLE_API_KEY=<YOUR_GOOGLE_AI_API_KEY>
```

### `backend/.env`

```dotenv
MONGODB_ATLAS_URI=mongodb+srv://<USERNAME>:<PASSWORD>@<CLUSTER-HOST>/github_explorer?retryWrites=true&w=majority
JWT_SECRET=<A_LONG_RANDOM_SECRET>
PORT=5001
NODE_ENV=development
```

Generate a JWT secret with Node.js:

```powershell
node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
```

The frontend uses `/api` by default, so no frontend environment file is required for local development. `VITE_API_URL` can be set if the frontend should use a different API base URL.

**Never commit `.env` files or share their contents.** The project `.gitignore` excludes environment files.

## Install

Run these commands from the project root.

Install Node dependencies for the root scripts, backend, and frontend:

```powershell
npm run install:all
```

Create and install the Python environment:

```powershell
py -3.11 -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r app\requirements.txt
```

If PowerShell prevents environment activation, run `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` in that terminal, then activate the environment again.

## Run locally on Windows

Run each service in its own PowerShell terminal. Start from the project root unless the commands below change directories.

### 1. Python AI service

```powershell
cd app
..\venv\Scripts\Activate.ps1
uvicorn server:app --reload --host 127.0.0.1 --port 8000
```

The health endpoint is `http://127.0.0.1:8000/`.

### 2. Node.js backend

```powershell
cd backend
npm run dev
```

The backend listens on port `5001` by default and proxies AI requests to the Python service on port `8000`.

### 3. React frontend

```powershell
cd Frontend
npm run dev
```

Open the local URL printed by Vite, usually `http://localhost:5173`. Vite proxies `/api` requests to the backend.

Register or log in, submit a public GitHub repository URL and branch, then open its chat to ask questions. Repository indexing requires a working MongoDB connection, Google API key, and the Atlas Vector Search index.

## Run with Docker

For Docker, create a root `.env` file containing the same variables from `app/.env` and `backend/.env` (only one `MONGODB_ATLAS_URI` entry is needed). Then run from the project root:

```powershell
docker build -t gittalk-ai .
docker run --rm --env-file .env -p 5001:5001 gittalk-ai
```

Open `http://localhost:5001`. The Express server serves the production frontend build; the Python service runs internally on port `8000`.

## Useful commands

```powershell
npm run lint --prefix Frontend
npm run build --prefix Frontend
```

The backend package does not currently have an automated test suite. The Python `test_*.py` files are manual scripts that depend on live services.

## Project structure

```text
app/       FastAPI service, GitHub ingestion, chunking, embeddings, retrieval, and prompts
backend/   Express API, authentication, MongoDB user/chat persistence, and AI-service proxy
Frontend/  React + Vite user interface
```

## Notes

- The AI service currently indexes selected source/document extensions rather than every file in a repository.
- Ingestion and chat depend on GitHub, MongoDB Atlas, and Google AI being available.
- Review repository URL validation, resource limits, authentication protections, and error handling before exposing this project publicly in production.
