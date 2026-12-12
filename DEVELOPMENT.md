# F1 Racing Game + Earth B&B town — Development Notes

Status: **v0.13.0**. A 3D browser game: Grand Prix racing (realistic and crazy modes), an open-world town you start in
(shops, homes, an Aetherfall fight arena, a stadium, four sport arenas), a phone with messaging/takeout/Earth B&B/sports/career apps,
accounts and saves, and a shared world server. Everything is TypeScript with a custom WebGL2 renderer and pure-TS physics.

## Run it

```
npm install          # dev dependencies only (esbuild, typescript, tsx, playwright-core)
npm start            # http://localhost:8083 (bundles on each request); the /ws relay and /world server are part of it
npm run build        # typecheck + production bundle in dist/
npm test             # unit tests (tsx --test tests/*.test.ts)
npm run e2e          # race lobby, driving, pit stops, series (real Chrome, software WebGL)
npm run e2e:mp       # two Chrome windows: room codes, shared mods, remote cars, results
npm run e2e:watch    # the classic Watch mode: grandstand, bets, vendor shift, home editor
npm run e2e:world    # shared world server: channels, phone numbers, visiting homes
npm run e2e:social   # messaging, friends, visiting
npm run e2e:town     # walking the town, shops, realty, doors
npm run e2e:auth     # accounts, sign-in on another device, save files
npm run e2e:bnb      # Earth B&B hosting and renting
npm run e2e:arena    # Aetherfall: lobby, fights, results
npm run e2e:chat     # phone chat, group chats, bots
npm run e2e:sports   # Sports Center app, odds, parlays, TV channel
npm run e2e:venues   # sport arenas in the town: watch live, play each sport
```

URL switches (used by tests): `?lobby` opens the race setup screen instead of the town, `?autostart` starts a race directly,
`?localworld` forces the offline local world, `?scale=0.5` lowers the resolution.

## How the game starts

The game opens in the **town** (`Game` calls `watch.openTown()`). Esc in a race returns to the town. The race setup screen
(circuit, laps, bots, rooms) is reached from the stadium or with `?lobby`. The classic Watch menu (grandstand, takeout)
is still there (`WatchMode.openMenu()`). New players start with $300 and **no home**: buy one at the realty office.

## Systems

- **Racing** (`src/physics`, `src/game`, `src/ai`, `src/tracks`): per-wheel tyre model, damage, pit stops, 4 circuits, bots, championships, spectating.
  Online rooms of 2-4 players use `scripts/rooms.mjs` and `scripts/relay.mjs` (client-authoritative, see v0.7 below).
- **Town + Watch** (`src/watch`): walker, shops (hunger/energy needs affect grip), properties with furniture editor, Earth B&B hosting/renting,
  takeout, Live TV Ticket (Sports Center on TVs and the phone), Ad-Free Pass, unskippable video ads (`src/ui/adPlayer.ts`).
- **Shared world server** (`src/server`, `scripts/world.mjs`, WebSocket `/world`): race channels with betting, commentary,
  phone numbers and addresses, texting, friends, group chats (iMessage-style), scripted persona bots (`src/server/bots.ts`, not an LLM unless
  a `brainHook` is plugged in), accounts and server-side save copies (`src/server/social.ts`), Aetherfall arena rooms (`src/arena/room.ts`).
  If the server is unreachable the **offline local world** (`WorldClient.useLocal`) provides channels and a local phone.
- **Aetherfall arena** (`src/arena`): melee/ranged arena combat with weapons, armour, emotes, tiers. Rings are gated by arena form (see Careers).
- **Sports** (`src/sports`): a deterministic shared league (`league.ts`: seasons, 14 rounds, 3-minute games, odds, bets/parlays settled against the league clock).
  Each sport has a playable engine (`playBasketball/Soccer/Football/Baseball.ts`) used two ways: **you play it** in the arena (P key, prizes $300-$400), or
  **bots play it live** (`live.ts`): the same engines run with bots on both teams and a `fate` function from the league decides how many points each side may score
  at any moment, so everyone sees the same score and the same game. Rules in the engines: basketball dunks/blocks/fouls/free throws/shot clock;
  soccer fouls/cards/free kicks/penalties/throw-ins/corners/goal kicks; football FG/XP/punts/kickoffs/fumbles/flags/4th-down choice;
  baseball pitch types/HBP/errors/steals/fielders. Scores are scaled down (about 34 basketball points, 9 football, 3 baseball innings) so bots can play at real speed.
  `scene.ts` choreography is the fallback for finished games. The same live engine feeds the arenas (`venueMode.ts`), the TV channel and the phone canvas (`sportsViz.ts`).
- **Careers** (`src/watch/career.ts`, phone *Career* app): racing and arena careers with 15 teams in three divisions. You start as a Division 3 free agent.
  Contracts pay a salary per event plus win/podium bonuses, run a set number of events and can be bought out (35% of the remaining salary). Form rating moves with results;
  40 unlocks Division 2 teams, 70 Division 1. Contracted racers face bots of the division's skill and earn division prize multipliers (1x / 1.5x / 2.2x).
  Arena fights pay salary and bonus; the Veterans' Cage needs form 40 and the Champions' Sands 70. Stored in `SaveData.career` (older saves load as rookies).

## Saves and compatibility

`SaveData` (`src/watch/save.ts`, localStorage key `f1game.watch.save.v2`, copied to the server for signed-in accounts) is sanitised on load (`sane`).
New optional fields (like `career`) get defaults, so older saves keep working. A v1 save is migrated.

## Trust model (honest limits)

- **The wallet is client-side.** Money, prizes, salaries, bets and rent payouts are computed in the browser and trusted. A modified client can cheat. Making this server-authoritative is the next big piece of work.
- Sports bets are settled client-side against the shared league clock. Rent payout can double-credit if a player has two connections.
- Racing rooms are client-authoritative (positions, laps).
- Bots chat from scripted personas. The offline fallback world has no other players.
- No human has play-tested the sports engines or the new rules; they are verified by unit tests and browser scripts only.
- Emotes are an emoji bubble plus basic body motion; arena visuals are original simple geometry, ads are generated animations.
- Soccer has no offside; football has no live kick returns.

## Verified

`npx tsc --noEmit`, `npm run build`, the unit tests and all `e2e:*` scripts listed above (software WebGL in the build sandbox, not a real GPU).

# Older notes (kept for reference)

## IMPORTANT deviation from the master prompt

The spec asks for Three.js, Vite and Rapier. The build environment had no network access, so none of
them could be installed or tested. Rather than ship untested code, this version uses:

- **Rendering:** a small dependency-free WebGL2 renderer (`src/engine/`) instead of Three.js.
- **Build/dev server:** esbuild + a tiny Node server (`scripts/`) instead of Vite. `npm start` serves on port 8083.
- **Physics:** the custom vehicle model (`src/physics/`) plus a custom wall-collision resolver. Rapier is not used.

The simulation (`src/physics`, `src/tracks`, `src/input`, `src/vehicles`, `src/cameras`, `src/core`) has no DOM or
renderer imports, so a Three.js port only has to replace `src/engine`, `src/world` and `src/game/game.ts`.

## v0.3 changes

- **Grip:** tyre peak friction raised ~45% (mu 2.55 front / 2.7 rear); brakes strengthened to match (about 5 g at speed).
- **Speed loss:** tyres lose up to 25% grip at 100 m/s (`tireModel.speedLoss`, grows with speed^1.5), so high-speed corners get loose.
- **Wear over time:** per-wheel wear (HUD shows 4 tyre bars). Slow with time, ~4x faster when sliding; a fully worn tyre has 40% less grip.
- **Durability:** wall impacts take durability by impact energy (`src/physics/damage.ts`). Front/rear hits damage the wings (less downforce), corners (less grip, steering pull) and, for hard hits, the engine (less power). At 0% the car is wrecked; press R to respawn and repair.
- **Lobby:** mode (Realistic/Crazy), laps (0 = practice), driver name, circuit/bots (coming) and 10 mods (`src/game/config.ts`). Esc returns to the lobby during a session. `?autostart` skips the lobby (used by e2e).
- Crazy mode = turbo + mega downforce + super grip + nitro (hold Shift) + reduced damage.

## v0.4 changes

- **Bots:** `src/ai/botDriver.ts`. Pedals and steering only (no state changes): looks ahead along the circuit, brakes for curvature using the current tyre condition, overtakes slower cars, never reverses, pits when tyres/damage are bad. Three skill levels. Lobby: 0–11 bots.
- **Race:** `src/game/race.ts` is a renderer-free simulation of a whole session (grid, 4 s countdown with cars held by a parking brake, laps, positions, finish, retirements, pit stops). Unit tests run complete races headless.
- **Circuits:** Prototype, Speedbowl (fast tri-oval), Alpine Pass (38 m elevation, hairpins), Harbour Run (narrow, close barriers). All original layouts. `tests/circuits.test.ts` checks closure, minimum radius, no self-overlap and a straight start/finish.
- **Pit lane:** asphalt strip beside the start straight with 12 boxes (yellow) and garages where there is room. Stop in any box: tyres are replaced (2.4 s) and damage repaired (more damage = longer). Pit speed limit 80 km/h is shown as a warning, not enforced.
- **Crash physics:** car-to-car rigid-body collisions (`src/physics/carCollision.ts`: SAT contact, mass and yaw-inertia impulse, friction) with damage to both cars. The "Ghost cars" mod turns them off. Wrecked bots retire and stay on track as obstacles.
- **HUD:** timing tower, lap/position/lap-time strip, countdown lights, pit-stop timer, results table.
- **Mods** (lobby): super grip, slippery track, turbo, mega downforce, fast/no tyre wear, fragile/unbreakable, nitro, ghost cars. Crazy mode bundles turbo + downforce + grip + nitro.

## v0.5: spectating

- After the player takes the flag, an autopilot cruises the player's car and the camera follows the next car to finish (auto), the driving HUD is hidden and the timing tower stays. Left/Right/Tab switch car, Space returns to auto-follow, 1-4 change camera, Enter opens the results (they also open automatically 2.5 s after the last car finishes).

## v0.6: championship mode

- Lobby "Series" slider (2-8 races) + "Race laps". Starts with a free practice (no bots, no countdown) on the selected circuit; press Enter to start that round's race with your bots; after the results (race table plus championship table, F1 points 25-18-15-12-10-8-6-4-2-1) the button goes to the next circuit's practice. The last round shows final standings. Esc leaves the series. Logic: `src/game/series.ts` (pure, unit-tested); flow: `Game.startSeries/startSeriesPractice/startSeriesRace/resultsClosed`.
- Each practice/race is a fresh `Race`, so tyres and damage reset every session. Standings are kept in memory only (no save between page loads).

## v0.7: online multiplayer (2-4 players, room codes)

**How to play:** the host runs `npm start` (or `npm run preview` for the built game); the relay is part of that server at `ws://<host>:8083/ws`. Player 1 opens the lobby and presses *Create room*; the lobby shows a 5-letter code. Other players open the same address (`http://<host-ip>:8083`, same network or a forwarded port), type the code and press *Join*. Only the host can change the mode, circuit, laps and mods and press Start; guests see the same settings live (their controls are locked). Bots (0-6) work online too (below). The *Series* slider (2-8 races) also works online (below).

**Mods are identical for everyone** by construction, in three layers: (1) the server holds the one room config and sanitises it (`sanitizeConfig`); guests cannot change it; (2) every player is sent the same config in the `start` message; (3) after applying it each client reports a fingerprint of what it *actually applied* (circuit, laps, effective mods, and the real grip/power/downforce/wear/damage scales on the car, `appliedHash`). The server releases the countdown (`ready`) only if all fingerprints match, otherwise it cancels (`abort`).

**Architecture**
- `scripts/rooms.mjs`: room logic, no sockets (create/join/config/start/applied/state/lobby/leave; host hand-over; max 4; version check).
- `scripts/relay.mjs`: dependency-free WebSocket (RFC 6455) endpoint attached to the dev server by `attachRelay(server)`.
- `src/net/protocol.ts` / `client.ts`: message types and a thin WebSocket client.
- `Race` has an optional `NetSetup`: each player index is a grid slot, other players' cars are *remote puppets* (`Racer.remote`).
- Each client simulates **only its own car** and sends its state ~30 Hz (pose, velocity, damage, lap progress, finish time). Puppets are dead-reckoned from the last message and eased towards it.
- Collisions: each client resolves contact between its own car and a puppet, applying impulse and damage to its own car only (the puppet is restored). The other client does the same from its side, so both cars react.
- A race starts frozen ("WAITING FOR PLAYERS"); the countdown begins at `ready`. Leaving to the lobby (Esc) or disconnecting retires that car for the others, so the race can still end. After the results everyone returns to the same room.

**Online championship:** the host sets *Series* and *Start series*. Each practice and race is one server `start` (the host may start the next session while one is still open; the server accepts `session {circuit, laps}` from the host only and validates it). Every client keeps its own identical `Series` from the sessions it receives and records the race result itself, so the championship tables match (checked in e2e). Host Enter in practice starts the race for everybody; after each race only the host's button moves on (guests see "WAITING FOR HOST"). The final results button, Esc or a disconnect-free leave by any player ends the series for everybody (`seriesEnd`). Nobody can join while a championship is running. Limits: if the host disconnects mid-series the new host's UI is not re-synced (use Esc to end); a player who leaves scores nothing afterwards; tested with 2 players only.

**Online bots:** the host's client simulates the bots (real `BotDriver`s, full collisions with the host's car) and sends each bot's state like a player's (`state` with `bot: index`); other clients show them as puppets and collide with them on their own car. Bot count and skill are part of the shared room config and of the applied-settings fingerprint. If the host disconnects the bots stop (retired). Limits: bots react to the host's view of the other players (puppets, slightly delayed), so guests may see bot-vs-bot or bot-vs-other-guest contact that differs a little; max 6 bots online (message rate); only tested with 2 players.

**Limits (not hidden):**
- **Trust-based, client-authoritative:** a modified client can cheat (teleport, ignore damage, fake lap counts). Fine for friends, not for public play.
- Physics is not deterministic across clients; positions of other cars are approximate (dead-reckoning, ~30 Hz, typically within a few metres at speed over a good connection). Contact may feel slightly different on each screen.
- The countdown starts when each client receives `ready`, so start times differ by the network latency between clients and the server.
- Tested here: unit tests, a real-WebSocket integration test, and two Chrome windows on one machine through localhost with a simulated 25 ms delay only in the unit test. **Not tested** over a real network, across different computers, with 3-4 players in a browser, or on a phone.
- No server-side persistence, no spectators, no rejoin after disconnect, no text chat, no public matchmaking. For internet play the host must expose the port (or deploy `scripts/dev.mjs --dist` somewhere with WebSocket support).

## v0.9: strict pit limiter + animation, and Watch mode

**Pit stops.** The pit lane has a hard 80 km/h limit for every car (player and bots): inside the lane the car's throttle is cut, brakes are applied above 97 % of the limit and speed is clamped after each physics step, so it cannot be exceeded even with full throttle (unit-tested). The HUD shows `PIT LIMITER 80 km/h`. During the stop the car is jacked up, the four wheels come off and are carried away/in by crew, and a lollipop man signals stop/go (`src/game/pit.ts` `pitAnimation`, `src/world/pitCrew.ts`). Crew meshes are simple boxes.

**Watch mode** (lobby → *WATCH RACES*). An endless programme of 12-car, all-bot races (3 laps, rotating circuits) with a 25 s grid betting window. Money is saved in `localStorage` (key `f1game.watch.save.v1`).
- *Earning:* race normally (prize money by finishing position, paid on the flag in races with laps), work a 60 s vendor shift at the staff counter in the stands, or win bets.
- *Odds:* computed from running order, gap and remaining distance with a 10 % house margin, updated twice per second; betting closes when the leader starts the last lap; bets are refunded if everyone retires. **All bots have equal pace, so odds reflect position and grid slot only, not driver skill.**
- *Live:* third-person character walks the existing grandstand to a promenade with a burger stall, snack bar (mood), staff counter (vendor job) and betting booth. W/S/A/D, arrows turn, Shift runs, E interact, B bet list.
- *Home:* first-person apartment. Five homes (studio → mansion) and 14 furniture pieces. Tab opens the overhead editor (click to place, click to select/move, R rotate, X store, sell for 60 %, buy homes; furniture is carried over and stashed if it does not fit). A TV must be bought and placed; walk up and press E to cut to the broadcast. TV tiers: Tube (CRT look, low resolution, 2 channels, 1 commentator, basic graphics), HD (4 channels incl. timing wall and pit cam, 2 commentators, timing tower), 4K (6 channels incl. heli cam and telemetry, 3 commentators, full graphics). P opens the phone betting app.
- Commentary is generated from race events by fictional commentators (captions; V toggles browser speech synthesis, **untested by ear**). The phone UI is generic.
- Verified: 161 unit tests (odds, wallet, layout, vendor, commentary, session, walker), `npm run e2e:watch` 36 browser checks (walk, bet + payout flow, food, vendor pay, editor place/move/rotate/store, buy home, TV broadcast and channels, phone bet, persistence).
- **Not verified:** real-GPU frame rate; a human playing it; the bet *win* path in the browser (only unit-tested); commentary voice and audio.
- Limits: no NPC crowd interaction beyond scenery, no multiplayer in Watch mode, prize amounts and prices are untuned guesses.

## Controls

| Key | Action |
|---|---|
| W / Up | Throttle |
| S / Down | Brake (reverse when stopped) |
| A / D, Left / Right | Steer |
| E / Q | Shift up / down (manual gearbox) |
| T | Toggle automatic / manual gearbox |
| C or 1–4 | Camera: chase, cockpit, hood, TV |
| R | Recover car to track; Shift+R back to start |
| P | Pause; M mute; H hide help |

Gamepad and steering-wheel input modules exist but have **not** been tested on hardware.

## Architecture

- `src/core` math, fixed-step loop, seeded random.
- `src/physics` tyre model (combined slip, friction ellipse, load sensitivity), vehicle (per-wheel load, weight transfer,
  aero, differential, gearbox), surfaces, wall collision.
- `src/tracks` spline track with arc-length progress, offset and surface lookup; `circuits/prototype.ts` is the test circuit.
- `src/input` keyboard, gamepad, wheel, manager.
- `src/cameras` chase / cockpit / hood / TV rig.
- `src/engine` mat4, mesh builder, WebGL2 renderer.
- `src/world` circuit, scenery, sky and car meshes.
- `src/game` game loop (fixed 1/120 s step, interpolated rendering). `src/ui` HUD. `src/audio` procedural engine sound.
- `scripts/` build, dev server, browser e2e test. `tests/` unit tests.

Coordinates: x/y ground plane, z up, heading counter-clockwise. Wheel order FL, FR, RL, RR.

## What was verified

- `tsc --noEmit`, `npm run build` succeed.
- 161 unit tests pass (tyres, wear, damage, vehicle, track, circuits, wall and car collisions, bots, whole races on every circuit, pit stops, input, cameras, loop, matrices, mesh winding).
- 65 browser checks pass (lobby, circuit preview, 8-car race start, pit stop, plus all earlier driving checks) in real Chrome (software WebGL) on both `npm start` (port 8083) and the built `dist/` bundle:
  rendering, keyboard driving, steering, braking, gears, wall contact, camera switching, recover, no console errors.
- Measured: 0–100 km/h about 3.1 s, top speed about 320 km/h, scripted lap about 53 s without wall hits.
- Bugs found by testing and fixed: reverse engaging while sliding, reverse stuck on gravel, spins from over-large
  steering lock at speed, auto-shift on wheelspin, terrain normals not normalised.

## Known issues / not verified

- **Steering lock** is limited by available grip at speed. This is an input-range mapping, not a stability assist,
  but it is a judgement call against the "no assists" rule. Review it.
- Frame rate was only measured on software GL (about 10 fps); real GPU performance is untested.
- Engine audio is only tested for construction and no errors, not by ear.
- Gamepad / wheel untested on hardware. No human driving-feel evaluation yet.
- No skid marks or tyre smoke; damage is not shown visually on the cars (only in the HUD and handling).
- Bots are tuned by simulation only; no human has raced against them. Pack racing in tight places (first corners) can still cause crashes.
- Nitro is player-only. Bots do not use nitro.
- Multiplayer limits: see v0.7 above (trust-based, no rejoin, untested over a real network).
- Wall collisions are simplified corner impulses.
- Replays, weather, qualifying, car upgrades/setup: not started.

## Next

1. Milestone 2 per the master prompt.
2. Optional Three.js port isolated to `src/engine`, `src/world`, `src/game/game.ts`; optional Rapier for non-car bodies.
3. Tune handling with real-player feedback.

## Phase 2 — jobs (in progress)

Architecture (reusable for every industry):
- `src/jobs/sim.ts`: fixed-step (1/60 s) pure sims behind a `JobSim` interface, a registry (`registerJob`), 5-channel ternary `JobInput`, run-length recordings, `replay()`.
- `src/jobs/forklift.ts`: CONSTRUCTION — material yard forklift. Pallets are lifted because the forks are physically under them; loads spill if the mast is up and you drive/turn hard; crashes, stabs and crushed pallets are mistakes. Time limit 150 s.
- `src/jobs/mower.ts`: LANDSCAPING — ride-on mower on a real grid of grass cells; blades toggle with Space; flower beds, sprinklers, trees and a pond are obstacles/mistakes. `src/jobs/catalog.ts` lists jobs per industry. View in `src/watch/jobMower.ts`.
- `src/jobs/baggage.ts`: AIRLINE/AIRPORT — baggage tug with a really articulated towed cart (hitch latches physically, cart swings, jack-knife), speed limit, stands A/B/C beside aircraft. View in `src/watch/jobBaggage.ts`. New job views implement `JobView` (jobMode.ts).
- `src/jobs/kitchen.ts`: RESTAURANT — on foot, one item in your hands: crates, knife taps on the board, grill that really cooks/burns, plate built at the pass, tickets with patience, tables. View `src/watch/jobKitchen.ts`.
- `src/watch/jobMode.ts`: `JobClient` (3D drawing, key→input, recording, HUD). Entered from town buildings with `kind: 'job'` (Harbor Construction).
- Server (`Social.jobStart/jobFinish`): the server picks the seed, replays the recorded inputs through the same sim and credits `Account.earnings` (existing payout path) from ITS result; refuses runs faster than real time, caps pay per hour, keeps `Account.jobs` stats. Same code runs in the offline local world.
- Honest limits: a script could press keys (we replay inputs, we cannot tell a bot from a person); floating-point differences between engines could change a borderline replay (the server's result is the one that counts); only four jobs exist so far (forklift, lawn mowing, baggage tug, line cook).
- Tests: `tests/jobs.test.ts`, `tests/jobsServer.test.ts` (with a key-pressing bot in `tests/forkliftBot.ts`), `npm run e2e:jobs`.

### Housing, backyards and privacy (Phase 2)
- 13 backyard objects in `FURNITURE` (`outdoor: true`): swimming pool, hot tub, outdoor kitchen, grill, vegetable garden, basketball court, tennis court, playground, patio, fire pit, shed, garage, patio set. `canPlace` puts them only on plot land outside rooms (`fitsInYard`); indoor furniture stays indoors. The yard is walkable (`onPlot`) and has a sky. Visuals are simple built shapes; the courts/pool are decor, not playable.
- Privacy (server-authoritative, `Social.canEnter`): Public / Friends only / Private / Invite only per home, plus a friends list and per-home invites by phone number. Enforced on `visit` and on joining `home:` places; changing it evicts people who no longer qualify; non-public homes are hidden from the directory and B&B listings. Controls: phone → Earth B&B → Host tab. Tests: `tests/privacy.test.ts`, `npm run e2e:yards`.
- Limits: the world server trusts the client's furniture positions (it only validates kinds), a visitor's yard is the owner's saved plan, and there is no gameplay yet on the courts or pool.

### All twenty industries (v0.13)
Two shared engines carry the sixteen new jobs; each job is data (floor plan or map) plus a few rules, and each has its own workplace in the work district behind the second row of houses (y −92..−82, a path runs along its doors).
- `src/jobs/station.ts` + `stationJobs.ts` — CARRY-AND-PROCESS (on foot, one item in your hands): supermarket, hotel, hospital, school, automotive, electrical, plumbing, media/TV studio, entertainment (amusement-park concessions). Supplies hand out items; machines either run by themselves (and spoil if left in) or need tool-key taps; benches combine parts into a product; requests arrive at the places that asked, with patience; wrong things, spoiled things, dropping on the floor and customers giving up cost points. View: `src/watch/jobStation.ts`.
- `src/jobs/drive.ts` + `driveJobs.ts` — DRIVE-AND-WORK (a vehicle with momentum, lateral slip and collisions with buildings, rocks, trees, traffic, pedestrians, boats): delivery van, city bus, refuse truck, fire engine, police car, tractor, fishing boat. Shifts are lists of stops (stop and hold, hold in range, or keep moving along a strip), with prerequisites, deadlines (late = half, or "gets worse" for fires), moving targets (suspects), speed limits. View: `src/watch/jobDrive.ts`.
- Tests: `tests/jobs2.test.ts` — every request can be built from scratch with the supplies and machines; every stop can be worked; real keyboard-style driving finishes a van's depot stop and a whole tractor shift. `npm run e2e:jobs` opens all sixteen workplaces.
- Honest limits: these are compact versions of each industry (a ward, a garage, a bus route), not full simulations; the nine on-foot jobs share rules and differ in layout, items and chains; the vehicle jobs share one vehicle model; the "solvable" tests place the worker or vehicle at each step, so they prove the rules and chains work, not that a person finds them easy; the construction crane, airline flights between airports, player-owned businesses, schedules, uniforms and shared doors/containers are still not built. The server credits pay by replaying the recording through the same sim, like before.

### Threads & Treads: clothing and shoe store (v0.13)
- `src/watch/wardrobe.ts`: 10 hair styles, 10 tops, 7 bottoms, 12 hats, 6 glasses, 8 skin tones, 24 colours, and 26 shoes whose `speed` multiplies how fast you walk and run (0.95 flip-flops … 1.5 winged sandals). `src/watch/avatarLook.ts` draws a person from a look in standing, sitting and lying poses (every shoe has its own shape).
- The store (town building `threads`, panel `store`) is a fitting room: a side panel with a Shoe department and clothing tabs; things you do not own are tried on for free (you turn slowly so you can see yourself), BUY & WEAR charges your wallet once, the look and what you own are saved in your save (`wardrobe`, `look`). You can only wear what you own.
- Other players see your clothes: your look code rides along with your position (`lk`) and the server validates it against the catalog.
- Limits: speed shoes work in the open world only (walk/run in town, yards and homes); jobs and sports use their own movement. Walking speed is decided by the client (the world server does not check movement speed), and ownership is checked by your own save (like the emote shop), so a modified client could wear anything; the server only checks a look is made of real catalog items.

## v0.13.1 — the living town (server-persistent)

- **Career panel & uniforms**: the server sends a `career` message (level, xp, pay, hired) on hello and after each shift; the job panel shows it. Each of the 20 jobs has a uniform applied to your avatar while on shift (`src/watch/uniforms.ts`).
- **Harbor Tower**: forklift pallets delivered in verified shifts (max 8/shift) raise a shared tower (4 pallets per floor, 20 floors, then a new tower). State lives in `src/server/town.ts` and is saved with the accounts.
- **Real deliveries**: delivery shifts route to four real player homes (chosen by the shift seed); the home owners get a "SwiftPost" text.
- **Player-owned businesses**: buy a workplace (max 3 per player), set hiring on/off and an owner-funded worker bonus (0/10/20/30%), deposit/withdraw funds. The owner earns 15% of each worker's replay-verified pay, and the town pays a contract reward after 5 qualifying shifts.
- Tests: `tests/livingTown.test.ts`.

### Honest limits
- Business purchase price and fund deposits are deducted by the client wallet (same trust model as homes); the server refunds on refusal.
- Owner profit share is minted by the town, not taken from the worker's pay.
- The server replays recordings but cannot tell bots from people.
- Not built yet: construction crane job, flights between airports, shift schedules, training/qualifications beyond the interview, shared doors/containers.
