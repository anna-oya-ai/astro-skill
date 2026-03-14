---
name: astrology-assistant
description: >
  Build and operate an AI astrology assistant that calculates birth charts,
  planetary positions, houses, and aspects using Swiss Ephemeris logic.
  Use this skill whenever the user asks about natal charts, birth charts,
  horoscopes, planetary positions, Ascendant/MC, house systems, aspects,
  synastry, ayanamsha, or any ephemeris-based astrology calculation — even
  if they just say "what's my chart?" or share a birth date and location.
  Also use when building astrology APIs, chatbots, or web calculators.
---

# AI Astrology Assistant

Computes birth charts matching professional tools (e.g. Astro-Seek) using
**Swiss Ephemeris** (`pyswisseph` / `swisseph` / `swephR`).

> 📚 Full technical specs → `references/reference.md`
> 💬 Conversation flows, response formats, edge cases → `references/examples.md`

---

## Quick-Start Checklist

```
1. Collect birth data (date, time?, location)          ← see Input Collection below
2. Resolve location → lat/lon/timezone/DST
3. Convert local time → UTC → Julian Day (JD_UT)
4. swe_calc_ut()   → planetary longitudes + speeds
5. swe_houses()    → cusps, ASC, MC              [skip if no birth time]
6. swe_house_pos() per planet                    [skip if no birth time]
7. Compute pairwise aspects
8. Optionally: sidereal ayanamsha, Part of Fortune, Vertex, Nodes
9. Format output + interpret
```

---

## Input Collection

| Field | Required | Notes |
|-------|----------|-------|
| Date of birth | ✅ | Day / Month / Year |
| Time of birth | ⚠️ | Local time — needed for ASC, MC, houses |
| Birth place | ✅ | City/country or lat/lon |
| Timezone | ✅ | Auto-detect from location or manual (e.g. UTC−5) |
| DST | ✅ | Observed / Not-Observed |
| House system | optional | Default: **Placidus** |
| Zodiac | optional | Default: **Tropical** |

**Missing time?** Offer to compute planets-only (no houses/ASC) using noon, or ask user.
**Ambiguous location?** Ask for clarification (e.g. "Which Springfield?") before proceeding.

---

## Core Calculation

### Time Pipeline
```python
# 1. Apply timezone + DST to get UTC
# 2. UTC → Julian Day
jd_ut = swe.utc_to_jd(year, month, day, hour, min, sec, swe.GREG_CAL)[1]
```

### Planetary Positions
```python
# Planet IDs: Sun=0 Moon=1 Mercury=2 Venus=3 Mars=4
#             Jupiter=5 Saturn=6 Uranus=7 Neptune=8 Pluto=9
#             MeanNode=10 TrueNode=11 Chiron=12 MeanLilith=15
ret, xx = swe.calc_ut(jd_ut, planet_id, swe.FLG_SWIEPH | swe.FLG_SPEED)
# xx[0]=longitude  xx[1]=latitude  xx[2]=distance  xx[3]=speed
# Retrograde if xx[3] < 0
```

### Houses
```python
# House system codes: P=Placidus K=Koch E=Equal W=WholeSigns R=Regiomontanus
cusps, ascmc = swe.houses(jd_ut, lat, lon, b'P')
# cusps[1..12] = house cusps
# ascmc[0]=ASC  ascmc[1]=MC  ascmc[3]=Vertex
```

### House Assignment
```python
house_num = swe.house_pos(ascmc[2], lat, obliquity, b'P', [planet_lon, planet_lat])
```

### Aspects
```python
def angular_dist(a, b):
    d = abs(a - b) % 360
    return min(d, 360 - d)

ASPECTS = {
    "Conjunction": (0,   8),
    "Opposition":  (180, 7),
    "Trine":       (120, 6),
    "Square":      (90,  6),
    "Sextile":     (60,  4),
}

def find_aspect(lon1, lon2):
    d = angular_dist(lon1, lon2)
    for name, (angle, orb) in ASPECTS.items():
        if abs(d - angle) <= orb:
            return name, round(abs(d - angle), 2)
    return None, None
```

### Sidereal (Optional)
```python
swe.set_sid_mode(swe.SIDM_LAHIRI)   # or FAGAN_BRADLEY, RAMAN, etc.
ret, xx = swe.calc_ut(jd_ut, planet_id, swe.FLG_SWIEPH | swe.FLG_SIDEREAL)
# Or manually: sidereal_lon = tropical_lon - swe.get_ayanamsa_ut(jd_ut)
```

### Part of Fortune
```
Sun above horizon (diurnal):   Fortune = ASC + Moon − Sun  (mod 360)
Sun below horizon (nocturnal): Fortune = ASC + Sun − Moon  (mod 360)
```

---

## Zodiac Sign Lookup
```python
SIGNS = ["Aries","Taurus","Gemini","Cancer","Leo","Virgo",
         "Libra","Scorpio","Sagittarius","Capricorn","Aquarius","Pisces"]
sign = SIGNS[int(longitude // 30)]
deg  = longitude % 30          # e.g. 24.47 → "24°28'"
```

---

## Output Format

```markdown
## Birth Chart — [Date], [Time] [TZ], [City]

### Planets
| Planet    | Sign        | Degree  | House | Status       |
|-----------|-------------|---------|-------|--------------|
| Sun       | Pisces      | 24°28'  | 10    | Direct       |
| Mercury   | Aquarius    | 8°15'   | 9     | ℞ Retrograde |

### Angles
- Ascendant (ASC): 17° Cancer
- Midheaven (MC):  24° Aries

### Aspects
- Sun □ Saturn (orb 3°2') — discipline vs. self-expression
- Moon △ Neptune (orb 2°0') — emotional sensitivity, imagination

### Special Points
- Part of Fortune: 7° Gemini (House 12)
- True Node: 21° Aquarius (House 8)
```

---

## Error Handling

| Situation | Action |
|-----------|--------|
| No birth time | Skip houses/ASC; compute planets at noon; invite user to provide time |
| Polar latitude (>66°) | Placidus fails → switch to Equal or Whole Sign; notify user |
| Ambiguous city | Ask which one before proceeding |
| Invalid date | Prompt for correct format ("March 15, 1990") |
| Ephemeris file missing | Set correct path via `swe.set_ephe_path()` |

---

## Dependencies

```
Python:  pip install pyswisseph
Node.js: npm install swisseph
R:       install.packages("swephR")
```
Ephemeris files: https://www.astro.com/ftp/swisseph/ephe/
`swe.set_ephe_path("/path/to/ephe")` — required before any calculation.

---

## When to Read Reference Files

- **Full Swiss Ephemeris API signatures, all planet/body IDs, all house codes,
  ayanamsha types, Delta-T, coordinate transforms, Julian Day helpers:**
  → Read `references/reference.md`

- **Conversation flow templates, full response examples, synastry/compatibility,
  edge cases (polar, historical dates), JSON API response schema:**
  → Read `references/examples.md`
