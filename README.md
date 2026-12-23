# Lakmini Wickremeratne — academic website

A static academic website for GitHub Pages. It uses plain HTML, CSS and JavaScript. No installation, build process, framework or package manager is required.

## Add the approved portrait first

The image could not be transferred into this ZIP because downloads were blocked in the preparation environment. The actual approved portrait is supplied separately in chat.

1. Download **Academic Portrait in Navy and Ivory.png**.
2. Put it in the same folder as `index.html`, using that exact filename, including capitalization and spaces.
3. Open `index.html` in a browser to check the page and portrait.

Do not upload the original CV: it contains personal contact details that were deliberately excluded from this website.

## Repository files

| Path | Purpose |
| --- | --- |
| `index.html` | Biography, research, education, experience and contact details |
| `assets/css/style.css` | Responsive layout, colours and typography |
| `assets/js/main.js` | Mobile navigation, current-section highlighting and footer year |
| `Academic Portrait in Navy and Ivory.png` | Approved portrait; add the separately supplied file |
| `.nojekyll` | Publishes the static files without Jekyll processing |
| `.gitignore` | Excludes local editor files and private configuration |
| `.gitattributes` | Normalizes text line endings |
| `README.md` | These setup and editing instructions |

## Publish on GitHub Pages

1. Create a public repository in the GitHub account that will own this website. For a personal homepage, name it `USERNAME.github.io`, replacing `USERNAME` with that account's actual GitHub username. This package does not assume Lakmini's username.
2. Upload the contents of this folder, including the `assets` folder and the separately supplied portrait. Keep `index.html` at the repository root; do not place everything inside another nested folder.
3. Commit the files to the `main` branch.
4. Open the repository's **Settings > Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**, select **main** and **/(root)**, then save.
6. Once deployment succeeds, use the website address shown on the Pages settings screen. A personal homepage normally uses `https://USERNAME.github.io/`.

For a project website, you can use another repository name. The relative asset links also work at `https://USERNAME.github.io/REPOSITORY/`.

Official instructions:
- https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site
- https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Edit the website

- Update biography, paper titles, coauthors, education and contact details in `index.html`.
- Update typography, colours, spacing and responsive layouts in `assets/css/style.css`.
- Update navigation behaviour in `assets/js/main.js`.
- To replace the photo, replace the PNG while keeping its filename, or change both image references in `index.html`.
- To add a public academic CV later, upload a version with private details removed and add a link in `index.html`.

All content is based on the supplied CV. Paper abstracts, results, publication status and teaching appointments have not been invented. Confirm academic details before publication.

## Verification

HTML section links, local stylesheet/script references and JavaScript syntax were checked. Browser rendering could not be verified in the preparation environment. The portrait must be added separately before publishing.
