# Stage 1 flowcharts

How Stage 1 actually runs in the game: one chart per line (main, Mom, Sister, the four side lines), then the links between the lines, then everything at once. Rebuilt on 2026-12-03 from the quest data in `define_quests.twee` and the tasks in `define_tasks.twee` (`node tools/quest-audit.mjs --chain` prints the same chains as text). The plan behind them is [STAGE1_PROPOSAL.md](STAGE1_PROPOSAL.md), the side-line tasks are [STAGE1_TASKS.md](STAGE1_TASKS.md) 4b.

**To see them in VS Code:** install the extension "Markdown Preview Mermaid Support" (`bierner.markdown-mermaid`), then open the preview (`Ctrl+Shift+V`). GitHub and most Markdown viewers render them without anything extra.

**How to read them**

| Shape | Meaning |
|---|---|
| Rectangle | A quest scene that is written |
| Rectangle, dashed orange | A quest that exists as structure only: its scene is a `STAGE1-STUB` |
| Diamond | A player choice in the scene (the flag it sets in brackets) |
| Red diamond | A **family offer** (proposal 3.1): the plain price, or Mom or Sister instead. Locked until she is ready for the level |
| Hexagon | A corruption stage milestone: her bar is full and the scene advances her stage |
| Double-edged box | A task it unlocks or changes (Define Tasks) |
| Parallelogram | A gate from *another* line: it must be done (or reached) first |
| Stadium (pill) | A start, an end, or a hand-off |
| Solid arrow | The next quest. The label is its requirement |
| Dotted arrow | Optional, or a hand-off to a task or another line |

Day counts, counts and prices are the values in the game now, not fixed rules. "Offer level 2" means `setup.offerCorruptionMet(who, 2)` (Family offers in Define Quests): her corruption is high enough for that level of the family offer.

---

## 4. Main line

```mermaid
flowchart TD
  S0(["Stage 1 starts<br/>Finishing Renovations, Too Much Work 1 to 3<br/>the three mails answered, the staff hired"]):::done
  M1["It'll be official<br/>the official product, the Official unit"]
  G0[/"Prof: The Proposition<br/>the lecture hall idea"/]:::gate
  M2["4.2 The Veil<br/>team meeting, Ethan names it"]
  M3["4.3 The Late Night<br/>the vent off, you'll get your piece"]
  M4["4.4 The First Real Sale<br/>a phone call and the bar"]
  M5a["4.5a The Gym Meeting<br/>corporate talk, the router redesign"]
  G1[/"Mom: reached Was That Right?<br/>Mom offer level 2"/]:::gate
  F1{"4.5b The Gym Dinner<br/>who goes? (gymDinner)"}:::offer
  M6["4.6 Morale<br/>(dariusBroughtIn)"]
  G2[/"Manager: The Debrief<br/>the Veil is in the diner"/]:::gate
  M7["4.7 The Diner Incident<br/>her POV, the man at the counter<br/>my first night of reading about brain chemistry"]
  G3[/"Sister: Be Nice to Brian<br/>task done 3 times"/]:::gate
  M8["4.8 The Anchor<br/>built with Brian only"]
  M9["4.9 The Profit Party<br/>the Catalyst announced, Ethan gets 2 percent"]
  G4[/"Catalyst project done<br/>Mom and Sister both waiting, both bars full"/]:::gate
  M10["The Catalyst Night<br/>one event for both"]
  H10{{"Mom stage 2 Willing<br/>Sister stage 2 Devoted"}}:::milestone
  M11["4.10 The Crack<br/>Ethan tries the uncapped build"]
  M11b["The Access Log<br/>the wrong confrontation with Darius"]
  G5[/"Sister: reached The Rooftop<br/>Sister offer level 2"/]:::gate
  F2{"The Introduction<br/>the retail chain (retailIntro)"}:::offer
  M12["4.11 The Retail Pitch<br/>a guest account for Ethan (trustedEthan)<br/>the vault password into Mom's drawer"]
  G6[/"Boss: A Man He Knows<br/>Mom reached The Last Night, Sister reached Rehearsal<br/>both offer level 3"/]:::gate
  F3{"The Supplier<br/>his price (supplierOffered)"}:::offer
  G7[/"If offered: both Last Nights reached, Rehearsal done<br/>3 Client Evenings, the original calibrated for Mom<br/>always: Prof The Dean's Visit"/]:::gate
  M13["4.12 The Night Shift<br/>Night Shift 1 to 3, Ethan calls (answeredEthan)"]
  M14["4.13 The Morning After<br/>the heist, the vent gone, the investigation<br/>the lawyer and The Letter, the vow"]
  S2(["End of Stage 1<br/>company stage stays 1, Stage 2 is not built"]):::done

  S0 --> M1
  M1 -->|"boss prototype and diner analysis done"| M2
  G0 -->|"required"| M2
  M2 -->|"Veil project done"| M3
  M3 -->|"2 days, then her mail answered"| M4
  M4 -->|"3 days, then the gym mail answered"| M5a
  M5a -->|"2 days"| F1
  G1 -->|"required"| F1
  F1 -->|"send Mom: the full contract<br/>let him, or keep it light"| M6
  F1 -->|"go myself: 20 percent off"| M6
  M6 -->|"3 days after the dinner"| M7
  G2 -->|"required, plus 10 diner shifts<br/>and a shift that day"| M7
  M7 --> M8
  G3 -->|"required"| M8
  M8 -->|"account in the black"| M9
  M9 --> M10
  G4 -->|"required"| M10
  M10 --> H10
  H10 -->|"2 days"| M11
  M11 -->|"the next day"| M11b
  M11b -->|"2 days after the Crack"| F2
  G5 -->|"required"| F2
  F2 -->|"offer Sister as hostess:<br/>after The Rooftop"| M12
  F2 -->|"pay the broker"| M12
  F2 -->|"wait 14 days"| M12
  M12 -->|"2 days"| F3
  G6 -->|"required"| F3
  F3 -->|"offer them both"| M13
  F3 -->|"pay"| M13
  G7 -->|"required"| M13
  M13 -->|"the next morning"| M14
  M14 --> S2

  classDef done fill:#2c4a3e,stroke:#1cd88d,color:#fff
  classDef choice fill:#47306b,stroke:#b08bff,color:#fff
  classDef offer fill:#5a1f2a,stroke:#ff6479,color:#fff
  classDef milestone fill:#6b4100,stroke:#EAAF4C,color:#fff
  classDef gate fill:#2b2b2b,stroke:#999,color:#ddd,stroke-dasharray:4 3
```

---

## 5. Mom's line

```mermaid
flowchart TD
  S0(["Stage 0 done<br/>Business Relations, she is fired"]):::done
  A1["Being a CEO is hard...<br/>the massage"]
  T1[["Task: Private Attention (massage)"]]:::task
  A2["How's your new job?"]
  A3["Can you help me a little more?<br/>the test sessions"]
  T2[["Task: Test Session"]]:::task
  A4["No stimulus<br/>she undresses without the device"]
  A5["The Briefing and The Handover<br/>the braless silk, the boss's hands"]
  H1{{"Stage 1 Dutiful"}}:::milestone
  A6["A Knock at Night<br/>the handjob card"]
  A7["5.1 The Booze Night"]
  A8["5.2 Caught"]
  A9["5.3 Flirt Duty"]
  T3[["Task: Flirt Duty"]]:::task
  A10["5.4 Not Enough"]
  A11["5.5 The Silence<br/>a week, her cards locked"]
  A12["5.6 The Crawl<br/>the navy dress, coffee every morning"]
  A13["5.7 Was That Right?<br/>only if she was sent to the gym dinner"]
  G1[/"Main: The Catalyst Night"/]:::gate
  H2{{"Stage 2 Willing"}}:::milestone
  A14["5.9 The Calendar<br/>part two that night"]
  D1{"Her question<br/>(calendarChoice: truth or Anchor)"}:::choice
  H3{{"Stage 3 Complicit<br/>Whenever"}}:::milestone
  G2[/"Boss: The Arrangement<br/>he offered Mom"/]:::gate
  A15["5.10 After Hours<br/>ends at the boss's door"]
  G3[/"Main: The Supplier<br/>he offered them"/]:::gate
  A16["5.11 The Last Night"]
  E(["Main: The Night Shift, The Morning After"]):::done

  S0 -->|"3 days after Too Much Work"| A1
  A1 -.-> T1
  A1 -->|"3 days, a project completed"| A2
  A2 -->|"the next day"| A3
  A3 -.-> T2
  A3 -->|"5 test sessions, corruption 40"| A4
  A4 -->|"boss prototype done, bar full"| A5
  A5 --> H1
  H1 -->|"2 days, lust 80"| A6
  A6 -->|"3 days"| A7
  A7 -->|"main: The Veil"| A8
  A8 -->|"main: The Late Night"| A9
  A9 -.-> T3
  A9 -->|"main: First Real Sale<br/>Flirt Duty done 3 times"| A10
  A10 -->|"7 days"| A11
  A11 -->|"main: The Gym Meeting, a Friday"| A12
  A12 -->|"main: The Gym Dinner<br/>skipped if he went himself"| A13
  A13 --> G1
  G1 --> H2
  H2 -->|"3 days, the Anchor charged, bar full"| A14
  A14 --> D1
  D1 --> H3
  H3 -->|"skipped unless offered"| A15
  G2 -->|"required"| A15
  A15 --> A16
  G3 -->|"required, skipped if he paid"| A16
  A16 --> E

  classDef done fill:#2c4a3e,stroke:#1cd88d,color:#fff
  classDef choice fill:#47306b,stroke:#b08bff,color:#fff
  classDef milestone fill:#6b4100,stroke:#EAAF4C,color:#fff
  classDef gate fill:#2b2b2b,stroke:#999,color:#ddd,stroke-dasharray:4 3
  classDef task fill:#1f2d3a,stroke:#6fa8dc,color:#fff
```

Her other Stage 1 tasks come with their own intro scenes: Client Lunch (after the First Real Sale), Lunch Break (after A Knock at Night), Working Late (after The Crawl), Product Demos (after the Catalyst Night), Client Evening (with the sister, before The Night Shift). The boss-line tasks are in 7.2.

---

## 6. Sister's line

```mermaid
flowchart TD
  S0(["Stage 0 done<br/>Internship season: she works for me"]):::done
  B1["She's working for me<br/>5 excuses to come by my desk"]
  B2["It makes a difference<br/>a camera in her room"]
  B3["Internship Overview Meetings"]
  T1[["Task: Internship Overview"]]:::task
  B4["Good News?<br/>at the office from noon on"]
  B5["6.1 The Ask<br/>she turns Darius down"]
  B6["6.2 Souvenirs<br/>the photos, her first sober handjob"]
  H1{{"Stage 1 Yearning"}}:::milestone
  B7["6.3 Office Gossip<br/>her end-of-day reports start"]
  B8["6.4 Send Me Something<br/>two videos, then I walk in"]
  B9["6.5 What Are We<br/>her evenings open"]
  T2[["Task: Overtime"]]:::task
  B10["6.5b Be Nice to Brian"]
  T3[["Task: Be Nice to Brian<br/>later Team Spirit"]]:::task
  G1[/"Main: The Catalyst Night"/]:::gate
  H2{{"Stage 2 Devoted"}}:::milestone
  B11["6.6b Two Towns Over<br/>(datePhoto)"]
  B12["6.6c The Friend"]
  G2[/"Main: The Introduction<br/>he offered her as hostess"/]:::gate
  B13["6.7 The Rooftop"]
  B14["6.8 Everything<br/>her first time"]
  H3{{"Stage 3 Mine"}}:::milestone
  G3[/"Mom: The Calendar"/]:::gate
  B15["6.8b A Knock at Night, Again"]
  G4[/"Main: The Supplier<br/>he offered them"/]:::gate
  B16["6.8c Rehearsal"]
  B17["6.9 The Last Night"]
  E(["Main: The Night Shift, The Morning After"]):::done

  S0 -->|"7 days"| B1
  B1 -->|"camera hidden"| B2
  B2 -->|"the next day"| B3
  B3 -.-> T1
  B3 -->|"3 days, main: Too Much Work"| B4
  B4 -->|"main: The Veil"| B5
  B5 -->|"7 days, the photo, bar full"| B6
  B6 --> H1
  H1 -->|"main: First Real Sale"| B7
  B7 -->|"main: The Gym Meeting"| B8
  B8 -->|"the next day"| B9
  B9 -.-> T2
  B9 -->|"main: The Diner Incident"| B10
  B10 -.-> T3
  B10 --> G1
  G1 --> H2
  H2 -->|"3 days after the Catalyst Night"| B11
  B11 -->|"3 days"| B12
  B12 --> B13
  G2 -->|"required, skipped otherwise"| B13
  B13 -->|"the Introduction settled, bar full"| B14
  B14 --> H3
  H3 -->|"3 days"| B15
  G3 -->|"required"| B15
  B15 --> B16
  G4 -->|"required, skipped if he paid"| B16
  B16 --> B17
  B17 --> E

  classDef done fill:#2c4a3e,stroke:#1cd88d,color:#fff
  classDef choice fill:#47306b,stroke:#b08bff,color:#fff
  classDef milestone fill:#6b4100,stroke:#EAAF4C,color:#fff
  classDef gate fill:#2b2b2b,stroke:#999,color:#ddd,stroke-dasharray:4 3
  classDef task fill:#1f2d3a,stroke:#6fa8dc,color:#fff
```

Her other Stage 1 tasks come with their own intro scenes: Socials (after the First Real Sale), Field Test (after The Gym Meeting), Photo Review, Front Desk, Hostess, Client Evening. The side-line tasks (diner, college, landlord) are in section 7.

---

## 7. Side lines

Each chart is one line. The currency is what the player ends up holding, the venue is where Mom and Sister end up in the later stages ([LATER_STAGES_VISION.md](LATER_STAGES_VISION.md)). Every side line climbs to level 2 of the ladder in Stage 1 at most; nothing sexual happens with the four owners until the doorway at the end. Most of their quest scenes are still stubs; the tasks are built.

### 7.1 Landlord (currency: the building, venue: his apartment and outings)

Mom and Sister are treated alike here: the same tasks, the same stages, one at a time with him.

```mermaid
flowchart TD
  S0(["The rent deal mail answered<br/>rent 3,750, the deal starts"]):::done
  R(["The landlord deal: every visit 250 off the next rent<br/>a week without a visit 1,250 extra, once"]):::done
  T1[["Task: Helping him, Mom and Sister<br/>cleaning, cooking, keeping him company"]]:::task
  L1["The Helpers<br/>no scene of its own"]
  T1b[["Helping, next stage: easier between them<br/>his laundry, cooking lessons, his show"]]:::task
  L2["What He Saw<br/>his own footage, like a home video"]:::stub
  L3["The Review<br/>he counts the desks, wants a Veil for his lobby"]:::stub
  T2[["Task: Groceries with him, both<br/>at the Shop, I can run into them there"]]:::task
  L4["The Walk<br/>the pharmacy across the park<br/>his three friends on the bench"]:::stub
  T3[["Task: A Walk with him, both<br/>off-site, the park"]]:::task
  L5["The Sale<br/>long, quiet Saturdays"]:::stub
  S2(["Stage 2: Saturdays<br/>the offer for the building"]):::done

  G1[/"Main: The Gym Meeting"/]:::gate
  G2[/"Main: The Profit Party"/]:::gate
  G3[/"Main: The Crack"/]:::gate
  G4[/"Main: The Retail Pitch"/]:::gate

  S0 -.-> R
  S0 -.-> T1
  S0 -->|"the first visit"| L1
  L1 -->|"4 visits"| L2
  L1 -.->|"her stage 1, 3 more visits"| T1b
  G1 -->|"required"| L2
  L2 --> L3
  G2 -->|"required"| L3
  L3 -.-> T2
  L3 --> L4
  G3 -->|"required"| L4
  L4 -.-> T3
  L4 --> L5
  G4 -->|"required"| L5
  L5 --> S2

  classDef done fill:#2c4a3e,stroke:#1cd88d,color:#fff
  classDef gate fill:#2b2b2b,stroke:#999,color:#ddd,stroke-dasharray:4 3
  classDef task fill:#1f2d3a,stroke:#6fa8dc,color:#fff
  classDef stub fill:#3a2a14,stroke:#EAAF4C,color:#fff,stroke-dasharray:5 3
```

Card Night is dropped for now; it may come back later. His three friends (the loudmouth, the quiet widower with his warning, the ex-military one) are introduced on The Walk.

### 7.2 Boss (currency: connections and the supplier, venue: floor 6 and upstairs)

```mermaid
flowchart TD
  S0(["The boss order mail answered<br/>the prototype project"]):::done
  T1[["Task: Client Consultant<br/>progress meetings at his office<br/>the prototype needs 3 of them"]]:::task
  G0[/"Mom: The Briefing and The Handover<br/>the support project unlocked"/]:::gate
  T2[["Task: On-site Support<br/>she shows him the unit"]]:::task
  X0(["Micro event: his status calls<br/>at home in the evening"]):::done
  B1["Floor Six<br/>my former assistant, the coffee<br/>her old colleagues, the woman at her old desk"]:::stub
  T2b[["On-site Support, next stage:<br/>she trains the woman at her old desk"]]:::task
  B2["The Support Review<br/>his line stays flat, the pills, the drink, my file<br/>he wants to test it on one person"]:::stub
  T2c[["On-site Support, next stage: his test subject<br/>heavy breathing, a red face<br/>her fear and the test sessions, not his box"]]:::task
  X1(["What is in her blood does more than the dial<br/>why substances matter later"]):::done
  B3["The Clip<br/>safe with me, for now"]:::stub
  B4["The Arrangement<br/>more support hours, the clip as leverage"]:::stub
  D1{"Pay, offer Mom, or the Anchor<br/>(bossArrangement, offeredToBoss)"}:::offer
  B5["After Hours, in Mom's line<br/>ends at his door: Next time, upstairs"]
  B6["A Man He Knows<br/>he names the supplier"]:::stub
  S2(["Main: The Supplier<br/>Stage 2: upstairs"]):::done

  G1[/"Main: The Diner Incident"/]:::gate
  G2[/"Main: The Crack"/]:::gate
  G3[/"Main: The Retail Pitch"/]:::gate

  S0 -.-> T1
  T1 -->|"3 meetings and the work: prototype done"| G0
  G0 -.-> T2
  T2 -.-> X0
  G0 -->|"one support run"| B1
  B1 -.->|"2 more runs"| T2b
  B1 --> B2
  G1 -->|"required"| B2
  B2 -.->|"her stage 1, 3 more runs"| T2c
  T2c -.-> X1
  B2 -->|"2 days"| B3
  B3 --> B4
  G2 -->|"required"| B4
  B4 --> D1
  D1 -.->|"offer Mom"| B5
  D1 --> B6
  B5 --> B6
  G3 -->|"required"| B6
  B6 -->|"gate"| S2

  classDef done fill:#2c4a3e,stroke:#1cd88d,color:#fff
  classDef offer fill:#5a1f2a,stroke:#ff6479,color:#fff
  classDef gate fill:#2b2b2b,stroke:#999,color:#ddd,stroke-dasharray:4 3
  classDef task fill:#1f2d3a,stroke:#6fa8dc,color:#fff
  classDef stub fill:#3a2a14,stroke:#EAAF4C,color:#fff,stroke-dasharray:5 3
```

The device does nothing visible to him: he has corrupted himself so far there is nothing left to push. Nobody knows that yet. The Anchor option of The Arrangement contradicts that and is still undecided.

### 7.3 Manager (currency: a cut of the diner, venue: the diner)

```mermaid
flowchart TD
  S0(["The diner mail answered<br/>Sister's Diner Shift task"]):::done
  T1[["Task: Diner Shift<br/>behind the counter"]]:::task
  M1["Three Shifts"]:::stub
  R(["The diner deal: 3 shifts a week<br/>or a 400 fine with the Monday bills"]):::done
  M2["The Debrief<br/>the Veil goes into the diner"]:::stub
  X1(["Gate for main: The Diner Incident"]):::done
  M3["The Regulars<br/>the crew, the trucker, the old regular"]:::stub
  T1b[["Diner Shift, next stage: her tables"]]:::task
  M4["Sales Report<br/>eighteen percent on her days"]:::stub
  T1c[["Diner Shift, next stage: her days<br/>her stage 1, the shifts pay 95"]]:::task
  T2[["Task: Closing Up, its own intro<br/>evenings, the floor, the bathrooms, him watching"]]:::task
  M5["The Uniform<br/>every weekday and a cut"]:::stub
  T1d[["Diner Shift, next stage: the new uniform<br/>the shifts pay 120"]]:::task
  M6["Cover Shift<br/>Mom covers one day in the uniform"]:::stub
  M7["The Closing Keys<br/>he wants her on weekend closing shifts"]:::stub
  S2(["Stage 2: closing"]):::done

  G1[/"Main: The First Real Sale<br/>analysis project done"/]:::gate
  G2[/"Main: The Gym Meeting"/]:::gate
  G3[/"Main: The Diner Incident"/]:::gate
  G4[/"Main: The Profit Party"/]:::gate
  G5[/"Main: The Catalyst Night"/]:::gate
  G6[/"Main: The Retail Pitch"/]:::gate

  S0 -.-> T1
  S0 -->|"her first shift"| M1
  M1 -.-> R
  M1 --> M2
  G1 -->|"required"| M2
  M2 -.-> X1
  M2 --> M3
  G2 -->|"required"| M3
  M3 -.->|"3 runs"| T1b
  M3 --> M4
  G3 -->|"required, 3 days later"| M4
  M4 -.->|"3 runs"| T1c
  M4 -.->|"a day later, her evenings open"| T2
  M4 --> M5
  G4 -->|"required"| M5
  M5 -.->|"3 runs"| T1d
  M5 --> M6
  G5 -->|"required"| M6
  M6 --> M7
  G6 -->|"required"| M7
  M7 --> S2

  classDef done fill:#2c4a3e,stroke:#1cd88d,color:#fff
  classDef gate fill:#2b2b2b,stroke:#999,color:#ddd,stroke-dasharray:4 3
  classDef task fill:#1f2d3a,stroke:#6fa8dc,color:#fff
  classDef stub fill:#3a2a14,stroke:#EAAF4C,color:#fff,stroke-dasharray:5 3
```

### 7.4 Prof (currency: legitimacy, venue: the college)

```mermaid
flowchart TD
  S0(["The first two projects done, a week later<br/>his mail answered"]):::done
  P0["The Proposition<br/>Thursday afternoon at the office"]
  P1["The Face of the Project<br/>the same evening: Fine, but tights"]
  T1[["Task: Study Group<br/>nothing much happens"]]:::task
  P2["The List<br/>60 students, the dean notices"]:::stub
  T1b[["Study Group, next stage: his troublesome students<br/>athletes, STEM club, outsiders, one group a session"]]:::task
  T2[["Task: Private Tutoring, its own intro<br/>she asks, I say yes; one student at home<br/>retires her old home tutoring"]]:::task
  P3["The Pilot<br/>the Veil in the lecture hall, the second emitter on him"]:::stub
  T3[["Task: Results with him<br/>noon to afternoon, his office, the door open"]]:::task
  P4["The Guest Lecture<br/>Mom teaches one seminar"]:::stub
  P5["The Dean's Visit<br/>the co-signed report, the raw data<br/>Fridays, alone"]:::stub
  X1(["Gate for main: The Night Shift<br/>the report is the shield in The Letter"]):::done
  S2(["Stage 2: Fridays<br/>and the dean in the way"]):::done

  G0[/"Main: The Veil waits for this"/]:::gate
  G1[/"Main: The Gym Meeting"/]:::gate
  G2[/"Main: The Catalyst Night"/]:::gate
  G3[/"Mom: The Crawl<br/>Main: The Introduction"/]:::gate

  S0 --> P0
  P0 -.-> G0
  P0 -->|"that evening, her room"| P1
  P1 -.-> T1
  P1 -->|"3 study groups"| P2
  G1 -->|"required"| P2
  P2 -.-> T1b
  T1b -.->|"3 runs"| T2
  P2 --> P3
  G2 -->|"required"| P3
  P3 -.-> T3
  P3 --> P4
  G3 -->|"required"| P4
  P4 -->|"2 days"| P5
  P5 -.-> X1
  P5 --> S2

  classDef done fill:#2c4a3e,stroke:#1cd88d,color:#fff
  classDef gate fill:#2b2b2b,stroke:#999,color:#ddd,stroke-dasharray:4 3
  classDef task fill:#1f2d3a,stroke:#6fa8dc,color:#fff
  classDef stub fill:#3a2a14,stroke:#EAAF4C,color:#fff,stroke-dasharray:5 3
```

---

## Cross-line gates only

This chart drops everything inside a line and keeps the links between them. If a quest is stuck, look here for what it is waiting on. Dotted arrows are family offers or optional branches.

```mermaid
flowchart LR
  subgraph Main
    m42["The Veil"]
    m43["The Late Night"]
    m44["First Real Sale"]
    m45a["The Gym Meeting"]
    m45b["The Gym Dinner"]
    m47["The Diner Incident"]
    m48["The Anchor"]
    m49["The Profit Party"]
    mcn["The Catalyst Night"]
    m410["The Crack"]
    mint["The Introduction"]
    m411["The Retail Pitch"]
    msup["The Supplier"]
    m412["The Night Shift"]
  end
  subgraph Mom
    a52["Caught"]
    a53["Flirt Duty"]
    a54["Not Enough"]
    a56["The Crawl"]
    a57["Was That Right?"]
    a59["The Calendar"]
    a510["After Hours"]
    a511["The Last Night"]
  end
  subgraph Sister
    b61["The Ask"]
    b63["Office Gossip"]
    b64["Send Me Something"]
    b65b["Be Nice to Brian"]
    b67["The Rooftop"]
    b68["Everything"]
    b68b["A Knock at Night, Again"]
    b68c["Rehearsal"]
  end
  subgraph Boss
    o2["The Support Review"]
    o4["The Arrangement"]
    o6["A Man He Knows"]
  end
  subgraph Manager
    g2["The Debrief"]
    g3["The Regulars"]
    g4["Sales Report"]
    g5["The Uniform"]
    g6["Cover Shift"]
    g7["Closing Keys"]
  end
  subgraph Prof
    p0["The Proposition"]
    p2["The List"]
    p3["The Pilot"]
    p4["Guest Lecture"]
    p5["Dean's Visit"]
  end
  subgraph Landlord
    l2["What He Saw"]
    l3["The Review"]
    l4["The Walk"]
    l5["The Sale"]
  end

  p0 -->|"lecture hall idea"| m42
  m42 --> a52
  m42 --> b61
  m43 --> a53
  m44 --> a54
  m44 --> b63
  m44 --> g2
  m45a --> a56
  m45a --> b64
  m45a --> g3
  m45a --> l2
  m45a --> p2
  a57 -->|"Mom reached it, offer level 2"| m45b
  m45b -.->|"if she was sent"| a57
  g2 -->|"Veil in the diner"| m47
  m47 --> b65b
  m47 --> g4
  m47 --> o2
  b65b -->|"3 runs"| m48
  m49 --> g5
  m49 --> l3
  mcn --> a59
  mcn --> p3
  mcn --> g6
  m410 --> o4
  m410 --> l4
  b67 -->|"Sister reached it, offer level 2"| mint
  mint -.->|"offer Sister"| b67
  mint --> b68
  mint --> p4
  a56 --> p4
  m411 --> o6
  m411 --> g7
  m411 --> l5
  o4 -.->|"offer Mom"| a510
  a59 --> b68b
  o6 --> msup
  a511 -->|"Mom reached it, offer level 3"| msup
  b68c -->|"Sister reached it, offer level 3"| msup
  msup -.->|"offer them"| a511
  msup -.->|"offer them"| b68c
  p5 -->|"the co-signed report"| m412
```

---

## Everything in one chart

All lines in one flowchart. Cross-line requirements are drawn as direct arrows between the boxes. Shapes are the same as above; tasks are left out here (see the side-line charts).

This one is big. In the VS Code preview, scroll and zoom, or paste the block into [mermaid.live](https://mermaid.live) for a pan-and-zoom view. If a renderer refuses it because of its size limit, the per-line charts above say the same thing.

```mermaid
flowchart TD
  subgraph MAING["MAIN LINE"]
    mS(["Stage 1 start"]):::done
    m1["It'll be official"]
    m2["The Veil"]
    m3["The Late Night"]
    m4["First Real Sale"]
    m5a["The Gym Meeting"]
    mF1{"The Gym Dinner"}:::offer
    m6["Morale"]
    m7["The Diner Incident"]
    m8["The Anchor"]
    m9["The Profit Party"]
    mC["The Catalyst Night"]
    m10["The Crack"]
    m10b["The Access Log"]
    mF2{"The Introduction"}:::offer
    m11["The Retail Pitch"]
    mF3{"The Supplier"}:::offer
    m12["The Night Shift"]
    m13["The Morning After"]
  end

  subgraph MOMG["MOM"]
    a0["CEO struggles to No stimulus"]
    a1["The Briefing and The Handover"]
    aH1{{"Stage 1 Dutiful"}}:::milestone
    a2["A Knock at Night"]
    a3["The Booze Night"]
    a4["Caught"]
    a5["Flirt Duty"]
    a6["Not Enough, The Silence"]
    a7["The Crawl"]
    a8["Was That Right?"]
    aH2{{"Stage 2 Willing"}}:::milestone
    a9["The Calendar"]
    aH3{{"Stage 3 Complicit"}}:::milestone
    a10["After Hours"]
    a11["The Last Night"]
  end

  subgraph SISG["SISTER"]
    b0["Internship to Good News?"]
    b1["The Ask"]
    b2["Souvenirs"]
    bH1{{"Stage 1 Yearning"}}:::milestone
    b3["Office Gossip"]
    b4["Send Me Something"]
    b5["What Are We"]
    b5b["Be Nice to Brian"]
    bH2{{"Stage 2 Devoted"}}:::milestone
    b6b["Two Towns Over"]
    b6c["The Friend"]
    b7["The Rooftop"]
    b8["Everything"]
    bH3{{"Stage 3 Mine"}}:::milestone
    b8b["A Knock at Night, Again"]
    b8c["Rehearsal"]
    b9["The Last Night"]
  end

  subgraph LANDG["LANDLORD"]
    l1["The Helpers"]
    l2["What He Saw"]:::stub
    l3["The Review"]:::stub
    l4["The Walk"]:::stub
    l5["The Sale"]:::stub
  end

  subgraph BOSSG["BOSS"]
    o1["Floor Six"]:::stub
    o2["The Support Review"]:::stub
    o3["The Clip"]:::stub
    o4{"The Arrangement"}:::offer
    o6["A Man He Knows"]:::stub
  end

  subgraph MANG["MANAGER"]
    g1["Three Shifts"]:::stub
    g2["The Debrief"]:::stub
    g3["The Regulars"]:::stub
    g4["Sales Report"]:::stub
    g5["The Uniform"]:::stub
    g6["Cover Shift"]:::stub
    g7["The Closing Keys"]:::stub
  end

  subgraph PROFG["PROF"]
    p0["The Proposition"]
    p1["The Face of the Project"]
    p2["The List"]:::stub
    p3["The Pilot"]:::stub
    p4["The Guest Lecture"]:::stub
    p5["The Dean's Visit"]:::stub
  end

  S2(["END OF STAGE 1<br/>Stage 2: Boss upstairs, Landlord on Saturdays,<br/>Prof on Fridays, Manager at closing"]):::done

  %% main line
  mS --> m1 --> m2 --> m3 --> m4 --> m5a --> mF1 --> m6 --> m7 --> m8 --> m9 --> mC --> m10 --> m10b --> mF2 --> m11 --> mF3 --> m12 --> m13 --> S2
  p0 -->|"lecture hall idea"| m2
  a8 -->|"Mom reached it"| mF1
  mF1 -.->|"send Mom"| a8
  g2 -->|"Veil in the diner"| m7
  b5b -->|"3 runs"| m8
  b7 -->|"Sister reached it"| mF2
  mF2 -.->|"offer Sister"| b7
  o6 -->|"supplier named"| mF3
  mF3 -.->|"offer them"| a11
  mF3 -.->|"offer them"| b8c
  p5 -->|"the shield"| m12

  %% mom
  a0 --> a1 --> aH1 --> a2 --> a3 --> a4 --> a5 --> a6 --> a7 --> a8 --> aH2 --> a9 --> aH3 --> a10 --> a11
  m2 --> a4
  m3 --> a5
  m4 --> a6
  m5a --> a7
  mC --> aH2
  o4 -.->|"offer Mom"| a10

  %% sister
  b0 --> b1 --> b2 --> bH1 --> b3 --> b4 --> b5 --> b5b --> bH2 --> b6b --> b6c --> b7 --> b8 --> bH3 --> b8b --> b8c --> b9
  m2 --> b1
  m4 --> b3
  m5a --> b4
  m7 --> b5b
  mC --> bH2
  aH3 -->|"Mom comes at night now"| b8b

  %% landlord
  l1 --> l2 --> l3 --> l4 --> l5 --> S2
  m5a --> l2
  m9 --> l3
  m10 --> l4
  m11 --> l5

  %% boss
  a1 -->|"the handover"| o1
  o1 --> o2 --> o3 --> o4 --> o6
  m7 --> o2
  m10 --> o4
  m11 --> o6

  %% manager
  g1 --> g2 --> g3 --> g4 --> g5 --> g6 --> g7 --> S2
  m4 --> g2
  m5a --> g3
  m7 --> g4
  m9 --> g5
  mC --> g6
  m11 --> g7

  %% prof
  p0 --> p1 --> p2 --> p3 --> p4 --> p5 --> S2
  m5a --> p2
  mC --> p3
  a7 --> p4
  mF2 --> p4

  classDef done fill:#2c4a3e,stroke:#1cd88d,color:#fff
  classDef offer fill:#5a1f2a,stroke:#ff6479,color:#fff
  classDef milestone fill:#6b4100,stroke:#EAAF4C,color:#fff
  classDef stub fill:#3a2a14,stroke:#EAAF4C,color:#fff,stroke-dasharray:5 3
  style MAING fill:#1b2733,stroke:#456,color:#ddd
  style MOMG fill:#2d1f2a,stroke:#654,color:#ddd
  style SISG fill:#1f2d2a,stroke:#465,color:#ddd
  style LANDG fill:#2a2a1f,stroke:#665,color:#ddd
  style BOSSG fill:#2a1f1f,stroke:#655,color:#ddd
  style MANG fill:#1f2a2d,stroke:#456,color:#ddd
  style PROFG fill:#262033,stroke:#546,color:#ddd
```
