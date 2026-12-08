# Maintainers

Icons are synced from the private Health & Beauty Icons generator repo:

```bash
node scripts/build-classic-free-pack.mjs
node scripts/sync-health-beauty-icons-public-repo.mjs
```

After updating `icons/`:

```bash
node scripts/generate-readme-previews.mjs
npm run build:react   # optional: React components (not published to npm)
node scripts/build-release-zip.mjs   # optional smoke test
```

Tag `v*` and push to publish a new Release zip via GitHub Actions.
