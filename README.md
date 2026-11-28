# AI 2025 – Rover Pathfinding

A planetary exploration rover simulation that combines **reactive (reflex) control** with **deliberative path planning** (A\* search) over a hazardous 30×30 terrain grid. The rover must reach a goal while managing battery, avoiding cliffs/rocky terrain, and reacting to radiation hotspots and sand traps.

## Highlights

- **Terrain-aware grid world** with 8 terrain types (flat, sandy, rocky, cliffs, recharge stations, landmarks, radiation hotspots, sand traps).
- **A\* planner** with pluggable heuristics: Manhattan, Euclidean, Chebyshev, and Diagonal distance.
- **Reflex agent** that overrides planning for safety: low-battery emergency recharge, backtracking on dead-ends, and goal detection.
- **Heuristic benchmark** comparing node expansions, path cost, runtime, and optimality across multiple scenarios.
- **Visualization** of terrain, planned paths, and heuristic performance.

## Project structure

```
.
├── planetary_rover_part1.ipynb        # Part 1: reflex + path-planning rover
├── planetary_rover_part2.ipynb        # Part 2: extended rover simulation
├── rover_heuristics_comparison.ipynb  # A* heuristic comparison & analysis
├── explore.png                        # Exploration / path visualization
├── heu.png                            # Heuristic comparison visualization
├── report/
│   ├── progress_report_part1.pdf
│   ├── progress_report_part1_final.pdf
│   ├── progress_report_part2.pdf
│   └── latex/                         # LaTeX sources to rebuild the reports
└── README.md
```

## Sample visuals

### Rover exploration

![Rover exploration](explore.png)

### Heuristic comparison

![Heuristic comparison](heu.png)

## Running

The notebooks are self-contained (only standard scientific Python libraries).

```bash
pip install numpy pandas matplotlib seaborn jupyter
jupyter notebook
```

Open any of the `*.ipynb` notebooks and run all cells.

## Heuristics compared

| Heuristic | Best for | Notes |
|-----------|----------|-------|
| Manhattan distance | 4-connected grids | Admissible, fast |
| Euclidean distance | 8-connected / continuous | Tighter estimate |
| Chebyshev distance | 8-connected grids | Accounts for diagonals |
| Diagonal distance | 8-connected grids | Balances cost and accuracy |

## Reports

The `report/` folder contains the progress reports (PDF) and the LaTeX sources needed to rebuild them (`report/latex/`). To rebuild:

```bash
cd report/latex
pdflatex AIPROJECT.tex
```

## License

This project builds on the AIMA Python codebase (MIT-style). See individual files for details.
```
path: /home/aagamsheth/AI_2025_RoverPathFinding/README.md