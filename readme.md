# Knapsack Algorithm Visualizer

An interactive, single-file teaching tool that visualizes and compares **Fractional Knapsack (Greedy)** and **0/1 Knapsack (Dynamic Programming)** side by side.

**[Live Demo →](https://diyakunwar.github.io/KNAPSACK-VISUALIZER/)**

---

## What It Does

- **Split-screen visualization** — Fractional greedy on the left, 0/1 DP table filling on the right, same items, same capacity
- **Step-by-step animation** — play, pause, step forward, or click any row in the history table to jump to that moment
- **Live pseudocode sync** — the currently executing line highlights and auto-scrolls as the animation runs
- **Live complexity chart** — actual operation counts plotted against O(n log n) and O(n·W) theoretical curves in real time
- **Sort impact analysis** — shows exactly how much value is lost when items are not sorted by V/W ratio first
- **Overlapping subproblems demo** — highlights which DP cells are reused and how many times, making the DP advantage over brute force concrete
- **Counterexample preset** — a case where greedy fails for 0/1, proving why DP is necessary

---

## Algorithms Covered

| | Fractional Knapsack | 0/1 Knapsack |
|---|---|---|
| **Paradigm** | Greedy | Dynamic Programming |
| **Items** | Divisible (fractions allowed) | Indivisible (whole or nothing) |
| **Time** | O(n log n) | O(n·W) |
| **Space** | O(n) | O(n·W) |
| **Optimal?** | Always | Always (for integer items) |

---

## How to Use

1. Open `index.html` in any browser — no installation, no internet required
2. Load a preset or enter custom items (`weight, value` one per line)
3. Click **Build**, then **Play** or use **Step** to go one step at a time
4. Use the speed slider (0.25× to 4×) to control animation pace
5. Click any row in the history table to jump back to that step

---

## Presets

| Preset | Description |
|--------|-------------|
| Classic Mix | 10 items, capacity 50 — general case |
| Tight Fit | 8 items, capacity 15 — constrained capacity |
| High Value | 12 items, capacity 30 — dense item set |
| Random 20 | 20 randomly generated items |
| Greedy Fails | Counterexample where greedy gives a suboptimal 0/1 solution |
| Worst Case 0/1 | All items have w=W — forces every DP cell to be computed |

---

## Tech Stack

Pure **HTML5 · CSS3 · Vanilla JavaScript (ES6+)**: no frameworks, no libraries, no dependencies. 
Everything is contained in a single `index.html` file.

---

## Course

**BCS 309 — Algorithms I** · School of Engineering, Applied Sciences and Technology · Spring 2026