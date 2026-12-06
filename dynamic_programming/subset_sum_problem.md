# Subset Sum Problem

Example code for how to solve the minimum number of elements needed to sum to a each target value.  This is code that can be ran in O(sqrt(N) * N) depending on the size of one distinct elements.  This is cool I guess.  Another thing is this assumes you can only take one of each distinct element. 

This is actually solving for the subset sum problem when you consider a subset of just the elements arr[0...i], that is you are just working with the first i elements in the array, and you can only take from those to create the sum from a subset of those i elements.  

This update represents the scenario where the current cycle is included in the subset (the "+1" accounts for including the current cycle). Similarly, it updates dp1[i][j] to ensure it carries forward the minimum number of elements needed to achieve sum j without including the current cycle. This step encapsulates the choice at the heart of the subset sum problem: to include or not include the current element in a particular sum.

```cpp
vector<vector<int>> dp1(cycles.size(), vector<int>(N + 1, INF));
dp1[0][0] = 0;
for (int i = 0; i < cycles.size(); i++) {
    int c = cycles[i];
    if (i == 0) {
        dp1[i][c] = 1;
        continue;
    }
    for (int j = 0; j <= N - c; j++) {
        dp1[i][j + c] = min(dp1[i][j + c], dp1[i - 1][j] + 1); // take the cycle
        dp1[i][j] = min(dp1[i][j], dp1[i - 1][j]); // don't take the cycle
    }
}
```

Imagine a subset sum problem where you are dealing with something more like a multiset.  You have multiples of each value. so now it could be O(N^2), but there is a speed up to get it to be O(sqrt(N)*N), and let's say you still want to compute the minimum number of elements need to sum to each target value. 

This algorithm is for when you have dp2[x] = minimum size of a subset that sums to x.  Just note that you are not doing this for just first i elements, it's for the entire set. 

For this specific example you are taking freq[i] - 1, but you could just as well not do that.  And you know that the sum of freq[i] <= N, this can also be solved in O(sqrt(N)*N)

```cpp
vector<int> dp2(N + 1, INF);
dp2[0] = 0;
// Now we need to do something similar but for if you take freq - 1 of each distinct element.
for (int c : cycles) {
    int f = freq[c] - 1;
    if (f == 0) continue;
    for (int j = 0; j < c; j++) {
        int mn = INF;
        vector<array<int, 2>> v;
        int i = 0, r = 0;
        for (int k = j; k <= N; k += c, r++) {
            while (i < v.size()) {
                auto [x, y] = v[i];
                if (y >= r - f) break;
                i++;
            }
            int mn = dp2[k];
            if (i < v.size()) {
                dp2[k] = min(dp2[k], v[i][0] + r - v[i][1]);
            }
            while (v.size()) {
                auto [x, y] = v.back();
                if (x - y >= mn - r) v.pop_back();
                else break;
            }
            v.push_back({mn, r});
            i = min(i, (int)v.size() - 1);
        }
    }
}
```

## Subset Sum Problem O(nc) solution

Iterates over n elements with sum = c.  Make sure you do it in this order, loop over the elements, then loop over in reverse order the sums. 

```cpp
  
// ssp begins
dp.assign(n + 1, 0);
dp[0] = 1;
for (int x : arr) {
    for (int i = n; i >= 0; i--) {
        if (i - x < 0) continue;
        dp[i] |= dp[i - x];
    }
}
```

## Multidimensional subset sum: two disjoint subsets

Ordinary subset sum tracks one sum. To find **two disjoint subsets**, each summing to
`target`, track both sums at once. Each array element has three choices: put it in
the first subset, put it in the second subset, or leave it unused. Equal values at
different array indices are separate items, and each item can be used at most once.

After processing a prefix of the array, `dp[t][s]` means that two disjoint subsets
of that prefix can have sums `t` and `s`. Initially only `dp[0][0]` is true.
For an item `x`, the transition in terms of the previous item's table is:

```text
next[t][s] = old[t][s]                         // skip x
          OR (t >= x AND old[t - x][s])        // first subset
          OR (s >= x AND old[t][s - x])        // second subset
```

Running ordinary subset sum twice on the same array would not enforce disjointness:
with `arr = {5}` and `target = 5`, each independent check succeeds, but there is
only one item to assign. The 2D state keeps track of both assignments together.

### Bitset implementation

Store each row as a bitset: the vector index is the first sum, and the bit index
is the second sum. This packs updates along the second dimension into bitwise
operations.

```cpp
// Assumes nonnegative values and 0 <= target < 1000.
bool reachable(const vector<int>& arr, int target) {
    vector<bitset<1000>> dp(target + 1);
    dp[0][0] = true;

    for (int x : arr) {
        for (int t = target; t >= 0; --t) {
            dp[t] |= dp[t] << x;

            if (t >= x) {
                dp[t] |= dp[t - x];
            }
        }
    }

    return dp[target][target];
}
```

- `dp[t] |= dp[t] << x` assigns `x` to the second subset. The shift is computed
  from the row before this assignment, so it adds `x` only once.
- `dp[t] |= dp[t - x]` assigns `x` to the first subset without changing the
  second sum.
- Existing bits remain set, representing the choice to skip `x`.

**Both the descending row order and the order of these two updates matter.**
For positive `x`, row `t - x` has not been updated for the current item yet.
Shifting row `t` first, then merging row `t - x`, prevents shifting states that
already used `x` in the first subset. Reversing these statements could assign the
same item to both subsets. Iterating rows upward could reuse it in the first
subset. When `x = 0`, both operations leave reachability unchanged.

Bits above `target` can remain set: nonnegative items only increase sums, so those
bits cannot affect the answer. Bits at indices 1000 and above are discarded by
the bitset, so its compile-time width must be greater than the largest target.
Negative items require a different representation and update strategy.

### Cost and partitioning use

Let `n` be the number of items, `T` the target, `B` the bitset width, and `w` the
machine word size. With word-packed bitset operations, time is
`O(n * (T + 1) * ceil(B / w))` and storage is
`O((T + 1) * ceil(B / w))` machine words. A scalar boolean table takes
`O(n * T^2)` time and `O(T^2)` space; choosing `B` close to `T + 1` gives the
bitset version its word-parallel speedup.

In Advent of Code 2015 day 24 part 2, after selecting the first group, the
remaining items total `3 * target`. Finding two disjoint subsets of sum `target`
means the unused items automatically form the third group, also of sum `target`.
Without that total-sum condition, this function only establishes that two such
subsets exist; it does not require every item to be assigned.

For `k` explicitly tracked subsets, the same idea uses a state
`dp[s1][s2]...[sk]`: each item is skipped or assigned to exactly one subset.
With equal target bounds, a scalar implementation has `O(T^k)` states and
`O(n * k * T^k)` time. Packing the final dimension into bitsets can speed up
updates, but the number of states still grows rapidly with the number of sums.
