# AuthorMark catalog

The published book catalog for the AuthorMark apps (iOS and Android). The apps download it so the catalog can
be updated without a new app release.

**This repo is generated. Don't edit it by hand.** The master catalog lives in the AuthorMark iOS repo
(`AuthorMark/Catalog`) and is edited with the curator tool. The curator's publish step validates it, writes
`manifest.json`, signs it as `manifest.sig`, and copies the files here. Each publish is one commit.

Published at https://tomeggs1.github.io/authormark-catalog/

## Layout

```
index.html               placeholder page for anyone who visits the site's root address
manifest.json            the manifest: catalog version, and a hash for each author file
manifest.sig             signature over the exact bytes of manifest.json
authors/<author-id>.json one file per author
covers/<file>.jpg        cover images
```

## Rules

- Publishing only adds files. It never deletes, because older installed apps may still point at old covers.
- A published cover file is never changed. A replacement image gets a new, versioned name.
- `manifest.json` must be served exactly as committed. Nothing may minify or re-encode it.

The format and the reasons are in the iOS repo: `docs/catalog-format.md` ("Remote delivery") and
`docs/catalog-delivery-plan.md`.

Nothing has been published here yet.
