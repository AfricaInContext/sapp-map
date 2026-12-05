# Southern Africa power grid map

An interactive map of high-voltage power lines (100 kV and above), substations and power stations across the Southern African Power Pool region: Angola, Botswana, DR Congo (south and the Inga corridor), Eswatini, Lesotho, Malawi, Mozambique, Namibia, South Africa, Tanzania, Zambia and Zimbabwe.

It is a static website: no server, database or build step is needed.

## Files

| File | What it is |
|---|---|
| `index.html` | The map page: layout, styling and all the code |
| `data/grid-data.js` | The map data (borders, lines, substations, stations, ownership records). Generated; about 4 MB |
| `data/ownership_records.csv` | A readable copy of the ownership, funding and status records shown in the station panels, for review and backup |
| `DATA_SOURCES.md` | Data sources, licences and the attribution you must keep |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Publish it with GitHub Pages

1. Sign in at github.com and click **New repository**. Choose a name, for example `sapp-grid-map`.
2. Choose **Public**. GitHub Pages on a free account only works for public repositories, and everything in the repository, including the ownership data, will then be visible to anyone.
3. On the new repository page, click **uploading an existing file**, drag in every file and the `data` folder from this folder, and click **Commit changes**.
4. Open **Settings**, then **Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose the `main` branch and the `/ (root)` folder, and click **Save**.
5. After a minute or two, the page shows your address: `https://YOUR-USERNAME.github.io/sapp-grid-map/`.

To use your own domain, add it under **Settings**, then **Pages**, then **Custom domain**, and follow GitHub's DNS instructions.

## Updating the data

The map reads everything from `data/grid-data.js`. To change it, replace that file in the repository (open the file on GitHub, choose **Upload files** or the pencil icon, commit) and the site updates within a minute or two. The file is generated, so it isn't meant to be edited by hand. `data/ownership_records.csv` is a copy of the ownership records only; editing it does not change the map.

## Things to know

- The map loads its fonts from Google Fonts. If a visitor is offline, the page still works with a standard font.
- Keep the attribution in the page note and in `DATA_SOURCES.md`. OpenStreetMap data must be credited as "© OpenStreetMap contributors".
- Status, ownership and funding details come from research spreadsheets and are marked in the source sheets as AI-assisted research. Check them against company or regulator sources before relying on them.
