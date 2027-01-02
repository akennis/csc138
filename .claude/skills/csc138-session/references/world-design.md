# Designing Karel worlds and problems

## World text (the library's `.w` format)

```
Dimension: (6, 4)          # (avenues = columns, streets = rows)
Karel: (1, 1); east        # (avenue, street); direction: east/west/north/south
BeeperBag: INFINITY        # or a number. DEFAULT IS 0: Karel can't put_beeper() without it
Beeper: (3, 2); 2          # (avenue, street); count. The semicolon is REQUIRED
Wall: (2, 1); east         # a wall on the east side of corner (2, 1)
Color: (4, 4); Red         # Red Black Cyan "Dark Gray" Gray Green "Light Gray"
                           # Magenta Orange Pink White Blue Yellow
```

- Corners are `(avenue, street)`, 1-indexed from the **south-west**: `(1, 1)` is
  bottom-left, and higher street numbers are higher up the screen.
- `Wall: (a, s); north` is the wall between `(a, s)` and `(a, s+1)`;
  `east` is between `(a, s)` and `(a+1, s)`. The outer boundary needs no walls.
- The library README's `Beeper: (3, 3) 2` (no semicolon) crashes the parser. Always
  write `Beeper: (3, 3); 2`.
- In spec files write worlds as one string with `\n` between lines (see
  spec-format.md), or as a triple-quoted string with no indentation.
- Refer to corners in prose exactly as `(avenue, street)`, e.g. "corner `(3, 1)`",
  and always state where Karel starts and which way it faces.
- To see a world or try a program, build the spec: every example and goal is animated.

## Sizes and animation length

- Readings and labs: 1×1 up to 8×8. Never above 12×12: it is hard to read.
  Whiteboard worlds: at most about 6×5, so they can be drawn in a minute.
- Every action is an animation frame, and Karel stops after 1000 actions. Keep
  reference solutions under about 300 actions so the animations stay short.

## Difficulty ladder (labs)

A 50-minute lab session: allow ~5 min for setup/questions.

| Problem | Points | Target time | Shape |
|---|---|---|---|
| Simple | 5 | 5–10 min | Today's one new idea in its smallest form, close to a reading example. |
| Moderate | 10 | 10–15 min | The new idea combined with one earlier idea, or used twice. |
| Complex | 15 | 15–25 min | Needs decomposition into 2+ helpers. Often adapted from the JS course's "complex" / "complex2" problem, scaled to fit the time. |

The JS course's assignment for the same lesson (`gen-lesson-assignments.js`
`LESSONS[n]`) is the first source for lab problems. Port and adapt them, but **lab
worlds must differ from the reading's try-its and the lecture's whiteboard
worlds** (students should not be retyping something they've already seen solved).

## Generality

- Sessions 1–4: one fixed world per problem is fine; the point is sequencing,
  helpers, `if`, and counted loops.
- From session 5 (`while`) onward, problems that use sensing should have **2–3
  worlds** that differ in size or layout, so hard-coded move counts fail.
- Exams: two or three worlds of the same family. The prompt must say "your program
  must work for any world like this", and describe the family precisely (what
  varies, what never varies). The instructor may grade on other worlds of the family.

## Checks and prompts

- The prompt must state everything that is checked and nothing that isn't. If
  `check` includes `"position"`, the prompt names the final corner (or says "at
  the east wall"); with `"direction"`, it names the final facing.
- Say what Karel's bag holds when it matters ("Karel starts with an empty bag",
  "Karel has plenty of beepers").
- Prefer worlds where a common wrong answer visibly fails (an off-by-one walks
  into a wall; a missing check picks from an empty corner).
- To require a construct, name it in the prompt and choose worlds where the
  alternative fails (several sizes defeat counted moves).
