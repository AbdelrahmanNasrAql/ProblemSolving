# VJudge Setup & Exact Field-by-Field Configs (Both Plans)

This guide gives you the **exact value to type or select in every VJudge form field** to mirror **Plan 1 (Easy → Hard)** and **Plan 2 (Topic-by-Topic)** inside a **private solo VJudge Group**.

> **Note on Phase 0 (Assiut Newcomers):**
> Codeforces Group contests (`codeforces.com/group/MWSDmqGsZm`) are private to that Codeforces Group, so VJudge cannot import them. Complete **Phase 0** directly on Codeforces, and use VJudge for all **`1★`–`5★` Gyms** below.

---

## 1. Create Your VJudge Group (Exact Fields)

1. Log in to [vjudge.net](https://vjudge.net) → click **Group** (top menu) → **Create Group**.
2. Fill in every field with these exact values:

| Field | Exact Value to Enter / Select | Why |
| :--- | :--- | :--- |
| **Group Name** | `PS-Roadmap` | Clean name for your training workspace |
| **Short Name** *(if shown)* | `ps-roadmap` | Used in your group URL |
| **Join Policy / Access** | `Private` *(or `Invite Only`)* | Keeps the group solo so no one else joins |
| **Brief** | `Personal C++ Problem Solving Roadmap (Plan 1: Easy->Hard + Plan 2: By Topic).` | Short 1-line summary shown on the group card |
| **Introduction** *(Markdown)* | Paste the Markdown block below | Full formatted rules shown on the group home page |

**Copy-paste for `Introduction` (Markdown):**
```markdown
### Training Plans
- **Plan 1 (Easy → Hard):** Timed Gyms (`1★` → `5★`), sorted by AC count.
- **Plan 2 (Topic-by-Topic):** 14-day practice sheets ordered easiest → hardest inside each topic.

### Core Rules
1. **30-Minute Rule:** If stuck for 30 min, read the editorial until you see the key idea, close it, and code from scratch.
2. **Upsolve:** After every timed session, upsolve **1–2** missed problems the next day.
3. **Weekly Review:** Re-solve editorial-assisted problems cold on Review Day.
```

3. Click **Submit / Create**.

---

## 2. Naming Convention & Which Gyms to Create

### Naming Convention
Use zero-padded numbers (`01, 02, ...`) so VJudge sorts your sheets in exact training order:

- **Plan 1 (Easy → Hard):** `P1-S<Stage>-<Order> | <Contest Name> (<Rating>)`
  - Example: `P1-S1-01 | Asu Coding Cup 4 (1★)`
- **Plan 2 (Topic-by-Topic):** `P2-T<Topic>-<Order> | <Contest Name> (<Rating>)`
  - Example: `P2-T5-03 | AlgorithmsThread Trees (3★)`
- **Shared Gyms** *(appear in both Plan 1 & Plan 2, like `102397` or `102961`)*:
  - **Only create it ONCE** in your group (use `[P1-S1 / P2-T1] Asu Coding Cup 4 (1★)` or just its Plan 1 name).

### Which Gyms Should You Create?
- **Never create for Phase 0** (Assiut Newcomers `MWSDmqGsZm` stays on Codeforces directly).
- **Don't create all 35 Gyms on day 1.** Create **only 2–3 Gyms ahead** as you progress.
- **Create these first 3 Gyms when starting Stage 1 / Topic 1–2:**
  1. `102397` — Asu Coding Cup 4 (`1★`)
  2. `102697` — CodeRams Practice Problem Archive (`1★`)
  3. `102961` — CSES Sorting & Searching (`2★`)

---

## 3. How to Create a Contest (Exact Fields)

Inside your `PS-Roadmap` group → click the **Contests** tab → click **Create Contest**.

Fill in the top half of the form using **Option A (Plan 1 Timed)** or **Option B (Plan 2 Topic Practice)** below, then add the problems at the bottom (Section 4).

### Option A — Plan 1 (Easy → Hard, Timed Contest)
| Field | Exact Value to Enter / Select | Notes |
| :--- | :--- | :--- |
| **Type** | `Classical` | Standard contest mode |
| **Group** | `PS-Roadmap` | Attaches the sheet to your group |
| **Openness** | `Group Only` *(or `Private`)* | Keeps it visible only to you |
| **Title** | Copy exact `Title` from Section 5 (e.g., `P1-S1-01 \| Asu Coding Cup 4 (1★)`) | Keeps Plan 1 ordered cleanly |
| **Begin Time** | Current date & time (when you start) | e.g. `2026-12-05 14:00:00` |
| **Length** | Copy exact **Length** from Section 5 (e.g., `02:30:00`) | Matches your stage timebox |
| **Participant Mode** | `Individual` *(or `Solo`)* | Solo training |
| **Rank Rule** | `ICPC` | Ranked by AC count + 20-min penalty |
| **Freeze Setting** | `No Freeze` *(or `0`)* | No scoreboard freeze needed for solo training |
| **Description** *(Markdown)* | Paste Option A Description below | Shows on contest overview page |
| **Announcement** *(Markdown)* | Paste Option A Announcement below | Shows as contest rules banner |

**Copy-paste for Option A `Description` (Markdown):**
```markdown
### Plan 1 — Timed Contest Session
- **Goal:** Solve the easiest problems first (check Codeforces Gym standings sorted by AC count).
- **Skip for now:** Problems with <5% solve rate or unknown advanced topics.
```

**Copy-paste for Option A `Announcement` (Markdown):**
```markdown
1. **During contest:** No editorials. Focus on clean, bug-free implementation.
2. **Next day (Upsolve):** Pick 1–2 missed problems → 30-min rule → editorial → code from scratch.
3. **Log results** in `training-plan/PROGRESS_TRACKER.md`.
```

### Option B — Plan 2 (Topic-by-Topic, 14-Day Practice Sheet)
| Field | Exact Value to Enter / Select | Notes |
| :--- | :--- | :--- |
| **Type** | `Classical` | Standard contest mode |
| **Group** | `PS-Roadmap` | Attaches the sheet to your group |
| **Openness** | `Group Only` *(or `Private`)* | Keeps it visible only to you |
| **Title** | Copy exact `Title` from Section 6 (e.g., `P2-T1-01 \| Asu Coding Cup 4`) | One VJudge contest per Gym |
| **Begin Time** | Current date & time | Start immediately |
| **Length** | `336:00:00` *(14 days)* | Untimed topic study |
| **Participant Mode** | `Individual` *(or `Solo`)* | Solo training |
| **Rank Rule** | `ICPC` | Standard AC/WA tracking |
| **Freeze Setting** | `No Freeze` *(or `0`)* | No scoreboard freeze needed |
| **Description** *(Markdown)* | Paste Option B Description below | Shows on contest overview page |
| **Announcement** *(Markdown)* | Paste Option B Announcement below | Shows as contest rules banner |

**Copy-paste for Option B `Description` (Markdown):**
```markdown
### Plan 2 — Topic Practice Sheet
- **Mode:** Untimed topic mastery (work top-down from easiest to hardest).
- **Target:** Solve 60–70% on first pass; save hardest 20–30% for weekly Review Day.
```

**Copy-paste for Option B `Announcement` (Markdown):**
```markdown
1. **30-Minute Rule:** Stuck for 30 min → read editorial until you see the idea → close it → code from scratch.
2. **Revisit:** Mark any editorial-assisted problem in `PROGRESS_TRACKER.md` and re-solve cold on Review Day.
```

*(Note: After the timer ends on any VJudge `Classical` contest, VJudge still lets you submit in **Practice / Upsolve** mode—so you can always upsolve missed problems on the same sheet.)*

---

## 4. Add Problems Inside the Contest (Exact Fields)

At the bottom of the **Create Contest** page, under **Problems**, click **Add Problem** for each problem (`A`, `B`, `C`, ...):

1. Open `https://codeforces.com/gym/<Gym ID>` in a second browser tab to see the last problem letter (e.g., `A` through `J`).
2. Fill in each row:

| Field | Exact Value to Enter / Select | Notes |
| :--- | :--- | :--- |
| **OJ** | `Gym` | **Must be `Gym`**, not `CodeForces` |
| **Prob Num** | `<GymID><Letter>` (e.g., `102397A`, `102397B`, ...) | No space or dash between ID and letter |
| **Alias** | *(Leave empty)* | Keeps the original problem title visible |
| **Weight** | `1` *(default)* | Standard 1 point per solved problem |

3. Click **Submit / Create** at the bottom to publish the contest.

*(Tip: Do **not** create all 35 contests on day 1—just create the next 2–3 sheets you are actually about to solve.)*

---

## 5. Plan 1 (Easy → Hard) & Shared Sheets — Exact Titles & Lengths

### Stage 1 (`1★`) Sheets
| Exact `Title` to Paste | Gym ID | Exact `Length` | Note | Goal |
| :--- | :--- | :-: | :--- | :--- |
| `[P1-S1-01 / P2-T01-01] \| Asu Coding Cup 4 (1★)` | `102397` | `02:30:00` | Shared | Solve top 6–8, upsolve 2 next day |
| `[P1-S1-02 / P2-T01-02] \| CodeRams Practice Problem Archive (1★)` | `102697` | `03:00:00` | Shared | Solve easiest 10+ |
| `[P1-S1-03 / P2-T01-03] \| OPEI 2021 - Junior (1★)` | `103324` | `02:30:00` | Shared | Solve 60%+, upsolve 2 |
| `P1-S1-04 \| CPC External Problemset (1★)` | `105847` | `02:30:00` | Plan 1 | Solve 60%+, upsolve 2 |
| `P1-S1-05 \| Intra-IUT Junior Programming Contest 2026 (1★)` | `106539` | `03:00:00` | Plan 1 | Solve 60%+, upsolve 2 |
| `[P1-S1-06 / P2-T06-01] \| UFBA - DSU Training Contest (1★)` | `102078` | `02:30:00` | Shared | Solve all DSU problems |

### Stage 2 (`2★`) Sheets
| Exact `Title` to Paste | Gym ID | Exact `Length` | Note | Goal |
| :--- | :--- | :-: | :--- | :--- |
| `[P1-S2-01 / P2-T03-01] \| CSES Sorting and Searching (2★)` | `102961` | `336:00:00` *(14 days)* | Shared | First 10–15 problems |
| `[P1-S2-02 / P2-T03-02] \| CodeBrew : Freshers Contest 2022 (2★)` | `103785` | `03:00:00` | Shared | Solve 3–5, upsolve 2 |
| `[P1-S2-03 / P2-T06-02] \| 7th BIT Campus Contest Junior (2★)` | `102426` | `03:00:00` | Shared | Solve 3–5, upsolve 2 |
| `P1-S2-04 \| Syrian Private Univ CPC 2015 (2★)` | `101020` | `04:00:00` | Plan 1 | Solve 4+, upsolve 2 |
| `P1-S2-05 \| Al-Baath Training Camp Contest-1 (2★)` | `101028` | `04:00:00` | Plan 1 | Solve 4+, upsolve 2 |
| `P1-S2-06 \| Pacific Northwest Regional Div. 2 2015 (2★)` | `100819` | `04:00:00` | Plan 1 | Solve 4+, upsolve 2 |
| `P1-S2-07 \| ECNA 2005 (2★)` | `100650` | `04:00:00` | Plan 1 | Solve 3–5, upsolve 1–2 |
| `[P1-S2-08 / P2-T05-01] \| Codedigger Training -String (2★)` | `102766` | `168:00:00` *(7 days)* | Shared | Top 5–7 string problems |
| `[P1-S2-09 / P2-T11-01] \| Interactive Problem Training (2★)` | `101021` | `72:00:00` *(3 days)* | Shared | All interactive problems |

### Stage 3 (`3★`) Sheets
| Exact `Title` to Paste | Gym ID | Exact `Length` | Note | Goal |
| :--- | :--- | :-: | :--- | :--- |
| `[P1-S3-01 / P2-T05-02] \| ECPC 2013 (3★)` | `100283` | `05:00:00` | Shared | Solve 4+, upsolve 2 |
| `[P1-S3-02 / P2-T03-03] \| Samara SAU Quarterfinal 2012 (3★)` | `100090` | `05:00:00` | Shared | Solve 4–6, upsolve 2 |
| `P1-S3-03 \| V Samara Regional 2012 (3★)` | `100030` | `05:00:00` | Plan 1 | Solve 4–6, upsolve 2 |
| `[P1-S3-04 / P2-T06-03] \| VI Samara Regional 2013 (3★)` | `100187` | `05:00:00` | Shared | Solve 4–6, upsolve 2 |
| `P1-S3-05 \| VII Samara Regional 2014 (3★)` | `100460` | `05:00:00` | Plan 1 | Solve 4–6, upsolve 2 |
| `[P1-S3-06 / P2-T07-03] \| AlgorithmsThread Tree Basics (3★)` | `102694` | `336:00:00` *(14 days)* | Shared | Solve all tree basics |
| `[P1-S3-07 / P2-T09-01] \| Codedigger -Number Theory (3★)` | `102767` | `336:00:00` *(14 days)* | Shared | Top 5–6 NT problems |
| `[P1-S3-08 / P2-T08-01] \| DP, SPbSU 2024 Training 1 (3★)` | `105239` | `336:00:00` *(14 days)* | Shared | Top 5–6 DP problems |
| `[P1-S3-09 / P2-T08-02] \| DP, SPbSU 2024 Training 2 (3★)` | `105244` | `336:00:00` *(14 days)* | Shared | Top 5–6 DP problems |
| `[P1-S3-10 / P2-T09-02] \| Combinatorics Brazil 2025 (3★)` | `105669` | `336:00:00` *(14 days)* | Shared | Top 5–6 combinatorics |

### Stage 4 (`4★`) & Stage 5 (`5★`) Sheets
| Exact `Title` to Paste | Gym ID | Exact `Length` | Note | Goal |
| :--- | :--- | :-: | :--- | :--- |
| `P1-S4-01 \| NCPC 2012 (4★)` | `100112` | `05:00:00` | Plan 1 | Solve 4+, upsolve 2 |
| `P1-S4-02 \| NEERC Eastern Subregional 2012-2013 (4★)` | `100107` | `05:00:00` | Plan 1 | Solve 4+, upsolve 2 |
| `P1-S4-03 \| NEERC Southern Subregional 2012-2013 (4★)` | `100109` | `05:00:00` | Plan 1 | Solve 4+, upsolve 2 |
| `P1-S4-04 \| NEERC 2011 (4★)` | `100085` | `05:00:00` | Plan 1 | Solve 4+, upsolve 1–2 |
| `[P1-S4-05 / P2-T09-04] \| Geometry Special 2018 (4★)` | `101793` | `336:00:00` *(14 days)* | Shared | Top 3–4 (basic 2D/hull) |
| `P1-S5-01 \| ACM-ICPC World Finals 2011 (5★)` | `101175` | `05:00:00` | Plan 1 | Solve 2–4, upsolve 1 |
| `P1-S5-02 \| ACM-ICPC World Finals 2012 (5★)` | `101205` | `05:00:00` | Plan 1 | Solve 2–4, upsolve 1 |
| `P1-S5-03 \| ACM-ICPC World Finals 2013 (5★)` | `101208` | `05:00:00` | Plan 1 | Solve 2–4, upsolve 1 |
| `P1-S5-04 \| ACM-ICPC World Finals 2016 (5★)` | `101242` | `05:00:00` | Plan 1 | Solve 2–4, upsolve 1 |
| `P1-S5-05 \| Petrozavodsk Saratov SU 2010-2011 (5★)` | `100016` | `05:00:00` | Plan 1 | Solve 2–4, upsolve 1 |

---

## 6. Plan 2-Only (Topic-by-Topic) Sheets

*(All other Plan 2 Gyms are already listed as **Shared** in Section 5 above—create each Shared Gym only once!)*

| Topic | Exact `Title` to Paste | Gym ID | Exact `Length` | What to Solve |
| :--- | :--- | :--- | :-: | :--- |
| **T02: Prefix & Bitmasks** | `P2-T02-01 \| Introductory Problems: XOR Basis (2★)` | `105974` | `336:00:00` *(14 days)* | First 3–5 problems |
| **T07: Graphs & Trees** | `P2-T07-01 \| SPbSU B #4 BFS & Eulerian Path (2★)` | `100235` | `336:00:00` *(14 days)* | All BFS problems |
| **T07: Graphs & Trees** | `P2-T07-02 \| SPbSU B #3 Shortest Paths & DFS (3★)` | `100232` | `336:00:00` *(14 days)* | Top 5–6 DFS/Dijkstra |
| **T07: Graphs & Trees** | `P2-T07-04 \| TheForces Round #38 Tree-Forces (3★)` | `105622` | `336:00:00` *(14 days)* | Top 3–4 tree problems |
| **T07: Graphs & Trees** | `P2-T07-05 \| Dynamic Connectivity Contest (4★)` | `100551` | `336:00:00` *(14 days)* | Top 2–3 (Stage 4) |
| **T08: DP & Matrix** | `P2-T08-03 \| Matrix Exponentiation - Errichto (Topic)` | `102644` | `336:00:00` *(14 days)* | Problems A–E |
| **T09: Math & NT** | `P2-T09-03 \| TheForces Round #40 Maths-Forces (3★)` | `105767` | `336:00:00` *(14 days)* | Top 3–4 math problems |

---

## 7. Solving & Submitting from VS Code + CPH

1. Open a problem in VJudge (`https://vjudge.net/contest/<id>#problem/A`).
2. Click the **Competitive Companion (`+`)** button in Chrome/Edge → CPH creates the `.cpp` file in VS Code and loads all sample test cases.
3. Type `cp` + **`Tab`**, write `solve()`, and test with **`Ctrl+Alt+B`**.
4. In VJudge, click **Submit** and fill in:
   - **Language**: `GNU G++20 13.2 (64 bit, winlibs)` *(or whichever C++20 GCC option is listed)*
   - **Share Code**: `No` *(optional)*
   - **Source Code**: Paste your `.cpp` file and click **Submit**.
