# Tavix Studios app store template

Static website. No build step, no server.

## Add an app
The store is empty until you add an app. Only apps listed in `apps.js` appear.
1. Upload the icon and screenshots to `assets/apps/myapp/`.
2. Open `apps.js`, paste the example block from the top comment between the `[ ]`, and fill it in.
3. `link` is the download link (APK in GitHub Releases, Play Store link, any URL).
4. `screenshots` list shows inside the app card when a visitor taps it. Tap a screenshot to enlarge.
5. Commit. The site updates in about a minute. Delete the block to remove the app.

## Change the top poster
Replace `assets/hero.jpg` with your own image (keep the name).

## Host free with GitHub Pages
1. Create a public repo and upload all files in this folder.
2. Settings > Pages > Source: Deploy from a branch > `main` / `(root)` > Save.
3. Your site: `https://YOUR-USERNAME.github.io/REPO-NAME/`

## Use as a template for other sites
Repo Settings > check "Template repository". Then anyone, including you, can press "Use this template".

## APK files
GitHub repo upload limit is 25 MB per file in the browser. Put APKs in Releases (up to 2 GB each) and paste the release asset link into `apps.js`.
