# DSA-Programs

## Letter Combinations of a Phone Number

The [`two_sum.py`](./two_sum.py) program generates every possible letter
combination for the digits on a phone keypad. The filename is retained as
requested; the algorithm itself solves Letter Combinations of a Phone Number.

Run it with Python:

```bash
python two_sum.py
```

Output:

```text
['ad', 'ae', 'af', 'bd', 'be', 'bf', 'cd', 'ce', 'cf']
```

The example uses `"23"`: digit `2` maps to `"abc"` and digit `3` maps to
`"def"`, so the output contains all nine combinations of one letter from each
group.

### How the code works

1. If `digits` is empty, `letterCombinations` returns an empty list.
2. The `letters` dictionary maps each keypad digit from `2` through `9` to its
   corresponding letters.
3. The nested `backtrack` function builds a combination one position at a time.
   At each position, it tries each letter mapped to the current digit.
4. When every digit has a letter, the completed combination is appended to
   `result`.
5. The initial call, `backtrack(0, "")`, starts at the first digit with an
   empty combination; the method returns all combinations it builds.

For `n` digits, the search has at most **O(4ⁿ)** combinations because a keypad
digit maps to at most four letters. The result list stores all generated
combinations.

## 3Sum Closest

The [`three_sum_closest.py`](./three_sum_closest.py) program finds the sum of
three numbers in an input list that is closest to a target.

Run it with Python:

```bash
python three_sum_closest.py
```

Output:

```text
2
```

For the example `[-1, 2, 1, -4]` with target `1`, the closest three-number sum
is `2` (`-1 + 2 + 1`).

### How the code works

1. The method sorts the numbers so two pointers can be moved efficiently.
2. It considers each number in turn as the first number of a possible triple.
3. For each first number, `left` and `right` point to the ends of the remaining
   range. Their values and the first number form the current sum.
4. If that sum is closer to the target than the best sum so far, it becomes the
   new closest sum.
5. If the current sum is below the target, `left` moves right to increase the
   sum. If it is above the target, `right` moves left to decrease it. An exact
   match is returned immediately.
6. After checking the triples, the method returns the closest sum found.

The algorithm takes **O(n²)** time after sorting and uses **O(1)** extra space
apart from the sorting implementation. It expects at least three numbers.
