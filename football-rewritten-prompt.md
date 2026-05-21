# Football Rewritten: Backyard Edition — Ultimate Prompt

Create a single-file HTML football (soccer) manager game called **"Football Rewritten: Backyard Edition"** that captures the visual charm, personality, and arcade feel of **Backyard Baseball 2001**.

**Tech stack**: HTML + CSS + **JavaScript** + **SQL (via sql.js / SQLite in the browser)**. Load sql.js from CDN (`https://cdnjs.cloudflare.com/ajax/libs/sql.js/1.8.0/sql-wasm.js`). Run a full SQLite database in-browser for all game state. All game logic in JS. All data in SQL tables. UI re-renders from query results after every action.

---

## STAT SYSTEM — Adapted from Backyard Baseball 2001

Backyard Baseball 2001 uses **4 visible stats rated 1–10** (Batting, Running, Pitching, Fielding) displayed as baseball icons. Adapt this directly to football:

### 4 Core Stats (1–10, displayed as football icons ⚽)

| Football Stat | Abbrev | Baseball Equivalent | What It Governs |
|---|---|---|---|
| **KICKING** | KCK | Batting | Shooting power, free kicks, penalties, long passes |
| **SPEED** | SPD | Running | Pace, acceleration, stamina, pressing, counter-attacks |
| **CONTROL** | CTL | Pitching | Passing accuracy, dribbling, first touch, set pieces, crossing |
| **DEFENDING** | DEF | Fielding | Tackling, positioning, interceptions, aerial duels, goalkeeping |

Display each stat as a row of **10 football icons** (filled ⚽ = earned, empty ○ = unearned), exactly like Backyard Baseball's row of 10 baseballs. Use chunky cartoon styling.

### Hidden Stats (under the hood, scale 1–100, NOT shown to user)

Adapted from Backyard Baseball 2001's secret stats discovered via save-state hacking. These live in the DB and drive the match engine:

| Hidden Stat | What It Does |
|---|---|
| **Stamina** | How quickly a player tires across a match. Low = subbed off early. |
| **Aggression** | Likelihood of hard tackles, yellow/red cards, pressing intensity. |
| **Composure** | Performance under pressure — penalty taking, big-game moments. Low = chokes. |
| **Flair** | Chance of pulling off unexpected skill moves, nutmegs, trick goals. |
| **Leadership** | Boosts nearby teammates' morale and composure. Captain material. |
| **Consistency** | How often they hit their ceiling vs. floor. Low = wildcard performances. |
| **Injury Risk** | Base chance of getting injured each match. High = glass cannon. |
| **Potential** | For young players: ceiling of stat growth over seasons. |

### Hot & Cold Days (from Backyard Baseball 2001)

Backyard Baseball 2001 has a hidden system where every player can randomly have a **Hot Day** (stats boosted) or **Cold Day** (stats nerfed) on any given match day. A player's birthday guarantees a Hot Day.

Adapt this for football:
- Each match day, JS rolls for each player: **15% chance Hot Day**, **15% chance Cold Day**, **70% normal**
- **Hot Day**: all 4 visible stats +2 (capped at 10). Show a 🔥 flame icon on their card. News headline: "[Player] Is ON FIRE Today!"
- **Cold Day**: all 4 visible stats -2 (floor of 1). Show a 🥶 ice icon on their card. News headline: "[Player] Looks Off the Pace"
- **Birthday**: if system date matches player's birthday → guaranteed Hot Day. Show 🎂 icon

### Player Boosts / Chemistry (from Backyard Baseball 2001)

Backyard Baseball 2001 has hidden stat boosts when specific players are teammates or opponents (e.g., siblings together, rivals facing each other, home-field bonuses). Adapt:

- **Sibling boost**: if twins/siblings are both in the starting XI, both get +1 to all stats
- **Rivalry nerf**: specific player pairs — if one is in the squad, the other gets -1 COMPOSURE (hidden). E.g., a hothead and a loudmouth clash
- **Mentor boost**: if a Veteran trait player starts alongside a Wonder Kid, the Wonder Kid gets +1 CTL and +1 COMPOSURE
- **Home stadium bonus**: your club's players get +1 DEF at home matches (familiar pitch advantage)
- **Captain boost**: the player with highest LEADERSHIP who starts gets a captain armband icon and gives +5 MORALE to the whole squad for that match

Store all boost rules in a `chemistry_rules` table and apply them in JS before each match simulation.

---

## DATABASE SCHEMA

```sql
CREATE TABLE players (
  id INTEGER PRIMARY KEY,
  name TEXT, nickname TEXT,
  position TEXT,          -- GK, DEF, MID, FWD
  subposition TEXT,       -- GK, CB, LB, RB, CDM, CM, CAM, LW, RW, ST, CF
  age INTEGER, birthday TEXT,  -- MM-DD format for hot day check
  nationality TEXT, flag_code TEXT,
  trait TEXT,              -- Model Pro / Hothead / Showboat / Workhorse / Quiet Genius / Wonder Kid / Veteran / Loudmouth / Injury Prone / One Club Player
  -- Visible stats (1-10, shown as football icons)
  kck INTEGER, spd INTEGER, ctl INTEGER, def INTEGER,
  -- Hidden stats (1-100, never shown directly)
  stamina INTEGER, aggression INTEGER, composure INTEGER,
  flair INTEGER, leadership INTEGER, consistency INTEGER,
  injury_risk INTEGER, potential INTEGER,
  -- State
  morale INTEGER DEFAULT 70,
  form TEXT DEFAULT 'DDDDD',
  injury_type TEXT DEFAULT NULL,
  injury_weeks INTEGER DEFAULT 0,
  is_drafted INTEGER DEFAULT 0,
  is_scouted INTEGER DEFAULT 0,
  scout_progress INTEGER DEFAULT 0,
  pressure INTEGER DEFAULT 0,
  pressure_weeks INTEGER DEFAULT 0,
  hot_cold TEXT DEFAULT 'normal',  -- hot / cold / normal
  transfer_value REAL DEFAULT 0,
  wage INTEGER DEFAULT 0,
  contract_years INTEGER DEFAULT 2,
  goals INTEGER DEFAULT 0, assists INTEGER DEFAULT 0,
  apps INTEGER DEFAULT 0, yellow_cards INTEGER DEFAULT 0, red_cards INTEGER DEFAULT 0,
  portrait_seed INTEGER,
  source TEXT DEFAULT 'draft',
  sibling_id INTEGER DEFAULT NULL  -- links twin/sibling pairs
);

CREATE TABLE chemistry_rules (
  id INTEGER PRIMARY KEY,
  type TEXT,           -- sibling / rivalry / mentor / home / captain
  player_a_id INTEGER,
  player_b_id INTEGER,
  stat_affected TEXT,
  modifier INTEGER
);

CREATE TABLE formation (
  slot TEXT PRIMARY KEY,
  player_id INTEGER REFERENCES players(id)
);

CREATE TABLE league (
  id INTEGER PRIMARY KEY,
  club TEXT,
  played INTEGER DEFAULT 0, won INTEGER DEFAULT 0,
  drawn INTEGER DEFAULT 0, lost INTEGER DEFAULT 0,
  gf INTEGER DEFAULT 0, ga INTEGER DEFAULT 0,
  points INTEGER DEFAULT 0, form TEXT DEFAULT '-----',
  is_player INTEGER DEFAULT 0
);

CREATE TABLE matches (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  week INTEGER, opponent TEXT, result TEXT,
  score_home INTEGER, score_away INTEGER,
  events TEXT, potm_player_id INTEGER,
  injury_report TEXT, played INTEGER DEFAULT 0
);

CREATE TABLE news (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  player_id INTEGER REFERENCES players(id),
  category TEXT,  -- transfer / injury / form / personality / contract / hot_cold
  source_name TEXT, date_text TEXT,
  headline TEXT, summary TEXT, full_text TEXT,
  is_breaking INTEGER DEFAULT 0
);

CREATE TABLE academy (
  id INTEGER PRIMARY KEY,
  name TEXT, nationality TEXT, flag_code TEXT,
  age INTEGER, position TEXT,
  styles TEXT,        -- JSON array
  potential INTEGER, club_interest INTEGER,
  is_signed INTEGER DEFAULT 0,
  injury_prone INTEGER DEFAULT 0,
  portrait_seed INTEGER
);

CREATE TABLE finances (
  id INTEGER PRIMARY KEY DEFAULT 1,
  wage_budget REAL DEFAULT 1200000,
  wage_used REAL DEFAULT 0,
  transfer_budget REAL DEFAULT 18000000,
  transfer_spent REAL DEFAULT 0,
  academy_budget REAL DEFAULT 500000,
  academy_spent REAL DEFAULT 0
);

CREATE TABLE game_state (
  key TEXT PRIMARY KEY, value TEXT
);
```

---

## VISUAL STYLE — Backyard Baseball 2001 Aesthetic (EVERY screen)

Apply the cartoon Backyard aesthetic uniformly to **all screens including the league table**:

- Bright saturated palette: grass greens (`#4CAF50`, `#2E7D32`), sky blue (`#87CEEB`), sunshine yellow (`#FFD93D`), tomato red (`#FF6B6B`), purple (`#6B5BA0`), orange (`#FF8C42`), cream (`#FAF3D9`), ink black (`#1A1A1A`)
- Chunky rounded everything: thick 3–4px black borders, `border-radius: 12–16px`, `box-shadow: 5px 5px 0 #1A1A1A`
- Fonts: `Luckiest Guy` for logo, `Bangers` for headers/buttons, `Fredoka One` for body, `Special Elite` for newspaper text (all via Google Fonts)
- Grass body background: `repeating-linear-gradient(90deg, #2E7D32 0 40px, #256029 40px 80px)`
- Stat display: rows of 10 football icons (filled/empty), thick borders, just like Backyard Baseball's baseball icons
- Player portraits: procedural CSS circles from `portrait_seed` — varied skin tones, hair styles/colors, eyes, accessories (glasses, headband, freckles, gap teeth). Same seed = same face
- Buttons: `Bangers` font, thick black border, bright fill (yellow/red/purple), `box-shadow: 6px 6px 0 #1A1A1A`, hover press effect
- CSS keyframes: bounce-in on page load, wiggle on card hover, floating bob on menu ball, stat fill animation

---

## SCREENS

Single-page app. JS swaps visible `<div>` screens. Fixed nav bar (black bg, yellow Bangers links).

### 1. MAIN MENU

Title "FOOTBALL REWRITTEN" in `Luckiest Guy`, yellow + black text-shadow, bounce-in animation. Subtitle "BACKYARD EDITION" in `Bangers`, sky blue. Floating CSS football with bob animation. Buttons: **NEW GAME** → Draft, **CONTINUE** → Dashboard.

### 2. PLAYER DRAFT (no era picker, no team picker)

JS generates **20 random players** on New Game. Card grid, each showing:
- CSS portrait, name + nickname
- Position badge (GK=gold, DEF=blue, MID=green, FWD=red)
- **4 stat rows as football icons** (10 balls per row, filled/empty) — KCK / SPD / CTL / DEF
- Age, nationality flag, personality trait pill
- "INJURY PRONE" red dashed border on ~3 players

User clicks to select up to 15. Gold glow on selected. "CONFIRM SQUAD" button → Dashboard.

**Special archetypes to always include** (inspired by Backyard Baseball 2001 kids):
- **The Pablo Sanchez** — all 10s across the board, small and unassuming, best player in the game
- **The Pete Wheeler** — SPD 10, everything else mediocre, runs like the wind but can't pass
- **The Kenny Kawaguchi** — low KCK, high SPD, high CTL, wears glasses, secretly brilliant
- **The Angela Delvecchio** — CTL 10 (amazing passer/crosser), low DEF, offensive machine
- **The Achmed Khan** — KCK 10 (thunderbolt shot), other stats lower, headphones on always
- **Twin pair** (Ronny & Sally Dobbs equivalent) — one improves when the other is around, one gets worse (chemistry rule)
- **The Ernie Steele** — DEF 10, everything else average, ultimate anchor
- **The Mikey Thomas** — KCK 10, SPD 4, CTL 4, DEF 7, pure target-man striker
- **A veteran** (Old Man Krieger type) — CTL 10, SPD 2, max hidden Leadership + Composure
- **A wonder kid** — raw visible stats (4–6) but hidden Potential at 95+
- **A hothead** — high Aggression, low Composure, high Flair, exciting but risky

### 3. DASHBOARD

Club name, season, match week from `game_state`. Summary boxes (league pos, points, GF, GA). Nav tiles to all screens. Press Conference (random question, 3 answers, morale consequences).

### 4. SQUAD (core screen)

Grid of all drafted players. Each card:
- Portrait, name, nickname, position badge
- **4 football-icon stat rows** (KCK/SPD/CTL/DEF as filled ⚽ out of 10)
- Hot/Cold icon if active (🔥 or 🥶 or 🎂)
- Injury overlay if `injury_weeks > 0` (greyed, "🚑 INJURED — X wks")
- Pressure badge if active ("⚡ UNDER PRESSURE")
- Scout button (toggles `is_scouted`)
- Morale bar, form dots
- Chemistry indicator: small icon if a boost/nerf is active (🤝 boost, ⚡ clash)

Formation board: CSS pitch, formation selector (4-4-2 / 4-3-3 / 3-5-2 / 5-4-1), player slot assignment. Injured slots show red "INJURED."

### 5. PLAYER PROFILE

Large portrait, full info, tabbed (Overview / Stats / News / History / Values):
- **Stats tab**: 4 large football-icon rows + hidden stat hints (e.g., "High leadership — captain material" text if leadership > 80, without revealing the number)
- **News tab**: only shows articles if `is_scouted = 1`
- **Values tab**: Value 1 at 50% scout, Value 2 at 100%

### 6. NEWS (scouting-gated)

Only shows articles for scouted players. Newspaper clipping cards (cream bg, `Special Elite` font, slight rotation, thick border). Categories: Transfer / Injury / Form / Personality / Contract / Hot & Cold. Filter buttons. Breaking banner. Auto-generated after matches for scouted players.

### 7. MATCH DAY (no replay)

Pre-match: power bars, formation picker, mentality (DEF/BAL/ATT), player instructions. CSS pitch with player dots.

**Match engine** (JS):
1. Calculate team power from starting XI visible stats + hidden stats + chemistry bonuses + hot/cold modifiers + home bonus + mentality modifier
2. Compare vs opponent power (from `league` table + random variance)
3. Determine result (W/D/L) with weighted probability
4. Generate event ticker (goals, cards, subs — assigned to specific players based on stats: high KCK players score, high Aggression players get cards, etc.)
5. Roll for injuries: each player has `injury_risk / 1000` base chance per match. Injury Prone trait doubles it. If hit → random injury type + weeks
6. Pick POTM (highest-contributing player)
7. `INSERT` match result, `UPDATE` league table, `UPDATE` player stats (goals, assists, apps, cards), `INSERT` injuries, `INSERT` news articles for scouted players
8. **No replay** — Kick-Off button is disabled/hidden after result. Screen shows "NEXT FIXTURE: [opponent]" with an "ADVANCE WEEK" button

### 8. LEAGUE TABLE (Backyard aesthetic — NOT minimal)

**Keep the cartoon Backyard style** here too:
- Cream background, thick black borders, rounded corners, `box-shadow`
- `Bangers` font for headers, `Fredoka One` for data
- Your team row: sunshine yellow background highlight
- Promotion zone (top 2): green left border + green tint
- Relegation zone (bottom 2): red left border + red tint
- Form dots (W=green, D=yellow, L=red circles, 12px, thick border)
- 12 teams, sorted by points DESC, then GD DESC
- Table updates live from `league` table after each match

### 9. ACADEMY

5–6 youth prospect cards. Name, flag, age, position, style badges (some "???"), potential bar, club interest bar, Sign button. Academy Day event banner. Rival warning on high-potential kids.

### 10. TRANSFERS

Multi-step negotiation: Bid → Response → Sway → Outcome. Pressure warning for smaller-club signings. Contract options + signature animation on success.

### 11. FINANCES

Three pie charts (CSS `conic-gradient`): Wage / Transfer / Academy budgets. Player wage breakdown. Strategic tension text box.

---

## PRESSURE UNDERPERFORMANCE SYSTEM

When signing a player from a smaller club via transfers:
- **30% chance** they gain "⚡ UNDER PRESSURE" badge
- Stats temporarily display -2 on all visible stats (shown as red-tinted football icons)
- Hidden Composure drops by 30
- News auto-generates: "[Player] Struggling to Adapt"
- Recovery: 5 match weeks (tracked as progress bar). Each match week ticks one segment
- **Trait interactions**:
  - Quiet Genius / Veteran = **immune** (high hidden Composure)
  - Wonder Kid / Showboat = **45% chance** instead of 30%
  - Model Pro = lifts in **3 weeks** instead of 5
  - Hothead = pressure also drops morale to 20

---

## INJURY SYSTEM

- After each match, JS rolls injury chance per player (base `injury_risk / 1000`, doubled for Injury Prone trait)
- Injury types: Hamstring Strain (1–2 wks), Ankle Sprain (2–3 wks), Knee Ligament (4–8 wks), Muscle Tear (2–4 wks), Broken Metatarsal (6–10 wks)
- Injured players: greyed squad card, can't be selected for match day, formation slot shows "INJURED"
- `UPDATE players SET injury_weeks = injury_weeks - 1` each match week. When 0 → cleared
- News auto-generates: "🚑 [Player] Ruled Out With [Injury] — Back in [X] Weeks"

---

## DELIVERABLE

A single self-contained `.html` file with embedded `<style>` and `<script>`. Load sql.js from CDN. No external images — all art is CSS-drawn + procedural from seeds. The game should feel **alive, bouncy, and nostalgic** — like booting up Backyard Baseball on a Saturday morning in 2001, but for football. Every stat row should be a row of little footballs. Every card should have that thick shadow. Every hover should wiggle. Make it feel like a game a kid would love.
