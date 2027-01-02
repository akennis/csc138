---
name: csc138-session
description: Build one class session of CSC 138 (Intro to Scripting with Python, SUNY Orange, Spring 2027, Karel portion) — the reading notebook, the 3-problem lab notebook, the teacher-only lecture notebook, and for sessions 9/17 a practice exam or 10/18 an exam — ported from the JavaScript Karel course into idiomatic Python and checked by running every notebook. Use when asked to build, rebuild, or fix material for a CSC 138 session ("/csc138-session 4", "make session 7", "redo the session 3 lab").
argument-hint: <session number 1-18> [reading|lab|lecture|practice|exam]
---

# Build a CSC 138 session

Argument: a session number (1–18), optionally followed by one part to (re)build.
With no part, build everything that session needs.

## Fixed facts

- **Course:** 9 weeks × 2 sessions. Each session = 50-min whiteboard lecture + 50-min lab.
  Students read the session's reading notebook *before* class. The notebooks run in
  Google Colab. Each notebook's setup cell pip-installs, fresh from GitHub, both the Karel
  library (`akennis/stanfordkarel-notebooks`) and the course helpers (`akennis/csc138-helpers`),
  then calls `load_notebook(...)` with that notebook's worlds and **sealed** reference solutions
  (`stanfordkarel.sealed_program`; the key lives in the Karel library). Goal cells call
  `show_goal("p1")`, which animates the sealed solution; `run()` checks students against it.
  Karel stops any program after 1000 steps (the library's cap), so most endless loops end
  in a crash message.
- The builder runs the example and goal cells locally and saves the notebooks **with those
  animations as outputs**. The instructor pushes `csc138` to GitHub and gives students Colab links:
  `https://colab.research.google.com/github/akennis/csc138/blob/main/sNN/<notebook>.ipynb`.
- The instructor grades lab and exam uploads by hand. There is no autograder.
- **Folders** (siblings under `/mnt/c/Users/albert.kennis/projects/`):
  - `csc138/sNN/` (**public** GitHub repo `akennis/csc138`): student notebooks
    (`csc138-sNN-reading.ipynb`, `-lab`, `-practice-exam`, `-exam`), saved with outputs.
    Never commit an exam notebook before the exam starts: the repo is public.
  - `csc138-teach/sNN/` (**private** repo `akennis/csc138-teach`): specs (`reading.py`,
    `lab.py`, `lecture.py`, `practice_exam.py`, `exam.py`; each spec is also the answer key),
    the lecture notebook `csc138-sNN-lecture.ipynb`, and `exam-day.md` for exams.
    The instructor shares the lecture notebook only with other teachers.
    Solutions never go in `csc138/`.
  - `csc138-helpers/` (**public** repo `akennis/csc138-helpers`): **all supporting code.**
    `csc138_helpers/notebook.py` is what notebooks call (`load_notebook`, `run`, `show_goal`);
    `csc138_helpers/build.py` is the builder. Changes to either, or to `stanfordkarel-notebooks`,
    reach Colab only after the instructor pushes that repo. The venv has both installed
    editable from the local folders.
  - Content sources: `stanfordkarel-js-notebooks/lessons/NN-*.html` and
    `stanfordkarel-js-notebooks/tools/gen-lesson-assignments.js` (JS Karel course: reuse heavily).
- **Command:** `~/.venvs/csc138/bin/csc138-build <absolute path to spec>`. It writes the
  notebook and prints its Colab link, or prints `ERROR:` lines and writes nothing.
  If the venv is missing: `python3 -m venv ~/.venvs/csc138 && ~/.venvs/csc138/bin/pip install -e
  "/mnt/c/Users/albert.kennis/projects/csc138-helpers[build]" && ~/.venvs/csc138/bin/pip install
  --no-deps -e /mnt/c/Users/albert.kennis/projects/stanfordkarel-notebooks`
  (reinstalling the helpers replaces the editable Karel library: repeat the last step).
- Supporting code changes go in `csc138-helpers`, never into this skill folder or into notebooks.

## Procedure

1. **Load context.** Read these, in full:
   - `references/feedback-log.md` (instructor corrections: they override everything else)
   - `references/course-map.md`: this session's entry, and the constructs table (what is
     taught through this session)
   - `references/python-idioms.md`, `references/spec-format.md`, `references/world-design.md`,
     and `references/lecture-guide.md` when writing the lecture
   - the JS lesson(s) named in course-map.md (read the `cells` array) and that lesson's
     `LESSONS[n]` entry in `gen-lesson-assignments.js`
   - the previous session's specs in `csc138-teach/` (continuity: what students
     just did; don't repeat its worlds)
   - if any target spec already exists, it's a rebuild: read it first and keep what the
     instructor changed by hand unless asked otherwise.

2. **Reading** (teaching sessions): write `csc138-teach/sNN/reading.py`.
   - Port the JS lesson section by section, in its order: its explanations, its demos as
     `example()`s, its challenges as `tryit()`s, all rewritten in idiomatic Python
     (python-idioms.md). Keep the JS lesson's warm, plain voice. Expand where Python differs
     (indentation, `range`, `elif`, no block scope…); cut JS-only material.
   - Also teach everything in the session's course-map.md entry, even where the JS lesson
     doesn't. Put each added idea right after the JS section it builds on, or in new
     sections before the summary.
   - Size: about 25–40 minutes of student reading. Typically 4–9 examples and 3–6 try-its.
     Each new idea: explanation → example → try-it. End with a
     `> **You learned:** …` summary.
   - Session 1 also teaches Colab itself (course-map.md).
   - Build it. Fix every error and rebuild until clean.

3. **Lab** (teaching sessions): write `csc138-teach/sNN/lab.py`. Three problems
   (Simple 5 / Moderate 10 / Complex 15) sized for 50 minutes (world-design.md ladder), adapted
   from the JS assignment for the lesson. They must differ from the reading's try-its (the same
   idea on a different world is fine when the JS assignment repeats the lesson's challenge).
   From session 2 on, the prompt names the day's construct ("write a helper `turn_around` and
   use it"). Before `while` (session 5), no world can stop a student from writing the moves out
   instead, so put the deduction for that in the grading comments: about a third of the
   problem's points for skipping the day's construct, a point or two for style (missing
   docstrings, unclear names). From session 5 on, also use
   several worlds so that counted moves fail. Use `check` only for what the prompt pins down.
   Put grading notes in `#` comments. Build until clean.

4. **Lecture** (teaching sessions): write `csc138-teach/sNN/lecture.py` from the template in
   lecture-guide.md: 3–4 whiteboard worlds, each described in words with its solution as an
   `example()`. Worlds differ from the reading and the lab. Timings sum to 50. Build until clean.

5. **Practice exam** (sessions 9 and 17): `practice_exam.py`, exam format (below), different
   worlds from the real exam. **Exam** (sessions 10 and 18, nothing else that session):
   `exam.py` + `exam-day.md`. Exams: 4 problems, 15/20/30/35, no goal animation, no ✅, so the
   prompt alone must define the goal exactly. Each problem gets a partial-credit rubric as `#`
   comments. Coverage per course-map.md. The practice exam is built at session 9/17,
   *before* the exam, so write the exam afterwards and make it parallel in difficulty, not identical.

6. **Self-review before reporting.** Re-read each spec as a student would, and read each
   built notebook's cells and saved output text. This prints them, skipping the header and
   the setup cell (the animations show as `[image]`; the error text a student sees is in the
   output):
   ```bash
   ~/.venvs/csc138/bin/python -c 'import json, sys; print("\n".join("--- [" + c["cell_type"] + "]\n" + "".join(c["source"]) + "".join("\n" + ("".join(o.get("text", "")) or "[image]") for o in c.get("outputs", [])) for c in json.load(open(sys.argv[1]))["cells"][2:]))' NOTEBOOK.ipynb
   ```
   Check:
   - Does every prompt state the start, the goal, and everything `check` covers, and nothing more?
   - Is every construct in every solution and example already taught by this session (the
     constructs table in course-map.md; exams: by the last session they cover)? Nothing checks
     this but you. Look at each line.
   - Does any starter already solve its problem? Are the points and problem counts right?
   - Is each problem solvable in its time budget by a student who did the reading?
   - Python idioms and PEP 8 in every line students see (python-idioms.md)?
   - Lab, reading and lecture worlds all distinct? The builder warns when a spec shares a
     world exactly with another spec of this session or the previous one; also avoid near copies (same size and layout, Karel moved
     one corner). Reusing an *idea* from the previous session on a new world is fine.
   - Does every error message quoted in prose match the saved output text exactly?
   - Lecture timings sum to 50?
   Fix and rebuild anything that fails.

7. **Report** to the instructor, briefly:
   - files written (student notebooks; the lecture notebook; specs), with sizes
   - the Colab link for each notebook (the builder prints them), and the reminder to
     commit and push `csc138` before sharing student links and `csc138-teach` before opening
     the lecture link (plus `csc138-helpers` / `stanfordkarel-notebooks` if their code changed)
   - one line per lab/exam problem (what it practices)
   - anything new to check by eye in Colab
   - the reminder that session N+1's reading must be built and shared before session N+1.

## When the instructor asks for changes

Fix the spec, rebuild, and add the *general* lesson as one line in
`references/feedback-log.md`, ending with the session it came from in parentheses. If the fix belongs in the builder or a reference file, change that instead
and mention it.

## Don'ts

- Don't hand-edit generated notebooks: edit the spec and rebuild.
- Don't put solutions, grading notes or lecture notebooks in `csc138/`.
- Don't write the `run(main, …)` line, the setup cell, or the standard instructions in specs:
  the builder adds them.
- Don't teach recursion, classes, comprehensions, `break`/`continue`, `lambda` or imports
  in the Karel portion.
