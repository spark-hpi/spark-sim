# Put it on your own server

You need Node 18 or newer. From the repository:

```bash
npm run build
node deploy/serve-practice.mjs 8099 ./dist
```

If you got the simulator as a zip file, it's already built. Unzip it and run this in the folder:

```bash
node serve-practice.mjs
```

Then open http://localhost:8099.

If you use another server, it has to send these two headers:

```
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

The robots and the physics share memory, and browsers only allow that on pages with these headers. Without them nothing starts. That's also why you can't just open `index.html` with a double click.
