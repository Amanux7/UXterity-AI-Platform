# UXterity AI Platform

UXterity AI helps product and design teams turn research into actionable improvements. The platform blends AI-assisted UX audits, color psychology analysis, and a real-time assistant to surface practical recommendations across the entire product lifecycle.

## Features
- AI UX assistant available anywhere in the app via keyboard shortcut.
- Automated audits for live URLs, Figma frames, and uploaded artifacts.
- Color psychology engine that returns palette suggestions and WCAG contrast checks.
- Evidence workspace for organizing research, insights, and project context.
- Supabase-backed authentication and persistence for users and projects.

## Architecture
- **Frontend**: React 18, TypeScript, Vite, Tailwind CSS, React Router, Lucide icons.
- **Backend**: Express server (`server/uxai-api.mjs`) that proxies OpenAI traffic and hosts color analysis endpoints.
- **Data & Auth**: Supabase project handles authentication, session management, and storage.

## Getting Started

### Prerequisites
- Node.js 18 or later
- npm (bundled with Node)
- OpenAI API key with access to GPT-4o Mini (or a compatible model)
- Supabase project (URL + anon/public key)

### Installation
```bash
git clone <your-repo-url>
cd ux-ai-platform
npm install
```

### Environment Configuration
Create a root `.env` for the API server:
```env
# .env
OPENAI_API_KEY=sk-...
OPENAI_MODEL=gpt-4o-mini
API_PORT=8787
```

Create `.env.local` for the Vite frontend (never commit secrets):
```env
# .env.local
VITE_AI_PROVIDER=openai
VITE_OPENAI_MODEL=gpt-4o-mini
VITE_AI_PROXY_URL=http://localhost:8787/
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key
```

`.gitignore` already excludes these files—double-check before pushing to GitHub.

### Run Locally
- `npm run dev` – Launches Vite and the API server concurrently (ports 5173 and 8787).
- `npm run api` – Runs the Express API by itself.
- `npm run preview` – Serves the production build after `npm run build`.

### Build for Production
```bash
npm run build    # Emits production assets in dist/
npm run preview  # Spot-check the built bundle locally
```

## Project Structure
```text
ux-ai-platform/
├─ public/                 # Static assets served by Vite
├─ server/
│  └─ uxai-api.mjs         # Express API and OpenAI integrations
├─ src/
│  ├─ components/          # Reusable UI (assistant, UX studio panels, evidence tools)
│  ├─ pages/               # Route-level views (Home, Projects, Evidence Studio, etc.)
│  ├─ lib/                 # Data clients, stores, and HTTP utilities
│  ├─ types/               # Shared TypeScript definitions
│  └─ main.tsx             # Application bootstrap
├─ index.html
├─ package.json
├─ tailwind.config.cjs
└─ vite.config.ts
```

## Key API Endpoints
The Express server defaults to `http://localhost:8787`.

- `GET /api/health` – Simple availability check.
- `POST /api/chat` – Relays chat messages to OpenAI (`{ messages, model }` input).
- `POST /api/colors/analyze` – Returns messaging, palette, and contrast recommendations for a brand color.

## Available Scripts
- `npm run dev` – Concurrent Vite dev server and API.
- `npm run api` – API server only.
- `npm run build` – Production build via Vite.
- `npm run preview` – Preview production build locally.

## Troubleshooting
- Assistant or audit requests failing: ensure `OPENAI_API_KEY` is set and the API server is running.
- Supabase auth errors: verify redirect URLs, the anon key, and project status in Supabase.
- CORS messages in the browser: confirm that `VITE_AI_PROXY_URL` matches the API server origin.
- TypeScript build failures: run `npm run build` to surface diagnostics.

## Security Notes
- Never commit `.env*` or API keys—use secrets managers (e.g., Supabase, Vercel, GitHub Actions).
- Rotate OpenAI and Supabase keys regularly.
- For production, consider putting the Express API behind rate limiting and request validation.

## Contributing
1. Fork the repository and create a feature branch (`git checkout -b feature/your-change`).
2. Implement updates and run `npm run build` before committing.
3. Submit a pull request with context, screenshots, or Looms for UI changes.

## Publishing to GitHub
1. Create an empty repository on GitHub (no README or .gitignore).
2. Initialize locally if needed: `git init`, `git add .`, and `git commit -m "Initial commit"`.
3. Add the remote: `git remote add origin git@github.com:<your-username>/<repo>.git`.
4. Ensure the main branch name matches GitHub: `git branch -M main`.
5. Push the code: `git push -u origin main`.
6. Configure branch protection, required reviews, and CI as desired.

Remember to keep configuration files with secrets out of version control; share deployment values via host-specific secret stores.

## License
Released under the MIT License. Add a `LICENSE` file if it is not already present.
