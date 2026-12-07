# FlashFix AI

A math study app for Thai students. You pick a topic or upload your own notes, try a problem, read the worked solution, and then explain the idea back in your own words. The app grades that explanation and tracks how well you know each topic.

The explain-it-back step is the point of the project. Getting an answer right can be luck; explaining why it is right is harder to fake, so the app uses the explanation to decide what you still need to practise.

## What you can do

| Screen | What happens |
| --- | --- |
| Topic select | Choose from math topics grouped by area (basics, calculus, algebra, statistics and more). Each topic has a difficulty level. |
| Quiz and solution | Answer a problem, then see a step-by-step solution with math rendered by KaTeX. |
| Teach back | Write how you would explain the solution to a friend (15 characters minimum). The AI scores it out of 10 and says what was missing. |
| Mastery | A per-topic score. A passed teach-back adds 15 points, a failed one adds 5, capped at 100. |
| File upload | Upload a PDF, PowerPoint or image of your own material. The app extracts the text, summarises it and builds a multiple-choice exam from it. |
| Flashcards and bookmarks | Review saved problems and cards later. |

## How it works

- **Frontend:** React 18, TypeScript and Vite, with Zustand for state and IndexedDB (`idb`) for local storage. Inputs are checked with Zod and rendered HTML is cleaned with DOMPurify.
- **Files:** PDFs are read with `pdfjs-dist` and `.pptx` files with JSZip. Images go to a vision model.
- **AI:** The default mode, FlashFix Local, needs no API key. You can point it at a local Ollama model, or at Anthropic, OpenAI or Gemini through a small server-side proxy (`api/ai.js` on Vercel, `server/dev-ai-proxy.ts` in development) so keys never reach the browser.
- **Cloud storage (optional):** Supabase stores learning history, mastery scores and an AI response cache if you set the URL and anon key.

## Run it locally

```bash
npm install
cp .env.example .env   # optional, the app runs without any keys
npm run dev
```

Other scripts:

```bash
npm test            # Vitest
npm run type-check  # tsc --noEmit
npm run lint
npm run build
```

## Configuration

All variables are optional. See `.env.example` for the full list.

| Variable | Used for |
| --- | --- |
| `OLLAMA_BASE_URL`, `OLLAMA_MODEL`, `OLLAMA_VISION_MODEL` | A stronger local model through Ollama |
| `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `GEMINI_API_KEY` | Hosted models, read on the server only |
| `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY` | Cloud storage for history, mastery and the AI cache |

## Deploy

The repo includes a `vercel.json`. Import it on Vercel, set the server-side keys you want in the project settings, and deploy. More detail is in [DEPLOYMENT_GUIDE.md](DEPLOYMENT_GUIDE.md) and [SECURITY.md](SECURITY.md).

## Status

Student project, still in progress. The UI copy is in Thai.

## License

MIT. See [LICENSE](LICENSE).
