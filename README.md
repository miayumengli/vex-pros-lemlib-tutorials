# vex-pros-lemlib-tutorials — a reading order for VEX V5 programming

**49 YouTube tutorials on PROS and LemLib, ranked, summarized and arranged as a syllabus
you can read top to bottom.** For a V5RC team that has decided to move off VEXcode — or is
still deciding — and wants to know which videos are worth the evening and which teach an
API that has since moved.

> **→ [`video-lists.md`](video-lists.md) is the list.** Nine sections in learning order,
> every entry with a one-to-three sentence summary, a version warning where the code shown
> is at risk, and a tick where the current API was confirmed from the video's own
> transcript.

**PROS** is Purdue ACM SIGBots' C++ environment for the VEX V5 brain, the alternative to
VEXcode. **LemLib** is the open-source PROS template that supplies odometry, PID, pure
pursuit and a boomerang controller. **EZ-Template** is the other widely used template and
appears throughout. Gathered 2 December 2026; version calls checked 5 December 2026.

---

## 1 · Where to start

**Start at rank 3** — [Get started with PROS for beginners](https://www.youtube.com/watch?v=LdUyBrVeLps)
— if you want to begin immediately. **Start at rank 1** if you have not yet chosen between
PROS, VEXcode, EZ-Template and LemLib, because that is the decision everything downstream
depends on.

The nine sections are a learning order, not a ranking of quality. Within a section, rank
is a judgement about usefulness first and view count second.

| # | Section | What it covers |
|---:|---|---|
| 1 | Choosing a toolchain | What you are choosing between, and what the other half of the community runs instead |
| 2 | Getting started | PROS in VS Code, a project that builds, a program on the brain |
| 3 | PROS fundamentals | Motors, controller, pneumatics, sensors, multi-file projects |
| 4 | PID | Why a robot overshoots, and how to tune it |
| 5 | Odometry | Theory, then tracking-wheel hardware, then configuration |
| 6 | LemLib | Configuring the library and writing movements against it |
| 7 | Autonomous | Writing and mirroring routines, keeping them in files, generating paths |
| 8 | Tooling | Path planners, the V5 brain display, editor support |
| 9 | Beyond LemLib | Command-based structure, Monte Carlo localization |

---

## 2 · What is in this repo

| File | What it is |
|---|---|
| [`video-lists.md`](video-lists.md) | **The document.** All 49 entries in the nine sections above, with summaries, version warnings and a table of what is at risk of being outdated. Read this one |
| [`videos.csv`](videos.csv) | The same 49 as data: rank, title, channel, category, publish date, duration, views, URL |
| [`summaries.tsv`](summaries.tsv) | `video_id` → summary, tab-separated. Hand-written, one per video |

`videos.csv` and `video-lists.md` are generated and should not be hand-edited;
`summaries.tsv` is written by hand. All three join on `video_id` — the eleven characters
after `?v=` in a YouTube URL — never on title and never on rank order.

The rankings, categories and summaries here are released under the MIT licence
([`LICENSE`](LICENSE)) — use them, fork them, build on them. The videos themselves belong to
their uploaders; nothing here republishes their content, only links to it with a note on
what each one teaches.

### The columns of `videos.csv`

| Column | Meaning |
|---|---|
| `rank` | Position in the reading order, `1..49`. **Not a view-count ranking.** Ranks run in section order, so rank 1–2 are "choosing a toolchain" and rank 47–49 are "beyond LemLib" |
| `title` | The video's own title, verbatim |
| `channel` | The uploader, as YouTube reports it |
| `category` | Which of the nine sections the row belongs to. Rows of one category are contiguous; the generator refuses to run if they are not, because that would quietly turn a syllabus back into a list |
| `published` | ISO `YYYY-MM-DD`, read from the video's own page rather than from a search result card |
| `duration` | `M:SS` or `H:MM:SS` |
| `views` | View count as of 2 December 2026. A snapshot; it keeps moving |
| `url` | Full `https://www.youtube.com/watch?v=…` |

### The two marks in `video-lists.md`

- **⚠** — the API or syntax shown is at risk. 14 entries carry one. `⚠` alone means the
  video or its description says so itself; `⚠ (by date)` is inferred from the publish date
  against the upstream release table and is a prompt to check, not a fact. The distinction
  exists because the first pass of this research got it wrong — see §4.
- **✓** — the video's own transcript proves it is on current LemLib. Four are.

---

## 3 · How the list was built

**Candidates came from YouTube search; facts came from each video's own watch page.**
Search result cards round publish dates to "1y ago" and are not safe to quote. Every
`publishDate`, `viewCount`, `lengthSeconds` and `author` here was read from
`window.ytInitialPlayerResponse` on the video's own page:

```javascript
const p = window.ytInitialPlayerResponse || {},
      d = p.videoDetails || {},
      m = (p.microformat || {}).playerMicroformatRenderer || {};
({ i: d.videoId, t: d.title, a: d.author, v: d.viewCount,
   l: d.lengthSeconds, pb: (m.publishDate || '').slice(0, 10) })
```

**The DOM extractor anchors on the link and walks up**, rather than on a component name:

```javascript
document.querySelectorAll('a[href*="/watch?v="]').forEach(a => {
  const id = (a.href.match(/[?&]v=([\w-]{11})/) || [])[1];
  const box = a.closest('yt-lockup-view-model, ytd-video-renderer, .yt-lockup-view-model-wiz');
  // ...
});
```

Keying on a single component name is how an earlier sweep silently returned zero rows when
YouTube switched its result markup from `ytd-video-renderer` to `yt-lockup-view-model`
mid-session.

**Metadata was fetched, not navigated to.** Rather than opening 73 watch pages, each page
was pulled with `fetch('/watch?v=' + id)` from an already-open YouTube tab and the player
response parsed out of the returned HTML — same origin, same numbers, roughly twelve videos
per round trip instead of one.

Sixteen queries were run, in English and in Chinese. About 73 videos had their watch-page
metadata read; a further sixty-odd ids were rejected from the search card alone.

**No date window was applied**, unlike season-bound VEX research. A good odometry explainer
from 2021 is still a good odometry explainer; a PROS 3 install walkthrough from 2019 is
not, and is flagged rather than dropped.

---

## 4 · What is wrong, unverified or unfinished

- **No summary was verified against the video.** All 49 were written from the title,
  description and chapter list. Nobody watched 49 videos.
- **Not one tutorial here names its LemLib or PROS version out loud.** Every version call
  is therefore either read off the API names used — four of them, graded `confirmed` — or
  inferred from the publish date against the release table, graded `(by date)`. The first
  version of this research inferred all of them from a guessed release history and got the
  LemLib v0.4 → v0.5 boundary wrong by about eight months, which marked rank 4 — the
  most-recommended LemLib setup video here — stale while it was in fact current. v0.5.0
  shipped 2024-05-06. Trust the grade column.
- **Transcript evidence covers seven videos only**, so the other 42 could not be checked
  the same way. Three of the seven write no movement code at all and so confirm nothing.
- **Upstream release dates are a 2026-12-05 snapshot** of the GitHub release APIs for
  `LemLib/LemLib`, `purduesigbots/pros` and `EZ-Robotics/EZ-Template`. EZ-Template v4.0.0
  was in beta on that date with v3.2.2 the newest stable; when v4 ships, the six
  EZ-Template entries here become the previous generation at once.
- **View counts are a 2 December 2026 snapshot** and keep moving. Ranks were not assigned
  by view count, so drift matters less than it would in a popularity ranking, but the
  printed numbers will age.
- **Category labels are one judgement call each.** A LemLib configuration video that spends
  half its time on odometry sensors could sit under either heading; `odometry` and `lemlib`
  in particular shade into one another.
- **No Chinese-language material was found.** `VEX PROS 编程`, `LemLib 教程` and
  `VEX V5 自动程序 编程教程` all returned the same English videos as their English
  equivalents. Either it is not on YouTube or it is titled in ways these queries miss.
- **OkapiLib is absent entirely.** `okapilib VEX` returned no OkapiLib content, so the
  contrast with LemLib's predecessor could not be drawn.
- **Sensors, PROS tasks and debugging are thin** — one video on the sensor catalogue, none
  on FreeRTOS tasks, none on reading the PROS terminal. These are gaps in YouTube, not in
  the search.
- **Spanish material was found and left out.** `VEX para TODOS` runs a PROS + EZ-Template
  series in Spanish; this survey was scoped to English and Chinese.
- **Nine videos were screened, judged real teaching material, and still cut** to keep the
  list at a readable length — mostly 2018-era PROS 2 tutorials and duplicate install
  walkthroughs. They are not recorded anywhere; revisiting the cut line means running the
  search again.
- **The generated files cannot be reproduced from this repo.** The generator reads a
  hand-maintained ranking file that is not published here, so a clone can read
  `video-lists.md` but cannot rebuild it.
