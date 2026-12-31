# Boyer-Moore Voting Algorithm (Pairwise Cancellation)

A technique to find elements appearing more than `n/k` times in O(n) time and O(k) space using candidate elimination instead of frequency counting.

## Recognise it

| When the problem says...                  | Think...                                    |
| ----------------------------------------- | ------------------------------------------- |
| Find element appearing > n/2 times        | Boyer-Moore with 1 candidate                |
| Find elements appearing > n/3 times       | Boyer-Moore with 2 candidates               |
| Find elements appearing > n/k times       | Generalized Boyer-Moore with k-1 candidates |
| Majority element with O(1) extra space    | Voting / cancellation                       |
| Find frequent elements without a hash map | Candidate elimination                       |

## Idea

**Core intuition: Cancel different elements against each other.**

- For `> n/2`, cancel pairs of distinct elements.
- For `> n/3`, cancel groups of 3 distinct elements.
- For `> n/k`, cancel groups of k distinct elements.

A true majority element cannot be completely eliminated because it occurs more frequently than the cancellation threshold allows.

**Key invariant:**

```text
Threshold       Max candidates       Cancellation
> n/2                 1              2 distinct elements
> n/3                 2              3 distinct elements
> n/4                 3              4 distinct elements
> n/k                k-1             k distinct elements
```

**Why it works:** Removing groups of k distinct elements preserves every element originally occurring more than n/k times among the surviving candidates.

Cancellation identifies potential answers, not guaranteed answers.

## Template code

### 1. Majority Element (> n/2)

```cpp
int majorityElement(vector<int>& nums) {
    int candidate = 0, count = 0;

    for (int x : nums) {
        if (count == 0)
            candidate = x;

        if (x == candidate)
            count++;
        else
            count--;
    }

    return candidate;
}
```

**Complexity:** Time O(n) · Space O(1)

### 2. Majority Elements (> n/3)

```cpp
vector<int> majorityElement(vector<int>& nums) {
    int c1 = 0, c2 = 0;
    int cnt1 = 0, cnt2 = 0;

    // Phase 1: Find candidates
    for (int x : nums) {
        if (cnt1 > 0 && x == c1)
            cnt1++;
        else if (cnt2 > 0 && x == c2)
            cnt2++;
        else if (cnt1 == 0)
            c1 = x, cnt1 = 1;
        else if (cnt2 == 0)
            c2 = x, cnt2 = 1;
        else
            cnt1--, cnt2--;
    }

    // Phase 2: Verify actual frequencies
    cnt1 = cnt2 = 0;

    for (int x : nums) {
        if (x == c1) cnt1++;
        else if (x == c2) cnt2++;
    }

    vector<int> ans;
    int n = nums.size();

    if (cnt1 > n / 3) ans.push_back(c1);
    if (cnt2 > n / 3) ans.push_back(c2);

    return ans;
}
```

**Complexity:** Time O(n) · Space O(1)

## Pitfalls

- **Candidates are not guaranteed answers.** Verify actual frequencies in a second pass unless existence is guaranteed.
- Always check candidate equality before assigning an empty slot.
- Two candidates must represent distinct values when both counts are positive.
- Use strict `>` comparison, not `>=`.
- Voting counts represent uncancelled votes, not actual frequencies.
- For `> n/k`, at most `k-1` valid elements can exist.
- The generalized algorithm uses O(nk) time and O(k) space with a straightforward candidate scan.

## Problems

- **169. Majority Element** - Find the element appearing more than n/2 times using one candidate.
- **229. Majority Element II** - Find all elements appearing more than n/3 times using two candidates and frequency verification.

## Cheat-sheet row

`| Element frequency > n/k, limited candidates | Boyer-Moore Voting | Keep k-1 candidates, cancel k distinct elements, verify survivors |`
