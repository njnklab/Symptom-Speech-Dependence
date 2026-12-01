# Auditing and Attenuating Symptom-Speech Dependence in Depression Prediction

> **Project website:** [https://njnklab.github.io/Symptom-Speech-Dependence/](https://njnklab.github.io/Symptom-Speech-Dependence/)

Companion website for the preprint by Xiao Xu and Xizhe Zhang. The study audits whether speech-based depression models depend on explicit symptom language and introduces CueFilter to attenuate that dependence while preserving prediction accuracy.

## Website

- `src/pages/index.astro`: paper content, results explorer, and page interactions
- `src/layouts/Base.astro`: document metadata and shared layout
- `src/styles/global.css`: responsive visual system and motion preferences
- `public/figs/`: figures extracted from the current manuscript
- `public/pdfs/symptom-speech-dependence.pdf`: current manuscript

## Local development

```bash
npm ci
npm run dev
```

Create the production site with `npm run build`. The generated `dist/` directory is deployed to GitHub Pages by `.github/workflows/deploy.yml` when `main` is updated.

## Citation

```bibtex
@misc{xu2026symptomspeech,
  title = {Auditing and Attenuating Symptom-Speech Dependence in Depression Prediction},
  author = {Xu, Xiao and Zhang, Xizhe},
  year = {2026},
  note = {Preprint submitted to IEEE Transactions on Affective Computing}
}
```
