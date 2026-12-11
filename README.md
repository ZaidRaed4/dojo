# Dojo

A terminal trainer for AI governance that remembers you and adapts to your weak spots.

Dojo puts you in realistic situations, such as an AI hiring tool that auto-rejects
applicants or staff pasting confidential files into a public chatbot, and asks what
you would do. You answer in your own words, an AI evaluator scores your reasoning,
and the next scenario is written to target what you struggled with. Your progress is
saved, so you can close it and pick up where you left off.

## How it works

```
saved profile ──► scenario author ──► you answer ──► evaluator ──► store
      ▲             (AI agent)                       (AI agent)      │
      └───────────── level, weak spots, next focus ◄─────────────────┘
```

- **Game master** (`src/agents/game_master.py`) runs the session. It is plain Python
  rather than a third model call, which keeps the loop predictable and testable.
- **Scenario author** (`src/agents/scenario_author.py`) writes a scenario for your
  level and weakest dimensions. If it fails, Dojo uses one of five built-in scenarios.
- **Evaluator** (`src/agents/evaluator.py`) scores your answers from 0 to 3 on
  compliance, risk awareness, practicality, and justification.
- **Store** (`src/store/`) saves each learner to their own JSON file.

### The state layer

Only raw facts, such as your answers and the four scores, are the source of truth.
Totals, level, strengths, weaknesses, and the next focus are all derived and can be
rebuilt from session history at any time. Model output is validated before it is
saved, and the AI never sets IDs, totals, or levels.

See [SCHEMA.md](src/store/SCHEMA.md) for the full design.

## Getting started

You need Python 3.10 or newer and [Claude Code](https://claude.com/claude-code),
signed in (run `claude`, then `/login`).

```
pip install -r requirements.txt
python src/main.py
```

Enter any learner ID to begin. Use the same ID next time to continue. Each scenario
makes two model calls, which count toward your Claude usage. Progress is saved in
`data/learners/`, which git ignores.

## Tests

The tests use fake model responses, so they need no login and cost nothing. They do
need the packages in `requirements.txt`.

```
python tests/test_derive.py
python tests/test_store.py
python tests/test_evaluator.py
python tests/test_scenario_author.py
python tests/test_game_master.py
```

The two scripts in `examples/` call the real model, one agent at a time.

## Limitations

- Progress is saved between scenarios, not partway through one.
- Scores come from an AI model and are for practice. They are not legal advice.

## Background

I built Dojo during an internship at Netveva, which provided the project brief, the
five seed scenarios, and the scoring rubric.
