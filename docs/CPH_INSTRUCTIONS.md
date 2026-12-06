# Competitive Programming Helper (CPH) — Detailed Guide

**Competitive Programming Helper (CPH)** (`divyanshuagrawal.competitive-programming-helper`) lets you compile, run, and verify your C++ solutions against multiple test cases directly inside VS Code—without manually typing inputs into the terminal every time.

---

## 1. Opening CPH in VS Code

1. Open any `.cpp` file inside `ProblemSolving` (e.g., `sample.cpp`).
2. Open the CPH panel using any of these:
   - Click the **CPH icon** (flask/test-tube icon) in the left **Activity Bar**, **or**
   - Press **`Ctrl+Alt+B`** to run test cases for the active file, **or**
   - Press **`Ctrl+Shift+P`** and type **`CPH:`** to see all CPH commands.

---

## 2. Method A: Adding & Running Test Cases Manually

1. Open your `.cpp` file in the editor.
2. Open the **CPH** side panel.
3. Click **`+ New Testcase`** (or **`Create Testcase`**).
4. Enter:
   - **Input**: paste the sample input (e.g., `5` then `1 2 3 4 5`).
   - **Expected Output**: paste the expected output (e.g., `15`).
5. Add as many test cases as you want (`+ New Testcase`).
6. Click **`Run All`** (or press **`Ctrl+Alt+B`**) to compile and run all test cases at once.

### Understanding the Results
- **Passed (Green)**: Your `stdout` (`cout`) matches Expected Output (CPH ignores trailing whitespace/newlines by default).
- **Failed (Red)**: Shows **Your Output** vs **Expected Output** side-by-side so you can spot differences immediately.
- **TLE (Time Limit Exceeded)**: Execution exceeded CPH's configured timeout (default is usually 3000–5000 ms).
- **Compilation Error (CE)**: Displays `g++` errors directly in the panel.
- **Debug Output (`stderr`)**: Anything printed with **`dbg(...)`** (or `cerr`) appears in the **Stderr** section of the test case card and **does not** fail the test case (configured via `"cph.general.ignoreSTDERROR": true` in `.vscode/settings.json`).

---

## 3. Method B: Auto-Importing Problems (Competitive Companion)

Instead of copying and pasting test cases by hand, pair CPH with the **Competitive Companion** browser extension:

1. **Install Competitive Companion** in your browser:
   - [Chrome / Edge Web Store](https://chromewebstore.google.com/detail/competitive-companion/cjnmckjndlpiamhfimnnjmnckgghkjbl)
   - [Firefox Add-ons](https://addons.mozilla.org/en-US/firefox/addon/competitive-companion/)
2. Make sure VS Code is open to `ProblemSolving` (CPH automatically listens on port `27121` in the background).
3. Open a problem page on **Codeforces**, **AtCoder**, **CSES**, **LeetCode**, **CodeChef**, etc.
4. Click the **green `+` icon** (Competitive Companion) in your browser toolbar.
5. CPH will automatically:
   - Create a `.cpp` file named after the problem in your workspace.
   - Open it in VS Code.
   - Pre-load all sample **Input** and **Expected Output** test cases in the CPH sidebar.
6. Type `cp` + **`Tab`** to insert your template, write `solve()`, and press **`Ctrl+Alt+B`** to test!

---

## 4. Managing Test Cases

- **Run a single test case**: Click the **Play (`▶`)** button on that specific test case card.
- **Skip a test case**: Toggle/disable it if you only want to focus on a specific failing case.
- **Delete a test case**: Click the **Trash** icon on the test case card.
- **Where test cases are saved**: CPH stores test case data in a `.cph` subfolder inside your workspace so your test cases persist when you reopen the file later.

---

## 5. How CPH Compiles Your Code in This Workspace

In `.vscode/settings.json`, CPH is pre-configured to use your MSYS2 UCRT64 `g++` compiler:

```json
"cph.language.cpp.Command": "C:/msys64/ucrt64/bin/g++.exe",
"cph.language.cpp.Args": "-std=c++20 -Wall -Wextra -Wshadow -O2 -DLOCAL"
```

- **`-std=c++20`**: Enables modern C++20 features (`std::ranges`, `std::gcd`, structured bindings, etc.).
- **`-Wall -Wextra -Wshadow`**: Warns you about unused variables, signed/unsigned comparisons, and shadowed variables.
- **`-O2`**: Runs with optimizations enabled (close to online judge speed).
- **`-DLOCAL`**: Activates your `#ifdef LOCAL` `dbg(x)` macro locally while keeping submissions clean on online judges.

---

## 6. Troubleshooting

- **Competitive Companion says it can't connect**:
  - Make sure VS Code is open and CPH is enabled.
  - Check that nothing else is blocking port `27121`, or run **`Ctrl+Shift+P` → `Developer: Reload Window`**.
- **CPH fails to find `g++`**:
  - Verify `C:\msys64\ucrt64\bin\g++.exe` exists and restart VS Code if you recently updated `PATH`.
- **When you need interactive debugging instead of CPH**:
  - Set a breakpoint in your `.cpp` file and press **`F5`** to launch `gdb` (configured in `.vscode/launch.json`).

---

## 7. Codeforces / CSES (`cp`) vs. LeetCode (`lc`)

### A. Codeforces / AtCoder / CSES (`cp` snippet)
These judges read from `cin` and write to `cout`:
1. Type `cp` + **`Tab`**.
2. Write your logic inside `void solve() { ... }`.
3. Uncomment `// cin >> t;` if the problem has multiple test cases.
4. Run with **CPH** (`Ctrl+Alt+B`) or debug with **`F5`**.

### B. LeetCode (`lc` snippet)
LeetCode does **not** use `void solve()` or `cin`/`cout`—instead, LeetCode gives you a `class Solution` with a specific method name (like `twoSum`, `maxProfit`, `isValid`, etc.).

**Step-by-step example (Two Sum):**
1. Create a file (e.g., `problems/two_sum.cpp`) and type `lc` + **`Tab`**.
2. Paste LeetCode's `class Solution` method inside `class Solution`:
   ```cpp
   class Solution {
   public:
       vector<int> twoSum(vector<int>& nums, int target) {
           // your solution here
           return {};
       }
   };
   ```
3. In `main()`, create sample inputs and call **that method** on `sol`:
   ```cpp
   int main() {
       Solution sol;
       vector<int> nums = {2, 7, 11, 15};
       auto ans = sol.twoSum(nums, 9);
       for (int x : ans) cout << x << ' ';
       cout << nl;
       return 0;
   }
   ```
4. Build/run or debug:
   - Press **`F5`** to debug with breakpoints, **or**
   - Press **`Ctrl+Shift+B`** to compile, then run `.\two_sum.exe` in the terminal (or add a CPH test case with empty Input and Expected Output `0 1`).
5. When it works, copy **only `class Solution { ... };`** back to LeetCode and submit. *(If you used shorthands like `vi` or `fori` inside `class Solution`, replace them with standard C++ or copy those `#define`/`using` lines too.)*
