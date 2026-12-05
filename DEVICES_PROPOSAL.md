# The devices: making them the focus

Status: agreed with the author on 2026-11-30, nothing implemented yet. Replaces `STAGE1_PROPOSAL.md` 3.2 ("The device is
scaffolding"), which is dropped.

## The goal

The game is about what the player gets that he could never get on his own. The devices are how he gets it, so they
have to be the focus of the key scenes, not a line of setup before them. Three complaints to fix:

- Too little device use in scenes, above all in key and story scenes.
- The devices feel samey, and the text mixes them up.
- They feel secondary.

## Where things stood (2026-11-30)

- Only 13 of 69 written Stage 1 quest scene files use a device: main 5/26, mom 7/20, sister 1/23. Even `the_veil.twee`
  and `the_anchor.twee` never switch one on. Stage 0 uses it far more (mom 8/14, sister 6/11).
- When a device is used it is mostly one sentence ("I press the button on the gray box"), then her reaction. The
  Calendar is the exception (coil whine, pupils, nosebleed, a logged spike) and the strongest device moment in the game.
- Almost every device has a blue light, the same SVG style, the same calibration screen, the same pulse color.
- 17 contradictions in the text (list at the end).

## How the device works on people (the rule for every scene)

The device **changes** people; it does not have to keep running to keep them that way. The more it has influenced
someone, the less it is needed for what she already is. It is needed again for every step that lies **above her
current limit**, and without it she would never have reached her current limit in the first place. So:

- A scene that moves her further (a milestone, a first time, a new kind of yes) uses the device, and the writing shows
  it doing the work.
- A scene that repeats something she has already done (the routine handjob, the morning coffee, a task stage she has
  done before) does not need it, and should not pretend to.
- "No device" moments stay rare and earned (Booze Night, No stimulus, Not Enough). They show how far the device has
  already moved her, not that it was never needed.

The same goes for the vent unit: after the heist (The Morning After) its effect fades a little every day, but the
changes it made stay. The staff do not snap back; they drift.

## The device bible

Colour language: **blue is what he sells, crimson is what he keeps.** The in-world light of each device is also the
colour of its screen pulse.

| Device | Form and controls | What it does | How it feels | Cost and tell | Screen effect |
|---|---|---|---|---|---|
| **Original** (`valenx`, `$company.prototype.name`) | A black box the size of a phone with one round dial, mirrored in a phone app so he can turn it without touching the box; the app's profiles choose what the dial pushes. No sliders. A ring that glows crimson when it is on. | Reads the one person it is attuned to and keeps retuning its own calibration to steer her toward more willing. The strongest. | Warm in his palm, silent. (Stage 0 prototype: a faint hum, physical dials.) | Charge, her Resistance; a headache or a short temper the next day. | Crimson heartbeat, crimson tendrils (darker than today's `#ff6479`). |
| **Vent unit** (`$company.vent`) | The same technology at full strength, behind a ceiling grille. Three crimson points. Sits in the far corner: the player's desk is the one spot it cannot reach. | Everyone in the office, all day, at the level he sets. | "Like walking past a bakery." | Staff morale (the drain, exists). | None, it is ambient. Possibly a faint crimson vignette at the desk. |
| **Official** (`valenxOfficial`) | A white box about the size of a hardcover book, one blue light. A wrist band with sensors for demos. Firmware-locked at about a third of the original. | Takes the edge off. Clients love it. | Clinical, a soft click. | Visibly limited ("this one only goes so high"). | Pale blue, a flat even beat like a metronome, no tendrils. |
| **Veil** (`valenxVeil`) | Ceiling emitters. In-house: a disk the size of a dinner plate with eight emitters. Client units come in disguised housings (a router at the gym, a smoke detector, a white box over the pie case), so the different looks are a feature. | One mood for a whole room. It cannot single anyone out, and the room has to be mapped first. It does **not** amplify (that is the Catalyst). | The air before rain, a warm hand on the back of the neck. | It hits everyone in the room, him too. The diner accident: too much of the same mood for one man. | Amber haze breathing in from every edge at once; fog instead of tendrils. |
| **Catalyst** (`valenxCatalyst`) | A gray box a little smaller than a paperback. Standby green, active **violet** (was amber). | Amplifies one trait that is already there, in one person per press. It cannot create a new desire. | It builds. | About half its charge per press. | Violet; the beat speeds up as it builds; tendrils that branch and bloom. |
| **Anchor** (`valenxAnchor`) | The size of a deck of cards: a coil, one button, one spoken sentence. | Plants one belief. **Once a week** (no longer two uses in all of Stage 1). | Coil whine, then silence. | The whole charge, a nosebleed, a spike in the log. | One white flash and a crimson ring, then the screen goes completely still; a single thick tendril. |

The Anchor change touches its data (`maxUses: 2`, `uses` → a weekly cooldown), `setup.useDevice`, the description in
Define Company, the project and The Anchor scene ("two bursts before it cooks"), the help page and the spike logic
Ethan reads. The spikes stay.

## What was agreed

- **Fix the 17 mix-ups** against the bible (list below).
- **Pulse and tendrils per device**: colours and beat shapes from the table, crimson as the default. `setup.devicePulse`
  already takes a colour; beat shapes and haze instead of tendrils extend it. `<<UseQuestDevice>>` picks the device's
  look from the quest device key.
- **More device use in scenes, through stronger writing.** No choices in scenes (no dial or "turn it off" options), no
  sputtering mid-scene (the quest's required charge is the cost). Retrofit the Stage 1 scenes where the story moves
  someone past her limit and no device is used yet, at least:
  The Veil, First Real Sale, The Gym Dinner, Morale, The Introduction, The Retail Pitch, The Supplier, Night Shift;
  sister: Souvenirs, What Are We, Two Towns Over (check each against the rule above). Device moments get the Calendar
  treatment: what he does, what the device does (it reads her and retunes), what it costs, what he sees change.
- **The inner voice**: he checks the device the way people check a phone, and keeps his own count of what it got him.
  Shown in what he does, not spelled out.
- **A device log** inside the existing device dialog (no new CMD panel): every use with day, target, impact and scene,
  totals per person ("uses on mom: 23"). It also sets up Ethan finding the spikes.
- **Very few "without" scenes** (one or two at most): he does not have it, and someone treats him the way people did
  before the device. Short.
- **Mechanics per device (D)**:
  - Calibration per device: the original keeps the current minigame; the Veil maps a room (a place, not a person); the
    Catalyst picks which trait to amplify per person, and scenes read that pick; the Anchor picks the belief from a few
    sentences.
  - A device on tasks: a per-task toggle in the scheduler ("under the original"): bigger effects, charge every run,
    her Resistance rises.
  - Veil sites: installed Veils (gym, diner, lecture hall) as a short list in the device dialog, each with a small
    passive effect and a hook for the side lines.

## The readout (agreed 2026-11-30)

The original reads the person it is attuned to (reading rooms was the prototype before the game) and keeps retuning its
own calibration to steer her toward more willing; the readout shows that happening. It hangs off `<<UseQuestDevice>>`,
which every device scene already calls, and reads the quest's device data (target, impact, calibration quality) and her
stats, so existing scenes get it without edits. A scene only adds something where it wants its own label (the trait
the Catalyst amplifies, the Anchor's sentence). Each device shows it its own way: the original its retuning toward her,
the Official a bar that stops at the firmware limit, the Veil the room's mood, the Catalyst one named trait, the Anchor
its sentence.

## Order

1. Bible into CLAUDE.md ("The device"), fix the 17 mix-ups, the Anchor once a week. **Done 2026-11-30.**
2. Pulse and tendrils per device, crimson default. **Done 2026-11-30** (`setup.deviceLooks`).
3. Device log in the device dialog. **Done 2026-11-30** (`$company.deviceLog`, `$company.deviceUses`; dev links for the
   pulse of each device in Dev Caption, "Device look").
4. Retrofit the scenes (stronger writing), the inner voice, the one or two "without" scenes; the vent fading after The
   Morning After. **Retrofit done 2026-11-30/12-01:** Gym Dinner, Souvenirs, The Veil (vent unit on High), Morale (Veil),
   Retail Pitch (Veil), Night Shift 2 (original, offered branch), What Are We, Two Towns Over (both with a quest device
   field). No device on purpose, inner voice only: First Real Sale, The Introduction, The Supplier (phone calls, nobody
   pushed). Branch-only uses go through `setup.useDeviceOnce` (no double charge on reload).
   **Second pass 2026-12-05** (the device in each scene picked for what the scene needs): quest device fields added to
   Caught, Flirt Duty, Not Enough (the guilt nudge, now a real use), After Hours (Catalyst, her sense of duty), The Rooftop,
   Be Nice to Brian, Send Me Something, It Makes A Difference, Everything (the Catalyst was narrated but never charged),
   The Diner Incident (calming her afterwards), Face of the Project, and in Stage 0 Landlord Expansion Request (the
   prototype reads him) and Family Landlord Help. The vent unit, no charge: Too Much Work 3 (the box on the table only
   reads, the vent does the work; also fixes the red/blue ring), Profit Party, The Anchor, The Debrief. The in-house Veil:
   Gym Meeting. Only when the original is calibrated for her (setup.useDeviceOnce): The Walk (sister branch), The Uniform.
   "Without", on purpose: Morning After 4 (the original stays in his coat at home). The Crawl stays without a device
   (author's call). Still open: the vent fading after The Morning After.
5. Calibration variants, the task toggle, Veil sites.
6. The readout.

## The mix-ups to fix (audit of 2026-11-30, paths under dev/)

1. Where the vent is. Correct (the far corner, his desk out of reach): `quests/main/stage1/finishing_renovations.twee:12,24`,
   `events/micro_events/brian_desk_vent.twee:12`. Wrong ("above my desk"): `quests/main/stage1/the_crack.twee:32`,
   `quests/main/stage1/morning_after.twee:78,199,243`.
2. The vent hum: "the hum is just the air" (`the_late_night.twee:22`) vs. the unit humming
   (`official_product_meeting.twee:130`, `activities/activity_shower.twee:48`, `retail_pitch.twee:85`).
3. The vent called by the original's name: `official_product_meeting.twee:130`,
   `help_dialog/pages/company/help_company_devices.twee:35`, `locations/company/cmd/cmd_other.twee:191`. The original
   itself is in his pocket or a drawer (`official_product_meeting.twee:5`, `the_crawl.twee:72`, `night_shift_2.twee:137`).
4. The vent called a low-power Veil that amplifies (`low_morale.twee:95`): an in-world lie (:105), but fix the
   "amplifies" part.
5. The Veil given the Catalyst's effect: `diner_incident.twee:194`, `the_supplier.twee:20`.
6. Veil strength: "so easy to agree with anything" at a gentle setting (`the_late_night.twee:127`) vs. the weaker device.
7. Veil form factor in six versions (`the_late_night.twee:15`, `first_real_sale.twee:42`, `diner_incident.twee:70,73`,
   `locations/gym.twee:5`, `system/defines/define_projects.twee:204`, `retail_pitch.twee:23`) and two vs. eight
   emitters (`morning_after.twee:317`): settle as in-house disk plus disguised client housings.
8. Veil pitch: the project says "so her clients say yes a little faster" (`define_projects.twee:179`), the scene says it
   doesn't (`first_real_sale.twee:53-54`).
9. Catalyst "calibrated to exactly one person" (`quests/sister/stage1/everything.twee:12`) vs. two targets in one night:
   make it "one person per press".
10. Catalyst cover story vs. CMD project text (`profit_party.twee:43,67`, `define_projects.twee:258`): the cover is
    intended, keep, but check the CMD text says what the player knows.
11. Official form factor: hardcover box (`test_session_request.twee:7`) vs. "smoke detector"
    (`tasks/sister/task_sister_socials_0.twee:50`) and palm-sized (`task_sister_socials_1.twee:13,22`), "boxes for
    ceilings" (:17).
12. Official "on my wrist" (`define_tasks.twee`, report line of Product Demos 0) vs. band on the wrist, box on the table
    (`task_intro_product_demos.twee:13,54`, `task_mom_product_demos_0.twee:20`).
13. How the original is controlled: dials (`the_helpful_son_2.twee:25`, `night_visit.twee:40`, `morning_after.twee:371`)
    vs. phone sliders (`test_session_request.twee:87`, `ceo_struggles.twee:45`), mixed in one spot
    (`the_briefing.twee:136-137`). Stage 1 is the one dial in the phone app.
14. A dial on the Anchor (`the_calendar.twee:141`); it only has a button.
15. Near-identical Catalyst passages in Catalyst Night and Everything (`catalyst_night.twee:76,111,229`,
    `everything.twee:41,43,419`): rewrite one of each pair.
16. The Catalyst's light: amber (`catalyst_night.twee:37,76`, `everything.twee:67`) becomes violet.
17. Blue lights everywhere: the original's ring (`too_much_work_3.twee:22`) and the vent's points
    (`finishing_renovations.twee:7,40`) become crimson; the Official stays blue.
