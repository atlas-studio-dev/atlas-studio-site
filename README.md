# Atlas Studio website (private source)

Source of https://atlas-studio-dev.github.io, the Atlas Studio developer website.

- `site/` holds the whole website: plain HTML and CSS, no build step, no trackers.
  - `site/index.html` is the studio home page (the developer website for Google Play Console).
  - `site/wallbound/` is the Wallbound game page.
  - `site/wallbound/privacy/` is the Wallbound privacy policy, linked from the Google Play listing. Keep this path; its `#delete-account` section is the account deletion page.
  - `site/cartrush/privacy/` is the Cart Rush privacy policy, for its Google Play listing. Keep this path; its `#delete-data` section explains how to delete game data.
  - `site/assets/` holds the stylesheet, logo, favicons and images.
- `.github/workflows/publish.yml` copies `site/` into the public repo `atlas-studio-dev/atlas-studio-dev.github.io` on every push to `main`. GitHub Pages serves that public repo. Don't edit the public repo by hand: the next publish overwrites it (its README.md is kept).

## One-time setup

The copy step pushes with a deploy key:

1. Make an SSH key pair with no passphrase.
2. In `atlas-studio-dev/atlas-studio-dev.github.io`: Settings > Deploy keys > Add deploy key, paste the public key, tick "Allow write access".
3. In this repo: Settings > Secrets and variables > Actions > New repository secret, name `PAGES_DEPLOY_KEY`, paste the private key.
4. Delete both key files from your computer.
