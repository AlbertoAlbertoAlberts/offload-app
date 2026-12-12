# Offload website

Three plain pages for the Offload iPhone app: home (`index.html`), the privacy policy (`privacy.html`) and help (`support.html`), with one stylesheet, the logo and self-hosted fonts. No build step, no scripts, nothing loaded from other servers.

This folder is copied as-is into a separate small public GitHub repository with GitHub Pages turned on. All links are relative, so it also works under a sub-path such as `name.github.io/offload/`.

When the privacy policy changes:
1. In `privacy.html`, update the date after "effective" (first published 12 December 2026).
2. Copy the folder to the public repository again.
