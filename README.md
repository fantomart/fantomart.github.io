# Developer site — source

Source of the **user-site** published at the domain root:

```
https://fantomart.github.io/
```

| File | Where it goes | Why it must be there |
|---|---|---|
| `index.html` | root of the `fantomart.github.io` repo | the "Website" field of the Play listing points here |
| `app-ads.txt` | root of the `fantomart.github.io` repo | crawlers read it **only** from the domain root |

## Why a second repo at all

GitHub Pages serves two kinds of site, and the kind is decided by the repo name:

- **user-site** — repo named exactly `fantomart.github.io` → served at
  `https://fantomart.github.io/` (the domain root);
- **project-site** — any other repo, e.g. `docs` → served at
  `https://fantomart.github.io/docs/`.

The privacy policy already lives in the project-site repo **`fantomart/docs`**
(see `../docs/README.md`). That repo cannot host `app-ads.txt`: it would land on
`/docs/app-ads.txt`, and the ad crawlers only ever look at the domain root. Hence
a separate user-site repo. The two coexist — publishing this one does not affect
the policy URL.

## Publishing

Same two-step shape as the policy: this folder is the source, the deployment is a
manual upload to the other repo.

1. create a **public** repo named exactly `fantomart.github.io`;
2. put `index.html` and `app-ads.txt` in its **root**;
3. Settings → Pages → source `main` / `/ (root)` (usually already set);
4. verify:

```bash
curl -s -o /dev/null -w "%{http_code}\n" https://fantomart.github.io/
curl -s https://fantomart.github.io/app-ads.txt
```

## Keep in step

- **`app-ads.txt` carries the AdMob publisher id** `pub-2296632079852054` — the
  same account as the App ID in `AndroidManifest.xml`. If the ad account ever
  changes, this file changes with it, or the inventory stops being verified.
  Adding a mediation network later means *adding* a line, not replacing one.
- The Play link on the page is
  `https://play.google.com/store/apps/details?id=com.fantomart.hidden_cats` —
  the same `kPlayStoreUrl` as in `lib/ui/app.dart`.
- The three privacy links point at `…/docs/privacy_hidden_cats.html#<lang>`,
  where the fragment matches `AppLanguage.name`, exactly like the in-app link.
- Copy is condensed from the store description in `RELEASE-PLAY.md` §6. If a
  player-visible rule or number changes there, it changes here too.
