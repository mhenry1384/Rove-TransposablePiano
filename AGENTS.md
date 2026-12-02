# Rove TransposablePiano

Read and follow the shared rules in [../../dotfiles/AGENTS.md](../../dotfiles/AGENTS.md) first (git, builds, version numbers, Android and web-app conventions). This file only has what is specific to this project.

A static PWA hosted on GitHub Pages from `main`.

- `APP_VERSION` in `version.js` drives the service worker cache name (`piano-v<N>`) and the
  "vN" in the page header.
- The service worker's file list is `ASSETS` in `sw.js`.
