# Bluewatch SOC Analyst Academy

Learn security operations in English and Roman Urdu with 40 lessons, 10 simulated investigations, quizzes and downloadable reports.

## Run locally

Extract the archive and open index.html in a browser. For a local server, run `python -m http.server 8000` in this folder and visit http://localhost:8000. No build step or API key is required.

## Publish with GitHub Pages

1. Create an empty GitHub repository. Choose public visibility only if you want to share the source.
2. Upload the extracted files together. Keep index.html at the repository root alongside the scripts, stylesheet and image.
3. Commit the files to the main branch.
4. Under Settings → Pages, choose Deploy from a branch. Select main and / (root), then save.
5. Open the published link from the Pages settings after deployment.

[GitHub Pages publishing guide](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Project files

- index.html and style.css define the page structure and responsive layout.
- app.js handles navigation, quizzes, progress, notes and report downloads.
- data.js and labs.js contain English lessons and simulated cases.
- urdu.js pairs Roman Urdu translations with the English content by index. Keep their order aligned.
- watch.webp is the dashboard illustration.

## Privacy

Progress and notes use browser local storage. The hosted copy starts with fresh progress on a new domain. The archive contains no personal notes or learner progress. Use fictional data in reports.
