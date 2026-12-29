# Problem Transformations

Rewrite a hard problem into an easier one you already know how to solve.

| When you see... | Think... | # |
|---|---|:-:|
| Exactly K | AtMost(K) − AtMost(K−1) | 1 |
| At least K | Total − AtMost(K−1) | 2 |
| Between L and R | AtMost(R) − AtMost(L−1) | 3 |
| Subarray sum | Prefix sums | 4 |
| Subarray sum = K | Prefix sum + hash map | 5 |
| Subarray sum divisible by K | Prefix remainders | 6 |
| Count valid subarrays (window) | Count by right end | 7 |
| Minimise the maximum | Binary search on answer | 8 |
| Count valid pairs | Total − invalid | 9 |
| Subarray XOR | Prefix XOR | 10 |
| Exactly K operations | Can extra ops be wasted? | 11 |
| Minimum operations | BFS | 12 |

**Learn first:** #1, #4/#10, #8, #2/#9, #12.

---

## 1. Exactly K → AtMost(K) − AtMost(K−1) ⭐

```
Exactly(K) = AtMost(K)  - AtMost(K-1)
Exactly(K) = AtLeast(K) - AtLeast(K+1)
```

```
distinct count:   0   1   2   3
AtMost(3)         ■   ■   ■   ■
AtMost(2)         ■   ■   ■
Exactly(3)                    ■     <- what's left after subtracting
```

**Why:** "at most" is easy (sliding window); subtracting the smaller group leaves only the exact group.
**Watch out:** needs a window that stays valid when shrunk; `AtMost(-1) = 0`.

- [992. Subarrays with K Different Integers](https://leetcode.com/problems/subarrays-with-k-different-integers/)
- [1248. Count Number of Nice Subarrays](https://leetcode.com/problems/count-number-of-nice-subarrays/)
- [930. Binary Subarrays With Sum](https://leetcode.com/problems/binary-subarrays-with-sum/)

---

## 2. At Least → Total − AtMost ⭐

```
AtLeast(K) = Total - AtMost(K-1)
AtMost(K)  = Total - AtLeast(K+1)
```

```
|-------- 70 at most 2 --------|--- 30 at least 3 ---|
|------------------ 100 total -----------------------|
```

**Why:** count what you *don't* want, subtract from everything.

- [1358. Number of Substrings Containing All Three Characters](https://leetcode.com/problems/number-of-substrings-containing-all-three-characters/) *(suggested)*

---

## 3. Range Count → Difference of Two Thresholds ⭐

```
Count(L ≤ X ≤ R) = AtMost(R) - AtMost(L-1)
```

```
        L-1  L           R
 ---------|---[ wanted ]--|----
 |<------ AtMost(R) ------>|
 |<- AtMost(L-1) ->|
```

**Why:** one range constraint becomes two simple "≤" queries.

- [327. Count of Range Sum](https://leetcode.com/problems/count-of-range-sum/) *(suggested)*

---

## 4. Subarray Sum → Prefix[R+1] − Prefix[L] ⭐

```
Sum(L..R) = Prefix[R+1] - Prefix[L]
```

```
arr     :   2   4   1   3
prefix  : 0   2   6   7   10
Sum(1..2) = P[3] - P[1] = 7 - 2 = 5     (4 + 1 ✓)
```

**Why:** one subtraction replaces a loop. O(n) build, O(1) per query.

- [303. Range Sum Query - Immutable](https://leetcode.com/problems/range-sum-query-immutable/)

---

## 5. Sum = K → Look Up a Previous Prefix ⭐

```
Prefix[R] - Prefix[L] = K   =>   Prefix[L] = Prefix[R] - K
```

```
arr = [1, 2, 3], K = 3
prefix: 0  1  3  6
at 3 → need 3-3=0 seen? yes → [1,2]
at 6 → need 6-3=3 seen? yes → [3]        answer = 2
```

**Why:** "find L" becomes "was this prefix seen before?" (hash map). Works with negatives.
**Watch out:** seed the map with `{0: 1}`; look up *before* inserting the current prefix.

- [560. Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k/)

---

## 6. Divisible by K → Same Remainder ⭐

```
(Prefix[R] - Prefix[L]) % K == 0   =>   Prefix[R] % K == Prefix[L] % K
```

**Why:** equal remainders cancel when subtracted. Count pairs of prefixes with the same remainder.
**Watch out:** negative `%` → use `((x % K) + K) % K`. For #523 (length ≥ 2) store the *first index* per remainder.

- [974. Subarray Sums Divisible by K](https://leetcode.com/problems/subarray-sums-divisible-by-k/)
- [523. Continuous Subarray Sum](https://leetcode.com/problems/continuous-subarray-sum/)

---

## 7. Count by Right End ⭐

```
Count of valid subarrays ending at R = R - L + 1
```

```
index:   a  b  c  d  e
               L     R
valid ending at e:  [c d e]  [d e]  [e]   → 3 = R - L + 1
```

**Why:** if `[L..R]` is valid (at-most rule), all its suffixes are valid too. One step counts them all. This is the engine inside `AtMost(K)` of #1.

- [904. Fruit Into Baskets](https://leetcode.com/problems/fruit-into-baskets/)
- Also 992, 1248 (see #1)

---

## 8. Optimise → Binary Search on Answer ⭐

Ask *"is answer X possible?"* instead of *"what is the best answer?"*

```
X:         1   2   3   4   5   6
possible?  ✗   ✗   ✗   ✓   ✓   ✓
                       ^ first ✓ = answer
```

**Why:** feasibility is monotonic, so binary search finds the boundary in O(log range · check).
**Watch out:** prove monotonicity; bounds are usually `lo = max element`, `hi = sum`.

- [875. Koko Eating Bananas](https://leetcode.com/problems/koko-eating-bananas/)
- [1011. Capacity To Ship Packages Within D Days](https://leetcode.com/problems/capacity-to-ship-packages-within-d-days/)
- [410. Split Array Largest Sum](https://leetcode.com/problems/split-array-largest-sum/)

---

## 9. Valid Pairs → Total − Invalid

```
ValidPairs = N(N-1)/2 - InvalidPairs
```

**Why:** the invalid pairs often group by a key (e.g. equal `nums[i] - i`), which is easy to count with a hash map.

- [2364. Count Number of Bad Pairs](https://leetcode.com/problems/count-number-of-bad-pairs/)
- [1512. Number of Good Pairs](https://leetcode.com/problems/number-of-good-pairs/)

---

## 10. XOR Subarray → Prefix XOR ⭐

```
XOR(L..R) = PX[R+1] ^ PX[L]          (A ^ A = 0, so it cancels like subtraction)
XOR = K   =>   PX[L] = PX[R+1] ^ K
```

**Why:** same trick as #4/#5 with `^` instead of `-`. Seed the map with `{0: 1}`.

- [2588. Count the Number of Beautiful Subarrays](https://leetcode.com/problems/count-the-number-of-beautiful-subarrays/)

---

## 11. Exactly K Operations → At Most K

If an extra operation can be wasted harmlessly (swap and swap back), then "at most K" also solves "exactly K".

⚠️ Not always valid. Check that a wasted operation really changes nothing.

*(No problems yet. Add one when you solve it.)*

---

## 12. Minimum Operations → Shortest Path (BFS) ⭐

```
state = node        operation = edge        min operations = shortest path

"0000" ──▶ "1000" ──▶ "1100" ──▶ ... ──▶ target
```

**Why:** unfamiliar "min steps" problem becomes standard BFS. Use a `visited` set; return -1 if unreachable.

- [752. Open the Lock](https://leetcode.com/problems/open-the-lock/)
- [433. Minimum Genetic Mutation](https://leetcode.com/problems/minimum-genetic-mutation/)
- [127. Word Ladder](https://leetcode.com/problems/word-ladder/)
