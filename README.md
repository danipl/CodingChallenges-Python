# CodingChallenges-Python

Python interview preparation repository powered by AI coaching skills. Covers three hiring tracks:

1. **Whiteboard Algorithms** (`algo/`) — classic data structures and algorithms with progression tracking and Big-O reviews.
2. **Platform Engineering** (`platform_challenges/`) — Staff-level distributed systems and resilience patterns built from ABC interfaces.
3. **Bug Bounty & Agentic Code Review** (`bug_bounty/`) — realistic buggy Python modules with `unittest` suites for modern debugging, PR review, and AI-generated code audit interviews.

## Coaching Skills

All skills live under `.agents/skills/`:

| Skill | Triggers / Slash Command | Directory & Output | Difficulty Model | Purpose |
|---|---|---|---|---|
| [`whiteboard-algo-coach`](.agents/skills/whiteboard-algo-coach/SKILL.md) | `"give me a problem"`, `"interview practice"`, `"whiteboard coach"`, `"algo exercise"`, `/whiteboard-algo-coach` | `algo/<topic>/<difficulty>/<name>.py` (single file: cheat sheet + `Solution` skeleton + `unittest`) | `easy`, `medium`, `hard`, `very_hard` (Dual-Gate progression) | Generates and evaluates "Big 8" algorithm problems; inserts Big-O comments on completion. |
| [`platform-challenge-coach`](.agents/skills/platform-challenge-coach/SKILL.md) | `"platform challenge"`, `"distributed systems practice"`, `"staff engineer prep"`, `"resilience pattern"`, `/platform-challenge` | `platform_challenges/<topic>/<challenge>/` (4 files: ABC, impl skeleton, `test_*.py`, `guidelines.md`) | Topic-based (complexity tiers ⭐⭐–⭐⭐⭐⭐⭐) | Generates Staff-level resilience, distributed systems, API, concurrency, data structure, and observability skeletons. |
| [`bug-bounty-coach`](.agents/skills/bug-bounty-coach/SKILL.md) | `"bug bounty"`, `"debug challenge"`, `"code review challenge"`, `"find the bug"`, `"agentic code review"`, `/bug-bounty-coach` | `bug_bounty/<difficulty>/<challenge>/` (`__init__.py`, buggy `<challenge>.py`, `test_<challenge>.py`) | `easy`, `medium`, `hard` (3 tiers) | Generates realistic buggy Python classes framed as bug tickets, PR reviews, AI-generated code audits, or incident alerts; reviews diagnoses and fixes without spoiling the hunt. |

## Repository Structure

```text
CodingChallenges-Python/
├── .agents/
│   └── skills/
│       ├── whiteboard-algo-coach/SKILL.md
│       ├── platform-challenge-coach/SKILL.md
│       └── bug-bounty-coach/SKILL.md
├── __doc__/                        # Python & interview study guides
├── algo/                           # Algorithm exercises (64 files across 9 topics)
│   ├── arrays/                     # easy (18), medium (5)
│   ├── graphs/                     # easy (6), medium (3)
│   ├── hashing/                    # easy (3)
│   ├── heaps/                      # easy (2)
│   ├── lists/                      # easy (5), medium (5), hard (1)
│   ├── recursion/                  # easy (1)
│   ├── sorting/                    # easy (1)
│   ├── strings/                    # easy (4), medium (1)
│   └── trees/                      # easy (5), medium (4)
├── platform_challenges/            # Platform engineering challenges
│   └── resilience/
│       └── circuitbreaker/         # Sync + async/ variants + guidelines.md
└── bug_bounty/                     # Created on demand by bug-bounty-coach
    ├── easy/
    ├── medium/
    └── hard/
```

## Quick Start

### Prerequisites

- Python 3.9+ (3.10+ recommended; stdlib only — no third-party dependencies required for challenges)
- Optional: `pytest` for richer test output

### Running Tests

**Algorithms (`algo/`):**
```bash
python3 -m unittest algo/arrays/easy/two_sum.py
python3 algo/arrays/easy/two_sum.py
```

**Platform Engineering (`platform_challenges/`):**
```bash
python3 -m unittest platform_challenges/resilience/circuitbreaker/test_circuit_breaker.py
pytest platform_challenges/resilience/circuitbreaker/test_circuit_breaker.py
```

**Bug Bounty (`bug_bounty/`):**
```bash
# Run a single challenge
python3 -m unittest bug_bounty.<difficulty>.<challenge>.test_<challenge>

# Run a whole difficulty tier or all bug bounty challenges
python3 -m unittest discover -s bug_bounty/easy
python3 -m unittest discover -s bug_bounty
```

## Example Prompts

- **Algorithms:** `"Give me a medium graphs problem"` → generates the skeleton and tests in `algo/graphs/medium/`. Then `"review my solution"` for Socratic feedback, or `"done"` to add inline Big-O comments.
- **Platform Engineering:** `"Create a platform challenge for an Idempotency Engine"` → creates the 4-file challenge under `platform_challenges/distributed/idempotencyengine/`.
- **Bug Bounty:** `"Give me a hard bug bounty challenge framed as an AI-generated PR review"` → creates a buggy class and `unittest` suite under `bug_bounty/hard/<challenge>/` where baseline tests pass and bug-reproduction tests fail until you fix it. Use `"hint"`, `"review my fix"`, or `"done"` to progress.

## Bug Bounty Difficulty Guide

| Level | Directory | Target Time | Focus |
|---|---|---|---|
| **Easy** | `bug_bounty/easy/` | 10–15 min | Single localized defect (off-by-one, mutable default, shallow copy, missing guard) |
| **Medium** | `bug_bounty/medium/` | 20–30 min | Subtle logic/state/contract bugs (float precision, TTL boundary, naive datetimes, swallowed exceptions, regex anchoring) |
| **Hard** | `bug_bounty/hard/` | 35–45 min | Production concurrency, resilience, or security issues (TOCTOU race, deadlock, non-idempotent retry, resource leak, timing attack) |

## Study Guides & Notes

- [`__doc__/PYTHON_ARRAY_LIST_CHALLENGE.md`](__doc__/PYTHON_ARRAY_LIST_CHALLENGE.md) — Python array/list internals and pitfalls
- [`__doc__/PYTHON_SLICING.md`](__doc__/PYTHON_SLICING.md) — Slicing patterns and copy semantics
- [`__doc__/DYNAMIC_PROGRAMMING.md`](__doc__/DYNAMIC_PROGRAMMING.md) — Dynamic programming mental model
- [`__doc__/PYTHON_ASYNC_AND_PARALLEL_JOBS.md`](__doc__/PYTHON_ASYNC_AND_PARALLEL_JOBS.md) — Asyncio, threading, and parallel job patterns
- [`algo/lists/DEALING_WITH_LINKED_LIST.md`](algo/lists/DEALING_WITH_LINKED_LIST.md) — Linked list whiteboard patterns
- [`algo/arrays/medium/product_except_self.md`](algo/arrays/medium/product_except_self.md) — Whiteboard walkthrough for *Product of Array Except Self*
- [`platform_challenges/resilience/circuitbreaker/guidelines.md`](platform_challenges/resilience/circuitbreaker/guidelines.md) — Live-coding interview guidelines for Circuit Breaker

## Third-Party Library Policy

All challenges use the **Python standard library only**. No third-party packages are needed to implement or test exercises.
