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
