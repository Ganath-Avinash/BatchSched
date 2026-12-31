# BatchSched

**You must pick today's jobs without knowing what arrives tomorrow. Which rule copes best?**

A browser simulator that compares three ways to schedule jobs that have a size and a deadline. Course project for Design and Analysis of Algorithms (23CSE211).

**[Try it live](https://ganath-avinash.github.io/BatchSched/)** (sign-in needed)

## The three rules

| Rule | Picks first | Good at | Weak at |
|---|---|---|---|
| **EDF with smoothing** | The nearest deadline, then the smaller job | Missing few deadlines, even load | Large jobs can wait |
| **Largest first** | The biggest job | Getting through a lot of work | Small urgent jobs expire |
| **Random** | Any job | Being the baseline to beat | Everything else |

Each day the simulator drops expired jobs, sorts the rest by the chosen rule, runs the first *N*, and updates the numbers. Sorting makes a day cost O(n log n) for *n* waiting jobs.

## What you can do

- Add jobs by hand, run one day, or run a whole week with random arrivals
- **Inject Worst Case:** 11 heavy, urgent jobs at once
- **Compare Strategies:** the same jobs under all three rules, side by side
- **Step by Step:** see why each job was picked
- Follow work done, backlog, expired jobs and how uneven the load is

## Run it

Sign-in uses Firebase, so serve the folder instead of opening the file directly:

```bash
git clone https://github.com/Ganath-Avinash/BatchSched.git
cd BatchSched
python -m http.server 8000     # http://localhost:8000/login.html
```

The same algorithms are also in C, in `C_With_Same_Algo/`:

```bash
gcc C_With_Same_Algo/batchscheduler_multiday.c -o batch
./batch
```

## What is where

| File | Contents |
|---|---|
| `scheduler.js` | The three rules |
| `simulation.js` | Multi-day runs and the worst case |
| `charts.js` | Charts (Chart.js) |
| `index.html`, `login.html`, `style.css` | The pages |
| `firebase-config.js` | Sign-in settings |

## Licence

[MIT](LICENSE)

Made by [Ganath Avinash](https://github.com/Ganath-Avinash).
