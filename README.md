# Problem Solving (C++ & Competitive Programming)

Structured C++ workspace for **Codeforces**, **VJudge**, and **LeetCode**, configured for **VS Code** (`g++` C++20, `gdb`, CPH, and LeetCode extension).

## Repository Structure

- **[training-plan/](training-plan/README.md)** — Entry-to-Advanced Codeforces Gym roadmaps:
  - [Plan 1: Easy → Hard](training-plan/GYMS_BY_DIFFICULTY.md)
  - [Plan 2: Topic-by-Topic (`T01`–`T12`)](training-plan/GYMS_BY_TOPIC.md)
  - [Progress Tracker & Mistake Log](training-plan/PROGRESS_TRACKER.md)
  - [VJudge Setup & Sheet Configs](training-plan/VJUDGE_SETUP.md)
  - [Complexity, Debugging & Templates Cheat Sheet](training-plan/CHEATSHEET.md)
- **[docs/](docs/SETUP.md)** — Environment & tool guides:
  - [VS Code + MSYS2 C++ Setup](docs/SETUP.md)
  - [CPH Instructions](docs/CPH_INSTRUCTIONS.md)
  - [LeetCode Extension Instructions](docs/LEETCODE_INSTRUCTIONS.md)
- **problems/** — Solved solutions:
  - `problems/codeforces/Plan-1_Easy-to-Hard/`
  - `problems/codeforces/Plan-2_By-Topic/`
  - `problems/leetcode/`

## Cloning to a New Device

This workspace uses portable commands (`g++`, `gdb`, `${workspaceFolder}`) with **no hardcoded paths** in `.vscode/`. Before running or debugging on a new machine:

1. **Ensure `g++` and `gdb` are installed and in your `PATH`** (on Windows, install MSYS2 UCRT64 and add `C:\msys64\ucrt64\bin` to `PATH` — see [docs/SETUP.md](docs/SETUP.md)).
2. Verify in a new terminal:
   ```powershell
   g++ --version
   gdb --version
   ```
3. Install the VS Code extensions listed in [docs/SETUP.md](docs/SETUP.md).
