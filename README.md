# SmartRes project website

Research project page for **Dynamic Resolution Routing for Efficient Egocentric Grounding**, NeurIPS 2026.

- Website: https://huixinsun.github.io/SmartRes-Website/
- Code: https://github.com/HuixinSun/SmartRes
- Paper: https://arxiv.org/abs/2608.01638

## Edit and preview

The complete static website is in `dist/`. Edit `index.html`, `styles.css`, and `app.js`; figure and font assets are in `dist/assets/`.

```sh
python3 -m http.server 4173 --directory dist
```

## Publish

Pushing to `main` deploys `dist/` to GitHub Pages through `.github/workflows/pages.yml`. The source repository is private; the research website is public.
