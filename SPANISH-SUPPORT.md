# Spanish language support (fork addition)

Adds **Spanish** as a first-class language, mirroring how upstream implements French
and German (detection custom formats + a named `trash_score_set` + language quality
profiles). **Additive only** — no upstream files modified, so `git fetch upstream &&
git merge` stays clean.

Design is grounded in the Radarr/Sonarr `LanguageParser` source, the TRaSH French
pattern, and **validation against 1,102 real release titles** from live indexers.

> **Status: MVP+, DRAFT scores.** Structure and regexes are validated; the point
> values are sensible defaults — tune them against your own library.

## Design decisions (why it's built this way)

- **Detection lives in custom formats, `language: Any` on the profile.** Radarr's
  profile `language` field is *mutually exclusive* with language CFs (TRaSH), and
  Sonarr v4 has no language field — so both apps use the identical CF set.
- **Prefer, don't require.** The default profile has **no rejection CF** and
  `minFormatScore: 0`: Spanish releases rank on top; if none exist, a non-Spanish
  release still scores ≥ 0 and is grabbed. Pair with **Bazarr** (Castellano + Latino
  subtitle languages) so original-audio + Spanish subs is a clean fallback.
- **Audio-id OR title.** Each detection CF matches `LanguageSpecification` (id 3 / 34)
  **or** a title regex — because Radarr's parser misses `ESP`/`SPA`/`CAST`, and scene
  releases often ship undefined language metadata.
- **`MULTi` is never scored alone** — in real indexers it's overwhelmingly *French*
  (`MULTi.VFF`). Only `Language: Original + Spanish` (which *requires* a Spanish
  track) rewards multi-audio.

## What was added (`docs/json/{radarr,sonarr}/cf/` + `.../quality-profiles/`)

| CF | detection | score (`spanish` set) |
|---|---|---|
| `Castellano` | audio id **3** OR title `Castellano/CAST/Español/ESP/SPA(NISH)` (guards Latino) | 500 |
| `Latino` | audio id **34** OR title `Latino` | 450 |
| `Language: Original + Spanish` | Original **and** Spanish audio **and** `MULTi` title | 500 |
| `Spanish P2P Groups` | title `GrupoTS/DragsterPS/HDOlimpo/…` (DRAFT list) | 200 |
| `Language: Not Spanish` | NOT id 3 and NOT id 34 (for the *require* variant) | 0 (see below) |

| service | profile | trash_id |
|---|---|---|
| radarr | `[Spanish] HD Bluray + WEB` | `a3d41c8719be6364950c58559e502e6a` |
| sonarr | `[Spanish] WEB-1080p` | `f4d43cecb2d689b920c595242eedfb60` |

## Prefer vs require (the one knob)

The default is **prefer**. To **hard-require Spanish** (only ever grab Spanish audio):
give `Language: Not Spanish` a score of **-10000** (add a `spanish-strict` column, or
override in your config) — any non-Spanish release then sinks below `minFormatScore`
and is rejected. Only do this for content you know exists in Spanish, or Radarr/Sonarr
will search forever for titles that have no Spanish release.

## Consuming it (configarr)

```yaml
trash:
  source: local
  path: /path/to/this/fork
  quality_profiles:
    - trash_id: a3d41c8719be6364950c58559e502e6a
      # name: WEB-1080p Spanish Dual   # <- set to MERGE into your own profile
```

## Roadmap to full FR/DE parity

- Separate **Castellano / Latino / VOSE personas** (`spanish-castellano`,
  `spanish-latino`, `spanish-vose` score sets + a profile each), like French VF/VO/VOSTFR.
- **Anime** `[Spanish] Anime` profile: Crunchyroll/PuyaSubs source proxies **paired**
  with `LanguageSpecification 34` (CR alone is often JP-audio/ES-subs, not ES dub).
- **Source proxies**: Movistar+/ATRESplayer/RTVE/Vix (strong, standalone); NF/AMZN/
  DSNP/MAX (weak — must pair with a language check).
- **Release-group tiers** validated from your own indexer history (the P2P-group list
  above is a small verified starter).
- Docs + `quality-profile-groups/groups.json` "Spanish" block for upstreaming.

## Syncing upstream

```bash
git fetch upstream && git merge upstream/master   # additive files won't conflict
```
