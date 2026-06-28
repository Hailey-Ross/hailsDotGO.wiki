# IV Calculator

The IV Calculator at `/iv` finds every possible individual value (IV) spread for a Pokémon given its CP, HP, stardust upgrade cost, and optionally its appraisal rating. Guests can use the Manual tab freely; logged-in users also get a Screenshot tab (OCR scan) and a saved Pokémon box.

## Manual tab

1. Search for a Pokémon by name with the sprite picker. The picker is form-aware: regional variants (Alolan, Galarian, Hisuian, etc.) and other named forms appear as distinct entries so you can select the exact one you caught.
2. Enter the **CP** and **HP** shown on the Pokémon's summary screen.
3. Select the **Stardust Cost** shown on the Power Up button.
4. Set your **Trainer Level**. This caps the maximum level the Pokémon can be at (wild catches are capped at trainer level + 2). For logged-in users this is pre-filled from your profile.
5. Set the **Pokémon Status** if your Pokémon is not Normal: Shadow, Purified, or Lucky. The stardust cost shown in GO reflects the discounted rate; the calculator normalises it back to the standard bracket automatically (Lucky x0.5, Purified x10/9, Shadow x6).
6. Optionally pick the **Top Stat** shown in the appraisal screen (Attack / Defense / Stamina) and the **Appraisal Rating** (0--3 stars). Both narrow the candidate pool; leaving either on "Unknown / Skip" keeps all possibilities.
7. Hit **Find IVs**.

The results table lists every matching spread sorted by IV percentage (descending), then level (ascending). If only one spread matches the row is highlighted and labelled "Definitive". Each row shows ATK / DEF / STA / Level / IV% / CP / HP.

Logged-in users see a **Save to Box** button per row. Clicking it saves that specific spread (including the full candidate set) to your Pokémon box for later reference.

## Screenshot tab (logged in only)

Upload a JPEG or PNG screenshot of the Pokémon's stats screen. The backend runs several extraction passes before returning the same candidates table as the Manual tab.

Text is read by a neural OCR microservice (`ocr-service/`, RapidOCR), the same class of recognition the mobile app uses, called over HTTP at `OCR_SERVICE_URL` (see [Configuration](Configuration)). Tesseract is no longer used.

**CP extraction** uses two passes: first it scans the top 25% of the image for a number preceded by "CP"; if that fails or produces an implausible value it retries with a contrast-enhanced crop of the top 18%. If both text passes fail, a pixel arc-scan fallback traces the white horseshoe CP arc (with a camera-icon exclusion zone to avoid false positives on some Pokémon silhouettes).

**Name detection** uses three strategies in priority order: (1) the "This [name] was caught in..." footer text, which is the most reliable; (2) a "[name] MEGA ENERGY" line for Mega Pokémon; (3) a crop of the card zone as a last resort.

**Status detection** scans the full image text for the words "Lucky", "Shadow", and "Purified". If none are found, it infers status from the raw dust cost (halved dust = Lucky, x0.9 = Purified, x6 = Shadow) and normalises the value back to the standard bracket before running IV calculations.

**Appraisal stars** are detected by scanning a horizontal band of orange pixels and finding the gaps between filled regions to distinguish 1, 2, and 3 stars. A rainbow shimmer pattern on the dots is also detected and flags the Pokémon as a 100% IV hundo.

After extraction, an **editable card** appears above the results showing the extracted CP, HP, dust, stars, and name alongside status badges (100% IV, Lucky, Shadow, Purified, CP source, name source). You can correct any field and hit **Recalculate** without re-uploading the image.

For logged-in users the trainer level is loaded automatically from your profile. OCR accuracy depends on screenshot quality; the screenshot should be taken directly from the game (not a photo of the screen). If results are wrong, edit the extracted fields or switch to the Manual tab.

## My Box tab (logged in only)

A paginated list of every Pokémon you have saved (most recent first). Displays name, form, level, IV percentage, and CP. Each entry has a **Delete** button; deletion is immediate and permanent. The box header shows your current count against the 3000-entry limit.

### Box limit

Each account can store up to **3000** Pokémon. Attempting to save a 3001st returns HTTP 409 with `{"error": "box is full (3000 Pokémon limit)"}`. Delete old entries to free up space.

## Under the hood

The page is `ts/iv.ts`; the calculation logic lives entirely on the server in `internal/handlers/iv.go`.

**How candidates are found.** `enumerateIVs` walks all 4096 IV combinations (ATK 0--15, DEF 0--15, STA 0--15) and every half-level from the dust bracket's minimum to `min(dust_bracket_max, trainer_level + 2)`. For each combination it computes:

```
CP = max(10, floor((baseAtk + atkIV) * sqrt(baseDef + defIV) * sqrt(baseSta + staIV) * cpm^2 / 10))
HP = max(10, floor((baseSta + staIV) * cpm))
```

A combination is kept when both CP and HP match the input exactly AND the IV sum falls in the appraisal star range AND the top-stat constraint holds. Results are sorted by IV% descending then level ascending.

**Dust brackets.** Each bracket maps to a level range; a Pokémon's stardust upgrade cost tells you which range it falls in. 10 000 dust covers two adjacent ranges; the enumerator tests both. Levels go up in 0.5 steps from 1.0 to 51.0. Purified Pokémon have a dedicated 5 400 dust bracket covering levels 31--32. The maximum CP accepted is 50 000 (to accommodate Mega Pokémon).

**Base stats and CP multipliers.** Pulled from the PoGoAPI game data blob that is refreshed in the background (see [Data Sources](Data-Sources)). The same data powers the [DPS Calculator](DPS-Calculator) and the counter rankings on [Raids and Counters](Raids-and-Counters).

**Authentication.** The `POST /api/iv/calculate` endpoint accepts unauthenticated requests so the Manual tab works for guests. OCR (`POST /api/iv/ocr`) and box operations require a session cookie or Bearer token. See [API Reference](API-Reference) for the full endpoint list.
