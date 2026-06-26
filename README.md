# Critical Minerals Dashboard

This is an editorial dashboard prototype built around Yen Nguyen's visual identity: warm ivory, deep ink blue, editorial serif typography, fine rules and restrained mineral accents. It includes interactive country-share donut charts, mineral-specific trend notes, an embedded Europe water-stress map of EU strategic critical-mineral mine-site entries, and a seven-tab ESG risks profile with environmental, social and governance hotspots for each mineral. Open `index.html` in a browser; keep `water-stress-map-claude.html` in the same folder because the dashboard embeds it.

## Publishing

1. Upload this folder to a static host such as Netlify, Cloudflare Pages, GitHub Pages, or your own website.
2. Use the public URL as the LinkedIn call-to-action.
3. In Substack, paste the public URL. Whether it appears as an interactive embed or a link preview depends on Substack's current embed support for the selected host.

LinkedIn feed posts do not run a custom interactive dashboard inside the post itself. The practical pattern is a carousel teaser plus a link to the hosted dashboard.

## Editorial update points

- Market pulse: the four cards near the top of `index.html`.
- Mineral profiles: the `minerals` array near the bottom of `index.html`.
- Water-stress project map: `water-stress-map-claude.html` is embedded in the dashboard. Keep it next to `index.html` when publishing or zipping the dashboard.
- Branding: colors are defined in the `:root` block.
- Byline/newsletter links: add them in the header or footer after the final publishing destination is chosen.

## Current sources

- IEA, *Global Critical Minerals Outlook 2025*, published 21 May 2025, CC BY 4.0.
- IEA, *Sustainable and Responsible Critical Mineral Supply Chains*, published December 2023.
- Business & Human Rights Resource Centre, *Transition Minerals Tracker: 2025 Global Analysis*.
- IRENA, *Geopolitics of the Energy Transition: Critical Materials*, published July 2023.
- OECD, *Handbook on Environmental Due Diligence in Mineral Supply Chains*, published September 2023.
- Global Witness, *Myanmar's Poisoned Mountains*, rare-earth mining investigation.
- GRI, *GRI 14: Mining Sector 2024*.
- TNFD, *Additional Sector Guidance: Metals and Mining*.
- Initiative for Responsible Mining Assurance, *IRMA Standard for Responsible Mining*.
- UNEP, PRI and ICMM, *Global Industry Standard on Tailings Management*.
- Global Investor Commission on Mining 2030, investor-led systemic-risk framework.
- USGS, *Mineral Commodity Summaries 2026*, published February 2026. The dashboard uses its revised 2024 and estimated 2025 mine-production tables.
- Watershed Investigations, *Water Security Atlas* Felt map layer: strategic critical-mineral project entries under the EU Critical Raw Materials Act, as transcribed in the user-provided workbook. The dashboard map isolates the 33 Europe-located entries with available water-stress scores; some projects are represented by several mapped deposits/sites, and several project/promoter names remain truncated where the source table view was truncated.
- European Commission, strategic projects under the EU Critical Raw Materials Act.
- NASA GRACE satellite water data, used in the Watershed / Guardian drying-trend analysis.
- The Guardian, June 2026 investigation on EU-backed strategic mineral mines and water stress.

ESG exposure levels are transparent editorial inferences from the cited sources, not third-party ESG ratings, mine-level assessments or investment recommendations. Each mineral also includes a site- and entity-level due-diligence checklist covering risks that may not be visible in a global mineral profile. Mineral risk bars are editorial comparison indices.
