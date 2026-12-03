# Lanie Wody — support & marketing site

Static site for GitHub Pages. Used for the store listing fields:

| Store | Field | URL |
|---|---|---|
| App Store Connect | Support URL | <https://multivision75.github.io/laniewody-support/> |
| App Store Connect | Marketing URL | <https://multivision75.github.io/laniewody-support/> |
| App Store Connect | Privacy Policy URL | <https://multivision75.github.io/laniewody-support/privacy.html> |
| Google Play Console | Privacy policy (App content) | <https://multivision75.github.io/laniewody-support/privacy.html> |
| Google Play Console | Website (Store settings) | <https://multivision75.github.io/laniewody-support/> |

The URLs assume a `laniewody-support` repository with GitHub Pages enabled (branch
`main`, root folder); `docs/site/` here is the source of truth, the support repo only its mirror.

## Contents

- `index.html` — app description, screenshots, features, rules, support contact, FAQ
- `privacy.html` — privacy policy, English and Polish
- `assets/` — app icon (512 px, from the built `appiconItunesArtwork.png`) and screenshots
  (iPhone 17 Pro simulator, levels 3, 12 and 24, scaled to 1200 px high)
- `.nojekyll` — tells GitHub Pages to serve the files as-is

`privacy.html` and `docs/privacy-policy.md` are two copies of the same policy, so a change of
wording has to be made in both. Update the policy when the app starts contacting an online
service, storing new data or asking for a new permission. The answers given in App Store Connect
(App Privacy: "Data Not Collected") and in Google Play (Data safety: no data collected or shared)
must stay consistent with it.

Plain HTML with inline CSS, no build step. Every link and image path is relative, so the site
works from any directory, at any URL prefix, and over `file://`.

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# http://localhost:8000/
```

## Publish

```bash
LanieWody/scripts/support-site.sh      # show the changes, ask, commit + push
LanieWody/scripts/support-site.sh -n   # full diff only, publish nothing
```

The script clones the support repo into a temporary folder, copies `docs/site/` over it with
`--delete`, commits, pushes through `gh` (`gh auth login`) and waits for the GitHub Pages build.
Don't edit the support repo directly — the next publish overwrites it.
