# DSA-Programs

## Two Sum

The [`two_sum.py`](./two_sum.py) program finds the indices of two numbers in a
list whose sum equals the target. It returns the indices in a list, or `None`
if no matching pair is found.

Run it with Python:

```bash
python two_sum.py
```

Output:

```text
[0, 1]
```

For the example input `[2, 7, 11, 15]` with target `9`, the values `2` and `7`
add up to `9`. Their indices are `0` and `1`.

### How the code works

1. `seen` is a dictionary that stores each number encountered so far and its
   index.
2. The loop uses `enumerate(nums)` to get each number and its index.
3. For each number, it calculates `complement = target - num`—the value needed
   to reach the target.
4. If that complement is already in `seen`, the program returns its saved
   index and the current index.
5. Otherwise, it stores the current number and index in `seen` and continues.

The dictionary lookup makes the algorithm run in **O(n)** time, using **O(n)**
additional space, where `n` is the number of items in the list.
