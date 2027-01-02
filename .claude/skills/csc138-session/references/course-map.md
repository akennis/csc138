# CSC 138 Spring 2027: Karel portion (weeks 1–9, sessions 1–18)

Each session is a 50-minute lecture followed by a 50-minute lab. Students read
the session's reading notebook **before** the session. Session N is in week ⌈N/2⌉.
Labs: 3 problems, 5/10/15 points. Exams and practice exams: 4 problems,
15/20/30/35 points, 100 minutes (the exam rules text is in the builder).

JS sources (relative to the `projects` folder):
- Lessons: `stanfordkarel-js-notebooks/lessons/NN-*.html`: the `cells` array
  (`md`, demo `{world, code}`, challenge `{world, prompt, solution, check}`).
- Assignments: `stanfordkarel-js-notebooks/tools/gen-lesson-assignments.js`,
  `LESSONS[n]` (simple/moderate/complex[/complex2] with plaintext solutions).

Outputs per teaching session: reading + lab notebooks (student), lecture notebook +
specs (teacher). Sessions 9 and 17 add a practice exam. Sessions 10 and
18 are exams (exam notebook + spec + exam-day.md, nothing else).

## Constructs taught, by session

Code in a session's notebooks may use only what is taught up to and including that
session (exams: up to the last session they cover). Nothing checks this
automatically: check every solution and example line by line.

| Session | New constructs |
|---|---|
| 1 | `def main():` with Karel commands only |
| 2 | `def` helpers (no parameters), docstrings |
| 3 | `if`, `not` |
| 4 | `for _ in range(n)`, nested loops |
| 5 | `while` |
| 6 | `else`, `elif`, `and` / `or` |
| 7 | parameters |
| 8 | variables: `=`, `+=` / `-=`, comparisons, `+ -`, `print()` |
| 9 | `return` |
| 10 | Exam 1 (covers 1–9) |
| 11 | all arithmetic: `* / // % **` |
| 12 | strings: f-strings, indexing, slicing, methods, `len()`, `in`, `int()` / `str()` |
| 13 | lists |
| 14 | tuples, dicts |
| 15 | `global` |
| 16 | `try` / `except`, `raise` |
| 17 | nothing new |
| 18 | Exam 2 (covers 11–17, cumulative skills) |

---

## Week 1

### Session 1 · Commands & Sequencing (JS 01, assignment 1)
- New: `def main():`, indentation, calling Karel's four commands, order matters.
- Reading also covers **Colab basics** first: what a notebook is, text vs code
  cells, ▶ / Shift+Enter, *File → Save a copy in Drive*, the setup cell, the
  `run(main, "…")` line, what an error message looks like (deliberate crash
  example: walking into a wall, `expect_error=True`), and how a lab is submitted.
- Python twists vs JS 01: no `k.`, no braces/semicolons; explain the colon and the
  4-space indent (Colab indents for you after `:`); `IndentationError` and
  `NameError` from a typo (`Move()`) are the classic first bugs. Show one.
- Lab: straight-line programs only. Worlds small (≤ 5×5).
- Put the notebook basics (what a notebook is, text vs code cells, ▶ / Shift+Enter)
  in the reading's `INTRO`, which appears *before* the builder's standard "run the setup
  cell" instructions; put setup-cell details in the first `md()`.
- Lecture: students haven't read yet. Course/Colab orientation (~15 min), then
  teach the reading's core live.
- AI policy (from the syllabus; say it in session 1's lecture, mention it in the
  reading's lab section): AI is a powerful tool and jobs will go to people who can
  program themselves *and* use AI responsibly. Do lab work with AI assistance off,
  at least for the first attempt. Afterwards AI may be used to check or improve
  your own program, or to get a foothold when truly stuck, but always treat its output
  as suspect and understand every line of it. No AI during exams; over-reliance
  before the exams shows up as poor exam results.

### Session 2 · Functions (JS 02, assignment 2)
- New: `def` helpers without parameters, docstrings, functions calling functions,
  top-down decomposition (`turn_right`, `turn_around`).
- Python twists: helper defined above `main`, two blank lines between functions,
  one-line docstring, call needs `()`. Defining a function doesn't run it.
- Lab Complex: JS complex2 ("three floors") style decomposition, but scale to fit
  ~20 min.

## Week 2

### Session 3 · Making Decisions with `if` (JS 03, assignment 3)
- New: conditions are True/False, `if`, Karel's questions (walls, beepers, bag,
  facing, `corner_color_is`), `not`, and Karel's built-in opposites
  (`front_is_blocked`, `no_beepers_present`…).
- No loops yet: repetition is still written out or wrapped in helpers.
- `paint_corner(RED)` / `corner_color_is(RED)` with color constants.

### Session 4 · The `for` Loop (JS 04, assignment 4)
- New: `for _ in range(n):`, the loop body is the indented block, counter names
  (`_` vs `i`), loops calling helpers, loops inside loops, loops one after another.
- Python twists: `range(n)` counts 0..n-1; `range(1, n + 1)`; no C-style for.
- Use `max_calls:` rules so students actually use the loop.

## Week 3

### Session 5 · The `while` Loop (JS 05, assignment 5)
- New: `while condition:`, walking until blocked, emptying a pile, the
  fencepost problem (do the last corner too), endless loops (what the notebook
  says when you write one).
- Labs from here on: multiple worlds per problem so move counts can't be hard-coded.

### Session 6 · `if` / `elif` / `else` (JS 06, assignment 6)
- New: `else`, `elif` chains (first true branch wins), `and` / `or` / `not`
  combined conditions, toggling, wall-following, snaking a room.
- Python twist: `elif` (not `else if`), `and`/`or` (not `&&`/`||`).

## Week 4

### Session 7 · Parameters (JS 07, assignment 7)
- New: functions with parameters (`def move_n(n):`, `def paint_row(color, length):`),
  parameter vs argument, numbers and color constants as arguments, `range(n)` with a parameter.
- Python twist: default parameter values are optional enrichment (one example at most).

### Session 8 · Variables (JS 08, assignment 8)
- New: assignment, reading and updating (`count += 1`), counting beepers in a
  pile, comparisons (`==`, `<`, `>=`), booleans in variables, `print()` to see a
  value (output appears under the cell), local variables live inside their function.
- Python twists: no `let`/`const`; no `++`; `print(count)`; `+`/`-` only
  (`*`, `//`, `%` wait for session 11). Strings in variables only as color
  constants/literals (`color = RED`); string operations wait for session 12.

## Week 5

### Session 9 · Return Values (JS 09, assignment 9) · **+ Practice Exam 1**
- New: `return`, functions that answer questions (`def facing_wall():
  return front_is_blocked()`), returning counts (`count_beepers()` that puts them
  back), using the result directly in `if`/`while` or saving it in a variable.
- Practice exam: 4 problems, 15/20/30/35, covering sessions 1–9 with emphasis on
  loops + conditionals + decomposition, same format as Exam 1.

### Session 10 · **Exam 1** (covers sessions 1–9)
- Whole session (100 minutes). 4 problems, 15/20/30/35, no goal/✅.
- Ramp: P1 sequencing/helpers/for; P2 while + if; P3 parameters/variables;
  P4 decomposition with return values and multiple hidden worlds.
- Write `exam-day.md` (logistics checklist: share link, have students turn off
  Colab AI, start time, upload instructions, what to do if the notebook won't run).

## Week 6

### Session 11 · Numbers & Operators (JS 11, assignment 11)
- New: `*`, `/` (always a float!), `//`, `%`, `**`, operator precedence,
  computed counts, every-other with `%`, comparisons to decide.
- Python twists: `a // b` replaces `Math.floor(a / b)`; `range()` needs ints.

### Session 12 · Strings (JS 12, assignment 12)
- New: strings as data (color names), `len()`, `+` joining, f-strings, indexing,
  slicing (incl. `[::-1]`), looping over characters (`for ch in word:`), `.upper()`
  / `.lower()` / `.find()` / `.count()`, `in`, `int()` / `str()`, a string as a
  tiny program for Karel ("MMLM").
- Python twists: f-strings replace template literals; strings are immutable.

## Week 7

### Session 13 · Lists (JS 13, assignment 13)
- New: list literals, indexing, `len`, `for x in items`, `enumerate`, `.append()`,
  `.pop()`, `[0] * n`, lists of lists as a grid (built row by row, never `[[0]*n]*m`).
- Karel uses: remembering pile sizes, bar charts from lists, gravity, rotating a grid.

### Session 14 · Tuples & Dictionaries (JS 14 objects + JS 15 maps)
- New: tuples for fixed records (`(avenue, street)`), tuple unpacking, returning
  several values (`return avenue, street`), dicts for named fields and lookups
  (`{RED: 1, ORANGE: 2}` instead of an `if` chain), `.get(key, 0)` counting,
  looping `for key, value in d.items()`, a list of dicts as records.

## Week 8

### Session 15 · Scope (JS 16)
- New: local vs global, function parameters are local, Python has **no block
  scope** (variable from inside an `if`/`for` survives), the `global` statement
  (show it, explain why passing parameters and returning values is better),
  accumulators across passes.
- JS 16 is mostly about block scope. Rewrite it around Python's rules, don't translate it.

### Session 16 · Handling Errors (JS 18)
- New: `try` / `except KarelException as e`, attempt-then-recover, `raise
  ValueError("…")` for your own errors, `finally` (optional), reading a
  traceback, why not to wrap everything in `try`.
- `KarelException` is available after the setup cell.

## Week 9

### Session 17 · Putting It All Together (JS 10 + nested loops from JS 04) · **+ Practice Exam 2**
- No new constructs. Multi-step problems combining loops, conditionals,
  functions with parameters/returns, lists/dicts. Emphasis on planning
  (decompose first, name helpers, then code).
- Practice exam: 4 problems, 15/20/30/35, sessions 11–17 with cumulative skills.

### Session 18 · **Exam 2** (covers sessions 11–17, cumulative skills)
- Whole session (100 minutes). Same format as Exam 1. `exam-day.md` as for Exam 1.
