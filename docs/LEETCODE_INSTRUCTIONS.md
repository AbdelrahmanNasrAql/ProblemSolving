# LeetCode Extension (`LeetCode.vscode-leetcode`) — Guide

**LeetCode** (`LeetCode.vscode-leetcode` v0.18.4) is installed in your `JetBrains Darcula` profile and configured for C++ inside `ProblemSolving`.

---

## Account Credentials

- **Username**: `aqlx`
- **Password**: `Aqlx123*#`

> [!WARNING]
> Do not commit or push this file to a public Git repository while your password is stored here.

---

## 1. First-Time Sign-In

1. Click the **LeetCode icon** in the left Activity Bar (or press `Ctrl+Shift+P` → **`LeetCode: Sign in`**).
2. Choose **Sign in with Cookie** *(recommended—password login often gets blocked by CAPTCHA)*:
   - First, enter your **username** (`aqlx`) when prompted.
   - Next, VS Code shows **one Cookie input box**. Get the value using either method below:

   **Easiest Method (Copy full Cookie header):**
   1. Log in to [leetcode.com](https://leetcode.com) in Chrome/Edge.
   2. Press **`F12`** → open the **Network** tab → refresh (`F5`).
   3. Click any request to `graphql` (or `leetcode.com`) → **Headers** → **Request Headers**.
   4. Find **`Cookie:`**, right-click its value → **Copy value**, and paste it into the VS Code box.

   **Manual Method (if copying from Application → Cookies):**
   Paste both cookies into the single box in this exact format:
   ```text
   LEETCODE_SESSION=paste_session_value_here;csrftoken=paste_csrf_value_here;
   ```

---

## 2. Configured Workspace Settings (`.vscode/settings.json`)

- **Default language**: `cpp`
- **Save folder**: `problems/leetcode/`
- **File naming**: `${id}.${kebab-case-name}.${ext}` (e.g., `1.two-sum.cpp`)
- **Problem description**: Opens cleanly in a side Webview (`In Webview`)
- **Inline shortcuts**: `Test` and `Submit` CodeLens buttons appear directly above `class Solution`

---

## 3. Solving & Submitting a Problem

1. Open the **LeetCode** sidebar and click any problem (e.g., `1. Two Sum`).
2. Click **`Code Now`** in the problem description Webview.
3. VS Code creates `problems/leetcode/1.two-sum.cpp` with `class Solution { ... };`.
4. At **line 1** (above `class Solution`), type **`lc`** + **`Tab`** to insert `#include <bits/stdc++.h>`, `using namespace std;`, type aliases (`ll`, `vi`, `vll`, `pii`), and `#define` shorthands (`nl`, `all`, `rall`, `fori`, `rfor`).
5. Write your solution inside `class Solution`.
   - **Test against sample cases**: Click **`Test`** above `class Solution` (runs on LeetCode's judge).
   - **Submit**: Click **`Submit`** above `class Solution`.

> [!TIP]
> **Local Testing with `F5` or CPH**: At the bottom of the file (below `// @lc code=end`), type **`lcmain`** + **`Tab`** to insert an `#ifdef LOCAL` `int main()` block. It compiles and runs locally in **`F5`** (`gdb`) and **CPH**, and is automatically ignored by LeetCode's server when you click **Test** or **Submit**.

---

## 4. Local Testing Prototype (`lcmain`)

Use this prototype inside `#ifdef LOCAL` `main()` when you want to test or debug (`F5`) locally without writing `cin` parsers (works for vectors, strings, 2D grids, etc.):

```cpp
#ifdef LOCAL
int main() {
    Solution sol;

    // 1. Define sample inputs directly
    vi nums = {2, 7, 11, 15};
    int target = 9;

    // 2. Call Solution's method
    auto ans = sol.twoSum(nums, target);

    // 3. Print / inspect result
    for (auto &x : ans) cout << x << ' ';
    cout << nl;

    return 0;
}
#endif
```

- **Debug with breakpoints**: Click to the left of a line number and press **`F5`**.
- **Quick compile & run**: Press **`Ctrl+Shift+B`** or use **CPH** (`Ctrl+Alt+B`).
