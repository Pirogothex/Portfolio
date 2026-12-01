# Edwin Ayala — Portfolio website

A static, responsive portfolio. No subscription, build tool, external font, JavaScript framework, or account is required to preview the files. All site links are relative, so the site also works in a GitHub Pages project subdirectory.

## Preview locally
1. Extract the entire ZIP. Keep `index.html`, `styles.css`, `site.js`, `assets/`, and `projects/` together.
2. Open `index.html` in your browser. Project pages, image zoom, local Ajaia videos and résumé download work directly from the extracted folder.
3. For an optional local server, open a terminal in the folder and run `python -m http.server 8000`, then visit `http://localhost:8000`.

## Before publishing (important)
This is a review build, not a published site. A public GitHub repository exposes all uploaded files, even ones not linked on the website.
- Confirm Ajaia permits public portfolio use of the hiring assessment and its AI-assisted assets. The site identifies it as assessment work, not client work; its original claims and videos are preserved, not independently verified. The “ten times” headline is framed as rhetorical, not a measured result. Remove the project and its assets if approval is unavailable.
- Confirm your creator portfolio permission includes the private YouTube analytics screenshots, and that the two OFTV quality-control/video sample links can be shared. The historical metrics are channel-wide, not proven incremental attribution. External links are supplied by you and need a signed-out access check.
- Confirm permission for the historical trade show footage/stills and employee comics. The website uses selected archival examples for professional capabilities, not purchase links or product promotions.
- The original internal-only Charm SOP is deliberately not included in any form. The public case study describes general competencies, not proprietary operating details. Obtain permission before adding any excerpts.
- The public résumé copy removes your phone number. The email is taken from the supplied résumé. Confirm that you want it public or replace it in the HTML and résumé. No LinkedIn URL was supplied, so no placeholder is shown.
- The portrait is your approved AI-enhanced image. The OFTV evidence is cropped from the original photo, not a generated reconstruction.
- The Ajaia hiring walkthrough, private Discord screenshots, unboxing footage, personal videos and experimental product video are not included. The separate original Instagram caption document wasn't supplied, so the page describes the final visual set instead of inventing its caption.

## Publish with GitHub Pages
1. Sign in at https://github.com/ and create a public repository named `portfolio` (or `<your-username>.github.io` for a root site). Public GitHub Pages is generally free for personal portfolios; review the applicable GitHub terms.
2. On the repository page, choose **Add file → Upload files**. Upload the CONTENTS of the extracted `edwin-portfolio` folder, including `assets` and `projects`, rather than putting the entire folder one level deeper. Make sure `index.html` is at the root. Commit the files.
3. Open **Settings → Pages**. Under Build and deployment, select **Deploy from a branch**, choose `main` and `/ (root)`, then Save.
4. GitHub will display the deployed URL when it is available. Open it in an incognito/private window and test the home page, every case study, videos and résumé.

You can edit the HTML directly with VS Code or Notepad. Styles and colors live in `styles.css`. To remove a project, remove its card from `index.html`, its HTML page from `projects/`, and any assets used only by that project. For a public release, ensure removed files are never committed to the public repository in the first place.
