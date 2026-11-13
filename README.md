# Chunlin Shao's academic homepage

A static academic homepage for GitHub Pages. No installation or build step is needed.

## Files

- `index.html`: the homepage, including its styles.
- `portrait.jpg`: the original photograph displayed in the header.
- `cv.pdf`: the curriculum vitae linked from the navigation bar.
- `404.html`: the not-found page.
- `.nojekyll`: serves the files directly on GitHub Pages.
- `编辑说明.txt`: instructions in Chinese for manually editing the website.

## Publishing

Use a public repository named `<your-github-username>.github.io`. Upload these files to the repository root. In **Settings → Pages**, select **Deploy from a branch**, branch **main**, folder **/(root)**, and save.

GitHub's official instructions: https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site

## Updating

Edit `index.html` to update the text. Replace `cv.pdf` with a new version using the same filename to update the CV download. Replace `portrait.jpg` to change the photograph; its display framing is controlled by the `.portrait` styles in `index.html`. Update the month and year in the footer after an edit. See `编辑说明.txt` for detailed instructions.

The homepage uses local system fonts and contains no analytics, cookies, external scripts, or build dependencies.
