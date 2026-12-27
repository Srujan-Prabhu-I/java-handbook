# Part 45 — Java for DSA: Toolkit, Templates & Pitfalls

> **Prerequisites:** Parts 1–13 (fundamentals), 33–44 (Collections).

---

## Overview

This chapter is the bridge between "knowing Java" and "solving problems in Java" on LeetCode, Codeforces, or in a timed interview. It collects the APIs you'll reach for constantly, ready-to-adapt templates for the most common patterns, and the Java-specific traps that cost people accepted solutions (overflow, `Integer` comparisons, recursion depth, slow I/O). It doesn't teach algorithms from first principles — it shows how to express them cleanly and correctly in Java.

## Learning Objectives
1. Pick the right data structure and know its Java API and complexity by heart.
2. Write the standard templates (two pointers, sliding window, binary search, BFS/DFS, union-find, topological sort, DP, backtracking, trie) fluently, and know the advanced ones (Fenwick/segment trees, KMP, rolling hash, LIS, number theory).
3. Avoid the Java-specific bugs that fail hidden test cases.
4. Estimate whether a solution fits the time limit.

---

## 1. Complexity Budget

Roughly 10⁸ simple operations per second in Java (after JIT warm-up). Typical limits:

| n | Feasible complexity |
|---|---|
| ≤ 12 | O(n!) — permutations |
| ≤ 20–25 | O(2ⁿ), O(2ⁿ·n) — subsets, bitmask DP |
| ≤ 500 | O(n³) — Floyd–Warshall, interval DP |
| ≤ 5,000 | O(n²) — 2D DP |
| ≤ 10⁶ | O(n log n) — sorting, heaps, binary search |
| ≤ 10⁸ | O(n) with primitive arrays only |
| > 10⁹ | O(log n) or O(1) — math, binary search on the answer |

---

## 2. The Data Structure Cheat Sheet

| Need | Java | Key operations |
|---|---|---|
| Fixed array | `int[]`, `long[]`, `boolean[]`, `char[]` | `Arrays.fill`, `Arrays.sort`, `Arrays.copyOf`, `Arrays.toString` |
| Dynamic array | `ArrayList<Integer>` | `add`, `get`, `set`, `removeLast()` (21), `Collections.sort` |
| Stack | `ArrayDeque<Integer>` | `push`, `pop`, `peek`, `isEmpty` |
| Queue | `ArrayDeque<Integer>` | `offer`, `poll`, `peek` |
| Deque | `ArrayDeque<Integer>` | `offerFirst/Last`, `pollFirst/Last`, `peekFirst/Last` |
| Min-heap / max-heap | `PriorityQueue<>()` / `PriorityQueue<>(Comparator.reverseOrder())` | `offer`, `poll`, `peek` — O(log n) |
| Hash map / set | `HashMap`, `HashSet` | `getOrDefault`, `merge`, `computeIfAbsent`, `add` returns boolean |
| Ordered map / set | `TreeMap`, `TreeSet` | `floorKey`, `ceilingKey`, `firstKey`, `pollFirst`, `subMap` |
| Insertion-ordered | `LinkedHashMap`, `LinkedHashSet` | LRU via access order |
| String building | `StringBuilder` | `append`, `insert`, `reverse`, `deleteCharAt`, `setCharAt` |
| Bit set | `long` masks, `BitSet` | `1L << i`, `Long.bitCount`, `BitSet.nextSetBit` |
| Big numbers | `BigInteger`, `BigDecimal` (Part 11 §6.8) | `add`, `multiply`, `mod`, `modPow` |

Details: Parts 35–44.

---

## 3. Everyday API Snippets

```java
// Arrays
int[] a = new int[n];
Arrays.fill(a, -1);
int[][] dp = new int[n][m];
for (int[] row : dp) Arrays.fill(row, -1);           // Arrays.fill(dp, -1) does NOT work for 2D
int[] b = Arrays.copyOfRange(a, l, r);                // [l, r)
Arrays.sort(a);                                       // primitives: dual-pivot quicksort
Arrays.sort(a, l, r);                                 // sort a sub-range
Integer[] boxed = Arrays.stream(a).boxed().toArray(Integer[]::new);
Arrays.sort(boxed, Collections.reverseOrder());
int sum = Arrays.stream(a).sum();                     // fine outside hot loops
int max = Arrays.stream(a).max().getAsInt();
int idx = Arrays.binarySearch(a, key);                // sorted; negative (-(insertion point) - 1) if absent

// Strings and chars
char[] cs = s.toCharArray();
int[] freq = new int[26];
for (char c : cs) freq[c - 'a']++;
String sorted = new String(cs);                        // after Arrays.sort(cs)
Character.isDigit(c); Character.isLetter(c); Character.isLetterOrDigit(c);
Character.toLowerCase(c); int digit = c - '0'; char ch = (char) ('a' + i);
String.valueOf(cs); String.join(",", list); s.substring(i, j); s.indexOf(t);
s.chars().filter(Character::isUpperCase).count();
StringBuilder sb = new StringBuilder();
sb.append(x).append(' '); sb.reverse(); sb.setLength(sb.length() - 1);

// Conversions
int x = Integer.parseInt(str);  long y = Long.parseLong(str);
String bin = Integer.toBinaryString(x); int fromBin = Integer.parseInt("1011", 2);
List<Integer> list = Arrays.stream(a).boxed().collect(Collectors.toList());   // mutable list
int[] back = list.stream().mapToInt(Integer::intValue).toArray();

// Math
// Math.max, Math.min, Math.abs, Math.floorMod(a, m), Math.floorDiv(a, b)
int safe = Math.addExact(a, b);                        // throws on overflow — useful while debugging
int ceil = (a + b - 1) / b;                            // ceil division for positive a, b
// Integer.MAX_VALUE, Long.MAX_VALUE, Integer.bitCount(x), Integer.highestOneBit(x),
// Integer.numberOfTrailingZeros(x), Long.numberOfLeadingZeros(x)
```

> **Not taught yet.** `Arrays.stream(...)`, `.boxed()`, `.collect(Collectors.toList())` and `s.chars()` are **streams** (Part 47). These snippets work as they are, so copy them freely; Part 47 explains how. For speed-critical loops, prefer the plain `for` loops from Part 7.


---

## 4. Java Pitfalls That Fail Test Cases

| Bug | Example | Fix |
|---|---|---|
| **`int` overflow** | `int mid = (lo + hi) / 2;` with large values; `a * b` for 10⁵ × 10⁵ | `lo + (hi - lo) / 2`; use `long`: `(long) a * b` (cast *before* multiplying) |
| **`Integer` compared with `==`** | `map.get(a) == map.get(b)` is false for values > 127 | `.equals(...)` or unbox to `int` |
| **`Long` key with `int` literal** | `Map<Long, …>.get(1)` → looks up an `Integer`, returns null | `get(1L)` |
| **`remove(int)` vs `remove(Object)`** | `list.remove(x)` with `int x` removes by index | `list.remove(Integer.valueOf(x))` |
| **Subtraction comparator** | `(p, q) -> p - q` overflows near `Integer.MIN_VALUE` | `Integer.compare(p, q)` |
| **Saving a mutable path** | `res.add(path)` in backtracking | `res.add(new ArrayList<>(path))` |
| **`Arrays.fill` on a 2D array** | `Arrays.fill(dp, -1)` compiles (boxing to `Object`) but throws `ArrayStoreException` | fill each row |
| **Shared row via `Collections.nCopies`/fill with object** | `Arrays.fill(rows, new int[m])` makes every row the same array | allocate each row |
| **String concatenation in loops** | `s += c` in a loop → O(n²) | `StringBuilder` |
| **Modulo of negatives** | `-7 % 3 == -1` | `Math.floorMod(-7, 3) == 2`, or `((x % m) + m) % m` |
| **Char arithmetic** | `'a' + 1` is an `int` (98) | `(char) ('a' + 1)` |
| **Recursion depth** | DFS on a 10⁵-node path → `StackOverflowError` | iterative stack, or run in a `Thread` with a large stack (below) |
| **Slow input** | `Scanner` with 10⁶ numbers | `BufferedReader` + `StringTokenizer` / `DataInputStream` (Part 13) |
| **Boxing in hot loops** | `HashMap<Integer, Integer>` for dense keys | `int[]` |
| **`Math.abs(Integer.MIN_VALUE)`** | is still negative | use `long` |
| **Floating-point equality** | `0.1 + 0.2 == 0.3` false | integers or tolerance (Part 10) |

### Deep recursion workaround (competitive programming)
```java
public static void main(String[] args) throws Exception {
    Thread t = new Thread(null, () -> { try { solve(); } catch (Exception e) { throw new RuntimeException(e); } },
                          "main", 1 << 27);      // 128 MB stack
    t.start();
    t.join();
}
```

---

## 5. Templates

### 5.1 Two pointers (sorted array, pair with target sum)
```java
int lo = 0, hi = a.length - 1;
while (lo < hi) {
    int s = a[lo] + a[hi];
    if (s == target) return new int[]{lo, hi};
    if (s < target) lo++; else hi--;
}
```

### 5.2 Sliding window (variable size: longest window satisfying a condition)
```java
int best = 0;
int[] count = new int[128];
for (int left = 0, right = 0, distinct = 0; right < s.length(); right++) {
    if (count[s.charAt(right)]++ == 0) distinct++;
    while (distinct > k) {                                  // shrink until valid
        if (--count[s.charAt(left++)] == 0) distinct--;
    }
    best = Math.max(best, right - left + 1);
}
```

### 5.3 Binary search (first index where `ok(i)` is true — lower bound)
```java
int lo = 0, hi = n;                // search in [lo, hi)
while (lo < hi) {
    int mid = lo + (hi - lo) / 2;
    if (ok(mid)) hi = mid; else lo = mid + 1;
}
return lo;                         // n if no index satisfies ok
```
**Binary search on the answer:** if "can we do it with capacity X?" is monotonic in X, binary-search X (Koko eating bananas, ship packages within D days, split array largest sum).

> **Try it yourself: templates become real methods.** The templates above are fragments meant to be pasted into a method. Here are three of them as complete, tested methods, plus a `main` that checks them on small inputs you can verify by hand:
>
> ```java
> import java.util.*;
>
> public class Templates {
>     // Two pointers: indexes of two numbers in a SORTED array that add up to target
>     static int[] pairWithSum(int[] a, int target) {
>         int lo = 0, hi = a.length - 1;
>         while (lo < hi) {
>             int s = a[lo] + a[hi];
>             if (s == target) return new int[]{lo, hi};
>             if (s < target) lo++; else hi--;
>         }
>         return new int[]{-1, -1};
>     }
>
>     // Sliding window: longest substring with at most k distinct characters
>     static int longestWithKDistinct(String s, int k) {
>         int best = 0;
>         int[] count = new int[128];
>         for (int left = 0, right = 0, distinct = 0; right < s.length(); right++) {
>             if (count[s.charAt(right)]++ == 0) distinct++;
>             while (distinct > k) {
>                 if (--count[s.charAt(left++)] == 0) distinct--;
>             }
>             best = Math.max(best, right - left + 1);
>         }
>         return best;
>     }
>
>     // Binary search (lower bound): first index with a[i] >= x
>     static int lowerBound(int[] a, int x) {
>         int lo = 0, hi = a.length;
>         while (lo < hi) {
>             int mid = lo + (hi - lo) / 2;
>             if (a[mid] >= x) hi = mid; else lo = mid + 1;
>         }
>         return lo;
>     }
>
>     public static void main(String[] args) {
>         int[] sorted = {1, 3, 4, 6, 8, 11};
>         System.out.println(Arrays.toString(pairWithSum(sorted, 10)));   // [2, 3]  (4 + 6)
>         System.out.println(longestWithKDistinct("eceba", 2));           // 3       ("ece")
>         System.out.println(longestWithKDistinct("aabbcc", 1));          // 2       ("aa")
>         System.out.println(lowerBound(sorted, 5));                      // 3       (6 is first >= 5)
>         System.out.println(lowerBound(sorted, 99));                     // 6       (none: returns length)
>     }
> }
> ```
>
> Trace `pairWithSum(sorted, 10)` on paper once: 1+11 is too big (move `hi`), 1+8 is too small (move `lo`), 3+8 is too big, 3+6 is too small, and 4+6 = 10 at indexes `[2, 3]`. Each step throws away one element for good, which is why the method is O(n). A small `main` like this, with answers you can check by hand, is the fastest way to catch an off-by-one before you submit.


### 5.4 Prefix sums and difference arrays
```java
long[] pre = new long[n + 1];
for (int i = 0; i < n; i++) pre[i + 1] = pre[i] + a[i];
long rangeSum = pre[r + 1] - pre[l];               // sum of a[l..r]

int[] diff = new int[n + 1];                        // add v to a[l..r] for many updates
diff[l] += v; diff[r + 1] -= v;                     // then prefix-sum diff to get final values
```

### 5.5 DFS / BFS on a grid
```java
static final int[][] DIRS = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};

int numIslands(char[][] g) {
    int rows = g.length, cols = g[0].length, count = 0;
    for (int r = 0; r < rows; r++)
        for (int c = 0; c < cols; c++)
            if (g[r][c] == '1') { count++; bfs(g, r, c); }
    return count;
}
void bfs(char[][] g, int sr, int sc) {
    Deque<int[]> q = new ArrayDeque<>();
    q.offer(new int[]{sr, sc});
    g[sr][sc] = '0';                                         // mark visited when enqueuing
    while (!q.isEmpty()) {
        int[] cur = q.poll();
        for (int[] d : DIRS) {
            int nr = cur[0] + d[0], nc = cur[1] + d[1];
            if (nr >= 0 && nr < g.length && nc >= 0 && nc < g[0].length && g[nr][nc] == '1') {
                g[nr][nc] = '0';
                q.offer(new int[]{nr, nc});
            }
        }
    }
}
```

### 5.6 Graph building
```java
List<List<Integer>> adj = new ArrayList<>();
for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
for (int[] e : edges) { adj.get(e[0]).add(e[1]); adj.get(e[1]).add(e[0]); }   // undirected

// Weighted: List<List<int[]>> with {neighbor, weight}
```

### 5.7 Topological sort (Kahn's algorithm) — also detects cycles
```java
int[] topo(int n, int[][] prereq) {             // edge: b → a for [a, b]
    List<List<Integer>> adj = new ArrayList<>();
    for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
    int[] indeg = new int[n];
    for (int[] p : prereq) { adj.get(p[1]).add(p[0]); indeg[p[0]]++; }
    Deque<Integer> q = new ArrayDeque<>();
    for (int i = 0; i < n; i++) if (indeg[i] == 0) q.offer(i);
    int[] order = new int[n]; int k = 0;
    while (!q.isEmpty()) {
        int u = q.poll(); order[k++] = u;
        for (int v : adj.get(u)) if (--indeg[v] == 0) q.offer(v);
    }
    return k == n ? order : new int[0];          // k < n ⇒ cycle
}
```

### 5.8 Union-Find (Disjoint Set Union)
```java
class DSU {
    private final int[] parent, size;
    DSU(int n) { parent = new int[n]; size = new int[n]; for (int i = 0; i < n; i++) { parent[i] = i; size[i] = 1; } }
    int find(int x) {
        while (parent[x] != x) { parent[x] = parent[parent[x]]; x = parent[x]; }   // path halving
        return x;
    }
    boolean union(int a, int b) {
        int ra = find(a), rb = find(b);
        if (ra == rb) return false;                       // already connected (cycle in undirected graph)
        if (size[ra] < size[rb]) { int t = ra; ra = rb; rb = t; }
        parent[rb] = ra; size[ra] += size[rb];            // union by size
        return true;
    }
}
```
Near-O(1) amortized per operation. Used for: connected components, Kruskal's MST, redundant connection, accounts merge.

### 5.9 Dijkstra
See Part 38 §6 (PriorityQueue with lazy deletion). For 0/1 edge weights, use a deque (0-1 BFS).

### 5.10 Backtracking (subsets / permutations / combinations)
```java
List<List<Integer>> subsets(int[] nums) {
    List<List<Integer>> res = new ArrayList<>();
    backtrack(nums, 0, new ArrayList<>(), res);
    return res;
}
void backtrack(int[] nums, int start, List<Integer> path, List<List<Integer>> res) {
    res.add(new ArrayList<>(path));                       // copy!
    for (int i = start; i < nums.length; i++) {
        if (i > start && nums[i] == nums[i - 1]) continue; // skip duplicates (with sorted input)
        path.add(nums[i]);
        backtrack(nums, i + 1, path, res);
        path.removeLast();                                // Java 21; else path.remove(path.size() - 1)
    }
}
```

### 5.11 Dynamic programming
```java
// Top-down with memo (use long/Long and a sentinel)
long[] memo = new long[n + 1];
Arrays.fill(memo, -1);
long ways(int i) {
    if (i <= 1) return 1;
    if (memo[i] != -1) return memo[i];
    return memo[i] = (ways(i - 1) + ways(i - 2)) % MOD;
}

// Bottom-up 0/1 knapsack with a 1D array (iterate capacity backwards)
int[] dp = new int[W + 1];
for (int i = 0; i < n; i++)
    for (int w = W; w >= wt[i]; w--)
        dp[w] = Math.max(dp[w], dp[w - wt[i]] + val[i]);

// LCS
int[][] L = new int[a.length() + 1][b.length() + 1];
for (int i = 1; i <= a.length(); i++)
    for (int j = 1; j <= b.length(); j++)
        L[i][j] = a.charAt(i - 1) == b.charAt(j - 1) ? L[i - 1][j - 1] + 1 : Math.max(L[i - 1][j], L[i][j - 1]);
```
Modular arithmetic: `static final int MOD = 1_000_000_007;` and reduce after every addition/multiplication, multiplying in `long`: `(int) ((long) x * y % MOD)`.

### 5.12 Trie
```java
class Trie {
    private final Trie[] next = new Trie[26];
    private boolean end;
    void insert(String w) {
        Trie node = this;
        for (char c : w.toCharArray()) {
            int i = c - 'a';
            if (node.next[i] == null) node.next[i] = new Trie();
            node = node.next[i];
        }
        node.end = true;
    }
    boolean search(String w) { Trie n = walk(w); return n != null && n.end; }
    boolean startsWith(String p) { return walk(p) != null; }
    private Trie walk(String s) {
        Trie node = this;
        for (char c : s.toCharArray()) { node = node.next[c - 'a']; if (node == null) return null; }
        return node;
    }
}
```

### 5.13 Bit manipulation
```java
(x >> i) & 1            // i-th bit
x | (1 << i)            // set bit
x & ~(1 << i)           // clear bit
x & (x - 1)             // drop lowest set bit; x is a power of two if x > 0 && (x & (x-1)) == 0
x & -x                  // lowest set bit
Integer.bitCount(x)     // popcount
for (int mask = 0; mask < (1 << n); mask++) { }          // all subsets of n items
for (int sub = mask; sub > 0; sub = (sub - 1) & mask) { } // all non-empty submasks
a ^ b ^ a == b          // XOR tricks (single number)
x >>> 1                 // unsigned shift (no sign extension)
```

### 5.14 Binary tree definitions and traversals
```java
class TreeNode { int val; TreeNode left, right; TreeNode(int v) { val = v; } }

int height(TreeNode n) { return n == null ? 0 : 1 + Math.max(height(n.left), height(n.right)); }

List<List<Integer>> levelOrder(TreeNode root) {
    List<List<Integer>> res = new ArrayList<>();
    if (root == null) return res;
    Deque<TreeNode> q = new ArrayDeque<>(List.of(root));
    while (!q.isEmpty()) {
        List<Integer> level = new ArrayList<>();
        for (int sz = q.size(); sz > 0; sz--) {
            TreeNode n = q.poll();
            level.add(n.val);
            if (n.left != null) q.offer(n.left);
            if (n.right != null) q.offer(n.right);
        }
        res.add(level);
    }
    return res;
}
```
Note: `ArrayDeque` rejects `null`, so don't enqueue null children (check first).

### 5.15 Fenwick tree (Binary Indexed Tree) — prefix sums with updates
```java
class Fenwick {                                   // 1-indexed; O(log n) per operation
    private final long[] t;
    Fenwick(int n) { t = new long[n + 1]; }
    void add(int i, long delta) { for (; i < t.length; i += i & -i) t[i] += delta; }   // a[i] += delta
    long sum(int i) { long s = 0; for (; i > 0; i -= i & -i) s += t[i]; return s; }    // a[1] + … + a[i]
    long sum(int l, int r) { return sum(r) - sum(l - 1); }                              // a[l..r]
}
```
`i & -i` isolates the lowest set bit (§5.13). Uses: range sums with point updates, counting inversions (iterate right to left, `sum(a[i] - 1)` then `add(a[i], 1)`, after coordinate compression), "how many values < x seen so far".

### 5.16 Segment tree — range query + point update (iterative)
```java
class MinSegTree {                                // any associative op: min, max, sum, gcd
    private final int n; private final int[] t;
    MinSegTree(int[] a) {
        n = a.length; t = new int[2 * n];
        System.arraycopy(a, 0, t, n, n);          // leaves at t[n .. 2n-1]
        for (int i = n - 1; i > 0; i--) t[i] = Math.min(t[2 * i], t[2 * i + 1]);
    }
    void set(int i, int v) {                      // a[i] = v
        for (t[i += n] = v; i > 1; i >>= 1) t[i >> 1] = Math.min(t[i], t[i ^ 1]);
    }
    int min(int l, int r) {                       // min of a[l, r)
        int res = Integer.MAX_VALUE;
        for (l += n, r += n; l < r; l >>= 1, r >>= 1) {
            if ((l & 1) == 1) res = Math.min(res, t[l++]);
            if ((r & 1) == 1) res = Math.min(res, t[--r]);
        }
        return res;
    }
}
```
O(n) build, O(log n) per query/update. Need **range updates** (add v to a[l..r]) too? Use the recursive version with lazy propagation, or a Fenwick tree over a difference array for range-add/point-query.

### 5.17 KMP — find a pattern in O(n + m)
```java
int[] prefixFunction(String s) {                  // pi[i] = longest proper prefix of s[0..i] that is also its suffix
    int[] pi = new int[s.length()];
    for (int i = 1; i < s.length(); i++) {
        int k = pi[i - 1];
        while (k > 0 && s.charAt(i) != s.charAt(k)) k = pi[k - 1];
        if (s.charAt(i) == s.charAt(k)) k++;
        pi[i] = k;
    }
    return pi;
}
List<Integer> kmpSearch(String text, String pat) {   // all start indexes of pat (non-empty) in text
    int[] pi = prefixFunction(pat);
    List<Integer> res = new ArrayList<>();
    for (int i = 0, k = 0; i < text.length(); i++) {
        while (k > 0 && text.charAt(i) != pat.charAt(k)) k = pi[k - 1];
        if (text.charAt(i) == pat.charAt(k)) k++;
        if (k == pat.length()) { res.add(i - k + 1); k = pi[k - 1]; }
    }
    return res;
}
```
`String.indexOf` is fine in practice; use KMP when the interviewer asks for a worst-case linear bound, or for problems built on the prefix function itself (shortest repeating unit, longest happy prefix).

### 5.18 Rolling hash — O(1) substring comparison after O(n) setup
```java
static final long MOD = 1_000_000_007L, BASE = 131;
long[] h, pw;
void build(String s) {
    int n = s.length();
    h = new long[n + 1]; pw = new long[n + 1]; pw[0] = 1;
    for (int i = 0; i < n; i++) {
        h[i + 1] = (h[i] * BASE + s.charAt(i)) % MOD;
        pw[i + 1] = pw[i] * BASE % MOD;
    }
}
long hash(int l, int r) { return ((h[r] - h[l] * pw[r - l]) % MOD + MOD) % MOD; }   // hash of s[l, r)
```
Products stay below MOD² ≈ 10¹⁸, which fits in a `long`. Equal hashes *probably* mean equal substrings: on a match, verify with `regionMatches`, or use two moduli (double hashing). On contest sites with anti-hash tests, pick `BASE` randomly at startup. Uses: Rabin–Karp, longest duplicate substring (with binary search on length), palindrome checks with a reversed-string hash.

### 5.19 Longest increasing subsequence in O(n log n)
```java
int lengthOfLIS(int[] nums) {
    int[] tails = new int[nums.length];           // tails[k] = smallest tail of an increasing subsequence of length k+1
    int len = 0;
    for (int x : nums) {
        int i = Arrays.binarySearch(tails, 0, len, x);
        if (i < 0) i = -(i + 1);                  // insertion point
        tails[i] = x;
        if (i == len) len++;
    }
    return len;
}
```
This is for *strictly* increasing subsequences; for non-decreasing, replace the binary search with an upper bound (first element > x). The O(n²) DP (`dp[i] = 1 + max dp[j] for j < i, a[j] < a[i]`) is the version to explain first.

### 5.20 Number theory essentials
```java
long gcd(long a, long b) { return b == 0 ? a : gcd(b, a % b); }
long lcm(long a, long b) { return a / gcd(a, b) * b; }         // divide first to avoid overflow

long modPow(long b, long e, long m) {             // b^e mod m in O(log e); m < ~3·10⁹ so products fit in long
    long r = 1; b %= m;
    while (e > 0) {
        if ((e & 1) == 1) r = r * b % m;
        b = b * b % m;
        e >>= 1;
    }
    return r;
}
long modInverse(long a, long p) { return modPow(a, p - 2, p); } // p prime (Fermat's little theorem)

boolean[] sieve(int n) {                          // composite[i] == false ⇒ i is prime (for i ≥ 2); O(n log log n)
    boolean[] composite = new boolean[n + 1];
    for (int i = 2; (long) i * i <= n; i++)
        if (!composite[i]) for (int j = i * i; j <= n; j += i) composite[j] = true;
    return composite;
}
```
nCr mod p: precompute factorials and inverse factorials up to n, then `fact[n] * invFact[r] % p * invFact[n - r] % p`. When the exact huge value is required instead of a modulus, use `BigInteger` (Part 11 §6.8).

---

## 6. Interview-Day Habits in Java

1. State the brute force and its complexity; then optimize. Say the data structure out loud ("a min-heap of size k").
2. Write helper methods with clear names; declare small `record`s for pairs if it helps readability (`record State(int node, int dist) {}`), but `int[]` is fine and faster.
3. Use `final` constants: `MOD`, `DIRS`, `INF = Integer.MAX_VALUE / 2` (halved so `INF + w` doesn't overflow).
4. Check edge cases: empty input, single element, all equal, negatives, `Integer.MIN_VALUE`/`MAX_VALUE`, duplicates, disconnected graphs.
5. Dry-run on a small example; then on the edge cases.
6. Know your complexity, including the `log` factors from `TreeMap`/`PriorityQueue` and the hidden O(n) of `String.substring` and `ArrayList.remove(0)`.

---

## 7. Interview Notes (Q&A)

**Q1: Why use `ArrayDeque` instead of `Stack` or `LinkedList` in DSA code?** Faster (no synchronization, no node allocation) and the recommended API.

**Q2: How do you avoid overflow when computing the midpoint?** `lo + (hi - lo) / 2` (or `(lo + hi) >>> 1`).

**Q3: How do you create a max-heap?** `new PriorityQueue<>(Comparator.reverseOrder())`.

**Q4: How do you sort a 2D array by the first column?** `Arrays.sort(arr, Comparator.comparingInt(x -> x[0]))`.

**Q5: Why might a Java solution TLE when the C++ one passes?** Slow I/O (`Scanner`), boxing in collections, string concatenation in loops, recursion overhead — switch to primitive arrays, `StringBuilder`, fast input.

**Q6: What's the cost of `s.substring(i, j)`?** O(j − i): it copies characters (since Java 7u6).

---

## 8. Quick Revision Summary
- Default structures: `int[]`, `ArrayList`, `ArrayDeque` (stack/queue), `PriorityQueue`, `HashMap`/`HashSet`, `TreeMap`/`TreeSet`, `StringBuilder`.
- Traps: overflow (`long`, `lo + (hi-lo)/2`), `Integer ==`, `remove(int)`, subtraction comparators, copying backtracking paths, recursion depth, slow `Scanner`.
- Templates: two pointers, sliding window, lower-bound binary search, prefix sums, BFS/DFS, topo sort, DSU, Dijkstra, backtracking, DP, trie, bit tricks.
- Advanced: Fenwick tree, segment tree, KMP, rolling hash, O(n log n) LIS, gcd/modPow/modInverse/sieve.

## 9. References
- *Competitive Programmer's Handbook* (Antti Laaksonen)
- *Introduction to Algorithms* (CLRS)
- LeetCode and Codeforces problem sets referenced by name above
