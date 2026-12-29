# Pattern Recognition Cheat Sheet

Clues, not guaranteed rules. Add a row whenever a solved problem teaches you a new signal.

| Signal in problem | Pattern / technique to consider | Notes |
|---|---|---|
| Exactly K (distinct, odd, ones, ...) in subarrays | AtMost(K) − AtMost(K−1) | [techniques/problem-transformations.md#1](techniques/problem-transformations.md) |
| At least K | Total − AtMost(K−1) | #2 |
| Count in range [L, R] | AtMost(R) − AtMost(L−1) | #3 |
| Subarray sum | Prefix Sum | #4 |
| Subarray sum = K (negatives allowed) | Prefix Sum + Hash Map | #5 |
| Subarray sum divisible by K | Prefix remainders | #6 |
| Count valid subarrays with an at-most window | Count by right endpoint (`R − L + 1`) | #7 |
| Minimise the maximum / maximise the minimum | Binary Search on Answer | #8 |
| Count valid pairs | Total pairs − invalid pairs | #9 |
| Subarray XOR | Prefix XOR + Hash Map | #10 |
| Exactly K operations | Can extra operations be wasted harmlessly? | #11 |
| Minimum operations between states | BFS / shortest path | #12 |
