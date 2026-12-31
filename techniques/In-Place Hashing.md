# In-Place Hashing (Value-to-Index Mapping)

Use the input array itself as a hash table to track presence or position of numbers in O(1) auxiliary space.

## Recognise it

| When the problem says...                   | Think...               |
| ------------------------------------------ | ---------------------- |
| Numbers belong to a bounded range (1 to n) | Value-to-index mapping |
| Find missing or duplicate numbers          | In-place hashing       |
| O(n) time and O(1) space required          | Reuse the input array  |
| Need to track whether a number exists      | Sign marking           |
| Every number has a natural position        | Cyclic placement       |
| Input array can be modified                | In-place techniques    |

## 1. Sign Marking

### Idea

Use array indices as keys and negative signs as presence indicators.

For each valid number `x`, make the element at its mapped index negative.

```text
Value range: 1 to n
Mapping: x -> index x - 1

nums[x - 1] < 0  => x is present
nums[x - 1] > 0  => x is absent
```

**Why it works:** Each number maps to a unique index. Changing the sign records its presence without losing the original magnitude.

### Template code

```cpp
int n = nums.size();

// Assumes all values are in [1, n].
// Normalize invalid values separately if needed.

for (int i = 0; i < n; i++) {
    int x = abs(nums[i]);
    nums[x - 1] = -abs(nums[x - 1]);
}

// Check presence
for (int i = 0; i < n; i++) {
    if (nums[i] > 0) {
        // Number i + 1 is missing
    }
}
```

**Complexity:** Time O(n) · Space O(1)

### Pitfalls

- Validate the value range before indexing.
- Use `abs()` because elements may already be marked.
- Never simply multiply by -1; duplicates could undo marking.
- Zero cannot represent presence using negative signs.
- If replacing invalid values, avoid introducing false presence.
- Modifies the original array.

### Problems

- 41. First Missing Positive - Use signs to detect the first absent number.
- 448. Find All Numbers Disappeared in an Array - Identify unmarked indices.
- 442. Find All Duplicates in an Array - Detect numbers whose indices are already marked.

### Cheat-sheet row

`| Bounded values + presence tracking + O(1) space | Sign marking | Encode presence using negative signs |`

---

## 2. Cyclic Placement (Index Placement)

### Idea

Place every valid number at its natural index using swaps.

Instead of fully sorting, only ensure that each distinct valid number reaches its correct position.

```text
For values 1 to n:

Correct index of x = x - 1

Example:
Input:  [3, 4, -1, 1]
Result: [1, -1, 3, 4]

Index:   0   1   2   3
Expect:  1   2   3   4
             ^
          2 missing
```

**Why it works:** Every successful swap permanently places at least one number at its correct index. Therefore, there are at most O(n) successful swaps.

### Template code

```cpp
int n = nums.size();
int i = 0;

while (i < n) {
    int x = nums[i];

    if (x >= 1 && x <= n && nums[x - 1] != x) {
        swap(nums[i], nums[x - 1]);
    } else {
        i++;
    }
}

// Inspect positions
for (int i = 0; i < n; i++) {
    if (nums[i] != i + 1) {
        // Number i + 1 is missing
    }
}
```

**Complexity:** Time O(n) · Space O(1)

### Pitfalls

- Check bounds before accessing `nums[x - 1]`.
- Do not increment `i` immediately after swapping.
- Check `nums[x - 1] != x` to prevent infinite loops with duplicates.
- Ignore values outside the valid range.
- This is not general-purpose sorting.
- Modifies the original array.

### Problems

- 41. First Missing Positive - First incorrect position reveals the answer.
- 268. Missing Number - Place values at their natural indices.
- 448. Find All Numbers Disappeared in an Array - Incorrect positions reveal missing numbers.
- 442. Find All Duplicates in an Array - Duplicate values prevent unique placement.

### Cheat-sheet row

`| Bounded integers + natural index + missing/duplicates | Cyclic placement | Swap x into its correct index |`

---

## Key Takeaway

**When values naturally map to indices, the input array can become the data structure.**

Two ways to exploit this:

1. **Sign marking:** Encode whether a value exists.
2. **Cyclic placement:** Put values where they belong.

Ask yourself:

- Can I map each value to a valid array index?
- Do I need to track presence or actual placement?
- Can I modify the input array?
- Can I guarantee each operation makes progress?

**Remember:** These techniques trade input modification for O(1) auxiliary space.
