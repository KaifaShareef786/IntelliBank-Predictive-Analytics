# Deployment Checklist

## Before deployment
- [ ] Extract ZIP and verify `index.html`, `styles.css`, `app.js` are in the project root.
- [ ] Replace any project-specific placeholder text you do not want to present.
- [ ] Use only synthetic or approved de-identified data in public demos.
- [ ] Test the site locally using `python -m http.server 8000`.
- [ ] Confirm charts and XLSX parsing load (CDN connection required).

## GitHub Pages
- [ ] Create/open the repository.
- [ ] Upload ZIP contents, not the outer folder.
- [ ] Settings → Pages → Deploy from branch → `main` → `/ (root)`.
- [ ] Wait for the deployment and test navigation, imports, local workflows and CSV exports.
- [ ] Remember: Pages does not execute `/api/chat.js` or the Python backend.

## Vercel + Gemini
- [ ] Import repository into Vercel.
- [ ] Confirm `api/chat.js`, `vercel.json` and `package.json` are at root.
- [ ] Add `GEMINI_API_KEY` as an Environment Variable.
- [ ] Redeploy and test chatbot.
- [ ] Do not expose secrets in source code or screenshots.

## Backend
- [ ] Deploy `/backend` separately to a Python-capable host if needed.
- [ ] Configure CORS to only the frontend origin.
- [ ] Add authentication, rate limits, validation and persistent storage before any real data.
- [ ] Keep test and demo datasets synthetic.
