# Fayette County Greenway → Food Forest Inventory

An inventory of the 36 **"Recorded"-status greenways** in the LFUCG greenway layer that match a PVA parcel, ranked by how easily each could be deeded to the Lexington-Fayette Urban County Government for future use as food forests.

**Browse the inventory:** open [`index.html`](index.html) (self-contained, no dependencies).

## The finding

Recorded greenways are held almost entirely by HOAs and developer shell LLCs, assessed at $0–$1,000, and many of their subdivision plats carry explicit dedication clauses:

| Tier | Meaning | Parcels | Acres |
|------|---------|---------|-------|
| 1 | Plat says lot **shall be dedicated to LFUCG on request** | 17 | 48.7 |
| 2 | Dedicated **when agreed** by developer/HOA and LFUCG | 6 | 28.9 |
| 3 | Detention lot **to be transferred/sold** to LFUCG | 2 | 9.5 |
| 4 | Intent/purchase language only | 2 | 7.2 |
| 5 | No plat mechanism found | 9 | 20.6 |

Ball Homes' standard "punch-list" dedication clause (the entity holding the lot *"shall dedicate the property to LFUCG upon request by LFUCG"*) appears on its Gess/Chilesburg, Blackford, and Sunny Slope plats. **Chilesburg Maintenance Association alone holds ~27 acres of plat-obligated greenway** across 8 parcels in the East Hickman watershed.

## Contents

- `index.html` — the ranked inventory, one card per parcel with owner, deed, plat reference, and the dedication clause quoted verbatim
- `data/greenway_inventory.csv` / `.json` — the full dataset (address, acreage, watershed, PVA parcel, plat cabinet/slide, owner, deed book/page, tier, dedication note, constraints)
- `data/recorded_worklist.json` — the 36 source greenway features with centroids
- `data/owners.txt` — qPublic owner sweep (`pva~owner~saleDate~deedBook~deedPage~prevOwner~pvaAcres`)
- `data/plat_findings_*.json` — per-plat dedication-language extraction
- `plats/` — all 33 recorded subdivision plats (PDF scans from the Fayette County Clerk)

## Method

1. **Greenway layer** — LFUCG greenways GeoJSON (562 features; 50 with STATUS `RECORDED`, 36 matching a PVA parcel).
2. **Ownership** — qPublic Fayette County PVA report per parcel (owner of record, sales history, land-use code; nearly all are code 700 "HOA, Ret. Basin, Open Space, Greenway").
3. **Plats** — each parcel's plat pulled from fayettedeeds.com by cabinet/slide; notes read for greenway/dedication language and classified into the tiers above.

## Caveats

- Dedication quotes were transcribed from scanned plats; several scans are degraded. **Verify against the PDF in `plats/` before acting on any single parcel.**
- Nearly all Tier 1–2 lots sit in floodplain and carry drainage/utility easements. Detention lots are engineered stormwater facilities where the Division of Engineering controls planting.
- Owner of record is the January 2026 PVA owner.
- All source material is public record (LFUCG GIS, Fayette PVA, Fayette County Clerk).

*Compiled July 2, 2026.*
