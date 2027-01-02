# Spec files (the source of truth for every notebook)

Each notebook is generated from a Python spec in `csc138-teach/sNN/`:
`reading.py`, `lab.py`, `practice_exam.py`, `exam.py` or `lecture.py`. Specs hold
the plaintext solutions, so they stay in the private teach folder. The spec is also
the answer key: there are no separate key files.

```bash
~/.venvs/csc138/bin/csc138-build /mnt/c/Users/albert.kennis/projects/csc138-teach/s03/lab.py
```

The builder assembles the notebook, runs its example and goal cells in a local
kernel, and saves their animations as outputs. That run is the only check. The build
fails, writing nothing, if any of these happens:
- a cell draws nothing;
- a goal crashes (a broken solution);
- an example crashes without `expect_error=True`, or has it and doesn't crash;
- a cell runs past 60 seconds (an endless loop that never calls a Karel action;
  Karel itself stops any program after 1000 steps, which counts as a crash).

It also prints `warning:` lines (and still builds) when this spec shares a world with
another spec of the same session or of the previous session. Fix those: worlds should differ.
A Python error in the spec itself (a syntax error, a missing comma) is reported as an
`ERROR:` line with the spec's line number.

Nothing checks which constructs the code uses, whether a starter already solves a
problem, or the points. Those are self-review items (SKILL.md).

Outputs:
- readings, labs, practice exams, exams → `csc138/sNN/csc138-sNN-<kind>.ipynb` (public repo);
- lectures → `csc138-teach/sNN/csc138-sNN-lecture.ipynb` (private repo).

Every image in a notebook is the saved output of its own code: an example's
`run(main, "ex1")`, or a goal cell's `show_goal("t1")` (which animates the
reference solution, embedded *sealed* so students can't read it). Readings and labs
show goals. Exams are built with goals to check the solutions, then saved without
them: no solutions, no goals, no ✅. Student code cells are saved empty. Never put
images in `md()` text.

## Top-level names

```python
KIND = "lab"            # "reading" | "lab" | "practice_exam" | "exam" | "lecture"
SESSION = 3             # 1..18; must match the sNN folder
TITLE = "Making Decisions with if"      # the session's topic from course-map.md (exams: "Exam 1")
INTRO = """Optional markdown shown under the header, before the standard instructions."""
CELLS = [ ... ]         # in page order
```

The builder adds the header (`Week ⌈N/2⌉, Session N`), the standard student
instructions (save a copy, run setup, submit; exam rules for exams), the hidden setup
cell, and (for labs) the closing submit cell. Don't write those yourself, and don't
repeat them in `INTRO`. What the standard text says changes with the session:
- from session 2: "Write any helper functions in the same cell, above `main()`", and each
  problem's code cell starts with a comment saying helper functions go above main;
- from session 5: what to do when a cell never finishes (an endless loop). Lectures get
the header, a "Teacher notes" line, `INTRO` and the setup cell, nothing else.

## Cell constructors (already in scope; no imports)

All text is **markdown** (Colab renders it). Code strings may be indented in
the spec; they are dedented. Code must define `main()`. Never include the
`run(main, …)` line: the builder appends it.

### `md(text)`
Prose: headings (`##` for sections), explanations, callouts. In readings, a
callout is a blockquote that starts with a bold label: `> **Watch out:** …`,
`> **Tip:** …`, `> **You learned:** …`. Code that must not run (buggy code, code
that doesn't parse) goes in a fenced code block inside `md()`, with the error it produces.

Quoting: a code block that holds a docstring (`"""…"""`) can't sit inside
`md("""…""")`. Write that `md()` (or that `solution=`/`starter=` string) with `'''…'''`
instead, as the example at the end of this file does.

### `example(key, world, code, expect_error=False)` (readings and lectures)
A runnable example: the notebook shows the code and its saved animation, so the prose
around it should say what to look for. Keys `ex1`, `ex2`, …, unique within the
notebook. Use `expect_error=True` for an example that deliberately crashes (walking
into a wall, say); quote the message it produces in the following `md()`, copied from
the built notebook's output (SKILL.md step 6 prints it). A wrong program that runs
without crashing (a call missing its `()`, so Karel doesn't turn) is a plain
`example()`: the prose says what to watch for and how to fix it.

### `tryit(key, prompt, worlds, solution, starter=None, check=None)` (readings)
An in-reading challenge: the prompt, a goal cell (animation per world), and a starter
cell. `run()` tells the student ✅ or what's wrong. Keys `t1`, `t2`, ….

### `problem(key, title, points, prompt, worlds, solution, starter=None, check=None)`
A lab or exam problem. Keys `p1`, `p2`, … in order.

- **Labs:** exactly 3 problems, points 5 / 10 / 15, titles `"Simple"`,
  `"Moderate"`, `"Complex"` (or a short descriptive title such as
  `"Simple · Walk the Hall"`). Goal animations and ✅ checks are shown.
- **Exams and practice exams:** exactly 4 problems, points 15 / 20 / 30 / 35. No
  goal animation and no ✅ check. The prompt alone must define the goal exactly,
  so write it with extra care.

### Shared parameters

- `worlds`: a world string or a list. With several worlds, the student's one
  program must solve all of them; use this from session 5 on to force general
  solutions (different sizes, beeper counts, wall positions).
- `check`: what must match the solution's final world: any of `"beepers"`,
  `"position"`, `"direction"`, `"colors"`. Default: all four. **Check only what
  the prompt demands.** If the prompt doesn't say where Karel ends up, leave out
  `"position"`/`"direction"`. If the prompt does pin it, say so explicitly. The
  notebook prints the list under the prompt ("Checked: …"; on exams "Graded on: …").
  Colors are always checked, whatever `check` says: a solution that never paints
  leaves no colors, so this only catches a student program that paints. The line names
  colors only when the solution calls `paint_corner`.
- `starter`: the code students start from. `starter=""` gives an empty cell
  (for "type the whole program" exercises). Default:
  `def main():\n    pass  # replace this line with your code`. Give named empty
  helpers only when the prompt hands students the decomposition ("fill in `turn_right`").
  When the prompt asks students to write a helper themselves, keep the default starter.
  An empty helper
  keeps its one-line docstring and has the body `pass  # replace this line with your code`.
  Make sure the starter doesn't already solve the problem.

To make students use the day's construct, say so in the prompt ("use a `while`
loop") and pick worlds that defeat the alternative (several sizes defeat counted
moves). Grading notes, common wrong approaches and partial-credit rubrics go in
`#` comments in the spec, next to the problem.

## Example: a lab problem

```python
problem("p2", "Moderate", 10,
    prompt="""
        Karel stands at the west end of a hallway facing east. Some corners have a
        single beeper. Walk to the east wall and **pick up every beeper** on the way.
        The hallway length changes between worlds, so use a `while` loop.
    """,
    worlds=[
        "Dimension: (6, 1)\nKarel: (1, 1); east\nBeeper: (2, 1); 1\nBeeper: (5, 1); 1",
        "Dimension: (9, 1)\nKarel: (1, 1); east\nBeeper: (3, 1); 1\nBeeper: (4, 1); 1\nBeeper: (9, 1); 1",
    ],
    solution='''
        def collect():
            """Pick up a beeper if one is here."""
            if beepers_present():
                pick_beeper()


        def main():
            collect()
            while front_is_clear():
                move()
                collect()
    ''',
    check=["beepers", "position"],
    # Grading: a for loop with a fixed count solves one world only.
),
```
