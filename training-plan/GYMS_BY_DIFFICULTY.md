# Plan 1: Codeforces Gyms Ordered Easy → Hard

> **How to read this file:**
> - **Gym ID** = the 6-digit contest number in the URL (`https://codeforces.com/gym/<Gym ID>`).
> - **Rating (`1★`–`5★`)** = Codeforces's official Gym difficulty rating (`1★` easiest → `5★` hardest).
> - **Golden Rule:** Never solve `A, B, C...` blindly by letter. Open the contest **Standings / Problem List**, sort by **number of Accepted solves (highest first)**, and work top-down.

---

## Stage 0 — Pre-Gym Foundation (Entry Stage)
- **Short Plan (1–2 weeks):** Build C++ fluency (conditions, loops, arrays, strings, functions, recursion, `vector`, `sort`) before entering timed Gyms.
- **Where:** [ICPC Assiut University Training – Newcomers](https://codeforces.com/group/MWSDmqGsZm/contests)
- **Solve:** Sheets **#1** (Data Types & Conditions) → **#2** (Loops) → **#3** (Arrays) → **#4** (Strings) → **#5** (Functions) → **#6** (Math/Recursion).
- **Skip for now:** The hardest 2–3 bonus problems at the bottom of any sheet once you've solved 80%+ of that sheet.
- **When to upsolve:** Max 20–30 min per problem; if stuck, read a hint/solution, code it from scratch, and move on.
- **Ready for Stage 1 when:** You can write loops, arrays, strings, `vector`, and functions without syntax hesitation.

---

## Stage 1 — Beginner Gyms (`1★`)
- **Short Plan (2–3 weeks):** Run each Gym as a **2–3 hour session** (2 Gyms/week). Focus on reading carefully, avoiding silly bugs, and using `cp` + CPH.
- **What to solve:** Top **60–80%** most-solved problems during the session.
- **Skip for now:** Any problem with **0–2% solve rate** or requiring advanced topics you haven't learned yet.
- **When to upsolve:** **Next day** — upsolve **2** of the easiest missed problems (30-min rule).
- **Ready for Bridge / Stage 2 when:** You solve **60%+** in two consecutive `1★` Gyms without needing editorials for the easiest 4 problems.

| Order | Gym ID | Contest Name | VJudge Title | Folder (`problems/codeforces/...`) | Rating | Session Goal | Link |
| :-: | :--- | :--- | :--- | :--- | :-: | :--- | :--- |
| 1 | `102397` | Asu Coding Cup 4 | `[P1-S1-01 / P2-T01-01] \| Asu Coding Cup 4 (1★)` | `P1-S1-01_P2-T01-01_Asu-Coding-Cup-4` | `1★` | Warmup: solve top 6–8, upsolve 2 next day | [Open](https://codeforces.com/gym/102397) |
| 2 | `102697` | CodeRams Practice Problem Archive | `[P1-S1-02 / P2-T01-02] \| CodeRams Practice Problem Archive (1★)` | `P1-S1-02_P2-T01-02_CodeRams-Archive` | `1★` | Implementation drill: solve easiest 10+ | [Open](https://codeforces.com/gym/102697) |
| 3 | `103324` | OPEI 2021 - Junior | `[P1-S1-03 / P2-T01-03] \| OPEI 2021 - Junior (1★)` | `P1-S1-03_P2-T01-03_OPEI-2021-Junior` | `1★` | Timed 2.5h session: solve 60%+, upsolve 2 | [Open](https://codeforces.com/gym/103324) |
| 4 | `105847` | CPC External Problemset | `P1-S1-04 \| CPC External Problemset (1★)` | `P1-S1-04_CPC-External-Problemset` | `1★` | Timed 2.5h session: solve 60%+, upsolve 2 | [Open](https://codeforces.com/gym/105847) |
| 5 | `106539` | Intra-IUT Junior Programming Contest (IJPC) 2026 | `P1-S1-05 \| Intra-IUT Junior Programming Contest 2026 (1★)` | `P1-S1-05_IJPC-2026` | `1★` | Timed 3h session: solve 60%+, upsolve 2 | [Open](https://codeforces.com/gym/106539) |
| 6 | `102078` | UFBA - DSU Training Contest | `[P1-S1-06 / P2-T06-01] \| UFBA - DSU Training Contest (1★)` | `P1-S1-06_P2-T06-01_UFBA-DSU` | `1★` | Learn DSU first, then solve all problems | [Open](https://codeforces.com/gym/102078) |

---

## Stage 1.5 — Bridge Tier (`800 → 1200` Rating)
- **Why this exists:** Jumping straight from `1★` Gyms to `2★`/`3★` ICPC regionals is too steep. This 2–3 week bridge closes the gap.
- **What to solve:**
  1. **Codeforces Div. 4 & Div. 3 Virtual Contests**: Do 4–6 virtuals (`codeforces.com/contests`) and solve **A, B, C** under the 2-hour clock.
  2. **Codeforces Problemset (`800–1200`)**: Solve 25–30 tagged problems (`greedy`, `implementation`, `math`, `binary search`).
- **When to upsolve:** Always upsolve **C** (or **D**) the next day using the 30-minute rule.
- **Ready for Stage 2 when:** You consistently solve **A–C** in Div. 4 / Div. 3 virtuals and feel comfortable around `1100–1200` rating.

---

## Stage 2 — Early Intermediate (`2★`)
- **Short Plan (4–6 weeks):** Run each Gym as a **3–4 hour Virtual Participation**. Start combining Plan 1 with Topics 2–5 in `GYMS_BY_TOPIC.md`.
- **What to solve:** The **3–5 most-solved** problems (sorting, greedy, binary search, two pointers, basic BFS/DFS).
- **Skip for now:** Problems solved by fewer than ~10% of teams or heavy geometry/advanced DP.
- **When to upsolve:** Within **24–48 hours**, upsolve **1–2** easiest remaining problems; log editorial-assisted ones in `Revisit`.
- **Ready for Stage 3 when:** You consistently solve **4+ problems** in `2★` Gyms and have completed Topics 2–5 basics.

| Order | Gym ID | Contest Name | VJudge Title | Folder (`problems/codeforces/...`) | Rating | Session Goal | Link |
| :-: | :--- | :--- | :--- | :--- | :-: | :--- | :--- |
| 1 | `102961` | CSES Problem Set: Sorting and Searching | `[P1-S2-01 / P2-T03-01] \| CSES Sorting and Searching (2★)` | `P1-S2-01_P2-T03-01_CSES-Sorting-Searching` | `2★` | Practice mode: first 10–15 problems | [Open](https://codeforces.com/gym/102961) |
| 2 | `103785` | CodeBrew : Freshers Contest 2022 | `[P1-S2-02 / P2-T03-02] \| CodeBrew : Freshers Contest 2022 (2★)` | `P1-S2-02_P2-T03-02_CodeBrew-Freshers-2022` | `2★` | Timed 3h: solve 3–5, upsolve 2 | [Open](https://codeforces.com/gym/103785) |
| 3 | `102426` | The 7-th BIT Campus Programming Contest for Junior Grade Group | `[P1-S2-03 / P2-T06-02] \| 7th BIT Campus Contest Junior (2★)` | `P1-S2-03_P2-T06-02_7th-BIT-Campus-Junior` | `2★` | Timed 3h: solve 3–5, upsolve 2 | [Open](https://codeforces.com/gym/102426) |
| 4 | `101020` | 2015 Syrian Private Universities Collegiate Programming Contest | `P1-S2-04 \| Syrian Private Univ CPC 2015 (2★)` | `P1-S2-04_Syrian-Private-Univ-CPC-2015` | `2★` | Timed 4h: solve 4+, upsolve 2 | [Open](https://codeforces.com/gym/101020) |
| 5 | `101028` | 2016 Al-Baath University Training Camp Contest-1 | `P1-S2-05 \| Al-Baath Training Camp Contest-1 (2★)` | `P1-S2-05_Al-Baath-Training-Camp-1` | `2★` | Timed 4h: solve 4+, upsolve 2 | [Open](https://codeforces.com/gym/101028) |
| 6 | `100819` | 2015-2016 ACM-ICPC Pacific Northwest Regional Contest (Div. 2) | `P1-S2-06 \| Pacific Northwest Regional Div. 2 2015 (2★)` | `P1-S2-06_Pacific-NW-Div2-2015` | `2★` | Timed 4h: solve 4+, upsolve 2 | [Open](https://codeforces.com/gym/100819) |
| 7 | `100650` | 2005-2006 ACM-ICPC East Central North America Regional Contest (ECNA 2005) | `P1-S2-07 \| ECNA 2005 (2★)` | `P1-S2-07_ECNA-2005` | `2★` | Timed 4h: solve 3–5, upsolve 1–2 | [Open](https://codeforces.com/gym/100650) |
| 8 | `102766` | Codedigger Training Contest -String | `[P1-S2-08 / P2-T05-01] \| Codedigger Training -String (2★)` | `P1-S2-08_P2-T05-01_Codedigger-String` | `2★` | Practice mode: easiest 5–7 string problems | [Open](https://codeforces.com/gym/102766) |
| 9 | `101021` | Interactive Problem Training Contest | `[P1-S2-09 / P2-T11-01] \| Interactive Problem Training (2★)` | `P1-S2-09_P2-T11-01_Interactive-Training` | `2★` | Practice mode: learn interactive flushing | [Open](https://codeforces.com/gym/101021) |

---

## Stage 3 — Core ICPC Level (`3★`)
- **Short Plan (6–10 weeks):** Full **5-hour Virtual Participation** contests. Focus on DP, Trees, Shortest Paths, Number Theory, and Combinatorics.
- **What to solve:** Aim for **4–6 problems** during the contest.
- **Skip for now:** Bottom 2–3 hardest problems (<5% solve rate).
- **When to upsolve:** **Next day** — upsolve **2** missed problems; re-solve `Revisit` problems on your weekly Review Day.
- **Ready for Stage 4 when:** You consistently solve **5+ problems** in `3★` Gyms without needing editorials for the first 4.

| Order | Gym ID | Contest Name | VJudge Title | Folder (`problems/codeforces/...`) | Rating | Session Goal | Link |
| :-: | :--- | :--- | :--- | :--- | :-: | :--- | :--- |
| 1 | `100283` | 2013 ACM-ICPC Egyptian Collegiate Programming Contest (ECPC 2013) | `[P1-S3-01 / P2-T05-02] \| ECPC 2013 (3★)` | `P1-S3-01_P2-T05-02_ECPC-2013` | `3★` | Timed 5h: solve 4+, upsolve 2 | [Open](https://codeforces.com/gym/100283) |
| 2 | `100090` | 2012, Samara SAU ACM ICPC Quarterfinal Qualification Contest | `[P1-S3-02 / P2-T03-03] \| Samara SAU Quarterfinal 2012 (3★)` | `P1-S3-02_P2-T03-03_Samara-Quarterfinal-2012` | `3★` | Timed 5h: solve 4–6, upsolve 2 | [Open](https://codeforces.com/gym/100090) |
| 3 | `100030` | 2012, V Samara Regional Intercollegiate Programming Contest | `P1-S3-03 \| V Samara Regional 2012 (3★)` | `P1-S3-03_V-Samara-Regional-2012` | `3★` | Timed 5h: solve 4–6, upsolve 2 | [Open](https://codeforces.com/gym/100030) |
| 4 | `100187` | 2013, VI Samara Regional Intercollegiate Programming Contest | `[P1-S3-04 / P2-T06-03] \| VI Samara Regional 2013 (3★)` | `P1-S3-04_P2-T06-03_VI-Samara-Regional-2013` | `3★` | Timed 5h: solve 4–6, upsolve 2 | [Open](https://codeforces.com/gym/100187) |
| 5 | `100460` | 2014, VII Samara Regional Intercollegiate Programming Contest | `P1-S3-05 \| VII Samara Regional 2014 (3★)` | `P1-S3-05_VII-Samara-Regional-2014` | `3★` | Timed 5h: solve 4–6, upsolve 2 | [Open](https://codeforces.com/gym/100460) |
| 6 | `102694` | AlgorithmsThread Tree Basics Contest | `[P1-S3-06 / P2-T07-03] \| AlgorithmsThread Tree Basics (3★)` | `P1-S3-06_P2-T07-03_AlgorithmsThread-Trees` | `3★` | Practice mode: solve all tree basics | [Open](https://codeforces.com/gym/102694) |
| 7 | `102767` | Codedigger Training Contest -Number Theory | `[P1-S3-07 / P2-T09-01] \| Codedigger -Number Theory (3★)` | `P1-S3-07_P2-T09-01_Codedigger-Number-Theory` | `3★` | Practice mode: top 5–6 NT problems | [Open](https://codeforces.com/gym/102767) |
| 8 | `105239` | Dynamic Programming, SPbSU 2024, Training 1 | `[P1-S3-08 / P2-T08-01] \| DP, SPbSU 2024 Training 1 (3★)` | `P1-S3-08_P2-T08-01_SPbSU-DP-Training-1` | `3★` | Practice mode: top 5–6 DP problems | [Open](https://codeforces.com/gym/105239) |
| 9 | `105244` | Dynamic Programming, SPbSU 2024, Training 2 | `[P1-S3-09 / P2-T08-02] \| DP, SPbSU 2024 Training 2 (3★)` | `P1-S3-09_P2-T08-02_SPbSU-DP-Training-2` | `3★` | Practice mode: top 5–6 DP problems | [Open](https://codeforces.com/gym/105244) |
| 10 | `105669` | Combinatorics Contest - Brazilian ICPC Summer School 2025 | `[P1-S3-10 / P2-T09-02] \| Combinatorics Brazil 2025 (3★)` | `P1-S3-10_P2-T09-02_Combinatorics-Brazil-2025` | `3★` | Practice mode: top 5–6 combinatorics | [Open](https://codeforces.com/gym/105669) |

---

## Stage 4 — Regional Finals Level (`4★`)
- **Short Plan:** Run full **5-hour Virtual Participations**. Aim for **4–6 solves**, skip <3% solve-rate problems initially, and upsolve **1–2** missed problems after each contest.
- **Ready for Stage 5 when:** You consistently solve **5–6+ problems** in `4★` regional contests.

| Order | Gym ID | Contest Name | VJudge Title | Folder (`problems/codeforces/...`) | Rating | Session Goal | Link |
| :-: | :--- | :--- | :--- | :--- | :-: | :--- | :--- |
| 1 | `100112` | 2012 Nordic Collegiate Programming Contest (NCPC) | `P1-S4-01 \| NCPC 2012 (4★)` | `P1-S4-01_NCPC-2012` | `4★` | Timed 5h: solve 4+, upsolve 2 | [Open](https://codeforces.com/gym/100112) |
| 2 | `100107` | 2012-2013 ACM-ICPC, NEERC, Eastern Subregional Contest | `P1-S4-02 \| NEERC Eastern Subregional 2012-2013 (4★)` | `P1-S4-02_NEERC-Eastern-2012-2013` | `4★` | Timed 5h: solve 4+, upsolve 2 | [Open](https://codeforces.com/gym/100107) |
| 3 | `100109` | 2012-2013 ACM-ICPC, NEERC, Southern Subregional Contest | `P1-S4-03 \| NEERC Southern Subregional 2012-2013 (4★)` | `P1-S4-03_NEERC-Southern-2012-2013` | `4★` | Timed 5h: solve 4+, upsolve 2 | [Open](https://codeforces.com/gym/100109) |
| 4 | `100085` | 2011-2012 ACM-ICPC Northeastern European Regional Contest (NEERC 11) | `P1-S4-04 \| NEERC 2011 (4★)` | `P1-S4-04_NEERC-2011` | `4★` | Timed 5h: solve 4+, upsolve 1–2 | [Open](https://codeforces.com/gym/100085) |
| 5 | `101793` | Geometry Special 2018 | `[P1-S4-05 / P2-T09-04] \| Geometry Special 2018 (4★)` | `P1-S4-05_P2-T09-04_Geometry-Special-2018` | `4★` | Practice mode: solve easiest 4–5 geometry | [Open](https://codeforces.com/gym/101793) |

---

## Stage 5 — World Finals & Camp Level (`5★`)
- **Short Plan:** Start after comfortably solving 5+ problems in Stage 4. Solve the **2–4 easiest problems** per contest, then upsolve **1** per week.

| Order | Gym ID | Contest Name | VJudge Title | Folder (`problems/codeforces/...`) | Rating | Session Goal | Link |
| :-: | :--- | :--- | :--- | :--- | :-: | :--- | :--- |
| 1 | `101175` | 2011 ACM-ICPC World Finals | `P1-S5-01 \| ACM-ICPC World Finals 2011 (5★)` | `P1-S5-01_ICPC-World-Finals-2011` | `5★` | Timed 5h: solve 2–4, upsolve 1 | [Open](https://codeforces.com/gym/101175) |
| 2 | `101205` | 2012 ACM-ICPC World Finals | `P1-S5-02 \| ACM-ICPC World Finals 2012 (5★)` | `P1-S5-02_ICPC-World-Finals-2012` | `5★` | Timed 5h: solve 2–4, upsolve 1 | [Open](https://codeforces.com/gym/101205) |
| 3 | `101208` | 2013 ACM-ICPC World Finals | `P1-S5-03 \| ACM-ICPC World Finals 2013 (5★)` | `P1-S5-03_ICPC-World-Finals-2013` | `5★` | Timed 5h: solve 2–4, upsolve 1 | [Open](https://codeforces.com/gym/101208) |
| 4 | `101242` | 2016 ACM-ICPC World Finals | `P1-S5-04 \| ACM-ICPC World Finals 2016 (5★)` | `P1-S5-04_ICPC-World-Finals-2016` | `5★` | Timed 5h: solve 2–4, upsolve 1 | [Open](https://codeforces.com/gym/101242) |
| 5 | `100016` | 2010-2011 Petrozavodsk Winter Training Camp, Saratov State U Contest | `P1-S5-05 \| Petrozavodsk Saratov SU 2010-2011 (5★)` | `P1-S5-05_Petrozavodsk-Saratov-2010-2011` | `5★` | Timed 5h: solve 2–4, upsolve 1 | [Open](https://codeforces.com/gym/100016) |
