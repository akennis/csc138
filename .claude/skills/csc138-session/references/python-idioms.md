# From the JS Karel course to idiomatic Python

The JS course (`stanfordkarel-js-notebooks`) is the content source. Reuse its
explanations, examples, worlds and problem ideas heavily, but every line of code
students see must be **natural, idiomatic Python**, not JS transliterated.

## Program shape

| JS course | This course |
|---|---|
| `function main(k) { k.move(); }` | `def main():` + indented `move()` |
| `k.turnLeft()`, `k.frontIsClear()` | `turn_left()`, `front_is_clear()`: plain functions, no robot object |
| `function turnRight(k) { … }`, called `turnRight(k)` | `def turn_right():`, called `turn_right()` |
| `k.paintCorner("Red")`, `k.cornerColorIs("Red")` | `paint_corner(RED)`, `corner_color_is(RED)`: use the color constants |
| braces + semicolons | a colon and 4-space indentation; no semicolons |
| `// comment` | `# comment` |
| "the robot `k` is handed to main" | gone: Karel's commands are just available. Don't mention `k`. |

Every program defines `main()` with **no parameters**. Helper functions sit at
the top level **above** `main`, never nested inside it. The notebook line
`run(main, "p1")` runs it (the builder adds that line; never write it in spec code).

Karel API (all snake_case): `move`, `turn_left`, `put_beeper`, `pick_beeper`,
`paint_corner(color)`; questions `front_is_clear`/`front_is_blocked`,
`left_is_clear`/`left_is_blocked`, `right_is_clear`/`right_is_blocked`,
`beepers_present`/`no_beepers_present`, `beepers_in_bag`/`no_beepers_in_bag`,
`facing_north`/`not_facing_north` (and east/south/west), `corner_color_is(color)`.
Colors: `RED BLACK CYAN DARK_GRAY GRAY GREEN LIGHT_GRAY MAGENTA ORANGE PINK WHITE BLUE YELLOW`.
There is no `turn_right` or `turn_around`: students write them (session 2).

## Constructs

| JS | Python | Notes |
|---|---|---|
| `for (let i = 0; i < 4; i++)` | `for _ in range(4):` | Use `_` when the counter is unused, a real name (`i`, `row`) when it is used. |
| `for (let i = 1; i <= n; i++)` | `for i in range(1, n + 1):` | |
| `while (k.frontIsClear())` | `while front_is_clear():` | No parentheses around conditions. |
| `if (!k.beepersPresent())` | `if no_beepers_present():` | Prefer Karel's built-in opposite question; use `not` when no opposite exists or for compound tests. |
| `else if` | `elif` | |
| `&&  \|\|  !` | `and  or  not` | |
| `true / false` | `True / False` | Never `== True`. |
| `let x = 0; const N = 5;` | `x = 0`, `N = 5` | No declarations. UPPER_CASE for constants. |
| `x++`, `x += 1` | `x += 1` | Python has no `++`. |
| `console.log(...)` | `print(...)` | Output appears under the cell. Introduced in session 8. |
| template literal `` `${a}` `` | f-string `f"{a}"` | Session 12. |
| `Math.floor(a / b)`, `a % b` | `a // b`, `a % b` | `/` always gives a float in Python: say so in session 11. |
| `Math.max/min/abs` | `max() min() abs()` | Built-ins. |
| `s.length`, `s[i]`, `s.slice(a, b)` | `len(s)`, `s[i]`, `s[a:b]` | |
| `toUpperCase()`, `indexOf()`, `includes()` | `.upper()`, `.find()`, `in` | Also `.lower()`, `.count()`, `s[::-1]`. |
| `parseInt(s)`, `String(n)` | `int(s)`, `str(n)` | |
| arrays, `push`, `pop` | lists, `.append()`, `.pop()` | Session 13. Loop with `for x in items:`; use `enumerate()` when you also need the index, `range(len(items))` rarely. Nested lists for grids. |
| `new Array(5).fill(0)` | `[0] * 5` | Never `[[0] * n] * m` for grids (shared rows): build rows in a loop. |
| objects `{avenue: 2, height: 3}` | dict `{"avenue": 2, "height": 3}` or a tuple `(2, 3)` | Session 14: tuples for fixed pairs such as `(avenue, street)`, dicts for named fields and lookups. |
| `Map`, `map.get(k) ?? 0` | dict, `d.get(k, 0)` | Counting with `counts[k] = counts.get(k, 0) + 1`. |
| block scope `{ let x }` | function scope only | Session 15: a variable made inside an `if`/`for` is still visible after it in the same function; `global` rebinds a top-level variable (show it, then prefer parameters and `return`). |
| `try { } catch (e) { }` | `try:` / `except KarelException as e:` | Session 16. `KarelException` is available after the setup cell. `raise ValueError("…")` for your own errors. |
| recursion | not taught | Dropped from this course. |

## Style (all code students see: examples, solutions, lecture code)

- PEP 8: snake_case names, 4-space indents, **two blank lines between top-level
  functions**, spaces around operators, lines under ~80 characters.
- From session 2 on, every helper function has a one-line docstring:
  `"""Turn Karel 90 degrees to the right."""`. `main()` gets one when it helps.
- Choose names that say what they do (`climb_stair`, `walk_to_wall`), not `helper1`.
- Prefer a loop or a helper to repeating lines. Before loops are taught (sessions 1-3),
  repetition is fine and expected.
- Return booleans directly once `return` is taught: `return front_is_clear()`,
  not `if …: return True / else: return False` (show the long form once, then the idiom).
- Comments explain *why*, briefly. Don't comment every line.
- Use only constructs taught by the current session (the constructs table in
  course-map.md; nothing checks this automatically).
