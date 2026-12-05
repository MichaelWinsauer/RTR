# TODO: language fixes for the side-line content

Findings from the language review of the four side lines (boss, landlord, manager, prof) and the tasks, micro events and POVs that belong to them, checked against the "Writing content" rules in `CLAUDE.md`. Nothing here is fixed yet. Line numbers are from the review (2026-12-05) and may have moved.

Report lines live in `dev/system/defines/define_tasks.twee`. When a POV passage changes, check that its `report.line` still tells the same story.

## Shared facts (decide once, use everywhere)

- **The manager**: 48. Started at the diner at nineteen, washing dishes. Twenty-nine years in the business, twenty-two of them running the diner.
- **Earl**: has sat in booth four for twenty years, so he has only ever known the manager as the manager. Tips in coins he stacks into a tower (quarters at the bottom, then dimes, then nickels). Calls her "young lady". He was Marisol's regular until The Regulars, when the sister got the booths.
- **The egg on every fork "for a year"** was the player, last year, when he washed dishes there (the_regulars_2 and its ProfileLog).
- **The sister calls the manager by his first name**, `$manager.name`, also in report lines.
- **The construction crew** tips into an upturned hard hat.
- **The landlord's pop-culture cutoff** is about 1990.
- **His drive, "the toaster"**, sits *under* his armchair. Nothing else gets called a toaster.
- **No fixed weekday for visits** (no "Thursday"). Use "next time" or "next week".
- **Mom keeps** the "drier, like Dolores" pot roast joke and the "nice way of bending over a bucket" line. The sister's versions change.
- **Dolores** (his late wife) comes up in at most one variant per task file, per woman.
- **The pharmacist's "stubborn old goat"** appears in one walk POV at most (mom's or none), never the sister's.
- **The boss's wardrobe whim**: the gray skirt (After Hours has him ask for it). The status call, arrangement_pay and onsite_support_2 should agree with it, or show the whim as a joke.

## Boss line

Files: `dev/quests/boss/stage1/*.twee`, `dev/tasks/mom/task_mom_onsite_support_0/1/2.twee`, `task_mom_client_consultant_0.twee`, `dev/events/micro_events/mom_status_call.twee`.

- [ ] **floor_six_pov.twee**: the tense keeps switching (present at l.10/17/34/63, past at 28/30/41/43/57/75-79). Put it all in present tense, her day as it happens. Drop "honey" asides to him that only work as a retelling.
- [ ] **floor_six_pov.twee:59** "That's the thing, honey. That's all it was. Five words. He didn't even raise his voice." Stacked fragments, and the count is wrong ("Cream's on the left" is four words). Make it one flowing line with the right count.
- [ ] **the_clip.twee:62** "A week ago that folder was research." The folder is from The Support Review, two days earlier (l.53).
- [ ] **task_mom_onsite_support_2.twee:18-36**: this stage opens only after The Support Review, where he already tested the unit on her, but variant 0 plays it as a first time ("I want to see what it does to a person", "That's the first thing that's different", "I don't understand why it's here"). Rewrite it as a repeat test. Matching report line (~l.296 in define_tasks): "He wanted to see what it does to a person, so he tried it on me."
- [ ] **Near-verbatim repeats**: support_review:91 (hands flat on the desk, "both of them, fingers spread, one on either side of her folder") vs onsite_support_2:29; support_review:97 (the blue light on the credenza) vs onsite_support_2:36. Keep them in the quest scene and give the task POV its own details. Also fix the singular/plural slip at support_review:97, "light ... They never do" (→ "The ones we sell never do").
- [ ] **"kid" is a tic**: 6 of ~10 boss lines in boss_introduction (22-98), 4 in support_review, 5 in the_arrangement. Cut about half and keep the ones that land.
- [ ] **task_mom_onsite_support_0.twee:88** "the unit is our client": the client is the boss.
- [ ] **support_review.twee:163** spells out the menace, repeats l.116, and "barely on" contradicts l.118 (he turns it up notch by notch). Suggestion: "She walked into his office carrying years of being afraid of him, and I've spent weeks teaching her body what to do when somebody says test. His little blue light only had to give it a nudge."
- [ ] **support_review.twee:77** unclear: "points her to the chair across from his desk with the tablet" → "takes the tablet and points her to the chair across from his desk".
- [ ] **task_mom_onsite_support_0.twee:54** anaphora "He doesn't look up... He doesn't say anything either. He doesn't have to".
- [ ] **the_arrangement.twee:73** "In the whole conversation he doesn't say her name once", but he greets her by name at l.31 (→ "In the meeting room..."). **l.53** "I've got a lunch" at a little after two (→ "a call at three").
- [ ] **the_arrangement_pay.twee:35** "the office breathes out": stock phrase, use a concrete detail.
- [ ] **Thin out across the boss files**:
  - "the way you'd..." similes and dog similes (support_review:21/32, the_arrangement:22/86, arrangement_pay:16, status_call:35, onsite_2:97, floor_six_pov:17/51). Keep one or two dogs.
  - "like a man [doing X]" for the boss (boss_introduction:59, the_arrangement:38, client_consultant_0:33/60); funerals twice (onsite_0:73, arrangement_pay:33).
  - Mom's word "silly" (floor_six:40 twice, floor_six_2:16, floor_six_pov:30, support_review:140/142, onsite_2:29). Two at most.
  - The same rationalization, "it's a cup of coffee" / "the account pays everybody" (onsite_0:88, floor_six_pov:77, floor_six_2:55).
  - The same exit, fixing her face in a mirror (floor_six_pov:79, onsite_2:110) and hands shaking in the car (onsite_0:52).
  - "keep her voice nice" three times.
  - The "box works / nightlight / toaster" joke three times (support_review:108, onsite_2:57, onsite_2:75). Keep one, and don't use "toaster".
  - His wardrobe demands: the status call wants "the gray one", arrangement_pay:33 "something with a little color", onsite_2:103 "something lighter" (see Shared facts).

## Landlord line

Files: `dev/quests/landlord/stage1/what_he_saw.twee`, `the_review.twee`, `the_walk_2.twee`, `the_sale.twee`; `dev/events/micro_events/mom_landlord_shop.twee`, `sister_landlord_shop.twee`; `dev/tasks/mom/task_mom_landlord_0/1.twee`, `task_mom_landlord_shopping_0.twee`, `task_mom_landlord_walk_0.twee`.

- [ ] **task_mom_landlord_walk_0.twee:28/33/45** copies the player's narration from the_walk_2.twee:43/45/50/95 ("like birds on a wire", "sits as if somebody might come by and inspect him", "his chest is out so far it's practically walking ahead of us", "his joints never got the memo about being old"). That is his narration in her mouth. Give her her own eye: warm, chatty, notices kindness and small domestic things. She knows the men by now, so call them Sal, Walt and the Colonel instead of "the loud one"/"the ex-military one".
- [ ] **Report line, mom's walk**: "For me, I think. Not for him." ("Not X. Y.") → e.g. "...all stood up when we passed, and I'm fairly sure it was for me and not for him."
- [ ] **what_he_saw.twee:91**: the link says "Ask the one thing that matters", but the landlord is the one who asks "They don't know, right?". Give the question to the player or change the link ("Wait for it").
- [ ] **what_he_saw.twee:107** ends on a verdict ("...and he has absolutely no idea what it's worth."). The same idea comes back at the_walk_2:117 and the_sale:92. End on something concrete and thin out the repeats.
- [ ] **what_he_saw.twee:23** puts the toaster "next to" the armchair. Make it "under".
- [ ] **"I hate that..." jokes**: the_review.twee:147 (Ethan, keep) and the_sale.twee:35 ("It's actually nice. I hate how nice it is." → e.g. "It's actually nice, which is annoying.").
- [ ] **mom_landlord_shop.twee:52** "Might keep her a little longer, though. Rent's high." makes no sense, he gave them a cut-rate deal (→ e.g. "You're getting a real good rent, kid.").
- [ ] **the_walk_2.twee:120** "They come out with a paper bag each. He's making her carry both." → "two paper bags, and he's making her carry both."
- [ ] **sister_landlord_shop.twee:40** broken grammar: "a picture of a bag of spinach, in the cart, where she won after all." **l.35** "Wow. Okay. I'll remember this." is a fragment chain (→ "Wow. I'm going to remember this, you know.").
- [ ] **Fixed "Thursday"**: task_mom_landlord_0.twee:43 ("I'll wear slacks on Thursday"), :102 ("Thursday. Come hungry"), the_sale.twee:70 ("Thursday the young one makes fun of my crossword" → "Some days the young one...").
- [ ] **Thin out**:
  - Stairs/landing exits: most of mom's POV variants and What He Saw / The Sale end on the stairs with a reflective last line. Vary them (the kitchen, the mailbox, home that night, mid-dialogue).
  - Dolores comparisons (see Shared facts).
  - "the way you'd..." similes (what_he_saw:12/89, the_review:71 horse, mom_shopping:26).
  - Slowness jokes, one per scene at most.
  - The "a few weeks ago X, today Y" premise sentence (task_mom_landlord_1:21/66). Show the change through what she does.
  - "like the weather" (the_walk_2, the_sale).
  - Mothballs and the umbrella-like cane belong to the_walk.twee:13. Don't repeat them elsewhere.

## Sister's landlord tasks

Files: `dev/tasks/sister/task_sister_landlord_0/1.twee`, `task_sister_landlord_shopping_0.twee`, `task_sister_landlord_walk_0.twee`.

- [ ] **task_sister_landlord_walk_0.twee:31-36** introduces the old men as if for the first time ("Gentlemen. This is the girl who helps." / "Hi. Nice to meet you all." / the Colonel's first salute). Task POVs are later walks, and if she was picked in The Walk she already met them. Write it as a repeat walk (e.g. Sal starts the parking-ticket story again before they've even stopped; the Colonel salutes, which he's apparently decided is their thing now). Use the names Sal, Walt and the Colonel. Same fix for the report line (~l.499, "introduced me to three old guys").
- [ ] **task_sister_landlord_walk_0.twee:25** announcer line "The pharmacy is straight across the park. We don't go straight across the park." (→ "The pharmacy is right across the park, so naturally we go around the pond."). **l.51** "I hate that I laughed." (→ "I laughed, and he heard it, and now he's going to be unbearable."). Drop "stubborn old goat", and the mothballs/cane detail if it's there.
- [ ] **Mom/sister copies**:
  - task_sister_landlord_1.twee:47 "a nice way of bending into a fridge" (mom has the bucket). Give him a remark aimed at her instead (e.g. he asks if she cleans her boyfriend's fridge like that, and she tells him to buy milk).
  - task_sister_landlord_0.twee:70-74, the eggs ("Dolores ... dry as a newspaper ... Again. Drier."). Mom has "drier" with the pot roast, so give the sister a different complaint (ketchup?).
  - The game-show hostess remarks plus his look to see if she minds (task_sister_landlord_0.twee:112) duplicate mom's (task_mom_landlord_1.twee:102). Change the sister's beat.
- [ ] **The jar's age is said four times** in task_sister_landlord_1.twee:31-35 ("since before I was born", "a date ... from before I was born", "This jar is older than me", "This jar is older than I am"), and task_sister_landlord_shopping_0.twee:32 says "older than me" again about the coupon. Keep the joke once, in the Chat, and change the coupon line.
- [ ] **task_sister_landlord_1.twee:89** "He leans in close to read the clues, closer than he needs to." Banned measuring. Show it instead: his shoulder against hers, the coffee on his breath, what she does about it.
- [ ] **Cutoff contradiction**: task_sister_landlord_0.twee:112 "every song from before nineteen eighty" vs task_sister_landlord_1.twee:103 "anything after about nineteen ninety". Use 1990, and show it through one example instead of a list.
- [ ] **Fixed "Thursday"**: task_sister_landlord_0.twee:114, task_sister_landlord_walk_0.twee:49.
- [ ] **task_sister_landlord_shopping_0.twee:62** "He tells me everything has a price." states the theme (→ "He tells me I'd be surprised what people do for a dollar off.").
- [ ] **Report line, her fridge variant**: "I reorganized his whole fridge. I threw out a jar that was older than me. He held a little funeral for it. I'm not kidding." Stacked short sentences. Make it one or two flowing sentences, consistent with the jar fix.
- [ ] **Thin out**: stairs/landing exits, Dolores, "the way you'd..." similes (sister_walk:47), slowness jokes, the "a few weeks ago X, today Y" premise (task_sister_landlord_1:47), "like the weather".

## Manager line

Files: `dev/quests/manager/stage1/*.twee`.

- [ ] **the_regulars_pov.twee:93-95**: Earl says the manager "started here washing dishes... Nineteen years old" and "There was egg on every fork I got for two years. And then last year there was another one... even worse." Make it agree with Shared facts. Also "Your $manager.name included" → "Including your boss."
- [ ] **cover_shift.twee:63** "Nobody calls him that. Nobody in that diner has called him that in the whole year I worked there" contradicts the sister calling him `$manager.name`. Keep the point that mom uses his first name like an old friend and he doesn't correct her, without claiming nobody does.
- [ ] **cover_shift_2.twee restages The Regulars beat for beat**: "Did you rob the place?" (regulars:26 "Did you rob a bus?"), the apron emptied and the coin tower (l.19), ketchup on her wrist (l.31 vs regulars_2:66), shoes in one hand (l.8 vs regulars_2:81), "I counted it in the car, twice" (l.24). Give mom's homecoming its own beats, in her voice: warm, chatty, a little giddy.
- [ ] **the_uniform.twee:130** "I'll make sure to bring a coat on Saturdays." The dress is for weekdays, so the joke doesn't work. **l.157** "Earl tips in nickels" → the coin tower.
- [ ] **the_debrief.twee:133** prints a UI level name ("I put the vent back to <<print setup.ventLevels[_dbVent].name>>") → e.g. "I turn the vent back down before the door has finished closing." Keep the `setVentLevel(_dbVent)` code. **l.85** "a calm line with two lumps in it", but only one lump is described. **l.158** "as far as anyone could tell" → "can tell".
- [ ] **closing_keys.twee:22-23** "Where's the night guy?" / "The night guy's a day guy now." The player already knows he quit (sales_report:100). E.g. Player: "Don't you have people for that?" Manager: "I have Marisol, Marisol's on break, and the kid in the kitchen quit Tuesday by text." **l.15** "Not holding it for somebody, not pointing at a spot with it. Mopping." is a fragment chain. **l.79** "It's a good offer. That's the strange part." → "It's a good offer, which is the strange part."
- [ ] **cover_shift.twee:85** mirror line "It's the same dress. It is not the same dress." (→ "It's the same dress, and on her it's a different one."). **l.98** "that look isn't asking whether it's too short..." → "She already knows it's too short. What she wants to know is whether I like it, and she isn't going to ask."
- [ ] **cover_shift_pov.twee**:
  - l.18 "It's not a mean look. That's almost the worst part..." ("Not X. Y.")
  - l.84 "Not for me. For her." → "...says those are for her, in case I get any ideas."
  - l.82 "He was the only person..." → present tense
  - l.57 "thirty dollars under the sugar shaker" → the hard hat
- [ ] **sales_report.twee**:
  - l.117 "They stay. They order dessert." → one flowing sentence. In the same passage, "counts his coins twice": it's the sister who counts twice.
  - l.54 "isn't greed exactly. It's the face of a man who's run the same diner..." → "It isn't quite greed. He's run the same diner for twenty-two years and just found out..."
  - l.29 "as if he discovered it" → "as if he'd discovered it".
- [ ] **three_shifts.twee**:
  - l.22 "Wherever they are, they're not here." → "Wherever she is, it isn't here."
  - l.62 "He thinks he's punishing me. What he's actually doing is making her a fixture." Too neat a reversal; say it plainer.
  - "sitting in the back" contradicts debrief:92, where the old box is behind the menus by the register.
- [ ] **the_uniform.twee:72** "I don't mind it as much as I should." Measuring tic.
- [ ] **Small**: cover_shift_3.twee:14 "I let her see that I took it fine" → "take it fine". the_regulars_2.twee:9 has the order reversed (in the POV the forks come before the coin purse).
- [ ] **His years drift**: "twenty years" (sales_report:54), "22 years" (cover_shift_3:26, closing_keys:106), "Twenty-six years in this business" (debrief:105). Align with Shared facts, and cut filler uses of "twenty years" for other things where they clash with Earl's twenty years.
- [ ] **Thin out**:
  - "a man who"/"like a man" similes (three_shifts:20, the_debrief:23/54/71, sales_report:54, the_uniform:16, cover_shift_pov:45). Two at most.
  - "the way you'd..."/"the look you'd give" (the_debrief:16, the_uniform:16, cover_shift_pov:18, cover_shift_3:36).
  - "counted twice" (regulars_2:23, sales:117, cover_2:24, cover_pov:57). Keep one.
  - "not a monster" (three_shifts:46, cover_shift_pov:45). Keep one.
  - "for a long moment" (three_shifts:72, closing:36).
  - The three meeting-room openings (binder with red pen / register tape with highlighter / printout with highlighter, untouched coffee, dry handshake). Vary at least one.

## Sister's diner and closing tasks

Files: `dev/tasks/sister/task_intro_closing_up.twee`, `task_sister_closing_up_0.twee`, `task_sister_diner_shift_0/1/2/3.twee`.

- [ ] **task_sister_diner_shift_1.twee:65-89**: the speaker is "The man in booth four" although he is Earl, and the passage re-introduces him (every weekday for twenty years, the coin tower, holding off his eggs), which The Regulars POV already did. Line 70 has him comfort her on her first shift ("the floor was thirsty"), which contradicts that he was Marisol's regular. Use "Earl", cut the re-introduction and open on the exams beat (e.g. "Earl has had his eggs for a full minute and hasn't touched them. He's folded his hands instead, which with Earl means a question is coming.").
- [ ] **task_sister_diner_shift_1.twee:40/59 (trucker)**: "Truckers sit at the counter. They never take a booth..." repeats the quest, and so do "He taps the counter twice" and "Through the window I watch his rig". Give this trucker a different exit and drop the general rule.
- [ ] **task_sister_diner_shift_1.twee:38** "Nobody's ever ordered for me before... This feels like being on the team." Names the feeling. E.g. "Guys on dates have tried to order for me, and I've hated it every time. I eat the whole slice anyway, and when Tony steals the crust I let him."
- [ ] **task_intro_closing_up.twee**:
  - l.40 mirror payoff "That man spent a year telling me I'd never run anything. Now he can't run his own restaurant without my family in it." End on a concrete detail instead.
  - l.33 "She doesn't finish it. She doesn't have to." Stock beat, cut it.
  - l.20 fragment chain in her dialogue ("He wants me to close some nights. After the last table's gone. Mop the floor...") → one flowing line.
- [ ] **task_sister_diner_shift_0.twee:36** "which bothers me more than it should" (→ "which bothers me all the way to the register"). **l.82/86** "I can see him do it" then "I can see him do the math". Vary.
- [ ] **task_sister_diner_shift_3.twee**:
  - l.17 "a dress, technically, in the sense that it's one piece of fabric" vs diner_shift_0:18 "technically the same coffee, in the sense that it's the same mug". Change one.
  - l.57/64 spell out the same insight twice. Keep one and end on the coin tower.
  - l.42 "the way I have since my first week" → "since my first week on the booths".
- [ ] **Manager's name in report lines** (~l.150, 200, 202 in define_tasks) uses `$manager.callName` → `$manager.name` in her voice.
- [ ] **Report lines for diner shift / closing up** (~l.125-162) almost all have the same shape: three or four short sentences and a punch. Rewrite the stacked ones as one or two flowing sentences.
- [ ] **Thin out**:
  - "Thursday" endings (Closing Up v2, exam day in Shift 1). One at most.
  - Endings that trail off in uncertainty ("I'm not completely sure why not").
  - Half of the "the way you'd..." similes.
  - "I can feel exactly where..." (closing_up v2). Show it through something he or she does.

## Prof line

Files: `dev/quests/prof/stage1/face_of_the_project.twee`, `the_list.twee`, `the_pilot.twee`, `guest_lecture.twee`, `dean_visit.twee`.

- [ ] **the_list.twee:38 vs 42/87/105**: the professor comes in twenty minutes late through the side door at the bottom, then says "Sixty-one. I counted at the door.", and the narration repeats "the way $prof.callName counted at the door". Make it "from down there" or "from the wall".
- [ ] **Repeated mom/sister beat**: the_list.twee:163 and guest_lecture.twee:121 both have "She talks the whole way (home)... the dean's suit... whether she should...". Give the mom version (guest_lecture) its own shape, without the dean's suit.
- [ ] **Repeated dean entrance**: the_list.twee:87/115 and guest_lecture.twee:96/109 (unnoticed in the doorway, introduces herself, handshake "as if...", nods at the professor, leaves). guest_lecture also introduces her as "a woman in a navy suit" although the player met her in The List. Rework the guest_lecture entrance and exit (e.g. she's waiting outside the door, or leaves her card with mom and walks off). Also guest_lecture.twee:96 vs 100: the narration says she watched "the whole time", she says "the last half hour". Pick one.
- [ ] **face_of_the_project.twee:87** (device paragraph): "give her profile the setting I use when I need her to take my word for something. Not much of it. Then I answer." Per the device bible, the phone app's profiles choose what the dial pushes. "Not much of it." is a fragment, and the scene never shows the device doing anything. Rewrite without the literal "turn the dial" (e.g. "pick the profile I use when I need her to take my word for something and give it one notch before I answer"), and after "she takes it like one" (~l.98) add a small physical sign that it worked (the hand pleating her blanket goes still). Keep `<<UseQuestDevice $prof>>`.
- [ ] **face_of_the_project.twee:118** narrates her imagination ("to a room with rows of chairs and a flyer with her face on it") → "...past the screen, and I'd bet she's already picturing the flyer." **l.69** "the corner of her mouth has already given her away" echoes the reference scene word for word.
- [ ] **the_pilot.twee**:
  - l.77 "Two hundred students in the field and one person at the front who isn't." Jargon, a fragment, and the hall holds about 60. E.g. "Every study needs one. If the whole room's under it, you included, nobody can tell whether they're paying more attention or you're just teaching better."
  - l.83 "the one unaltered mind in the building, the scientist in his own experiment" spells out the irony. Cut it down to a physical detail.
  - l.126 "maybe two meters away" → feet.
  - l.58 "let it work on me like on everybody else" → "the way it works on everybody else".
  - Two echo questions ("The map." / "The control.") in one exchange. Keep one.
- [ ] **dean_visit.twee**:
  - l.92 "I've watched her let people think she agrees with them my whole life, and I can tell she's never seen me need it." Doesn't fit, he's stalling here. E.g. "I've watched her handle people my whole life, and I don't think she's ever seen me be the one who's bad at it."
  - l.18 "She's on time. She is always on time." → "She'll be up there already. She always is."
  - l.31 "stop breathing for a second" → "go very still".
  - l.151 "He doesn't have to dress it up any further" is a stock beat.
- [ ] **the_list.twee**:
  - l.85 "the way water goes down a drain, slowly and then all at once" is stock.
  - l.163 "She decides on the tights." Punchline ending.
  - l.62 "a skinny kid in a hoodie" → "guy". The age rule: no student gets called a kid.
  - l.168 ProfileLog "Then he gave her his list" reads as if the dean gave it → "Then $prof.callName gave her...".
- [ ] **guest_lecture.twee:30** "invigilating" is British (→ "proctoring"). **dean_visit.twee:194** ProfileLog "the dean asked her to walk her down" → "had her walk her down to the car".
- [ ] **Thin out**:
  - Similes in The List (~14 "as if/like/the way..."). Keep the best one or two per scene.
  - "like a man setting down something heavy" / "the expression of a man who" across the files.
  - The bagel: keep the original in The List and one callback. dean_visit has it three times (103/105/153), the_pilot once.
  - The professor's grudging-praise joke: face "like every letter cost him a pint of blood", pilot "the one thing I'll give her", guest_lecture "wants it on record that it hurt". Drop the guest_lecture one.
  - "and... and... and" chains as the default rhythm (the_list:35/51, the_pilot:37, guest_lecture:77/94, dean_visit:151). Break some up.

## Tutoring, study group, prof review tasks

Files: `dev/tasks/sister/task_intro_private_tutoring.twee`, `task_sister_private_tutoring_0.twee`, `task_sister_prof_review_0.twee`, `task_sister_study_group_0/1.twee`.

- [ ] **task_sister_private_tutoring_0.twee:42-46**: she discovers Owen as if she'd never met him ("He's not on the list because he's failing. He's on it because he stopped going to the lectures"), although she knows him from Study Group 1 (two chapters ahead, couldn't look at her). It's also a "Not X. Y.". Write him as someone she knows (e.g. "Owen I already know from the seminar room: two chapters ahead, and allergic to my face. Here, on the couch, he manages to look at my left ear, which I count as progress.").
- [ ] **task_sister_private_tutoring_0.twee:65**, a second "Not X. Y.": "He isn't failing because he can't do it. He's failing because he never turns anything in."
- [ ] **task_sister_private_tutoring_0.twee:14** "Tyler" is already the name of two other characters. Rename the athlete (e.g. Jalen) everywhere, report lines included.
- [ ] **task_sister_study_group_1.twee:16/43/64** reuse The List nearly word for word ("a protein shake the size of a fire extinguisher", "ziplock bag ... sorted by color", "drew like he couldn't think what to call them"). Keep the callbacks and change the wording. **l.90** closing reversal "...because I was always busy being looked at." Make it concrete (e.g. she tries to remember the name of anyone in the last row of her freshman classes and can't).
- [ ] **task_sister_prof_review_0.twee:20-24**: one-word commands from the professor ("Again. The third column." / "Hm. And the one beside it." / "...Again."). Give him his long formal register ("The third column once more, if you'd be so kind.", "I'm perfectly aware of what I asked, Miss $sister.surname. Humor me."). **l.63/67** "I'm not sure what to do with that" and then "I'm not entirely sure why". Keep one. **l.31** "It makes me feel like I'm the one holding the page." names the feeling, and he is the one literally holding the page (→ "and I find I've stopped counting how long he looks.").
- [ ] **task_sister_study_group_0.twee:32** "Four people, two awake, one who actually learned something." A tricolon that repeats the report line (→ e.g. "I'm going to tell $player.name we hit seventy-five percent and dare him to ask what of.").
- [ ] **Report lines** (~l.543-602 in define_tasks) for private tutoring, study group and prof review: mostly three or four short sentences and a punch. Rewrite the stacked ones as one or two flowing sentences, consistent with the POV fixes (the renamed athlete).
- [ ] **Thin out**:
  - "Can I come again on Thursday?" ends five student scenes (Owen, Nate, quarter-zip, the linebacker, the gray jacket). Keep it for one.
  - Endings that trail off in uncertainty ("not sure which of us he was watching", "trying to decide").
  - Half of the "the way you'd..." similes.
  - "I can feel exactly where..." (study_group_1 v0, prof_review v1 shoulder blades). Show it another way.

## Open question (not language)

- [ ] **After Hours** (`mom_afterHours`) can play after The Morning After, when Ethan and the Catalyst are gone, but the scene uses the Catalyst in the car and mentions the office as it was. Either gate it before The Morning After or give it a post-heist variant (the original instead of the Catalyst). This was already the case before the device pass.

## After each batch

- Run the name grep from `CLAUDE.md` on the edited files.
- Compile into a temp folder: `TWEEGO_PATH=.storyformats tweego -o <tmp>/build.html dev`.
- `node tools/quest-audit.mjs` (should stay at 0 errors).
