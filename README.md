# TOGETHER - live preview stable link

This tiny public repo exists only to give the TOGETHER preview a **stable link**:

- https://ajaybe-ops.github.io/together-live/ -> current live preview
- https://ajaybe-ops.github.io/together-live/u/kaim -> kaim's profile on the current preview

The preview runs on a laptop behind a Cloudflare quick tunnel, whose `*.trycloudflare.com` hostname rotates whenever the tunnel restarts. The tunnel watchdog (`C:\Users\Lenovo\together-tunnel\watchdog.ps1` / `Set-LiveLink.ps1`) updates `index.html` and `404.html` here whenever that happens, so this link never changes. `404.html` forwards deep paths (like `/u/kaim`) and preserves the path, query and hash.

No application code or data lives here.