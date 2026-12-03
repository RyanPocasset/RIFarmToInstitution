# RI Farm-to-Institution Navigator

A one-page tool for Rhode Island farmers, ranchers and growers who want to sell to schools, colleges, hospitals, state facilities and food banks. It shows who buys in each county, what each kind of buyer requires, how product gets to them, and whether a deal pays.

**Live site:** https://ryanpocasset.github.io/RIFarmToInstitution/

![Link preview card](og.png)

## What's in it

| Section | What it does |
|---|---|
| **Counties** | Map of the five counties, shaded by farm sales, number of farms, vegetable sales, livestock and seafood sales, K-12 students or land in farms. Pick a county (or Statewide) for its farm economy, school districts, colleges, hospitals, food banks, hubs, processors and help offices. |
| **Who buys** | How K-12 schools, colleges, hospitals, state facilities and food banks actually buy, what they require, and what to watch for. |
| **Get ready** | Pick what you sell and who you want to sell to; get a checklist. Ticks are saved in your browser. |
| **Will it pay?** | Case-price calculator: buyer's price, growing cost, packaging, delivery and the hub or distributor's cut, with a break-even price. Presets for common products. |
| **Rules** | Purchase thresholds, geographic preference, the RI-grown and in-state milk statutes, master price agreements, meat inspection. |
| **Money and dates** | Grants and deadlines. Date-driven items (for example the LASA deadline) switch to "closed" on their own. |
| **Sources** | 87 numbered sources. Every superscript number on the page links to one. |

Each county has a direct link: `#bristol`, `#kent`, `#newport`, `#providence`, `#washington`, `#statewide`.

## Data and how current it is

- **Farm numbers:** USDA NASS 2022 Census of Agriculture, state and county profiles. The next census is 2027; county results usually land about two years later.
- **K-12 enrollment:** RI KIDS COUNT 2026 Factbook, public school enrollment by district as of Oct 1, 2025.
- **Programs, contacts, contracts, prices and deadlines:** gathered December 2026 from the sources listed on the page. These go stale fastest.
- **Map:** US Census county boundaries (via `plotly/datasets` `geojson-counties-fips.json`), pre-projected to SVG. Block Island is moved into an inset. Hub and processor pins are approximate.

## Updating it

Everything is in `index.html`: no build step, no framework, no dependencies beyond Google Fonts. The data sits in constants at the top of the script block:

| Constant | Holds |
|---|---|
| `S` | Sources, as `[title, url]`. Superscript numbers are 1-based positions in this list. |
| `CO` | County farm figures (Census of Agriculture) |
| `DIST` | School districts and enrollment by county |
| `INST` | Colleges, hospitals, food banks, hubs and processors by county |
| `HELP` | Conservation district and NRCS offices |
| `STATEWIDE` | Statewide contacts |
| `PINS` | Map pin labels |
| `METRICS` | Map shading options |
| `PROD`, `BUY`, `COMBO` | Checklists by product, by buyer, and notes for product-buyer pairs |
| `PRE` | Calculator presets |
| `RULES` | Purchasing rules table |
| `MONEY` | Grants and dates |
| `MAP` | Pre-projected county paths, label positions and pin coordinates |

**Keep source numbers stable.** Add new sources to the end of `S`. Don't insert or delete in the middle: every citation after that point would shift and point to the wrong source. To retire a source, replace its entry in place.

Citations are arrays of source numbers at the end of an item, e.g. `["Some fact", [24, 25]]`.

## Privacy

Checklist ticks and calculator inputs are saved in the visitor's own browser (`localStorage` key `rifin`). Nothing is sent anywhere. No analytics, no cookies.

## Hosting

GitHub Pages, deployed from the `main` branch, root folder. `.nojekyll` tells Pages to serve the files as-is. `og.png` is the link-preview image and `favicon.svg` the tab icon.

## Caveats

Programs, contacts and contracts change. Confirm with the buyer or agency before you bid. Not legal advice.
