# Lo-Fi League: backlog

Updated 2026-12-15 for v0.15.0. BC decides the order.

## Arcade fun plan (2026-12-04, picked by BC)

BC, 2026-12-04: "improve gameplay for a more fun experience, arcade, more goals, a fun replayable experience". Written from a read of `scripts/main.gd` at v0.9.0. Nothing here is built. Pillars stay: about 6 minute matches, laid-back mood, soccer rules people know, original everything.

Decision page (2026-12-04, picked): https://bclark10121-cloud.github.io/bc-decisions/2026-12-04-lofi-arcade-fun/

### What the code shows today

1. Goal breaks eat the match. Each goal stops play for about 8.3 seconds (0.7 live beat, 5 seconds of replay at 0.6 speed, 2.6 seconds of cheer). The clock stops too. At about 16 goals a match that adds about 2 minutes to a 6 minute match.
2. Your tackles rarely work. `_soft()` is true for both sides, so the player's own tackle chance is halved too: 0.5 x 0.5 x the angle factor, about 10 to 27 percent. Any computer skill move makes a tackle fail outright and stuns the tackler for 0.6 seconds. The computer does a skill move about 30 percent of the time when pressed.
3. The super shot is rare for the player. `SUPER_FILL` gives 0.008 a pass, so 125 passes fill it. The computer fires its super on its own. The player must charge a full shot.
4. Only the carrier can shoot. No first-time shot, no volley, no header, no chip. Lofted balls only happen at corners and throw-ins.
5. The keeper holds the ball up to about 1 second with 3 seconds of protection after every claim. Restarts wait 0.8 to 1.2 seconds.
6. Bot runs average about 16 goals, but both sides are the computer. Nothing measures what the player gets: goals for you, time with the ball in play, lead changes.

### Release slices (one feature per release, short gate)

| # | Release | What it does | Fixes |
|---|---|---|---|
| A1 | Fun numbers | `--bot --fun` prints per match: seconds of ball in play, goals per real minute, shots, lead changes, super goals and dead time. Becomes the tuning gate for every slice below. | 6 |
| A2 | Quick goals | The replay plays only for big goals: a super goal, a goal in the last 30 seconds, a hat-trick or an equalizer. Other goals get a 1.2 second cheer, then kickoff. Goal replay setting gains "Big goals" (new default), "All" and "Off". | 1 |
| A3 | Your defense | The player's tackles are no longer halved (chill defense stays on the computer's tackles). A tap on Tackle is a quick poke that steals the ball when close. Hold is the slide. A won tackle gives a 1 second burst for the counter. | 2 |
| A4 | One-timers | Press Shoot while a pass or through ball is on its way to your man: he shoots first time on arrival. The keeper reacts later (about +0.15 seconds). The computer uses it too. | 4 |
| A5 | Faster super | Retune `SUPER_FILL` so a player earns 2 or 3 supers a match: pass 0.03, through ball 0.1, skill move 0.06, tackle won 0.1, shot on target 0.05. A short "SUPER READY" glow on the ball. | 3 |
| A6 | Crosses and headers | Shoot from a wide spot near the box with no lane: a cross into the box. An attacker in the box meets it with a header or a volley. Opens backlog idea 14. | 4 |
| A7 | Chip shot | Tap Shoot while sprinting when the keeper is off his line: a chip over him. | 4 |
| A8 | Quick play | Keeper claims protect for 1.5 seconds, not 3. Throw-ins and corners take themselves after 1 second if you do nothing. Kickoff after a goal starts at once. | 5 |
| A9 | On fire | Score 3 goals in a row with no reply: your club is on fire. The ball leaves a warm trail and your shots fly a bit faster until the other side scores. A friendly glow, no flames on players. | Spice |
| A10 | Combo goals | A goal from a chain (pass, through ball, one-timer, skill move) shows a combo name and gives bonus XP. A small combo count on the HUD. Feeds the daily goals. | Spice |
| A11 | Comeback help | A side 3 or more goals down fills its super twice as fast. Keeps matches close and lead changes high. | Spice |

### Replayable modes (after the A slices)

| # | Mode | What it does | Backlog link |
|---|---|---|---|
| M1 | Arcade rules | Exhibition only, opt-in switches: Big goals, Tiny keepers, Fast ball, Race to 5, Power-ups. League stays plain soccer (pillar 3). | Ideas 15, 16 |
| M2 | Power-ups | Opt-in vinyl record pickups on the pitch: Speed, Sticky ball, Wide goal for 10 seconds, Sleepy keeper. | Kept idea from 2026-11-21 |
| M3 | Challenges | 20 short scenes with 1 to 3 stars: score in 30 seconds down a goal, 2 on 1 break, corner routine, one-timer only. | Ideas 52, kept "challenge mode with stars" |
| M4 | Knockout cup | 8 clubs, extra time, then a penalty shootout. A trophy for the Records page. | Ideas 3, 50 |
| M5 | Daily match | A fixed opponent and one modifier each day. Your best score of the day is kept. | Kept "weekly cup event" |
| M6 | Club strengths | BC's own ask (item 2 below): visible bars per animal club and real trade-offs, so the pick matters. | Asked item 2 |

### BC's picks (2026-12-04, decision of record)

Pasted by BC from the decision page: "Lo-Fi League arcade picks: Reopen Lo-Fi League?: Reopen now, small releases. What to build first: The big five. Goal replay: Every goal (now). Your defense: Full tackles plus a poke. Which new shot comes first: One-timer. How often you get a super shot: 2 or 3 a match. Arcade spice: On fire and combo goals. Where the spice plays: Every match. First new mode, after the gameplay slices: Club strengths."

What that means:

- Lo-Fi League is open again, in small releases, beside Grave Odds and Swirl Circuit.
- Goal replay stays as it is: every goal. A2 Quick goals is not built.
- A11 Comeback help is not built (not picked).
- On fire and combo goals play in Exhibition and League.

### v0.10.0 "Your defense" (2026-12-04), done

- A1 Fun numbers: `--bot --games=6 --fun`. Baseline at v0.9.0 play, computer against computer: 16.3 goals a match, ball in play 86 percent, 2.34 goals a minute, 0.2 lead changes a match, tackle win 17 percent, 3.2 super goals a match. Matches are one-sided: the biggest leads ran from 3 to 10 goals.
- A3 Your defense: tap to poke, hold to slide, full-strength tackles for the player and a counter burst. Measured from the front at 1.2 yards with equal ratings: poke 63 percent, player slide 58 percent, a computer slide 29 percent.
- Notes from the fresh review (G7.14), not built:
  - Xbox B that closes the Menu while you hold the ball still starts a shot charge (old behavior).
  - The wall star lifts the player's slide to nearly always winning from the front. Cap it, or let the star lift the poke a little in its place.
  - A slide that knocks the ball loose gives no counter burst. BC to confirm.
  - The Change controls screen still names the action "Shoot and tackle".
  - The title card hints do not name the poke (they list the main keys only, a v0.4.0 call).
  - Tests: a held Skill closing the Menu and the kit panel guard have no check. `--season --fun` prints no average line.
  - The 300-match wall star loop makes `tests/flow_check.gd` take over 10 minutes. Reuse one match.

### v0.11.0 "One-timers" (2026-12-05), done

- A4 One-timers: press Shoot while a pass, lofted pass or through ball is on its way to your man. He runs to meet it and shoots first time within 26 yards of the goal. The stick aims. The keeper reacts 0.15 seconds later. It never spends the super. The touch button reads Shoot while a pass rolls to you.
- The computer uses it too: under 16 yards with a clear lane, chance 0.08 plus 0.25 times its shoot style. Measured, computer against computer: 2.7 fired and 1.5 scored a side a match (56 percent).
- New seeded bot scores: 12-7, 4-15, 6-4, 9-8, 10-3, 9-8. Fun numbers now: 15.8 goals a match, in play 87 percent, 2.30 goals a minute, 1.0 lead changes, tackle win 21 percent, 2.7 super goals and 3.0 one-timer goals a match.
- Fixed on the way (fresh review, G7.14): a corner or throw-in taken with Shoot armed the receiver. A pass could make the receiver switch man in the same step (old bug). A deflected or parried one-timer no longer counts as a one-timer goal.
- One-timers straight from a corner or throw-in pass are allowed for both sides (design call, 2026-12-05).
- Open for BC: computer one-timers score 56 percent. Lower it if they feel cheap.

### v0.12.0 "Faster super" (2026-12-05), done

- A5 Faster super: the player's meter fills faster. Pass 0.02, through ball 0.1, skill move 0.06, tackle won 0.1 and, new, a shot on target 0.05 (saved, parried, caught or scored, once a shot, never for a super shot).
- The computer keeps the old rates (pass 0.008, through ball 0.04, skill move 0.025, tackle 0.04). It already fires about 2 supers a side a match, because it makes about 100 passes a match. With the new rates it would fire about 7. Design call, 2026-12-05.
- Estimate, by arithmetic: a casual player (30 passes, 5 through balls, 4 skill moves, 4 tackles, 6 shots on target) earns about 2.0 supers a match and an active one (50, 10, 8, 8, 10) about 3.8. The backlog's first pass value of 0.03 gave 4.3 for the active player, so pass is 0.02.
- A 1.5 second pulse on the ball when your super fills.
- The six seeded bot scores and the fun numbers are the same as v0.11.0.
- Open for BC: play a few matches and count your supers. The lever is `SUPER_FILL_YOU` in `main.gd`.

### v0.13.0 "On fire" (2026-12-12), done

- A9 On fire: score 3 goals in a row with no reply and your club is on fire until the other side scores. A warm trail follows the ball when your side has it or touched it last. The ball keeps a soft warm glow. Your normal shots and one-timers leave 10 percent faster (`FIRE_SHOT` 1.1). The super shot is unchanged.
- The goal that sets it adds `ON FIRE! 3 in a row` to the goal banner. The goal that ends it adds `Your fire is out`. The scoreboard gets a pulsing amber border and an ON FIRE row.
- Your club only. The computer never goes on fire, and bot runs, practice and the title card match never do. The six seeded bot scores and the fun numbers are the same as v0.12.0.
- The streak carries over half time. Full time ends the fire quietly. A new match or Restart match clears it. A computer own goal counts for you. Your own goal ends it.
- Fixed from the fresh review (G7.14) before release: the glow is always warm, whatever the Locker trail color (it showed green, purple or blue with Mint, Violet or Sky). Full time ends the fire. The REPLAY box and the upright Menu row clear the scoreboard glow. A real replay check.
- Notes, not built:
  - How to play does not mention On fire yet. The banner explains it the first time it happens. The game page names it.
  - Upright, the Menu row sits 7 px inside the scoreboard when not on fire (old, since v0.7.0).
  - The fire trail and the super trail spawn one ball a frame, so both look shorter at 120 frames a second than at 60.
  - The ball glow on fire also shows during the replay of the goal that set it.

### v0.14.0 "Combo goals" (2026-12-15), done

- A10 Combo goals: passes, through balls, skill moves and one-timers that arrive or fire link into a chain while your side keeps the ball. Score with 3 links or more and the goal banner names the combo and shows the bonus XP, for example `Mixtape combo x4  +12 XP`.
- Names (our own lo-fi words, first match wins): Full album (6 links or more), Mixtape (three kinds of link), First take (a one-timer finish), Deep cut (a through ball), Remix (a skill move), Smooth groove (passes only).
- Bonus XP: 3 a link, up to 6 links (18 XP). Two new daily goals: Score a combo goal, Score 3 combo goals.
- A small COMBO count at the end of the super row from 2 links. It turns gold at 3, when a goal would count.
- What breaks a chain: the other side gaining the ball (keeper claims too), any goal and every restart. A deflection or parry that comes back to your side keeps it.
- Your club only, in exhibitions and league matches. The bookkeeping runs for both sides everywhere, with no random calls, so the six seeded bot scores are the same as v0.11.0.
- Fun numbers: about 6.8 combo goals a match counting both sides in bot play, about 43 percent of goals. A real player passes less than the bots, so likely fewer.
- How to play now names combo goals and On fire.
- Fixed from the fresh review (G7.14) before release: on update day a finished goal from the old daily list could count toward the all-three bonus. Tests now drive deflections, parries, keeper catches, the computer's one-timer and half time through real play.
- Notes, not built:
  - Combos can be farmed for XP: three quick skill moves and a shot make a Remix, and passing back and forth (your keeper included) makes a Full album. There are no leaderboards and no purchases, so it only speeds up Locker unlocks. Raise `COMBO_MIN` or count one skill move a chain if it feels cheap.
  - A rebound goal after a parried one-timer is named First take.
  - The scoreboard is a little wider all the time: the count's space is kept so the panel never jumps.
  - Tester tools Goal for you uses the live chain, so it can pay combo XP.

### v0.15.0 "Club strengths" (2026-12-15), done

- M6 Club strengths: four bars per club, Speed, Shooting, Passing and Defense, 12 points each, BC's animal table (rabbits 5 3 2 2, frogs 4 4 2 2, cats 3 5 2 2, foxes 2 3 5 2, owls 2 2 5 3, raccoons 2 2 4 4, bears 2 3 2 5, turtles 1 2 4 5). Both sides, every match. Player ratings evened inside the clubs, and the computer's style follows the bars.
- Balance by value: one step per bar. Shooting 0.075 (a 5 is 15 percent better than a 3), Speed 0.025, Passing 0.02, Defense 0.025. Passing also makes passes and through balls quicker, Defense lets outfield players reach further to block.
- Even formations: the 3-2-1 midfield pair wider, the 2-2-2 midfield pair deeper and closer. Over 224 bot matches every club is within 0.33 points a match of the average (Rainy Window 1.71 top, Lamplight 1.12 bottom). Goals about 14 a match in those runs.
- The club cards show the bars as pips. A kickoff line on a dark box names your best bar against theirs, with a tip. How to play has a Clubs part.
- Tools: `tools/balance.py` runs the club balance (per club and per formation, any steps, several seed bases). `tools/club_bars.py` writes the bars and evens the ratings.
- Fixed from the fresh review (G7.14) before release: 16 px bar labels (G5.26), a true How to play line, the kickoff box (G5.26), the kickoff line holds while the Menu is open, a 24 cap on through balls, and tests for the second effects and the bot switches (G7.8).
- Notes, not built:
  - Rule not met, older than v0.15.0: How to play body text is 18 px. G5.26 asks for 22 px, and no line wider than about 60 letters. Fix with a layout pass on How to play.
  - Shooting holds the 0.075 step but moves results least, so the other bars stay small. If BC wants Speed or Passing to feel stronger, the formations and steps need another balance run.
  - Lamplight Wanderers came lowest in two of three 224-match runs. Watch BC's play reports.
  - Goals in the balance runs sit near 14 a match, the low edge of the aim. The six seeded matches average 15.2.
  - 2-2-2 is very sensitive to its midfield width. Rerun `tools/balance.py` with steps at 0 after any change to `_shape()` or the spots.
  - A Passing 4 or 5 club's longest passes can go slightly over the old 30 pass speed cap (up to 31.2). Harmless, left so the balance holds.
  - A mistyped `--club-steps` value reads as 0. Bot runs only.

### M6 Club strengths picks (2026-12-15)

Decision page: https://bclark10121-cloud.github.io/bc-decisions/2026-12-15-lofi-club-strengths/ . BC: "Use Recommended". Four bars (Speed, Shooting, Passing, Defense), Clear trade-offs (plus or minus 15 percent from a middle 3), the same total of 12 for every club, animal fit profiles (rabbits fastest, cats shoot, foxes and owls pass, bears and turtles defend, frogs speed and shooting, raccoons passing and defense), and the bars on the club cards with one kickoff line. Shipped in v0.15.0. Brief: `briefs/M6_BRIEF.md`.

Later the same day BC picked "Balance by value" (one step per bar, so no club dominates, `briefs/M6_TUNE_BRIEF.md`) and then "Even formations" (the 3-2-1 and 2-2-2 spots moved a little so every formation plays about even, `briefs/M6_FORM_BRIEF.md`). Result over 224 bot matches: every club within 0.33 points a match of the average.

### Build order

Next: BC picks from A8 Quick play, A6 Crosses and headers and A7 Chip shot. M6 Club strengths shipped in v0.15.0.

1. Done in v0.10.0: A1 Fun numbers.
2. Done in v0.10.0: A3 Your defense: full tackles plus a poke.
3. Done in v0.11.0: A4 One-timers.
4. Done in v0.12.0: A5 Faster super: 2 or 3 a match, for the player.
5. Done in v0.13.0: A9 On fire. Done in v0.14.0: A10 Combo goals, every match.
6. A8 Quick play, A6 Crosses and headers, A7 Chip shot: BC picks when.
7. Done in v0.15.0: M6 Club strengths, the first new mode.

## v0.8.0 (2026-11-21): arcade play and new 3D players, done

- BC asked for new player graphics and easier, arcade play: faster ball movement, more goals, less tight defense. Picks: real 3D models, full arcade, all four changes (speed, easier scoring, super shot, looser defense), both sides.
- Arcade play is built and tested, not released (game-studio commit 361f672). Bot matches average about 13 goals with about 3 super goals.
- BC, 2026-11-21: "ship together". v0.8.0 ships the arcade play and the new players in one release.
- Player look picker: https://bclark10121-cloud.github.io/bc-decisions/2026-11-21-lofi-players/. BC's picks, 2026-11-21: "Player look: C. Retro low-poly. Body types: One body." Game Shelf card picker https://bclark10121-cloud.github.io/bc-decisions/2026-11-21-lofi-shelf/, BC's pick 2026-11-21: "Game Shelf card picture: C. Super goal." Then Meshy in BC's browser (G8.5), rigged GLB, club colors painted over marker kit colors.

## Next (BC's picks, 2026-11-21, 7:26 PM)

- All four picks are built: reward cards and star players in v0.8.2, animal athletes and goal replay in v0.9.0.
- Picker: https://bclark10121-cloud.github.io/bc-decisions/2026-11-21-lofi-next/ (research of Mario Strikers, NBA Jam, Rocket League, Super Mega Baseball, Super Arcade Football, Golazo, Windjammers 2 and Score! Hero).
- BC: "Character set: A. Animal athletes. More fun in the match: Goal replay and celebrations. Reasons to come back: Reward card after every match. Personality and control: Star players."
- Also asked (2026-11-21): more space between Lo-Fi and League on the start screen title. Built, not released.
- Not picked this round, kept as ideas: On Fire streak, power-ups, weather and modifiers, challenge mode with stars, knockout cup, weekly cup event, difficulty slider 0 to 99, team editor, commentary line.

## Done

- v0.9.0 (released 2026-11-22, built 2026-11-21): animal teams (foxes, frogs, cats, raccoons, bears and rabbits, BC's pick A), new motions (idle, kick, slide, stumble, cheer), goal replay and celebrations (BC's pick), Camera in Settings with Medium by default (BC's pick B) and the Game Shelf card foxes against bears (BC's pick A). Owls and turtles wait (item 3). Fresh review fixes on 2026-11-22: the Menu holds every player motion (G5.15), the replay skip hint follows a remapped key (G5.14) and `tests/speck_check.py` guards the kit speck rule.

- v0.8.2 (2026-11-21): reward cards after every match, star players with skills and a wider gap in the start screen title (BC's picks).

- v0.8.1 (2026-11-21): standards catch-up. Kit 1.25.0, full screen in the browser, 120 fps, wide screens, player level and Locker cosmetics (G4.20), daily goals (G4.19) and trophies for season results (G4.18).

- v0.8.0 (2026-11-21): arcade play on both sides (faster, more goals, looser defense), the super shot and new low-poly 3D players from Meshy painted in club colors.

- v0.7.3 (2026-11-19): Godot 4.7.2 (G6.19), no change to play. The Flow notes from BC's sweep wait for his details. `flow_check` now uses a fixed seed (2026-11-19, test only): 36 of 200 every run.

- v0.7.2 (2026-11-18): start screen title (G5.21 Title, asked for by BC). The name sits in the dead center, above the buttons, in Monoton (SIL Open Font License 1.1), on the start screen, the game page and the Game Shelf card. Kit 1.15.0.

- v0.7.1 (2026-11-18): start screen music (G5.21, asked for by BC). The title track is "Study And Relax" (Kevin MacLeod, CC BY 4.0), `audio/title.ogg`. It plays on the start screen and the menus and fades into the lo-fi playlist when a match starts (`_music_sync()`). On Android and desktop it starts with the start screen, in a browser on the first press. No two games share a title track.

- v0.7.0 (2026-11-18), Release 8 (Back at the top and both orientations, kit 1.13.0): Back at the top left of Settings, the slot list, the modes, the club picker, the league table and How to play (asked for by BC, G5.30). Plays fully upright and sideways (asked for by BC, G6.18): a steeper upright camera that shows both sidelines, clubs in one column, the league info under the table, the Menu row under the scoreboard and banners that wrap. Turning the phone mid-match keeps the match. `tests/orient_test.py` and `tests/look_shot.gd`.

- v0.5.0 (2026-11-17), Release 7 (standards review, kit 1.12.0): Records page with 10 achievements and 9 stats, Change controls with Sprint Hold or Toggle, Picture and Battery saver, backup codes, old-save checks, an error log and sound at one loudness level.

- Reviewed the game standards, the Keeper of the Hollow overrides and the reference team editor. Name check for "Lo-Fi League".
- Plan written: `PLAN.md`.
- Adopted the shared game standards of 2026-11-14 and wrote `STANDARDS_OVERRIDES.md`. Since v0.2.1 the standards are read from `game-standards` and this repo holds no copies.
- v0.1.0: 7 a side exhibition match against the computer. Two 3-minute halves.
- Six fictional clubs with home and away kits. The away kit shows when colors clash.
- Four formations as data: 2-3-1, 3-2-1, 2-2-2 and 1-3-2.
- Pass, shoot with a power meter, sprint, tackle and switch player.
- Goals, kickoffs, throw-ins, corners and goal kicks. Posts and crossbar bounce the ball back.
- Computer keepers that position, dive and claim the ball.
- Practice mode: no clock, a keeper only.
- Four CC0 lo-fi tracks from Patch.gg that play in turn. Crowd, whistle, kick and cheer sounds.
- Win, draw and loss record saved on the device.
- Keyboard, controller and touch. Menu button at the top right with Sound and Music toggles.
- Side camera that follows the ball across the pitch. Sunset stadium with a skyline.
- Deeper greens on the pitch (BC, 2026-11-14).
- Public repo `bclark10121-cloud/lo-fi-league` created and the game page turned on (BC, 2026-11-14).
- v0.1.1: APK signed with the real key `wandervalley.jks` (BC, 2026-11-14). Version code 2.
- v0.2.0: League mode (idea 1). 8 clubs, 7 matchday round robin, standings table, simulated other matches, season saved on the device, champions and best finish at season end.
- v0.2.0: two new clubs, Lamplight Wanderers and Window Seat Albion.
- v0.2.0: mode screen (Exhibition, League, Practice) and a Back button on the club screen.
- v0.2.0: test gate adds league rules checks, a full bot season and a league walk in the browser test.
- Pillars confirmed by BC (2026-11-14).
- v0.2.1: season saves at once in the browser and on Android (E6.4, E6.5). Records no longer reset on reload. Touch controls hide on key or gamepad input (E5.4). Version code 4.
- v0.2.1: moved to one source. Standards read from `game-standards`, shared kit 1.1.0 pulled, key from `game-signing`, version line under the buttons on the game page (G1.8, Tiny Titans layout).
- End-to-end test of the live game page: two full seasons, reloads, practice, exhibition and phone-size screens (`tests/e2e_test.py`).
- v0.2.2: play with only an Xbox controller (G5.8, BC 2026-11-15). A chooses and B goes back in every menu, View and Menu toggle the Menu, Xbox button names, connect steps on the game page, pretend controller test (`tests/pad_test.py`). Version code 5.
- v0.2.2: shared kit 1.5.0. Saves keep a backup and never load a newer save (E6.7). Test hooks only with `?test` (G7.8). Secrets check in the test gate (G1.9). Game Shelf link in the footer (G1.10).
- v0.2.3 comfort release (BC, 2026-11-15: "use your best judgement on what qol features to add next"). Ideas 30 (bigger text on phones, Text in the Menu), 34 (Quit check in a league match), 35 (remember the last mode and club) and 36 (goal scorers and minutes at full time). Also: the match pauses itself when the game loses focus, and the Menu row wraps instead of running under Close. New `tests/qol_test.py`. Version code 6.

- v0.3.0 standards catch-up (Release 4, BC 2026-11-15: "ok move forward"). Source moved to the private `game-studio` and the public repo became a page repo (G1.7). Kit 1.9.1 Settings with Music and Sound levels, Full screen, Frame rate, Rumble, Opponent, Controls, Text size and Reset settings (G5.11, G5.13). Five save slots with `Slot <number>` on the title card (G5.12). Opponent Easy, Normal or Hard (G4.12, idea 15 in part). Tester tools behind the code (G5.9, G5.10). Title card controls for the device in use (G5.14). Pause when the controller drops (G5.15). Menu row Resume, Settings, How to play, Restart match, Title (G5.16). Second press on Restart match and Start over (G5.17). Rumble on goals and tackles (idea 42 in part). New icon (G6.10). Privacy page (G6.13). GitHub Releases and the newest two APKs (G2.10, G1.12). Version code 7.
- v0.3.1 (2026-11-16), sound fix (BC 2026-11-16: no music in the browser). The Music and Sfx buses come from `default_bus_layout.tres` instead of `AudioServer.add_bus()` at runtime, which left every sound silent in the browser build. New `tests/audio_test.py` measures the page's real sound output. Version code 8.
- v0.3.2 (2026-11-16), browser crash fix (BC 2026-11-16: "memory access out of bounds" on startup in the Retroid Pocket Flip 2 browser). The Sfx bus in `default_bus_layout.tres` had no send. Godot 4.6's `set_bus_layout()` looks each send up before the bus exists, so an empty send read past the end of the bus list at random. Sfx now sends to Master, which also routes the sound effects in the browser. `tests/audio_test.py` fails on a bus with no send. Engine moved to Godot 4.6.3. Version code 9.

## Now

- Done in v0.8.1: full screen by default in the browser (G5.11, standards 19b). Pull kit 1.17.0 with `sync_common.sh`: the game goes full screen on the first tap, click or key press, and remembers when the player turns it off. Test: `tests/common` browser run, first click sets full screen. Also take G6.20 (120 frames a second) at the same release.
- Playtest sweep results (BC, 2026-11-19, 8:59 PM):
  - Good: Retroid browser reaches the title card, upright camera. No halo behind the title.
  - Needs work (details asked): Flow (through balls, runs, skill moves, chill defense).
  - All judgment calls from v0.4.0 to v0.7.0 confirmed.
- BC picks the next release from the ideas below.
- Notes from the v0.9.0 fresh review and look check (2026-11-22). None changed v0.9.0:
  - Fox shirt texture: a large area inside the shirt sits at hue 321, one degree outside the shirt marker window, so about 4,950 texels keep a pink tint. Repaint the fox's shirt marker in the texture (or widen the shirt window for the fox only) and rerun `tests/speck_check.py`.
  - Kit speck rule: 3 of 8 paints a few fur texels past the kit edge seam (most on the fox: 397 of a 500 budget). The pale fringe rule paints a few too (rabbit 74, raccoon 36, bear 28) and is only reported. A cleaner texture ends both.
  - `tests/speck_check.py` copies the shader's hue and saturation limits. Read them from the shader as well, and check the outer-band line still uses `SPECK_NEED_OUT`.
  - `tests/replay_check.gd`: add direct checks that the Menu holds a slide and a stumble, and that Settings open over a match holds motions. The cheer clip check passes with nothing to test when the scorer has no cheer clip.
  - `tests/settings_test.py`: `moved()` waits up to 5 seconds when a press cannot move the focus. A miss in `to()` can cost about 70 seconds.
  - Size budget (G6.16): the browser build is about 64.6 MB of the 70 MB budget with six animal models. Owl and turtle add about 2.2 MB each. Shrink the animal textures or the motion clips before adding more teams (items 2 and 3 below).
  - Motions: a feet-first slide clip in place of the head-first belly slide. A keeper dive clip that lands on the side.
  - The GOAL banner overlaps the start of the replay. Own goals get no cheer.

## Asked for by BC, not built yet

1. Suno music, first in line (BC, 2026-11-16, waits on G8.7). Replace the four Holizna tracks, which The Scenic Route plays too, with lo-fi tracks made for this game: a menu track and three match tracks. Fits idea 21, the lo-fi radio.
2. More animal teams with strengths and weaknesses (BC, 2026-11-21, 8:20 PM: "add addtional teams and allow user to select what animal team to pick and each team has advantage and disadvantages, like speed, shooting, offense, defense, etc").
   - More animal teams beyond the first six. The owl and turtle are already made in Meshy and wait for rigging (see item 3).
   - The player picks an animal team. The club picker already exists, so this adds the animal and its strengths to each card.
   - Each team has clear strong and weak points the player sees before picking: speed, shooting, offense, defense and so on. Each club already has hidden `style` numbers (pass, shoot, tackle, run) in `data/teams.json`. This makes them visible and gives each animal a real trade-off.
   - Open for BC: how many teams, which animals and the rating bars to show.
3. Owl and turtle teams (BC, 2026-11-21: "6 animal teams now, 2 later"). v0.9.0 ships rabbit, bear, raccoon, cat, frog and fox. Midnight Vinyl FC (owl) and Slow Fade Athletic (turtle) keep the human players until these two are rigged. Both are remeshed to 10K in Meshy.
4. Closer camera, done in v0.9.0. Kept here as a record: closer camera and more player motions (BC, 2026-11-21). Camera in Settings (Wide, Medium, Close), Medium by default (BC's pick). Idle, kick, slide and stumble motions. The keeper dive keeps the old tilt, since Meshy's dive lands head first.

## Ideas to choose from (BC picks by number)

1. Done in v0.2.0: League mode.
2. Four divisions with promotion and relegation.
3. Knockout cup with extra time and penalty shootouts.
4. Group stage then knockout cup.
5. Team editor: name, kits and player ratings.
6. Player editor: head, hair, skin and shirt number.
7. More formations (12 or more) and a formation picker before kickoff.
8. Team style sliders: pass, shoot, tackle and run.
9. Special player skills such as a curved shot or a quick turn. Skill moves for everyone done in v0.6.0 (Flick, Step-over, Roulette). Per-player skills still open.
10. Offside, with a toggle.
11. Fouls, free kicks and penalties.
12. Yellow cards. No red cards.
13. Substitutions and stamina.
14. Lob pass, through ball and header. Through ball done in v0.6.0. Lob pass and header still open.
15. Match length setting. Difficulty is done in v0.3.0 (Opponent in Settings).
16. Weather and night matches.
17. Several stadiums.
18. Two players on one device.
19. Spectate mode (computer against computer).
20. Goal replay.
21. A lo-fi radio: pick the track from the Menu.
22. Women's clubs.
23. Career mode: start in the lowest division with a small club.
24. Throw-ins taken with the hands, with a throw animation.
25. Teams switch ends at half time.
26. Home and away in the league: the home club picks its kit and its crowd cheers louder.
27. Double round robin: 14 matchdays, every club home and away.
28. League history: past seasons' champions and your finishes.
29. Simulate a matchday instead of playing it.

Quality of life (from the 2026-11-14 end-to-end run)

30. Done in v0.2.3: bigger text on phones.
31. Camera zoom setting: Near, Normal and Far. Closer by default on phones, where the players look small.
32. An arrow at the screen edge when the ball is off screen. The name of the player you control shows for a second after a switch.
33. Pass aim line: a short arrow shows who gets the ball before you pass.
34. Done in v0.2.3: Quit check in a league match.
35. Done in v0.2.3: remember the last mode and club.
36. Done in v0.2.3: goal scorers and minutes at full time.
37. Now playing: the track name shows for 3 seconds when a track starts. Next track in the Menu.
38. Solid panels behind the table and menus, so the match behind them does not show through.
39. Fixtures screen: the whole season's fixtures and results, from the table screen.
40. Club screen: tap a club in the table to see its players and ratings.
41. Touch: left-handed layout and a button size setting.
42. Rumble on a keeper save. Goals and tackles rumble from v0.3.0.
43. First-match hints: one line at the bottom suggests the next useful action. Turns off after three matches.

New features

44. Season stats: top scorers in the league and your club's leading scorer.
45. Personal goals in a small journal: win by 3, keep a clean sheet, score a hat-trick, finish a season unbeaten. Personal bests only.
46. Rain matches with a soft rain sound and a wet-pitch look (builds on idea 16).
47. Night matches under the floodlights, with a moon over the skyline (builds on idea 16).
48. A calm text commentary line at the bottom of the screen. Can be turned off.
49. Photo mode: pause, move the camera and save a picture.
50. Penalty shootout as its own mode (from idea 3).
51. Player growth: players improve a little after each season.
52. Daily challenge: a set-piece puzzle, such as score from this corner in 3 tries.
53. More pitches: rooftop, beach and park (builds on idea 17).

Engineering

54. Clear the engineering open items in `STANDARDS_OVERRIDES.md`: typed arrays, squared distances, one MultiMesh for the boards and the skyline, safe areas, 3D render scale and a 60 fps cap on phones, input actions for keys, the shadow atlas size and `.wav` short sounds.

## Unfinished standards items (2026-11-15)

From the Open items in `STANDARDS_OVERRIDES.md`, plus what has not been tried on a real device. Each line comes off when it is done. BC picks when.

- G5.2: BC to confirm the sprint bar and the shot power meter count as status readouts.
- G6.6: the nets do not catch the ball. A goal ends the play at the line.
- E1.2: 7 variables and about 26 plain `Array` values are not typed.
- E1.3: the HUD redraws the touch pad every frame, even when it is hidden.
- E1.5: 22 play checks use `distance_to()` in place of squared distances.
- E2.3: each player model makes its own control ring material.
- E2.5: the directional shadow atlas is not capped at 2048.
- E3.1: draw calls not measured (estimate about 300 with 14 players).
- E3.2: the 12 ad boards and 16 skyline blocks should be one `MultiMeshInstance3D` each.
- E3.3: the pitch, crowd, window and ball textures have no VRAM compression.
- E3.4: no `visibility_range_end` on scenery and `mesh_lod_threshold` not raised.
- E4.6: VRAM not measured.
- E5.2: `scaling_3d_scale` not set and no 60 fps cap on mobile.
- E5.3: the HUD does not read the display safe area. Not checked with a notch.
- E5.4: keyboard movement reads raw keys, not input actions.
- E6.3: short sounds are `.ogg`, not `.wav`. The tackle sound is stereo 44.1 kHz.
- Real device check: a phone, the Retroid, an Xbox controller and sound. v0.3.0 ran only headless and in a headless browser.

## Later

- Online play.

## Not planned

- Real league, club, country or player names.
- Any art, text or numbers copied from Pixel Cup Soccer or another game.
- Injuries and red cards (they break pillar 2).

## Decisions from BC

- 2026-11-16: fix the browser crash. Upgrade to Godot 4.6.3. After the real cause turned up (the Sfx bus had no send), release only the two games with the gap: Lo-Fi League and The Scenic Route.
- 2026-11-15, 10:07 PM: there is no Google Play store and no end-to-end testing in this project. Every Proposed override row agreed, row 5 included. Old commits of the public repo keep their history (`DECISIONS.md` items 21 to 23).
- 2026-11-15: "ok move forward". Lo-Fi League is next in Release 4, the standards catch-up.
- 2026-11-14: Name is Lo-Fi League. Soccer. Godot.
- 2026-11-14: 7 a side. Low-poly 3D with a side camera. "Lo-fi" means music and mood. First build is exhibition only.
- 2026-11-14: Use best judgment for the first MVP. BC tests and gives feedback.
- 2026-11-14: Deeper greens on the pitch.
- 2026-11-14: v0.2.0 scope is League mode only. Pillars confirmed as written.
- 2026-11-14: Run an end-to-end test and add QoL and feature ideas to the backlog.
- 2026-11-14: One public repo per game plus one private repo for the key (`game-signing`). One source for the standards and a shared kit in `game-standards`. Version line under the buttons on every game page: `Version <version>. Release notes · Backlog · Source on GitHub`, with no description.
- 2026-11-14: Create the repo in the browser and push the game.
- 2026-11-14: Fetch `wandervalley.jks` from `keeper-of-the-hollow-source` and sign with it.
- 2026-11-14: G4.1, G4.4, G7.1 and things to find (G4.3, G7.2) do not apply to sports games or where they clearly do not make sense. Override rows 1 to 3 agreed.

## Judgment calls made in v0.3.2 (BC to confirm or change)

1. Godot 4.6.3, the newest 4.6 patch, instead of 4.7. The engineering standard says Godot 4.6, so no override is needed. 4.6.3 alone does not fix the crash.
2. A patch number (v0.3.2) for the send fix and the engine change only. No other change rides along.
3. The cause comes from reading Godot's source, not from a crash on the test machine. BC's Retroid test is the real proof.

## Judgment calls made in v0.3.1 (BC to confirm or change)

1. A patch number (v0.3.1) for a sound fix only. No other change rides along.
2. The engineering rule Home by Dusk proposed (E6.8: buses come from `default_bus_layout.tres`, never `AudioServer.add_bus()` at runtime, and every release measures real page sound) stays Proposed. Not in force until BC approves it.
3. The sound test lives in this game's `tests/` for now, not in the shared kit. Moving it to the kit is a kit change for BC to approve.
4. The sound test checks one moment: the first click and Enter on the title card. It does not walk every area.

## Judgment calls made in v0.3.0 (BC to confirm or change)

1. Opponent Easy, Normal and Hard scale only the computer side's speed, tackling and shooting (0.9, 1.0 and 1.08). The simulated league matches stay the same.
2. A new player on a touch screen starts with Text size Larger, as v0.2.3 started with Large. The old Text, Sound and Music choices move to Settings.
3. Title in a league match keeps its own one-time question (`Press again to quit. It will not count`), because a quit league match is never recorded. Restart match and Start over use the kit second press.
4. Screen shake and Reduce motion stay hidden in Settings: the game has neither.
5. `tests/e2e_test.py` was removed from the source: no end-to-end runs in this project. It stays in the public repo's history.
6. The title card got its own Settings button next to `Slot <number>`, as Tiny Titans Football has.
7. Rumble buzzes strong when you score, soft when you concede and soft when your tackle wins or loses the ball.

## Judgment calls made in v0.2.1 (BC to confirm or change)

1. Fixed the two save bugs as v0.2.1 before any new feature (G3.5).
2. Removed every copy of the standards and other games' files from `handoff/`. They now come from `game-standards`.
3. Switched the save and the browser test bridge to the shared kit now. The rest of the game code is unchanged.
4. Touch controls now hide on key or gamepad input (E5.4).
5. The physics engine setting went back to Godot's default. The game uses no physics bodies (override row 5, Proposed).

## Judgment calls made in v0.2.0 (BC to confirm or change)

1. Single round robin: 7 matchdays, so a season takes about 45 minutes of play.
2. Other matches are simulated from each club's average player ratings, not played by the match engine.
3. Ties in the table are split by goal difference, then goals scored, then club name.
4. Two new clubs were added to reach 8. Their players are new and fictional.
5. Quitting a league match never records it. Restart match replays the same fixture.
6. Start over needs two presses. New season appears only when a season is over.
7. Your club always attacks to the right. Home and away change nothing yet (idea 26).
8. Best finish and titles are personal records only. No leaderboards.

## Judgment calls made in v0.1.0 (BC to confirm or change)

1. Fictional clubs replace the real countries and clubs in the reference. The reference zip stays out of the repo.
2. "Things to find" (G4.3 and G7.2) is listed under Not in use in `STANDARDS_OVERRIDES.md`. Confirmed by BC.
3. Two 3-minute halves. Teams do not switch ends.
4. No offside, fouls or cards.
5. Pass goes to the teammate nearest the direction you aim. Control follows the ball.
6. Throw-ins and corners: you stand still and choose a short pass (Space) or a long ball (F).
7. Keepers are always computer controlled.
8. The kit clash check swaps the computer club to its away kit.
9. v0.1.1 keeps the same game as v0.1.0. Only the version and the signature changed.
10. The first push holds the full game, the v0.1.0 build and the APK, and the standards files with the four override rows still Proposed.

## v0.4.0 (2026-11-17, Release 6)

- Shipped: the shared start screen (G5.21, kit 1.10.0) with this game's own painted scene (`scripts/title_art.gd`). Continue only when there is something to continue, Play opens the slot list, Settings, Quit off the web. Long key lists, tips and credits left the start screen.

### Judgment calls in v0.4.0 (confirmed by BC 2026-11-19)

1. The controls line on the start screen is cut to the main keys and buttons. How to play keeps the full list.
2. The Game Shelf card shows gameplay (BC, 2026-11-17: picked from three options).
3. Play, then a slot, leads to a new How do you want to play screen. Continue goes straight there for the slot in use. B goes back to the title card.

## v0.6.0 "Flow" (2026-11-17)

BC, 2026-11-17: "a more chill game where i can pass freely and move around the field ... fun on offense, be the beautiful game with cool dribbling and through passes to players moving forward to scoring positions ... more arcade than realistic." BC picked: feel rework first, a skill move button, automatic runs plus a through ball button and a soft, chill defense.

- Shipped: skill move button (Flick, Step-over, Roulette), through ball button, forward runs, chill defense on the computer side, closer ball control, crisper passes, Thru and Skill touch buttons, new controls in How to play, the start screen and the game page. The computer plays through balls, runs and skill moves too.
- Shipped: music starts on the first press anywhere. Since v0.4.0 the start screen stayed silent until a slot was picked, and `tests/audio_test.py` failed on the v0.4.0 build too.
- Shipped: How to play is a full-screen panel that scrolls (the stick and D-pad scroll it). Its text ran off the screen with Larger text.
- New `tests/flow_check.gd` (prints `FLOW check ok`). `tests/web_test.py` and `tests/qol_test.py` pick a slot after Play, as the v0.4.0 start screen asks. Both failed on v0.4.0 before this fix.

### Judgment calls in v0.6.0 (confirmed by BC 2026-11-19)

1. Version 0.6.0. League mode shipped back in v0.2.0, and BC's other chat shipped v0.5.0 (Release 7) while this was being built, so Flow sits on top of it as v0.6.0.
2. Buttons: Y through ball, X skill move (tackle without the ball), B shoot. X no longer shoots. Keyboard L through ball and I skill move. Touch Thru and Skill.
3. Skill move picks the move from the stick: forward Flick, sideways Step-over, none or back Roulette. One second cooldown. A tackle during a move always fails.
4. The move's name shows on screen for under a second.
5. Chill defense works on Easy, Normal and Hard. The Opponent setting still scales speed, tackling and shooting on top of it.
6. The computer uses the new through balls, runs and skill moves too, so the attract match on the start screen flows the same way.
7. Up to two runners at a time. Only forwards and attacking midfielders run. The player you control never runs by himself.
8. No offside, so runners can stay in behind.
9. The Game Shelf picture stays as BC picked it. Only the card text and update time changed.
10. Through ball and Skill move join Change controls as their own actions. X left Shoot so it can be Skill move.
11. Change controls names fixed to match play: Pass and switch (was Pass and tackle) and Shoot and tackle (was Shoot and slide). Pass never tackled and there is no slide.
12. How to play became a full-screen panel that scrolls. Its text ran off the screen with Larger text.

### Ideas from v0.6.0 (BC picks)

- Lob through ball: hold Through for a chipped ball over the defense.
- Call a run: press LB with the ball to send the nearest forward.
- One-two: pass and the receiver plays it straight back into space.
- Skill move trail: a soft light streak behind the ball during a move.

## v0.6.1 (2026-11-17)

- Fixed (BC, 2026-11-17: "neither load when selecting the play or settings option", APK and browser): the start screen was added to the HUD layer above `hud.root`, where the Save slots list and Settings live, so both opened behind it. The start screen now goes in `hud.root` first. Quit worked because it sits on the start screen.
- `tests/flow_check.gd` checks the slot list and Settings sit above the start screen. The browser suites read state, not pixels, so they passed with the panels hidden.

### Judgment calls in v0.6.1 (confirmed by BC 2026-11-19)

1. Shipped as a quick fix on its own. The new icon comes in the next release.

## v0.7.0 (2026-11-18, Back at the top and both orientations)

### Judgment calls in v0.7.0 (confirmed by BC 2026-11-19)

1. The full time card keeps Back to league, Play again and Title in a row. It is a result card, not a menu (same call as Tiny Titans Football).
2. Upright, the camera rises to 34 yards and moves in to 18. It shows both sidelines and about 32 yards of the length, so the goals come into view as the ball nears them. BC to judge on a phone.
3. Upright, the touch buttons keep their landscape spots in the lower right corner. They fit a 720 wide screen.
4. How to play hides the scoreboard, the Menu button and the Menu row while it is open, so its Back at the top left sits clear.
5. Back keeps its own height when a long panel title wraps to two lines.
6. The APK turns with the phone but follows Android's rotation lock (fullUser), as in the pilot.
7. Version 0.7.0, a minor: new layouts and a new camera (G6.11).

## v0.6.2 (2026-11-17)

- New icon (BC, 2026-11-17: "I love the idea of headphones on a soccer ball, but we need a higher quality image", "use meshy or any other source"). A real 3D model of a ball wearing headphones, rendered at 2048 with soft light and shadows on the sunset pitch. BC picked Mint from three headphone colors (Coral, Violet, Mint).
- New `tools/icon_render/` (three.js in headless Chrome) and a new `tools/make_icon_master.py`.

### Judgment calls in v0.6.2 (confirmed by BC 2026-11-19)

1. Built the model in code with three.js instead of Meshy. No Meshy connection is set up in this workspace, and a code model can be rerendered in any color or angle.
2. The ball uses the classic 12 black pentagons and 20 white hexagons with thin seams. The headphones have a cream band with a coral pad, mint cups, navy cushions and a coral ring on each cup.
3. The sunset sky and striped pitch from the old icon stay behind the ball, with a soft glow and a shadow on the grass.
4. The Game Shelf picture stays as BC picked it. Only the game page icon, the Android icon and the browser tab icon changed.
