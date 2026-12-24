# DSA-Programs

## Add Two Numbers

The [`two_sum.py`](./two_sum.py) program adds two non-negative numbers
represented by linked lists. Each node stores one digit, with the digits in
reverse order. For example, `[2, 4, 3]` represents `342`.

Run it with Python:

```bash
python two_sum.py
```

Output:

```text
[7, 0, 8]
```

The example adds `[2, 4, 3]` (342) and `[5, 6, 4]` (465). The result is 807,
represented in reverse order as `[7, 0, 8]`.

### How the code works

1. `ListNode` represents one digit in a linked list.
2. `build_linked_list` creates a list of digit nodes from a Python list.
3. `addTwoNumbers` reads the corresponding digits from both input lists,
   starting with the least significant digit.
4. It adds the digits and the carry. `total % 10` gives the result digit and
   `total // 10` gives the carry for the next position.
5. The loop continues while either input has digits or a carry remains.
6. `linked_list_to_list` converts the result back to a Python list so it can be
   printed.

The addition takes **O(max(m, n))** time, where `m` and `n` are the lengths of
the input lists. The result uses **O(max(m, n))** additional space.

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
