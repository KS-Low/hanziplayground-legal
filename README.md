# Hanzi Playground — Legal

Public legal documents for the **Hanzi Playground (汉字乐园)** Android app
(package `com.kseducation.hanziplayground`).

This repository exists only to host static HTML pages via **GitHub Pages**.
The Privacy Policy URL submitted to the Google Play / Apple App Store
listing comes from here.

## Live URLs

Once GitHub Pages is enabled on `main` / root:

- Landing (auto-redirects by browser language): `https://<owner>.github.io/<repo>/`
- Chinese 中文: `https://<owner>.github.io/<repo>/privacy-zh.html`
- English: `https://<owner>.github.io/<repo>/privacy-en.html`

## Enabling GitHub Pages

In the repo settings:
1. **Settings → Pages**
2. **Source**: Deploy from a branch → **`main`** / **`/ (root)`**
3. Save. The site is live within ~60 seconds at the URL above.

## In-app rendering

The matching app shows the same policy text inside Parent Center.
Source-of-truth is whichever language file here is updated first; the
in-app copy should be re-synced when the static pages change.

## Updating the policy

Edit the relevant HTML file, bump the "Last updated" date at the top,
commit, push. GitHub Pages will redeploy automatically.
