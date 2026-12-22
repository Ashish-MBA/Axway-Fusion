# Agent guide

One-page concept and clickable prototype for "Amplify Fusion" by Ashish Anand.
Works with any coding agent (Codex, Gemini CLI, Claude Code and others).

**Files:** `index.html` (page + prototype, one 1 MB file with 18 inline scripts), `assets/`, `README.md`.
**Live:** https://axway-amplify-fusion-final-github.vercel.app

## Before you start

```bash
git pull --rebase origin main
```

- One tool edits `index.html` at a time. Two tools on one big file will clash.
- Never force-push. Never commit secrets, tokens or `.env` files.

## Page text

- Less text, more visuals: cards, chips, diagrams, icons, small animation. When asked to cut, cut by more than half.
- Plain words. Avoid jargon. No filler lines that repeat the cards below them.
- Do not use the word "should". The only allowed hit is an external article title in Sources.
- No new em dashes.
- Figures are illustrative. Keep the banner and the "Illustrative" notes.
- Competitor and trend claims are vendor-reported. No vendor counts on the page.
- No pilot or single-company proposals. No invented quotes or testimonials.
- Describe the product, not the author's goals or audience.

## Prototype

- The overlay is `#ax-proto-fs`. It has 11 screens. Keep 11. Do not remove features.
- Tour journeys live in the `JOURNEYS` array. `?jspeed=4` plays them faster. `#proto=<screen>` opens a screen.
- No explanatory text boxes in the prototype.
- New CSS classes need a prefix (for example `ho-`). Plain names such as `.hc`, `.hf` and `.held` already exist and clash.

## Editing a 1 MB file

- Use exact-match replaces or Python `str.find` and slices. Avoid greedy regexes (they hang).
- Check syntax after edits: extract the inline scripts and run `node --check` on each.
- Keep testing short. A syntax check and one quick smoke run is enough.

## Ship

```bash
git add -A && git commit -m "Short, plain message" && git push origin main
vercel deploy --prod --yes
```

- The folder is linked to Vercel through `.vercel/` (not in git). Run `vercel link` once if it is missing.
- After deploying, confirm the live page matches the local file:

```bash
curl -s "https://axway-amplify-fusion-final-github.vercel.app/?v=$RANDOM" | cmp - index.html && echo "live == local"
```
