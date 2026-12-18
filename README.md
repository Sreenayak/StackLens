# StackLens

StackLens is an interactive engineering knowledge assistant. It indexes engineering standards and other source documents, retrieves relevant passages using vector similarity, and uses those passages to answer questions and review code. Answers and review findings are designed to be grounded in the indexed material, with citations and retrieval details available for inspection.

## Features

- **Grounded assistant:** Ask questions about indexed standards and code. Responses include passage citations, grounding/confidence information, suggested follow-up questions, and an explanation when the available evidence is insufficient.
- **Retrieval inspector:** Inspect the chunks and prompt trace behind an answer, and follow citations to the matching retrieved passage.
- **Knowledge base:** Browse documents and their chunks, filter a document's passages, run semantic search across the collection, generate an AI brief with suggested questions, and restore the built-in documents.
- **Document ingestion:** Add text documents or import a document/code file from a URL. Documents can be removed from the current server session.
- **RAG code reviewer:** Submit a code sample for findings grounded in the knowledge base, request a grounded fix, compare the proposed fix with a line diff, copy or export the result, and add code to the knowledge base.
- **Prompt Lab:** Inspect the assistant and code-review instructions, few-shot examples, response schema, and current index status.
- **Workspace controls:** Adjust retrieval settings, retry failed questions, clear chat, switch between light and dark themes, and navigate between the assistant, reviewer, documents, and Prompt Lab.
- **External reviewer integration:** The code-review workspace also provides a link/embed for the hosted IntelliFlow AI-4 reviewer.

## Technology

| Area | Technology |
| --- | --- |
| Frontend | React 19, TypeScript, Vite 8 |
| Styling | Tailwind CSS 4 with the Tailwind Vite plugin |
| UI animation and icons | Motion, Lucide React |
| Backend | Node.js, Express 4, TypeScript (`tsx` for development) |
| AI provider | Google GenAI SDK (`@google/genai`) |
| Environment configuration | `dotenv` |
| Build and type checking | Vite, TypeScript (`tsc --noEmit`) |
| Package managers/lockfiles | npm (`package-lock.json`) and Bun (`bun.lock`) |

## How it works

1. The Express server starts with the built-in engineering documents from `server/KnowledgeBase.ts`.
2. Documents are split at headings and paragraph boundaries into chunks targeting 520 characters, with a 95-character overlap.
3. The server embeds chunks with Google's `gemini-embedding-2` model. Embeddings are cached by a SHA-256 digest of the model and chunk input in `.rag-embeddings-cache.json`.
4. A question is embedded and compared with indexed chunks using cosine similarity. The top matching chunks are passed to `gemini-3.1-flash-lite` along with the relevant instructions, conversation context, and response schema.
5. The assistant returns structured answer data, including grounding status, confidence, cited chunks, follow-ups, and prompt/retrieval trace information.

The default chat retrieval settings in the UI are `topK = 4` and `minSimilarity = 0.62`. Search and code review have their own server defaults and bounds. Transient Gemini API failures are retried with exponential backoff.

## Built-in knowledge base

The initial collection contains five engineering standards:

| Document | Category | Code |
| --- | --- | --- |
| Security, Auth & Secrets Handling Standard | Security | `SL-SEC-101` |
| API Gateway, Rate Limits & Error Contracts | Backend API | `SL-API-204` |
| Database, Caching & Latency Budgets | Performance | `SL-PRF-309` |
| TypeScript, React & UI Engineering Guide | Frontend | `SL-FE-412` |
| StackLens RAG & Prompt Calibration Spec | Architecture | `SL-RAG-501` |

## Requirements

- Node.js compatible with Vite 8. A current Node.js LTS release is recommended. The development command uses `tsx`; the `start` script invokes `node server.ts` directly, so use a Node.js release that supports running TypeScript files.
- npm (or Bun, if you prefer the included Bun lockfile).
- A Google Gemini API key for AI-powered indexing, chat, search, briefs, and code review.

## Getting started

Install dependencies from the repository root:

```bash
npm ci
```

Create a local `.env` file in the repository root. Do not commit this file:

```dotenv
GEMINI_API_KEY=your_gemini_api_key
PORT=3000
NODE_ENV=development
```

`GEMINI_API_KEY` is required when the server calls Gemini. `PORT` is optional and defaults to `3000`. `NODE_ENV=production` makes the Express server serve the built frontend instead of using Vite's development middleware.

Start the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000), or use the port printed by the server if you configured a different `PORT`. The first operation that needs embeddings may call the Gemini API; cached embeddings can be reused on subsequent runs.

### Production build and start

Build the frontend:

```bash
npm run build
```

Set `NODE_ENV=production` in the process environment or in `.env`, then start the Express server:

```bash
npm start
```

For example, in PowerShell:

```powershell
$env:NODE_ENV = "production"
npm start
```

The production server serves the `dist/` build and handles the `/api` routes. `npm run preview` runs Vite's static preview server; it does not start the Express API, so use `npm start` for a full production-mode application.

## Environment variables

| Variable | Required | Default | Description |
| --- | --- | --- | --- |
| `GEMINI_API_KEY` | For AI features | — | Google Gemini API key used by the server-side AI pipeline. |
| `PORT` | No | `3000` | Port used by the Express server. |
| `NODE_ENV` | No | Development behavior | Set to `production` to serve the frontend from `dist/`. |
| `DISABLE_HMR` | No | `false` | Set to `true` to disable Vite HMR and file watching. |

The server loads `.env` using `dotenv/config`. Keep credentials server-side: do not add a `VITE_` prefix to secrets or put credentials in frontend code, browser requests, or committed files. `.env` and `.rag-embeddings-cache.json` are ignored by Git. The repository does not include a populated `.env.example`; create `.env` locally as shown above.

## Application sections

### Assistant

Ask questions about the available engineering material. Chat history is sent as context for follow-up questions. Answers can be selected to inspect their prompt trace and retrieved chunks. Citations link the answer back to the retrieved evidence.

### Knowledge Base

Browse the source documents and chunks, filter passages in the selected document, search across documents by meaning, generate a grounded brief, add documents, delete documents, or restore the built-in collection. URL imports accept a URL and optional title/category.

### Code Reviewer

Paste or select a code sample, choose its language and review focus, and run a review against retrieved knowledge-base standards. Findings include severity and recommendations. The reviewer can generate a grounded fix, display the proposed code or a diff, copy the fix, export the review report, and send the code to the knowledge base.

### Prompt Lab

View the configured assistant and code-review prompts, few-shot examples, structured response fields, and index status. This view exposes the current prompt configuration for inspection; it is not a prompt editor.

## HTTP API

The Express API is served by the same process as the frontend. JSON request bodies are limited to 2 MB.

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/api/health` | Report server and index status. |
| `GET` | `/api/documents` | Return source documents, chunks, and index status. |
| `POST` | `/api/index` | Build or rebuild document embeddings; accepts an optional `force` boolean. |
| `POST` | `/api/documents` | Add a document (`title`, `category`, `author`, `content`). |
| `DELETE` | `/api/documents/:id` | Remove a document from the active knowledge base. |
| `POST` | `/api/documents/restore` | Restore any missing built-in documents. |
| `POST` | `/api/documents/fetch-url` | Fetch and add a text/code document from a URL; accepts `url` and optional `title` and `category`. |
| `POST` | `/api/search` | Run semantic search; accepts `query` and optional `topK` and `minSimilarity`. |
| `POST` | `/api/documents/:id/brief` | Generate a grounded brief and suggested questions for a document. |
| `POST` | `/api/code-review` | Run a RAG-grounded code review. |
| `POST` | `/api/code-fix` | Generate a fix from the code, review findings, and retrieved passages. |
| `GET` | `/api/prompt-config` | Return prompt instructions, examples, schema fields, and index status. |
| `POST` | `/api/chat` | Run a RAG question; accepts `query`, optional `history`, `topK`, and `minSimilarity`. |

Errors from AI-backed routes are returned as JSON with an `error` message and a machine-readable `code`.

## Data and persistence

- The source-document collection and user-added documents are held in server memory. Custom additions/deletions are not saved as a document database and are lost when the server process restarts; built-in documents are loaded again on startup.
- The embedding cache is stored locally in `.rag-embeddings-cache.json` and may be reused across restarts. It contains cached vectors, not a persistent document store.
- The cache and local `.env` are excluded from Git by `.gitignore`.

## Project layout

```text
.
├── server.ts                     # Express API and Vite/production server setup
├── server/
│   ├── KnowledgeBase.ts          # Built-in documents and chunking logic
│   └── ragPipeline.ts            # Embedding, retrieval, generation, and code review
├── src/
│   ├── App.tsx                   # Workspace state and top-level view routing
│   ├── main.tsx                  # React application entry point
│   ├── index.css                 # Global styles and Tailwind entry point
│   ├── components/               # Assistant, reviewer, knowledge base, and shared UI
│   ├── types/rag.ts              # Shared API and application types
│   └── utils/lineDiff.ts         # Code-fix diff utility
├── index.html                    # Vite HTML entry point
├── vite.config.ts                # Vite, React, Tailwind, and development settings
├── tsconfig.json                 # TypeScript configuration
├── package.json                  # Dependencies and npm scripts
├── package-lock.json             # npm dependency lockfile
└── bun.lock                      # Bun dependency lockfile
```

## Available scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Express server with Vite development middleware via `tsx`. |
| `npm start` | Start the server with Node.js. Set `NODE_ENV=production` to serve the production build. |
| `npm run build` | Create the production frontend bundle with Vite. |
| `npm run preview` | Preview the Vite build as a static site; does not provide the Express API. |
| `npm run lint` | Run `tsc --noEmit` for a TypeScript check. |
| `npm run clean` | Remove build output using `rm -rf`; use a Unix-compatible shell (such as Git Bash or WSL) on Windows. |

There is currently no dedicated test script in `package.json`.

## Security notes

- Keep Gemini credentials on the server and out of client bundles and version control.
- `CodeReviewerView.tsx` currently contains direct `process.env` references in a client-side module. Vite does not normally expose server `.env` values to browser code; review this path before relying on those references or deploying it. Provider credentials should only be read and used by server-side routes.
- If an `.env` file or API key was committed or pushed previously, ignoring/untracking it does not remove it from prior Git history. Rotate any exposed credentials; history cleanup is a separate operation.
