# Competitive Programming Training Plan (Entry → Advanced)

This folder (`training-plan/`) gives you two structured ways to train on **Codeforces Gyms**, tailored for an **entry-stage** problem solver:

1. **[GYMS_BY_DIFFICULTY.md](GYMS_BY_DIFFICULTY.md)** — Full contests ordered from **1★ (Easy)** to **5★ (Hard)** to build contest stamina, reading speed, and accuracy.
2. **[GYMS_BY_TOPIC.md](GYMS_BY_TOPIC.md)** — Gyms grouped by **topic**, ordered from **easiest to hardest** inside each topic, with a short plan for every topic and every sheet.
3. **[PROGRESS_TRACKER.md](PROGRESS_TRACKER.md)** — Checkable log for **both** plans + instructions on how to fill it out.
4. **[VJUDGE_SETUP.md](VJUDGE_SETUP.md)** — How to host and run both plans inside a private **VJudge** group (`vjudge.net`).
5. **[CHEATSHEET.md](CHEATSHEET.md)** — Constraints → Big-O table, WA/TLE/RE debugging checklist, and core C++20 templates.

---

## Start Here: Your First 7 Days

1. **Day 1–3**: Open [Assiut Newcomers](https://codeforces.com/group/MWSDmqGsZm/contests) (**Sheet #1 & #2**). Save solutions in `problems/codeforces/Plan-1_Easy-to-Hard/Stage-0_Foundation/P1-S0-00_Assiut-Newcomers/`.
2. **Day 4–5**: Finish **Sheet #3 & #4** (Arrays & Strings).
3. **Day 6**: Create your first VJudge sheet (`102397` — Asu Coding Cup 4) using [VJUDGE_SETUP.md](VJUDGE_SETUP.md) and run a 2.5h session.
4. **Day 7**: **Upsolve** 2 missed problems from `102397` (30-min rule) and log your results in [PROGRESS_TRACKER.md](PROGRESS_TRACKER.md).

---

## Key Terms & Numbers Explained

### What Are the 6-Digit Numbers (e.g., `102397`) and Stars (`1★`–`5★`)?
- **6-Digit Number (`Gym ID`)**: Every Codeforces Gym contest has a unique ID in its URL (`https://codeforces.com/gym/<Gym ID>`). For example, `102397` means `https://codeforces.com/gym/102397`.
- **Stars (`1★` to `5★`)**: Codeforces's official difficulty rating for a Gym contest:
  - **`1★`** — Beginner / Entry level (loops, arrays, basic STL, simple greedy)
  - **`2★`** — Early Intermediate (sorting, binary search, two pointers, basic strings & graphs)
  - **`3★`** — Core ICPC Regional level (DP, trees, shortest paths, number theory, combinatorics)
  - **`4★`** — Advanced Regional Finals level (multi-topic problems, harder DP/graphs/geometry)
  - **`5★`** — World Finals & Training Camp level (expert)

### What Does "Upsolve" Mean?
**Upsolving** means **solving the problems you could NOT solve during a contest/session *after* the session ends** (without a timer).

- **Why it matters:** During a contest, you mostly solve problems you *already* know how to do. Growth happens when you work on a problem just above your level, learn the missing trick/algorithm, and implement it.
- **How to upsolve step-by-step:**
  1. Open the contest **Status / Standings** on Codeforces and pick the unsolved problem with the **most Accepted submissions** (that's the easiest one you missed).
  2. Spend **30 minutes** thinking on paper.
  3. If still stuck after 30 minutes: read the **Editorial** (or a clean Accepted submission) **only until you see the main idea**.
  4. **Close the editorial** and write the C++ code yourself from scratch until you get **Accepted**.
  5. Log it in `PROGRESS_TRACKER.md` under **`Upsolved`** (and if you needed the editorial, add its letter to **`Revisit`** so you re-solve it cold 1–2 weeks later).

### Virtual Participation vs. Practice Mode
- **Virtual Participation** *(Codeforces Gym → "Virtual participation")*: Simulates a timed contest clock. Best for **Plan 1 (`GYMS_BY_DIFFICULTY.md`)**.
- **Practice Mode** *(opening problems directly without a timer)*: Best for **Plan 2 (`GYMS_BY_TOPIC.md`)** when learning a new topic.

---

## Weekly Routine (Entry Stage)

A balanced 6-day/week plan (~1.5–2 hours/day):
- **3 days/week — Topic Plan (`GYMS_BY_TOPIC.md`)**: Learn theory (**Learn First** links + **Codeforces EDU**), then solve topic Gyms.
- **2 days/week — Difficulty Plan (`GYMS_BY_DIFFICULTY.md`)**:
  - **Day A**: Run a contest/session (Div. 4/3 virtuals during the Bridge, then 2–5h Gyms).
  - **Day B**: **Upsolve** 1–2 unsolved problems from Day A.
- **1 day/week — Review / Revisit Day**:
  - Re-solve **1–2 problems** from your **`Revisit`** list **without** looking at old code or editorials.
  - Review your **Mistake Log** in `PROGRESS_TRACKER.md` so you don't repeat the same bugs.

> **Why the Bridge (`800 → 1200`) Matters:** Jumping straight from Assiut Newcomers to `2★`/`3★` Gyms is too steep. After Phase 0 and Stage 1 (`1★`), spend 2–3 weeks on **Codeforces Div. 4 / Div. 3 virtuals (problems A–C)** and **Codeforces EDU** before entering `2★`/`3★` Gyms.

---

## Using Your VS Code Setup
- Open a Gym problem → click **Competitive Companion** (`+`) in Chrome/Edge → CPH creates the `.cpp` file and loads all sample tests.
- Type `cp` + **`Tab`**, write `solve()`, and test with **`Ctrl+Alt+B`** (CPH) or **`Ctrl+Shift+B`** / **`F5`** (`gdb`).
- Save solved Codeforces/Gym files inside `problems/codeforces/` organized by plan:
  - **`Plan-1_Easy-to-Hard/`** → `Stage-0_Foundation/` through `Stage-5_World-Finals/` *(Shared Gyms live here so there are no duplicates)*
  - **`Plan-2_By-Topic/`** → `T01_Basics-STL/` through `T12_Flows-Matching/` *(for Plan 2-only Gyms, CF EDU, and Bridges)*
