# Instructor feedback log

Rules learned from the instructor's reviews of generated sessions. **Read this
before writing anything; every entry overrides the general guidance.** When the
instructor asks for a change to generated material, fix the material, then add
the general rule here (one line, with the session it came from) so no later
session repeats the mistake.

- Notebooks get all code by pip-installing, unpinned from GitHub, `stanfordkarel-notebooks` and
  `csc138-helpers`. No code beyond `from csc138_helpers import *` and the `load_notebook(...)` data
  goes into a notebook. All supporting code lives in the `csc138-helpers` repo. (s01)
- Every image in a notebook is a saved output of that notebook's own code (examples: `run`;
  goals: `show_goal`, animating a sealed reference solution). No images in markdown, no hosted
  GIF files. Notebooks are saved with those outputs, pushed to `akennis/csc138`, and opened
  from Colab GitHub links. The builder does this. (s01)
- No autograder and no code-analysis tooling: the instructor grades by hand. `csc138-helpers`
  holds only what notebooks need plus the builder; running the notebook is the builder's only
  check. Constructs-taught, starter and points checks are self-review. (s01)
- Lectures are notebooks (`lecture.py` → `csc138-teach/sNN/csc138-sNN-lecture.ipynb`), built
  as close to a reading as possible: `md()` and `example()` cells, published privately to
  teachers only. No ASCII sketches: the example's animation shows the world. (s01)
