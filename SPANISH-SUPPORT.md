# Spanish language support (fork addition)

This fork adds **Spanish** as a first-class language, mirroring how the upstream
guide implements French and German (detection custom formats + a named
`trash_score_set` + language quality profiles). Everything here is **additive** —
no upstream files were modified — so `git fetch upstream && git merge` stays clean.

> **Status: MVP / DRAFT.** The structure is correct and consumable today, but the
> score values and any title-regex should be validated against real Spanish release
> names before you rely on them. See "Extending" below.

## What was added

Custom formats (`docs/json/{radarr,sonarr}/cf/`):

| name | detection | score (`spanish` set) |
|---|---|---|
| `Castellano` | `LanguageSpecification` value **3** (Spanish) | 500 |
| `Latino` | `LanguageSpecification` value **34** (Spanish (Latino)) | 500 |
| `Language: Original + Spanish` | Original **and** Spanish audio **and** `MULTi` in title | 500 |

Quality profiles (`docs/json/{radarr,sonarr}/quality-profiles/`), built on the base
`HD Bluray + WEB` / `WEB-1080p` quality logic with `trash_score_set: spanish` and
`language: Spanish`:

| service | profile name | trash_id |
|---|---|---|
| radarr | `[Spanish] HD Bluray + WEB` | `a3d41c8719be6364950c58559e502e6a` |
| sonarr | `[Spanish] WEB-1080p` | `f4d43cecb2d689b920c595242eedfb60` |

CF `trash_id`s are the md5 of a stable slug (`spanish-castellano`, `spanish-latino`,
`language-original-plus-spanish`) — regeneratable and collision-safe.

## How it scores

The profile uses the `spanish` score set: the three Spanish CFs score +500, and
every base custom format it references (HD/WEB tiers, Repack, unwanted) falls back
to its `default` score automatically. So a release scores its normal TRaSH quality
value **plus 500 if it carries a Spanish audio track** — Spanish-preferred, graceful
fallback when no Spanish release exists.

## Consuming it (configarr)

Point `trash.path` at this fork and import by trash_id — either standalone or
**merged into a profile you already define** (your own scores win):

```yaml
radarr:
  instances:
    movies:
      trash:
        source: local
        path: /path/to/this/fork
        quality_profiles:
          - trash_id: a3d41c8719be6364950c58559e502e6a
            # name: WEB-1080p Spanish Dual   # <- set to merge into your profile
```

## Extending (roadmap to full FR/DE parity)

- **Separate Castellano vs Latino** profiles + `spanish-castellano` / `spanish-latino`
  score sets (upstream French splits VF/VO/VOSTFR this way).
- **VOSE** (subtitled) CF + `spanish-vose` score set + profile.
- **Anime**: a `[Spanish] Anime` profile + `spanish-anime-*` score set; add a
  `spanish-anime-*` entry to the existing `cr.json` (Crunchyroll carries LatAm
  Spanish) paired with `LanguageSpecification value:34` so source alone isn't enough.
- **Spanish release-group tiers** (`spanish-{web,hd-bluray}-tier-*`), like the French set.
- **Title tokens** (`Castellano`, `CAST`, `ESP`, `VOSE`, `Latino`) via
  `ReleaseTitleSpecification`, validated on regex101 (ambiguous — needs a real corpus).
- **Docs + `quality-profile-groups/groups.json`** "Spanish" block for upstreaming.

## Syncing upstream

```bash
git fetch upstream && git merge upstream/master   # additive files won't conflict
```
