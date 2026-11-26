# CS50 AI - Project 0: Degrees

Implements Breadth-First Search (`shortest_path`) to compute the shortest movie-actor connection chain between two actors.

## Project Structure

```text
degrees/
├── degrees.py      # Main program & BFS shortest_path implementation
├── util.py         # Node, StackFrontier, and QueueFrontier classes
├── README.md       # Setup and submission guide
└── small/          # Sample dataset for local testing
    ├── movies.csv
    ├── people.csv
    └── stars.csv
```

## Running Locally

Requires **Python 3.12** (standard library only; no external dependencies).

```bash
python degrees.py small
```

Example test inputs on `small`:
- **Connected (2 degrees):** `Kevin Bacon` -> `Sally Field`
- **Connected (1 degree):** `Kevin Bacon` -> `Tom Cruise`
- **Disconnected (`Not connected.`):** `Emma Watson` -> `Kevin Bacon`
- **Same Person (`0 degrees of separation.`):** `Tom Hanks` -> `Tom Hanks`

## CS50 Submission Note

When pushing directly via Git to `me50/MK747-kun`, **only commit `degrees.py` and `util.py`** (do not include `small/`, `large/`, or `README.md` unless desired, as CS50 explicitly instructs excluding dataset folders).
