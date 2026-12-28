# Matrix Exponentiation

Repeatedly multiplying a square matrix by itself.

## Implementation in C++

Can be used to solve a system of linear equations with matrix.

AX = B for example, where AX represents matrix multiplication of A and X.

Matrix multiplication only needs two operations: a "plus" (⊕) and a "times" (⊗), each with an identity element. That structure is a **semiring**, so the matrix is templated on a semiring `S`. The same code then computes counts mod M, exact values, shortest walks or longest walks.

| semiring | ⊕ | ⊗ | zero (identity for ⊕) | one (identity for ⊗) | use |
|---|---|---|---|---|---|
| `ModPlusTimes<M>` | `+ mod M` | `* mod M` | 0 | 1 | counting, linear recurrences mod M |
| `PlusTimes<T>` | `+` | `*` | 0 | 1 | exact values, no modulus |
| `MinPlus` | `min` | `+` | +∞ | 0 | cheapest walk with exactly k edges |
| `MaxPlus` | `max` | `+` | −∞ | 0 | most valuable walk with exactly k edges |

- **zero** is the semiring's additive identity. A new matrix is filled with it, and it means "nothing here", for example no edge or no path. In min-plus it is ∞ because `min(x, ∞) = x`.
- **one** is the multiplicative identity, used on the diagonal of the identity matrix. In min-plus it is 0 because staying put costs nothing.
- zero is **absorbing** under ⊗ (`zero ⊗ x = zero`), so `operator*` skips entries equal to zero. This is valid for every semiring.

```cpp
template <int64 M>
struct ModPlusTimes {
    using T = int64;

    static T zero() { return 0; }
    static T one() { return 1 % M; }
    static T add(T x, T y) { x += y; return x >= M ? x - M : x; }
    static T mul(T x, T y) { return x * y % M; }
};

template <typename U = int64>
struct PlusTimes {
    using T = U;

    static T zero() { return T(0); }
    static T one() { return T(1); }
    static T add(T x, T y) { return x + y; }
    static T mul(T x, T y) { return x * y; }
};

struct MinPlus {
    using T = int64;
    static constexpr T INF = numeric_limits<T>::max();

    static T zero() { return INF; }
    static T one() { return 0; }
    static T add(T x, T y) { return min(x, y); }
    static T mul(T x, T y) { return (x == INF || y == INF) ? INF : x + y; }
};

struct MaxPlus {
    using T = int64;
    static constexpr T NEG_INF = numeric_limits<T>::min();

    static T zero() { return NEG_INF; }
    static T one() { return 0; }
    static T add(T x, T y) { return max(x, y); }
    static T mul(T x, T y) { return (x == NEG_INF || y == NEG_INF) ? NEG_INF : x + y; }
};

template <typename S>
struct Matrix {
    using T = typename S::T;
    int rows, cols;
    vector<vector<T>> a;

    Matrix() : rows(0), cols(0) {}

    Matrix(int rows, int cols)
        : rows(rows), cols(cols), a(rows, vector<T>(cols, S::zero())) {}

    vector<T>& operator[](int i) {
        return a[i];
    }

    const vector<T>& operator[](int i) const {
        return a[i];
    }

    static Matrix identity(int n) {
        Matrix I(n, n);

        for (int i = 0; i < n; i++) {
            I[i][i] = S::one();
        }

        return I;
    }

    Matrix operator*(const Matrix& other) const {
        assert(cols == other.rows);

        Matrix result(rows, other.cols);

        for (int i = 0; i < rows; i++) {
            for (int k = 0; k < cols; k++) {
                if (a[i][k] == S::zero()) continue;

                for (int j = 0; j < other.cols; j++) {
                    result[i][j] = S::add(result[i][j], S::mul(a[i][k], other[k][j]));
                }
            }
        }

        return result;
    }

    Matrix pow(int64 exponent) const {
        assert(rows == cols);

        Matrix base = *this;
        Matrix result = Matrix::identity(rows);

        while (exponent > 0) {
            if (exponent & 1) {
                result = result * base;
            }

            exponent >>= 1;

            // skip the last squaring: it is unused and can overflow
            if (exponent > 0) {
                base = base * base;
            }
        }

        return result;
    }
};
```

Only paste the semirings you need. Every semiring must provide `T`, `zero()`, `one()`, `add` and `mul`.

how to use

```cpp
Matrix<ModPlusTimes<MOD>> transition(states, states);
Matrix<ModPlusTimes<MOD>> base(states, 1);
base[0][0] = 1;
Matrix<ModPlusTimes<MOD>> sol = transition.pow(N) * base;
```

Often times you are solving with a transition matrix, which means it allows you to compute the a_n+1 term from the a_n term.

transition_matrix^power*base_matrix = solution_matrix

## Notes on each semiring

### `ModPlusTimes<M>`

Entries you assign must already be reduced into `[0, M)`. A negative coefficient `c` has to be stored as `(c % M + M) % M`, because `add` only corrects values that reach `M` and never brings negative values back up.

`x * y` must fit in `int64`, so `M` must be below about 3·10⁹.

### `PlusTimes<T>`

Gives exact values, and negative entries are fine because nothing is reduced. `T` can be `int64`, `__int128`, `double`, or any type with `+`, `*` and construction from `0` and `1`.

There are no overflow checks. Matrix powers usually grow exponentially (F(92) is the largest Fibonacci number that fits in `int64`), so only use this when the answer is known to fit in `T`. Every entry of the matrix power has to fit, not just the one you read: in the example below `transition.pow(N)` also holds F(N + 1), so the largest safe N is 91.

```cpp
// Fibonacci: [F(n+1), F(n)] = [[1, 1], [1, 0]]^n * [F(1), F(0)]
Matrix<PlusTimes<int64>> transition(2, 2);
transition[0][0] = 1; transition[0][1] = 1;
transition[1][0] = 1;
Matrix<PlusTimes<int64>> base(2, 1);
base[0][0] = 1; // F(1)
Matrix<PlusTimes<int64>> sol = transition.pow(N) * base;
int64 fib_n = sol[1][0];
```

### `MinPlus` and `MaxPlus`

Set `T[u][v] = cost` for each edge u → v and leave everything else at zero (±∞). Then `T.pow(k)[u][v]` is the cheapest (or most valuable) walk from u to v using exactly k edges, or ±∞ if there is none. The identity matrix is the k = 0 case: 0 on the diagonal, ±∞ elsewhere.

`INF` is the largest `int64`, so `mul` checks for it before adding, because `INF + x` would overflow. The fast version below has an optional `MinPlus` with `INF = 10^18` and a plain `x + y`, which is valid only when every weight is ≥ 0. With a huge k, also check that k × (largest edge cost) fits in `int64`.

```cpp
// cheapest walk from s to t using exactly k edges
Matrix<MinPlus> T(n, n);
for (auto [u, v, w] : edges) {
    T[u][v] = min(T[u][v], w);
}
int64 best = T.pow(k)[s][t]; // MinPlus::INF if unreachable
```

## Fast version: vectorized and multithreaded

Use this when the matrix is large, around N ≥ 500, and the program is judged on wall-clock time: running locally for Advent of Code or Everybody Codes. Each dense product is N³ operations, so `pow` on a 980 × 980 min-plus matrix with a 38-bit exponent (about 58 products) took this long:

| version | time |
|---|---|
| `Matrix<S>` above, `-O2` | 28 s |
| fast `Matrix<S>`, `MinPlus` from above, 16 threads | 2.3 s |
| fast `Matrix<S>`, nonnegative-only `MinPlus` below, one core | 7.6 s |
| fast `Matrix<S>`, nonnegative-only `MinPlus` below, 16 threads | 1.9 s |

Measured on a Ryzen 7 7730U (8 cores, 16 threads).

The data layout, `operator[]`, `identity`, `pow` and the semiring interface are the same as above, and all four semirings from above work with it unchanged. It is a separate version of `Matrix`, so paste it instead of that one, not as well.

```cpp
// These must come before #include <bits/stdc++.h>, at the top of the file.
// -O2 does not vectorize the product loop, and plain x86-64 (SSE2) has no
// 64-bit integer compare, which min on int64 needs. AVX2 has one, 4 lanes wide.
// tune=znver3 only orders instructions for AMD Zen 3; it runs on any AVX2 CPU.
#pragma GCC optimize("O3")
#pragma GCC target("avx2,tune=znver3")

template <typename S>
struct Matrix {
    using T = typename S::T;
    int rows, cols;
    vector<vector<T>> a;

    Matrix() : rows(0), cols(0) {}

    Matrix(int rows, int cols)
        : rows(rows), cols(cols), a(rows, vector<T>(cols, S::zero())) {}

    vector<T>& operator[](int i) {
        return a[i];
    }

    const vector<T>& operator[](int i) const {
        return a[i];
    }

    static Matrix identity(int n) {
        Matrix I(n, n);

        for (int i = 0; i < n; i++) {
            I[i][i] = S::one();
        }

        return I;
    }

    // Computes rows of result = (*this) * other. Each thread takes the next
    // unclaimed row from next_row until none are left, so threads that get
    // cheap (sparse) rows simply take more of them.
    void multiply_rows(const Matrix& other, Matrix& result, atomic<int>& next_row) const {
        for (int i = next_row++; i < rows; i = next_row++) {
            T* __restrict out = result[i].data();

            for (int k = 0; k < cols; k++) {
                T aik = a[i][k];
                if (aik == S::zero()) continue;

                // no branches and no aliasing, so this loop is vectorized
                const T* __restrict row = other[k].data();
                for (int j = 0; j < other.cols; j++) {
                    out[j] = S::add(out[j], S::mul(aik, row[j]));
                }
            }
        }
    }

    // Rows of the result are independent, so they are split across threads.
    // Small products (such as a 1 x N row times a matrix) run on one thread,
    // where starting threads would cost more than it saves.
    Matrix operator*(const Matrix& other) const {
        assert(cols == other.rows);

        Matrix result(rows, other.cols);

        atomic<int> next_row(0);
        int64 work = (int64)rows * cols * other.cols;
        int threads = 1;
        if (work >= (1 << 22)) {
            threads = min<int64>(rows, max(1u, thread::hardware_concurrency()));
        }

        vector<thread> pool;
        for (int t = 1; t < threads; t++) {
            pool.emplace_back(&Matrix::multiply_rows, this, cref(other), ref(result), ref(next_row));
        }
        multiply_rows(other, result, next_row);
        for (thread& worker : pool) {
            worker.join();
        }

        return result;
    }

    Matrix pow(int64 exponent) const {
        assert(rows == cols);

        Matrix base = *this;
        Matrix result = Matrix::identity(rows);

        while (exponent > 0) {
            if (exponent & 1) {
                result = result * base;
            }

            exponent >>= 1;

            // skip the last squaring: it is unused and can overflow
            if (exponent > 0) {
                base = base * base;
            }
        }

        return result;
    }
};
```

### Optional: faster `MinPlus` when every weight is ≥ 0

The `INF` check in `MinPlus::mul` still vectorizes (as a compare and blend), but costs about 20%. When every entry is ≥ 0 or `INF`, as with step counts or distances, this version drops the check:

```cpp
// Valid only when every finite entry is >= 0.
// INF is 10^18, not the largest int64, so that INF + INF still fits and mul
// can add without checking for INF. A sum involving INF is then >= INF, and
// loses to the INF the result started with.
struct MinPlus {
    using T = int64;
    static constexpr T INF = 1000000000000000000LL;

    static T zero() { return INF; }
    static T one() { return 0; }
    static T add(T x, T y) { return min(x, y); }
    static T mul(T x, T y) { return x + y; }
};
```

With a negative weight it is wrong: `INF + (-5)` is less than `INF`, so an unreachable entry turns into a fake finite value. The same trick for `MaxPlus` would need every weight ≤ 0, so keep the checked `MaxPlus` from above.

### What differs from the version above

1. **The inner loop uses raw pointers.** The math is the same, `out[j] = add(out[j], mul(aik, row[j]))`, but `a[i][k]`, `result[i]` and `other[k]` are looked up once, outside the `j` loop, instead of through `vector<vector>` on every iteration. `__restrict` promises that `out` and `row` do not overlap. Without it the compiler must assume writing `out[j]` could change `row[j + 1]`, which blocks vectorization. The promise holds because `result` is always a new matrix, even in `base * base`.
2. **The pragmas turn on AVX2.** A plain `-O2` build has no 64-bit integer compare, so `min` on `int64` cannot be vectorized at all, and `-O2` only vectorizes loops that are certain to pay off. `O3` + `avx2` processes 4 values of `j` per instruction. Without `tune=znver3` the same loop was about twice as slow.
3. **Rows are split across threads.** Each row `i` of the result depends only on row `i` of `this` and on `other`, which is read-only, so threads fill different rows with no locking. `next_row` is a shared counter: each thread takes the next unclaimed row, which keeps the threads evenly loaded while the early powers are still sparse. Products under 2²² operations run on one thread. 16 threads gave about 4×, not 16×: there are 8 physical cores, and once each core does 4-wide SIMD, reading memory becomes the limit.

Every semiring gets the threads and the raw-pointer loop. `ModPlusTimes` still will not vectorize, because `%` is slow in SIMD.

### When not to use it

- **Judges that measure CPU time or give one core:** Codeforces, AtCoder, CSES. The threads add nothing there and may count against you. On those, use the version above, optionally with only change 1.
- **CPUs without AVX2:** the program stops with "Illegal instruction". Remove the `target` pragma there.
- **The pragmas apply to the whole file**, not just the matrix.

`std::thread` needs no extra compiler flag with glibc 2.34 or later (Ubuntu 22.04 and newer). On older systems add `-pthread`.
