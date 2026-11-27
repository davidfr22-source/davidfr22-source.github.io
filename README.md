# Hof's Apps — public privacy & support pages

Free GitHub Pages site holding the privacy policy and support page for every app.
Each app gets a folder:

```
appname/index.md     -> /appname/           (app page)
appname/privacy.md   -> /appname/privacy/   (Privacy Policy URL for App Store Connect)
appname/support.md   -> /appname/support/   (Support URL for App Store Connect)
```

To add an app, copy the three files from `_template/` into a new lowercase folder named
after the app and fill in the front matter. The privacy policy text is written automatically
from those settings (`_layouts/privacy.html`), so every app's policy is consistent.
The home page lists every app automatically.

Site-wide settings (support email, developer name) are in `_config.yml`.

Claude Code does this for you from inside an app's repo — see "App Store submission" in
the app-template's AGENTS.md.
