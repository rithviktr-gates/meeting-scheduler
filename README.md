# GATES Meeting Scheduler — static build

Self-contained prototype. Push these files to a repo and enable GitHub Pages
(Settings → Pages → Deploy from branch → root).

```
index.html      the whole app (HTML, CSS, JS inlined)
assets/         participant photos referenced by index.html
```

Notes:
- Open `index.html` directly or serve the folder; both work.
- A few headshots and the workshop hero images load from the internet
  (randomuser.me, loremflickr.com), so those need a connection. Everything
  else is local.
- Dropped workshop / site-map images are stored in the browser's local
  storage, so they stay per-visitor and are not part of the build.
