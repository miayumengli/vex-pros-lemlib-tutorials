# vex pros + lemlib video lists — a reading order for V5 programming

The 49 YouTube tutorials worth watching on PROS, the C++ environment for the
VEX V5 brain, and LemLib, the odometry and motion-control template that runs on top of it,
ordered so a beginner can read top to bottom and treat it as a syllabus.

> Generated file — do not hand-edit. Facts come from `videos.csv` and summaries
> from `summaries.tsv`, joined on `video_id`. **No date window was applied**: a
> good odometry explainer from 2021 is still a good odometry explainer.

---

## 1 · How to read this

**Start at rank 3** — [Get started with PROS for beginners](https://www.youtube.com/watch?v=LdUyBrVeLps)
— if you want to begin immediately, or at rank 1 if you have not yet decided between
PROS, VEXcode, EZ-Template and LemLib. Sections 2 to 10 below are in learning order;
within a section, rank is a judgement about usefulness first and views second.

Two marks appear under an entry:

- **⚠** — the API or syntax shown is at risk. 14 entries carry one, 9 of them stated by the video itself and 5 inferred from the date. §11 collects them.
- **✓** — the video's own transcript proves it is on current LemLib. 4 are.

---

## 2 · Choosing a toolchain

Before you install anything: what you are choosing between, and what the other half of the community runs instead.

**1. [What Template Should You Use for VEX Autons? | Coding Series Video 1| VEX Robotics](https://www.youtube.com/watch?v=b18OVUwszxM)**  
BennyBuildsRobots · 2026-03-08 · 5:50 · **5,124 views**

Opens the Coding Series by comparing the templates a V5RC team can build an autonomous on — writing your own, EZ-Template, LemLib — and what each costs you in setup time against what it gives you in motion control. The right first video if you have not yet decided what to commit to.

**2. [VEX Over Under | JAR Template for Vexcode V5 Pro](https://www.youtube.com/watch?v=4HUZV4bqKJ0)**  
Team 2775V · 2023-07-10 · 0:53 · **17,835 views**  
⚠ **VEXcode Pro V5**, not PROS — listed as the contrast case

Team 2775V's JAR-Template, the odometry-and-PID template for **VEXcode Pro V5** rather than PROS. Included as the contrast case: it is what the VEXcode half of the community uses, and seeing it makes clear what choosing PROS actually buys and costs.

---

## 3 · Getting started — install and first project

PROS inside VS Code, a project that builds, and a program on the brain. Several of these overlap heavily; pick one and finish it rather than sampling.

**3. [VEX V5 Programming - Get started with PROS for beginners | VEX V5 – Push Back](https://www.youtube.com/watch?v=LdUyBrVeLps)**  
STEAM Labs · 2025-08-23 · 24:06 · **5,916 views**

Part 1 of STEAM Labs' four-part *PROS for Beginners* series: installing PROS as a VS Code extension, creating a project, and understanding the file layout before any robot code is written. The clearest single starting point in the whole corpus for someone who has never opened PROS.

**4. [VEX V5 Tutorial: Setting Up PROS with LemLib – Step-by-Step Guide](https://www.youtube.com/watch?v=4DwnphVdJZY)**  
STEAM Labs · 2025-01-15 · 23:28 · **9,189 views**  
✓ LemLib **v0.5** confirmed from its own transcript

A standalone, end-to-end install: PROS inside VS Code, then LemLib added as a template on top, then path.jerryio wired in to generate paths. Predates the PROS for Beginners series and overlaps it, but is the one video that takes you from nothing to a LemLib project in a single sitting.

**5. [How to Set Up LemLib + PROS Like a Pro | VEX Coding Series Ep. 2](https://www.youtube.com/watch?v=82ZFOZqOUwA)**  
BennyBuildsRobots · 2026-03-21 · 18:41 · **7,198 views**

Walks the whole setup in one pass — VS Code, PROS, LemLib — then goes further than most: configuring robot ports, checking motor directions, measuring track width, and setting the drivetrain constants LemLib needs. The port-and-measurement half is where beginners actually get stuck.

**6. [How to get started with PROS and EZ template | VEX ROBOTICS | 12350X](https://www.youtube.com/watch?v=k6LFC0L4t-U)**  
Adam · 2023-08-13 · 17:14 · **13,054 views**  
⚠ *(by date)* **EZ-Template v2.1.2** era; v3.0.0 reorganised the very files this video tours

Tours the EZ-Template example project rather than installing from scratch: what each file is for, what the template already does for you, and where your own code goes. Useful as the second video after an install walkthrough.

**7. [How to setup PROS and EZ Template in Visual Studio Code](https://www.youtube.com/watch?v=pGJ-Gx9ZIuA)**  
2068B Metal Jackets · 2022-10-10 · 7:20 · **21,873 views**  
⚠ *(by date)* **PROS 3.7.x and EZ-Template v2.x**; both have changed generation since

A seven-minute install: download PROS, add EZ-Template, get a program onto the brain. No theory, no project tour. The most-watched install video in the corpus, and the fastest.

**8. [Pros + EZ Template V5RC Coding Tutorial - Part 1 Set Up](https://www.youtube.com/watch?v=XQknBNfNl58)**  
9185 / FOAB Robotics · 2024-08-13 · 11:08 · **4,727 views**  
⚠ the description links the **PROS 3.8.0** docs first, though 4.0 had shipped three months earlier

Part 1 of a five-part series aimed explicitly at teams brand new to C++ and PROS. Sets up PROS and EZ-Template; the description carries links for both PROS 3.8.0 and PROS 4.0, which is unusually careful about the version split.

**9. [Intro to Programming in VEX V5: Setting Up, Basic Structure, Configuration, and Driver Control](https://www.youtube.com/watch?v=VdTrvAvWAYg)**  
Katherine Zeng · 2025-06-08 · 28:14 · **280 views**

Twenty-eight minutes covering installation, extensions, project creation, the structure of `main.cpp`, downloading a starter template, and driver control — chaptered, and backed by a public GitHub starter template. Thorough, little-watched, and the most complete single-video introduction here.

**10. [Intro to C++ & PROS - Tutorial 0](https://www.youtube.com/watch?v=WCLxm83Ow98)**  
achintyan · 2026-06-09 · 12:02 · **221 views**

Tutorial 0 of a planned series, pitched at the C++ itself rather than at VEX: the language concepts you need before PROS makes sense. The most recent beginner entry point in the corpus, and the only one that starts from the language.

**11. [PROS Tutorials 1 - Getting Started & Program Structure](https://www.youtube.com/watch?v=MwgwUcgQmvc)**  
Michael 4411S · 2019-08-29 · 15:38 · **19,182 views**  
⚠ *(by date)* 2019, so the **PROS 3** kernel — about five years before PROS 4

The best-watched of the old guard: program structure and the PROS mental model, explained well. Targets the **PROS 3 API** and predates both PROS 4 and LemLib entirely, so treat the concepts as current and every API call as historical.

---

## 4 · PROS fundamentals

Motors, controller, pneumatics, sensors, and keeping a project readable once it is more than one file.

**12. [Learn to Code with EZ-Template in 15 Minutes | Vex Robotics Programming](https://www.youtube.com/watch?v=OqF7kcSSyAE)**  
Adam · 2025-05-31 · 17:59 · **12,785 views**

Fifteen minutes on programming against EZ-Template: the main files and their structure, defining autonomous routines, chassis movement calls, custom driver control, and the on-brain tuning menu. Dense, and the single most efficient fundamentals video here.

**13. [PROS Tutorial Ep. 3: Programming the Core API](https://www.youtube.com/watch?v=OzXxH5EfX6o)**  
Hadwyn Link · 2025-07-13 · 6:32 · **41 views**  
⚠ the description says the docs shown are **PROS 3.8.0** while 4.0 is current

Programming the PROS core API — controller, LCD, motors, pneumatics — in one sitting. The author notes in the description that the documentation shown is PROS 3.8.0 while 4.0 is current, which is exactly the flag you want and almost nobody gives.

**14. [PROS Tutorial Ep. 4: Programming Sensors and Switches](https://www.youtube.com/watch?v=6MIb4e4DVgM)**  
Hadwyn Link · 2025-08-12 · 7:57 · **51 views**

Walks the VEX sensor catalogue and what each is actually good for, with the slide deck linked publicly. Sensor coverage is the thinnest topic in this entire corpus; this is close to the only tutorial that treats it directly.

**15. [PROS Tutorial Ep 2: Segmenting The Project](https://www.youtube.com/watch?v=d3gXO6-IRkc)**  
Hadwyn Link · 2025-06-25 · 5:35 · **25 views**

Splitting a PROS project across multiple files and wiring them together with headers. A small, unglamorous topic that nothing else in the corpus covers, and the thing that breaks first when a team's codebase grows past one season.

**16. [Pros + EZ Template V5RC Coding Tutorial - Part 2 Coding a Intake](https://www.youtube.com/watch?v=mU4E-ix9YpY)**  
9185 / FOAB Robotics · 2024-08-13 · 18:38 · **2,832 views**  
⚠ **PROS 3.8.0** docs linked first (same series as rank 8)

Part 2 of the 9185 series: coding an intake under EZ-Template, from motor setup through driver bindings. Builds directly on Part 1's project and is the first video in that series where you write subsystem code of your own.

**17. [Pros + EZ Template V5RC Coding Tutorial - Part 3 Pneumatics!](https://www.youtube.com/watch?v=15GoMr60GaY)**  
9185 / FOAB Robotics · 2024-08-13 · 10:24 · **2,003 views**  
⚠ **PROS 3.8.0** docs linked first (same series as rank 8)

Part 3 of the 9185 series: pneumatics — ADI digital out, solenoid control, and toggling from a controller button. Short, specific, and the only dedicated pneumatics-in-PROS tutorial found.

---

## 5 · PID — theory and tuning

Why a robot overshoots, and what to do about it. Read the theory once; the tuning videos are the ones you come back to.

**18. [VEX Robotics PID Control: An Introduction](https://www.youtube.com/watch?v=KMSJviT2jI8)**  
Seaquam Robotics 9181 · 2024-05-11 · 15:14 · **15,942 views**

PID from first principles, aimed at a VEX audience that has not met control theory: what the proportional, integral and derivative terms each do and why a robot without them overshoots. Library- and language-agnostic, so it stays true regardless of which template you run.

**19. [VEX Auton Tutorial Part 4 - Tuning PID Controllers](https://www.youtube.com/watch?v=89Jj4shI0hc)**  
EthanMik · 2025-08-20 · 16:30 · **4,525 views**

The tuning video, not the theory video: how to actually turn kP, kI and kD on a real robot and read what the behaviour is telling you. Its description links the PurdueSIGBots wiki PID article, two PID simulators and LemLib's own tuning guide — a better reading list than most videos are videos.

**20. [PID Tuning Tutorial - 100 Sub Special](https://www.youtube.com/watch?v=K1aRWaY22cs)**  
Microwave Safe Robotics · 2026-02-07 · 6:53 · **3,314 views**

A practical tuning walkthrough from a small channel: the loop of change a constant, run it, watch what the robot does, change it again. Sits usefully alongside the EthanMik video because it shows more failed attempts.

**21. [Intro to Programming in VEX V5: PID Functions, Tuning PID](https://www.youtube.com/watch?v=KHSmOumvxbc)**  
Katherine Zeng · 2025-06-09 · 13:59 · **702 views**

Chaptered and specific: writing a `drivePID` and a `turnPID` as functions, then tuning them. Shows the controllers as code you own rather than as a library call, which is the right thing to see once before you let LemLib do it for you.

**22. [Pros + EZ Template V5RC Coding Tutorial - Part 4 EZ Lift PID](https://www.youtube.com/watch?v=2TIrZuaZd_s)**  
9185 / FOAB Robotics · 2024-08-13 · 19:04 · **2,181 views**  
⚠ **PROS 3.8.0** docs linked first (same series as rank 8)

PID applied to a lift rather than a drivetrain — holding a mechanism at a target position under load. Lift PID behaves differently from drive PID, because gravity never stops pulling, and this is the only video here that treats that case.

---

## 6 · Odometry and tracking wheels

Theory first, then the hardware, then the configuration. LemLib cannot be understood without this section.

**23. [What is Odometry? | An Introduction to the Essence of Robot Odometry Pt. 1](https://www.youtube.com/watch?v=GEZBYHVHmFQ)**  
Rex Liu · 2021-06-30 · 6:18 · **42,197 views**

Part 1 of the best explanation of odometry on YouTube for this audience: what odometry is, why wheel encoders alone are not enough, and what problem tracking wheels solve. Five years old and completely undated, because none of it is API.

**24. [Learn the Math behind Odometry | Essence of Robot Odometry Pt. 2](https://www.youtube.com/watch?v=vxSK2NYtYJQ)**  
Rex Liu · 2021-07-17 · 10:37 · **28,207 views**

Part 2: the orientation maths — how a robot derives its heading from two tracking wheels, worked through rather than asserted. This is the video that makes the arc-length derivation in the Pilons odometry paper readable.

**25. [How do robots know where they are? | Essence of Robot Odometry Pt. 3](https://www.youtube.com/watch?v=qqODIdvSGac)**  
Rex Liu · 2021-12-30 · 8:25 · **17,600 views**

Part 3: position tracking — combining heading with wheel travel to maintain an (x, y) estimate, and where the error comes from. The series ends here; together the three parts run about 25 minutes and are the theory foundation for everything LemLib does.

**26. [VEX Auton Tutorial Part 1 - Tracking Wheels](https://www.youtube.com/watch?v=ZLTW1LMl5fk)**  
EthanMik · 2025-08-20 · 10:48 · **9,654 views**

The hardware half of odometry: what tracking wheels are, how to mount them, and why placement matters. Ships Fusion 360 CAD files and links the Pilons odometry paper. Start here if the theory videos left you unsure what to actually bolt to the robot.

**27. [VEX V5 Pros Lemlib - Setting up PID & Odometry step by step | VEX V5](https://www.youtube.com/watch?v=NXcamaqI6t4)**  
STEAM Labs · 2025-08-23 · 16:55 · **7,411 views**  
✓ LemLib **v0.5** confirmed from its own transcript

Part 2 of PROS for Beginners, and the densest LemLib configuration video in the corpus: installing LemLib, building a working template, and a chaptered walk through drivetrain, odometry sensors and the PID settings LemLib expects. The chapter list in the description is worth reading before you watch.

**28. [VEX Auton Tutorial Part 2 - Setting Up Odometry VEXcode Template](https://www.youtube.com/watch?v=JFp0QZ64V_E)**  
EthanMik · 2025-08-20 · 12:51 · **7,763 views**  
⚠ **VEXcode** and the author's own mikLib, not PROS — the reasoning transfers, the code does not

Setting up odometry in the author's own `mikLib` template — which targets **VEXcode, not PROS**. The wiring, sensor configuration and tuning logic carry across; the code does not. Included because the odometry-setup reasoning is good and because it shows what the non-PROS half of the field does.

**29. [Easy Bent Linear Odometry | Creating Custom Parts using Fusion | VEX V5](https://www.youtube.com/watch?v=YdrOhny7TBY)**  
STEAM Labs · 2025-09-12 · 12:31 · **1,375 views**

Part 4 of PROS for Beginners, and almost entirely CAD rather than code: designing and laser-cutting a custom bent-linear odometry wheel casing in Fusion 360. Relevant to this list only because tracking-wheel mounting is where odometry accuracy is won or lost.

---

## 7 · LemLib — setup and use

Configuring the library and writing movements against it, plus the two alternatives to it.

**30. [VEX V5 Programming - Autonomous Programming Made Easy with LemLib | VEX V5](https://www.youtube.com/watch?v=K_jgDWgIbrM)**  
STEAM Labs · 2025-09-07 · 25:44 · **6,855 views**  
✓ LemLib **v0.5** confirmed from its own transcript

Part 3 of PROS for Beginners: writing autonomous routines with LemLib — `moveToPoint`, `turnToHeading`, chaining movements, and getting a routine to repeat. The payoff video of that series, and the clearest demonstration of what LemLib actually buys you.

**31. [Making a World-Class VEX auto using LemLib](https://www.youtube.com/watch?v=JDt0iOA2BPg)**  
Burnout Robotics · 2026-06-25 · 17:46 · **9,528 views**  
✓ LemLib **v0.5** confirmed from its own transcript

Builds a competition-grade autonomous with LemLib end to end, with the reasoning kept audible: why this movement, why that tuning, why this ordering. Eighteen minutes, recent, and the best single video for someone who can already install LemLib and wants to use it well.

**32. [Lemlib Movements- PID/Odom + PP (1380A)](https://www.youtube.com/watch?v=GY2KbtyBUo4)**  
Johan Kornet · 2024-07-29 · 0:12 · **1,466 views**

A twelve-second clip, not a tutorial: a robot running an S-curve built in path.jerryio through LemLib's pure-pursuit and motion functions. Listed because it is the shortest honest answer to what LemLib pure pursuit looks like when it works.

**33. [Welcome to Lightning |VEX Programming |PROS|](https://www.youtube.com/watch?v=2JI5_sda7eE)**  
Héctor Alonso · 2024-08-17 · 2:04 · **200 views**

Introduces Lightning, an alternative PROS template covering PID, multitasking, drivetrain functions, odometry, motion profiles and pure pursuit. Small and little-watched, but worth knowing that LemLib and EZ-Template are not the only two options.

**34. [LemLib Dev - Abstract Hardware - Stream 2](https://www.youtube.com/watch?v=wr0_ueYs8nU)**  
Liam Teale · 2024-10-05 · 4:36:25 · **372 views**  
⚠ a development stream: the code is unreleased work between v0.5.4 and v0.5.5, not any shipped API

Four and a half hours of LemLib's own author building the library's hardware-abstraction layer live, with odometry work at the end. Not a tutorial by any reading — it is the inside of the library, useful once you are modifying LemLib rather than configuring it.

---

## 8 · Autonomous routines and path building

Writing a routine, mirroring it, keeping it in files, and generating paths rather than guessing coordinates.

**35. [VEX Auton Tutorial Part 5 - Writing Autonomous](https://www.youtube.com/watch?v=HA26axr4WG8)**  
EthanMik · 2025-08-20 · 22:43 · **5,432 views**

Writing a full autonomous routine: structuring it, mirroring it for the other alliance colour, and building paths in path.jerryio. Carries a pinned correction in its description about where `mirror_all_auton_x_pos()` must go — read that before following the 13:25 mark.

**36. [Pros + EZ Template V5RC Coding Tutorial - Part 5 Auton Files](https://www.youtube.com/watch?v=jqqtNL1mDsk)**  
9185 / FOAB Robotics · 2024-08-13 · 13:52 · **2,973 views**  
⚠ **PROS 3.8.0** docs linked first (same series as rank 8)

Part 5 of the 9185 series: organising autonomous routines into their own files and selecting between them, plus an on-brain tuner snippet in the description. The file-organisation half matters more than it sounds once a team has eight routines.

**37. [Intro to Programming in VEX V5: Autonomous Functions and Autonomous Selector](https://www.youtube.com/watch?v=S4gc1T0g_zs)**  
Katherine Zeng · 2025-06-08 · 14:26 · **283 views**

Autonomous functions and, in the back half, building an autonomous selector you drive from the brain screen. Selectors are a standard competition need and this is one of only two videos here that builds one.

**38. [VEX Auton Tutorial Part 3 - Setting Up Github & User Control](https://www.youtube.com/watch?v=loy014PUDp0)**  
EthanMik · 2025-08-20 · 15:52 · **1,944 views**

Git and GitHub for a VEX team — installing Git, using VS Code's source control, and keeping user-control code under version control. The least robotics-flavoured video in the list and arguably the highest-leverage one for a team with more than one programmer.

**39. [VEX Teams of the World Use LemLib w. PATH.JERRYIO | 2024](https://www.youtube.com/watch?v=p3gm6dOOkHY)**  
PATH.JERRYIO Official Channel · 2024-05-01 · 0:44 · **6,930 views**  
⚠ *(by date)* published five days before LemLib v0.5.0 — the **only genuinely v0.4-era** entry here

A showcase rather than a tutorial: twenty-odd teams' autonomous routines built with LemLib and path.jerryio, from the path tool's own channel. Watch it to see what the pairing is capable of and to recognise the workflow, not to learn the tool.

**40. [Pure Pursuit Path Tracking Algorithm](https://www.youtube.com/watch?v=XXe81_lfgwo)**  
Zechariah · 2022-12-26 · 0:13 · **15,222 views**

Thirteen seconds of a pure-pursuit-plus-Bézier path planner driving a robot. A reference clip for what the algorithm produces, with no explanation attached.

---

## 9 · Tooling — planners, brain screen, editor

The things around the code: path planners, the V5 brain display, and editor support.

**41. [2654E Programming Explainer Videos - #2 Path Planner Application](https://www.youtube.com/watch?v=UII8AaUKOYQ)**  
2654E Echo · 2025-05-09 · 5:12 · **2,480 views**

Team 2654E's own path-planner application, explained by the person who wrote it — what it generates and how it feeds the robot's autonomous. Part of a notebook-backed series; the full notebook is linked and is denser than the video.

**42. [PATH.JERRYIO Showcase](https://www.youtube.com/watch?v=tUIhk9aWYTI)**  
255Dinos · 2024-05-09 · 6:35 · **1,827 views**

A walkthrough of path.jerryio from a team that uses it: laying down control points, shaping the curve, exporting to code. The practical companion to the official showcase video.

**43. [VEX EZPATH | The Ultimate VEX V5 Autonomous Path Planner](https://www.youtube.com/watch?v=kHsvuUsigpo)**  
CrappyPlanet · 2026-10-02 · 7:36 · **786 views**

Introduces EZPATH, a newer VEX V5 autonomous path planner, with its feature list in the description. Recent enough that it is still unproven; included so the list is not a one-tool monoculture around path.jerryio.

**44. [Displaying images on VEX v5 brain PROS 4.2](https://www.youtube.com/watch?v=TMcAzTsPj2w)**  
Valor · 2025-09-05 · 6:37 · **1,348 views**

Displaying an image on the V5 brain screen using **LVGL 9.2 with PROS 4.2** — the current combination. Brain-screen work is where PROS version drift bites hardest, and this is the one video in the corpus pinned to current versions.

**45. [Vex Pros LVGL tutorial 1, Images.](https://www.youtube.com/watch?v=xpO4SOFWeyE)**  
Mavric · 2023-12-11 · 4:49 · **2,043 views**  
⚠ *(by date)* predates PROS 4; the bundled **LVGL** version and the display API have both moved

The same job — images on the brain screen via the LVGL built into PROS — but from 2023 and against the older LVGL that PROS then bundled. Useful as the gentler introduction; expect the API calls to have moved.

**46. [Code Extension Update: Red and Blue Auton Capture in My Vex PROs Helper Extension](https://www.youtube.com/watch?v=TjRUuoxn9Hk)**  
Hayden · 2026-11-27 · 1:23 · **24 views**

A free VS Code and Cursor extension for PROS teams, updated here to capture separate red and blue autonomous slots so both match routines can be tested without editing code. Twenty-four views and five days old at the time of writing — early, but it is the only editor-tooling entry that exists.

---

## 10 · Beyond LemLib

Where to go once configuring a motion library is no longer the hard part.

**47. [2654E Echo Programming Series Introduction/Video #0](https://www.youtube.com/watch?v=cPSeD2f9qzw)**  
2654E Echo · 2025-05-09 · 9:05 · **3,043 views**

Video 0 of 2654E's programming series: what the team's software stack is and why, with a public engineering notebook behind it. The on-ramp to the most technically ambitious VEX programming content found in this search.

**48. [2654E Echo Programming In VEX Explanation Video 3 - Command Based Programming](https://www.youtube.com/watch?v=SkATAKs0lK4)**  
2654E Echo · 2025-05-14 · 18:35 · **1,808 views**

Command-based programming applied to VEX — structuring subsystems and actions as composable commands rather than as sequential autonomous code. An FRC-native pattern, rare in V5RC, and a genuine step beyond what LemLib asks you to think about.

**49. [2654E Echo - Monte Carlo Localization Explanation Video](https://www.youtube.com/watch?v=ouXiIGg-FsU)**  
2654E Echo · 2025-05-09 · 20:33 · **9,466 views**

Monte Carlo localization on a V5 robot: estimating position from distance sensors against a field model instead of trusting odometry alone. Twenty minutes, source code linked, and the most advanced localization content found in this search.

---

## 11 · What is at risk of being outdated

Tutorials are not season-bound, but toolchains move. These are the upstream dates every
claim below rests on, read from the GitHub release APIs on 2026-12-05:

| Release | Date | Why it matters |
|---|---|---|
| LemLib v0.5.0 | 2024-05-06 | the v0.4 → v0.5 API break |
| LemLib v0.5.6 | 2025-06-18 | the newest release; there is no v0.6 |
| PROS 4.0.7 | 2024-05-06 | the 3.x → 4.x kernel break |
| PROS 4.2.3 | 2026-11-06 | the newest release |
| EZ-Template v3.0.0 | 2024-01-29 | the v2 → v3 reorganisation |
| EZ-Template v3.2.2 | 2025-01-01 | the newest stable; v4.0.0 is still in beta |

**LemLib is in far better shape than a first glance suggests.** v0.5.0 shipped
2024-05-06, and v0.5.6 (June 2025) is still the newest release — there is no v0.6 to be
behind. Exactly one entry in this list predates the v0.4 → v0.5 break, by five days, and
four more are confirmed v0.5 from their own transcripts, which contain `moveToPoint`,
`turnToHeading` and `ControllerSettings` and no v0.4 name anywhere. The LemLib half of
this corpus is current.

**PROS is where the real break sits.** PROS 4.0.7 shipped 2024-05-06, the same day as
LemLib v0.5.0, and 4.2.3 is current. Code written against the 3.8.0 docs will not all
compile. Six entries below are 3.8.0-shaped, five of them one series.

**EZ-Template v4.0.0 has been in beta since August 2026** and is not flagged below,
because v3.2.2 is still the newest stable. When v4 ships, the six EZ-Template entries
here become the previous generation in one step.

`⚠` is a warning the video or its description states itself; `⚠ (by date)` is inferred
from the publish date against the table above and is a prompt to check, not a fact.

| Rank | Video | Published | Grade | Risk |
|---:|---|---|---|---|
| 2 | [VEX Over Under \| JAR Template for Vexcode V5 Pro](https://www.youtube.com/watch?v=4HUZV4bqKJ0) | 2023-07-10 | confirmed | **VEXcode Pro V5**, not PROS — listed as the contrast case |
| 6 | [How to get started with PROS and EZ template \| VEX ROBOTICS \| 12350X](https://www.youtube.com/watch?v=k6LFC0L4t-U) | 2023-08-13 | dated | **EZ-Template v2.1.2** era; v3.0.0 reorganised the very files this video tours |
| 7 | [How to setup PROS and EZ Template in Visual Studio Code](https://www.youtube.com/watch?v=pGJ-Gx9ZIuA) | 2022-10-10 | dated | **PROS 3.7.x and EZ-Template v2.x**; both have changed generation since |
| 8 | [Pros + EZ Template V5RC Coding Tutorial - Part 1 Set Up](https://www.youtube.com/watch?v=XQknBNfNl58) | 2024-08-13 | confirmed | the description links the **PROS 3.8.0** docs first, though 4.0 had shipped three months earlier |
| 11 | [PROS Tutorials 1 - Getting Started & Program Structure](https://www.youtube.com/watch?v=MwgwUcgQmvc) | 2019-08-29 | dated | 2019, so the **PROS 3** kernel — about five years before PROS 4 |
| 13 | [PROS Tutorial Ep. 3: Programming the Core API](https://www.youtube.com/watch?v=OzXxH5EfX6o) | 2025-07-13 | confirmed | the description says the docs shown are **PROS 3.8.0** while 4.0 is current |
| 16 | [Pros + EZ Template V5RC Coding Tutorial - Part 2 Coding a Intake](https://www.youtube.com/watch?v=mU4E-ix9YpY) | 2024-08-13 | confirmed | **PROS 3.8.0** docs linked first (same series as rank 8) |
| 17 | [Pros + EZ Template V5RC Coding Tutorial - Part 3 Pneumatics!](https://www.youtube.com/watch?v=15GoMr60GaY) | 2024-08-13 | confirmed | **PROS 3.8.0** docs linked first (same series as rank 8) |
| 22 | [Pros + EZ Template V5RC Coding Tutorial - Part 4 EZ Lift PID](https://www.youtube.com/watch?v=2TIrZuaZd_s) | 2024-08-13 | confirmed | **PROS 3.8.0** docs linked first (same series as rank 8) |
| 28 | [VEX Auton Tutorial Part 2 - Setting Up Odometry VEXcode Template](https://www.youtube.com/watch?v=JFp0QZ64V_E) | 2025-08-20 | confirmed | **VEXcode** and the author's own mikLib, not PROS — the reasoning transfers, the code does not |
| 34 | [LemLib Dev - Abstract Hardware - Stream 2](https://www.youtube.com/watch?v=wr0_ueYs8nU) | 2024-10-05 | confirmed | a development stream: the code is unreleased work between v0.5.4 and v0.5.5, not any shipped API |
| 36 | [Pros + EZ Template V5RC Coding Tutorial - Part 5 Auton Files](https://www.youtube.com/watch?v=jqqtNL1mDsk) | 2024-08-13 | confirmed | **PROS 3.8.0** docs linked first (same series as rank 8) |
| 39 | [VEX Teams of the World Use LemLib w. PATH.JERRYIO \| 2024](https://www.youtube.com/watch?v=p3gm6dOOkHY) | 2024-05-01 | dated | published five days before LemLib v0.5.0 — the **only genuinely v0.4-era** entry here |
| 45 | [Vex Pros LVGL tutorial 1, Images.](https://www.youtube.com/watch?v=xpO4SOFWeyE) | 2023-12-11 | dated | predates PROS 4; the bundled **LVGL** version and the display API have both moved |

**Checked and cleared.** These 4 use LemLib and were confirmed to be on
**v0.5** from their own transcripts, not from their dates:

| Rank | Video | Published | v0.5-only API names in the transcript |
|---:|---|---|---|
| 4 | [VEX V5 Tutorial: Setting Up PROS with LemLib – Step-by-Step Guide](https://www.youtube.com/watch?v=4DwnphVdJZY) | 2025-01-15 | `moveToPoint`, `turnToHeading`, `turnToPoint`, `ControllerSettings`, angular controller |
| 27 | [VEX V5 Pros Lemlib - Setting up PID & Odometry step by step \| VEX V5](https://www.youtube.com/watch?v=NXcamaqI6t4) | 2025-08-23 | `moveToPoint`, `turnToHeading`, angular controller |
| 30 | [VEX V5 Programming - Autonomous Programming Made Easy with LemLib \| VEX V5](https://www.youtube.com/watch?v=K_jgDWgIbrM) | 2025-09-07 | `moveToPoint`, `turnToHeading` |
| 31 | [Making a World-Class VEX auto using LemLib](https://www.youtube.com/watch?v=JDt0iOA2BPg) | 2026-06-25 | `moveToPoint`, `turnToHeading` |

---

## 12 · What is wrong, unverified or unfinished

- **Summaries are not verified against the video content.** They were written from each
  video's own title, description and chapter list, read from
  `window.ytInitialPlayerResponse` on its watch page. Nobody watched 49 videos.
- **Not one tutorial here names its LemLib or PROS version out loud.** Every version call
  in §11 is therefore either read off the API names used — four of them, graded
  `confirmed` — or inferred from the publish date against the release table, graded
  `(by date)`. The first version of this document inferred all of them from a guessed
  release history and got the v0.4 → v0.5 boundary wrong by about eight months, which
  marked rank 4 stale while it was in fact current. Trust the grade column.
- **The transcript evidence covers only seven videos.** Transcripts were to hand
  for seven of the 49, so the other 42 entries could not be checked the same way.
  Three of the seven — ranks 1, 3 and 5 — write no movement code at all, so they
  confirm nothing either way.
- **The release dates are a 2026-12-05 snapshot** of the GitHub release APIs for
  `LemLib/LemLib`, `purduesigbots/pros` and `EZ-Robotics/EZ-Template`. EZ-Template v4 was
  in beta on that date; if it has since shipped, six entries need re-grading.
- **View counts are a 2 December 2026 snapshot** and keep moving. Ranks were not assigned
  by view count, so drift matters less here than it did in the Override research, but the
  numbers printed above will age.
- **The category labels are one judgement call each.** A LemLib configuration video that
  spends half its time on odometry sensors could sit under either heading; `odometry` and
  `lemlib` in particular shade into one another.
- **No Chinese-language corpus was found.** `VEX PROS 编程`, `LemLib 教程` and
  `VEX V5 自动程序 编程教程` all returned the same English results as their English
  equivalents. Either it is not on YouTube or it is titled in ways these queries miss.
- **OkapiLib is absent.** Searching `okapilib VEX` returned no OkapiLib content at all —
  only unrelated VEX Override match footage. The contrast with LemLib's predecessor could
  not be drawn from YouTube.
- **Sensors, tasks and debugging are thin.** One video covers the sensor catalogue
  (rank 14), none covers PROS tasks and FreeRTOS multitasking directly, and none covers
  reading the PROS terminal to debug a program. These are gaps in YouTube, not in the search.
- **Spanish-language material was found and excluded.** `VEX para TODOS` runs a
  PROS + EZ-Template series in Spanish; the brief scoped this to English and Chinese.
