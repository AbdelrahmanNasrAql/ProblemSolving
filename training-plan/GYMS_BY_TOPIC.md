# Plan 2: Codeforces Gyms Ordered by Topic (`T01` → `T12`)

> **How to read this file:**
> - Follow **Topics `T01` → `T12`** in exact numerical order—earlier topics are prerequisites for later ones.
> - **Gym ID** = 6-digit contest number (`https://codeforces.com/gym/<Gym ID>`).
> - **Rating (`1★`–`5★`)** = Codeforces's official Gym difficulty rating.

---

## Topic 1 (`T01`) — C++ Basics, STL & Implementation *(Start Here)*
- **Topics Covered:** Conditions, loops, 1D/2D arrays, functions, `vector`, `pair`, `set`, `map`, frequency counting, simulation.
- **Expected Outcomes:** Write clean, bug-free C++ solutions for `800–1000` rated problems without syntax hesitation.
- **Prerequisites:** Basic C++ syntax (`cin`, `cout`, `if`, `for`).
- **Learn First:** [USACO Guide – Bronze (Simulation & STL)](https://usaco.guide/bronze/)
- **Short Plan (2 weeks):** Finish Assiut Newcomers Sheets #1–#5 first, then do the three `1★` Gyms.

| Step | Gym / Sheet ID | Name | VJudge Title | Folder (`problems/codeforces/...`) | Rating | What to Solve | Skip For Now | When to Upsolve | Link |
| :-: | :--- | :--- | :--- | :--- | :-: | :--- | :--- | :--- | :--- |
| 1 | `Group` | Assiut Newcomers (Sheets #1–#5) | `P2-T01-00 \| Assiut Newcomers (Sheets #1–#5)`<br><sub>Direct on Codeforces</sub> | `P1-S0-00_Assiut-Newcomers` | Entry | 80%+ of each sheet | Hardest 2–3 bonus problems | Same day (20-min rule) | [Open](https://codeforces.com/group/MWSDmqGsZm/contests) |
| 2 | `102397` | Asu Coding Cup 4 | `[P1-S1-01 / P2-T01-01] \| Asu Coding Cup 4 (1★)` | `P1-S1-01_P2-T01-01_Asu-Coding-Cup-4` | `1★` | Top 6–8 most-solved | <5% solve-rate problems | Next day (+2 problems) | [Open](https://codeforces.com/gym/102397) |
| 3 | `102697` | CodeRams Practice Archive | `[P1-S1-02 / P2-T01-02] \| CodeRams Practice Problem Archive (1★)` | `P1-S1-02_P2-T01-02_CodeRams-Archive` | `1★` | Easiest 10+ problems | Hardest 2–3 at bottom | Weekly Review Day | [Open](https://codeforces.com/gym/102697) |
| 4 | `103324` | OPEI 2021 - Junior | `[P1-S1-03 / P2-T01-03] \| OPEI 2021 - Junior (1★)` | `P1-S1-03_P2-T01-03_OPEI-2021-Junior` | `1★` | Top 60–80% of contest | <5% solve-rate problems | Next day (+2 problems) | [Open](https://codeforces.com/gym/103324) |

---

## Topic 2 (`T02`) — Prefix Sums, Difference Arrays & Bitmasks
- **Topics Covered:** 1D/2D prefix sums, range-update difference arrays, bitwise operators (`&`, `|`, `^`, `<<`), bitmask subset enumeration (`1 << n`), XOR properties & XOR basis.
- **Expected Outcomes:** Answer static range-sum queries in `O(1)`, apply offline range updates in `O(1)`, and enumerate subsets or solve XOR problems cleanly.
- **Prerequisites:** Topic 1.
- **Learn First:** [USACO Guide – Silver (Prefix Sums)](https://usaco.guide/silver/prefix-sums) & [CP-Algorithms – Bit Manipulation](https://cp-algorithms.com/algebra/bit-manipulation.html).
- **Short Plan (1–2 weeks):** Solve 10–15 CF `bitmasks` (`800–1300`) problems, then try `105974` (XOR Basis).

| Step | Gym / Tag | Name | VJudge Title | Folder (`problems/codeforces/...`) | Rating | What to Solve | Skip For Now | When to Upsolve | Link |
| :-: | :--- | :--- | :--- | :--- | :-: | :--- | :--- | :--- | :--- |
| 1 | `CF Tag` | CF Problemset (`bitmasks`, `800–1300`) | `P2-T02-00 \| CF Bitmasks (800–1300)`<br><sub>Direct on Codeforces</sub> | `P2-T02-00_CF-Bitmasks-800-1300` | Entry | 10–15 problems | Anything >1400 | Same day (30-min rule) | [Open](https://codeforces.com/problemset?tags=bitmasks,800-1300) |
| 2 | `105974` | Introductory Problems: XOR Basis | `P2-T02-01 \| Introductory Problems: XOR Basis (2★)` | `P2-T02-01_XOR-Basis` | `2★` | First 3–5 problems | Hardest 2 at bottom | Weekly Review Day | [Open](https://codeforces.com/gym/105974) |

---

## Topic 3 (`T03`) — Sorting, Binary Search, Two Pointers & Greedy
- **Topics Covered:** Custom comparators, `lower_bound`/`upper_bound`, binary search on the answer, two pointers / sliding window, interval scheduling, greedy exchange arguments.
- **Expected Outcomes:** Spot monotonic properties to apply binary search on answer, reduce `O(n^2)` scans to `O(n)` with two pointers, and prove/verify greedy choices.
- **Prerequisites:** Topics 1–2.
- **Learn First:** [Codeforces EDU – Binary Search & Two Pointers](https://codeforces.com/edu/courses) (Steps 1–2 of each).
- **Short Plan (2–3 weeks):** Do CF EDU first, then spend most of your time on `102961` (CSES).

| Step | Gym / Course ID | Name | VJudge Title | Folder (`problems/codeforces/...`) | Rating | What to Solve | Skip For Now | When to Upsolve | Link |
| :-: | :--- | :--- | :--- | :--- | :-: | :--- | :--- | :--- | :--- |
| 1 | `CF EDU` | Binary Search + Two Pointers | `P2-T03-00 \| CF EDU: Binary Search & Two Pointers`<br><sub>Direct on Codeforces</sub> | `P2-T03-00_CF-EDU-BS-TwoPointers` | Entry | Steps 1–2 of each course | Steps 4–5 (harder) | Same day | [Open](https://codeforces.com/edu/courses) |
| 2 | `102961` | CSES: Sorting & Searching | `[P1-S2-01 / P2-T03-01] \| CSES Sorting and Searching (2★)` | `P1-S2-01_P2-T03-01_CSES-Sorting-Searching` | `2★` | First 10–15 problems | Bottom 4–5 hardest | Revisit after Topic 6 | [Open](https://codeforces.com/gym/102961) |
| 3 | `103785` | CodeBrew : Freshers 2022 | `[P1-S2-02 / P2-T03-02] \| CodeBrew : Freshers Contest 2022 (2★)` | `P1-S2-02_P2-T03-02_CodeBrew-Freshers-2022` | `2★` | Top 3–5 most-solved | <10% solve-rate problems | Next day (+1–2 problems) | [Open](https://codeforces.com/gym/103785) |
| 4 | `100090` | 2012 Samara SAU Quarterfinal | `[P1-S3-02 / P2-T03-03] \| Samara SAU Quarterfinal 2012 (3★)` | `P1-S3-02_P2-T03-03_Samara-Quarterfinal-2012` | `3★` | Top 4–6 most-solved | Bottom 2–3 hardest | Weekly Review Day | [Open](https://codeforces.com/gym/100090) |

---

## Topic 4 (`T04`) — Recursion, Backtracking & Meet-in-the-Middle
- **Topics Covered:** Recursive state trees, generating subsets & permutations, pruning (N-Queens/Sudoku), Meet-in-the-Middle (`N ≤ 40` split into two `N/2` halves).
- **Expected Outcomes:** Model exponential search spaces cleanly and recognize when recursion is ready to be memoized into DP (Topic 8).
- **Prerequisites:** Topics 1–3.
- **Learn First:** [USACO Guide – Bronze (Complete Search & Recursion)](https://usaco.guide/bronze/intro-complete-search).
- **Short Plan (1 week):** Solve 10–12 `brute force` (`1000–1400`) problems before moving to Strings/Graphs/DP.

| Step | Source | Name | VJudge Title | Folder (`problems/codeforces/...`) | Rating | What to Solve | Skip For Now | When to Upsolve | Link |
| :-: | :--- | :--- | :--- | :--- | :-: | :--- | :--- | :--- | :--- |
| 1 | `CF Tag` | CF Problemset (`brute force`, `1000–1400`) | `P2-T04-00 \| CF Backtracking & Brute Force`<br><sub>Direct on Codeforces</sub> | `P2-T04-00_CF-Backtracking` | Entry | 10–12 problems | >1500 | Same day | [Open](https://codeforces.com/problemset?tags=brute%20force,1000-1400) |

---

## Topic 5 (`T05`) — Strings
- **Topics Covered:** Palindromes, string frequency/sliding window, polynomial rolling hashing (single & double mod), prefix function (KMP), Z-algorithm.
- **Expected Outcomes:** Compare substrings in `O(1)` via hashing and find pattern occurrences in `O(n + m)` with KMP/Z.
- **Prerequisites:** Topic 1 (`string`), Topic 2 (prefix sums).
- **Learn First:** [CP-Algorithms – String Hashing & KMP](https://cp-algorithms.com/string/string-hashing.html).
- **Short Plan (1–2 weeks):** Assiut Sheet #4 → `102766` → `100283`.

| Step | Gym ID | Name | VJudge Title | Folder (`problems/codeforces/...`) | Rating | What to Solve | Skip For Now | When to Upsolve | Link |
| :-: | :--- | :--- | :--- | :--- | :-: | :--- | :--- | :--- | :--- |
| 1 | `Sheet #4` | Assiut Newcomers Sheet #4 | `P2-T05-00 \| Assiut Newcomers Sheet #4 (Strings)`<br><sub>Direct on Codeforces</sub> | `P1-S0-00_Assiut-Newcomers` | Entry | All basic string drills | Hardest 1–2 if stuck | Same day (20-min rule) | [Open](https://codeforces.com/group/MWSDmqGsZm/contests) |
| 2 | `102766` | Codedigger -String | `[P1-S2-08 / P2-T05-01] \| Codedigger Training -String (2★)` | `P1-S2-08_P2-T05-01_Codedigger-String` | `2★` | Top 5–7 most-solved | Suffix Automaton / Aho-Corasick | Revisit after Topic 8 | [Open](https://codeforces.com/gym/102766) |
| 3 | `100283` | 2013 ACM-ICPC ECPC | `[P1-S3-01 / P2-T05-02] \| ECPC 2013 (3★)` | `P1-S3-01_P2-T05-02_ECPC-2013` | `3★` | Top 4–5 (incl. strings) | Bottom 3 hardest | Next day (+1–2 problems) | [Open](https://codeforces.com/gym/100283) |

---

## Topic 6 (`T06`) — Data Structures (Stack/Queue, DSU, Fenwick, SegTree, Trie)
- **Topics Covered:** Monotonic stack & queue (Next Greater Element, Sliding Window Max), Disjoint Set Union (path compression + union by size), Fenwick Tree (BIT), Segment Tree (point update / range query), String/Binary XOR Trie.
- **Expected Outcomes:** Maintain dynamic connectivity with DSU and answer range queries / updates in `O(log n)`.
- **Prerequisites:** Topics 1–3.
- **Learn First:** [Codeforces EDU – DSU & Segment Tree (Part 1)](https://codeforces.com/edu/courses) + [USACO Guide – Stacks/Queues & Trie](https://usaco.guide/gold/stacks).
- **Short Plan (2–3 weeks):** CF EDU (DSU + SegTree Part 1) → `102078` (`1★`) → `102426` → `100187`.

| Step | Gym / Course ID | Name | VJudge Title | Folder (`problems/codeforces/...`) | Rating | What to Solve | Skip For Now | When to Upsolve | Link |
| :-: | :--- | :--- | :--- | :--- | :-: | :--- | :--- | :--- | :--- |
| 1 | `CF EDU` | DSU + Segment Tree (Part 1) | `P2-T06-00 \| CF EDU: DSU & Segment Tree Part 1`<br><sub>Direct on Codeforces</sub> | `P2-T06-00_CF-EDU-DSU-SegTree` | Entry | Step 1 of each course | Lazy propagation / Part 2 | Same day | [Open](https://codeforces.com/edu/courses) |
| 2 | `102078` | UFBA - DSU Training | `[P1-S1-06 / P2-T06-01] \| UFBA - DSU Training Contest (1★)` | `P1-S1-06_P2-T06-01_UFBA-DSU` | `1★` | All DSU problems | None (finish whole sheet) | Next day | [Open](https://codeforces.com/gym/102078) |
| 3 | `102426` | 7-th BIT Campus (Junior) | `[P1-S2-03 / P2-T06-02] \| 7th BIT Campus Contest Junior (2★)` | `P1-S2-03_P2-T06-02_7th-BIT-Campus-Junior` | `2★` | Top 4–5 problems | Persistent / heavy SegTree | Next day (+1–2 problems) | [Open](https://codeforces.com/gym/102426) |
| 4 | `100187` | 2013 VI Samara Regional | `[P1-S3-04 / P2-T06-03] \| VI Samara Regional 2013 (3★)` | `P1-S3-04_P2-T06-03_VI-Samara-Regional-2013` | `3★` | Top 4–6 problems | Bottom 2–3 hardest | Weekly Review Day | [Open](https://codeforces.com/gym/100187) |

---

## Topic 7 (`T07`) — Graphs & Trees
- **Topics Covered:** BFS, DFS, connected components, cycle detection, topological sort, Dijkstra / Bellman-Ford, MST (Kruskal/Prim), tree diameter, Euler tour, LCA (binary lifting), SCC & bridges, dynamic connectivity.
- **Expected Outcomes:** Model grid/network/dependency problems as graphs, find shortest paths & MSTs, and answer tree path/subtree queries in `O(log n)`.
- **Prerequisites:** Topics 1, 4, 6 (DSU for Kruskal).
- **Learn First:** [USACO Guide – Silver (Graphs) & Gold (Shortest Paths / MST / Trees)](https://usaco.guide/) + [CP-Algorithms – SCC & Bridges](https://cp-algorithms.com/).
- **Short Plan (3–4 weeks):** `100235` → `100232` → `102694` → `105622` → `100551` (Stage 4).

| Step | Gym ID | Name | VJudge Title | Folder (`problems/codeforces/...`) | Rating | What to Solve | Skip For Now | When to Upsolve | Link |
| :-: | :--- | :--- | :--- | :--- | :-: | :--- | :--- | :--- | :--- |
| 1 | `100235` | SPbSU B #4 (BFS & Eulerian) | `P2-T07-01 \| SPbSU B #4 BFS & Eulerian Path (2★)` | `P2-T07-01_SPbSU-B4-BFS` | `2★` | All BFS problems | Eulerian circuit if new | Next day | [Open](https://codeforces.com/gym/100235) |
| 2 | `100232` | SPbSU B #3 (Shortest Path & DFS) | `P2-T07-02 \| SPbSU B #3 Shortest Paths & DFS (3★)` | `P2-T07-02_SPbSU-B3-Shortest-Path` | `3★` | Top 5–6 DFS/Dijkstra | Hardest 2–3 problems | Weekly Review Day | [Open](https://codeforces.com/gym/100232) |
| 3 | `102694` | AlgorithmsThread Tree Basics | `[P1-S3-06 / P2-T07-03] \| AlgorithmsThread Tree Basics (3★)` | `P1-S3-06_P2-T07-03_AlgorithmsThread-Trees` | `3★` | Problems A–F (all basics) | Advanced Euler/LCA if stuck | Upsolve 1/day | [Open](https://codeforces.com/gym/102694) |
| 4 | `105622` | TheForces Round #38 (Tree-Forces) | `P2-T07-04 \| TheForces Round #38 Tree-Forces (3★)` | `P2-T07-04_Tree-Forces-38` | `3★` | Top 3–4 tree problems | Bottom 2 hardest | Weekly Review Day | [Open](https://codeforces.com/gym/105622) |
| 5 | `100551` | Dynamic connectivity contest | `P2-T07-05 \| Dynamic Connectivity Contest (4★)` | `P2-T07-05_Dynamic-Connectivity` | `4★` | Top 2–3 (Stage 4) | Hardest offline DSU | Stage 4 Review Day | [Open](https://codeforces.com/gym/100551) |

---

## Topic 8 (`T08`) — Dynamic Programming & Matrix Exponentiation
- **Topics Covered:** 1D/2D DP states & transitions, Knapsack, LIS, Grid/Counting DP, Bitmask DP, DP on Trees, Matrix Exponentiation for linear recurrences.
- **Expected Outcomes:** Define DP states/transitions cleanly, convert recursive solutions to iterative DP, and speed up `O(n)` linear recurrences to `O(k^3 log n)`.
- **Prerequisites:** Topics 1–4, 7 (for Tree DP).
- **Learn First:** [USACO Guide – Gold (Intro to DP)](https://usaco.guide/gold/intro-dp).
- **Short Plan (3–4 weeks):** CF Bridge (`1000–1300` DP) → `105239` → `105244` → `102644` (A–E).

| Step | Gym / Bridge | Name | VJudge Title | Folder (`problems/codeforces/...`) | Rating | What to Solve | Skip For Now | When to Upsolve | Link |
| :-: | :--- | :--- | :--- | :--- | :-: | :--- | :--- | :--- | :--- |
| 1 | `CF Bridge` | CF Problemset (`dp`, `1000–1300`) | `P2-T08-00 \| CF Bridge: DP (1000–1300)`<br><sub>Direct on Codeforces</sub> | `P2-T08-00_CF-Bridge-DP-1000-1300` | Entry | 10–15 intro DP problems | Anything >1400 | Same day (30-min rule) | [Open](https://codeforces.com/problemset?tags=dp,1000-1300) |
| 2 | `105239` | DP, SPbSU 2024, Training 1 | `[P1-S3-08 / P2-T08-01] \| DP, SPbSU 2024 Training 1 (3★)` | `P1-S3-08_P2-T08-01_SPbSU-DP-Training-1` | `3★` | Top 5–6 classic DP | Bottom 2–3 hardest | Next day (+1–2 problems) | [Open](https://codeforces.com/gym/105239) |
| 3 | `105244` | DP, SPbSU 2024, Training 2 | `[P1-S3-09 / P2-T08-02] \| DP, SPbSU 2024 Training 2 (3★)` | `P1-S3-09_P2-T08-02_SPbSU-DP-Training-2` | `3★` | Top 5–6 DP problems | Bottom 2–3 hardest | Weekly Review Day | [Open](https://codeforces.com/gym/105244) |
| 4 | `102644` | Matrix Exponentiation (Errichto) | `P2-T08-03 \| Matrix Exponentiation - Errichto (Topic)` | `P2-T08-03_Matrix-Exponentiation` | `Topic` | Problems A–E (linear DP) | Problems F–I (harder) | Stage 3–4 Review Day | [Open](https://codeforces.com/gym/102644) |

---

## Topic 9 (`T09`) — Math, Number Theory, Combinatorics & Geometry
- **Topics Covered:** Sieve of Eratosthenes, prime factorization, GCD/LCM, binary exponentiation, modular inverse (Fermat), `nCr` precomputation, inclusion-exclusion, 2D vectors / cross product / convex hull.
- **Expected Outcomes:** Handle `10^9 + 7` modular math without overflow, count combinations reliably, and solve basic 2D geometry checks.
- **Prerequisites:** Topic 1, modular arithmetic (`% MOD`).
- **Learn First:** [CP-Algorithms – Sieve, Binary Exp, Modular Inverse](https://cp-algorithms.com/).
- **Short Plan (2–3 weeks):** `102767` → `105669` → `105767`. Save `101793` (`4★` Geometry) for Stage 4.

| Step | Gym ID | Name | VJudge Title | Folder (`problems/codeforces/...`) | Rating | What to Solve | Skip For Now | When to Upsolve | Link |
| :-: | :--- | :--- | :--- | :--- | :-: | :--- | :--- | :--- | :--- |
| 1 | `102767` | Codedigger -Number Theory | `[P1-S3-07 / P2-T09-01] \| Codedigger -Number Theory (3★)` | `P1-S3-07_P2-T09-01_Codedigger-Number-Theory` | `3★` | Top 5–6 (Sieve, ModPow) | Mobius / CRT if new | Next day (+1–2 problems) | [Open](https://codeforces.com/gym/102767) |
| 2 | `105669` | Combinatorics (Brazilian ICPC) | `[P1-S3-10 / P2-T09-02] \| Combinatorics Brazil 2025 (3★)` | `P1-S3-10_P2-T09-02_Combinatorics-Brazil-2025` | `3★` | Top 5–6 counting/nCr | Inclusion-exclusion hard | Weekly Review Day | [Open](https://codeforces.com/gym/105669) |
| 3 | `105767` | TheForces Round #40 (Maths) | `P2-T09-03 \| TheForces Round #40 Maths-Forces (3★)` | `P2-T09-03_Maths-Forces-40` | `3★` | Top 3–4 math problems | Bottom 2 hardest | Weekly Review Day | [Open](https://codeforces.com/gym/105767) |
| 4 | `101793` | Geometry Special 2018 | `[P1-S4-05 / P2-T09-04] \| Geometry Special 2018 (4★)` | `P1-S4-05_P2-T09-04_Geometry-Special-2018` | `4★` | Top 3–4 (basic 2D/hull) | Hard 3D/sweep-line | Stage 4 Review Day | [Open](https://codeforces.com/gym/101793) |

---

## Topic 10 (`T10`) — Game Theory & Probability / Expected Value *(Stage 3–4)*
- **Topics Covered:** Winning/losing states, Nim & XOR-sum, Sprague-Grundy theorem, probability DP, linearity of expectation.
- **Expected Outcomes:** Analyze impartial two-player games and compute expected values modulo `10^9+7` or as floating-point.
- **Prerequisites:** Topics 2, 8, 9.
- **Learn First:** [CP-Algorithms – Sprague-Grundy Theorem](https://cp-algorithms.com/game_theory/sprague-grundy-nim.html).
- **Short Plan (1–2 weeks):** Solve 8–10 `games` and 8–10 `probabilities` problems from Codeforces Problemset.

| Step | Source | Name | VJudge Title | Folder (`problems/codeforces/...`) | Rating | What to Solve | Skip For Now | When to Upsolve | Link |
| :-: | :--- | :--- | :--- | :--- | :-: | :--- | :--- | :--- | :--- |
| 1 | `CF Tag` | CF Problemset (`games`, `1200–1600`) | `P2-T10-00 \| CF Game Theory (1200–1600)`<br><sub>Direct on Codeforces</sub> | `P2-T10-00_CF-Games` | `3★` | 8–10 Nim/Grundy problems | >1700 | Weekly Review Day | [Open](https://codeforces.com/problemset?tags=games,1200-1600) |
| 2 | `CF Tag` | CF Problemset (`probabilities`, `1300–1700`) | `P2-T10-01 \| CF Probability & Expected Value`<br><sub>Direct on Codeforces</sub> | `P2-T10-01_CF-Probability` | `3★` | 8–10 expected value problems | >1800 | Weekly Review Day | [Open](https://codeforces.com/problemset?tags=probabilities,1300-1700) |

---

## Topic 11 (`T11`) — Interactive Problems
- **Topics Covered:** Stream flushing (`endl` / `fflush(stdout)`), adaptive vs non-adaptive judges, interactive binary search & query budgeting.
- **Expected Outcomes:** Avoid `Idleness Limit Exceeded` and design query strategies within strict query limits.
- **Prerequisites:** Topic 3 (Binary Search).
- **Short Plan (2–3 days):** Complete `101021` (`2★`).

| Step | Gym ID | Name | VJudge Title | Folder (`problems/codeforces/...`) | Rating | What to Solve | Skip For Now | When to Upsolve | Link |
| :-: | :--- | :--- | :--- | :--- | :-: | :--- | :--- | :--- | :--- |
| 1 | `101021` | Interactive Problem Training | `[P1-S2-09 / P2-T11-01] \| Interactive Problem Training (2★)` | `P1-S2-09_P2-T11-01_Interactive-Training` | `2★` | Solve all problems | None (short contest) | Same/next day | [Open](https://codeforces.com/gym/101021) |

---

## Topic 12 (`T12`) — Network Flow & Bipartite Matching *(Stage 4–5)*
- **Topics Covered:** Max Flow (Edmonds-Karp / Dinic's algorithm), Max-Flow Min-Cut theorem, Maximum Bipartite Matching, flow modeling with capacities.
- **Expected Outcomes:** Recognize when a constraint/assignment problem reduces to Max Flow or Min-Cut and code Dinic's cleanly.
- **Prerequisites:** Topic 7 (Graphs: BFS/DFS).
- **Learn First:** [CP-Algorithms – Max Flow (Edmonds-Karp / Dinic)](https://cp-algorithms.com/graph/edmonds_karp.html).
- **Short Plan (1–2 weeks):** Solve 6–8 classic `flows` problems (`1600–2100`) during Stage 4–5.

| Step | Source | Name | VJudge Title | Folder (`problems/codeforces/...`) | Rating | What to Solve | Skip For Now | When to Upsolve | Link |
| :-: | :--- | :--- | :--- | :--- | :-: | :--- | :--- | :--- | :--- |
| 1 | `CF Tag` | CF Problemset (`flows`, `1600–2100`) | `P2-T12-00 \| CF Network Flows & Matching`<br><sub>Direct on Codeforces</sub> | `P2-T12-00_CF-Flows` | `4★` | 6–8 classic flow/matching | Min-cost max-flow until Stage 5 | Stage 4–5 Review Day | [Open](https://codeforces.com/problemset?tags=flows,1600-2100) |
