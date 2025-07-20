# Python Interview Questions

A collection of 80+ Python interview questions and solutions covering fundamentals to advanced topics.

## Topics Covered

| # Range | Topic |
|---------|-------|
| 1-9 | String manipulation, counting, conversion |
| 10-20 | List operations, random, generators, lambdas |
| 21-30 | List comprehension, split/join, variables, globals |
| 31-40 | Decorators, `else` with loops, init, default args |
| 41-50 | Type extraction, prime/odd/even, positive/negative, sum, GCD |
| 51-60 | Pattern printing (stars, numbers, pyramids, sandglass, butterfly) |
| 61-70 | Number patterns, palindromes, special numbers (spy, neon, duck) |
| 71-80 | Factorials, factors, prime/composite/perfect/pronic numbers |
| 81+ | Decorators, operator overloading, ASCII conversion |

## File Naming

`{number}.{description}.py` — e.g., `32.decorator.py`, `64.check_num_is_palindrome.py`

Some files have duplicate numbers (e.g., multiple `64.*.py`) — these are variations.

## Additional Files

- `intermediate.ipynb` — Jupyter notebook with intermediate exercises
- `regex_example.ipynb`, `regex_questions.ipynb` — Regex practice
- `remaining_questions.txt` — Unimplemented questions list
- `index_for_obsidian.md` — Obsidian vault index

## How to Run

```bash
# Run any question
python 1.convert_int_decimal_str.py

# Run all (quick test)
for f in *.py; do echo "=== $f ==="; python "$f"; done
```

## Keyboard Shortcuts

Standard Python/terminal shortcuts:
- `Ctrl+C` — Interrupt
- `↑` / `↓` — History
- In Jupyter: `Shift+Enter` (run cell), `Esc`/`Enter` (command/edit mode)

## Learning Objectives

- Practice Python fundamentals under interview conditions
- Explore standard library (`decimal`, `itertools`, `random`, `math`)
- Understand decorators, generators, operator overloading
- Pattern recognition for algorithmic problems

## Contributor Assessment

**Would a new contributor understand this project today?**

**Yes.** It's a flat collection of numbered exercises — easy to browse and run individually.

**Gaps:**
- No `requirements.txt` (stdlib only, but good to declare)
- Duplicate file numbers cause confusion
- No solutions verification / test harness
- `intermediate.ipynb` and regex notebooks not integrated into numbering
- No categorization by difficulty or topic in README

**Recommended improvements:**
1. Add `requirements.txt` (even if empty, documents stdlib-only)
2. Reorganize into folders: `strings/`, `lists/`, `patterns/`, `numbers/`, `advanced/`
3. Add a test runner that validates outputs
4. Create a `SOLUTIONS.md` with explanations for each
5. Fix duplicate numbering

## Status

**Reference collection — interview prep.** Not a runnable application.

**Author:** [Ikraama Sayed](https://github.com/ikraamasayed)