# Brands

Each folder here is one build of the app. This repository ships one, `rowspam` (the app at
https://rsplanner.xyz). White-label and client brands live in a separate private repository that
merges `main` from here; they never go in this repository. A build uses exactly one brand:

```bash
npm run build                      # the "default" in brands/index.json
BRAND=acme-clinic npm run build    # brands/acme-clinic/
BRAND=acme-clinic npm run dev
BRAND=acme-clinic npm run e2e      # the e2e tests run against any brand
```

`index.json` names the default brand (`rowspam` here). Other repositories change that one line and
add their brand folders, so merging `main` into them stays conflict-free. Never put
brand-specific text, colours or files anywhere else in the code; add a field to the brand schema
instead (`src/lib/brandSchema.ts`).

## A brand folder

```
brands/<id>/                 id: lowercase letters, digits and dashes
  brand.json                 required: name, colours, links, license
  pkReference.json           optional: the level-estimate reference list
  public/                    the icons, served at the site root
    favicon.svg              the source logo (square); the rest is generated from it
    favicon.ico
    apple-touch-icon-180x180.png
    pwa-64x64.png
    pwa-192x192.png
    pwa-512x512.png
    maskable-icon-512x512.png
```

### brand.json

| Field         | Required | What it does                                                                                                                                                                                                    |
| ------------- | -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `name`        | yes      | Header, lock screen, page title, install prompt, exports, emails, PDF reports.                                                                                                                                  |
| `shortName`   | yes      | Label under the home screen icon (12 characters at most).                                                                                                                                                       |
| `description` | yes      | Install prompt and search results.                                                                                                                                                                              |
| `storageId`   | yes      | Names the browser storage and the `format` tag inside backup, export and review files. Set once before the first release and **never change it**: existing data and files would stop opening. Unique per brand. |
| `fileSlug`    | yes      | Start of downloaded file names, e.g. `acme-backup-2026-12-10.json`.                                                                                                                                             |
| `themeColor`  | no       | `{ "light": "#ffffff", "dark": "#0a0a0a" }`: the browser and status bar around the app.                                                                                                                         |
| `colors`      | no       | `{ "light": { ... }, "dark": { ... } }`: overrides for the theme tokens listed in `BRAND_COLOR_TOKENS` (`primary`, `primary-foreground`, `ring`, `chart-1`...).                                                 |
| `links`       | no       | `[{ "label", "description", "url" }]`: listed under More and on the About screen (support page, website).                                                                                                       |
| `license`     | no       | `{ "text", "url"? }`: the License card on the About screen.                                                                                                                                                     |

Set both `light` and `dark` colours and check the result in both themes: a `primary` that reads
well on white usually needs a lighter shade on the dark background, and `primary-foreground` must
stay readable on top of it.

### Icons

Draw or export the client's logo as a square `public/favicon.svg`, then generate the rest:

```bash
BRAND=acme-clinic npx pwa-assets-generator
```

Check `maskable-icon-512x512.png`: Android crops it to a circle, so the logo needs room around it.

### pkReference.json (level estimate reference list)

Leave it out and the level estimate asks for the values directly (half-life, time to peak,
bioavailability). To give a client a pick list, fill in the values they supply, one entry per
compound and form, with their sources. Don't copy the `rowspam` list: it's the SteroidPlotter
sheet, third-party data used with credit in the app's own non-commercial build only.

```json
{
  "title": "Acme Clinic reference values",
  "author": "Acme Clinic",
  "entries": [
    {
      "id": "testosterone-cypionate",
      "compound": "Testosterone",
      "form": "Cypionate",
      "category": "Testosterone",
      "halfLifeDays": 8,
      "tmaxDays": 2,
      "cmax": null,
      "bioavailability": null,
      "model": null,
      "multiplier": null,
      "sources": ["https://example.org/source"],
      "notes": [],
      "flags": []
    }
  ]
}
```

`url` (http or https) and `importedAt` are optional. Unknown values are `null`, never guessed.
`flags` uses the values in `pkQualityFlagSchema` (`src/domain/reference/pkReference.ts`). The About
screen credits the list (title, author, url) when it has entries. `npm test` checks every
`brand.json` and `pkReference.json` here.

## Adding a brand

1. Copy `brands/rowspam/` to `brands/<id>/` (or set `"default": "<id>"` in `brands/index.json` to
   make it the default build).
2. Fill in `brand.json` with a new, unique `storageId`, replace `public/favicon.svg` and
   regenerate the icons.
3. Remove `pkReference.json`, or replace it with values you are allowed to ship: the `rowspam`
   list is a third-party snapshot used here with credit, not for other builds.
4. `BRAND=<id> npm run dev` and look at the lock screen, header, About, and a level estimate, in
   light and dark mode and at 390 px wide. `BRAND=<id> npm run e2e` runs the whole suite against it.
5. `BRAND=<id> npm run build` gives that brand's `dist/`.
