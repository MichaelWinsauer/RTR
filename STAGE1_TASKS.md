# Rise to Ruin: Stage 1 task plan

The task list for the rest of Stage 1, agreed with the author on 2026-11-24 after the first playthrough ("Too few tasks" in [STAGE1_TODO.md](STAGE1_TODO.md), section 7). Tasks are meant to be the main mechanic: every new one should be exciting to unlock, because it pushes the story, the company or a character forward and brings new pictures and scenes.

**Names:** this is a design doc, so it uses the default names and role labels. In the game every one of them is a variable.

---

## 1. Rules for every task

- **Stages open on her corruption stage *and* how often she has done the task.** Some stages also need a quest. Short form below: **st2 · 4×** = corruption stage 2 and done 4 times. Every stage brings its own clip(s), a POV passage and report lines.
- **Every new task opens with a short scene**: the quest that unlocks it, or a small one-off event. Then it shows up in the scheduler, with a `notify` on the quest.
- **Tasks are the main source of Exhibition in Stage 1.**
- **Exhibition is capped per stage**, like the player's corruption cap (`maxPath` in `setup.statDefs`): **40 in Stage 1**, 70 in Stage 2, 100 in Stage 3. Tasks can't max it early, and every new stage gives it room again.
- **Room to grow in the later stages**, without new stats: the Exhibition caps, the venue standing from [LATER_STAGES_VISION.md](LATER_STAGES_VISION.md) section 8 (`$venues`; Stage 1 tasks already raise it a little, from Stage 2 on it's the main axis), and how often she has done a task.
- **Private tasks with the player** only run when nobody else is around: after work hours with the staff gone, or in the meeting room while the other one isn't in it. The same act also unlocks as an interaction card. They are **primarily for the scenes**: small effects only (some corruption, Feelings toward the player), no mechanical bonuses for now.
- **No 1-AP tasks** unless it's a break or relaxing. The massage becomes 2 AP.
- **Who's in it** is listed for every task, so the POV passages and Feelings know who to cover.

---

## 2. Mom

| Task | Unlocks | Where | What it does | Stages | Leads to |
|---|---|---|---|---|---|
| **Secretary Work** *(exists)* | start | office | Project progress, Efficiency. No report entry | Outfit only: the clip changes with her corruption stage (blouse → the dress code → the silk he picked) | His own office (vision 6.2) |
| **Helping the landlord** *(exists)* | Stage 0 | the landlord's apartment. With the landlord | The rent deal: each visit lowers the rent | Rebuilt with the Landlord line, see 4b | The landlord's Saturdays |
| **Flirt Duty** *(exists)* | Flirt Duty | office. With Ethan, Brian, Darius | Staff Morale | New stage, **st2 · 8×**: she sits on the edge of their desks, and the staff start "needing help" on purpose | Staff "employee benefit" (vision 6.2) |
| **Client Consultant** *(exists)* | the boss order | the boss's tower. With the boss | Progress meetings while his prototype is built | Rebuilt with the Boss line, see 4b: the meetings, then On-site Support | The boss's Thursdays |
| **Client Lunch** *(new)* | The First Real Sale (phase 4), so **before** the Gym Dinner | off-site (steakhouse.jpg), report and POV only. With a client (a one-off extra per stage) | Reputation, a bonus on the next client project's reward, **Exhibition**, "clients" standing | 0 a proper lunch, she's good at it · 1 **st1 · 3×** a hand on her knee she doesn't move · 2 **st1 · 6×** the dress he picks, and she lets the client pick the wine and the topic · 3 **st2 · 4×** dessert in the client's car | Gets her ready for the Gym Dinner offer. Later the boss's network and the clients' "Kept" level |
| **Product Demos** *(new)* | **The Catalyst Night** (she's stage 2: "it doesn't matter if it's the box or me") | meeting room. With clients | Big sales progress on client projects, Reputation, Exhibition | 0 she wears the official unit and the clients watch it calm her · 1 **st2 · 3×** a client gets the dial · 2 **st3 · 3×** "a live demonstration": the meeting room table | Client entertainment in his own office (vision 6.2), the boss's Review |
| **Massage** *(exists, now 2 AP)* | CEO struggles | meeting room. With the player | Morale | Stages go on with her corruption stage, up to the version from The Crawl | |
| **Test Session** *(exists)* | Test Session Request | meeting room. With the player | **New:** raises the calibration quality of a device, a reason to keep doing it after "No stimulus" | Keeps its current stages, plus a stage-3 "test" where she asks for it without the device | |

---

## 3. Sister

| Task | Unlocks | Where | What it does | Stages | Leads to |
|---|---|---|---|---|---|
| **Office Work, Coffee Break** *(exist)* | start | office | as now | Outfit only, by corruption stage | |
| **Diner Shift** *(exists)* | Stage 0 | diner. With the manager, the regulars | Money | Rebuilt with the Manager line, see 4b | The diner's ladder |
| **Tutoring** *(exists)* | Stage 0 | home / college. With the prof, students | Money | Rebuilt with the Prof line, see 4b | The Mentorship program |
| **Socials** *(new)* | The First Real Sale: the marketing firm owner tells him "you need a face" | office, and the meeting room as a photo studio. Alone, later a photographer | Marketing progress, Reputation, **Exhibition** | 0 product shots, only her hands · 1 **st1 · 3×** her face becomes the brand, and the comments start · 2 **st2 · 4×** the gym-wear shoot for the gym chain · 3 **st3 · 3×** the outtakes she sends him first | Her losing her status in public (vision 1.5), the college's reputation |
| **Field Test** *(new)* | The Gym Meeting (phase 5) | **the gym (new location)**. With a trainer (a new regular) | Gym project progress (testing), Exhibition, gym standing. High energy cost | 0 a normal workout with a sensor on her wrist · 1 **st1 · 3×** the outfit he picked · 2 **st2 · 4×** the trainer "corrects her form" · 3 **st3 · 4×** a private session after closing (watched and handled, no sex) | The gym as a venue (vision 6.3), the trainer as its first regular |
| **Extra Friendly → Team Spirit** *(exists)* | Be Nice to Brian, then The Anchor | office. With Brian, later the employee the player picks | Staff Morale. Team Spirit: the player picks which employee she cheers up, each with his own lines | 0 lunch with them · 1 **st2 · 3×** she sits on their desk · 2 **st3 · 3×** "employee of the week": a private show in the meeting room | Staff "employee benefit" (vision 6.2) |
| **Front Desk** *(new)* | The Retail Pitch: clients come to the office now | office entrance. With visitors | Small Reputation and project reward bonus, report lines about visitors | 0 greeting people · 1 **st2 · 3×** the short skirt and the sign-in sheet · 2 **st3 · 3×** visitors who "wait" on the couch with her | Client entertainment (vision 6.2) |
| **Hostess** *(new)* | The Rooftop (if she went), otherwise The Retail Pitch | off-site, evenings (rooftop.jpg, bar.jpg). With the investor and his circle | High Reputation, Exhibition, standing with the investor's circle | 0 coats and wine · 1 **st2 · 2×** the investor's friends · 2 **st3 · 2×** the club, which leads straight into the Night Shift | The supplier's club as a venue |

---

## 4. Both

| Task | Unlocks | Where | What it does | Stages | Leads to |
|---|---|---|---|---|---|
| **Client Evening** *(new)* | The Calendar + Everything (both at stage 3), after The Supplier, and after Rehearsal if he offered them. The Night Shift then waits for three Client Evenings, and the Night Shift ends the task (`setup.lockTask`): after the back seat its POVs would no longer be true | off-site, the bar, then the club. Mom and Sister together, with clients | A lot of money and Reputation. Report and POV only | 0 drinks with a client, the two of them pretending not to notice what the other one does · 1 **2×** the club's private room. This is the setup mom was missing before the Night Shift | "Mother and daughter on the same shift" beats at every venue |

---

## 4b. The side lines (agreed with the author on 2026-12-02, built)

Replaces the side-line rows above. What changed against [STAGE1_PROPOSAL.md](STAGE1_PROPOSAL.md) section 7: Card Night is dropped for now (the three friends are introduced on the walk), the uniform is a quest that moves the diner shift on (not a task), the prof line gets three tasks for the sister, and the boss line gets the meetings, the support and the test. Every task below has a POV passage per stage, and where a stage has several report lines, each line is a version of its POV ("Task variants" in `define_tasks.twee`).

### Mom

| Line | Task | Stage | Opens with | What happens |
|---|---|---|---|---|
| Landlord | **Helping the landlord** | 0 | the rent deal mail | Cleaning, cooking or keeping him company (three versions). |
| | | 1 | The Helpers (4 visits) + her corruption stage 1 + 3 runs | The same help, easier between them: his laundry, teaching him to cook, staying until his show ends. |
| | **Groceries with the landlord** | 0 | The Review | The shop, him on her arm. The player can run into them there (micro event 54). |
| | **A Walk with the landlord** | 0 | The Walk | Off-site, the park and the pharmacy; his three friends on the bench by the pond. |
| Boss | **Client Consultant** | 0 | the boss order (project start) | Progress meetings at his office. The prototype project only finishes after 3 of them (`taskRuns`). Ends with the project. Below the handover: his comments, at most a hand on her shoulder. |
| | **On-site Support** | 0 | the support project (after The Handover) | She shows him how to use the unit, and talks. |
| | | 1 | Floor Six + 2 runs | She trains the woman who has her old desk. |
| | | 2 | The Support Review + her corruption stage 1 + 3 runs | He tests the unit on her. Her heavy breathing and red face are all that happens: her fear of him and the test sessions with the player do it, not his weak unit. The first hint that her chemistry matters more than the dial (why drugs matter later). On him the device does nothing visible: he has corrupted himself so far there is nothing left to push. |
| | *Status calls* (micro event 56) | | after her first support run | He calls her at home in the evening for a "status update". |
| Manager | none | | | Cover Shift stays a one-off (quest). |
| Prof | none | | | The Guest Lecture stays a one-off (quest). |

### Sister

| Line | Task | Stage | Opens with | What happens |
|---|---|---|---|---|
| Landlord | the same three tasks as mom | | | Same stages and gates, her voice. |
| Manager | **Diner Shift** | 0 | Stage 0 | The counter. |
| | | 1 | The Regulars + 3 runs | Her tables: the crew, the trucker, the old regular (three versions). |
| | | 2 | Sales Report + her corruption stage 1 + 3 runs | She knows she is the draw. The shifts pay more (quest set). |
| | | 3 | The Uniform (a quest, not a task) + 3 runs | The new uniform. The shifts pay more again. |
| | **Closing Up** | 0 | a day after the Sales Report, evenings open (its own intro) | Cleaning the diner and its bathrooms after closing, the manager watching. The seed for The Closing Keys. |
| | *Three Shifts* | | the quest | At least 3 shifts a week, or a fine with the Monday bills. |
| Prof | **Study Group** | 0 | The Face of the Project (the evening after The Proposition) | Not much happens. |
| | | 1 | The List | One group of his troublesome students per session: the athletes, the STEM club, the outsiders (three versions). |
| | **Private Tutoring** | 0 | 3 runs on stage 1 (its own intro: she asks, he says yes) | One student from the list at home, one-on-one (three versions). Retires her old home tutoring. |
| | **Results with the prof** | 0 | The Pilot | Noon to afternoon, his office, the door open. He watches. The Fridays alone stay the Stage 2 doorway (The Dean's Visit). |

### The rules behind it

- **The landlord deal**: every visit (any of the three tasks) takes $250 off the next Monday rent; a week without any visit from either of them adds $1,250 to that week, once. No cap for now (task slots are the limit). Only one of them can be with him at a time (`exclusive: "landlord"`). The finance forecast shows the week as it stands.
- **The diner deal**: from Three Shifts on, fewer than 3 diner shifts in a week cost a $400 fine (category "Fines").
- **Weekdays only** in Stage 1: the landlord's Saturdays and the manager's weekend closing are Stage 2 doorways, and the weekend schedule comes with Stage 2.

---

## 5. Private tasks with the player

Each one is also an interaction card. Primarily for the scenes; their effects stay small (some corruption, Feelings toward the player).

| Task | Who | Unlocks | Where / when | Stages |
|---|---|---|---|---|
| **Lunch Break** *(new)* | Mom, the player | A Knock at Night (the handjob card exists) | meeting room, Noon, while the sister isn't in it | handjob · after The Crawl: blowjob · after The Calendar: sex |
| **Working Late** *(new)* | Mom, the player | The Crawl | his desk, Evening, staff gone | under the desk while he works · after the Catalyst Night: on the desk · **st3**: she leaves the door open (a risk if Ethan is still around, which fits his late nights) |
| **Overtime** *(new)* | Sister, the player | What Are We. **It also unlocks her Evening rows**: she starts staying late "to be near him" | office, Evening, staff gone | the Souvenirs level (handjob) · after Send Me Something: the show she sent him, live · after Everything: sex |
| **Photo Review** *(new)* | Sister, the player | Socials stage 1 + Send Me Something | meeting room | She shows him the shoot and the outtakes, then a private shoot just for him |

Left out on purpose: **Staff Meeting** (both of them with the player). Stage 2 at the earliest.

---

## 6. Systems this needs

- [x] **Stage gates on tasks**: a stage can require a corruption stage, a count and optionally a quest. *Built: `minCount`, `corruptionStage`, `quest` on a stage; the picker shows "Stage n/m" and what the next one waits for.*
- [x] **Exhibition caps per stage**: `maxPath` for `MomExhibition`/`SisterExhibition` (40 / 70 / 100). *Built: `stats.max.exhibition` is 40; the quest that starts Stage 2 raises it. The last offer level (Handed over) needs 35 now instead of 50, so it stays reachable.*
- [x] **Weekend and evening tasks**: *Decided while building: no weekend schedule for now (the whole scheduler repeats per weekday, a second weekend plan is a bigger change). Hostess runs on weekday evenings, the Client Evening at night; the Night rows open with it. The landlord's Saturdays come with the Landlord line and need the weekend plan then.*
- [x] **Off-site tasks**: no CCTV, report and POV only. *Built: locations 21 to 23 with `offsite: true`.*
- [x] **Privacy check for scheduling**: `private: "room"` / `"afterHours"`, checked in the scheduler and when the task starts.
- [x] **The sister's Evening rows**, opened by What Are We.
- [x] **Gym location**: location 20 (`Gym`, from the Residential Area after The Gym Meeting), its camera comes with the Field Test.
- [x] **Massage at 2 AP.**
- [x] **Test Session raises calibration quality** (+2 per session on the original, while it's calibrated for her).

---

Also built: `effects` on tasks and stages (one place for what a run does), task introductions (an event per new task, `<<EndTaskIntro>>`), tasks for two (`pair`), the **Report** badge in the picker (from the playtest notes), and the sister's "Ask her to take care of you" card (after What Are We).

## 7. Build order

Story order, starting with what fixes the playtest problems:
1. **Client Lunch** and **Socials**: the Exhibition source, before the first family offer.
2. **Overtime**, with the sister's Evening rows.
3. **Field Test**, together with the gym location.
4. **Lunch Break** and **Working Late**.
5. **Photo Review**, **Front Desk**, **Hostess**.
6. **Product Demos** (after the Catalyst Night), **Client Evening**.
7. New stages on the existing tasks (Flirt Duty, Massage, Test Session, Extra Friendly → Team Spirit, outfit-only stages).

The Landlord, Manager, Boss and Prof stages of the existing tasks are built (section 4b). Their quest scenes are still stubs (STAGE1_TODO.md, section 5).
