# multi-robot-comms-fault-allocation

> When 30% of comms links drop, who gets the task? A distributed auction
> system for fault-tolerant multi-robot coordination.

![Python](https://img.shields.io/badge/python-3.10+-blue)
![License](https://img.shields.io/badge/license-MIT-green)

---

## The Problem

Multi-robot systems assume communication. In the real world — warehouses,
disaster response, planetary rovers — communication links drop. When they
do, most systems either freeze, duplicate work, or drop tasks entirely.

This project simulates a fleet of robots that must re-allocate tasks
dynamically when communication links fail, using a distributed auction
algorithm. No central coordinator. No shared memory. Robots only know
what their neighbours tell them.

---

## Demo

![Simulation GIF](docs/demo.gif)

| Failure Rate | Tasks Completed | Re-allocations | Avg Completion Time |
|-------------|----------------|----------------|---------------------|
| 0% | TBD | TBD | TBD |
| 10% | TBD | TBD | TBD |
| 20% | TBD | TBD | TBD |
| 30% | TBD | TBD | TBD |
| 50% | TBD | TBD | TBD |

---

## How It Works
```
robots spawn → tasks appear → comms graph built
↓
auction round begins
each robot bids on
nearest unassigned task
↓
bids shared with neighbours
highest bidder wins task
↓
comms failure injected
edges dropped randomly
↓
disconnected robots detect
missing neighbours →
local re-auction triggered
↓
metrics recorded per run

**The auction algorithm (CBBA — Consensus-Based Bundle Algorithm):**
Each robot maintains a local view of task assignments. Robots bid on
tasks based on distance and current load. Bids are shared only with
neighbours in the comms graph. When consensus is reached, assignments
are locked. When comms fail, affected robots re-run the auction on
their local subgraph.
```

---

## Quickstart

```bash
git clone https://github.com/YOUR_USERNAME/multi-robot-comms-fault-allocation
cd multi-robot-comms-fault-allocation
pip install -r requirements.txt

# Run simulation with default settings (5 robots, 10 tasks, 20% failure)
python simulate.py

# Run with custom parameters
python simulate.py --robots 8 --tasks 15 --failure-rate 0.3

# Run full benchmark across all failure rates
python benchmark.py

# Animate the simulation
python animate.py --failure-rate 0.3
```

---

## Project Structure
```
multi-robot-comms-fault-allocation/
├── robots/
│   ├── robot.py              # Robot agent — state, bidding, comms
│   └── auction.py            # CBBA auction logic
├── environment/
│   ├── world.py              # 2D grid world, task generation
│   └── comms.py              # Communications graph, failure injection
├── simulate.py               # Single run entrypoint
├── benchmark.py              # Multi-run benchmark across failure rates
├── animate.py                # Matplotlib animation
├── metrics.py                # Data collection and reporting
├── docs/
│   └── demo.gif              # Animated simulation
├── results/                  # Benchmark output (gitignored)
├── requirements.txt
└── README.md
```

---

## Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `--robots` | `5` | Number of robots in the fleet |
| `--tasks` | `10` | Number of tasks to complete |
| `--failure-rate` | `0.2` | Fraction of comms links to drop |
| `--world-size` | `100` | Grid world dimensions (NxN) |
| `--comms-range` | `40` | Robot communication range |
| `--seed` | `42` | Random seed for reproducibility |

---

## Results

*(Filled in after benchmark runs)*

**Key finding:** TBD

---

## Why This Is Hard

A naive approach would use a central coordinator to assign tasks. This
fails immediately when the coordinator loses comms. A fully distributed
approach requires robots to reach consensus without global information —
each robot only knows what its current neighbours tell it.

The interesting failure mode is **network partitioning** — when the
comms graph splits into two disconnected subgraphs. Robots in each
partition must independently complete tasks without knowing what the
other partition is doing, risking duplication or gaps.

---

## Relevance

Directly applicable to:
- Warehouse robotics (AMR fleets)
- Search and rescue multi-robot systems
- Planetary rover coordination (NASA, ESA)
- Autonomous drone swarms
- Industrial AGV systems

---

## Known Limitations and Roadmap

### Current Limitations

**Simplified comms model** — links either exist or don't. Real comms
degrade gradually with distance and interference.

**No message delay** — in reality, consensus takes time to propagate.
This simulation assumes instant message delivery within range.

**2D only** — the world is a flat grid. Drone swarms and real warehouse
environments are 3D.

### Roadmap

- [ ] Message delay and packet loss simulation
- [ ] 3D environment support
- [ ] Dynamic task arrival (tasks appear mid-simulation)
- [ ] Robot failure (not just comms failure)
- [ ] ROS2 integration for deployment to real hardware

---

## License

MIT
