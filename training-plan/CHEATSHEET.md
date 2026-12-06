# Competitive Programming Cheat Sheet

A plain-English reference for choosing the right C++ data types, estimating time/memory limits from constraints, recognizing common series complexities, using C++20 built-in functions, and debugging failed submissions.

---

## 1. Data Types, Bounds & When to Use Them

Picking a type that is too small causes **silent overflow** (numbers wrap around to negative/garbage values); picking one that is unnecessarily huge can waste memory (`MLE`).

| Type | Size | Exact / Approximate Range | Plain-English Explanation & When to Use |
| :--- | :-: | :--- | :--- |
| `bool` | 1 Byte | `false` (`0`) or `true` (`1`) | For yes/no flags and `visited` arrays in BFS/DFS. |
| `char` | 1 Byte | `-128` to `127` | For single ASCII letters/digits (`'a'`, `'0'`) or saving memory on small grids (`char grid[1000][1000]`). |
| `int` (`int32_t`) | 4 Bytes | `-2.14×10^9` to `+2.14×10^9` (`±2^31 - 1`) | Safe for loop indices, array sizes `N`, and individual inputs `≤ 10^9`. **Not safe** if you add or multiply two `10^9` values! |
| `unsigned int` | 4 Bytes | `0` to `4.29×10^9` (`2^32 - 1`) | Stores only non-negative numbers. Avoid in general—subtracting `0u - 1` wraps around to `4,294,967,295` instead of `-1`. |
| `long long` (`ll`) | 8 Bytes | `-9.22×10^18` to `+9.22×10^18` (`±2^63 - 1`) | **Your default integer type** for sums, products up to `10^18`, prefix sums, weights, and large coordinates. |
| `unsigned long long` | 8 Bytes | `0` to `1.84×10^19` (`2^64 - 1`) | Used for 64-bit bitmasks or polynomial string hashing (where unsigned wrap-around mod `2^64` is intentional). |
| `__int128_t` *(64-bit GCC)* | 16 Bytes | `±1.7×10^38` (`±2^127 - 1`) | Used only for intermediate multiplication of two `long long`s (`10^18 × 10^18`) before taking `% MOD`. Note: `cin`/`cout` don't support it directly. |
| `double` | 8 Bytes | `~15–17` significant decimal digits | Standard decimal numbers (averages, geometry, probability). Always print with `cout << fixed << setprecision(10)`. |
| `long double` | 16 Bytes | `~18–19` significant decimal digits | Use when `double` loses precision on very large/tiny geometry coordinates or tight binary search on decimals. |

### Key Overflow Traps & How to Avoid Them
- **Multiplying two `int`s:** Even if the result is stored in a `long long`, C++ multiplies `int * int` in 32-bit *first*, overflowing before saving!
  - Wrong: `long long area = a * b;` (if `a = 10^5, b = 10^5`, `a * b` overflows `int`)
  - Right: `long long area = 1LL * a * b;` (multiplying by `1LL` forces 64-bit math)
- **Bit shifting:** `1 << k` uses a 32-bit `int`. For `k ≥ 31`, it overflows! Always write **`1LL << k`** when working with `long long` masks or powers of 2.
- **Choosing Infinity (`INF`):** Don't use `INT_MAX` (`2^31 - 1`) as `INF` in shortest paths/DP—adding `INF + 1` overflows to a huge negative number! Use **`1e9`** for `int` and **`4e18`** for `long long` so `INF + INF` never overflows.

---

## 2. Time Limits, Memory Limits & Constraints → Complexity

Every problem gives you a **Time Limit** (how long your program is allowed to run, usually `1s` or `2s`) and a **Memory Limit** (how much RAM your arrays/variables can use, usually `256 MB`). You use the problem's **constraints** (the maximum value of `N`) to check *before coding* whether your idea is fast enough and fits in RAM.

---

### A. How Many Operations Fit in Each Time Limit?
Think of **1 "operation"** as one simple line inside a loop (like `sum += a[i]` or `if (a[i] > mx)`). A competitive programming judge CPU executes roughly **`10^8` (100 million) simple operations per second**.
- **Why "Safe Target (Heavy Ops)" is smaller:** Things like `std::map`/`std::set` lookups, `%` (modulo), `string` copies, or recursion do more work behind the scenes than a simple `+`—so aim for `~2×10^7`–`3×10^7` of those per second to be safe.

| Time Limit | Max Simple Operations | Safe Target (Heavy Ops: `map`, `%`, `string`) | Plain-English Example |
| :-: | :--- | :--- | :--- |
| **0.5 s** | `~5 × 10^7` (50 million) | `≤ 10^7` | Very tight—avoid `O(N log N)` on `N = 10^6`; keep loops simple. |
| **1.0 s** | `~1 × 10^8` (100 million) | `≤ 2 × 10^7` – `3 × 10^7` | Standard limit. `N = 10^5` with `O(N log N)` (`~1.7×10^6` ops) passes easily; `O(N^2)` (`10^10` ops) gets **TLE**. |
| **2.0 s** | `~2 × 10^8` (200 million) | `≤ 5 × 10^7` | Common on Codeforces. Gives extra room for `O(N log N)` on `N = 2×10^5` or `O(N^2)` on `N = 5,000`. |
| **3.0 s** | `~3 × 10^8` (300 million) | `≤ 8 × 10^7` | Allows `O(N log^2 N)` (e.g., nested binary search + Fenwick) on `N = 10^5`. |
| **5.0 s** | `~5 × 10^8` (500 million) | `≤ 1 × 10^8` | Often used for heavy `O(N sqrt(N))` (Mo's algorithm) or `O(N^3)` on `N = 700`. |

---

### B. How Much Data Fits in Each Memory Limit?
Every variable takes bytes in RAM (`1 MB ≈ 1,000,000 bytes`). Since an `int` uses **4 bytes** and a `long long` uses **8 bytes**, dividing the Memory Limit by the type size tells you the **biggest array you can declare** without crashing (**MLE**):

| Memory Limit | Max `int`s (4 B) | Max `long long`s (8 B) | Max `bool`/`char`s (1 B) | Plain-English Example |
| :-: | :--- | :--- | :--- | :--- |
| **64 MB** | `~1.6 × 10^7` | `~8.0 × 10^6` | `~6.4 × 10^7` | Tight! `int dp[5000][5000]` (`2.5×10^7` ints = `100 MB`) will **MLE** here. |
| **256 MB** *(Standard)* | `~6.4 × 10^7` | `~3.2 × 10^7` | `~2.5 × 10^8` | Most common limit. `int dp[5000][5000]` (`100 MB`) fits; `int dp[10000][10000]` (`400 MB`) **MLE**s. |
| **512 MB** | `~1.28 × 10^8` | `~6.4 × 10^7` | `~5.1 × 10^8` | Room for large Segment Trees / Trie nodes (`~10^7` nodes). |
| **1024 MB (1 GB)** | `~2.56 × 10^8` | `~1.28 × 10^8` | `~1.0 × 10^9` | Rare; allows huge `10^8`-element arrays or big 2D DP tables. |

---

### C. Powers of 2 ↔ Powers of 10 (Quick Mental Math)
Problems give `N` in powers of **10** (`10^6`, `10^9`), while computers & bitmasks work in powers of **2** (`2^20`, `2^31`). This shortcut lets you convert between them in your head:
- **`2^10 = 1,024 ≈ 10^3`** *(1 thousand)* — e.g., `N = 10` → `2^10 ≈ 10^3` subsets (tiny!).
- **`2^20 = 1,048,576 ≈ 10^6`** *(1 million)* — e.g., `N = 20` → `2^20 ≈ 10^6` subsets (fits in `1s`!).
- **`2^30 = 1,073,741,824 ≈ 10^9`** *(1 billion)* — explains why `int` (`2^31 - 1`) tops out at `~2.14 × 10^9`.
- **`2^60 ≈ 10^18`** — explains why `long long` (`2^63 - 1`) tops out at `~9.22 × 10^18`, and why `log₂(10^18) ≈ 60` (binary search on `10^18` takes only ~60 steps!).

---

### D. Mapping `N` to Required Time Complexity (1–2s Time Limit)
**How to use this table:** Look at the max `N` in the problem, then pick an algorithm whose complexity gives `≤ 10^8` operations:
> *Example:* `N ≤ 2×10^5` and `Time Limit = 1s`.
> - Trying `O(N^2)`: `(2×10^5)^2 = 4×10^10` ops → way over `10^8` → **TLE!**
> - Trying `O(N log N)`: `2×10^5 × 18 ≈ 3.6×10^6` ops → well under `10^8` → **Accepted!**

| Max `N` (1–2s Time Limit) | Max Allowed Complexity | What This Means & Typical Techniques |
| :--- | :--- | :--- |
| `N ≤ 10–12` | `O(N!)` | You can try **every ordering** (`next_permutation`) or brute-force backtracking. |
| `N ≤ 20–22` | `O(2^N)` or `O(N · 2^N)` | You can try **every subset** (`1 << n` bitmasks) or Bitmask DP (`2^20 ≈ 10^6`). |
| `N ≤ 40` | `O(2^(N/2))` | `2^40` is too slow, so split into two halves of `20` (**Meet-in-the-Middle**: `2^20 ≈ 10^6`). |
| `N ≤ 100` | `O(N^4)` | 4 nested loops or 4D DP (`100^4 = 10^8`). |
| `N ≤ 400–500` | `O(N^3)` | 3 nested loops, Floyd-Warshall all-pairs shortest paths, or 3D DP (`500^3 = 1.25×10^8`). |
| `N ≤ 2,000–5,000` | `O(N^2)` | 2 nested loops, comparing all pairs, or 2D DP (`5000^2 = 2.5×10^7`). |
| `N ≤ 10^5–2×10^5` | `O(N log N)` | **Most common ICPC/CF constraint.** `O(N^2)` will TLE. Use sorting, binary search, two pointers, DSU, Dijkstra, Segment Tree/BIT, or `set`/`map`. |
| `N ≤ 10^6–10^7` | `O(N)` or `O(N log log N)` | Even `O(N log N)` may be tight. Use linear scans, prefix sums, BFS/DFS, Sieve of Eratosthenes, or 1D DP. |
| `N ≤ 10^9–10^18` | `O(sqrt(N))`, `O(log N)`, or `O(1)` | You **cannot** loop up to `N`. Use math formulas (`O(1)`), binary search on answer / `modpow` / GCD (`O(log N)`), or divisor/prime checks (`O(sqrt(N))`). |

---

## 3. Common Series & Their Complexities

Knowing these series saves you from misjudging whether a loop will TLE:

| Series / Pattern | Formula / Sum | Resulting Complexity | Where It Appears in Code |
| :--- | :--- | :-: | :--- |
| **Arithmetic Series** | `1 + 2 + ... + n = n(n + 1) / 2` | `O(N^2)` | Nested loop `for i=0..n: for j=i..n` (still `O(N^2)`, NOT `O(N)`) |
| **Sum of Squares** | `1^2 + 2^2 + ... + n^2 = n(n + 1)(2n + 1) / 6` | `O(N^3)` | Triple nested triangle loops |
| **Harmonic Series** | `n/1 + n/2 + n/3 + ... + n/n ≈ n · ln(n)` | **`O(N log N)`** | **Divisor loops**: `for (i = 1..n) for (j = i..n; j += i)` — looks like `O(N^2)` but is actually fast `O(N log N)`! |
| **Prime Harmonic Sum** | `n/2 + n/3 + n/5 + ... + n/p ≈ n · ln(ln(n))` | **`O(N log log N)`** | **Sieve of Eratosthenes** (`for i` prime, step `i`) — nearly linear! |
| **Shrinking Geometric** | `n + n/2 + n/4 + ... < 2n` | **`O(N)`** | Loops that process `n`, then half `n/2`, etc. (e.g., building a heap or merge steps) |
| **Growing Geometric** | `1 + 2 + 4 + ... + 2^k = 2^(k+1) - 1` | **`O(2^k)`** | Dominated by the **last term** (`2^k`) |
| **Halving (Binary)** | `n → n/2 → n/4 → ... → 1` (`log₂ n` steps) | **`O(log N)`** | Binary search, GCD, binary exponentiation (`modpow`), tree height |
| **Divide & Conquer** | `T(n) = 2T(n/2) + O(n)` | **`O(N log N)`** | Merge sort, `std::sort`, Segment Tree build/query |

---

## 4. Essential Formulas & Common Traps

- **Ceiling Integer Division** *(round `a / b` UP for positive integers)*:
  - Normal `a / b` rounds down (`7 / 3 = 2`). To round up without floating-point inaccuracy, use **`(a + b - 1) / b`** (`(7 + 3 - 1) / 3 = 3`).
- **Safe Modulo for Negative Numbers**:
  - In C++, `-7 % 5` gives `-2` (not `3`!). Whenever subtraction happens before `% MOD`, wrap it as **`((x % MOD) + MOD) % MOD`** so the result is always in `[0, MOD - 1]`.
- **Standard Competitive Programming Modulos**:
  - Problems almost always ask for answers modulo **`1'000'000'007` (`1e9 + 7`)** or **`998'244'353`** (both are prime numbers, which allows modular inverse via Fermat's Little Theorem).
- **Comparing Floating-Point Numbers (`double`)**:
  - `0.1 + 0.2` in binary floating-point is `0.30000000000000004`, so `a == b` often fails! Compare with a tiny tolerance: **`abs(a - b) < 1e-9`**.
- **`cin` Followed by `getline` Trap**:
  - `cin >> n;` reads the number `n` but leaves the newline `'\n'` sitting in the input buffer. A `getline(cin, s)` right after it will read an empty string! Fix it with **`cin.ignore();`** (or `getline(cin >> ws, s);`).
- **`.size()` Unsigned Underflow Trap**:
  - `v.size()` returns an *unsigned* integer. If `v` is empty (`size == 0`), writing `v.size() - 1` wraps around to `18,446,744,073,709,551,615` and crashes your loop! Always cast **`(int)v.size()`**.

---

## 5. Useful C++20 Built-in Functions (`<bits/stdc++.h>`)

All of these are already available via `#include <bits/stdc++.h>`—using them keeps your code short, fast, and bug-free:

### Math & Bit Manipulation (`<numeric>`, `<bit>`)
| Function | Complexity | What It Does & Example |
| :--- | :-: | :--- |
| `gcd(a, b)` | `O(log(min(a,b)))` | Greatest Common Divisor of `a` and `b`. Example: `gcd(12, 18) == 6`. |
| `lcm(a, b)` | `O(log(min(a,b)))` | Least Common Multiple. Example: `lcm(4, 6) == 12` *(watch for overflow if `a * b > 2e9`—cast inputs to `ll`)*. |
| `popcount(x)` | `O(1)` | Counts how many `1`-bits are in `x` (requires unsigned type!). Example: `popcount(13ULL) == 3` (`1101₂`). |
| `bit_width(x)` | `O(1)` | Number of bits needed to store `x` (`⌊log₂(x)⌋ + 1` for `x > 0`). Example: `bit_width(8ULL) == 4`. |
| `countr_zero(x)` | `O(1)` | Counts trailing `0`-bits (the power of 2 dividing `x`). Example: `countr_zero(12ULL) == 2` (`1100₂`). |
| `has_single_bit(x)` | `O(1)` | Returns `true` if `x` is an exact power of 2 (`1, 2, 4, 8, ...`). Example: `has_single_bit(16ULL) == true`. |

### Ranges, Algorithms & Containers (`<algorithm>`, `<numeric>`)
| Function | Complexity | What It Does & Example |
| :--- | :-: | :--- |
| `iota(all(v), start)` | `O(N)` | Fills `v` with consecutive values starting at `start`. Example: `iota(all(p), 0)` fills `0, 1, 2, ...` (great for DSU). |
| `accumulate(all(v), 0LL)` | `O(N)` | Sums all elements in `v`. **Always pass `0LL`** (not `0`) so the sum uses `long long` and doesn't overflow! |
| `partial_sum(all(v), p.begin())` | `O(N)` | Computes prefix sums of `v` into `p` (`p[i] = v[0] + ... + v[i]`). |
| `sort(all(v))` / `sort(rall(v))` | `O(N log N)` | Sorts `v` ascending (`all`) or descending (`rall`). |
| `reverse(all(v))` | `O(N)` | Reverses a vector or string in-place. |
| `lower_bound(all(v), x)` | `O(log N)` | On a **sorted** vector, returns iterator to first element **`>= x`**. Index: `lower_bound(all(v), x) - v.begin()`. |
| `upper_bound(all(v), x)` | `O(log N)` | On a **sorted** vector, returns iterator to first element **`> x`**. Count of `x` in sorted `v`: `upper_bound(...) - lower_bound(...)`. |
| `unique(all(v))` | `O(N)` | Moves consecutive duplicates to the end. Remove all duplicates from sorted `v` with `v.erase(unique(all(v)), v.end());`. |
| `*min_element(all(v))` / `*max_element(all(v))` | `O(N)` | Returns the minimum / maximum value in `v` (don't forget the `*`!). |
| `minmax({a, b, c})` | `O(1)` | Returns `{min, max}` pair across 2+ values without nested `min(a, min(b, c))`. |
| `next_permutation(all(v))` | `O(N)` per call | Rearranges `v` into the next lexicographical permutation; returns `false` when it wraps back to sorted. |

---

## 6. WA / TLE / RE / MLE Debugging Checklist

### Wrong Answer (`WA`) — *"Your code ran, but printed the wrong output"*
- [ ] **Overflow:** Could any sum, product, or `1 << k` exceed `int` (`2×10^9`)? Switch to `ll` and `1LL`.
- [ ] **Dirty state between test cases:** Did you forget to `.clear()` global vectors/maps/visited arrays between `t` test cases?
- [ ] **Edge cases:** Manually trace `n = 0`, `n = 1`, all elements equal, negative numbers, and already-sorted input.
- [ ] **0-based vs 1-based indexing:** Graph vertices and ranges in problem statements are usually **1-based** (`1..n`), while C++ vectors are **0-based** (`0..n-1`).
- [ ] **Output formatting:** Check exact casing (`YES`/`NO` vs `Yes`/`No`) and decimal precision (`fixed << setprecision(10)`).

### Time Limit Exceeded (`TLE`) — *"Your code was too slow"*
- [ ] **`endl` inside loops:** `endl` flushes the output buffer every single line (very slow). Always use **`nl`** (`'\n'`).
- [ ] **Missing `fastio;`:** Make sure `ios::sync_with_stdio(false); cin.tie(nullptr);` is at the top of `main()`.
- [ ] **Using `unordered_map` on Codeforces:** Hackers can craft inputs that make `unordered_map` degrade from `O(1)` to `O(N)` per lookup. Use `std::map` (`O(log N)` guaranteed) or a custom `splitmix64` hash.
- [ ] **Copying vectors/strings in calls:** Passing `vector<int> a` by value copies the whole vector on every function call. Pass **`const vector<int>& a`** (by reference).
- [ ] **Hidden `O(N^2)`:** Calling `v.erase(v.begin())`, building strings with `s = s + c` (use `s += c`), or calling `memset` over the full array inside a loop over `N`.

### Runtime Error (`RE`) — *"Your program crashed"*
- [ ] **Out-of-bounds access:** Accessing `a[i + 1]` when `i == n - 1`, or sizing `dp` as `n` when you access `dp[n]` (size it `n + 1`).
- [ ] **Division / modulo by zero:** Check `x % y` or `x / y` when `y` could be `0`.
- [ ] **Stack overflow / infinite recursion:** Missing base case, or forgetting to mark `vis[u] = true` *before* recursing in DFS.

### Memory Limit Exceeded (`MLE`) — *"Your program used too much RAM"*
- [ ] **Huge 2D arrays:** `int dp[10000][10000]` takes `400 MB` (exceeds `256 MB` limit). Switch to a 1D rolling DP array or smaller types (`bool`/`char`).
- [ ] **Storing unnecessary copies:** Avoid creating massive `vector<vector<int>>` structures inside loops or recursion.
