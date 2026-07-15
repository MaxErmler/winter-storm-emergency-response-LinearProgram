# Winter Storm Emergency Response Optimization

**Authors:** Maximillian Ermler, Jorge Cruz-Muniz, Gabe Derocher  
**TOPIC:** Linear Programming

---

## Overview

Mixed-integer linear program formulated to minimize the makespan of emergency response operations across Ann Arbor following a winter storm. The model optimally dispatches relief teams across 41 city regions to address fallen trees, power outages, frozen pipes, and snow accumulation — minimizing the time at which the last emergency is resolved.

---

## Problem Structure

- **City:** Ann Arbor, MI — 41 official zoning regions with inter-region travel times
- **Emergencies:** Four types — electrical, plumbing, snow removal, fallen trees
- **Decision:** Assign teams to emergencies across shifts, sequencing jobs to minimize completion time
- **Objective:** Minimize makespan (end time of last completed job)

---

## Model Formulation

### Decision Variables
- **x[t, k, i, j, s]** — binary: does team t travel from location i to job j on shift s as job k in sequence
- **z[t, k, i, j, s]** — continuous: start time of team t's k-th job traveling from i to complete job j on shift s
- **w** — continuous: makespan (end time of last job)

### Key Constraints
- All emergencies must be completed
- Jobs must start and finish within a single shift window
- Travel time between jobs accounted for in sequencing
- One job per team at a time — no overlap
- Teams begin and return to base each shift

### Solver
Implemented in Python using **Gurobi**

---

## Example Solution

2 regions · 2 teams · 5 emergencies · 1 shift (12 hours)

| Team | Job | Region | Duration | Start Time |
|------|-----|--------|----------|------------|
| 1 | Plumbing | 2 | 120 min | 0 min |
| 1 | Electrical | 2 | 180 min | 120 min |
| 2 | Electrical | 1 | 180 min | 55.76 min |
| 2 | Snow | 2 | 30 min | 237.17 min |
| 2 | Snow | 1 | 30 min | 268.59 min |

**Optimal makespan: 300 minutes**

---

## Key Findings

- Binary decision variables grow rapidly with problem size — computational complexity scales with regions × emergencies × teams × shifts
- Model successfully minimizes makespan on condensed 2-region example
- Alternative objectives explored: minimizing population affected, severity-weighted response, minimizing total response time

---

## Files

| File | Description |
|------|-------------|
| `IOE510_Project_Presentation.pdf` | Full slide deck with formulation, constraints, and solved example |
| `IOE510_Project_Poster.pdf` | One-page visual summary |
