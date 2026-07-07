# natalie-freels.github.io

Interactive About Me / CV for Natalie Freels, PA-C. Single self-contained `index.html` — no build step, no dependencies beyond Google Fonts.

## Deploy to GitHub Pages

1. Create a repo named exactly `natalie-freels.github.io` on GitHub.
2. From this folder:
   ```sh
   git init
   git add .
   git commit -m "Interactive about-me page"
   git branch -M main
   git remote add origin https://github.com/natalie-freels/natalie-freels.github.io.git
   git push -u origin main
   ```
3. The site goes live at https://natalie-freels.github.io within a couple of minutes (Settings → Pages should show "Deploy from branch: main").

## Editing

Everything lives in `index.html`: colors are CSS variables at the top of the `<style>` block (`--sage`, `--coral`, etc.), and each section's copy is plain HTML. The verb switcher panels are the `div.verb-panel` blocks.
