# Lecture notebook (`csc138-teach/sNN/lecture.py`)

Teacher-only notes for a **50-minute whiteboard lecture**, built like a reading:
a spec of `md()` and `example()` cells that `csc138-build` turns into
`csc138-teach/sNN/csc138-sNN-lecture.ipynb`, saved with each example's animation.
The instructor publishes it privately, to themself and other teachers only (the private
`akennis/csc138-teach` repo, opened in Colab with GitHub access).

Students read the session's reading notebook *before* class. The lecture reinforces
the same material through Karel problems worked live on the whiteboard. It doesn't
repeat the reading line by line. Nothing is projected for students, so every world
must work with a marker and a board.

## Rules

- Skimmable in the minute before class: short bullets, no essays.
- `INTRO`: the reading (due before class), the lab today, and the goal (one
  observable sentence). Then `md()` cells in this order: Plan table, Key ideas, Board
  syntax, the worlds, Common mistakes, Lab preview, Exit question (template below).
- **3–4 whiteboard worlds**, ordered easy → harder. The first is warm-up
  (the previous session's idea or the reading's simplest example); the last previews the
  kind of thinking the lab's Complex problem needs, without being that problem.
- Each world: an `md()` with its heading, **Draw:** (in words, so it can be drawn)
  and **Goal:**, then **Ask the class:** and **Work it:**, then an `example()` with
  the world and the solution. The animation's first frame shows the starting world.
  Split the notes into several `md()` cells around examples when a step refers to one
  (a wrong attempt, then its fix).
  Put a world string used twice in a constant (`W1 = "..."`) at the top of the spec.
- A "wrong first attempt" that runs goes in its own `example()`: with
  `expect_error=True` when it crashes, so the notebook shows Karel's real error, or
  plain when it runs but does the wrong thing (say in the notes what the class should
  notice). Code that doesn't parse goes in a fenced block inside `md()`.
- Example keys `ex1`, `ex2`, … in order, unique.
- Lecture worlds must not be the same as reading examples/try-its or lab problems.
  Whiteboard worlds: at most about 6×5, so they can be drawn in a minute.
- Timings must add up to 50 minutes.
- Session 1 is special: students have *not* read anything yet. Cover the course
  setup (Colab, saving a copy, running the setup cell, how labs are submitted, the
  AI policy from the syllabus) and teach the reading's core content live.

## Template

````python
KIND = "lecture"
SESSION = N
TITLE = "<Topic>"

W1 = "Dimension: (5, 3)\nKarel: (1, 1); east\nBeeperBag: INFINITY"

INTRO = """
**Reading (due before class):** `csc138-sNN-reading.ipynb`: <one-line summary>

**Lab today:** `csc138-sNN-lab.ipynb`: <three problem names>

**Goal:** By the end, students can <one sentence, observable>.
"""

CELLS = [
    md("""
        ## Plan (50 min)

        | Time | Segment |
        |---|---|
        | 0–5 | Warm-up / recap of the previous session: <what> |
        | 5–12 | Key idea: <what> |
        | 12–40 | Whiteboard worlds 1–3 (or 4) |
        | 40–47 | Lab preview + common mistakes |
        | 47–50 | Exit question |

        ## Key ideas to say out loud

        - <3–6 bullets: the concepts, the vocabulary words, the Python syntax>

        ## Board: Python to write up

        ```python
        <the minimal syntax pattern(s) of the day>
        ```

        ## World 1 · <Name> (~N min)

        **Draw:** <dimensions>; Karel at (a, s) facing <dir>; <walls>; <beepers>; <colors>.

        **Goal:** <what Karel must do / end state>.

        **Ask the class:** <a prediction or decomposition question, with the expected answer>

        **Work it:**
        1. <2–5 steps: how to lead the class to the solution>
    """),
    example("ex1", W1, """
        def main():
            ...
    """),
    # World 2, 3 (, 4): the same shape.
    md("""
        ## Common mistakes to watch for

        - <mistake → how it shows up in the animation/error → fix>

        ## Lab preview

        - <one line per problem: what it practices; a hint for a stuck student>

        ## Exit question

        <one quick question to ask as students settle into lab, with the answer>
    """),
]
````
