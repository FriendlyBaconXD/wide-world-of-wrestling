# Wide World of Wrestling — 3D Wrestling Game

A browser-based 3D wrestling game built with Three.js. **110 wrestlers** using real ring names (28 hand-built headliners + 82-name generated undercard), matches from **1-on-1 to tag team warfare to a 50-entrant Royal Rumble**, **nine stipulations**, and **six arenas** modelled on famous real-world venues — every wrestler enters from a stage down a lit entrance ramp.

Win standard matches by pinfall (3-count) or KO unless a stipulation says otherwise.

## Running it

No build step — serve the folder with any static server (ES modules + CDN imports need http):

```powershell
cd wide-world-of-wrestling
python -m http.server 8000
# then open http://localhost:8000
```

Or unzip a release and open `index.html` in a modern browser with internet access (Three.js/Tailwind load from CDN). Keyboard required.

## Menus & flow

**Main Menu** → pick a mode:

- **Exhibition** — three separate steps:
  1. **Match Type + Stipulation** — Singles, Triple Threat, Fatal 4-Way, Six-Man/Eight-Man mayhem, or Tag Team (2v2 / 3v3); plus stipulation picker with rule descriptions.
  2. **Arena** — five venue cards; the environment rebuilds live behind the menu as you click.
  3. **Wrestler (list style)** — searchable/sortable roster list (110 names). Click for P1, again for P2/CPU; remaining entrants shuffle with 🎲.
- **👑 Royal Rumble** — its own settings menu: 30/40/50 entrants, CPU difficulty, entrance interval (3–12s), max active in ring (6–14), then its own dedicated arena screen, then wrestler select.
- **🎟 Arena picker** — a scrolling list of all 60 venues (shared by Exhibition and Royal Rumble), each row showing a real screenshot captured live from the 3D arena (cached after the first visit), name, city, bowl type and description. Picking a row rebuilds that arena live behind the menu.
- **🤖 All-CPU Demo toggle** (in both the Exhibition match-type menu and the Royal Rumble settings) — every wrestler including entrant #1 is CPU-controlled; sit back and watch. Camera frames the whole brawl.
- **2P Local Versus (Multiplayer Beta)** — local keyboard multiplayer, 1v1.
- **Training / Test Dummy** — P2 stands still for move testing.

## Match types & stipulations

| Type | Notes |
|---|---|
| Singles / Triple / Fatal 4-Way / Six-Man / Eight-Man | Free-for-all; first pin/KO wins (or stipulation rule). Third parties can break up pins by attacking the wrestler making the cover. |
| Tag Team 2v2 / Six-Man Tag 3v3 | CPU partners. Legal wrestler only can be pinned/KO'd or pin. Walk to your corner partner and press grapple (**L**) to tag out/in; hurt partners tag out automatically (AI). Partners wait on their team's apron corner. |
| Battle Royale | Over-the-top eliminations (grapple/blast at the ropes or KO out). |
| Royal Rumble | 30/40/50 entrants staggered from the stage (default every 5s, max 10 in ring). Last standing wins; eliminated players spectate. |
| Last Man Standing | No pins. Keep everyone down for the 10-count; each knockdown extends recovery. |
| No DQ | Chairs/kendo sticks ringside — **F** pick up, punch swings. |
| Steel Cage | Pin/KO or climb out with **U** at the wall (50+ momentum); interrupted if hit while climbing. |
| Iron Man | Pins/KOs score falls; most falls at the bell wins, ties go to sudden death. |
| Ladder Match | No pins — climb the ladder (**L** beside it) and grab the hanging title at the top. Getting hit knocks you off. |
| TLC | Ladder title-grab rules + breakable tables in the corners (grapple rivals through them) and No DQ weapons. |
| Tables Match | Only way to win: grapple a rival through a corner table to shatter it. Weapons legal, pins/KOs don't count. |
| First Blood | Weapons, slams and finishers can draw blood — first wrestler to bleed loses instantly. |
| Extreme Rules | Pins/KOs count, extra plunder everywhere (never taken away) plus breakable tables. |
| Elimination Chamber | 6 superstars in a steel chamber — 2 start in the ring, 4 wait in pods and are released every 20s. Pin/KO eliminates; last one standing wins. |
| WarGames | 3v3 inside a double cage with two rings. 1v1 start, teammates released alternately every 18s (Team A from the stage, Team B from the south tunnel). Pins/KOs only count once all 6 are in — first fall wins. |
| Singles Elimination | Pin or KO eliminates that wrestler for good (any multi-man size) — last one standing wins. Tag Team Elimination (Tag category card) works the same by team: lose a man, their partner fights on alone until the team is wiped. |
| 👑 King of the Ring (Tournament) | 32 superstars in a single-elimination bracket — win 5 matches (Round of 32 → Final) to be crowned. The rest of the bracket is simulated; your next opponent is revealed after each win. |
| 🌪️ Dusty Rhodes Tag Team Classic (Tournament) | 16 teams of 2 in the same bracket format — win 4 rounds (standard tag rules). Your partner is a random CPU teammate. |

Tag variants: **Tornado Tag** (everyone legal, no tags) and **Tag Elimination** (pinned/KO'd wrestlers are eliminated; partners fight on alone until the team is wiped). Commentary booth (Cole & Graves) reacts to the action throughout — toggle browser-voice TTS in the Test Lab.

## Arenas

Legends Arena (indoor bowl) · The Garden Dome (MSG-style dome + centre-hung scoreboard cube) · Cowboy Dome (giant stadium, 4-sided video board, roof beams) · Sunshine Bowl (open-air sunset stadium, floodlights) · Neon Palace (Vegas-style neon) · **Treasure Bay Stadium** (really big outdoor bowl modelled on the **WrestleMania 37 pirate-ship stage** — full ship hull, masts, skull sails, waving pirate flag, cannons and lanterns; wrestlers enter from its deck). The roster also includes **42 WrestleMania-year stadiums** labelled Wrestlemania 1–42 Stadium, each modelled on that year's venue/set (MSG garden shows, Silverdome, SkyDome, Caesars Palace lot, Astrodome, Superdome, AT&T Stadium, SoFi, the empty PC for WM36, pirate-ship WM37...). Every arena has its own unique stage build (a seeded trait system — platform shape (stepped/angled/rounded), screen surround (frame/truss/halo/wings/double marquee), screen layout, top ornament (orb/star/name banner), side decor (mini-pylons, ramp light posts, speaker stacks) and ramp decor (chevrons/carpet runner/glow strips) — so every arena's stage is a different combination; WrestleMania stadiums get oversized grand stages with gold light pylons, and WM37 is fully unique with its pirate ship stage) + entrance ramp: LED backdrop screen with the venue name, marquee bulbs, curtains, and lit ramp rails.

## Controls

**P1:** `WASD` move · `Shift` sprint · `Space` dodge · `J` punch · `K` kick · `L` grapple/slam & tag · `U` finisher · `E` pin · `F` weapon · `T` taunt
**P2 (local):** Arrows · `,` punch · `.` kick · `/` grapple · `R-Shift` finisher · `Enter` pin · `B` weapon · `'` taunt

Pins: down them (grapple/finisher), get beside them, pin key. Fresh opponents kick out at "1" above 70 HP; then it's a roll boosted by mashing attack keys while pinned. Purple momentum meter at 100% = finisher. Yellow stamina drains on attacks/sprinting.

Universal: `C` camera · `` ` `` Test Lab · `M` mute · `Esc` pause

**Gamepad (standard mapping, both local players):** left stick/D-pad move · **A** punch · **X** kick · **B** dodge · **Y** grapple/tag · **RB** finisher · **LB** pin · **LT/RT** sprint · **L3** weapon · **R3** taunt · **Start** pause. P1 uses pad 1, P2 uses pad 2; pads merge with keyboard input. The HUD (bottom-left) shows the connected pad.

## Roster (110 real ring names)

Headliners include John Cena, The Undertaker, Stone Cold Steve Austin, Brock Lesnar, Rey Mysterio, Roman Reigns, Shawn Michaels, Big Show, Ultimate Warrior, Kane, Randy Orton, The Rock, CM Punk, Goldberg, AJ Styles, Triple H, Jeff Hardy, Bianca Belair, Bret Hart, Cody Rhodes, Finn Bálor, Bray Wyatt, Kurt Angle, The British Bulldog, Luchasaurus, Samoa Joe, Charlotte Flair and Becky Lynch — plus an 82-name generated undercard (Hulk Hogan, Ric Flair, Seth Rollins, Rhea Ripley, Kenny Omega, Stone… see the searchable list in-game) with deterministic stats/finishers/colors/quotes from curated pools. Likenesses are stylised procedural approximations (gear colors, hair, masks, facepaint), not scans.

## Test Lab (press `` ` `` in a match)

- **Force next Rumble entrant**, force dummy, attack-range rings, slow-motion 0.25–1.5×
- Fill finishers, damage/heal, reset positions, swap sides
- Live per-wrestler state readout + FPS; **Run code self-tests** (20 checks: roster, stipulations, arenas, entrant builder at 30/40/50, damage/kickout formulas, entrance heights)

Suggested passes: Exhibition flow (all types) → tag swap at the corner → cage escape → LMS 10-count vs dummy → Iron Man scoring → 30-man Rumble force-filled at 1.5× → arena tour (all 60, incl. the pirate ship).

## Tech / release

Presentation: **WWE 2K-style GUI** — condensed italic typography (Barlow Condensed), angular clipped red/black panels and buttons, slanted name plates, segmented health bars, left-aligned slanted main menu. Single `index.html` (Three.js + Tailwind via CDN, procedural higher-poly wrestlers, PBR + RoomEnvironment IBL, canvas textures, instanced crowds, synthesized WebAudio SFX). Rumble caps active bodies and disposes eliminated wrestlers after 6s for performance.

Releases are tagged on GitHub (`v1.0.0` stable) with a downloadable zip of `index.html` + README + LICENSE.
