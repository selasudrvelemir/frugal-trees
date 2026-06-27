# Is the fetus fit for labor? — FFTree STAN triage trainer

An interactive training tool to practice the **physiology-oriented fast-and-frugal tree (FFTree)**
for triaging women suitable for **STAN (fetal ECG ST analysis)** monitoring, based on:

> Pereira S, Bakker P, Zaima A, et al. *Is the fetus fit for labor? Introducing fast-and-frugal
> trees (FFTrees) to simplify triage of women for STAN monitoring: An interobserver agreement
> comparison with traditional classification.* Acta Obstet Gynecol Scand. 2024;103:68–76.
> doi:10.1111/aogs.14680 (open access, CC BY-NC).

## What it does

- **Walk the tree** — step through the four binary questions (ST indications → stable baseline →
  ≥50% time at baseline → normal variability) and reach a colour-coded outcome.
- **Train on cases** — six clinical cases covering every outcome, with per-step feedback,
  a final verdict, and a progress scoreboard.
- **Reference** — the logic node by node, the heuristic rationale, the study's key result,
  a disclaimer, and the citation.

Keyboard shortcuts: **Y** = Yes, **N** = No.

## Stack

A single self-contained `index.html` (vanilla HTML/CSS/JS, fonts from Google Fonts).
**No build step, no dependencies.**

## Run locally

Just open `index.html` in a browser, or serve the folder:

```bash
# Python
python3 -m http.server 5173
# then open http://localhost:5173

# or Node
npx serve .
```

## Publish on GitHub

```bash
git init
git add .
git commit -m "Initial commit: FFTree STAN triage trainer"
git branch -M main
git remote add origin https://github.com/<your-username>/stan-fftree-trainer.git
git push -u origin main
```

## Deploy on Vercel

### Option A — Import from GitHub (recommended)
1. Go to <https://vercel.com/new>.
2. **Import** the GitHub repository you just pushed.
3. Framework Preset: **Other**. Build Command: *(leave empty)*. Output Directory: *(leave empty / `.`)*.
4. Click **Deploy**. Every push to `main` will redeploy automatically.

### Option B — Vercel CLI
```bash
npm i -g vercel
vercel        # preview deployment
vercel --prod # production deployment
```

## Disclaimer

Educational tool reproducing the **initial triage** proposed in the article. It is for training and
practice only: it does **not** replace clinical judgment, full assessment of the maternal–fetal
context, or local protocols. The tree covers only the first 40–60 minutes of recording.

## License

Application code: add your preferred license (e.g. MIT) here.
The underlying clinical content is derived from the cited open-access article (CC BY-NC) — keep the
attribution above.
