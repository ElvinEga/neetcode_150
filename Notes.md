---
tags:
  - leetcode
  - neetcode
  - study-notes
created: 2026-07-19
updated: 2026-07-19
---

# Leetcode Notes

Consolidated study notes from NeetCode YouTube clippings. Each problem includes the problem statement, key insight with LaTeX math, and code in Python, Go, Rust, and TypeScript.

Source: [[notes/Leetcode/Clippings/|Clippings/]] and [[notes/Leetcode/Index.md|Index.md]]

---

# NeetCode 150 Checklist

## Arrays and Hashing (1-9)

- [x] [[#Contains Duplicate — Leetcode 217|1. Contains Duplicate]] — $O(n)$ HashSet
- [x] [[#Valid Anagram — Leetcode 242|2. Valid Anagram]] — $O(n)$ HashMap count
- [x] [[#Two Sum — Leetcode 1|3. Two Sum]] — $O(n)$ complement HashMap
- [x] [[#Group Anagrams — Leetcode 49|4. Group Anagrams]] — $O(mn)$ char-count tuple key
- [x] [[#Top K Frequent Elements — Leetcode 347|5. Top K Frequent Elements]] — $O(n)$ bucket sort
- [x] [[#Product of Array Except Self — Leetcode 238|6. Product of Array Except Self]] — $O(n)$ prefix/postfix
- [x] [[#Valid Sudoku — Leetcode 36|7. Valid Sudoku]] — $O(1)$ HashSet per row/col/square
- [x] [[#Encode and Decode Strings — Leetcode 271|8. Encode and Decode Strings]] — $O(n)$ length-prefix
- [x] [[#Longest Consecutive Sequence — Leetcode 128|9. Longest Consecutive Sequence]] — $O(n)$ HashSet

## Two Pointers (10-14)

- [x] [[#Valid Palindrome — Leetcode 125|10. Valid Palindrome]] — $O(n)$ two pointers
- [x] [[#Two Sum II — Leetcode 167|11. Two Sum II]] — $O(n)$ sorted shrink
- [x] [[#3Sum — Leetcode 15|12. 3Sum]] — $O(n^2)$ sort + fix + two pointers
- [x] [[#Container with Most Water — Leetcode 11|13. Container with Most Water]] — $O(n)$ shrink smaller
- [x] [[#Trapping Rain Water — Leetcode 42|14. Trapping Rain Water]] — $O(n)$ two pointers

## Sliding Window (15-20)

- [x] [[#Best Time to Buy and Sell Stock — Leetcode 121|15. Best Time to Buy and Sell Stock]] — $O(n)$ track min
- [x] [[#Longest Substring Without Repeating Characters — Leetcode 3|16. Longest Substring Without Repeating Characters]] — $O(n)$ HashSet
- [x] [[#Longest Repeating Character Replacement — Leetcode 424|17. Longest Repeating Character Replacement]] — $O(n)$ window - maxf <= k
- [x] [[#Permutation in String — Leetcode 567|18. Permutation in String]] — $O(n)$ 26-char count arrays
- [x] [[#Minimum Window Substring — Leetcode 76|19. Minimum Window Substring]] — $O(n)$ have/need counts
- [x] [[#Sliding Window Maximum — Leetcode 239|20. Sliding Window Maximum]] — $O(n)$ monotonic deque

## Stack (21-27)

- [x] [[#Valid Parentheses — Leetcode 20|21. Valid Parentheses]] — $O(n)$ stack match
- [x] [[#Design Min Stack — Leetcode 155|22. Design Min Stack]] — $O(1)$ dual stack
- [x] [[#Evaluate Reverse Polish Notation — Leetcode 150|23. Evaluate Reverse Polish Notation]] — $O(n)$ stack eval
- [x] [[#Generate Parentheses — Leetcode 22|24. Generate Parentheses]] — $O(4^n/\sqrt{n})$ backtracking
- [x] [[#Daily Temperatures — Leetcode 739|25. Daily Temperatures]] — $O(n)$ monotonic stack
- [x] [[#Car Fleet — Leetcode 853|26. Car Fleet]] — $O(n\log n)$ sort + stack
- [x] [[#Largest Rectangle in Histogram — Leetcode 84|27. Largest Rectangle in Histogram]] — $O(n)$ monotonic stack

## Binary Search (28-34)

- [x] [[#Binary Search — Leetcode 704|28. Binary Search]] — $O(\log n)$
- [x] [[#Search a 2D Matrix — Leetcode 74|29. Search a 2D Matrix]] — $O(\log m + \log n)$
- [x] [[#Koko Eating Bananas — Leetcode 875|30. Koko Eating Bananas]] — $O(n \log m)$ binary search on answer
- [x] [[#Search in Rotated Sorted Array — Leetcode 33|31. Search in Rotated Sorted Array]] — $O(\log n)$ modified binary search
- [x] [[#Find Minimum in Rotated Sorted Array — Leetcode 153|32. Find Minimum in Rotated Sorted Array]] — $O(\log n)$ binary search
- [x] [[#Time Based Key-Value Store — Leetcode 981|33. Time Based Key-Value Store]] — $O(\log n)$ get, $O(1)$ set
- [x] [[#Median of Two Sorted Arrays — Leetcode 4|34. Median of Two Sorted Arrays]] — $O(\log \min(m,n))$ partition

## Linked List (35-45)

- [x] [[#Reverse Linked List — Leetcode 206|35. Reverse Linked List]] — $O(n)$ iterative
- [x] [[#Merge Two Sorted Lists — Leetcode 21|36. Merge Two Sorted Lists]] — $O(m+n)$ dummy head
- [x] [[#Reorder List — Leetcode 143|37. Reorder List]] — $O(n)$ mid + reverse + merge
- [x] [[#Remove Nth Node From End of List — Leetcode 19|38. Remove Nth Node From End of List]] — $O(L)$ two pointer gap
- [x] [[#Copy List with Random Pointer — Leetcode 138|39. Copy List with Random Pointer]] — $O(n)$ two-pass HashMap
- [x] [[#Add Two Numbers — Leetcode 2|40. Add Two Numbers]] — $O(\max(m,n))$ carry addition
- [x] [[#Linked List Cycle — Leetcode 141|41. Linked List Cycle]] — $O(n)$ Floyd's tortoise and hare
- [x] [[#Find the Duplicate Number — Leetcode 287|42. Find the Duplicate Number]] — $O(n)$ Floyd's cycle detection
- [x] [[#LRU Cache — Leetcode 146|43. LRU Cache]] — $O(1)$ HashMap + doubly linked list
- [x] [[#Merge K Sorted Lists — Leetcode 23|44. Merge K Sorted Lists]] — $O(N \log k)$ min heap
- [x] [[#Reverse Nodes in k-Group — Leetcode 25|45. Reverse Nodes in k-Group]] — $O(n)$ iterative reverse

## Trees (46-60)

- [x] [[#Invert Binary Tree — Leetcode 226|46. Invert Binary Tree]] — $O(n)$ recursive swap
- [x] [[#Maximum Depth of Binary Tree — Leetcode 104|47. Maximum Depth of Binary Tree]] — $O(n)$ recursive DFS
- [x] [[#Diameter of Binary Tree — Leetcode 543|48. Diameter of Binary Tree]] — $O(n)$ DFS returning height
- [x] [[#Balanced Binary Tree — Leetcode 110|49. Balanced Binary Tree]] — $O(n)$ bottom-up DFS
- [x] [[#Same Tree — Leetcode 100|50. Same Tree]] — $O(n)$ recursive compare
- [x] [[#Subtree of Another Tree — Leetcode 572|51. Subtree of Another Tree]] — $O(mn)$ DFS + same tree check
- [x] [[#Lowest Common Ancestor of a BST — Leetcode 235|52. Lowest Common Ancestor of a BST]] — $O(h)$ iterative BST search
- [x] [[#Binary Tree Level Order Traversal — Leetcode 102|53. Binary Tree Level Order Traversal]] — $O(n)$ BFS with queue
- [x] [[#Binary Tree Right Side View — Leetcode 199|54. Binary Tree Right Side View]] — $O(n)$ BFS, take last per level
- [x] [[#Count Good Nodes in Binary Tree — Leetcode 1448|55. Count Good Nodes in Binary Tree]] — $O(n)$ DFS with running max
- [x] [[#Validate Binary Search Tree — Leetcode 98|56. Validate Binary Search Tree]] — $O(n)$ DFS with valid range
- [x] [[#Kth Smallest Element in a BST — Leetcode 230|57. Kth Smallest Element in a BST]] — $O(n)$ in-order traversal
- [x] [[#Construct Binary Tree from Preorder and Inorder — Leetcode 105|58. Construct Binary Tree from Preorder and Inorder]] — $O(n)$ recursive divide
- [x] [[#Binary Tree Maximum Path Sum — Leetcode 124|59. Binary Tree Maximum Path Sum]] — $O(n)$ DFS returning max gain
- [x] [[#Serialize and Deserialize Binary Tree — Leetcode 297|60. Serialize and Deserialize Binary Tree]] — $O(n)$ preorder with null markers

## Tries (61-63)

- [x] [[#Implement Trie (Prefix Tree) — Leetcode 208|61. Implement Trie]] — $O(m)$ insert/search/startsWith
- [x] [[#Design Add and Search Words Data Structure — Leetcode 211|62. Design Add and Search Words Data Structure]] — $O(m)$ add, $O(26^m)$ search with wildcards
- [x] [[#Word Search II — Leetcode 212|63. Word Search II]] — $O(mn \cdot 4^L)$ Trie + backtracking DFS

## Heap / Priority Queue (64-70)

- [x] [[#Kth Largest Element in a Stream — Leetcode 703|64. Kth Largest Element in a Stream]] — $O(\log k)$ min heap of size k
- [x] [[#Last Stone Weight — Leetcode 1046|65. Last Stone Weight]] — $O(n \log n)$ max heap simulation
- [x] [[#K Closest Points to Origin — Leetcode 973|66. K Closest Points to Origin]] — $O(n + k \log n)$ min heap
- [x] [[#Kth Largest Element in an Array — Leetcode 215|67. Kth Largest Element in an Array]] — $O(n \log k)$ min heap of size k
- [x] [[#Task Scheduler — Leetcode 621|68. Task Scheduler]] — $O(n)$ greedy + max heap
- [x] [[#Design Twitter — Leetcode 355|69. Design Twitter]] — $O(1)$ post, $O(f \log 10)$ feed
- [x] [[#Find Median from Data Stream — Leetcode 295|70. Find Median from Data Stream]] — $O(\log n)$ add, $O(1)$ median

## Backtracking (71-79)

- [x] [[#Subsets — Leetcode 78|71. Subsets]] — $O(n \cdot 2^n)$ include/exclude
- [x] [[#Combination Sum — Leetcode 39|72. Combination Sum]] — $O(n^{t/m})$ backtracking with reuse
- [x] [[#Permutations — Leetcode 46|73. Permutations]] — $O(n \cdot n!)$ backtracking
- [x] [[#Subsets II — Leetcode 90|74. Subsets II]] — $O(n \cdot 2^n)$ skip duplicates
- [x] [[#Combination Sum II — Leetcode 40|75. Combination Sum II]] — $O(2^n)$ backtracking no reuse
- [x] [[#Word Search — Leetcode 79|76. Word Search]] — $O(mn \cdot 4^L)$ backtracking DFS
- [x] [[#Palindrome Partitioning — Leetcode 131|77. Palindrome Partitioning]] — $O(n \cdot 2^n)$ backtracking
- [x] [[#Letter Combinations of a Phone Number — Leetcode 17|78. Letter Combinations of a Phone Number]] — $O(4^n \cdot n)$ backtracking
- [x] [[#N-Queens — Leetcode 51|79. N-Queens]] — $O(n!)$ backtracking with sets

## Graphs (80-92)

- [x] [[#Number of Islands — Leetcode 200|80. Number of Islands]] — $O(mn)$ BFS/DFS grid
- [x] [[#Clone Graph — Leetcode 133|81. Clone Graph]] — $O(V+E)$ DFS + HashMap
- [x] [[#Max Area of Island — Leetcode 695|82. Max Area of Island]] — $O(mn)$ DFS returning area
- [x] [[#Pacific Atlantic Water Flow — Leetcode 417|83. Pacific Atlantic Water Flow]] — $O(mn)$ reverse DFS from borders
- [x] [[#Surrounded Regions — Leetcode 130|84. Surrounded Regions]] — $O(mn)$ border DFS + flip
- [x] [[#Rotting Oranges — Leetcode 994|85. Rotting Oranges]] — $O(mn)$ multi-source BFS
- [x] [[#Walls and Gates — Leetcode 286|86. Walls and Gates]] — $O(mn)$ multi-source BFS from gates
- [x] [[#Course Schedule — Leetcode 207|87. Course Schedule]] — $O(P+N)$ DFS cycle detection
- [x] [[#Course Schedule II — Leetcode 210|88. Course Schedule II]] — $O(P+N)$ topological sort
- [x] [[#Redundant Connection — Leetcode 684|89. Redundant Connection]] — $O(n \alpha(n))$ Union-Find
- [x] [[#Number of Connected Components — Leetcode 323|90. Number of Connected Components]] — $O(n+E)$ Union-Find
- [x] [[#Graph Valid Tree — Leetcode 261|91. Graph Valid Tree]] — $O(V+E)$ DFS connected + no cycle
- [x] [[#Word Ladder — Leetcode 127|92. Word Ladder]] — $O(NM^2)$ BFS with pattern adjacency

## Advanced Graph (93-98)

- [x] [[#Reconstruct Itinerary — Leetcode 332|93. Reconstruct Itinerary]] — $O(E^2)$ DFS + backtracking
- [x] [[#Min Cost to Connect All Points — Leetcode 1584|94. Min Cost to Connect All Points]] — $O(n^2 \log n)$ Prim's MST
- [x] [[#Network Delay Time — Leetcode 743|95. Network Delay Time]] — $O(E \log V)$ Dijkstra's
- [x] [[#Swim in Rising Water — Leetcode 778|96. Swim in Rising Water]] — $O(n^2 \log n)$ modified Dijkstra's
- [x] [[#Alien Dictionary — Leetcode 269|97. Alien Dictionary]] — $O(C)$ topological sort DFS
- [x] [[#Cheapest Flights Within K Stops — Leetcode 787|98. Cheapest Flights Within K Stops]] — $O(EK)$ Bellman-Ford

## 1-D Dynamic Programming (99-115)

- [x] [[#Climbing Stairs — Leetcode 70|99. Climbing Stairs]] — $O(n)$ Fibonacci pattern
- [x] [[#Min Cost Climbing Stairs — Leetcode 746|100. Min Cost Climbing Stairs]] — $O(n)$ right-to-left DP
- [x] [[#House Robber — Leetcode 198|101. House Robber]] — $O(n)$ two-variable DP
- [x] [[#House Robber II — Leetcode 213|102. House Robber II]] — $O(n)$ circular reduction
- [x] [[#Longest Palindromic Substring — Leetcode 5|103. Longest Palindromic Substring]] — $O(n^2)$ expand around center
- [x] [[#Palindromic Substrings — Leetcode 647|104. Palindromic Substrings]] — $O(n^2)$ expand around center
- [x] [[#Decode Ways — Leetcode 91|105. Decode Ways]] — $O(n)$ two-variable DP
- [x] [[#Coin Change — Leetcode 322|106. Coin Change]] — $O(n \times m)$ bottom-up DP
- [x] [[#Maximum Product Subarray — Leetcode 152|107. Maximum Product Subarray]] — $O(n)$ track min and max
- [x] [[#Word Break — Leetcode 139|108. Word Break]] — $O(n^2 \times m)$ bottom-up DP
- [x] [[#Longest Increasing Subsequence — Leetcode 300|109. Longest Increasing Subsequence]] — $O(n^2)$ bottom-up DP
- [x] [[#Unique Paths — Leetcode 62|110. Unique Paths]] — $O(m \times n)$ grid DP
- [x] [[#Longest Common Subsequence — Leetcode 1143|111. Longest Common Subsequence]] — $O(n \times m)$ 2D DP
- [x] [[#Best Time to Buy and Sell Stock with Cooldown — Leetcode 309|112. Best Time to Buy and Sell Stock with Cooldown]] — $O(n)$ state-based DP
- [x] [[#Target Sum — Leetcode 494|113. Target Sum]] — $O(n \times t)$ memoized DFS
- [x] [[#Partition Equal Subset Sum — Leetcode 416|114. Partition Equal Subset Sum]] — $O(n \times \text{target})$ subset sum
- [x] [[#Coin Change 2 — Leetcode 518|115. Coin Change 2]] — $O(n \times m)$ unbounded knapsack

## Multi-Dimensional DP (116-121)

- [x] [[#Interleaving Strings — Leetcode 97|116. Interleaving Strings]] — $O(mn)$ memoized DFS
- [x] [[#Longest Increasing Path in a Matrix — Leetcode 329|117. Longest Increasing Path in a Matrix]] — $O(mn)$ DFS + memo
- [x] [[#Distinct Subsequences — Leetcode 115|118. Distinct Subsequences]] — $O(mn)$ 2D DP
- [x] [[#Edit Distance — Leetcode 72|119. Edit Distance]] — $O(mn)$ 2D DP
- [x] [[#Burst Balloons — Leetcode 312|120. Burst Balloons]] — $O(n^3)$ interval DP
- [x] [[#Regular Expression Matching — Leetcode 10|121. Regular Expression Matching]] — $O(mn)$ 2D DP

## Greedy (122-129)

- [x] [[#Maximum Subarray — Leetcode 53|122. Maximum Subarray]] — $O(n)$ Kadane's
- [x] [[#Jump Game — Leetcode 55|123. Jump Game]] — $O(n)$ greedy reach
- [x] [[#Jump Game II — Leetcode 45|124. Jump Game II]] — $O(n)$ BFS greedy
- [x] [[#Gas Station — Leetcode 134|125. Gas Station]] — $O(n)$ net surplus
- [x] [[#Hand of Straights — Leetcode 846|126. Hand of Straights]] — $O(n \log n)$ min-heap
- [x] [[#Merge Triplets to Form Target Triplet — Leetcode 1899|127. Merge Triplets to Form Target Triplet]] — $O(n)$ filter + merge
- [x] [[#Partition Labels — Leetcode 763|128. Partition Labels]] — $O(n)$ last-index greedy
- [x] [[#Valid Parenthesis String — Leetcode 678|129. Valid Parenthesis String]] — $O(n)$ min-max range

## Intervals (130-135)

- [x] [[#Insert Interval — Leetcode 57|130. Insert Interval]] — $O(n)$ linear merge
- [x] [[#Merge Intervals — Leetcode 56|131. Merge Intervals]] — $O(n \log n)$ sort + merge
- [x] [[#Non-Overlapping Intervals — Leetcode 435|132. Non-Overlapping Intervals]] — $O(n \log n)$ sort + greedy
- [x] [[#Meeting Rooms — Leetcode 252|133. Meeting Rooms]] — $O(n \log n)$ sort + scan
- [x] [[#Meeting Rooms II — Leetcode 253|134. Meeting Rooms II]] — $O(n \log n)$ two-pointer sweep
- [x] [[#Minimum Interval to Include Each Query — Leetcode 1851|135. Minimum Interval to Include Each Query]] — $O(n \log n + q \log q)$ min-heap sweep

## Math and Geometry (136-143)

- [x] [[#Rotate Image — Leetcode 48|136. Rotate Image]] — $O(n^2)$ transpose + reverse
- [x] [[#Spiral Matrix — Leetcode 54|137. Spiral Matrix]] — $O(mn)$ four boundaries
- [x] [[#Set Matrix Zeroes — Leetcode 73|138. Set Matrix Zeroes]] — $O(mn)$ first row/col markers
- [x] [[#Happy Number — Leetcode 202|139. Happy Number]] — $O(\log n)$ HashSet or Floyd's
- [x] [[#Plus One — Leetcode 66|140. Plus One]] — $O(n)$ carry propagation
- [x] [[#Pow(x, n) — Leetcode 50|141. Pow(x, n)]] — $O(\log n)$ divide and conquer
- [x] [[#Multiply Strings — Leetcode 43|142. Multiply Strings]] — $O(mn)$ grade-school multiply
- [x] [[#Detect Squares — Leetcode 2013|143. Detect Squares]] — $O(n)$ HashMap diagonal

## Bit Manipulation (144-150)

- [x] [[#Single Number — Leetcode 136|144. Single Number]] — $O(n)$ XOR all
- [x] [[#Number of 1 Bits — Leetcode 191|145. Number of 1 Bits]] — $O(1)$ mod/shift or n & (n-1)
- [x] [[#Counting Bits — Leetcode 338|146. Counting Bits]] — $O(n)$ DP with offset
- [x] [[#Reverse Bits — Leetcode 190|147. Reverse Bits]] — $O(1)$ bit-by-bit
- [x] [[#Missing Number — Leetcode 268|148. Missing Number]] — $O(n)$ XOR or Gauss sum
- [x] [[#Sum of Two Integers — Leetcode 371|149. Sum of Two Integers]] — $O(1)$ XOR + AND carry
- [x] [[#Reverse Integer — Leetcode 7|150. Reverse Integer]] — $O(1)$ mod 10 + overflow check

---

# Arrays & Hashing

---

## Contains Duplicate — Leetcode 217

Given an integer array `nums`, return `true` if any value appears **more than once** in the array, otherwise return `false`.

### Approaches

**Approach 1 — Brute Force:**
Compare every pair. Time: $O(n^2)$, Space: $O(1)$.

**Approach 2 — Sorting:**
Sort first, then check adjacent pairs. Time: $O(n \log n)$, Space: $O(1)$.

**Approach 3 — HashSet (optimal):**
Insert each element into a set. If the element already exists, return `true`. Each insertion and lookup is $O(1)$ average, so overall:

$$
T(n) = O(n), \quad S(n) = O(n)
$$

### Code

```python
class Solution:
    def hasDuplicate(self, nums: list[int]) -> bool:
        hashset = set()
        for n in nums:
            if n in hashset:
                return True
            hashset.add(n)
        return False
```

```python
class Solution:
    def containsDuplicate(self, nums: list[int]) -> bool:
        return len(set(nums)) != len(nums)
```

```go
func containsDuplicate(nums []int) bool {
	if len(nums) <= 1 {
		return false
	}

	xm := make(map[int]struct{})

	for _, v := range nums {
		if _, ok := xm[v]; ok {
			return true
		}

		xm[v] = struct{}{}
	}

	return false
}
```

```rust
use std::collections::HashSet;

impl Solution {
    pub fn contains_duplicate(nums: Vec<i32>) -> bool {
        let mut map = HashSet::new();
        
        for &n in nums.iter(){

            if map.contains(&n){
                return true; 
            }
            
            map.insert(n);          
        };        
        
        false
    }
}
```

```typescript
function containsDuplicate(nums: number[]): boolean {
    const set = new Set();

    for (let i = 0; i < nums.length; i++) {
        if (set.has(nums[i])) return true;
        else set.add(nums[i]);
    }

    return false;
}
```

---

## Valid Anagram — Leetcode 242

Given two strings `s` and `t`, return `true` if `t` is an anagram of `s`, otherwise return `false`.

An **anagram** is a string that contains the exact same characters as another string, but the order of the characters can be different.

### Approaches

**Approach 1 — HashMap count:**
Count character frequencies in both strings using two hashmaps. Compare the maps.

$$
\text{For each } c \in s: \quad \text{countS}[c] += 1
$$
$$
\text{For each } c \in t: \quad \text{countT}[c] += 1
$$
$$
\text{Return } \text{countS} == \text{countT}
$$

Time: $O(n)$, Space: $O(n)$ where $n = \max(|s|, |t|)$.

**Approach 2 — Sorting (no extra space):**
Sort both strings and compare.

$$
\text{sorted}(s) == \text{sorted}(t) \implies \text{anagram}
$$

Time: $O(n \log n)$, Space: $O(1)$ (assuming in-place sort).

### Code

```python
class Solution:
    def isAnagram(self, s: str, t: str) -> bool:
        if len(s) != len(t):
            return False

        countS, countT = {}, {}

        for i in range(len(s)):
            countS[s[i]] = 1 + countS.get(s[i], 0)
            countT[t[i]] = 1 + countT.get(t[i], 0)
        return countS == countT
```

```python
class Solution:
    def isAnagram(self, s: str, t: str) -> bool:
        if len(s) != len(t):
            return False
        for idx in set(s):
            if s.count(idx) != t.count(idx):
                return False
        return True
```

```python
class Solution:
    def isAnagram(self, s: str, t: str) -> bool:
        return sorted(s) == sorted(t)
```


```go
func isAnagram(s string, t string) bool {
    if len(s) != len(t) {
        return false
    }
    
    var freq [26]int
    
    for idx := 0; idx < len(s); idx++ {
        freq[s[idx] - 'a']++
        freq[t[idx] - 'a']--
    }
    
    for idx := 0; idx < len(freq); idx++ {
        if freq[idx] != 0 {
            return false
        }
    }
    
    return true
}
```

```rust
use std::collections::HashMap;

impl Solution {
    pub fn is_anagram(s: String, t: String) -> bool {
        if (t.len() != s.len()){
            return false;
        }
        
        let mut map: HashMap<char, i64> = HashMap::new();
        
        for (a, b) in s.chars().zip(t.chars()){
            *map.entry(a).or_default() += 1;
            *map.entry(b).or_default() -= 1;
        }
        
        map.into_values().all(|cnt| cnt == 0)
    }
}
```

```typescript
function isAnagram(s: string, t: string) {
    if (s.length !== t.length) return false;

    let first: Array<string | null> = s.split('');
    const second = t.split('');

    for (let i = 0; i < second.length; i++) {
        const element = second[i];

        let found = first.indexOf(element);

        if (found !== -1) {
            first[found] = null;
        } else {
            return false;
        }
    }

    return true;
}
```

---

## Two Sum — Leetcode 1

Given an array of integers `nums` and an integer `target`, return the indices `i` and `j` such that `nums[i] + nums[j] == target` and `i != j`. Return the answer with the smaller index first.

### Approach — HashMap One-Pass

For each element `n`, the complement we need is:

$$
\text{diff} = \text{target} - n
$$

If `diff` is already in the hashmap, we found the pair. Otherwise, add the current element to the hashmap.

Each hashmap operation is $O(1)$, so:

$$
T(n) = O(n), \quad S(n) = O(n)
$$

### Code

```python
class Solution:
    def twoSum(self, nums: list[int], target: int) -> list[int]:
        prevMap = {}  # val -> index

        for i, n in enumerate(nums):
            diff = target - n
            if diff in prevMap:
                return [prevMap[diff], i]
            prevMap[n] = i
```

```go
func twoSum(nums []int, target int) []int {
	m := make(map[int]int)
	for idx, num := range nums {

		if val, found := m[target-num]; found {
			return []int{val, idx}
		}

		m[num] = idx
	}
	return nil
}
```

```rust
use std::collections::HashMap;

impl Solution {
    pub fn two_sum(nums: Vec<i32>, target: i32) -> Vec<i32> {
        let mut map = HashMap::new();
        
        for (i, n) in nums.into_iter().enumerate(){
            let diff = target - n;
            
            if let Some(&j) = map.get(&diff){
                return vec![i as i32, j as i32];
            }else{
                map.insert(n, i);
            }
        }
        
        unreachable!()
    }
}
```

```typescript
function twoSum(nums: number[], target: number): number[] {
    let hash: { [key: number]: number } = {};
    for (let i = 0; i < nums.length; i++) {
        let diff = target - nums[i];
        if (diff in hash) {
            return [hash[diff], i];
        } else {
            hash[nums[i]] = i;
        }
    }
}
```

---

## Group Anagrams — Leetcode 49

Given an array of strings `strs`, group all anagrams together into sub-lists. You may return the output in any order.

### Approach — Character Count as Key

Each string has characters from `a` to `z` (26 lowercase). For each string, count occurrences of each character and use the count tuple as a hashmap key.

$$
\text{key} = (\text{count of 'a'}, \text{count of 'b'}, \ldots, \text{count of 'z'})
$$

Two strings are anagrams if and only if their count tuples are identical.

$$
T(n) = O(m \cdot n), \quad S(n) = O(m \cdot n)
$$

where $m$ = number of strings, $n$ = average string length.

### Code

```python
class Solution:
    def groupAnagrams(self, strs: list[str]) -> list[list[str]]:
        result = collections.defaultdict(list)

        for s in strs:
            count = [0] * 26
            for c in s:
                count[ord(c) - ord("a")] += 1
            result[tuple(count)].append(s)
        return result.values()
```

```python
class Solution:
    def groupAnagrams(self, strs: list[str]) -> list[list[str]]:
        dict_anagrams = {}
        for item in strs:
            key = ''.join(sorted(item))
            if key in dict_anagrams:
                dict_anagrams[key].append(item)
            else:
                dict_anagrams[key] = [item]
        return list(dict_anagrams.values())
```

```go
package main

func groupAnagrams(strs []string) [][]string {
    anagramMap := make(map[[26]int][]string)
    for _, s := range strs {
        var count [26]int
        for _, c := range s {
            count[c - 'a']++
        }
        anagramMap[count] = append(anagramMap[count], s)
    }
    result := make([][]string, len(anagramMap))
    idx := 0
    for _, v := range anagramMap {
        result[idx] = v
        idx++
    }
    return result
}


```

```rust
use std::collections::HashMap;

impl Solution {
    pub fn group_anagrams(strs: Vec<String>) -> Vec<Vec<String>> {
        let mut map: HashMap<[u8; 26], Vec<String>> = HashMap::new();
        
        for s in strs{
            let mut key = [0_u8; 26];
    
            for c in s.chars(){
                key[c as usize - 'a' as usize] += 1;
            }
            
            if let Some(vals) = map.get_mut(&key){
                vals.push(s);
            }else{
                map.insert(key, vec![s]);
            }
        }
        
        map.into_values().collect()
    }
}
```

```typescript
function groupAnagrams(strs: string[]): string[][] {
    const hash: {
        [key: string]: string[];
    } = {};

    strs.forEach((item, index) => {
        let doesExist = false;
        Object.keys(hash).forEach((key) => {
            if (isAnagram(item, key)) {
                hash[key].push(item);
                doesExist = true;
            }
        });

        if (!doesExist) {
            hash[item] = [item];
        }
    });

    console.log(hash);

    return [...Object.keys(hash).map((k) => hash[k])];
}

console.log(groupAnagrams(['eat', 'ate', 'dog', 'pog']));

function isAnagram(s: string, t: string) {
    if (s.length !== t.length) return false;

    var first: Array<string | null> = s.split('');
    const second = t.split('');

    for (let i = 0; i < second.length; i++) {
        const element = second[i];

        let found = first.indexOf(element);

        if (found !== -1) {
            first[found] = null;
        } else {
            return false;
        }
    }

    return true;
}

// Solution using map with reduce
function groupAnagrams(strs: string[]): string[][] {
    const wordsMap = strs.reduce((map, str) => {
        const sortedChars = [...str].sort().join('');
        map[sortedChars] = (map[sortedChars] || []).concat(str);
        return map;
    }, {});

    return Object.values(wordsMap);
}
```

---

## Top K Frequent Elements — Leetcode 347

Given an integer array `nums` and an integer `k`, return the $k$ most frequent elements. You may return the answer in any order.

### Approach — Bucket Sort (Linear Time)

Count frequencies with a hashmap, then use **bucket sort** where the index is the frequency.

$$
\text{frequency}[n] = c \implies \text{bucket}[c] \text{ contains } n
$$

The bucket array size is $|nums| + 1$ because the maximum frequency of any element is $|nums|$.

Scan from highest frequency to lowest, collecting $k$ elements:

$$
T(n) = O(n), \quad S(n) = O(n)
$$

### Code

```python
class Solution:
    def topKFrequent(self, nums: list[int], k: int) -> list[int]:
        count = {}
        for n in nums:
            count[n] = count.get(n, 0) + 1

        freq = [[] for _ in range(len(nums) + 1)]
        for n, c in count.items():
            freq[c].append(n)

        res = []
        for i in range(len(freq) - 1, 0, -1):
            for n in freq[i]:
                res.append(n)
                if len(res) == k:
                    return res
```

```go
func topKFrequent(nums []int, k int) []int {
	var res []int
	countMap := make(map[int]int)
	countSliceLength := len(nums) + 1
	countSlice := make([][]int, countSliceLength)

	for _, num := range nums {
		countMap[num]++
	}

	for num, count := range countMap {
		countSlice[count] = append(countSlice[count], num)
	}

	for i := countSliceLength - 1; len(res) != k; i-- {
		res = append(res, countSlice[i]...)
	}

	return res
}
```

```rust
use std::collections::HashMap;
use std::cmp::Ordering;

impl Solution {
    pub fn top_k_frequent(nums: Vec<i32>, k: i32) -> Vec<i32> {
        let mut map: HashMap<i32, i32> = HashMap::new();
        
        for n in nums{
            *map.entry(n).and_modify(|val| *val+=1).or_default();
        }
        
        let mut freq: Vec<(i32, i32)> = map.into_iter().collect();

        let res = match (k as usize).cmp(&freq.len()){
            Ordering::Equal => &freq,
            _ => quick_select(&mut freq, k),
        };
        
        res.into_iter()
        .map(|&n| n.0)
        .collect()
    }
}

pub fn quick_select(slice: &mut [(i32, i32)], k: i32) -> &[(i32, i32)]{
    let (mut pivot, mut i, mut j) = (0, 1, 1);
    
    for index in 1..slice.len(){
        if slice[index].1 >= slice[pivot].1{
            slice.swap(index, j);
        }else{
            slice.swap(index, i);
            i+=1;
        }
        j+=1;
    }
    
    slice.swap(pivot, i - 1);
    pivot = i - 1;
    
    let larger_items = (j - pivot) as i32;
    
    match larger_items.cmp(&k) {
        Ordering::Less => quick_select(&mut slice[0..j], k),
        Ordering::Greater => quick_select(&mut slice[pivot + 1..j], k),
        Ordering::Equal => &slice[pivot..j],
    }
}
```

```typescript
function topKFrequent(nums: number[], k: number): number[] | undefined {
    const hash: {
        [key: number]: number;
    } = {};

    const freq: number[][] = Array.apply(null, Array(nums.length + 1)).map(
        () => [],
    );

    nums.forEach((item) => {
        if (hash[item]) {
            hash[item]++;
        } else {
            hash[item] = 1;
        }
    });

    Object.keys(hash).forEach((item) => {
        const key = Number(item);
        const value = hash[item];
        freq[value].push(key);
    });

    const res: number[] = [];

    for (let i = freq.length - 1; i >= 0; i--) {
        const element = freq[i];
        for (let j = 0; j < element.length; j++) {
            const second = element[j];
            res.push(Number(second));
            if (res.length == k) {
                return res;
            }
        }
    }
}

function topKFrequentNLogN(nums: number[], k: number): number[] {
    const map = nums.reduce((acc, num) => {
        const currentNumber = acc[String(num)];
        acc[num] = currentNumber ? currentNumber + 1 : 1;
        return acc;
    }, {});

    return Object.entries(map)
        .sort(
            ([, countA], [, countB]) => (countB as number) - (countA as number),
        )
        .slice(0, k)
        .map(([num]) => +num);
}
```

---

## Product of Array Except Self — Leetcode 238

Given an integer array `nums`, return an array `answer` such that `answer[i]` is equal to the product of all elements of `nums` except `nums[i]`. Must run in $O(n)$ time without using division.

### Approach — Prefix and Postfix Products

For each position $i$:

$$
\text{answer}[i] = \underbrace{\prod_{j=0}^{i-1} \text{nums}[j]}_{\text{prefix}} \times \underbrace{\prod_{j=i+1}^{n-1} \text{nums}[j]}_{\text{postfix}}
$$

Compute prefix products left-to-right, then multiply by postfix products right-to-left:

$$
T(n) = O(n), \quad S(n) = O(1)
$$

### Code

```python
class Solution:
    def productExceptSelf(self, nums: list[int]) -> list[int]:
        res = [1] * (len(nums))

        for i in range(1, len(nums)):
            res[i] = res[i-1] * nums[i-1]

        postfix = 1
        for i in range(len(nums) - 1, -1, -1):
            res[i] *= postfix
            postfix *= nums[i]
        return res
```

```go
func productExceptSelf(nums []int) []int {
	res := make([]int, len(nums))

	prefix := 1
	for i, num := range nums {
		res[i] = prefix
		prefix *= num
	}

	postfix := 1
	for i := len(nums) - 1; i >= 0; i-- {
		res[i] *= postfix
		postfix *= nums[i]
	}
	return res
}
```

```rust
impl Solution {
    pub fn product_except_self(mut nums: Vec<i32>) -> Vec<i32> {
        let mut res = vec![1; nums.len()];
        
        for i in (1..nums.len()){
            res[i] = nums[i - 1] * res[i - 1];
        }

        let mut right = 1;

        for (i, n) in res.iter_mut().enumerate().rev(){
            *n = *n * right;
            right *= nums[i];
        }
        
        res
    }
}
```

```typescript
function productExceptSelf(nums: number[]): number[] {
    const array: Array<number> = [];
    let product: number = 1;

    for (let idx = 0; idx < nums.length; idx++) {
        array[idx] = product;
        product *= nums[idx];
    }

    product = 1;

    for (let idx = nums.length - 1; idx >= 0; idx--) {
        array[idx] *= product;
        product *= nums[idx];
    }

    return array;
}
```

---

## Valid Sudoku — Leetcode 36

You are given a $9 \times 9$ Sudoku board. Return `true` if the board is valid, `false` otherwise. A board is valid if:

1. Each row contains digits `1-9` without duplicates.
2. Each column contains digits `1-9` without duplicates.
3. Each of the nine $3 \times 3$ sub-boxes contains digits `1-9` without duplicates.

### Approach — HashSets for Rows, Columns, and Squares

Use three hashmaps of hashsets: one for rows, one for columns, one for $3 \times 3$ squares.

For a cell at $(r, c)$, the sub-square key is:

$$
\text{key} = \left(\lfloor r / 3 \rfloor, \lfloor c / 3 \rfloor\right)
$$

This maps each cell to one of the 9 sub-squares.

$$
T(n) = O(9^2) = O(1), \quad S(n) = O(9^2) = O(1)
$$

### Code

```python
class Solution:
    def isValidSudoku(self, board: list[list[str]]) -> bool:
        cols = collections.defaultdict(set)
        rows = collections.defaultdict(set)
        squares = collections.defaultdict(set)

        for r in range(9):
            for c in range(9):
                if board[r][c] == ".":
                    continue
                if (
                    board[r][c] in rows[r]
                    or board[r][c] in cols[c]
                    or board[r][c] in squares[(r // 3, c // 3)]
                ):
                    return False
                cols[c].add(board[r][c])
                rows[r].add(board[r][c])
                squares[(r // 3, c // 3)].add(board[r][c])

        return True
```

```go
func isValidSudoku(board [][]byte) bool {
	rows := [9][9]bool{}
	cols := [9][9]bool{}
	squares := [9][9]bool{}

	for r := range 9 {
		for c := range 9 {
			if board[r][c] == '.' {
				continue
			}

			value := board[r][c] - '1'
			s := r/3*3 + c/3
			if rows[r][value] || cols[c][value] || squares[s][value] {
				return false
			}

			rows[r][value] = true
			cols[c][value] = true
			squares[s][value] = true
		}
	}

	return true
}
```

```rust
use std::collections::HashSet;


impl Solution {
    pub fn is_valid_sudoku(board: Vec<Vec<char>>) -> bool {
        
       let mut row: HashSet<char> = HashSet::new();
       let mut col: HashSet<char> = HashSet::new();
       let mut bx : HashSet<char> = HashSet::new();
        
        for i in 0..9{
            for j in 0..9{
                let r = board[i][j];
                let c = board[j][i];
                let b = board[i / 3 * 3 + j / 3][i % 3 * 3 + j % 3];
                
                if r != '.'{
                    if !row.insert(r){
                        return false;
                    }
                }
                
                if c != '.'{
                    if !col.insert(c){
                        return false;
                    }
                }
                
                if b != '.'{
                    if !bx.insert(b){
                        return false;
                    }
                }
            }
            
            row.clear();
            col.clear();
            bx.clear();
        }
        
        true
    }
}
```

```typescript
function isValidSudoku(board: string[][]): boolean {
    const rows = {};
    const cols = {};
    const squares = {};

    for (let r = 0; r < 9; r++) {
        for (let c = 0; c < 9; c++) {
            const num = board[r][c];

            if (num === '.') {
                continue;
            }

            const grid = `${Math.floor(r / 3)}${Math.floor(c / 3)}`;

            if (!cols[c]) {
                cols[c] = new Set();
            }
            if (!rows[r]) {
                rows[r] = new Set();
            }
            if (!squares[grid]) {
                squares[grid] = new Set();
            }

            if (
                rows[r].has(num) ||
                cols[c].has(num) ||
                squares[grid].has(num)
            ) {
                return false;
            }

            cols[c].add(num);
            rows[r].add(num);
            squares[grid].add(num);
        }
    }

    return true;
}
```

---

## Encode and Decode Strings — Leetcode 271

Design an algorithm to encode a list of strings to a single string, and decode it back to the original list.

### Approach — Length-Prefix Encoding

Encode each string as:

$$
\text{encoded} = \text{len}(s) + \texttt{\#} + s
$$

The `#` delimiter separates the length from the string content. During decode, read the integer, skip the delimiter, then read exactly that many characters.

$$
\text{Encode: } \texttt{"4\#neet5\#code"} \leftarrow \texttt{["neet","code"]}
$$

$$
T(n) = O(n), \quad S(n) = O(n)
$$

where $n$ is the total number of characters.

### Code

```python
class Solution:
    def encode(self, strs: list[str]) -> str:
        res = ""
        for s in strs:
            res += str(len(s)) + "#" + s
        return res

    def decode(self, s: str) -> list[str]:
        res = []
        i = 0

        while i < len(s):
            j = i
            while s[j] != '#':
                j += 1
            length = int(s[i:j])
            i = j + 1
            j = i + length
            res.append(s[i:j])
            i = j

        return res
```

```go
import (
	"strings"
	"strconv"
)

type Codec struct {
	b strings.Builder
}

// Encodes a list of strings to a single string.
func (codec *Codec) Encode(strs []string) string {
	defer codec.b.Reset()

	for _, word := range strs {
		codec.b.WriteString(strconv.Itoa(len(word)))
		codec.b.WriteRune('|')
		codec.b.WriteString(word)
	}

	return codec.b.String()
}

// Decodes a single string to a list of strings.
func (codec *Codec) Decode(strs string) []string {
	var words []string

	for i := 0; i < len(strs);  {
		lenStart := i
		lenEnd := i

		for strs[lenEnd] != '|' {
			lenEnd++
		}

		var l int
		dec := 1

		for j := lenEnd - 1; j >= lenStart; j-- {
			l += (int(strs[j]) - 48) * dec
			dec *= 10
		}

		start := lenEnd + 1
		end := start + l

		words = append(words, string(strs[start:end]))

		i = end
	}

	return words
}

// Your Codec object will be instantiated and called as such:
// var codec Codec
// codec.Decode(codec.Encode(strs));
```

```rust
struct Codec {}

impl Codec {
    fn new() -> Self {
        Self {}
    }
	
    fn encode(&self, strs: Vec<String>) -> String {
        let mut store = String::new();
        
        for s in strs{
            let len = s.len() as u8;
            
            store.push(len as char);
            store.push_str(&s);
        }
        
        store
    }
	
    fn decode(&self, s: String) -> Vec<String> {
        let s: Vec<char> = s.chars().collect();
        let mut i = 0;
        
        let mut res = vec![];
        while i < s.len(){
            let len = s[i] as u8 as usize;
            i+=1;
            
            let j = i + len;
            
            if j <= s.len(){
                let slice = &s[i..i + len];
                res.push(slice.into_iter().collect::<String>());
            }
          
            i+=len;
        }
        
        res
    }
}
```

```typescript
function encode(strs: string[]): string {
    return strs.map((str) => `${str.length}#${str}`).join('');
}

function decode(str: string): string[] {
    let decodedWords: string[] = [];
    let i = 0;

    while (i < str.length) {
        let j: number = i;
        while (str[j] !== '#') {
            j++;
        }
        let len: number = parseInt(str.slice(i, j), 10);
        decodedWords.push(str.slice(j + 1, j + 1 + len));
        i = j + 1 + len;
    }
    return decodedWords;
}

export {};
```

---

## Longest Consecutive Sequence — Leetcode 128

Given an unsorted array of integers `nums`, return the length of the longest consecutive elements sequence. Must run in $O(n)$ time.

### Approach — HashSet Start-of-Sequence Detection

Convert `nums` to a set. For each number $n$, check if it is the **start** of a sequence:

$$
n - 1 \notin \text{numSet} \implies n \text{ is a sequence start}
$$

Then expand: check $n+1, n+2, \ldots$ until the sequence ends. Each element is visited at most twice (once as a candidate start, once during expansion).

$$
T(n) = O(n), \quad S(n) = O(n)
$$

### Code

```python
class Solution:
    def longestConsecutive(self, nums: list[int]) -> int:
        numSet = set(nums)
        longest = 0

        for n in numSet:
            if (n - 1) not in numSet:
                length = 1
                while (n + length) in numSet:
                    length += 1
                longest = max(length, longest)
        return longest
```

```go
func longestConsecutive(nums []int) int {
	set := make(map[int]bool)
	longest := 0

	for _, n := range nums {
		set[n] = true
	}

	for _, n := range nums {
		if !set[n - 1] {
			length := 1
			for set[n + length] {
				length++
			}
			longest = max(length, longest)
		}
	}

	return longest
}
```

```rust
use std::{
    collections::HashSet,
    iter::FromIterator,
};

impl Solution {
    pub fn longest_consecutive(nums: Vec<i32>) -> i32 {
        let mut set : HashSet<i32> = HashSet::from_iter(nums.into_iter());
        
        let mut max_cnt = 0;
        
        for n in &set{
            if !set.contains(&(n-1)){
                let mut next = n + 1;
                let mut cnt = 1;
                while set.contains(&next){
                    cnt +=1;
                    next+=1;
                }
                
                max_cnt = max_cnt.max(cnt);
            }
        }

        max_cnt
    }
}
```

```typescript
function longestConsecutive(nums: number[]): number {
    const number = new Set(nums);
    let longest = 0;

    for (const n of nums) {
        if (!number.has(n - 1)) {
            let length = 0;
            while (number.has(n + length)) {
                length += 1;
            }
            longest = Math.max(length, longest);
        }
    }

    return longest;
}
```

---

# Two Pointers

---

## Valid Palindrome — Leetcode 125

A phrase is a **palindrome** if, after converting all uppercase letters into lowercase and removing all non-alphanumeric characters, it reads the same forward and backward.

### Approaches

**Approach 1 — Filter + Reverse:**
Build a filtered string with only alphanumeric characters (lowercased), then check if it equals its reverse.

Time: $O(n)$, Space: $O(n)$.

**Approach 2 — Two Pointers (optimal):**
Use left and right pointers. Skip non-alphanumeric characters, then compare. Move inward until pointers cross.

$$
T(n) = O(n), \quad S(n) = O(1)
$$

ASCII ranges for alphanumeric detection:

$$
\text{uppercase}: [65, 90], \quad \text{lowercase}: [97, 122], \quad \text{digits}: [48, 57]
$$

### Code

```python
class Solution:
    def isPalindrome(self, s: str) -> bool:
        new = ''
        for a in s:
            if a.isalpha() or a.isdigit():
                new += a.lower()
        return (new == new[::-1])
```

```python
class Solution:
    def isPalindrome(self, s: str) -> bool:
        l, r = 0, len(s) - 1
        while l < r:
            while l < r and not s[l].isalnum():
                l += 1
            while l < r and not s[r].isalnum():
                r -= 1
            if s[l].lower() != s[r].lower():
                return False
            l += 1
            r -= 1
        return True
```

```go
func isPalindrome(s string) bool {
	i := 0
	j := len(s) - 1
	arr := []rune(s)

	for i < j {
		left := unicode.ToLower(arr[i])
		right := unicode.ToLower(arr[j])

		if !isLetterOrDigit(left) {
			i++
			continue
		}

		if !isLetterOrDigit(right) {
			j--
			continue
		}

		if left != right {
			return false
		}

		i++
		j--
	}

	return true
}

func isLetterOrDigit(s rune) bool {
	return unicode.IsLetter(s) || unicode.IsDigit(s)
}
```

```rust
impl Solution {
    pub fn is_palindrome(s: String) -> bool {
        let s: Vec<char> = s.chars()
            .filter(|c| c.is_alphanumeric())
            .map(|c| c.to_lowercase().next().unwrap())
            .collect();
        
        let len = s.len();
        
        for i in 0..(len/2){
            if s[i] != s[len - i - 1]{
                return false
            }
        }

        true
    }
}
```

```typescript
function isPalindrome(s: string): boolean {
    const array = s
        .toLowerCase()
        .replace(/[^A-Za-z0-9]/g, '')
        .replace(/\s/g, '')
        .split('');

    for (let i = 0; i < array.length; i++) {
        const first = array[i];
        const second = array[array.length - 1 - i];

        if (first !== second) {
            return false;
        }
    }
    return true;
}
```

---

## Two Sum II — Leetcode 167

Given a **sorted** array of integers `numbers` and a `target`, return the indices (1-based) of the two numbers that add up to the target.

### Approach — Two Pointers on Sorted Array

Since the array is sorted, use left and right pointers:

$$
\text{sum} = \text{numbers}[l] + \text{numbers}[r]
$$

- If $\text{sum} > \text{target}$: move $r$ left (decrease sum)
- If $\text{sum} < \text{target}$: move $l$ right (increase sum)
- If $\text{sum} = \text{target}$: return $[l+1, r+1]$ (1-based)

$$
T(n) = O(n), \quad S(n) = O(1)
$$

### Code

```python
class Solution:
    def twoSum(self, numbers: list[int], target: int) -> list[int]:
        l, r = 0, len(numbers) - 1

        while l < r:
            curSum = numbers[l] + numbers[r]
            if curSum > target:
                r -= 1
            elif curSum < target:
                l += 1
            else:
                return [l + 1, r + 1]
```

```go
func twoSum(numbers []int, target int) []int {
    p1 := 0
    p2 := len(numbers) - 1
    
    for p1 < p2 {
        n := numbers[p1] + numbers[p2]
        if n == target {
            return []int{p1 + 1, p2 + 1}
        }
        
        if n > target {
            p2--
        }else{
            p1++
        }
    }
    
    return []int{0,0}
}
```

```rust
use std::cmp::Ordering::{Equal, Greater, Less};

impl Solution {
    pub fn two_sum(numbers: Vec<i32>, target: i32) -> Vec<i32> {
        let (mut l, mut r) = (0, numbers.len() - 1);
        while l < r {
            match (numbers[l] + numbers[r]).cmp(&target) {
                Less => l += 1,
                Greater => r -= 1,
                Equal => return vec![l as i32 + 1, r as i32 + 1],
            }
        }
        unreachable!("Test did not follow the constraints!")
    }
}
```

```typescript
function twoSum(numbers: number[], target: number): number[] {
    let L = 0;
    let R = numbers.length - 1;

    while (numbers[L] + numbers[R] !== target) {
        if (numbers[L] + numbers[R] > target) {
            R = R - 1;
        } else if (numbers[L] + numbers[R] < target) {
            L = L + 1;
        }
    }

    return [L + 1, R + 1];
}
```

---

## 3Sum — Leetcode 15

Given an integer array `nums`, return all unique triplets `[nums[i], nums[j], nums[k]]` such that `i != j`, `i != k`, `j != k`, and `nums[i] + nums[j] + nums[k] == 0`.

### Approach — Sort + Fix One + Two Pointers

Sort the array first. For each element $a = \text{nums}[i]$, solve Two Sum II on the remaining subarray:

$$
\text{nums}[i] + \text{nums}[l] + \text{nums}[r] = 0
$$

Skip duplicate values of $a$ to avoid duplicate triplets. Also skip duplicates of $l$ and $r$ after finding a valid triplet.

$$
T(n) = O(n^2), \quad S(n) = O(1) \text{ or } O(n) \text{ (depends on sort)}
$$

### Code

```python
class Solution:
    def threeSum(self, nums: list[int]) -> list[list[int]]:
        nums.sort()
        res = []

        for i, a in enumerate(nums):
            if a > 0:
                break
            if i > 0 and a == nums[i - 1]:
                continue

            l, r = i + 1, len(nums) - 1
            while l < r:
                threeSum = a + nums[l] + nums[r]
                if threeSum > 0:
                    r -= 1
                elif threeSum < 0:
                    l += 1
                else:
                    res.append([a, nums[l], nums[r]])
                    l += 1
                    r -= 1
                    while l < r and nums[l] == nums[l - 1]:
                        l += 1
        return res
```

```go
func threeSum(nums []int) [][]int {
	n := len(nums)

	// Sort the given array
	sort.Ints(nums)

	var result [][]int
	for num1Idx := 0; num1Idx < n-2; num1Idx++ {
		// Skip all duplicates from left
		// num1Idx>0 ensures this check is made only from 2nd element onwards
		if num1Idx > 0 && nums[num1Idx] == nums[num1Idx-1] {
			continue
		}

		num2Idx := num1Idx + 1
		num3Idx := n - 1
		for num2Idx < num3Idx {
			sum := nums[num2Idx] + nums[num3Idx] + nums[num1Idx]
			if sum == 0 {
				// Add triplet to result
				result = append(result, []int{nums[num1Idx], nums[num2Idx], nums[num3Idx]})
				num2Idx++
				num3Idx--

				// Skip all duplicates from right
				for num2Idx < num3Idx && nums[num3Idx] == nums[num3Idx+1] {
					num3Idx--
				}
				// Skip all duplicates from left
				for num2Idx < num3Idx && nums[num2Idx] == nums[num2Idx-1] {
					num2Idx++
				}
			} else if sum > 0 {
				// Decrement num3Idx to reduce sum value
				num3Idx--
			} else {
				// Increment num2Idx to increase sum value
				num2Idx++
			}
		}
	}
	return result
}
```

```rust
use std::cmp::Ordering::{Equal, Greater, Less};

impl Solution {
    pub fn three_sum(mut numbers: Vec<i32>) -> Vec<Vec<i32>> {
        numbers.sort_unstable();

        let mut ans: Vec<Vec<i32>> = Vec::new();

        for i in 0..numbers.len() {
            if i > 0 && numbers[i] == numbers[i - 1] {
                continue;
            }

            let (mut l, mut r) = (i + 1, numbers.len() - 1);

            while l < r {
                match (numbers[i] + numbers[l] + numbers[r]).cmp(&0) {
                    Less => l += 1,
                    Greater => r -= 1,
                    Equal => {
                        ans.push(vec![numbers[i], numbers[l], numbers[r]]);
                        l += 1;
                        while numbers[l] == numbers[l - 1] && l < r {
                            l += 1;
                        }
                        r -= 1;
                        while numbers[r] == numbers[r + 1] && l < r {
                            r -= 1;
                        }
                    }
                }
            }
        }

        ans
    }
}





 

  
 

 
 
 

 

  
 
 



  
  
```

```typescript
function threeSum(nums: number[]): number[][] {
    const res: number[][] = [];
    nums = nums.sort((a, b) => a - b);

    for (let i = 0; i < nums.length; i++) {
        if (i > 0 && nums[i] == nums[i - 1]) {
            continue;
        }

        let l = i + 1;
        let r = nums.length - 1;
        while (l < r) {
            let sum = nums[i] + nums[l] + nums[r];

            if (sum > 0) {
                r -= 1;
            } else if (sum < 0) {
                l += 1;
            } else {
                res.push([nums[i], nums[l], nums[r]]);
                l += 1;
                while (nums[l] == nums[l - 1] && l < r) {
                    l += 1;
                }
            }
        }
    }
    return res;
}
```

---

## Trapping Rain Water — Leetcode 42

Given $n$ non-negative integers representing an elevation map, compute how much water it can trap after raining.

### Approach — Two Pointers (O(1) Memory)

For each position $i$, the water trapped is:

$$
\text{water}[i] = \max(0, \min(\text{maxLeft}[i], \text{maxRight}[i]) - \text{height}[i])
$$

Instead of precomputing arrays, use two pointers tracking `maxLeft` and `maxRight`. Always process the side with the smaller max — that side's bottleneck is determined.

$$
T(n) = O(n), \quad S(n) = O(1)
$$

### Code

```python
class Solution:
    def trap(self, height: list[int]) -> int:
        if not height:
            return 0

        l, r = 0, len(height) - 1
        maxLeft, maxRight = height[l], height[r]
        res = 0

        while l < r:
            if maxLeft < maxRight:
                l += 1
                maxLeft = max(maxLeft, height[l])
                res += maxLeft - height[l]
            else:
                r -= 1
                maxRight = max(maxRight, height[r])
                res += maxRight - height[r]
        return res
```

```go
func trap(height []int) int {
    if height == nil {
        return 0
    }
    
    left, right := 0, len(height) - 1
    leftMax, rightMax := height[left], height[right]
    res := 0
    
    for left < right {
        if leftMax < rightMax {
            left += 1
            leftMax = max(leftMax, height[left])
            res += leftMax - height[left]
        } else {
            right -= 1
            rightMax = max(rightMax, height[right])
            res += rightMax - height[right]
        }
    }
    return res
}

// Golang does not have a built-in max for integers
func max(a int, b int) int {
    if a > b {
        return a;
    }
    return b;
}
```

```rust
/**
 * Time Complexity: O(n)
 * Space Complexity: O(1)
 */
impl Solution {
    pub fn trap(height: Vec<i32>) -> i32 {
        if height.is_empty() {
            return 0;
        }
        let (mut left, mut right) = (0, height.len() - 1);
        let (mut left_max, mut right_max) = (height[left], height[right]);
        let mut result = 0;

        while left < right {
            if left_max < right_max {
                left += 1;
                left_max = left_max.max(height[left]);
                result += left_max - height[left];
            } else {
                right-= 1;
                right_max = right_max.max(height[right]);
                result += right_max - height[right];
            }
        }
        result
    }
}

/**
 * Time Complexity: O(n)
 * Space Complexity: O(n)
 */
impl Solution {
    pub fn trap(height: Vec<i32>) -> i32 {
        let mut max_left = vec![];
        let mut max_right = vec![];
        let mut min_left_right = vec![];

        let mut current = 0;
        for (_, val) in height.iter().enumerate() {
            max_left.push(current);
            current = current.max(*val);
        }
        let mut current = 0;
        for (_, val) in height.iter().enumerate().rev() {
            max_right.push(current);
            current = current.max(*val);
        }

        max_right.reverse();

        min_left_right = max_left
            .iter()
            .zip(max_right.iter())
            .map(|x| x.0.min(x.1))
            .collect();

        min_left_right
            .iter()
            .enumerate()
            .map(|x| {
                if *x.1 - height[x.0] > 0 {
                    return *x.1 - height[x.0];
                } else {
                    return 0;
                }
            })
            .sum()
    }
}

```

```typescript
function trap(height: number[]): number {
    if (!height) return 0;

    let l = 0;
    let r = height.length - 1;
    let leftMax = height[l];
    let rightMax = height[r];
    let res = 0;

    while (l < r) {
        if (leftMax < rightMax) {
            l += 1;
            leftMax = Math.max(leftMax, height[l]);
            res += leftMax - height[l];
        } else {
            r -= 1;
            rightMax = Math.max(rightMax, height[r]);
            res += rightMax - height[r];
        }
    }

    return res;
}
```

---

# Sliding Window

---

## Best Time to Buy and Sell Stock — Leetcode 121

Given an array `prices` where `prices[i]` is the price of a stock on day $i$, find the maximum profit from one buy and one sell. You must buy before you sell.

### Approach — Track Minimum Buy Price

Track the minimum price seen so far (`buy`). At each day, compute profit if selling today:

$$
\text{profit} = \text{prices}[i] - \text{buy}
$$

Update max profit. If current price is lower than `buy`, update `buy`.

$$
T(n) = O(n), \quad S(n) = O(1)
$$

### Code

```python
class Solution:
    def maxProfit(self, prices: list[int]) -> int:
        maxP = 0
        buy = prices[0]

        for price in prices[1:]:
            if price < buy:
                buy = price
            elif price - buy > maxP:
                maxP = price - buy
        return maxP
```

```go
func maxProfit(prices []int) int {
	min := math.MaxUint32
	res := 0

	for _, price := range prices {
		if price > min {
			if price-min > res {
				res = price - min
			}
		} else {
			min = price
		}
	}

	return res
}
```

```rust
use std::cmp;

impl Solution {
    pub fn max_profit(prices: Vec<i32>) -> i32 {
        let mut l = 0;
        let mut r = 1;
        let mut max_profit = 0;
        
        while r < prices.len() {
            if prices[l] < prices[r] {
                let profit = prices[r] - prices[l];
                max_profit = cmp::max(profit, max_profit);
            } else {
                l = r;
            }
            r += 1;
        }

        max_profit
    }
}
```

```typescript
function maxProfit(prices: number[]): number {
    let max = 0;
    let l = 0;
    let r = 1;

    while (r < prices.length) {
        if (prices[l] < prices[r]) {
            let profit = prices[r] - prices[l];
            if (profit > max) {
                max = profit;
            }
        } else {
            l = r;
        }
        r++;
    }

    return max;
}
```

---

## Longest Substring Without Repeating Characters — Leetcode 3

Given a string `s`, find the length of the longest substring without repeating characters.

### Approach — Sliding Window + HashSet

Expand the right pointer. If `s[r]` is already in the set (duplicate), shrink from the left until the duplicate is removed. Track the max window size.

$$
T(n) = O(n), \quad S(n) = O(\min(n, 26)) = O(1)
$$

### Code

```python
class Solution:
    def lengthOfLongestSubstring(self, s: str) -> int:
        charSet = set()
        l = 0
        res = 0

        for r in range(len(s)):
            while s[r] in charSet:
                charSet.remove(s[l])
                l += 1
            charSet.add(s[r])
            res = max(res, r - l + 1)
        return res
```

```go
func lengthOfLongestSubstring(s string) int {
    charSet := make(map[byte]bool)
    l := 0
    res := 0
    
    for r, _ := range s {
        for charSet[s[r]] {
            delete(charSet,s[l])
            l++
        }
        charSet[s[r]] = true
        res = max(res, r-l+1)
    }
    return res
}

func max(a,b int) int {
    if a > b{
        return a
    }
    return b
}
```

```rust
use std::collections::VecDeque;

impl Solution {
    pub fn length_of_longest_substring(s: String) -> i32 {
        let mut set: VecDeque<char> = VecDeque::new();
        let mut longest = 0;

        for c in s.chars() {
            while set.contains(&c) {
                set.pop_front();
            }

            set.push_back(c);
            longest = longest.max(set.len());
        }

        longest as i32
    }
}
```

```typescript
function lengthOfLongestSubstring(s: string): number {
    const charSet = new Set();
    let l = 0;
    let res = 0;

    for (let r = 0; r < s.length; r++) {
        while (charSet.has(s[r])) {
            charSet.delete(s[l]);
            l += 1;
        }
        charSet.add(s[r]);
        res = Math.max(res, r - l + 1);
    }
    return res;
}
```

---

## Longest Repeating Character Replacement — Leetcode 424

Given a string `s` of uppercase English characters and an integer $k$, return the length of the longest substring where you can replace at most $k$ characters to make all characters the same.

### Approach — Sliding Window + Character Count

A window is valid if:

$$
\text{window\_size} - \text{max\_frequency} \leq k
$$

where `max_frequency` is the count of the most frequent character in the window. Expand right; when invalid, shrink from left. The max frequency never needs to decrease — it only matters for maximizing result.

$$
T(n) = O(n), \quad S(n) = O(26) = O(1)
$$

### Code

```python
class Solution:
    def characterReplacement(self, s: str, k: int) -> int:
        count = {}
        res = 0
        l = 0
        maxf = 0

        for r in range(len(s)):
            count[s[r]] = count.get(s[r], 0) + 1
            maxf = max(maxf, count[s[r]])

            while (r - l + 1) - maxf > k:
                count[s[l]] -= 1
                l += 1

            res = max(res, r - l + 1)
        return res
```

```go
func characterReplacement(s string, k int) int {
    count := make(map[byte]int)
    res := 0
    
    l := 0
    maxf := 0
    for r, _ := range s {
        count[s[r]] = 1 + count[s[r]]
        maxf = max(maxf, count[s[r]])
        
        if (r - l + 1) - maxf > k{
            count[s[l]] -= 1
            l++
        }
        res = max(res, r - l + 1)
    }
    return res
}

func max(a,b int) int {
    if a > b {
        return a
    }
    return b
}
```

```rust
use std::collections::HashMap;

impl Solution {
    pub fn character_replacement(s: String, k: i32) -> i32 {
        let s: Vec<char> = s.chars().collect();
        let (mut res, mut l, mut maxf) = (0, 0, 0);
        let mut count: HashMap<char, u64> = HashMap::new();

        for r in 0..s.len() {
            *count.entry(s[r]).or_default() += 1;
            maxf = maxf.max(*count.get(&s[r]).unwrap());

            while (r - l + 1) - maxf as usize > k as usize {
                *count.get_mut(&s[l]).unwrap() -= 1;
                l += 1;
            }

            res = res.max(r - l + 1);
        }

        res as i32
    }
}

```

```typescript
function characterReplacement(s: string, k: number): number {
    const charCount = {};

    let max = 0;

    let domChar = 0;

    let l = 0;

    for (let r = 0; r < s.length; r++) {
        if (s[r] in charCount) charCount[s[r]]++;
        else charCount[s[r]] = 1;

        domChar = Math.max(domChar, charCount[s[r]]);

        //if the window size minus the count of the dominant character(number of replacements needed) is bigger than k, invalid
        while (r - l + 1 - domChar > k) {
            charCount[s[l]]--;
            if (charCount[s[l]] === 0) delete charCount[s[l]];
            l++;
        }

        max = Math.max(max, r - l + 1);
    }

    return max;
}
```

---

## Permutation in String — Leetcode 567

Given two strings `s1` and `s2`, return `true` if `s2` contains a permutation of `s1`, otherwise return `false`.

### Approach — Sliding Window + 26-Char Count Arrays

Use two fixed-size arrays of 26 (one for `s1`, one for the current window in `s2`). Track the number of matching characters across all 26 positions. When `matches == 26`, return `true`.

As the window slides: update the added/removed character counts, and adjust `matches` accordingly.

$$
T(n) = O(n), \quad S(n) = O(26) = O(1)
$$

### Code

```python
class Solution:
    def checkInclusion(self, s1: str, s2: str) -> bool:
        if len(s1) > len(s2):
            return False

        s1Count = [0] * 26
        s2Count = [0] * 26

        for i in range(len(s1)):
            s1Count[ord(s1[i]) - ord('a')] += 1
            s2Count[ord(s2[i]) - ord('a')] += 1

        matches = 0
        for i in range(26):
            if s1Count[i] == s2Count[i]:
                matches += 1

        for r in range(len(s1), len(s2)):
            if matches == 26:
                return True

            idx = ord(s2[r]) - ord('a')
            s2Count[idx] += 1
            if s1Count[idx] == s2Count[idx]:
                matches += 1
            elif s1Count[idx] + 1 == s2Count[idx]:
                matches -= 1

            idx = ord(s2[r - len(s1)]) - ord('a')
            s2Count[idx] -= 1
            if s1Count[idx] == s2Count[idx]:
                matches += 1
            elif s1Count[idx] - 1 == s2Count[idx]:
                matches -= 1

        return matches == 26
```

```go
func checkInclusion(s1 string, s2 string) bool {
    if len(s1) > len(s2){
        return false
    }
    
    s1Count, s2Count := [26]int{}, [26]int{}
    for i, _ := range s1 {
        s1Count[s1[i] - 'a']++
        s2Count[s2[i] - 'a']++
    }
    matches := 0
    for i:=0;i<26;i++ {
        if s1Count[i] == s2Count[i] {
            matches += 1
        } else {
            matches += 0
        }
    }
    
    l := 0
    for r:=len(s1);r<len(s2);r++{
        if matches == 26 {
            return true
        }
        
        index := s2[r] - 'a'
        s2Count[index]++
        if s1Count[index] == s2Count[index]{
            matches++
        } else if s1Count[index] + 1 == s2Count[index]{
            matches--
        } 
        
        index = s2[l] - 'a'
        s2Count[index]--
        if s1Count[index] == s2Count[index]{
            matches++
        } else if s1Count[index] - 1 == s2Count[index]{
            matches--
        }
        l++
    }
    return matches == 26
}
```

```rust
impl Solution {
    pub fn check_inclusion(s1: String, s2: String) -> bool {
        if s1.len() > s2.len() {
            return false;
        }

        let (mut s1_cnt, mut s2_cnt) = ([0; 26], [0; 26]);
        for i in 0..s1.len() {
            s1_cnt[s1.chars().nth(i).unwrap() as usize - 'a' as usize] += 1;
            s2_cnt[s2.chars().nth(i).unwrap() as usize - 'a' as usize] += 1;
        }

        let mut matches = 0;
        for i in 0..26 {
            matches = if s1_cnt[i] == s2_cnt[i] { matches + 1 } else { matches };
        }

        let mut l = 0;
        for r in s1.len()..s2.len() {
            if matches == 26 {
                return true;
            }

            let mut index = s2.chars().nth(r).unwrap() as usize - 'a' as usize;
            s2_cnt[index] += 1;
            if s1_cnt[index] == s2_cnt[index] {
                matches += 1;
            } else if s1_cnt[index] + 1 == s2_cnt[index]{
                matches -= 1;
            }

            index = s2.chars().nth(l).unwrap() as usize - 'a' as usize;
            s2_cnt[index] -= 1;
            if s1_cnt[index] == s2_cnt[index] {
                matches += 1;
            } else if s1_cnt[index] - 1 == s2_cnt[index]{
                matches -= 1;
            }

            l += 1;
        }

        matches == 26
    }
}
```

```typescript
function checkInclusion(s1: string, s2: string): boolean {
    if (s1.length > s2.length) return false;

    const s1Count = Array(26).fill(0);
    const s2Count = Array(26).fill(0);

    for (let i = 0; i < s1.length; i++) {
        s1Count[s1[i].charCodeAt(0) - 'a'.charCodeAt(0)] += 1;
        s2Count[s2[i].charCodeAt(0) - 'a'.charCodeAt(0)] += 1;
    }

    let matches = 0;
    for (let i = 0; i < 26; i++) {
        if (s1Count[i] == s2Count[i]) {
            matches += 1;
        }
    }

    let l = 0;
    for (let r = s1.length; r < s2.length; r++) {
        if (matches == 26) return true;

        let index = s2[r].charCodeAt(0) - 'a'.charCodeAt(0);
        s2Count[index] += 1;
        if (s1Count[index] == s2Count[index]) {
            matches += 1;
        } else if (s1Count[index] + 1 == s2Count[index]) {
            matches -= 1;
        }

        let index2 = s2[l].charCodeAt(0) - 'a'.charCodeAt(0);
        s2Count[index2] -= 1;
        if (s1Count[index2] == s2Count[index2]) {
            matches += 1;
        } else if (s1Count[index2] - 1 == s2Count[index2]) {
            matches -= 1;
        }
        l += 1;
    }

    return matches == 26;
}
```

---

## Minimum Window Substring — Leetcode 76

Given two strings `s` and `t`, return the minimum window substring of `s` such that every character in `t` (including duplicates) is included in the window. If no such substring exists, return `""`.

### Approach — Sliding Window + Have/Need Counts

Count characters in `t` (`countT`). Use `have` to track how many unique characters have been fully satisfied, and `need` for the total unique characters required.

Expand right: when a character's count in the window equals its count in `t`, increment `have`. When `have == need`, the window is valid — shrink from left to minimize.

$$
T(n) = O(n), \quad S(n) = O(26) = O(1)
$$

### Code

```python
class Solution:
    def minWindow(self, s: str, t: str) -> str:
        if t == "":
            return ""

        countT, window = {}, {}
        for c in t:
            countT[c] = countT.get(c, 0) + 1

        have, need = 0, len(countT)
        res, resLen = [-1, -1], float("infinity")
        l = 0

        for r in range(len(s)):
            c = s[r]
            window[c] = window.get(c, 0) + 1

            if c in countT and window[c] == countT[c]:
                have += 1

            while have == need:
                if (r - l + 1) < resLen:
                    res = [l, r]
                    resLen = r - l + 1
                window[s[l]] -= 1
                if s[l] in countT and window[s[l]] < countT[s[l]]:
                    have -= 1
                l += 1

        l, r = res
        return s[l:r + 1] if resLen != float("infinity") else ""
```

```go
func minWindow(s string, t string) string {
	start, end := 0, 0
	targetCharacterFrequency := make(map[uint8]int)
	currentCharacterFrequency := make(map[uint8]int)
	distinctCharacterCount := 0
	minSubstring := ""

	for index := range t {
		targetCharacterFrequency[t[index]]++
	}

	for end < len(s) {
		currentCharacterFrequency[s[end]]++
		if targetCharacterFrequency[s[end]] != 0 &&
			targetCharacterFrequency[s[end]] == currentCharacterFrequency[s[end]] {
			distinctCharacterCount++
		}

		for distinctCharacterCount == len(targetCharacterFrequency) {
			if minSubstring == "" {
				minSubstring = s[start:end+1]
			}
			if end - start + 1 < len(minSubstring) {
				minSubstring = s[start:end+1]
			}

			currentCharacterFrequency[s[start]]--
			if currentCharacterFrequency[s[start]] < targetCharacterFrequency[s[start]] {
				distinctCharacterCount--
			}

			start++
		}
		end++
	}

	return minSubstring
}

```

```rust
use std::collections::HashMap;

impl Solution {
    pub fn min_window(s: String, t: String) -> String {
        let s: Vec<char> = s.chars().collect();

        if t == String::new() || s.len() < t.len() {
            return String::new();
        }

        let (mut l, mut res, mut res_len) = (0, (-1 as i32, -1 as i32), usize::MAX);
        let mut count_t: HashMap<char, u64> = HashMap::new();
        let mut window: HashMap<char, u64> = HashMap::new();

        for c in t.chars() {
            *count_t.entry(c).or_default() += 1;
        }

        let (mut have, need) = (0, count_t.len());

        for r in 0..s.len() {
            let c = s[r];

            *window.entry(c).or_default() += 1;
            have += (window.get(&c) == count_t.get(&c)) as usize;

            while have == need {
                if (r - l + 1) < res_len {
                    res = (l as i32, r as i32);
                }
                res_len = res_len.min(r - l + 1);
                *window.get_mut(&s[l]).unwrap() -= 1;

                if window.get(&s[l]) < count_t.get(&s[l]) {
                    have -= 1;
                }

                l += 1;
            }
        }

        if res.0 > -1 && res.1 > -1 {
            return s[res.0 as usize..=res.1 as usize]
                .into_iter()
                .collect::<String>();
        }

        String::new()
    }
}
```

```typescript
function minWindow(s: string, t: string): string {
    let minL = 0;
    let minR = s.length;

    //create string t hashmap and needed
    const tCount = {};
    let needed = 0;
    for (let i = 0; i < t.length; i++) {
        if (t[i] in tCount) tCount[t[i]]++;
        else {
            tCount[t[i]] = 1;
            needed++;
        }
    }

    //initialize winCount(empty)
    const winCount = {};
    let matched = 0;

    let l = 0;

    for (let r = 0; r < s.length; r++) {
        //update winCount with adding s[r]
        if (s[r] in winCount) winCount[s[r]]++;
        else winCount[s[r]] = 1;
        //update matched
        if (s[r] in tCount && winCount[s[r]] === tCount[s[r]]) matched++;

        //the window is valid
        while (matched === needed) {
            //update min
            if (r - l + 1 < minR - minL + 1) {
                minL = l;
                minR = r;
            }

            //remove l
            //update matched
            if (s[l] in tCount && winCount[s[l]] === tCount[s[l]]) matched--;
            //update winCount with the removal of s[l]
            winCount[s[l]]--;
            if (winCount[s[l]] === 0) delete winCount[s[l]];
            l++;
        }
    }

    return minR - minL + 1 > s.length ? '' : s.slice(minL, minR + 1);
}
```

---

## Sliding Window Maximum — Leetcode 239

Given an integer array `nums` and a window size $k$, return the max value in each sliding window of size $k$.

### Approach — Monotonic Decreasing Deque

Maintain a deque of indices in decreasing order of `nums` values:

1. Before adding index $r$, pop all indices from the back where `nums[back] < nums[r]` — they will never be the max
2. Pop from the front if the index is out of the window ($index \leq r - k$)
3. The front of the deque is always the current window's max

Each element is added and removed at most once:

$$
T(n) = O(n), \quad S(n) = O(k)
$$

### Code

```python
class Solution:
    def maxSlidingWindow(self, nums: list[int], k: int) -> list[int]:
        from collections import deque
        output = []
        q = deque()
        l = r = 0

        while r < len(nums):
            while q and nums[q[-1]] < nums[r]:
                q.pop()
            q.append(r)

            if l > q[0]:
                q.popleft()

            if (r + 1) >= k:
                output.append(nums[q[0]])
                l += 1
            r += 1

        return output
```

```go
func maxSlidingWindow(nums []int, k int) []int {
	// get top/last element of queue: q[len(q)-1]
	// pop/remove from the top/last element of queue: q[:len(q)-1]
	// remove left value from queue: q[1:]
	output := []int{}
	q := make([]int, 0)
	l, r := 0, 0

	for r < len(nums) {
		// pop smaller values from q
		for len(q) != 0 && nums[q[len(q)-1]] < nums[r] {
			q = q[:len(q)-1]
		}
		q = append(q, r)

		// remove left val from window
		if l > q[0] {
			q = q[1:]
		}

		if (r + 1) >= k {
			output = append(output, nums[q[0]])
			l++
		}
		r++
	}
	return output
}
```

```rust
use std::collections::VecDeque;

impl Solution {
    pub fn max_sliding_window(nums: Vec<i32>, k: i32) -> Vec<i32> {
        let mut output = vec![];
        let mut q: VecDeque<usize> = VecDeque::new();
    
        let (mut l, mut r) = (0, 0);
    
        while r < nums.len() {
            while !q.is_empty() && nums[r] > nums[*q.back().unwrap()] {
                q.pop_back();
            }
    
            q.push_back(r);
    
            if l > *q.front().unwrap() {
                q.pop_front();
            }
    
            if r + 1 >= k as usize {
                output.push(nums[*q.front().unwrap()]);
                l += 1;
            }
            
            r += 1;
        }
    
        output
    }
}
```

```typescript
function maxSlidingWindow(nums: number[], k: number): number[] {
    const res: number[] = [];
    let l = 0;
    let r = 0;

    const queue: number[] = [];

    while (r < nums.length) {
        while (queue.length > 0 && nums[queue[queue.length - 1]] < nums[r]) {
            queue.pop();
        }
        queue.push(r);

        if (l > queue[0]) {
            queue.shift();
        }

        if (r + 1 >= k) {
            res.push(nums[queue[0]]);
            l += 1;
        }

        r += 1;
    }

    return res;
}
```

---

# Binary Search

---

## Binary Search — Leetcode 704

Given an array of integers `nums` which is sorted in ascending order, and an integer `target`, write a function to search `target` in `nums`. If `target` exists, then return its index. Otherwise, return `-1`. You must write an algorithm with $O(\log n)$ runtime complexity.

### Approach — Standard Binary Search

Use two pointers `l` and `r` covering the full array. At each step, compute the midpoint and compare to target:

$$
\text{mid} = \lfloor (l + r) / 2 \rfloor
$$

- If $\text{nums}[\text{mid}] > \text{target}$: search left ($r = \text{mid} - 1$)
- If $\text{nums}[\text{mid}] < \text{target}$: search right ($l = \text{mid} + 1$)
- If equal: return $\text{mid}$

Loop runs while $l \leq r$. Each iteration halves the search space:

$$
T(n) = O(\log n), \quad S(n) = O(1)
$$

### Code

```python
class Solution:
    def search(self, nums: list[int], target: int) -> int:
        l, r = 0, len(nums) - 1

        while l <= r:
            m = (l + r) // 2
            if nums[m] > target:
                r = m - 1
            elif nums[m] < target:
                l = m + 1
            else:
                return m
        return -1
```

```go
package main

func search(nums []int, target int) int {
	left := 0
	right := len(nums) - 1

	for left <= right {
		middle := (left + right) / 2

		if nums[middle] == target {
			return middle
		} else if nums[middle] < target {
			left = middle + 1
		} else {
			right = middle - 1
		}
	}
	return -1

}
```

```rust
use std::cmp::Ordering::{Equal, Less, Greater};

impl Solution {
    pub fn search(nums: Vec<i32>, target: i32) -> i32 {
        let (mut l, mut r) = (0, nums.len());

        while l < r {
            let m = l + (r - l) / 2;
            match target.cmp(&nums[m]) {
                Equal => return m as i32,
                Less => r = m,
                Greater => l = m + 1,
            }
        }

        -1
    }
}
```

```typescript
function search(nums: number[], target: number): number {
    let l = 0,
        r = nums.length - 1;

    while (l <= r) {
        var m = l + Math.floor((r - l) / 2);
        if (nums[m] > target) {
            r = m - 1;
        } else if (nums[m] < target) {
            l = m + 1;
        } else {
            return m;
        }
    }

    return -1;
}
```

---

## Search a 2D Matrix — Leetcode 74

You are given an $m \times n$ integer matrix `matrix` with the following properties: each row is sorted in non-decreasing order, and the first integer of each row is greater than the last integer of the previous row. Given a `target`, return `true` if `target` is in `matrix`.

### Approach — Double Binary Search

Since the matrix has sorted rows and row-first ordering, all values are globally sorted. Two binary searches:

1. **Find the row**: binary search on rows using the first element of each row
2. **Find within row**: binary search on the identified row

$$
T(n) = O(\log m + \log n), \quad S(n) = O(1)
$$

Alternatively, treat the matrix as a single sorted array of size $m \times n$ and map indices: $\text{row} = i // n$, $\text{col} = i \% n$.

### Code

```python
class Solution:
    def searchMatrix(self, matrix: list[list[int]], target: int) -> bool:
        ROWS, COLS = len(matrix), len(matrix[0])

        top, bot = 0, ROWS - 1
        while top <= bot:
            row = (top + bot) // 2
            if target > matrix[row][-1]:
                top = row + 1
            elif target < matrix[row][0]:
                bot = row - 1
            else:
                break

        if top > bot:
            return False

        row = (top + bot) // 2
        l, r = 0, COLS - 1
        while l <= r:
            m = (l + r) // 2
            if target > matrix[row][m]:
                l = m + 1
            elif target < matrix[row][m]:
                r = m - 1
            else:
                return True
        return False
```

```go
package main

func searchMatrix(matrix [][]int, target int) bool {
	ROWS := len(matrix)
	COLUMNS := len(matrix[0])

	top := 0
	bot := ROWS - 1

	for top <= bot {
		row := (top + bot) / 2
		if target > matrix[row][len(matrix[row])-1] {
			top = row + 1
		} else if target < matrix[row][0] {
			bot = row - 1
		} else {
			break
		}
	}

	if !(top <= bot) {
		return false
	}

	row := (top + bot) / 2
	left := 0
	right := COLUMNS - 1
	for left <= right {
		middle := (left + right) / 2
		if target > matrix[row][middle] {
			left = middle + 1
		} else if target < matrix[row][middle] {
			right = middle - 1
		} else {
			return true
		}
	}
	return false

}
```

```rust
use std::cmp::Ordering::{Equal, Less, Greater};

impl Solution {
    pub fn search_matrix(matrix: Vec<Vec<i32>>, target: i32) -> bool {
        let (mut t, mut b) = (0, matrix.len());
        let mut row = 0;
        while t < b {
            row = t + (b - t) / 2;
            let first = matrix[row][0];
            let last = *matrix[row].last().unwrap();
            if target == first || target == last {
                return true;
            } else if target < first {
                b = row;
            } else if target > last {
                t = row + 1;
            } else {
                break;
            }
        }

        if t > b {
            return false;
        }

        let (mut l, mut r) = (0, matrix[row].len());
        while l < r {
            let col = l + (r - l) / 2;
            match target.cmp(&matrix[row][col]) {
                Equal => return true,
                Less => r = col,
                Greater => l = col + 1
            }
        }
        
        false
    }
}
```

```typescript
function searchMatrix(matrix: number[][], target: number): boolean {
    const rows = matrix.length;
    const columns = matrix[0].length;

    let top = 0;
    let bot = rows - 1;

    while (top <= bot) {
        let row = Math.floor((top + bot) / 2);
        if (target > matrix[row][columns - 1]) {
            top = row + 1;
        } else if (target < matrix[row][0]) {
            bot = row - 1;
        } else {
            break;
        }
    }

    if (top > bot) {
        return false;
    }

    let row = Math.floor((top + bot) / 2);
    let l = 0;
    let r = columns - 1;

    while (l <= r) {
        let m = Math.floor((l + r) / 2);
        if (target > matrix[row][m]) {
            l = m + 1;
        } else if (target < matrix[row][m]) {
            r = m - 1;
        } else {
            return true;
        }
    }

    return false;
}
```

---

## Koko Eating Bananas — Leetcode 875

Koko loves to eat bananas. There are `n` piles of bananas, the $i$-th pile has `piles[i]` bananas. The guards have gone to sleep in $h$ hours. Koko can decide her eating speed of $k$ bananas per hour. Each hour, she chooses some pile of bananas and eats $k$ bananas from that pile. If the pile has less than $k$ bananas, she eats all of them instead. Return the minimum integer $k$ such that she can eat all the bananas within $h$ hours.

### Approach — Binary Search on Answer

The answer is the minimum $k$ in range $[1, \max(\text{piles})]$.

For a given $k$, the time to eat all piles is:

$$
\text{hours} = \sum_{i=0}^{n-1} \lceil \text{piles}[i] / k \rceil
$$

Binary search: if $\text{hours} \leq h$, try smaller $k$ (move right pointer); if $\text{hours} > h$, try larger $k$ (move left pointer).

**Brute force:** try $k = 1, 2, 3, \ldots, \max(\text{piles})$ — $O(\max(\text{piles}) \cdot n)$.
**Binary search:** reduce to $O(\log(\max(\text{piles})) \cdot n)$.

$$
T(n) = O(n \cdot \log(\max(\text{piles}))), \quad S(n) = O(1)
$$

### Code

```python
class Solution:
    def minEatingSpeed(self, piles: list[int], h: int) -> int:
        import math

        l, r = 1, max(piles)
        res = r

        while l <= r:
            k = (l + r) // 2
            hours = sum(math.ceil(p / k) for p in piles)
            if hours <= h:
                res = min(res, k)
                r = k - 1
            else:
                l = k + 1
        return res
```

```go
// canEat returns true if all the bananas can be eaten within the time limit at speed
func canEat(piles []int, timeLimit, speed int) bool {
	timeNeed := 0
	for _, banana := range piles {
		timeNeed += (banana + speed - 1) / speed
		if timeNeed > timeLimit {
			return false
		}
	}

	return true
}

func minEatingSpeed(piles []int, h int) int {
	// more bananas can be eaten with more speed
	// check if all the bananas can be eaten with a particular speed
	// if possible, store the ans & try smaller speed, greater speed otherwise
	lo, hi, ans := 1, 1000000000, 1
	for lo <= hi {
		mid := (lo + hi) / 2
		if canEat(piles, h, mid) {
			ans = mid
			hi = mid - 1
		} else {
			lo = mid + 1
		}
	}

	return ans
}
```

```rust
use std::cmp::Ordering::{Equal, Less, Greater};

impl Solution {
    pub fn min_eating_speed(piles: Vec<i32>, h: i32) -> i32 {
        let max_piles = *piles.iter().max().unwrap() as usize;
        let (mut l, mut r) = (1, max_piles);
        let mut k = max_piles;

        while l <= r {
            let m = l + (r - l) / 2;
            let hrs: usize = piles.iter()
                .map(|&num_bananas| ((num_bananas - 1) as usize / m) + 1)
                .sum();

            match hrs.cmp(&(h as usize)) {
                Less | Equal => {
                    k = k.min(m);
                    r = m - 1;
                },
                Greater => l = m + 1, 
            }
        }

        k as i32
    }
}
```

```typescript
function minEatingSpeed(piles: number[], h: number): number {
    let l = 1;
    let r = Math.max(...piles);
    let res = r;

    while (l <= r) {
        let k = Math.floor((l + r) / 2);
        let hours = 0;
        for (const p of piles) {
            hours += Math.ceil(p / k);
        }
        if (hours <= h) {
            res = Math.min(res, k);
            r = k - 1;
        } else {
            l = k + 1;
        }
    }

    return res;
}
```

---

## Search in Rotated Sorted Array — Leetcode 33

Given an integer array `nums` sorted in ascending order (may be rotated), and a `target`, return the index of `target` in `nums`, or `-1` if not found. You must write an algorithm with $O(\log n)$ runtime.

### Approach — Modified Binary Search

The array has two sorted halves. At each step, determine which half is sorted, then decide if target lies in that half.

If `nums[l] <= nums[m]`: left half is sorted. Target is in left half if `nums[l] <= target < nums[m]`.
Otherwise: right half is sorted. Target is in right half if `nums[m] < target <= nums[r]`.

$$
T(n) = O(\log n), \quad S(n) = O(1)
$$

### Code

```python
class Solution:
    def search(self, nums: list[int], target: int) -> int:
        l, r = 0, len(nums) - 1

        while l <= r:
            m = (l + r) // 2
            if nums[m] == target:
                return m
            if nums[l] <= nums[m]:
                if nums[l] <= target < nums[m]:
                    r = m - 1
                else:
                    l = m + 1
            else:
                if nums[m] < target <= nums[r]:
                    l = m + 1
                else:
                    r = m - 1
        return -1
```

```go
func search(nums []int, target int) int {
    left, right := 0, len(nums) - 1
    
    for left <= right {
        mid := (left + right) / 2
        if target == nums[mid] {
            return mid
        }
        
        // left sorted portion
        if nums[left] <= nums[mid] {
            if target > nums[mid] || target < nums[left] {
                left = mid + 1
            } else {
                right = mid - 1
            }
        // Right sorted portion
        } else {
            if target < nums[mid] || target > nums[right] {
                right = mid - 1
            } else {
                left = mid + 1
            }
        }
    }
    return -1
}
```

```rust
impl Solution {
    pub fn search(nums: Vec<i32>, target: i32) -> i32 {
        let (mut l, mut r) = (0, nums.len() - 1);

        while l <= r {
            let m = (l + r) / 2;

            if nums[m] == target {
                return m as i32;
            }

            if nums[l] <= nums[m] {
                if target < nums[l] || target > nums[m] {
                    l = m + 1;
                } else {
                    r = m - 1;
                }
            } else {
                if target < nums[m] || target > nums[r] {
                    r = m - 1;
                } else {
                    l = m + 1;
                }
            }
        }

        -1
    }
}
```

```typescript
function search(nums: number[], target: number): number {
    let left: number = 0;
    let right: number = nums.length - 1;

    while (left <= right) {
        let midIdx: number = Math.floor((left + right) / 2);
        if (nums[midIdx] === target) return midIdx;

        if (nums[left] <= nums[midIdx]) {
            if (nums[left] <= target && target <= nums[midIdx])
                right = midIdx - 1;
            else left = midIdx + 1;
        } else {
            if (nums[midIdx] <= target && target <= nums[right])
                left = midIdx + 1;
            else right = midIdx - 1;
        }
    }
    return -1;
}
```

---

## Find Minimum in Rotated Sorted Array — Leetcode 153

Given a sorted array `nums` rotated between 1 and `n` times, return the minimum element. Write an $O(\log n)$ algorithm.

### Approach — Binary Search

Two sorted portions exist. The minimum is in the portion that shifted. Compare `nums[m]` with `nums[r]`:

- If `nums[m] > nums[r]`: minimum is in right half ($l = m + 1$)
- Otherwise: minimum is in left half, including $m$ ($r = m$)

$$
T(n) = O(\log n), \quad S(n) = O(1)
$$

### Code

```python
class Solution:
    def findMin(self, nums: list[int]) -> int:
        l, r = 0, len(nums) - 1

        while l < r:
            m = (l + r) // 2
            if nums[m] > nums[r]:
                l = m + 1
            else:
                r = m
        return nums[l]
```

```go
func findMin(nums []int) int {
    res := nums[0]
    l, r := 0, len(nums)-1
    
    for l <= r {
        p := (l+r) / 2
        if nums[p] >= nums[0] {
            l = p+1
        } else {
            if nums[p] < res {
                res = nums[p]
            }
            r = p-1
        }
    }
    
    return res
}
```

```rust
impl Solution {
    pub fn find_min(nums: Vec<i32>) -> i32 {
        let length = nums.len();

        match length {
            1 => return nums[0],
            _ => (),
        }

        let (mut l, mut r) = (0, length - 1);

        while l < r {
            let m = (l + r) / 2;

            let left = nums[l];
            let mid = nums[m];
            let right = nums[r];

            if left <= mid && mid <= right {
                return left;
            } else if left >= mid && mid >= right {
                return right;
            } else if left > mid || mid < right {
                r = m;
            } else {
                l = m;
            }
        }
        -1
    }
}
```

```typescript
function findMin(nums: number[]): number {
    let left: number = 0;
    let right: number = nums.length - 1;
    while (right > left) {
        let midIdx: number = Math.floor((left + right) / 2);
        if (nums[midIdx] > nums[right]) {
            left = midIdx + 1;
        } else {
            right = midIdx;
        }
    }
    return nums[left];
}
```

---

## Time Based Key-Value Store — Leetcode 981

Design a time-based key-value store. Implement `set(key, value, timestamp)` and `get(key, timestamp)`. `get(key, timestamp)` returns the value with the largest `timestamp` less than or equal to the given `timestamp`.

### Approach — HashMap + Binary Search

Store values as a list of `(timestamp, value)` pairs per key. For `get`, binary search on the timestamp list to find the largest timestamp $\leq$ target.

$$
T(\text{set}) = O(1), \quad T(\text{get}) = O(\log n)
$$
$$
S(n) = O(n)
$$

### Code

```python
class TimeMap:

    def __init__(self):
        self.store = {}

    def set(self, key: str, value: str, timestamp: int) -> None:
        if key not in self.store:
            self.store[key] = []
        self.store[key].append((timestamp, value))

    def get(self, key: str, timestamp: int) -> str:
        if key not in self.store:
            return ""
        pairs = self.store[key]
        l, r = 0, len(pairs) - 1
        res = ""
        while l <= r:
            m = (l + r) // 2
            if pairs[m][0] <= timestamp:
                res = pairs[m][1]
                l = m + 1
            else:
                r = m - 1
        return res
```

```go
type TimeMap struct {
	store map[string][]ValStamp // key : list of [val, timestamp]
}

type ValStamp struct {
	Val  string
	Time int
}

func Constructor() TimeMap {
	return TimeMap{store: make(map[string][]ValStamp)}
}

func (this *TimeMap) Set(key string, value string, timestamp int) {
	if _, ok := this.store[key]; !ok {
		this.store[key] = make([]ValStamp, 0)
	}
	this.store[key] = append(this.store[key], ValStamp{value, timestamp})
}

func (this *TimeMap) Get(key string, timestamp int) string {
	var res string
	var values []ValStamp
	if _, ok := this.store[key]; ok {
		values = this.store[key]
	}
	l, r := 0, len(values)-1
	for l <= r {
		mid := l + (r-l)/2
		if values[mid].Time <= timestamp {
			res = values[mid].Val
			l = mid + 1
		} else {
			r = mid - 1
		}
	}
	return res
}

/**
 * Your TimeMap object will be instantiated and called as such:
 * obj := Constructor();
 * obj.Set(key,value,timestamp);
 * param_2 := obj.Get(key,timestamp);
 */
```

```rust
use std::collections::HashMap;

struct TimeMap {
    hm: HashMap::<String, Vec<(String, i32)>>
}

impl TimeMap {

    fn new() -> Self {
        Self {
            hm: HashMap::new()
        }
    }
    
    fn set(&mut self, key: String, value: String, timestamp: i32) {
        self.hm.entry(key).or_default().push((value, timestamp));
    }
    
    fn get(&self, key: String, timestamp: i32) -> String {
        let mut res = String::new();
        
        if let Some(t_list) = self.hm.get(&key) {
            let (mut l, mut r) = (0, t_list.len());

            while l < r {
                let m = l + (r - l) / 2;
                if timestamp < t_list[m].1 {
                    r = m;
                } else {
                    res = t_list[m].0.clone();
                    l = m + 1;
                }
            }
        }

        res
    }
}
```

```typescript
//use an hashmap for keys, then each key will have an array (increasing order because of problem rules) of timestamps with values (represented as javascript objects {key, value})
class TimeMap {
    public hash: {};

    constructor() {
        this.hash = {};
    }

    set(key: string, value: string, timestamp: number): void {
        if (key in this.hash) {
            this.hash[key].push({ timestamp, value });
        } else this.hash[key] = [{ timestamp, value }];
    }

    get(key: string, timestamp: number): string {
        //if key is not in the hashmap there are no timestamps nor values, return ""
        if (!(key in this.hash)) return '';
        let timestamps = this.hash[key];
        //if there are no timestamps or the first timestamp is already bigger than target timestamp(they are sorted so all next ones will big too), return ""
        if (timestamps.length === 0 || timestamps[0].timestamp > timestamp)
            return '';

        //starts from the first timestamp as closest
        let closest = timestamps[0];

        let [l, r] = [0, timestamps.length - 1];

        //binary search, but
        while (l <= r) {
            let mid = Math.floor((l + r) / 2);

            if (timestamps[mid].timestamp === timestamp)
                return timestamps[mid].value;
            //update closest if mid element's timestamp is still less than target timestamp
            if (timestamps[mid].timestamp < timestamp)
                closest = timestamps[mid];

            if (timestamps[mid].timestamp < timestamp) l = mid + 1;
            if (timestamps[mid].timestamp > timestamp) r = mid - 1;
        }

        return closest.value;
    }
}
```

---

## Median of Two Sorted Arrays — Leetcode 4

Given two sorted arrays `nums1` and `nums2`, return the median of the two sorted arrays. The overall run time complexity should be $O(\log(m + n))$.

### Approach — Binary Search on Partition

Binary search on the smaller array to find a partition such that the left half contains exactly half of all elements. The median comes from the max of the left half and min of the right half.

Let $i$ be the partition in `nums1` and $j = \frac{m+n+1}{2} - i$ in `nums2`. Require:

$$
\text{nums1}[i-1] \leq \text{nums2}[j] \quad \text{and} \quad \text{nums2}[j-1] \leq \text{nums1}[i]
$$

$$
T(n) = O(\log(\min(m, n))), \quad S(n) = O(1)
$$

### Code

```python
class Solution:
    def findMedianSortedArrays(self, nums1: list[int], nums2: list[int]) -> float:
        if len(nums1) > len(nums2):
            nums1, nums2 = nums2, nums1

        m, n = len(nums1), len(nums2)
        half = (m + n + 1) // 2
        l, r = 0, m

        while l <= r:
            i = (l + r) // 2
            j = half - i

            nums1_left = nums1[i - 1] if i > 0 else float("-inf")
            nums1_right = nums1[i] if i < m else float("inf")
            nums2_left = nums2[j - 1] if j > 0 else float("-inf")
            nums2_right = nums2[j] if j < n else float("inf")

            if nums1_left <= nums2_right and nums2_left <= nums1_right:
                if (m + n) % 2 == 1:
                    return max(nums1_left, nums2_left)
                return (max(nums1_left, nums2_left) + min(nums1_right, nums2_right)) / 2
            elif nums1_left > nums2_right:
                r = i - 1
            else:
                l = i + 1
```

```go
func findMedianSortedArrays(nums1 []int, nums2 []int) float64 {
	A, B := nums1, nums2
	total := len(nums1) + len(nums2)
	half := (total + 1) / 2

	var Aleft, Aright float64
	var Bleft, Bright float64

	if len(B) < len(A) {
		A, B = B, A
	}

	l, r := 0, len(A)-1
	for {
		i := (l + r) >> 1 // A
		j := half - i - 2 // B

		if i >= 0 {
			Aleft = float64(A[i])
		} else {
			Aleft = math.Inf(-1)
		}

		if (i + 1) < len(A) {
			Aright = float64(A[i+1])
		} else {
			Aright = math.Inf(1)
		}

		if j >= 0 {
			Bleft = float64(B[j])
		} else {
			Bleft = math.Inf(-1)
		}

		if (j + 1) < len(B) {
			Bright = float64(B[j+1])
		} else {
			Bright = math.Inf(1)
		}

		// partition is correct
		if Aleft <= Bright && Bleft <= Aright {
			// odd
			if total%2 == 1 {
				return max(Aleft, Bleft)
			}
			// even
			return (max(Aleft, Bleft) + min(Aright, Bright)) / 2
		} else if Aleft > Bright {
			r = i - 1
		} else {
			l = i + 1
		}
	}
}

func max(a, b float64) float64 {
	if a > b {
		return a
	}
	return b
}

func min(a, b float64) float64 {
	if a < b {
		return a
	}
	return b
}
```

```rust
// Solution 1: focus on logic
impl Solution {
    pub fn find_median_sorted_arrays(mut nums1: Vec<i32>, nums2: Vec<i32>) -> f64 {
        for val in nums2 {
          nums1.insert(nums1.binary_search(&val).unwrap_or_else(|e| e), val);
        }
        if nums1.len()%2==0 {
          (nums1[(nums1.len()-1) / 2] +  nums1[nums1.len() / 2]) as f64 / 2.0
        } else {
          nums1[(nums1.len()-1) / 2] as f64
        }
    }
}

// Solution 2: focus on binary search
impl Solution {
    pub fn find_median_sorted_arrays(mut nums1: Vec<i32>, mut nums2: Vec<i32>) -> f64 {
        let total = nums1.len() + nums2.len();
        let half = total / 2;

        if nums1.len() > nums2.len() {
            std::mem::swap(&mut nums1, &mut nums2);
        }

        let mut left = 0;
        let mut right = nums1.len();

        while left <= right {
            let mid = left + (right - left) / 2;
            let pointer = half - mid;

            let base_left = if mid > 0 {
                nums1[mid - 1] as f64
            } else {
                f64::MIN
            };

            let base_right = if mid < nums1.len() {
                nums1[mid] as f64
            } else {
                f64::MAX
            };

            let ref_left = if pointer > 0 {
                nums2[pointer - 1] as f64
            } else {
                f64::MIN
            };

            let ref_right = if pointer < nums2.len() {
                nums2[pointer] as f64
            } else {
                f64::MAX
            };

            if base_left <= ref_right && ref_left <= base_right {
                if total % 2 == 1 {
                    return base_right.min(ref_right);
                } else {
                    return (base_left.max(ref_left) + base_right.min(ref_right)) / 2.0;
                }
            } else if base_left > ref_right {
                right = mid - 1;
            } else {
                left = mid + 1;
            }
        }

        panic!("Arrays are not sorted");
    }
}
```

```typescript
function findMedianSortedArrays(nums1: number[], nums2: number[]): number {
    if (nums2.length < nums1.length) {
        [nums1, nums2] = [nums2, nums1];
    }

    let [left, right] = [0, nums1.length - 1];
    const totalLength = nums1.length + nums2.length;
    const mid = totalLength >> 1;
    const isEven = totalLength % 2 === 0;

    while (true) {
        const mid1 = left + right;
        const mid2 = mid - mid1 - 2;

        const getLeft = (nums, index) => (0 <= index ? nums[index] : -Infinity);
        const getRight = (nums, index) =>
            index + 1 < nums.length ? nums[index + 1] : Infinity;
        const [aLeft, bLeft] = [getLeft(nums1, mid1), getLeft(nums2, mid2)];
        const [aRight, bRight] = [getRight(nums1, mid1), getRight(nums2, mid2)];

        if (aLeft <= bRight && bLeft <= aRight) {
            return isEven
                ? (Math.max(aLeft, bLeft) + Math.min(aRight, bRight)) / 2
                : Math.min(aRight, bRight);
        }

        if (aLeft <= bRight) {
            left = mid1 + 1;
        }

        if (bRight < aLeft) {
            right = mid1 - 1;
        }
    }
}
```

---

# Stack

---

## Valid Parentheses — Leetcode 20

Given a string `s` containing just the characters `(`, `)`, `{`, `}`, `[` and `]`, determine if the input string is valid. An input string is valid if: open brackets are closed by the same type of brackets, and open brackets are closed in the correct order.

### Approach — Stack Matching

Push opening brackets onto the stack. When encountering a closing bracket, check if the stack top is the matching opener. Closing `)` matches `(`, `]` matches `[`, `}` matches `{`.

If mismatch or stack is empty when closing, return `false`. At the end, stack must be empty.

$$
T(n) = O(n), \quad S(n) = O(n)
$$

### Code

```python
class Solution:
    def isValid(self, s: str) -> bool:
        stack = []
        closeToOpen = {")": "(", "]": "[", "}": "{"}

        for c in s:
            if c in closeToOpen:
                if stack and stack[-1] == closeToOpen[c]:
                    stack.pop()
                else:
                    return False
            else:
                stack.append(c)
        return len(stack) == 0
```

```go
func isValid(s string) bool {
	pairs := map[byte]byte{
		'}': '{',
		']': '[',
		')': '(',
	}

	stack := make([]byte, 0)

	for _, char := range []byte(s) {
		pair, ok := pairs[char]
		if !ok {
			stack = append(stack, char)
			continue
		}

		if len(stack) == 0 {
			return false
		}

		if stack[len(stack) - 1] != pair {
			return false
		}

		stack = stack[:len(stack) - 1]
	}

	return len(stack) == 0
}
```

```rust
use std::collections::HashMap;

impl Solution {
    pub fn is_valid(s: String) -> bool {
        let mut stack: Vec<char> = Vec::new();
        let opening = HashMap::from([(']', '['), (')', '('), ('}', '{')]);

        for c in s.chars() {
            match c {
                '(' => stack.push(c),
                '[' => stack.push(c),
                '{' => stack.push(c),
                _ => {
                    if stack.iter().last() == opening.get(&c) {
                        stack.pop();
                    } else {
                        return false;
                    }
                }
            }
        }

        stack.is_empty()
    }
}
```

```typescript
function isValid(s: string): boolean {
    const closingToOpening = {
        '}': '{',
        ']': '[',
        ')': '(',
    };
    const stack: string[] = [];
    const chars = s.split('');

    for (let i = 0; i < chars.length; i++) {
        const element = chars[i];
        if (element in closingToOpening) {
            const pop = stack.pop();

            if (closingToOpening[element] === pop) {
                continue;
            } else {
                return false;
            }
        } else {
            stack.push(element);
        }
    }

    if (stack.length > 0) return false;

    return true;
}
```

---

## Design Min Stack — Leetcode 155

Design a stack that supports push, pop, top, and retrieving the minimum element in constant time.

### Approach — Dual Stack

Maintain two stacks:
1. **Main stack** — stores all values
2. **Min stack** — stores the running minimum at each level

On push: push $\min(\text{val}, \text{minStack}[-1])$ to min stack.
On pop: pop from both stacks.
On getMin: return top of min stack.

All operations are $O(1)$ time, $O(n)$ space.

$$
T(\text{push}) = T(\text{pop}) = T(\text{getMin}) = T(\text{top}) = O(1)
$$

### Code

```python
class MinStack:
    def __init__(self):
        self.stack = []
        self.minStack = []

    def push(self, val: int) -> None:
        self.stack.append(val)
        val = min(val, self.minStack[-1] if self.minStack else val)
        self.minStack.append(val)

    def pop(self) -> None:
        self.stack.pop()
        self.minStack.pop()

    def top(self) -> int:
        return self.stack[-1]

    def getMin(self) -> int:
        return self.minStack[-1]
```

```go
type MinStack struct {
    top *StackNode
    min int
}

type StackNode struct {
	data int
	next *StackNode
    lastmin int
}

var mystack MinStack = MinStack{top: nil}
var newtop *StackNode

func Constructor() MinStack {
    return mystack
}

func (this *MinStack) Push(val int)  {
    if this.top == nil {
        newtop = &StackNode{data: val, next: this.top}
        this.min = val
    } else {
        newtop = &StackNode{data: val, next: this.top, lastmin: this.min}
    }
    this.top = newtop
    if this.top.data < this.min {
        this.min = this.top.data
    }
}


func (this *MinStack) Pop()  {
    if this.top.next == nil {
        this.top = nil
        return
    } 
    this.min = this.top.lastmin
    *this.top = *this.top.next
}


func (this *MinStack) Top() int {
    return this.top.data
}


func (this *MinStack) GetMin() int {
    return this.min; 
}


/**
 * Your MinStack object will be instantiated and called as such:
 * obj := Constructor();
 * obj.Push(val);
 * obj.Pop();
 * param_3 := obj.Top();
 * param_4 := obj.GetMin();
 */
```

```rust
struct MinStack {
    stack: Vec<i32>,
    min_stack: Vec<i32>,
}

impl MinStack {
    fn new() -> Self {
        Self {
            stack: vec![],
            min_stack: vec![],
        }
    }

    fn push(&mut self, val: i32) {
        self.stack.push(val);
        if self.min_stack.is_empty() || Some(&val) <= self.min_stack.last() {
            self.min_stack.push(val);
        }
    }

    fn pop(&mut self) {
        let val = self.stack.pop().unwrap();
        if Some(&val) == self.min_stack.last() {
            self.min_stack.pop();
        }
    }

    fn top(&self) -> i32 {
        self.stack.last().cloned().unwrap()
    }

    fn get_min(&self) -> i32 {
        self.min_stack.last().cloned().unwrap()
    }
}


```

```typescript
class MinStack {
    stack: number[];
    minstack: number[];

    constructor() {
        this.stack = [];
        this.minstack = [];
    }

    push(val: number): void {
        this.stack.push(val);
        if (
            val < this.minstack[this.minstack.length - 1] ||
            this.minstack.length === 0
        ) {
            this.minstack.push(val);
        } else {
            this.minstack.push(this.minstack[this.minstack.length - 1]);
        }
    }

    pop(): void {
        this.stack.pop();
        this.minstack.pop();
    }

    top(): number {
        return this.stack[this.stack.length - 1];
    }

    getMin(): number {
        return this.minstack[this.minstack.length - 1];
    }
}

/**
 * Your MinStack object will be instantiated and called as such:
 * var obj = new MinStack()
 * obj.push(val)
 * obj.pop()
 * var param_3 = obj.top()
 * var param_4 = obj.getMin()
 */

const minStack = new MinStack();
minStack.push(-2);
minStack.push(0);
minStack.push(-3);
minStack.getMin();
minStack.pop();
minStack.top();
minStack.getMin();
```

---

## Evaluate Reverse Polish Notation — Leetcode 150

You are given an array of strings `tokens` that represents an arithmetic expression in Reverse Polish Notation. Evaluate the expression and return an integer that represents the value of the expression. Operations: `+`, `-`, `*`, `/`. Division truncates toward zero.

### Approach — Stack Evaluation

Read tokens left to right:
- If token is a number: push onto stack
- If token is an operator: pop two operands, apply operator, push result

**Order matters for subtraction and division:**

$$
a \text{ op } b \implies \text{second pop} \text{ op } \text{first pop}
$$

$$
T(n) = O(n), \quad S(n) = O(n)
$$

### Code

```python
class Solution:
    def evalRPN(self, tokens: list[str]) -> int:
        stack = []
        for c in tokens:
            if c == "+":
                stack.append(stack.pop() + stack.pop())
            elif c == "-":
                a, b = stack.pop(), stack.pop()
                stack.append(b - a)
            elif c == "*":
                stack.append(stack.pop() * stack.pop())
            elif c == "/":
                a, b = stack.pop(), stack.pop()
                stack.append(int(b / a))
            else:
                stack.append(int(c))
        return stack[0]
```

```go
func evalRPN(tokens []string) int {
	var stack []int
	var a, b int
	for _, c := range tokens {
		switch c {
		case "+":
			a, b, stack = getAndPopLastOperand(stack)
			stack = append(stack, (a + b))
		case "-":
			a, b, stack = getAndPopLastOperand(stack)
			stack = append(stack, (a - b))
		case "*":
			a, b, stack = getAndPopLastOperand(stack)
			stack = append(stack, (a * b))
		case "/":
			a, b, stack = getAndPopLastOperand(stack)
			stack = append(stack, (a / b))
		default:
			i, _ := strconv.Atoi(c)
			stack = append(stack, i)
		}
	}
	return stack[0]
}

func getAndPopLastOperand(stack []int) (int, int, []int) {
	a := stack[len(stack)-2]
	b := stack[len(stack)-1]
	stack = stack[:len(stack)-2]

	return a, b, stack
}
```

```rust
impl Solution {
    pub fn eval_rpn(tokens: Vec<String>) -> i32 {
        let mut stack: Vec<i32> = Vec::new();

        for token in tokens {
            match &token[..] {
                "+" => {
                    let second_operand = stack.pop().unwrap();
                    let first_operand = stack.pop().unwrap();
                    stack.push(first_operand + second_operand)
                }
                "-" => {
                    let second_operand = stack.pop().unwrap();
                    let first_operand = stack.pop().unwrap();
                    stack.push(first_operand - second_operand)
                }
                "*" => {
                    let second_operand = stack.pop().unwrap();
                    let first_operand = stack.pop().unwrap();
                    stack.push(first_operand * second_operand)
                }
                "/" => {
                    let second_operand = stack.pop().unwrap();
                    let first_operand = stack.pop().unwrap();
                    stack.push(first_operand / second_operand)
                }
                value => stack.push(value.parse::<i32>().unwrap()),
            }
        }

        stack[0]
    }
}
```

```typescript
function evalRPN(tokens: string[]): number {
    const stack: number[] = [];

    tokens.forEach((token) => {
        if (token === '+') {
            stack.push(Number(stack.pop()) + Number(stack.pop()));
        } else if (token === '-') {
            const a = Number(stack.pop());
            const b = Number(stack.pop());
            stack.push(b - a);
        } else if (token === '/') {
            const a = Number(stack.pop());
            const b = Number(stack.pop());
            stack.push(Math.trunc(b / a));
        } else if (token === '*') {
            stack.push(Number(stack.pop()) * Number(stack.pop()));
        } else {
            stack.push(Number(token));
        }
    });

    return stack[0];
}
```

---

## Generate Parentheses — Leetcode 22

Given `n` pairs of parentheses, write a function to generate all combinations of well-formed parentheses.

### Approach — Backtracking with Constraints

Build strings incrementally. Two rules:
- Add `(` if $\text{open} < n$
- Add `)` if $\text{close} < \text{open}$

The constraint $\text{close} < \text{open}$ ensures every `)` has a matching `(` before it. When $\text{open} = \text{close} = n$, record the result.

$$
T(n) = O\left(\frac{4^n}{\sqrt{n}}\right), \quad S(n) = O(n)
$$

The number of valid combinations is the $n$-th Catalan number.

### Code

```python
class Solution:
    def generateParenthesis(self, n: int) -> list[str]:
        stack = []
        res = []

        def backtrack(openN, closeN):
            if openN == closeN == n:
                res.append("".join(stack))
                return
            if openN < n:
                stack.append("(")
                backtrack(openN + 1, closeN)
                stack.pop()
            if closeN < openN:
                stack.append(")")
                backtrack(openN, closeN + 1)
                stack.pop()

        backtrack(0, 0)
        return res
```

```go
package main

import "strings"

func generateParenthesis(n int) []string {
	var stack []string
	var res []string

	var backtrack func(int, int)
	backtrack = func(openN int, closedN int) {
		if openN == n && closedN == n && openN == closedN {
			res = append(res, strings.Join(stack, ""))
			return
		}
		if openN < n {
			stack = append(stack, "(")
			backtrack(openN+1, closedN)
			pop(&stack)
		}
		if closedN < openN {
			stack = append(stack, ")")
			backtrack(openN, closedN+1)
			pop(&stack)
		}
	}
	backtrack(0, 0)
	return res

}

func pop(list *[]string) {
	//since pop() function in go doesn't exist
	length := len(*list)
	*list = (*list)[:length-1]
}
```

```rust
impl Solution {
    pub fn generate_parenthesis(n: i32) -> Vec<String> {
        // Using the function stack instead of an explicitly allocated Vec
        let mut res: Vec<String> = vec![];

        fn backtrack(res: &mut Vec<String>, s: String, open: i32, close: i32) {
            if open == 0 && close == 0 {
                res.push(s);
                return;
            }
            if open == close {
                backtrack(res, s.clone() + "(", open - 1, close);
            } else {
                if open > 0 {
                    backtrack(res, s.clone() + "(", open - 1, close);
                }
                if close > 0 {
                    backtrack(res, s.clone() + ")", open, close - 1);
                }
            }
        }

        backtrack(&mut res, String::from(""), n, n);
        res
    }
}
```

```typescript
function generateParenthesis(n: number): string[] {
    const stack: string[] = [];
    const res: string[] = [];

    function backtrack(openN: number, closedN: number) {
        if (openN === n && closedN === n) {
            res.push(stack.join(''));
            return;
        }

        if (openN < n) {
            stack.push('(');
            backtrack(openN + 1, closedN);
            stack.pop();
        }

        if (closedN < openN) {
            stack.push(')');
            backtrack(openN, closedN + 1);
            stack.pop();
        }
    }

    backtrack(0, 0);

    return res;
}
```

---

## Daily Temperatures — Leetcode 739

Given an array of integers `temperatures` representing the daily temperatures, return an array `answer` such that `answer[i]` is the number of days you have to wait after the $i$-th day to get a warmer temperature. If there is no future day for which this is possible, keep `answer[i] = 0`.

### Approach — Monotonic Decreasing Stack

Maintain a stack of (temperature, index) in decreasing temperature order. When current temperature > stack top temperature, pop and compute the day gap:

$$
\text{answer}[\text{stack\_index}] = i - \text{stack\_index}
$$

Elements remaining in the stack at the end have no warmer day ahead — their default is 0.

$$
T(n) = O(n), \quad S(n) = O(n)
$$

Each element is pushed once and popped once.

### Code

```python
class Solution:
    def dailyTemperatures(self, temperatures: list[int]) -> list[int]:
        res = [0] * len(temperatures)
        stack = []

        for i, t in enumerate(temperatures):
            while stack and t > stack[-1][0]:
                stackT, stackIdx = stack.pop()
                res[stackIdx] = i - stackIdx
            stack.append((t, i))
        return res
```

```go
func dailyTemperatures(temperatures []int) []int {
    result := make([]int, len(temperatures))
    
    for i := len(temperatures) - 1; i >= 0; i-- {
        j := i + 1
        
        for j < len(temperatures) && temperatures[j] <= temperatures[i] {
            if result[j] <= 0 {
                break
            }
            j += result[j]
        } 
        
        if j < len(temperatures) && temperatures[j] > temperatures[i] {
            result[i] = j - i
        }
        
    }
    return result
}
```

```rust
impl Solution {
    pub fn daily_temperatures(temperatures: Vec<i32>) -> Vec<i32> {
        let mut res = vec![0; temperatures.len()];
        let mut stack: Vec<(i32, usize)> = vec![]; // (temp, index)

        for (i, val) in temperatures.iter().enumerate() {
            while !stack.is_empty() && *val > stack.last().unwrap().0 {
                let (_, stack_index) = stack.pop().unwrap();
                res[stack_index] = (i - stack_index) as i32;
            }

            stack.push((*val, i));
        }
        res
    }
}
```

```typescript
function dailyTemperatures(temperatures: number[]): number[] {
    let stack = [];

    let result = new Array(temperatures.length).fill(0);

    for (let i = 0; i < temperatures.length; i++) {
        let currTemp = temperatures[i];

        while (stack.length > 0 && currTemp > stack[stack.length - 1].temp) {
            let { ind } = stack.pop();
            result[ind] = i - ind;
        }

        stack.push({ temp: currTemp, ind: i });
    }

    return result;
}
```

---

## Car Fleet — Leetcode 853

There are `n` cars going to the same destination along a one-lane road. The destination is `target` miles away. You are given two integer array `position` and `speed`, both of length `n`, where `position[i]` is the position of the $i$-th car and `speed[i]` is the speed of the $i$-th car. A car can never pass another car ahead of it, but it can catch up to it and drive bumper to bumper at the same speed. A **car fleet** is some non-empty set of cars driving at the same position and speed. Return the number of car fleets that will arrive at the destination.

### Approach — Sort by Position + Stack

Sort cars by position (descending, right to left). For each car, compute the time to reach target:

$$
\text{time}_i = \frac{\text{target} - \text{position}_i}{\text{speed}_i}
$$

Push onto stack. If the car behind arrives faster (smaller time) than the car ahead, they become one fleet — pop the car behind. The stack size at the end is the number of fleets.

$$
T(n) = O(n \log n), \quad S(n) = O(n)
$$

Sorting dominates; the stack pass is $O(n)$.

### Code

```python
class Solution:
    def carFleet(self, target: int, position: list[int], speed: list[int]) -> int:
        pair = sorted(zip(position, speed), reverse=True)
        stack = []

        for p, s in pair:
            time = (target - p) / s
            if not stack or time > stack[-1]:
                stack.append(time)
        return len(stack)
```

```go
func carFleet(target int, position []int, speed []int) int {
	pair := []carInfo{}
	stack := []float32{}
	for i, _ := range position {
		pair = append(pair, carInfo{position[i], speed[i]})
	}

	sort.Slice(pair, func(i, j int) bool {
		return pair[i].pos < pair[j].pos
	})

	for i := len(pair) - 1; i >= 0; i-- {
		stack = append(stack, float32(target-pair[i].pos)/float32(pair[i].spd))
		if len(stack) >= 2 && stack[len(stack)-1] <= stack[len(stack)-2] {
			stack = stack[:len(stack)-1]
		}
	}
	return len(stack)
}

type carInfo struct {
	pos int
	spd int
}
```

```rust
impl Solution {
    pub fn car_fleet(target: i32, position: Vec<i32>, speed: Vec<i32>) -> i32 {
        let mut position_speed_pair: Vec<(f64, f64)> = position
            .iter()
            .map(|x| *x as f64)
            .zip(speed.iter().map(|x| *x as f64))
            .collect();

        position_speed_pair.sort_by(|a, b| a.0.partial_cmp(&b.0).unwrap());

        let mut stack = vec![];
        for (pos, speed) in position_speed_pair.iter().rev() {
            stack.push((target as f64 - pos) / speed);
            if stack.len() >= 2 && stack.last() <= stack.get(stack.len() - 2) {
                stack.pop();
            }
        }
        stack.len() as i32
    }
}
```

```typescript
function carFleet(target: number, position: number[], speed: number[]): number {
    const combined = position
        .map((item, index) => {
            return [item, speed[index]];
        })
        .sort((a, b) => a[0] - b[0]);

    const stack: number[] = [];

    for (let i = combined.length - 1; i > -1; i--) {
        const p = combined[i][0];
        const s = combined[i][1];

        stack.push((target - p) / s);

        if (
            stack.length >= 2 &&
            stack[stack.length - 1] <= stack[stack.length - 2]
        ) {
            stack.pop();
        }
    }

    return stack.length;
}
```

---

## Largest Rectangle in Histogram — Leetcode 84

Given an array of integers `heights` representing the histogram's bar height where the width of each bar is $1$, return the area of the largest rectangle in the histogram.

### Approach — Monotonic Increasing Stack

Stack stores (start_index, height). When current height < stack top height, pop and compute area:

$$
\text{area} = \text{height} \times (i - \text{start\_index})
$$

The start index extends backward when taller elements are popped (the current height could have extended further left through them). After processing all bars, pop remaining elements using the full histogram width.

$$
T(n) = O(n), \quad S(n) = O(n)
$$

### Code

```python
class Solution:
    def largestRectangleArea(self, heights: list[int]) -> int:
        maxArea = 0
        stack = []

        for i, h in enumerate(heights):
            start = i
            while stack and stack[-1][1] > h:
                start, height = stack.pop()
                maxArea = max(maxArea, height * (i - start))
            stack.append((start, h))

        for start, h in stack:
            maxArea = max(maxArea, h * (len(heights) - start))
        return maxArea
```

```go
type StackValue struct {
	index  int
	height int
}

func largestRectangleArea(heights []int) int {
	stack := []StackValue{} // pair: {index, height}
	maxArea := 0
	var start int

	for i, h := range heights {
		start = i
		for len(stack) != 0 && stack[len(stack)-1].height > h {
			index, height := stack[len(stack)-1].index, stack[len(stack)-1].height
			stack = stack[0 : len(stack)-1] //pop top from stack
			maxArea = max(maxArea, height*(i-index))
			start = index
		}
		stack = append(stack, StackValue{start, h})
	}

	for _, h := range stack {
		maxArea = max(maxArea, h.height*(len(heights)-h.index))
	}
	return maxArea
}

func max(a, b int) int {
	if a > b {
		return a
	}
	return b
}
```

```rust
impl Solution {
    pub fn largest_rectangle_area(mut heights: Vec<i32>) -> i32 {
        let mut res: i32 = 0;
        let mut stack: Vec<usize> = Vec::new();
        heights.push(0);
        heights.insert(0, 0);

        for (i, h) in heights.iter().enumerate() {
            while stack.len() > 0 && heights[*stack.iter().last().unwrap()] > *h {
                let j = stack.pop().unwrap();
                let width = (i - stack[stack.len() - 1] - 1) as i32;
                let size = width * heights[j];
                res = res.max(size);
            }
            stack.push(i);
        }

        return res;
    }
}
```

```typescript
function largestRectangleArea(heights: number[]): number {
    let largestArea = 0;
    let stack = [];

    for (let i = 0; i < heights.length; i++) {
        let start = i;

        while (stack.length > 0 && stack[stack.length - 1][1] > heights[i]) {
            let [lastI, lastH] = stack.pop();
            largestArea = Math.max(largestArea, lastH * (i - lastI));
            start = lastI;
        }
        stack.push([start, heights[i]]);
    }

    for (let j = 0; j < stack.length; j++) {
        let currArea = stack[j][1] * (heights.length - stack[j][0]);
        largestArea = Math.max(largestArea, currArea);
    }

    return largestArea;
}
```

---

# Linked List

---

## Reverse Linked List — Leetcode 206

Given the `head` of a singly linked list, reverse the list and return the reversed list.

### Approach — Iterative

Track three pointers: `prev`, `curr`, `next`. At each step, redirect `curr.next` to `prev`, then advance all three.

$$
T(n) = O(n), \quad S(n) = O(1)
$$

### Code

```python
class Solution:
    def reverseList(self, head: Optional[ListNode]) -> Optional[ListNode]:
        prev, curr = None, head

        while curr:
            nxt = curr.next
            curr.next = prev
            prev = curr
            curr = nxt
        return prev
```

```go
/**
 * Definition for singly-linked list.
 * type ListNode struct {
 *     Val int
 *     Next *ListNode
 * }
 */
func reverseList(head *ListNode) *ListNode {
	if head == nil || head.Next == nil {
		return head
	}

	reversedListHead := reverseList(head.Next)
	head.Next.Next = head
	head.Next = nil
	return reversedListHead
}

// Iterative version
// func reverseList(head *ListNode) *ListNode {
//     var prev *ListNode
//     curr := head
//
//     for curr != nil {
//         tmp := curr.Next
//         curr.Next = prev
//         prev = curr
//         curr = tmp
//     }
//
//     return prev
// }
```

```rust
impl Solution {
    pub fn reverse_list(mut head: Option<Box<ListNode>>) -> Option<Box<ListNode>> {
        let (mut prev, mut curr) = (None, head);
        while let Some(mut node) = curr{
            curr = node.next;
            node.next = prev;
            prev = Some(node);
        } 
        pre
    }
}
```

```typescript
/**
 * Definition for singly-linked list.
 * class ListNode {
 *     val: number
 *     next: ListNode | null
 *     constructor(val?: number, next?: ListNode | null) {
 *         this.val = (val===undefined ? 0 : val)
 *         this.next = (next===undefined ? null : next)
 *     }
 * }
 */

function reverseList(head: ListNode | null): ListNode | null {
    let prev: ListNode | null = null;

    while (head) {
        let ele = head.next;
        head.next = prev;
        prev = head;
        head = ele;
    }
    return prev;
}
```

---

## Merge Two Sorted Lists — Leetcode 21

Given the heads of two sorted linked lists, merge them into a single sorted list and return the head.

### Approach — Dummy Head

Use a dummy node and a pointer. Compare the two heads, attach the smaller node, advance that pointer. Attach the remaining non-null list at the end.

$$
T(n) = O(m + n), \quad S(n) = O(1)
$$

### Code

```python
class Solution:
    def mergeTwoLists(self, list1: Optional[ListNode], list2: Optional[ListNode]) -> Optional[ListNode]:
        dummy = ListNode()
        curr = dummy

        while list1 and list2:
            if list1.val <= list2.val:
                curr.next = list1
                list1 = list1.next
            else:
                curr.next = list2
                list2 = list2.next
            curr = curr.next
        curr.next = list1 or list2
        return dummy.next
```

```go
/**
 * Definition for singly-linked list.
 * type ListNode struct {
 *     Val int
 *     Next *ListNode
 * }
 */
func mergeTwoLists(l1 *ListNode, l2 *ListNode) *ListNode {
	if l1 == nil {
		return l2
	}

	if l2 == nil {
		return l1
	}

	ptr1, ptr2 := l1, l2

	result := new(ListNode)

	temp := result

	for ptr1 != nil && ptr2 != nil {
		if ptr1.Val < ptr2.Val {
			temp.Next = ptr1
			temp = temp.Next
			ptr1 = ptr1.Next
		} else {
			temp.Next = ptr2
			temp = temp.Next
			ptr2 = ptr2.Next
		}
	}

	for ptr1 != nil{
		temp.Next = ptr1
		temp = temp.Next
		ptr1 = ptr1.Next
	}

	for ptr2 != nil{
		temp.Next = ptr2
		temp = temp.Next
		ptr2 = ptr2.Next
	}

	result = result.Next
	return result
}
```

```rust
impl Solution {
    pub fn merge_two_lists(
        list1: Option<Box<ListNode>>,
        list2: Option<Box<ListNode>>,
    ) -> Option<Box<ListNode>> {
        match (list1, list2) {
            (Some(list1), None) => Some(list1),
            (None, Some(list2)) => Some(list2),
            (None, None) => None,
            (Some(l1), Some(l2)) => {
                if l1.val < l2.val {
                    return Some(Box::new(ListNode {
                        val: l1.val,
                        next: Solution::merge_two_lists(l1.next, Some(l2)),
                    }));
                } else {
                    return Some(Box::new(ListNode {
                        val: l2.val,
                        next: Solution::merge_two_lists(Some(l1), l2.next),
                    }));
                }
            }
        }
    }
}

//without recursion
impl Solution {
    pub fn merge_two_lists(
        mut l1: Option<Box<ListNode>>,
        mut l2: Option<Box<ListNode>>,
    ) -> Option<Box<ListNode>> {
        // Tail is the rightmost part of l1 that we keep swapping
        let mut tail = &mut l1;
        while l2.is_some() {
            if tail.is_none() || l2.as_ref()?.val < tail.as_ref()?.val {
                // Keep swapping the end part of l1
                // so that the smallest nodes appear
                // first in l1
                std::mem::swap(tail, &mut l2);
            }
            tail = &mut tail.as_mut()?.next;
        }
        l1
    }
}
```

```typescript
/**
 * Definition for singly-linked list.
 * class ListNode {
 *     val: number
 *     next: ListNode | null
 *     constructor(val?: number, next?: ListNode | null) {
 *         this.val = (val===undefined ? 0 : val)
 *         this.next = (next===undefined ? null : next)
 *     }
 * }
 */

function mergeTwoLists(
    list1: ListNode | null,
    list2: ListNode | null,
): ListNode | null {
    let dummyList: ListNode = new ListNode(0);
    let currentNode: ListNode = dummyList;

    while (list1 !== null && list2 !== null) {
        if (list1.val < list2.val) {
            currentNode.next = list1;
            list1 = list1.next;
        } else {
            currentNode.next = list2;
            list2 = list2.next;
        }

        currentNode = currentNode.next;
    }

    if (list1 !== null) currentNode.next = list1;
    if (list2 !== null) currentNode.next = list2;

    return dummyList.next;
}
```

---

## Reorder List — Leetcode 143

Given the head of a singly linked list: $L_0 \to L_1 \to \cdots \to L_{n-1} \to L_n$, reorder it to: $L_0 \to L_n \to L_1 \to L_{n-1} \to L_2 \to \cdots$. Do it in-place.

### Approach — Find Mid + Reverse + Merge

1. **Find middle** with slow/fast pointers
2. **Reverse** the second half
3. **Merge** the two halves by interleaving nodes

$$
T(n) = O(n), \quad S(n) = O(1)
$$

### Code

```python
class Solution:
    def reorderList(self, head: Optional[ListNode]) -> None:
        slow, fast = head, head
        while fast.next and fast.next.next:
            slow = slow.next
            fast = fast.next.next

        prev, curr = None, slow.next
        slow.next = None
        while curr:
            nxt = curr.next
            curr.next = prev
            prev = curr
            curr = nxt

        first, second = head, prev
        while second:
            tmp1, tmp2 = first.next, second.next
            first.next = second
            second.next = tmp1
            first = tmp1
            second = tmp2
```

```go
/**
 * Definition for singly-linked list.
 * type ListNode struct {
 *     Val int
 *     Next *ListNode
 * }
 */
 func reorderList(head *ListNode)  {
    slow := head
    fast := head.Next
    
    for fast != nil && fast.Next != nil {
        fast = fast.Next.Next
        slow = slow.Next
    }
    
    reversed := reverse(slow.Next)
    slow.Next = nil
    
    curr := head
    
    for curr != nil && reversed != nil {
        next := curr.Next
        revNext := reversed.Next
        curr.Next = reversed
        reversed.Next = next
        curr = next
        reversed = revNext
    }
}

func reverse(node *ListNode) *ListNode {
    var prev, curr *ListNode = nil, node
    
    for curr != nil {
        next := curr.Next
        curr.Next = prev
        prev = curr
        curr = next
    }
    
    return prev
}
```

```rust
impl Solution {
    pub fn reorder_list(mut head: &mut Option<Box<ListNode>>) {
        let mut length = 0;
        let mut list = head.as_mut();
        // find the total length of the list
        // Using the slow & fast pointer is probably not possible
        while let Some(node) = list {
            length += 1;
            list = node.next.as_mut();
        }
        // if length is less than or equal to 2 then exit the function
        if length <= 2 {
            return;
        }
        // find the middle node to split the list
        let mut mid = head.as_mut();
        for _ in 0..length / 2 {
            mid = match mid {
                None => unreachable!("Traversing half of the list. Cannot reach the end."),
                Some(node) => node.next.as_mut(),
            }
        }
        // Tail is the right half of the list.
        // Here we use take() to break the linked list
        // so the end of the first half now points to None
        // and tail holds the second half of the linked list
        let mut tail = mid.expect("Mid cannot be None.").as_mut().next.take();
        // reverse the tail
        let mut reversed: Option<Box<ListNode>> = None;
        while let Some(mut node) = tail {
            tail = node.next;
            node.next = reversed;
            reversed = Some(node);
        }
        // merge the first half(head) & the second reversed half(reversed)
        // This solution to merge two linked lists is clever
        // https://leetcode.com/problems/merge-two-sorted-lists/solutions/2947855/simple-and-efficient-rust-8-liner/
        // mover is the variable that traverses and modifies "head"
        let mut mover: &mut _ = &mut reversed;
        while head.is_some() {
            std::mem::swap(mover, &mut head);
            mover = &mut mover.as_mut().unwrap().next;
        }
        std::mem::swap(head, &mut reversed);
    }
}
```

```typescript
/**
 * Definition for singly-linked list.
 * class ListNode {
 *     val: number
 *     next: ListNode | null
 *     constructor(val?: number, next?: ListNode | null) {
 *         this.val = (val===undefined ? 0 : val)
 *         this.next = (next===undefined ? null : next)
 *     }
 * }
 */

/**
 Do not return anything, modify head in-place instead.
 */
function reorderList(head: ListNode | null): void {
    let slow: ListNode | null | undefined = head;
    let fast: ListNode | null | undefined = head?.next;

    while (fast && fast.next) {
        slow = slow?.next;
        fast = fast?.next?.next;
    }

    // reverse second half
    if (!(slow && slow.next)) return;
    let second: ListNode | null = slow.next;
    slow.next = null;
    let prev: ListNode | null = null;
    while (second) {
        let temp = second.next;
        second.next = prev;
        prev = second;
        second = temp;
    }

    // merge two halfs
    let first: any = head;
    second = prev;
    while (second) {
        let temp1 = first.next;
        let temp2 = second.next;
        first.next = second;
        second.next = temp1;
        first = temp1;
        second = temp2;
    }
}
```

---

## Remove Nth Node From End of List — Leetcode 19

Given the `head` of a linked list, remove the $n$-th node from the end and return the head.

### Approach — Two Pointer Gap

Advance the first pointer $n$ steps. Then move both pointers together. When the first reaches the end, the second is just before the target node.

$$
T(n) = O(L), \quad S(n) = O(1)
$$

where $L$ is the list length.

### Code

```python
class Solution:
    def removeNthFromEnd(self, head: Optional[ListNode], n: int) -> Optional[ListNode]:
        dummy = ListNode(0, head)
        fast = dummy
        for _ in range(n):
            fast = fast.next

        slow = dummy
        while fast.next:
            fast = fast.next
            slow = slow.next
        slow.next = slow.next.next
        return dummy.next
```

```go
/**
 * Definition for singly-linked list.
 * type ListNode struct {
 *     Val int
 *     Next *ListNode
 * }
 */
func removeNthFromEnd(head *ListNode, n int) *ListNode {
    if head == nil {
        return head
    }
    
    slow, fast := head, head
    for n > 0 {
        fast = fast.Next
        n--
    }
    
    if fast == nil {
        return slow.Next
    }
    
    for fast.Next != nil {
        slow = slow.Next
        fast = fast.Next
    }
    
    slow.Next = slow.Next.Next
    return head
}
```

```rust
impl Solution {
    pub fn remove_nth_from_end(head: Option<Box<ListNode>>, n: i32) -> Option<Box<ListNode>> {
        let mut dummy = Box::new(ListNode { val: 0, next: head.clone() });
        let (mut left, mut right) = (dummy.as_mut(), head);
    
        let mut n = n;
        while n > 0 && right.is_some() {
            right = right.unwrap().next;
            n -= 1;
        }
    
        while let Some(r) = right {
            left = left.next.as_mut().unwrap();
            right = r.next;
        }
    
        left.next = left.next.take().unwrap().next.take();
    
        dummy.next
    }
}
```

```typescript
/**
 * Definition for singly-linked list.
 * class ListNode {
 *     val: number
 *     next: ListNode | null
 *     constructor(val?: number, next?: ListNode | null) {
 *         this.val = (val===undefined ? 0 : val)
 *         this.next = (next===undefined ? null : next)
 *     }
 * }
 */

function removeNthFromEnd(head: ListNode | null, n: number): ListNode | null {
    let dummy: ListNode = new ListNode(0, head);
    let left = dummy;
    let right = head;

    while (n > 0) {
        right = right.next;
        n -= 1;
    }

    while (right) {
        left = left.next;
        right = right.next;
    }

    // delete
    left.next = left.next.next;
    return dummy.next;
}
```

---

## Copy List with Random Pointer — Leetcode 138

A linked list where each node has a `next` pointer and a `random` pointer. Construct a deep copy of the list.

### Approach — Two-Pass HashMap

**Pass 1:** Create a copy of each node and store `original -> copy` in a HashMap.
**Pass 2:** Connect `next` and `random` pointers using the HashMap.

$$
T(n) = O(n), \quad S(n) = O(n)
$$

### Code

```python
class Solution:
    def copyRandomList(self, head: 'Optional[Node]') -> 'Optional[Node]':
        if not head:
            return None

        old_to_copy = {None: None}
        curr = head
        while curr:
            old_to_copy[curr] = Node(curr.val)
            curr = curr.next

        curr = head
        while curr:
            copy = old_to_copy[curr]
            copy.next = old_to_copy[curr.next]
            copy.random = old_to_copy[curr.random]
            curr = curr.next

        return old_to_copy[head]
```

```go
func copyRandomList(head *Node) *Node {
    oldToCopy := make(map[*Node]*Node)
    
    cur := head
    for cur != nil {
        clone := &Node{Val: cur.Val}
        oldToCopy[cur] = clone
        cur = cur.Next
    }
    cur = head
    for cur != nil {
        clone := oldToCopy[cur]
        clone.Next = oldToCopy[cur.Next]
        clone.Random = oldToCopy[cur.Random]
        cur = cur.Next
    }
    return oldToCopy[head]
}
```

```rust
use std::collections::HashMap;
use std::rc::Rc;
use std::cell::RefCell;

impl Solution {
    pub fn copyRandomList(head: Option<Rc<RefCell<Node>>>) -> Option<Rc<RefCell<Node>>> {
        let mut map: HashMap<*const RefCell<Node>, Rc<RefCell<Node>>> = HashMap::new();
        let mut curr = head.clone();
        while let Some(node) = curr {
            let ptr = Rc::as_ptr(&node);
            map.insert(ptr, Rc::new(RefCell::new(Node::new(node.borrow().val))));
            curr = node.borrow().next.clone();
        }
        curr = head.clone();
        while let Some(node) = curr {
            let ptr = Rc::as_ptr(&node);
            if let Some(copy_node) = map.get(&ptr) {
                if let Some(next) = &node.borrow().next {
                    copy_node.borrow_mut().next = map.get(&Rc::as_ptr(next)).cloned();
                }
                if let Some(random) = &node.borrow().random {
                    copy_node.borrow_mut().random = map.get(&Rc::as_ptr(random)).cloned();
                }
            }
            curr = node.borrow().next.clone();
        }
        head.as_ref().and_then(|node| map.get(&Rc::as_ptr(node)).cloned())
    }
}
```

```rust
use std::collections::HashMap;
use std::rc::Rc;
use std::cell::RefCell;

impl Solution {
    pub fn copyRandomList(head: Option<Rc<RefCell<Node>>>) -> Option<Rc<RefCell<Node>>> {
        let mut map: HashMap<*const RefCell<Node>, Rc<RefCell<Node>>> = HashMap::new();
        let mut curr = head.clone();
        while let Some(node) = curr {
            let ptr = Rc::as_ptr(&node);
            map.insert(ptr, Rc::new(RefCell::new(Node::new(node.borrow().val))));
            curr = node.borrow().next.clone();
        }
        curr = head.clone();
        while let Some(node) = curr {
            let ptr = Rc::as_ptr(&node);
            if let Some(copy_node) = map.get(&ptr) {
                if let Some(next) = &node.borrow().next {
                    copy_node.borrow_mut().next = map.get(&Rc::as_ptr(next)).cloned();
                }
                if let Some(random) = &node.borrow().random {
                    copy_node.borrow_mut().random = map.get(&Rc::as_ptr(random)).cloned();
                }
            }
            curr = node.borrow().next.clone();
        }
        head.as_ref().and_then(|node| map.get(&Rc::as_ptr(node)).cloned())
    }
}
```

```typescript
function copyRandomList(head: Node | null): Node | null {
    let hash = new Map<Node, Node>();

    let newHead = new Node(0);

    let itr = head;

    let itrN = newHead;

    while (itr !== null) {
        let newN = new Node(itr.val);
        itrN.next = newN;
        itrN = newN;
        hash.set(itr, newN);

        itr = itr.next;
    }

    itr = head;
    while (itr !== null) {
        let inNew = hash.get(itr);
        if (itr.random !== null) {
            let inNewRand = hash.get(itr.random);
            inNew.random = inNewRand;
        }
        itr = itr.next;
    }

    return newHead.next;
}
```

---

## Add Two Numbers — Leetcode 2

Given two non-empty linked lists representing two non-negative integers in reverse order, return the sum as a linked list.

### Approach — Elementary Addition with Carry

Iterate through both lists simultaneously. At each step, sum the two digits plus carry. The new digit is `sum % 10` and the carry is `sum // 10`. Continue while either list or carry remains.

$$
T(n) = O(\max(m, n)), \quad S(n) = O(\max(m, n))
$$

### Code

```python
class Solution:
    def addTwoNumbers(self, l1: Optional[ListNode], l2: Optional[ListNode]) -> Optional[ListNode]:
        dummy = ListNode()
        curr = dummy
        carry = 0

        while l1 or l2 or carry:
            v1 = l1.val if l1 else 0
            v2 = l2.val if l2 else 0
            val = v1 + v2 + carry
            carry = val // 10
            curr.next = ListNode(val % 10)
            curr = curr.next
            l1 = l1.next if l1 else None
            l2 = l2.next if l2 else None
        return dummy.next
```

```go
func addTwoNumbers(l1 *ListNode, l2 *ListNode) *ListNode {
	var dummy = new(ListNode)
	var l3 **ListNode = &dummy
	var carry int
	list1 := l1
	list2 := l2

	for (list1 != nil) || (list2 != nil) {
		l3 = &((*l3).Next)
		*l3 = new(ListNode)
		var sum int

		if list1 != nil {
			sum += list1.Val
			list1 = list1.Next
		}

		if list2 != nil {
			sum += list2.Val
			list2 = list2.Next
		}

		(*l3).Val = (sum + carry) % 10
		carry = (sum + carry) / 10
	}

	if carry > 0 {
		l3 = &((*l3).Next)
		*l3 = new(ListNode)
		(*l3).Val = carry
	}

	return dummy.Next
}
```

```rust
impl Solution {
    pub fn add_two_numbers(l1: Option<Box<ListNode>>, l2: Option<Box<ListNode>>) -> Option<Box<ListNode>> {
        let (mut l1, mut l2) = (l1.as_ref(), l2.as_ref());
        let mut dummy = Box::new(ListNode { val: 0, next: None });
        let mut cur = dummy.as_mut();
        let mut carry = 0;
    
        while l1.is_some() || l2.is_some() || carry > 0 {
            let val1 = l1.map(|n| n.val).unwrap_or_default();
            let val2 = l2.map(|n| n.val).unwrap_or_default();
    
            let sum = val1 + val2 + carry;
            carry = sum / 10;
            cur.next = Some(Box::new(ListNode { val: sum % 10, next:  None }));
            cur = cur.next.as_mut().unwrap();
    
            if let Some(node) = l1 { l1 = node.next.as_ref() }
            if let Some(node) = l2 { l2 = node.next.as_ref() }
        }
    
        dummy.next
    }
}
```

```typescript
/**
 * Definition for singly-linked list.
 * class ListNode {
 *     val: number
 *     next: ListNode | null
 *     constructor(val?: number, next?: ListNode | null) {
 *         this.val = (val===undefined ? 0 : val)
 *         this.next = (next===undefined ? null : next)
 *     }
 * }
 */

function addTwoNumbers(
    l1: ListNode | null,
    l2: ListNode | null,
): ListNode | null {
    let dummyNode: ListNode = new ListNode();
    let currentNode: ListNode = dummyNode;
    let carry: number = 0;

    while (l1 !== null || l2 !== null || carry !== 0) {
        const val1 = l1 !== null ? l1.val : 0;
        const val2 = l2 !== null ? l2.val : 0;

        const sum: number = val1 + val2 + carry;
        const value: number = sum % 10;
        const newLinkedList: ListNode = new ListNode(value);
        currentNode.next = newLinkedList;
        currentNode = newLinkedList;
        carry = Math.floor(sum / 10);

        l1 = l1 !== null ? l1.next : null;
        l2 = l2 !== null ? l2.next : null;
    }

    return dummyNode.next;
}
```

---

## Linked List Cycle — Leetcode 141

Given `head`, determine if the linked list has a cycle. A cycle exists if some node in the list can be reached again by continuously following `next`.

### Approach — Floyd's Tortoise and Hare

Use two pointers: slow moves 1 step, fast moves 2 steps. If they meet, a cycle exists. If fast reaches `None`, no cycle.

$$
T(n) = O(n), \quad S(n) = O(1)
$$

### Code

```python
class Solution:
    def hasCycle(self, head: Optional[ListNode]) -> bool:
        slow, fast = head, head

        while fast and fast.next:
            slow = slow.next
            fast = fast.next.next
            if slow == fast:
                return True
        return False
```

```go
func hasCycle(head *ListNode) bool {
	if head == nil || head.Next == nil {
        return false
    }
    slow := head
    fast := head
    for fast != nil && fast.Next != nil {
        slow = slow.Next
        fast = fast.Next.Next
        if slow == fast {
            return true
        }
    }
    return false
}
```

```rust
impl Solution {
    pub fn has_cycle(head: *mut ListNode) -> bool {
        unsafe {
            let mut slow = head;
            let mut fast = head;
            while !fast.is_null() && !(*fast).next.is_null() {
                slow = (*slow).next;
                fast = (*(*fast).next).next;
                if slow == fast {
                    return true;
                }
            }
        }
        false
    }
}
```

```typescript
/**
 * Definition for singly-linked list.
 * class ListNode {
 *     val: number
 *     next: ListNode | null
 *     constructor(val?: number, next?: ListNode | null) {
 *         this.val = (val===undefined ? 0 : val)
 *         this.next = (next===undefined ? null : next)
 *     }
 * }
 */

function hasCycle(head: ListNode | null): boolean {
    let slow = head;
    let fast = head;

    while (fast && fast.next) {
        if (slow) {
            slow = slow.next;
        }
        fast = fast.next.next;
        if (slow == fast) {
            return true;
        }
    }

    return false;
}
```

---

## Find the Duplicate Number — Leetcode 287

Given an array of $n + 1$ integers where each integer is in the range $[1, n]$, find the one repeated element. Do not modify the array and use $O(1)$ extra space.

### Approach — Floyd's Cycle Detection

Treat each value as a pointer to the next index. The duplicate creates a cycle entry point. Phase 1: find intersection of slow/fast. Phase 2: find cycle entry by moving one pointer from head and one from intersection, both at speed 1.

$$
T(n) = O(n), \quad S(n) = O(1)
$$

### Code

```python
class Solution:
    def findDuplicate(self, nums: list[int]) -> int:
        slow, fast = nums[0], nums[0]

        while True:
            slow = nums[slow]
            fast = nums[nums[fast]]
            if slow == fast:
                break

        slow = nums[0]
        while slow != fast:
            slow = nums[slow]
            fast = nums[fast]
        return slow
```

```go
func findDuplicate(nums []int) int {
    slow, fast := nums[0], nums[nums[0]]
    
    for slow != fast {
        slow = nums[slow]
        fast = nums[nums[fast]]
    }
    
    slow = 0
    for slow != fast {
        slow = nums[slow]
        fast = nums[fast]
    }
    return slow
}
```

```rust
impl Solution {
    pub fn find_duplicate(nums: Vec<i32>) -> i32 {
        let (mut slow, mut fast) = (nums[0], nums[nums[0] as usize]);
        while slow != fast {
            slow = nums[slow as usize];
            fast = nums[nums[fast as usize] as usize];
        }
    
        slow = 0;
        while slow != fast {
            slow = nums[slow as usize];
            fast = nums[fast as usize];
        }
    
        slow
    }
}
```

```typescript
/**
 * Definition for singly-linked list.
 * class ListNode {
 *     val: number
 *     next: ListNode | null
 *     constructor(val?: number, next?: ListNode | null) {
 *         this.val = (val===undefined ? 0 : val)
 *         this.next = (next===undefined ? null : next)
 *     }
 * }
 */

function findDuplicate(nums: number[]): number {
    let slow = 0;
    let fast = 0;
    while (true) {
        slow = nums[slow];
        fast = nums[nums[fast]];
        if (slow == fast) {
            break;
        }
    }
    let slow2 = 0;

    while (true) {
        slow = nums[slow];
        slow2 = nums[slow2];
        if (slow == slow2) {
            break;
        }
    }
    return slow;
}
```

---

## LRU Cache — Leetcode 146

Design a data structure that follows the Least Recently Used (LRU) cache constraints: `get(key)` and `put(key, value)` in $O(1)$ time.

### Approach — HashMap + Doubly Linked List

Maintain a HashMap from keys to doubly linked list nodes. The list tracks usage order: most recent at the tail, least recent at the head. On access, move node to tail. On capacity overflow, remove from head.

$$
T(\text{get}) = T(\text{put}) = O(1)
$$
$$
S(n) = O(\text{capacity})
$$

### Code

```python
class Node:
    def __init__(self, key=0, val=0):
        self.key, self.val = key, val
        self.prev = self.next = None

class LRUCache:
    def __init__(self, capacity: int):
        self.cap = capacity
        self.cache = {}
        self.left, self.right = Node(), Node()
        self.left.next, self.right.prev = self.right, self.left

    def _remove(self, node):
        node.prev.next = node.next
        node.next.prev = node.prev

    def _add(self, node):
        node.prev = self.right.prev
        node.next = self.right
        self.right.prev.next = node
        self.right.prev = node

    def get(self, key: int) -> int:
        if key in self.cache:
            node = self.cache[key]
            self._remove(node)
            self._add(node)
            return node.val
        return -1

    def put(self, key: int, value: int) -> None:
        if key in self.cache:
            self._remove(self.cache[key])
        node = Node(key, value)
        self._add(node)
        self.cache[key] = node
        if len(self.cache) > self.cap:
            lru = self.left.next
            self._remove(lru)
            del self.cache[lru.key]
```

```go
type Node struct {
    key int
    val int
    prev *Node
    next *Node
}

type LRUCache struct {
    capacity int
    cache map[int]*Node
    left *Node
    right *Node
}


func Constructor(capacity int) LRUCache {
    ret := LRUCache {
        capacity: capacity,
        cache: make(map[int]*Node),
        
        left: &Node{key: 0, val: 0},
        right: &Node{key: 0, val: 0}}
    ret.left.next, ret.right.prev = ret.right, ret.left
    return ret
}

func (this *LRUCache) Remove(node *Node) {
    prev, nxt := node.prev, node.next
    prev.next, nxt.prev = nxt, prev
}

func (this *LRUCache) Insert(node *Node) {
    prev, nxt := this.right.prev, this.right
    nxt.prev = node
    prev.next = nxt.prev
    node.next, node.prev = nxt, prev
}

func (this *LRUCache) Get(key int) int {
    if _, ok := this.cache[key]; ok {
        this.Remove(this.cache[key])
        this.Insert(this.cache[key])
        return this.cache[key].val
    }
    return -1
}


func (this *LRUCache) Put(key int, value int)  {
    if _, ok := this.cache[key]; ok {
        this.Remove(this.cache[key])
    }
    this.cache[key] = &Node{key: key, val: value}
    this.Insert(this.cache[key])
    
    if len(this.cache) > this.capacity {
        // remove from the list and delete the LRU from hashmap
        lru := this.left.next
        this.Remove(lru)
        delete(this.cache, lru.key)
    }
}
```

```rust
use std::collections::HashMap;
use std::rc::Rc;
use std::cell::RefCell;

struct Node {
    key: i32,
    val: i32,
    prev: Option<Rc<RefCell<Node>>>,
    next: Option<Rc<RefCell<Node>>>,
}

struct LRUCache {
    cap: usize,
    cache: HashMap<i32, Rc<RefCell<Node>>>,
    head: Rc<RefCell<Node>>,
    tail: Rc<RefCell<Node>>,
}

impl LRUCache {
    fn new(capacity: i32) -> Self {
        let head = Rc::new(RefCell::new(Node { key: 0, val: 0, prev: None, next: None }));
        let tail = Rc::new(RefCell::new(Node { key: 0, val: 0, prev: None, next: None }));
        head.borrow_mut().next = Some(tail.clone());
        tail.borrow_mut().prev = Some(head.clone());

        LRUCache {
            cap: capacity as usize,
            cache: HashMap::new(),
            head,
            tail,
        }
    }

    fn remove(&mut self, node: Rc<RefCell<Node>>) {
        let prev = node.borrow().prev.clone().unwrap();
        let next = node.borrow().next.clone().unwrap();
        prev.borrow_mut().next = Some(next.clone());
        next.borrow_mut().prev = Some(prev);
    }

    fn insert_to_head(&mut self, node: Rc<RefCell<Node>>) {
        let next = self.head.borrow().next.clone().unwrap();
        self.head.borrow_mut().next = Some(node.clone());
        node.borrow_mut().prev = Some(self.head.clone());
        node.borrow_mut().next = Some(next.clone());
        next.borrow_mut().prev = Some(node);
    }

    fn get(&mut self, key: i32) -> i32 {
        if let Some(node) = self.cache.get(&key).cloned() {
            self.remove(node.clone());
            self.insert_to_head(node.clone());
            return node.borrow().val;
        }
        -1
    }

    fn put(&mut self, key: i32, value: i32) {
        if let Some(node) = self.cache.get(&key).cloned() {
            self.remove(node.clone());
        }
        let new_node = Rc::new(RefCell::new(Node { key, val: value, prev: None, next: None }));
        self.cache.insert(key, new_node.clone());
        self.insert_to_head(new_node);

        if self.cache.len() > self.cap {
            let lru = self.tail.borrow().prev.clone().unwrap();
            self.remove(lru.clone());
            let lru_key = lru.borrow().key;
            self.cache.remove(&lru_key);
        }
    }
}
```

```rust
use std::collections::HashMap;
use std::rc::Rc;
use std::cell::RefCell;

struct Node {
    key: i32,
    val: i32,
    prev: Option<Rc<RefCell<Node>>>,
    next: Option<Rc<RefCell<Node>>>,
}

struct LRUCache {
    cap: usize,
    cache: HashMap<i32, Rc<RefCell<Node>>>,
    head: Rc<RefCell<Node>>,
    tail: Rc<RefCell<Node>>,
}

impl LRUCache {
    fn new(capacity: i32) -> Self {
        let head = Rc::new(RefCell::new(Node { key: 0, val: 0, prev: None, next: None }));
        let tail = Rc::new(RefCell::new(Node { key: 0, val: 0, prev: None, next: None }));
        head.borrow_mut().next = Some(tail.clone());
        tail.borrow_mut().prev = Some(head.clone());

        LRUCache {
            cap: capacity as usize,
            cache: HashMap::new(),
            head,
            tail,
        }
    }

    fn remove(&mut self, node: Rc<RefCell<Node>>) {
        let prev = node.borrow().prev.clone().unwrap();
        let next = node.borrow().next.clone().unwrap();
        prev.borrow_mut().next = Some(next.clone());
        next.borrow_mut().prev = Some(prev);
    }

    fn insert_to_head(&mut self, node: Rc<RefCell<Node>>) {
        let next = self.head.borrow().next.clone().unwrap();
        self.head.borrow_mut().next = Some(node.clone());
        node.borrow_mut().prev = Some(self.head.clone());
        node.borrow_mut().next = Some(next.clone());
        next.borrow_mut().prev = Some(node);
    }

    fn get(&mut self, key: i32) -> i32 {
        if let Some(node) = self.cache.get(&key).cloned() {
            self.remove(node.clone());
            self.insert_to_head(node.clone());
            return node.borrow().val;
        }
        -1
    }

    fn put(&mut self, key: i32, value: i32) {
        if let Some(node) = self.cache.get(&key).cloned() {
            self.remove(node.clone());
        }
        let new_node = Rc::new(RefCell::new(Node { key, val: value, prev: None, next: None }));
        self.cache.insert(key, new_node.clone());
        self.insert_to_head(new_node);

        if self.cache.len() > self.cap {
            let lru = self.tail.borrow().prev.clone().unwrap();
            self.remove(lru.clone());
            let lru_key = lru.borrow().key;
            self.cache.remove(&lru_key);
        }
    }
}
```

```typescript
/**
 * Your LRUCache object will be instantiated and called as such:
 * var obj = new LRUCache(capacity)
 * var param_1 = obj.get(key)
 * obj.put(key,value)
 */

type CacheNode = {
    value: number;
    key: number | null;
    next: CacheNode | null;
    prev: CacheNode | null;
};

class LRUCache {
    private size: number;
    private capacity: number;
    private data: Map<number, CacheNode>;
    private head: CacheNode;
    private tail: CacheNode;

    constructor(capacity: number) {
        this.capacity = capacity;
        this.size = 0;

        this.data = new Map();
        // Initialize dummy nodes for convenience
        this.head = { value: 0 } as CacheNode;
        this.tail = { value: 0 } as CacheNode;

        this.head.next = this.tail;
        this.tail.prev = this.head;
    }

    get(key: number): number {
        const node = this.data.get(key);
        if (!node) return -1;

        node.prev.next = node.next;
        node.next.prev = node.prev;

        node.next = this.head.next;
        node.prev = this.head;

        this.head.next.prev = node;
        this.head.next = node;

        return node.value;
    }

    put(key: number, value: number): void {
        let node = this.data.get(key);
        if (!node) {
            this.size++;
            node = { value, key } as CacheNode;
            this.data.set(key, node);
        } else {
            node.value = value;
            node.prev.next = node.next;
            node.next.prev = node.prev;
        }

        node.next = this.head.next;
        node.prev = this.head;

        this.head.next.prev = node;
        this.head.next = node;

        if (this.size > this.capacity) {
            this.evict();
        }
    }

    private evict() {
        this.size--;

        const node = this.tail.prev;

        node.prev.next = node.next;
        node.next.prev = node.prev;

        node.prev = null;
        node.next = null;

        this.data.delete(node.key);
    }
}
```

---

## Merge K Sorted Lists — Leetcode 23

Given an array of `k` linked lists, each sorted in ascending order, merge all into one sorted list.

### Approach — Min Heap

Push the head of each list into a min heap. Pop the smallest, append to result, push its `next` if non-null. Repeat until heap is empty.

$$
T(n) = O(N \log k), \quad S(n) = O(k)
$$

where $N$ is the total number of nodes.

### Code

```python
import heapq

class Solution:
    def mergeKLists(self, lists: list[Optional[ListNode]]) -> Optional[ListNode]:
        heap = []
        for i, l in enumerate(lists):
            if l:
                heapq.heappush(heap, (l.val, i, l))

        dummy = ListNode()
        curr = dummy
        while heap:
            val, i, node = heapq.heappop(heap)
            curr.next = node
            curr = curr.next
            if node.next:
                heapq.heappush(heap, (node.next.val, i, node.next))
        return dummy.next
```

```go
func mergeKLists(lists []*ListNode) *ListNode {
    if lists == nil || len(lists) == 0 {
        return nil
    }
    
    for len(lists) > 1 {
        var mergedLists []*ListNode
        for i := 0; i < len(lists); i += 2 {
            l1 := lists[i]
            var l2 *ListNode
            if (i + 1) < len(lists) {
                l2 = lists[i + 1]
            }
            mergedLists = append(mergedLists, mergeList(l1, l2))
        }
        lists = mergedLists
    }
    return lists[0]
}

func mergeList(l1, l2 *ListNode) *ListNode {
    dummy := &ListNode{}
    tail := dummy
    
    for l1 != nil && l2 != nil {
        if l1.Val < l2.Val {
            tail.Next = l1
            l1 = l1.Next
        } else {
            tail.Next = l2
            l2 = l2.Next
        }
        tail = tail.Next
    }
    if l1 != nil {
        tail.Next = l1
    }
    if l2 != nil {
        tail.Next = l2
    }
    return dummy.Next
}
```

```rust
impl Solution {
    pub fn merge_k_lists(lists: Vec<Option<Box<ListNode>>>) -> Option<Box<ListNode>> {
        fn merge(list1: Option<Box<ListNode>>, list2: Option<Box<ListNode>>) -> Option<Box<ListNode>> {
            match (list1, list2) {
                (None, None) => None,
                (None, Some(l)) | (Some(l), None) => Some(l),
                (Some(l1), Some(l2)) => {
                    if l1.val < l2.val {
                        return Some(Box::new(ListNode {
                            val: l1.val,
                            next: merge(l1.next, Some(l2)),
                        }));
                    }
                    Some(Box::new(ListNode {
                        val: l2.val,
                        next: merge(Some(l1), l2.next),
                    }))
                }
            }
        }
    
        if lists.is_empty() {
            return None;
        }
    
        let mut lists = lists;
    
        while lists.len() > 1 {
            let mut merged = vec![];
            for i in (0..lists.len()).step_by(2) {
                let l1 = lists[i].take();
                let l2 = if i + 1 < lists.len() {
                    lists[i + 1].take()
                } else {
                    None
                };
                merged.push(merge(l1, l2))
            }
            lists = merged;
        }
    
        lists[0].take()
    }
}
```

```typescript
/**
 * Definition for singly-linked list.
 * class ListNode {
 *     val: number
 *     next: ListNode | null
 *     constructor(val?: number, next?: ListNode | null) {
 *         this.val = (val===undefined ? 0 : val)
 *         this.next = (next===undefined ? null : next)
 *     }
 * }
 */

function mergeKLists(lists: Array<ListNode | null>): ListNode | null {
    if (lists.length === 0) return null;

    while (lists.length > 1) {
        let resultList = [];

        for (let i = 0; i < lists.length; i += 2) {
            let list1 = lists[i];
            let list2;
            if (i + 1 > lists.length) list2 = null;
            else list2 = lists[i + 1];
            resultList.push(mergeList(list1, list2));
        }

        lists = resultList;
    }
    return lists[0] || null;
}

function mergeList(
    list1: ListNode | null,
    list2: ListNode | null,
): ListNode | null {
    let dummyNode: ListNode | null = new ListNode();
    let tail = dummyNode;

    while (list1 && list2) {
        if (list1.val < list2.val) {
            tail.next = list1;
            list1 = list1.next;
        } else {
            tail.next = list2;
            list2 = list2.next;
        }
        tail = tail.next;
    }
    tail.next = list1 || list2;

    return dummyNode.next;
}
```

---

## Reverse Nodes in k-Group — Leetcode 25

Given the `head` of a linked list, reverse the nodes `k` at a time and return the modified list. If the number of nodes is not a multiple of $k$, the left-out nodes remain as-is.

### Approach — Count, Reverse Segment, Connect

1. Count nodes to check if $\geq k$ remain
2. Reverse the first $k$ nodes iteratively
3. Connect the reversed segment to the previously reversed part
4. Recurse or iterate for the remaining list

$$
T(n) = O(n), \quad S(n) = O(1)
$$

### Code

```python
class Solution:
    def reverseKGroup(self, head: Optional[ListNode], k: int) -> Optional[ListNode]:
        curr = head
        count = 0
        while curr and count < k:
            curr = curr.next
            count += 1
        if count < k:
            return head

        prev, curr = None, head
        for _ in range(k):
            nxt = curr.next
            curr.next = prev
            prev = curr
            curr = nxt

        head.next = self.reverseKGroup(curr, k)
        return prev
```

```go
func reverseKGroup(head *ListNode, k int) *ListNode {
    dummy := &ListNode{Val: 0, Next: head}
    groupPrev := dummy
    
    for true {
        kth := getKth(groupPrev, k)
        if kth == nil {
            break;
        }
        groupNext := kth.Next
        
        // reverse group
        prev, curr := kth.Next, groupPrev.Next
        for curr != groupNext {
            tmp := curr.Next
            curr.Next = prev
            prev = curr
            curr = tmp
        }
        
        tmp := groupPrev.Next
        groupPrev.Next = kth
        groupPrev = tmp
    }
    return dummy.Next
}

func getKth(curr *ListNode, k int) *ListNode {
    for curr != nil && k > 0 {
        curr = curr.Next
        k -= 1
    }
    return curr
}
```

```rust
impl Solution {
    pub fn reverse_k_group(head: Option<Box<ListNode>>, k: i32) -> Option<Box<ListNode>> {
        let mut dummy = Some(Box::new(ListNode {next: head, val: 0 }));
        let mut cur = dummy.as_mut();

        'outer: loop {
            let mut start = cur.as_mut().unwrap().next.take();
            if start.is_none() {
                break 'outer;
            }

            let mut end = start.as_mut();
            for _ in 0..(k - 1) {
                end = end.unwrap().next.as_mut();

                if end.is_none() {
                    cur.as_mut().unwrap().next = start;
                    break 'outer;
                }
            }

            let mut tail = end.as_mut().unwrap().next.take();
            let end = Solution::reverse(start, tail);
            cur.as_mut().unwrap().next = end;

            for _ in 0..k {
                cur = cur.unwrap().next.as_mut()
            }
        }
        dummy.unwrap().next
    }

    fn reverse(
        mut head: Option<Box<ListNode>>,
        tail: Option<Box<ListNode>>,
    ) -> Option<Box<ListNode>> {
        let mut prev = tail;
        let mut cur = head;

        while let Some(mut cur_node) = cur {
            let mut next = cur_node.next.take();
            cur_node.next = prev.take();
            prev = Some(cur_node);
            cur = next
        }
        prev
    }
}
```

```typescript
/**
 * Definition for singly-linked list.
 * class ListNode {
 *     val: number
 *     next: ListNode | null
 *     constructor(val?: number, next?: ListNode | null) {
 *         this.val = (val===undefined ? 0 : val)
 *         this.next = (next===undefined ? null : next)
 *     }
 * }
 */

function reverseKGroup(head: ListNode | null, k: number): ListNode | null {
    let dummy = new ListNode(0, head);
    let groupPrev = dummy;

    while (true) {
        let kth = getKth(groupPrev, k);
        if (!kth) {
            break;
        }

        let groupNext = kth.next;

        // reverse group
        let prev = kth.next;
        let curr = groupPrev.next;

        while (curr !== groupNext) {
            let temp = curr.next;
            curr.next = prev;
            prev = curr;
            curr = temp;
        }

        let temp = groupPrev.next;
        groupPrev.next = kth;
        groupPrev = temp;
    }

    return dummy.next;
}

function getKth(curr: ListNode | null, k: number): ListNode | null {
    while (curr && k > 0) {
        curr = curr.next;
        k -= 1;
    }

    return curr;
}
```

---

# Trees

---

## Invert Binary Tree — Leetcode 226

Given the `root` of a binary tree, invert the tree and return its root.

### Approach — Recursive DFS

Swap the left and right children of every node, then recursively invert both subtrees.

$$
T(n) = O(n), \quad S(n) = O(h)
$$

where $h$ is the tree height.

### Code

```python
class Solution:
    def invertTree(self, root: Optional[TreeNode]) -> Optional[TreeNode]:
        if not root:
            return None
        root.left, root.right = root.right, root.left
        self.invertTree(root.left)
        self.invertTree(root.right)
        return root
```

```go
/**
 * Definition for a binary tree node.
 * type TreeNode struct {
 *     Val int
 *     Left *TreeNode
 *     Right *TreeNode
 * }
 */
func invertTree(root *TreeNode) *TreeNode {
	if root == nil {
		return root
	}

	left := invertTree(root.Left)
	root.Left = invertTree(root.Right)
	root.Right = left

	return root
}
```

```rust
use std::rc::Rc;
use std::cell::RefCell;
impl Solution {
    pub fn invert_tree(root: Option<Rc<RefCell<TreeNode>>>) -> Option<Rc<RefCell<TreeNode>>> {
        root.map(|node| {
            {
              let mut node_ref = node.borrow_mut();
              let left = node_ref.left.take();
              let right = node_ref.right.take();
              node_ref.right = Solution::invert_tree(left);
              node_ref.left = Solution::invert_tree(right);
            }
            node
        })
    }
}
```

```typescript
/**
 * Definition for a binary tree node.
 * class TreeNode {
 *     val: number
 *     left: TreeNode | null
 *     right: TreeNode | null
 *     constructor(val?: number, left?: TreeNode | null, right?: TreeNode | null) {
 *         this.val = (val===undefined ? 0 : val)
 *         this.left = (left===undefined ? null : left)
 *         this.right = (right===undefined ? null : right)
 *     }
 * }
 */

function invertTree(root: TreeNode | null): TreeNode | null {
    let temp: TreeNode | null;

    if (!root) return null;

    if (root.left || root.right) {
        temp = root.left;
        root.left = invertTree(root.right);
        root.right = invertTree(temp);
    }

    return root;
}
```

---

## Maximum Depth of Binary Tree — Leetcode 104

Given the `root` of a binary tree, return its maximum depth (longest path from root to leaf).

### Approach — Recursive DFS

Base case: null node returns 0. Otherwise return 1 + max(depth of left, depth of right).

$$
T(n) = O(n), \quad S(n) = O(h)
$$

### Code

```python
class Solution:
    def maxDepth(self, root: Optional[TreeNode]) -> int:
        if not root:
            return 0
        return 1 + max(self.maxDepth(root.left), self.maxDepth(root.right))
```

```go
func maxDepth(root *TreeNode) int {
	if root == nil {
		return 0
	}

	left := maxDepth(root.Left)
	right := maxDepth(root.Right)

	if left > right {
		return 1 + left
	}

	return right + 1
}
```

```rust
use std::rc::Rc;
use std::cell::RefCell;
impl Solution {
    pub fn max_depth(root: Option<Rc<RefCell<TreeNode>>>) -> i32 {
        if let Some(root) = root {
            let mut frontier : Vec<(i32, Rc<RefCell<TreeNode>>)> = vec![(1, root)];
            let mut max_depth : i32 = 1;
            
            while let Some((depth, curr)) = frontier.pop() {
                max_depth = depth.max(max_depth);
                
                if let Some(left) = curr.borrow_mut().left.take() {
                    frontier.push((depth + 1, left));
                }
                
                if let Some(right) = curr.borrow_mut().right.take() {
                    frontier.push((depth + 1, right));
                }
            }

            max_depth
        } else {
            0
        }
    }
}
```

```typescript
/**
 * Definition for a binary tree node.
 * class TreeNode {
 *     val: number
 *     left: TreeNode | null
 *     right: TreeNode | null
 *     constructor(val?: number, left?: TreeNode | null, right?: TreeNode | null) {
 *         this.val = (val===undefined ? 0 : val)
 *         this.left = (left===undefined ? null : left)
 *         this.right = (right===undefined ? null : right)
 *     }
 * }
 */

function maxDepth(root: TreeNode | null): number {
    if (!root) return 0;

    return 1 + Math.max(maxDepth(root.left), maxDepth(root.right));
}
```

---

## Diameter of Binary Tree — Leetcode 543

Given the `root` of a binary tree, return the length of the diameter — the longest path between any two nodes (may not pass through root).

### Approach — DFS Returning Height

At each node, compute left height + right height + 2 (edges). Track global max. Return height to parent: 1 + max(left, right).

$$
T(n) = O(n), \quad S(n) = O(h)
$$

### Code

```python
class Solution:
    def diameterOfBinaryTree(self, root: Optional[TreeNode]) -> int:
        self.res = 0

        def dfs(node):
            if not node:
                return -1
            left = dfs(node.left)
            right = dfs(node.right)
            self.res = max(self.res, left + right + 2)
            return 1 + max(left, right)

        dfs(root)
        return self.res
```

```go
/**
 * Definition for a binary tree node.
 * type TreeNode struct {
 *     Val int
 *     Left *TreeNode
 *     Right *TreeNode
 * }
 */
func diameterOfBinaryTree(root *TreeNode) int {
	maxLength := 0
	dfs(root, &maxLength)
	return maxLength
}

func dfs(t *TreeNode, maxLength *int) int {
	if t == nil {
		return 0
	}

	left := dfs(t.Left, maxLength)
	right := dfs(t.Right, maxLength)
	*maxLength = max(*maxLength, left+right)

	return max(left, right) + 1
}

func max(a, b int) int {
	if a > b {
		return a
	}
	return b
}
```

```rust
use std::rc::Rc;
use std::cell::RefCell;
impl Solution {
    pub fn diameter_of_binary_tree(root: Option<Rc<RefCell<TreeNode>>>) -> i32 {
        fn dfs(root: Option<Rc<RefCell<TreeNode>>>) -> (i32, i32) {
            match root {
                None => (0, 0),
                Some(node) => {
                    let (l_diameter, l_max) = dfs(node.borrow().left.clone());
                    let (r_diameter, r_max) = dfs(node.borrow().right.clone());
                    (
                        1 + l_diameter.max(r_diameter),
                        l_max.max(r_max.max(l_diameter + r_diameter)),
                    )
                }
            }
        }
    
        dfs(root).1
    }
}
```

```typescript
/**
 * Definition for a binary tree node.
 * class TreeNode {
 *     val: number
 *     left: TreeNode | null
 *     right: TreeNode | null
 *     constructor(val?: number, left?: TreeNode | null, right?: TreeNode | null) {
 *         this.val = (val===undefined ? 0 : val)
 *         this.left = (left===undefined ? null : left)
 *         this.right = (right===undefined ? null : right)
 *     }
 * }
 */

function diameterOfBinaryTree(root: TreeNode | null): number {
    let res = [0];

    function dfs(root: TreeNode | null): number {
        if (!root) return -1;
        let left = dfs(root.left);
        let right = dfs(root.right);

        res[0] = Math.max(res[0], 2 + left + right);

        return 1 + Math.max(left, right);
    }

    dfs(root);
    return res[0];
}
```

---

## Balanced Binary Tree — Leetcode 110

Given the `root` of a binary tree, determine if it is height-balanced: for every node, the heights of left and right subtrees differ by at most 1.

### Approach — Bottom-Up DFS

Return the height of each subtree. If any subtree is unbalanced (height = -1), propagate -1 up. Otherwise return 1 + max(left, right).

$$
T(n) = O(n), \quad S(n) = O(h)
$$

### Code

```python
class Solution:
    def isBalanced(self, root: Optional[TreeNode]) -> bool:

        def dfs(node):
            if not node:
                return 0
            left = dfs(node.left)
            right = dfs(node.right)
            if left == -1 or right == -1 or abs(left - right) > 1:
                return -1
            return 1 + max(left, right)

        return dfs(root) != -1
```

```go
/**
 * Definition for a binary tree node.
 * type TreeNode struct {
 *     Val int
 *     Left *TreeNode
 *     Right *TreeNode
 * }
 */
type BalanceTree struct {
	Balance bool
	Height  int
}

func isBalanced(root *TreeNode) bool {
	return dfs(root).Balance
}

func dfs(root *TreeNode) BalanceTree {
	if root == nil {
		return BalanceTree{true, 0}
	}

	left, right := dfs(root.Left), dfs(root.Right)
	balanced := (left.Balance && right.Balance && int(math.Abs(float64(left.Height)-float64(right.Height))) <= 1)

	return BalanceTree{balanced, 1 + max(left.Height, right.Height)}
}

func max(a, b int) int {
	if a > b {
		return a
	}
	return b
}
```

```rust
use std::rc::Rc;
use std::cell::RefCell;
impl Solution {
    pub fn is_balanced(root: Option<Rc<RefCell<TreeNode>>>) -> bool {
        fn dfs(root: Option<Rc<RefCell<TreeNode>>>) -> (bool, i32) {
            match root {
                None => (true, 0),
                Some(node) => {
                    let (l_balanced, l_max) = dfs(node.borrow().left.clone());
                    let (r_balanced, r_max) = dfs(node.borrow().right.clone());
                    let balanced = l_balanced && r_balanced && (l_max - r_max).abs() <= 1;
                    (balanced, 1 + l_max.max(r_max))
                }
            }
        }
    
        dfs(root).0
    }
}
```

```typescript
/**
 * Definition for a binary tree node.
 * class TreeNode {
 *     val: number
 *     left: TreeNode | null
 *     right: TreeNode | null
 *     constructor(val?: number, left?: TreeNode | null, right?: TreeNode | null) {
 *         this.val = (val===undefined ? 0 : val)
 *         this.left = (left===undefined ? null : left)
 *         this.right = (right===undefined ? null : right)
 *     }
 * }
 */

function isBalanced(root: TreeNode | null): boolean {
    let array = getHeight(root);
    return array[0];
}

function getHeight(root: TreeNode | null) {
    if (!root) return [true, 0];

    let [leftBalanced, leftHeight] = getHeight(root.left);
    let [rightBalanced, rightHeight] = getHeight(root.right);

    let balanced =
        leftBalanced &&
        rightBalanced &&
        Math.abs(rightHeight - leftHeight) <= 1;

    return [balanced, 1 + Math.max(leftHeight, rightHeight)];
}
```

---

## Same Tree — Leetcode 100

Given the roots of two binary trees, return `true` if they are the same structure with the same node values.

### Approach — Recursive DFS

Base case: both null → true, one null → false. Otherwise check values match and recurse on left and right children.

$$
T(n) = O(n), \quad S(n) = O(h)
$$

### Code

```python
class Solution:
    def isSameTree(self, p: Optional[TreeNode], q: Optional[TreeNode]) -> bool:
        if not p and not q:
            return True
        if not p or not q:
            return False
        return p.val == q.val and self.isSameTree(p.left, q.left) and self.isSameTree(p.right, q.right)
```

```go
func isSameTree(p *TreeNode, q *TreeNode) bool {
	if p == nil && q == nil {
		return true
	}

	if p == nil || q == nil || p.Val != q.Val {
		return false
	}

	return isSameTree(p.Left, q.Left) && isSameTree(p.Right, q.Right)
}
```

```rust
use std::cell::RefCell;
use std::rc::Rc;
impl Solution {
    pub fn is_same_tree(
        p: Option<Rc<RefCell<TreeNode>>>,
        q: Option<Rc<RefCell<TreeNode>>>,
    ) -> bool {
        match (p, q) {
            (None, None) => true,
            (Some(p), Some(q)) => {
                let p = p.borrow();
                let q = q.borrow();
                p.val == q.val
                    && Self::is_same_tree(p.left.clone(), q.left.clone())
                    && Self::is_same_tree(p.right.clone(), q.right.clone())
            }
            _ => false,
        }
    }
}
```

```typescript
/**
 * Definition for a binary tree node.
 * class TreeNode {
 *     val: number
 *     left: TreeNode | null
 *     right: TreeNode | null
 *     constructor(val?: number, left?: TreeNode | null, right?: TreeNode | null) {
 *         this.val = (val===undefined ? 0 : val)
 *         this.left = (left===undefined ? null : left)
 *         this.right = (right===undefined ? null : right)
 *     }
 * }
 */

function isSameTree(p: TreeNode | null, q: TreeNode | null): boolean {
    if (p === null && q === null) return true;

    if ((p === null && q !== null) || (p !== null && q === null)) return false;

    let leftSame = isSameTree(p.left, q.left);
    let rightSame = isSameTree(p.right, q.right);

    if (p.val === q.val && leftSame && rightSame) {
        return true;
    }

    return false;
}
```

---

## Subtree of Another Tree — Leetcode 572

Given the roots of two binary trees `root` and `subRoot`, return `true` if `subRoot` is a subtree of `root`.

### Approach — DFS + Same Tree Check

For each node in `root`, check if the subtree rooted there is identical to `subRoot` using the Same Tree check.

$$
T(n) = O(m \cdot n), \quad S(n) = O(h)
$$

where $m$ is the number of nodes in `root` and $n$ in `subRoot`.

### Code

```python
class Solution:
    def isSubtree(self, root: Optional[TreeNode], subRoot: Optional[TreeNode]) -> bool:
        if not root:
            return False
        if self.isSameTree(root, subRoot):
            return True
        return self.isSubtree(root.left, subRoot) or self.isSubtree(root.right, subRoot)

    def isSameTree(self, p, q):
        if not p and not q:
            return True
        if not p or not q:
            return False
        return p.val == q.val and self.isSameTree(p.left, q.left) and self.isSameTree(p.right, q.right)
```

```go
/**
 * Definition for a binary tree node.
 * type TreeNode struct {
 *     Val int
 *     Left *TreeNode
 *     Right *TreeNode
 * }
 */
func isSubtree(root *TreeNode, subRoot *TreeNode) bool {
	if root == nil {
		return false
	}

	return equals(root, subRoot) || isSubtree(root.Left, subRoot) || isSubtree(root.Right, subRoot)
}

func equals(s *TreeNode, t *TreeNode) bool {
	if s == nil && t == nil {
		return true
	}

	if s == nil || t == nil || s.Val != t.Val {
		return false
	}

	return equals(s.Left, t.Left) && equals(s.Right, t.Right)
}
```

```rust
use std::rc::Rc;
use std::cell::RefCell;
impl Solution {
    pub fn is_subtree(
        root: Option<Rc<RefCell<TreeNode>>>,
        sub_root: Option<Rc<RefCell<TreeNode>>>
    ) -> bool {
        fn is_sametree(a: Option<Rc<RefCell<TreeNode>>>, b: Option<Rc<RefCell<TreeNode>>>) -> bool {
            match (a, b) {
                (None, None) => true,
                (Some(a), Some(b)) => {
                    a.borrow().val == b.borrow().val
                        && is_sametree(a.borrow().left.clone(), b.borrow().left.clone())
                        && is_sametree(a.borrow().right.clone(), b.borrow().right.clone())
                }
                _ => false,
            }
        }
    
        match (root, sub_root) {
            (_, None) => true,
            (None, _) => false,
            (Some(root), Some(sub_root)) => {
                if is_sametree(Some(root.clone()), Some(sub_root.clone())) {
                    return true;
                }
                Solution::is_subtree(root.borrow().left.clone(), Some(sub_root.clone()))
                    || Solution::is_subtree(root.borrow().right.clone(), Some(sub_root))
            }
        }
    }
}
```

```typescript
/**
 * Definition for a binary tree node.
 * class TreeNode {
 *     val: number
 *     left: TreeNode | null
 *     right: TreeNode | null
 *     constructor(val?: number, left?: TreeNode | null, right?: TreeNode | null) {
 *         this.val = (val===undefined ? 0 : val)
 *         this.left = (left===undefined ? null : left)
 *         this.right = (right===undefined ? null : right)
 *     }
 * }
 */

function isSubtree(root: TreeNode | null, subRoot: TreeNode | null): boolean {
    if (subRoot === null) return true;
    if (root === null) return false;

    if (isSameTree(root, subRoot)) {
        return true;
    }

    let left = isSubtree(root.left, subRoot);
    let right = isSubtree(root.right, subRoot);

    return left || right;
}

function isSameTree(p: TreeNode | null, q: TreeNode | null): boolean {
    if (p === null && q === null) return true;

    if ((p === null && q !== null) || (p !== null && q === null)) return false;

    let leftSame = isSameTree(p.left, q.left);
    let rightSame = isSameTree(p.right, q.right);

    if (p.val === q.val && leftSame && rightSame) {
        return true;
    }

    return false;
}
```

---

## Lowest Common Ancestor of a BST — Leetcode 235

Given a BST and two nodes `p` and `q`, find their lowest common ancestor (LCA).

### Approach — Iterative BST Search

Traverse from root. If both `p` and `q` are less than current, go left. If both are greater, go right. Otherwise we've found the split point — return current.

$$
T(n) = O(h), \quad S(n) = O(1)
$$

### Code

```python
class Solution:
    def lowestCommonAncestor(self, root: 'TreeNode', p: 'TreeNode', q: 'TreeNode') -> 'TreeNode':
        curr = root
        while curr:
            if p.val < curr.val and q.val < curr.val:
                curr = curr.left
            elif p.val > curr.val and q.val > curr.val:
                curr = curr.right
            else:
                return curr
```

```go
/**
 * Definition for a binary tree node.
 * type TreeNode struct {
 *     Val   int
 *     Left  *TreeNode
 *     Right *TreeNode
 * }
 */

func lowestCommonAncestor(root, p, q *TreeNode) *TreeNode {
	if p.Val > root.Val && q.Val > root.Val {
		return lowestCommonAncestor(root.Right, p, q)
	}

	if p.Val < root.Val && q.Val < root.Val {
		return lowestCommonAncestor(root.Left, p, q)
	}

	return root
}
```

```rust
use std::rc::Rc;
use std::cell::RefCell;
impl Solution {
    pub fn lowest_common_ancestor(
        root: Option<Rc<RefCell<TreeNode>>>,
        p: Option<Rc<RefCell<TreeNode>>>,
        q: Option<Rc<RefCell<TreeNode>>>,
    ) -> Option<Rc<RefCell<TreeNode>>> {
        let (p, q) = (p.unwrap().borrow().val, q.unwrap().borrow().val);
        let mut root = root;
        while let Some(node) = root {
            if p > node.borrow().val && q > node.borrow().val {
                root = node.borrow().right.clone();
            } else if p < node.borrow().val && q < node.borrow().val {
                root = node.borrow().left.clone();
            } else {
                return Some(node.clone());
            }
        }
        unreachable!()
    }
}
```

```typescript
/**
 * Definition for a binary tree node.
 * class TreeNode {
 *     val: number
 *     left: TreeNode | null
 *     right: TreeNode | null
 *     constructor(val?: number, left?: TreeNode | null, right?: TreeNode | null) {
 *         this.val = (val===undefined ? 0 : val)
 *         this.left = (left===undefined ? null : left)
 *         this.right = (right===undefined ? null : right)
 *     }
 * }
 */

function lowestCommonAncestor(
    root: TreeNode | null,
    p: TreeNode | null,
    q: TreeNode | null,
): TreeNode | null {
    let cur = root;

    while (cur) {
        if (p.val > cur.val && q.val > cur.val) {
            cur = cur.right;
        } else if (p.val < cur.val && q.val < cur.val) {
            cur = cur.left;
        } else {
            return cur;
        }
    }
}
```

---

## Binary Tree Level Order Traversal — Leetcode 102

Given the `root` of a binary tree, return the level order traversal of its nodes' values (left to right, level by level).

### Approach — BFS with Queue

Use a queue. For each level, snapshot the queue length, pop that many nodes, collect their values, and enqueue their children.

$$
T(n) = O(n), \quad S(n) = O(n)
$$

### Code

```python
from collections import deque

class Solution:
    def levelOrder(self, root: Optional[TreeNode]) -> list[list[int]]:
        if not root:
            return []
        res = []
        q = deque([root])
        while q:
            level = []
            for _ in range(len(q)):
                node = q.popleft()
                level.append(node.val)
                if node.left:
                    q.append(node.left)
                if node.right:
                    q.append(node.right)
            res.append(level)
        return res
```

```go
func levelOrder(root *TreeNode) [][]int {
	// nil check
		if root == nil {
			return nil
		}
		
		var result [][]int
		level := 0
		q := make([]*TreeNode,1)
		q[0] = root
		for len(q) > 0 {
			curLen := len(q)
			//add elements to the queue per level
			for i := 0; i < curLen; i++ {
			  //queue implementation : delete element from front(1st element of slice)
				node := q[0]
				q = q[1:]
				
				if len(result) <= level {
				 //create new slice with first value of the level and append to result matrix
					result = append(result,[]int{node.Val})
				}else {
				//add values to the slice created per level
					result[level] = append(result[level],node.Val)
				}
				
				//queue implementation : add element at Back( after last element of slice by append)
				//add left node at queue
				if node.Left != nil {
					q = append(q,node.Left)
				}
				//add Right node at queue
				if node.Right != nil{
					q = append(q,node.Right)
				}
			}
			//increment the level after adding current elements to result
			level++
		}
		return result
		
	}
```

```rust
use std::rc::Rc;
use std::cell::RefCell;
impl Solution {
    pub fn level_order(root: Option<Rc<RefCell<TreeNode>>>) -> Vec<Vec<i32>> {
        if let Some(root) = root {
            let mut frontier : Vec<(Rc<RefCell<TreeNode>>, u16)> = vec![(root, 0)];
            let mut res : Vec<Vec<i32>> = vec![];
            let mut len : u16 = 0;
            
            while let Some((node, depth)) = frontier.pop() {
                let val = node.borrow().val;
                
                if depth == len {
                    res.push(vec![val]);
                    len += 1;
                } else {
                    res[depth as usize].push(val);
                }
                
                if let Some(right) = node.borrow_mut().right.take() {
                    frontier.push((right, depth + 1));
                }
                
                if let Some(left) = node.borrow_mut().left.take() {
                    frontier.push((left, depth + 1));
                }
            }
            
            res
        } else {
            vec![]
        }
    }
}
```

```typescript
/**
 * Definition for a binary tree node.
 * class TreeNode {
 *     val: number
 *     left: TreeNode | null
 *     right: TreeNode | null
 *     constructor(val?: number, left?: TreeNode | null, right?: TreeNode | null) {
 *         this.val = (val===undefined ? 0 : val)
 *         this.left = (left===undefined ? null : left)
 *         this.right = (right===undefined ? null : right)
 *     }
 * }
 */

function levelOrder(root: TreeNode | null): number[][] {
    const levels: number[][] = [];

    function getHeight(node: TreeNode | null, height: number) {
        if (!node) return 0;

        if (node.left || node.right) {
            getHeight(node.left, height + 1);
            getHeight(node.right, height + 1);
        }

        if (levels[height]) {
            levels[height].push(node.val);
        } else {
            levels[height] = [node.val];
        }
    }

    getHeight(root, 0);

    return levels;
}
```

---

## Binary Tree Right Side View — Leetcode 199

Given the `root` of a binary tree, return the values of the nodes visible from the right side (last node at each level).

### Approach — BFS Level Order

Same as level order traversal, but only take the last node from each level.

$$
T(n) = O(n), \quad S(n) = O(n)
$$

### Code

```python
from collections import deque

class Solution:
    def rightSideView(self, root: Optional[TreeNode]) -> list[int]:
        if not root:
            return []
        res = []
        q = deque([root])
        while q:
            for i in range(len(q)):
                node = q.popleft()
                if node.left:
                    q.append(node.left)
                if node.right:
                    q.append(node.right)
            res.append(node.val)
        return res
```

```go
func rightSideView(root *TreeNode) []int {
    res := make([]int, 0)
    q := []*TreeNode{root}
    
    for len(q) != 0 {
        var rightSide *TreeNode
        qLen := len(q)
        
        for i := 0; i < qLen; i++ {
            node := q[0]
            q = q[1:]
            if node != nil {
                rightSide = node
                q = append(q, node.Left)
                q = append(q, node.Right)
            }
        }
        if rightSide != nil {
            res = append(res, rightSide.Val)
        }
    }
    return res
}
```

```rust
use std::rc::Rc;
use std::cell::RefCell;
use std::collections::VecDeque;

impl Solution {
    pub fn right_side_view(root: Option<Rc<RefCell<TreeNode>>>) -> Vec<i32> {
        
        if let Some(root) = root {
            let mut frontier : VecDeque<(Rc<RefCell<TreeNode>>, usize)> = VecDeque::from([(root, 0)]);
            let mut res = Vec::with_capacity(100);
            let mut res_len : usize = 0;

            while let Some((node, depth)) = frontier.pop_front() {
                let val = node.borrow().val;
                let left = node.borrow_mut().left.take();
                let right = node.borrow_mut().right.take();

                if res_len == depth {
                    res.push(val);
                    res_len += 1;
                } else {
                    res[res_len - 1] = val;
                }

                if let Some(left) = left {
                    frontier.push_back((left, depth + 1));
                }

                if let Some(right) = right {
                    frontier.push_back((right, depth + 1));
                }
            }

            res
        } else {
            vec![]
        }
    }
}
```

```typescript
/**
 * Definition for a binary tree node.
 * class TreeNode {
 *     val: number
 *     left: TreeNode | null
 *     right: TreeNode | null
 *     constructor(val?: number, left?: TreeNode | null, right?: TreeNode | null) {
 *         this.val = (val===undefined ? 0 : val)
 *         this.left = (left===undefined ? null : left)
 *         this.right = (right===undefined ? null : right)
 *     }
 * }
 */

function rightSideView(root: TreeNode | null): number[] {
    let result = [];
    let queue = [];

    if (root === null) {
        return [];
    }

    queue.push(root);

    while (queue.length > 0) {
        let length = queue.length;
        for (let i = 0; i < length; i++) {
            let node = queue.shift();

            if (i === length - 1) {
                result.push(node.val);
            }
            if (node.left !== null) {
                queue.push(node.left);
            }
            if (node.right !== null) {
                queue.push(node.right);
            }
        }
    }
    return result;
}
```

---

## Count Good Nodes in Binary Tree — Leetcode 1448

Given the `root` of a binary tree, return the number of "good" nodes. A node is good if no node with a greater value exists on the path from root to it.

### Approach — DFS with Running Max

Pass the max value seen so far down the recursion. At each node, compare with the running max. Increment count if current node >= max.

$$
T(n) = O(n), \quad S(n) = O(h)
$$

### Code

```python
class Solution:
    def goodNodes(self, root: TreeNode) -> int:

        def dfs(node, max_val):
            if not node:
                return 0
            res = 1 if node.val >= max_val else 0
            max_val = max(max_val, node.val)
            res += dfs(node.left, max_val)
            res += dfs(node.right, max_val)
            return res

        return dfs(root, root.val)
```

```go
/**
 * Definition for a binary tree node.
 * type TreeNode struct {
 *     Val int
 *     Left *TreeNode
 *     Right *TreeNode
 * }
 */
 func goodNodes(root *TreeNode) int {
    return goodNodesUtil(root, root.Val)
}

func goodNodesUtil(root *TreeNode, parent int) int {
    if root == nil {
        return 0
    }
    
    res := 1
    max := root.Val
    
    if parent > root.Val {
        res = 0
        max = parent
    }
    
    res += goodNodesUtil(root.Left, max)
    res += goodNodesUtil(root.Right, max)
    
    return res
}
```

```rust
use std::rc::Rc;
use std::cell::RefCell;

impl Solution {
    pub fn good_nodes(root: Option<Rc<RefCell<TreeNode>>>) -> i32 {
        let root = root.unwrap();
        let val = root.borrow().val;
        let mut count = 0;
        let mut stack = Vec::with_capacity(10_000);
        stack.push((root, val as i16));
        
        while let Some((curr, mut max)) = stack.pop() {
            let mut curr = curr.borrow_mut();
            if curr.val as i16 >= max {
                count += 1;
                max = curr.val as i16;
            }
            if curr.left.is_some() {
                let mut left = None;
                std::mem::swap(&mut left, &mut curr.left);
                stack.push((left.unwrap(), max));
            }
            if curr.right.is_some() {
                let mut right = None;
                std::mem::swap(&mut right, &mut curr.right);
                stack.push((right.unwrap(), max));
            }
        }
        
        count
    }
}
```

```typescript
function goodNodes(root: TreeNode | null): number {
    // edge case
    if (root === null) return 0;

    //keep track of the count
    let count = 0;

    const dfs = (root, max) => {
        //if value is bigger than max of path, then it is a good node
        if (root.val >= max) count++;

        //extend search to children if not null with updated max(takes current node in consideration too)
        if (root.left !== null) dfs(root.left, Math.max(max, root.val));
        if (root.right !== null) dfs(root.right, Math.max(max, root.val));
    };

    //starts with negative max value, because min value is just the smaller positive value in javascript
    dfs(root, -Number.MAX_VALUE);

    return count;
}
```

---

## Validate Binary Search Tree — Leetcode 98

Given the `root` of a binary tree, determine if it is a valid BST: left subtree values < node < right subtree values (all nodes).

### Approach — DFS with Valid Range

Pass `(min, max)` bounds down. At each node, check value is within range. Recurse left with updated max, recurse right with updated min.

$$
T(n) = O(n), \quad S(n) = O(h)
$$

### Code

```python
class Solution:
    def isValidBST(self, root: Optional[TreeNode]) -> bool:

        def dfs(node, left, right):
            if not node:
                return True
            if not (left < node.val < right):
                return False
            return dfs(node.left, left, node.val) and dfs(node.right, node.val, right)

        return dfs(root, float("-inf"), float("inf"))
```

```go
func isValidBST(root *TreeNode) bool {
	return isValid(root, nil, nil)
}

func isValid(root, min, max *TreeNode) bool {
	if root == nil {
		return true
	}

	if min != nil && root.Val <= min.Val {
		return false
	}

	if max != nil && root.Val >= max.Val {
		return false
	}

	return isValid(root.Left, min, root) && isValid(root.Right, root, max)
}
```

```rust
use std::cell::RefCell;
use std::rc::Rc;

impl Solution {
    pub fn is_valid_bst(root: Option<Rc<RefCell<TreeNode>>>) -> bool {
        Self::inorder(root).windows(2).all(|window| window[0] < window[1])
    }

    fn inorder(node : Option<Rc<RefCell<TreeNode>>>) -> Vec<i32> {
        if let Some(node) = node {
            let mut res = Self::inorder(node.borrow_mut().left.take());
            res.push(node.borrow().val);
            res.extend(&Self::inorder(node.borrow_mut().right.take()));
            res
        } else {
            Vec::with_capacity(10_000)
        }
    }
}
```

```typescript
/**
 * Definition for a binary tree node.
 * class TreeNode {
 *     val: number
 *     left: TreeNode | null
 *     right: TreeNode | null
 *     constructor(val?: number, left?: TreeNode | null, right?: TreeNode | null) {
 *         this.val = (val===undefined ? 0 : val)
 *         this.left = (left===undefined ? null : left)
 *         this.right = (right===undefined ? null : right)
 *     }
 * }
 */

function isValidBST(root: TreeNode | null): boolean {
    return validate(root, null, null);
}

function validate(
    root: TreeNode | null,
    max: number | null,
    min: number | null,
): boolean {
    if (!root) {
        return true;
    }

    if (
        (max !== null && root.val >= max) ||
        (min !== null && root.val <= min)
    ) {
        return false;
    }

    return (
        validate(root.left, root.val, min) &&
        validate(root.right, max, root.val)
    );
}
```

---

## Kth Smallest Element in a BST — Leetcode 230

Given the `root` of a BST and an integer `k`, return the $k$-th smallest value (1-indexed).

### Approach — In-Order Traversal

In-order traversal of BST visits nodes in sorted order. Traverse and count until reaching the $k$-th node.

$$
T(n) = O(n), \quad S(n) = O(h)
$$

### Code

```python
class Solution:
    def kthSmallest(self, root: Optional[TreeNode], k: int) -> int:
        count = 0
        res = 0

        def dfs(node):
            nonlocal count, res
            if not node:
                return
            dfs(node.left)
            count += 1
            if count == k:
                res = node.val
                return
            dfs(node.right)

        dfs(root)
        return res
```

```go
func kthSmallest(root *TreeNode, k int) int {
	stack := make([]*TreeNode, 0, k)

	for {
		for root != nil {
			stack = append(stack, root)
			root = root.Left
		}

		root = stack[len(stack) - 1]
		stack = stack[:len(stack) - 1]

		k--
		if k == 0 {
			return root.Val
		}

		root = root.Right
	}

	return -1
}
```

```rust
use std::rc::Rc;
use std::cell::RefCell;
impl Solution {
    pub fn kth_smallest(root: Option<Rc<RefCell<TreeNode>>>, k: i32) -> i32 {
        fn into_vec(root: Option<Rc<RefCell<TreeNode>>>) -> Vec<i32> {
            match root {
                None => vec![],
                Some(node) => into_vec(node.borrow().left.clone())
                    .into_iter()
                    .chain(vec![node.borrow().val])
                    .chain(into_vec(node.borrow().right.clone()))
                    .collect(),
            }
        }
        
        into_vec(root)[k as usize - 1] 
    }
}
```

```typescript
let inDepth = (node, stack) => {
    if (node === null) return;

    inDepth(node.left, stack);

    stack.push(node.val);

    inDepth(node.right, stack);
};

function kthSmallest(root: TreeNode | null, k: number): number {
    let stack = [];

    inDepth(root, stack);

    return stack[k - 1];
}
```

---

## Construct Binary Tree from Preorder and Inorder — Leetcode 105

Given two integer arrays `preorder` and `inorder`, construct and return the binary tree.

### Approach — Recursive Divide and Conquer

Preorder first element is the root. Find root in `inorder` to split left/right subtrees. Recurse on subarrays.

$$
T(n) = O(n), \quad S(n) = O(n)
$$

### Code

```python
class Solution:
    def buildTree(self, preorder: list[int], inorder: list[int]) -> Optional[TreeNode]:
        if not preorder or not inorder:
            return None
        root = TreeNode(preorder[0])
        mid = inorder.index(preorder[0])
        root.left = self.buildTree(preorder[1:mid + 1], inorder[:mid])
        root.right = self.buildTree(preorder[mid + 1:], inorder[mid + 1:])
        return root
```

```go
func buildTree(preorder []int, inorder []int) *TreeNode {
    if len(preorder) == 0 || len(inorder) == 0 {
        return nil
    }
    
    root := &TreeNode{Val: preorder[0]}
    mid := index(inorder, preorder[0])
    root.Left = buildTree(preorder[1: mid + 1], inorder[:mid])
    root.Right = buildTree(preorder[mid + 1:], inorder[mid + 1:])
    return root
}

func index(arr []int, val int) int {
    for i, v := range arr {
        if v == val {
            return i
        }
    }
    return -1
}
```

```rust
use std::rc::Rc;
use std::cell::RefCell;

impl Solution {
    pub fn build_tree(preorder: Vec<i32>, inorder: Vec<i32>) -> Option<Rc<RefCell<TreeNode>>> {
        if preorder.is_empty() || inorder.is_empty() {
            return None;
        }
        let root_val = preorder[0];
        let mid = inorder.iter().position(|&r| r == root_val).unwrap();

        let mut root = TreeNode::new(root_val);
        root.left = Self::build_tree(preorder[1..mid + 1].to_vec(), inorder[..mid].to_vec());
        root.right = Self::build_tree(preorder[mid + 1..].to_vec(), inorder[mid + 1..].to_vec());

        Some(Rc::new(RefCell::new(root)))
    }
}
```

```rust
use std::rc::Rc;
use std::cell::RefCell;

impl Solution {
    pub fn build_tree(preorder: Vec<i32>, inorder: Vec<i32>) -> Option<Rc<RefCell<TreeNode>>> {
        if preorder.is_empty() || inorder.is_empty() {
            return None;
        }
        let root_val = preorder[0];
        let mid = inorder.iter().position(|&r| r == root_val).unwrap();

        let mut root = TreeNode::new(root_val);
        root.left = Self::build_tree(preorder[1..mid + 1].to_vec(), inorder[..mid].to_vec());
        root.right = Self::build_tree(preorder[mid + 1..].to_vec(), inorder[mid + 1..].to_vec());

        Some(Rc::new(RefCell::new(root)))
    }
}
```

```typescript
/**
 * Definition for a binary tree node.
 * class TreeNode {
 *     val: number
 *     left: TreeNode | null
 *     right: TreeNode | null
 *     constructor(val?: number, left?: TreeNode | null, right?: TreeNode | null) {
 *         this.val = (val===undefined ? 0 : val)
 *         this.left = (left===undefined ? null : left)
 *         this.right = (right===undefined ? null : right)
 *     }
 * }
 */

function buildTree(preorder: number[], inorder: number[]): TreeNode | null {
    if (!preorder.length || !inorder.length) {
        return null;
    }

    let root = new TreeNode(preorder[0]);
    let mid = inorder.indexOf(preorder[0]);

    root.left = buildTree(preorder.slice(1, mid + 1), inorder.slice(0, mid));
    root.right = buildTree(preorder.slice(mid + 1), inorder.slice(mid + 1));
    return root;
}
```

---

## Binary Tree Maximum Path Sum — Leetcode 124

Given the `root` of a binary tree, find the maximum path sum. A path can start and end at any node.

### Approach — DFS Returning Max Gain

At each node, compute left and right max gains (clamped to 0 if negative). Update global max with left + right + node.val. Return node.val + max(left, right) to parent.

$$
T(n) = O(n), \quad S(n) = O(h)
$$

### Code

```python
class Solution:
    def maxPathSum(self, root: Optional[TreeNode]) -> int:
        self.res = float("-inf")

        def dfs(node):
            if not node:
                return 0
            left = max(dfs(node.left), 0)
            right = max(dfs(node.right), 0)
            self.res = max(self.res, node.val + left + right)
            return node.val + max(left, right)

        dfs(root)
        return self.res
```

```go
/**
 * Definition for a binary tree node.
 * type TreeNode struct {
 *     Val int
 *     Left *TreeNode
 *     Right *TreeNode
 * }
 */
func maxPathSum(root *TreeNode) int {
	arr := []int{math.MinInt32}
	maxPathSumUtil(root, arr)
	return arr[0]
}

func maxPathSumUtil(root *TreeNode, arr []int) int {
	if root == nil {
		return 0
	}

	left := max(0, maxPathSumUtil(root.Left, arr))
	right := max(0, maxPathSumUtil(root.Right, arr))
	arr[0] = max(arr[0], root.Val+left+right)

	return root.Val + max(left, right)
}

func max(a, b int) int {
	if a > b {
		return a
	}

	return b
}
```

```rust
use std::rc::Rc;
use std::cell::RefCell;
impl Solution {
    pub fn max_path_sum(root: Option<Rc<RefCell<TreeNode>>>) -> i32 {
        fn dfs(node: Option<Rc<RefCell<TreeNode>>>) -> (i32, i32) {
            match node {
                None => (-1001, -1001),
                Some(node) => {
                    let (l_max, l_sum) = dfs(node.borrow().left.clone());
                    let (r_max, r_sum) = dfs(node.borrow().right.clone());
                    let val = node.borrow().val;
    
                    (
                        l_max.max(r_max).max(val + l_sum.max(0) + r_sum.max(0)),
                        val.max(val + l_sum).max(val + r_sum)
                    )
                }
            }
        }

        dfs(root).0
    }
}
```

```typescript
/**
 * Definition for a binary tree node.
 * class TreeNode {
 *     val: number
 *     left: TreeNode | null
 *     right: TreeNode | null
 *     constructor(val?: number, left?: TreeNode | null, right?: TreeNode | null) {
 *         this.val = (val===undefined ? 0 : val)
 *         this.left = (left===undefined ? null : left)
 *         this.right = (right===undefined ? null : right)
 *     }
 * }
 */

function maxPathSum(root: TreeNode | null): number {
    const res = [root.val];

    // return max path sum without split
    function dfs(root: TreeNode | null): number {
        if (!root) {
            return 0;
        }

        let leftMax = dfs(root.left);
        let rightMax = dfs(root.right);
        leftMax = Math.max(leftMax, 0);
        rightMax = Math.max(rightMax, 0);

        // compute max path sum WITH split
        res[0] = Math.max(res[0], root.val + leftMax + rightMax);
        return root.val + Math.max(leftMax, rightMax);
    }

    dfs(root);
    return res[0];
}
```

---

## Serialize and Deserialize Binary Tree — Leetcode 297

Design an algorithm to serialize a binary tree to a string and deserialize it back to the original tree structure.

### Approach — Preorder Traversal with Null Markers

Serialize: preorder traversal, write "null" for empty nodes. Deserialize: read values in order, reconstruct using the same preorder logic.

$$
T(n) = O(n), \quad S(n) = O(n)
$$

### Code

```python
class Codec:
    def serialize(self, root):
        res = []

        def dfs(node):
            if not node:
                res.append("null")
                return
            res.append(str(node.val))
            dfs(node.left)
            dfs(node.right)

        dfs(root)
        return ",".join(res)

    def deserialize(self, data):
        vals = iter(data.split(","))

        def dfs():
            val = next(vals)
            if val == "null":
                return None
            node = TreeNode(int(val))
            node.left = dfs()
            node.right = dfs()
            return node

        return dfs()
```

```go
type Codec struct {
}

func Constructor() Codec {
    return Codec{}
}

func (this *Codec) serialize(root *TreeNode) string {
    res := make([]string, 0)
    
    var dfs func(node* TreeNode)
    dfs = func(node *TreeNode) {
        if node == nil{
            res = append(res, "N")
            return
        }
        res = append(res, strconv.Itoa(node.Val))
        dfs(node.Left)
        dfs(node.Right)
    }
    
    dfs(root)
    return strings.Join(res, ",")
}

func (this *Codec) deserialize(data string) *TreeNode {    
    vals := strings.Split(data, ",")
    i := 0
    
    var dfs func() *TreeNode
    dfs = func() *TreeNode {
        if vals[i] == "N" {
            i += 1
            return nil
        }
        val, _ := strconv.Atoi(vals[i])
        node := &TreeNode{Val: val}
        i += 1
        node.Left = dfs()
        node.Right = dfs()
        return node
    }
    
    return dfs()
}
```

```rust
use std::rc::Rc;
use std::cell::RefCell;

struct Codec {}

impl Codec {
    fn new() -> Self {
        Codec {}
    }

    fn serialize(&self, root: Option<Rc<RefCell<TreeNode>>>) -> String {
        fn dfs(node: Option<Rc<RefCell<TreeNode>>>, res: &mut Vec<String>) {
            match node {
                Some(n) => {
                    let n = n.borrow();
                    res.push(n.val.to_string());
                    dfs(n.left.clone(), res);
                    dfs(n.right.clone(), res);
                }
                None => res.push("N".to_string()),
            }
        }
        let mut res = Vec::new();
        dfs(root, &mut res);
        res.join(",")
    }

    fn deserialize(&self, data: String) -> Option<Rc<RefCell<TreeNode>>> {
        let vals: Vec<&str> = data.split(',').collect();
        let mut idx = 0;

        fn dfs(vals: &[&str], idx: &mut usize) -> Option<Rc<RefCell<TreeNode>>> {
            if *idx >= vals.len() || vals[*idx] == "N" {
                *idx += 1;
                return None;
            }
            let val: i32 = vals[*idx].parse().unwrap();
            *idx += 1;
            let mut node = TreeNode::new(val);
            node.left = dfs(vals, idx);
            node.right = dfs(vals, idx);
            Some(Rc::new(RefCell::new(node)))
        }

        dfs(&vals, &mut idx)
    }
}
```

```rust
use std::rc::Rc;
use std::cell::RefCell;

struct Codec {}

impl Codec {
    fn new() -> Self {
        Codec {}
    }

    fn serialize(&self, root: Option<Rc<RefCell<TreeNode>>>) -> String {
        fn dfs(node: Option<Rc<RefCell<TreeNode>>>, res: &mut Vec<String>) {
            match node {
                Some(n) => {
                    let n = n.borrow();
                    res.push(n.val.to_string());
                    dfs(n.left.clone(), res);
                    dfs(n.right.clone(), res);
                }
                None => res.push("N".to_string()),
            }
        }
        let mut res = Vec::new();
        dfs(root, &mut res);
        res.join(",")
    }

    fn deserialize(&self, data: String) -> Option<Rc<RefCell<TreeNode>>> {
        let vals: Vec<&str> = data.split(',').collect();
        let mut idx = 0;

        fn dfs(vals: &[&str], idx: &mut usize) -> Option<Rc<RefCell<TreeNode>>> {
            if *idx >= vals.len() || vals[*idx] == "N" {
                *idx += 1;
                return None;
            }
            let val: i32 = vals[*idx].parse().unwrap();
            *idx += 1;
            let mut node = TreeNode::new(val);
            node.left = dfs(vals, idx);
            node.right = dfs(vals, idx);
            Some(Rc::new(RefCell::new(node)))
        }

        dfs(&vals, &mut idx)
    }
}
```

```typescript
/**
 * Definition for a binary tree node.
 * class TreeNode {
 *     val: number
 *     left: TreeNode | null
 *     right: TreeNode | null
 *     constructor(val?: number, left?: TreeNode | null, right?: TreeNode | null) {
 *         this.val = (val===undefined ? 0 : val)
 *         this.left = (left===undefined ? null : left)
 *         this.right = (right===undefined ? null : right)
 *     }
 * }
 */

/*
 * Encodes a tree to a single string.
 */
function serialize(root: TreeNode | null): string {
    const box = [];

    function cereal(root: TreeNode | null) {
        if (root === null) return box.push(null);
        box.push(root.val);
        cereal(root.left);
        cereal(root.right);
    }
    cereal(root);

    return box.join(',');
}

/*
 * Decodes your encoded data to tree.
 */
function deserialize(data: string): TreeNode | null {
    const box: string[] = data.split(',');

    function decereal(): TreeNode | null {
        const val = box.shift();
        if (val === '') return null;
        const node = new TreeNode(Number(val));
        node.left = decereal();
        node.right = decereal();
        return node;
    }

    return decereal();
}

/**
 * Your functions will be called as such:
 * deserialize(serialize(root));
 */
```

---

# Heap / Priority Queue

---

## Kth Largest Element in a Stream — Leetcode 703

Design a class to find the $k$-th largest element in a stream. Implement `KthLargest(k, nums)` and `add(val)` which returns the $k$-th largest after adding.

### Approach — Min Heap of Size K

Maintain a min heap of size $k$ containing the $k$ largest elements seen. The root is the $k$-th largest. On `add`, push the value and pop if size exceeds $k$.

$$
T(\text{init}) = O(n \log k), \quad T(\text{add}) = O(\log k)
$$
$$
S(n) = O(k)
$$

### Code

```python
import heapq

class KthLargest:

    def __init__(self, k: int, nums: list[int]):
        self.k = k
        self.minheap = nums
        heapq.heapify(self.minheap)
        while len(self.minheap) > k:
            heapq.heappop(self.minheap)

    def add(self, val: int) -> int:
        heapq.heappush(self.minheap, val)
        if len(self.minheap) > self.k:
            heapq.heappop(self.minheap)
        return self.minheap[0]
```

```go
type IntHeap []int

func (h IntHeap) Len() int           { return len(h) }
func (h IntHeap) Less(i, j int) bool { return h[i] < h[j] }
func (h IntHeap) Swap(i, j int)      { h[i], h[j] = h[j], h[i] }
func (h *IntHeap) Push(x interface{}) {*h = append(*h, x.(int))}
func (h *IntHeap) Pop() interface{} {
	old := *h
	n := len(old)
	x := old[n-1]
	*h = old[0 : n-1]
	return x
}

type KthLargest struct {
    minHeap *IntHeap
    k int
}


func Constructor(k int, nums []int) KthLargest {
    tmp := IntHeap(nums)
    this := KthLargest{minHeap: &tmp, k: k}
    heap.Init(this.minHeap)
    for len(*this.minHeap) > k {
        heap.Pop(this.minHeap)
    }
    return this
}


func (this *KthLargest) Add(val int) int {
    heap.Push(this.minHeap, val)
    if len(*this.minHeap) > this.k {
        heap.Pop(this.minHeap)
    }
    return (*this.minHeap)[0]
}
```

```rust
use std::{cmp::Reverse, collections::BinaryHeap};

struct KthLargest {
    min_heap: BinaryHeap<Reverse<i32>>,
    size: usize,
}

impl KthLargest {
    fn new(k: i32, nums: Vec<i32>) -> Self {
        let mut kth_largest = KthLargest {
            min_heap: BinaryHeap::new(),
            size: k as usize,
        };
        for n in nums {
            kth_largest.add(n);
        }
        kth_largest
    }

    fn add(&mut self, val: i32) -> i32 {
        self.min_heap.push(Reverse(val));
        if self.min_heap.len() > self.size {
            self.min_heap.pop();
        }

        match self.min_heap.peek() {
            Some(Reverse(min_val)) => *min_val,
            _ => -1,
        }
    }
}
```

```typescript
class KthLargest {
    backingArray: number[];
    size: number;

    constructor(k: number, nums: number[]) {
        this.backingArray = [];
        this.size = k;
        for (const num of nums) this.add(num);
    }

    add(val: number): number {
        const newLength = this.backingArray.push(val);
        this.shiftUp(newLength - 1);

        if (newLength > this.size) this.pop();

        return this.backingArray[0];
    }

    private pop() {
        this.swap(0, this.backingArray.length - 1);
        this.backingArray.length -= 1;
        this.shiftDown(0);
    }

    private shiftDown(elementIndex: number) {
        let leftChildIndex = elementIndex * 2 + 1;
        let rightChildIndex = elementIndex * 2 + 2;

        while (
            (leftChildIndex < this.backingArray.length &&
                this.backingArray[leftChildIndex] <
                    this.backingArray[elementIndex]) ||
            (rightChildIndex < this.backingArray.length &&
                this.backingArray[rightChildIndex] <
                    this.backingArray[elementIndex])
        ) {
            let smallestIndex = leftChildIndex;
            if (
                rightChildIndex < this.backingArray.length &&
                this.backingArray[rightChildIndex] <
                    this.backingArray[smallestIndex]
            ) {
                smallestIndex = rightChildIndex;
            }

            this.swap(elementIndex, smallestIndex);

            elementIndex = smallestIndex;
            leftChildIndex = elementIndex * 2 + 1;
            rightChildIndex = elementIndex * 2 + 2;
        }
    }

    private shiftUp(elementIndex: number) {
        if (elementIndex === 0) return;

        let parentIndex = Math.floor((elementIndex - 1) / 2);
        while (
            this.backingArray[parentIndex] > this.backingArray[elementIndex]
        ) {
            this.swap(elementIndex, parentIndex);
            elementIndex = parentIndex;
            parentIndex = Math.floor((elementIndex - 1) / 2);
        }
    }

    private swap(indexA: number, indexB: number) {
        const temp = this.backingArray[indexA];
        this.backingArray[indexA] = this.backingArray[indexB];
        this.backingArray[indexB] = temp;
    }
}
```

---

## Last Stone Weight — Leetcode 1046

Given an array of stones' weights, smash the two heaviest each turn. If equal, both destroyed. If not, the heavier survives with weight difference. Return the weight of the last remaining stone (or 0).

### Approach — Max Heap Simulation

Use a max heap (negate values in Python's min heap). Pop two largest, compute difference, push back if non-zero. Repeat until $\leq 1$ stone.

$$
T(n) = O(n \log n), \quad S(n) = O(n)
$$

### Code

```python
import heapq

class Solution:
    def lastStoneWeight(self, stones: list[int]) -> int:
        stones = [-s for s in stones]
        heapq.heapify(stones)

        while len(stones) > 1:
            first = -heapq.heappop(stones)
            second = -heapq.heappop(stones)
            if first != second:
                heapq.heappush(stones, -(first - second))

        return -stones[0] if stones else 0
```

```go
type IntHeap []int

func (h IntHeap) Len() int           { return len(h) }
func (h IntHeap) Less(i, j int) bool { return h[i] < h[j] }
func (h IntHeap) Swap(i, j int)      { h[i], h[j] = h[j], h[i] }
func (h *IntHeap) Push(x interface{}) {*h = append(*h, x.(int))}
func (h *IntHeap) Pop() interface{} {
	old := *h
	n := len(old)
	x := old[n-1]
	*h = old[0 : n-1]
	return x
}

type KthLargest struct {
    minHeap *IntHeap
    k int
}

func lastStoneWeight(_stones []int) int {
    for s := 0; s < len(_stones); s++ {
        _stones[s] *= -1
    }
    stones := IntHeap(_stones)
    heap.Init(&stones)
    
    for len(stones) > 1 {
        first, _ := heap.Pop(&stones).(int)
        second, _ := heap.Pop(&stones).(int)
        if second > first {
            heap.Push(&stones, first - second)
        }
    }
    stones = append(stones, 0)
    return abs(stones[0])
}

func abs(x int) int {
    if x < 0 {
        return -x
    }
    return x
}
```

```rust
impl Solution {
    pub fn last_stone_weight(stones: Vec<i32>) -> i32 {
        let mut stones_heap = std::collections::BinaryHeap::new();
        for stone in stones {
            stones_heap.push(stone);
        }

        while stones_heap.len() > 1 {
            let first = stones_heap.pop().unwrap();
            let second = stones_heap.pop().unwrap();
            stones_heap.push(first - second);
        }

        match stones_heap.peek() {
            Some(val) => *val,
            None => 0,
        }
    }
}
```

```typescript
class MaxHeap {
    heap: number[];
    constructor(array: number[]) {
        this.heap = this.buildHeap(array);
    }

    buildHeap(array: number[]) {
        let parentIdx = Math.floor((array.length - 2) / 2);
        for (let i = parentIdx; i >= 0; i--) {
            this.siftDown(i, array.length - 1, array);
        }
        return array;
    }

    siftDown(idx: number, endIdx: number, heap: number[]) {
        let childOneIdx = 2 * idx + 1;

        while (childOneIdx <= endIdx) {
            let childTwoIdx = 2 * idx + 2 <= endIdx ? 2 * idx + 2 : -1;
            let swapIdx;
            if (childTwoIdx !== -1 && heap[childOneIdx] < heap[childTwoIdx]) {
                swapIdx = childTwoIdx;
            } else swapIdx = childOneIdx;
            if (heap[swapIdx] > heap[idx]) {
                this.swap(swapIdx, idx, heap);
                idx = swapIdx;
                childOneIdx = 2 * idx + 1;
            } else return;
        }
    }

    siftUp(idx: number, heap: number[]) {
        let parentIdx = Math.floor((idx - 1) / 2);
        while (heap[parentIdx] < heap[idx] && idx > 0) {
            this.swap(parentIdx, idx, heap);
            idx = parentIdx;
            parentIdx = Math.floor((idx - 1) / 2);
        }
    }

    peek() {
        return this.heap[0];
    }

    remove() {
        this.swap(this.heap.length - 1, 0, this.heap);
        const removeValue = this.heap.pop();
        this.siftDown(0, this.heap.length - 1, this.heap);
        return removeValue;
    }

    size() {
        return this.heap.length;
    }

    insert(value: number) {
        this.heap.push(value);
        this.siftUp(this.heap.length - 1, this.heap);
    }
    swap(i: number, j: number, arr: number[]) {
        let ele = arr[i];
        arr[i] = arr[j];
        arr[j] = ele;
    }
}

function lastStoneWeight(stones: number[]): number {
    const heap = new MaxHeap(stones);

    while (heap.size() > 1) {
        const stone1 = heap.remove();
        const stone2 = heap.remove();

        heap.insert(stone1 - stone2);
    }

    return heap.peek();
}
```

---

## K Closest Points to Origin — Leetcode 973

Given an array of points and an integer $k$, return the $k$ closest points to the origin $(0, 0)$.

### Approach — Min Heap

Compute distance squared ($x^2 + y^2$) for each point. Build a min heap, pop $k$ times.

$$
T(n) = O(n + k \log n), \quad S(n) = O(n)
$$

### Code

```python
import heapq

class Solution:
    def kClosest(self, points: list[list[int]], k: int) -> list[list[int]]:
        heap = [(x**2 + y**2, x, y) for x, y in points]
        heapq.heapify(heap)
        res = []
        for _ in range(k):
            _, x, y = heapq.heappop(heap)
            res.append([x, y])
        return res
```

```go
type PointEntry struct {
    dist int
    x int
    y int
}

type PointHeap []*PointEntry

func (h PointHeap) Len() int           { return len(h) }
func (h PointHeap) Less(i, j int) bool { return h[i].dist < h[j].dist }
func (h PointHeap) Swap(i, j int)      { h[i], h[j] = h[j], h[i] }
func (h *PointHeap) Push(x interface{}) {*h = append(*h, x.(*PointEntry))}
func (h *PointHeap) Pop() interface{} {
	old := *h
	n := len(old)
	x := old[n-1]
	*h = old[0 : n-1]
	return x
}

const X = 0
const Y = 1
func kClosest(points [][]int, k int) [][]int {
    _pts := make([]*PointEntry, 0, len(points))
    for _, point := range points {
        dist := (pow(abs(point[X] - 0), 2) + pow(abs(point[Y] - 0), 2))
        _pts = append(_pts, &PointEntry{dist: dist, x: point[X], y: point[Y]})
    }
    pts := PointHeap(_pts)
    
    res := make([][]int, 0)
    heap.Init(&pts)
    for i := 0; i < k; i++ {
        pointEntry := heap.Pop(&pts).(*PointEntry)
        res = append(res, []int{pointEntry.x, pointEntry.y})
    }
    return res
}

func abs(a int) int {
    if a < 0 {
        return -a
    }
    return a
}

func pow(x, n int) int {
    if n == 0 {
        return 1
    } else if n == 1 {
        return x
    } else {
        return pow(x, n/2) * pow(x, (n + 1)/2)
    }
}
```

```rust
use std::{cmp::Reverse, collections::BinaryHeap};

impl Solution {
    pub fn k_closest(points: Vec<Vec<i32>>, k: i32) -> Vec<Vec<i32>> {
        let mut pts = BinaryHeap::new();
        for point in points {
            let dist = (point[0].pow(2) + point[1].pow(2));
            pts.push(Reverse((dist, point[0], point[1])));
        }

        let mut res: Vec<Vec<i32>> = vec![];
        for i in 0..k {
            match pts.pop() {
                Some(Reverse((dist, x, y))) => res.push(vec![x,y]),
                None => {}
            }
        }
        res
    }
}
```

```typescript
function kClosest(points: number[][], k: number): number[][] {
    points.sort((a, b) => (a[0] ** 2 + a[1] ** 2) - (b[0] ** 2 + b[1] ** 2));
    return points.slice(0, k);
}
```

```typescript
function kClosest(points: number[][], k: number): number[][] {
    points.sort((a, b) => (a[0] ** 2 + a[1] ** 2) - (b[0] ** 2 + b[1] ** 2));
    return points.slice(0, k);
}
```

---

## Kth Largest Element in an Array — Leetcode 215

Given an integer array `nums` and an integer $k$, return the $k$-th largest element (sorted order, not distinct).

### Approach — Min Heap of Size K

Maintain a min heap of size $k$. For each element, push and pop if size exceeds $k$. The root is the answer.

$$
T(n) = O(n \log k), \quad S(n) = O(k)
$$

### Code

```python
import heapq

class Solution:
    def findKthLargest(self, nums: list[int], k: int) -> int:
        minheap = []
        for n in nums:
            heapq.heappush(minheap, n)
            if len(minheap) > k:
                heapq.heappop(minheap)
        return minheap[0]
```

```go
func findKthLargest(nums []int, k int) int {
	sort.Ints(nums)
	return nums[len(nums)-k]
}
```

```rust
https://leetcode.com/problems/kth-largest-element-in-an-array/submissions/1012381844/
  
use std::collections::BinaryHeap;
impl Solution {
    pub fn find_kth_largest(nums: Vec<i32>, k: i32) -> i32 {
        let mut heap = BinaryHeap::new();
        for &n in nums.iter() {
            if heap.len() < k as usize {
                heap.push(-n);
                continue;
            } else if -heap.peek().unwrap() < n {
                heap.pop();
                heap.push(-n);
            }
        }
        -heap.pop().unwrap()
    }
}
```

```typescript
function findKthLargest(nums: number[], k: number): number {
    k = nums.length - k;

    function quickSelect(l: number, r: number): number {
        const pivot = nums[r];
        let p = l;
        let i = l;
        let temp;
        while (i >= l && i < r) {
            if (nums[i] <= pivot) {
                temp = nums[p];
                nums[p] = nums[i];
                nums[i] = temp;
                p++;
            }
            i++;
        }

        temp = nums[p];
        nums[p] = nums[r];
        nums[r] = temp;

        if (p > k) {
            return quickSelect(l, p - 1);
        }
        if (p < k) {
            return quickSelect(p + 1, r);
        }
        return nums[p];
    }

    return quickSelect(0, nums.length - 1);
}
```

---

## Task Scheduler — Leetcode 621

Given a character array `tasks` representing CPU tasks (each takes 1 unit) and a cooldown interval `n` between same tasks, return the least number of units to finish all tasks.

### Approach — Greedy with Max Heap

Compute frequency of each task. Greedily schedule the most frequent task first. Use a max heap and a cooldown queue to track when tasks become available again.

$$
T(n) = O(n), \quad S(n) = O(1) \text{ (26 letters max)}
$$

### Code

```python
from collections import Counter, deque
import heapq

class Solution:
    def leastInterval(self, tasks: list[str], n: int) -> int:
        count = Counter(tasks)
        maxheap = [-c for c in count.values()]
        heapq.heapify(maxheap)

        time = 0
        q = deque()

        while maxheap or q:
            time += 1
            if maxheap:
                cnt = 1 + heapq.heappop(maxheap)
                if cnt:
                    q.append((cnt, time + n))
            if q and q[0][1] == time:
                heapq.heappush(maxheap, q.popleft()[0])
        return time
```

```go
func leastInterval(tasks []byte, n int) int {
	count := make(map[byte]int)
	maxFreq := 0
	for _, t := range tasks {
		count[t]++
		if count[t] > maxFreq {
			maxFreq = count[t]
		}
	}

	maxCount := 0
	for _, c := range count {
		if c == maxFreq {
			maxCount++
		}
	}

	ans := (maxFreq-1)*(n+1) + maxCount
	if len(tasks) > ans {
		return len(tasks)
	}
	return ans
}
```

```go
func leastInterval(tasks []byte, n int) int {
	count := make(map[byte]int)
	maxFreq := 0
	for _, t := range tasks {
		count[t]++
		if count[t] > maxFreq {
			maxFreq = count[t]
		}
	}

	maxCount := 0
	for _, c := range count {
		if c == maxFreq {
			maxCount++
		}
	}

	ans := (maxFreq-1)*(n+1) + maxCount
	if len(tasks) > ans {
		return len(tasks)
	}
	return ans
}
```

```rust
use std::collections::{BinaryHeap, VecDeque, HashMap};

impl Solution {
    pub fn least_interval(tasks: Vec<char>, n: i32) -> i32 {
        let mut count = HashMap::new();
        let mut max_heap = BinaryHeap::new();
        for task in tasks {
            let count = count.entry(task).or_insert(0);
            *count += 1;
        }
        for (key, val) in count.iter() {
            max_heap.push(*val);
        }
        let mut time = 0;
        let mut deque: VecDeque<(i32,i32)> = VecDeque::new();
        while deque.len() > 0 || max_heap.len() > 0 {
            time += 1;

            if max_heap.len() == 0 {
                time = deque[0].1;
            }
            else {
                let cnt = max_heap.pop().unwrap() - 1;
                if cnt != 0 {
                    deque.push_back((cnt, time + n));
                }
            }
            if deque.len() > 0 && deque[0].1 == time {
                max_heap.push(deque.pop_front().unwrap().0);
            }
        }
        time
    }
}
```

```typescript
function leastInterval(tasks: string[], n: number): number {
    const charMap = new Map();
    let maxCharCount = 0;
    let maxChar = tasks[0];

    for (let char of tasks) {
        charMap.set(char, (charMap.get(char) || 0) + 1);
        if (charMap.get(char) > maxCharCount) {
            maxCharCount = charMap.get(char);
            maxChar = char;
        }
    }

    let idleCount = (maxCharCount - 1) * n;

    charMap.forEach((count, char) => {
        // 'return' inside forEach() serve as 'continue'
        if (char === maxChar) {
            return;
        }
        if (count === maxCharCount) {
            idleCount -= count - 1;
        } else {
            idleCount -= count;
        }
    });

    if (idleCount <= 0) {
        return tasks.length;
    }
    return tasks.length + idleCount;
}
```

---

## Design Twitter — Leetcode 355

Design a Twitter system with `postTweet(userId, tweetId)`, `getNewsFeed(userId)` (latest 10 from self + followees), `follow(follower, followee)`, `unfollow(follower, followee)`.

### Approach — HashMap + Min Heap

Store tweets per user with timestamps. For news feed, merge the tweet lists of the user and their followees using a min heap of size 10.

$$
T(\text{post}) = O(1), \quad T(\text{getNewsFeed}) = O(f \cdot 10 \log 10)
$$

where $f$ is the number of followees.

### Code

```python
from collections import defaultdict
import heapq

class Twitter:

    def __init__(self):
        self.count = 0
        self.tweets = defaultdict(list)
        self.following = defaultdict(set)

    def postTweet(self, userId: int, tweetId: int) -> None:
        self.tweets[userId].append((self.count, tweetId))
        self.count -= 1

    def getNewsFeed(self, userId: int) -> list[int]:
        res = []
        minheap = []
        self.following[userId].add(userId)
        for followee in self.following[userId]:
            if self.tweets[followee]:
                idx = len(self.tweets[followee]) - 1
                count, tid = self.tweets[followee][idx]
                heapq.heappush(minheap, (count, followee, idx - 1, tid))
        while minheap and len(res) < 10:
            count, followee, idx, tid = heapq.heappop(minheap)
            res.append(tid)
            if idx >= 0:
                count, tid = self.tweets[followee][idx]
                heapq.heappush(minheap, (count, followee, idx - 1, tid))
        return res

    def follow(self, follower: int, followee: int) -> None:
        self.following[follower].add(followee)

    def unfollow(self, follower: int, followee: int) -> None:
        self.following[follower].discard(followee)
```

```go
type Tweet struct {
    count int
    tweetId int
    followeeId int
    index int
}

type TweetHeap []*Tweet
func (h TweetHeap) Len() int           { return len(h) }
func (h TweetHeap) Less(i, j int) bool { return h[i].count < h[j].count }
func (h TweetHeap) Swap(i, j int)      { h[i], h[j] = h[j], h[i] }
func (h *TweetHeap) Push(x interface{}) {*h = append(*h, x.(*Tweet))}
func (h *TweetHeap) Pop() interface{} {
	old := *h
	n := len(old)
	x := old[n-1]
	*h = old[0 : n-1]
	return x
}

type Twitter struct {
    count int
    tweetMap map[int][]*Tweet
    followMap map[int]map[int]bool
}

func Constructor() Twitter {
    return Twitter{tweetMap: make(map[int][]*Tweet), followMap: make(map[int]map[int]bool)}
}

func (this *Twitter) PostTweet(userId int, tweetId int)  {
    if _, ok := this.tweetMap[userId]; !ok {
        this.tweetMap[userId] = make([]*Tweet, 0)
    }
    this.tweetMap[userId] = append(this.tweetMap[userId], &Tweet{count: this.count, tweetId: tweetId})
    this.count -= 1
}


func (this *Twitter) GetNewsFeed(userId int) []int {
    res := make([]int, 0)
    minHeap := TweetHeap{}
    
    if _, ok := this.followMap[userId]; !ok {
        this.followMap[userId] = make(map[int]bool)
    }
    this.followMap[userId][userId] = true;
    for followeeId, _ := range this.followMap[userId] {
        if _, ok := this.tweetMap[followeeId]; ok {
            index := len(this.tweetMap[followeeId]) - 1
            tweet := this.tweetMap[followeeId][index]
            heap.Push(&minHeap, &Tweet{
                count: tweet.count, 
                tweetId: tweet.tweetId, 
                followeeId: followeeId, 
                index: index - 1})
        }
    }
    
    for len(minHeap) > 0 && len(res) < 10 {
        tweet := heap.Pop(&minHeap).(*Tweet)
        res = append(res, tweet.tweetId)
        if tweet.index >= 0 {
            nextTweet := this.tweetMap[tweet.followeeId][tweet.index]
            heap.Push(&minHeap, &Tweet{count: nextTweet.count, 
                                     tweetId: nextTweet.tweetId,
                                     followeeId: tweet.followeeId,
                                     index: tweet.index - 1})
        }
    }
    return res
}


func (this *Twitter) Follow(followerId int, followeeId int)  {
    if _, ok := this.followMap[followerId]; !ok {
        this.followMap[followerId] = make(map[int]bool)
    }
    this.followMap[followerId][followeeId] = true
}


func (this *Twitter) Unfollow(followerId int, followeeId int)  {
    if _, ok := this.followMap[followerId]; ok {
        delete(this.followMap[followerId], followeeId)
    }
}
```

```rust
use std::collections::{HashMap, HashSet, BinaryHeap};

struct Twitter {
    count: i32,
    tweet_map: HashMap<i32, Vec<(i32, i32)>>,
    follow_map: HashMap<i32, HashSet<i32>>,
}

impl Twitter {
    fn new() -> Self {
        Twitter {
            count: 0,
            tweet_map: HashMap::new(),
            follow_map: HashMap::new(),
        }
    }

    fn post_tweet(&mut self, user_id: i32, tweet_id: i32) {
        self.tweet_map.entry(user_id).or_default().push((self.count, tweet_id));
        self.count -= 1;
    }

    fn get_news_feed(&self, user_id: i32) -> Vec<i32> {
        let mut heap = BinaryHeap::new();
        let mut followees = self.follow_map.get(&user_id).cloned().unwrap_or_default();
        followees.insert(user_id);

        for &followee_id in &followees {
            if let Some(tweets) = self.tweet_map.get(&followee_id) {
                let idx = tweets.len() - 1;
                let (time, tweet_id) = tweets[idx];
                heap.push((time, tweet_id, followee_id, idx));
            }
        }

        let mut res = Vec::new();
        while let Some((time, tweet_id, followee_id, idx)) = heap.pop() {
            res.push(tweet_id);
            if res.len() == 10 {
                break;
            }
            if idx > 0 {
                let next_idx = idx - 1;
                let (next_time, next_tweet_id) = self.tweet_map[&followee_id][next_idx];
                heap.push((next_time, next_tweet_id, followee_id, next_idx));
            }
        }
        res
    }

    fn follow(&mut self, follower_id: i32, followee_id: i32) {
        self.follow_map.entry(follower_id).or_default().insert(followee_id);
    }

    fn unfollow(&mut self, follower_id: i32, followee_id: i32) {
        if let Some(set) = self.follow_map.get_mut(&follower_id) {
            set.remove(&followee_id);
        }
    }
}
```

```rust
use std::collections::{HashMap, HashSet, BinaryHeap};

struct Twitter {
    count: i32,
    tweet_map: HashMap<i32, Vec<(i32, i32)>>,
    follow_map: HashMap<i32, HashSet<i32>>,
}

impl Twitter {
    fn new() -> Self {
        Twitter {
            count: 0,
            tweet_map: HashMap::new(),
            follow_map: HashMap::new(),
        }
    }

    fn post_tweet(&mut self, user_id: i32, tweet_id: i32) {
        self.tweet_map.entry(user_id).or_default().push((self.count, tweet_id));
        self.count -= 1;
    }

    fn get_news_feed(&self, user_id: i32) -> Vec<i32> {
        let mut heap = BinaryHeap::new();
        let mut followees = self.follow_map.get(&user_id).cloned().unwrap_or_default();
        followees.insert(user_id);

        for &followee_id in &followees {
            if let Some(tweets) = self.tweet_map.get(&followee_id) {
                let idx = tweets.len() - 1;
                let (time, tweet_id) = tweets[idx];
                heap.push((time, tweet_id, followee_id, idx));
            }
        }

        let mut res = Vec::new();
        while let Some((time, tweet_id, followee_id, idx)) = heap.pop() {
            res.push(tweet_id);
            if res.len() == 10 {
                break;
            }
            if idx > 0 {
                let next_idx = idx - 1;
                let (next_time, next_tweet_id) = self.tweet_map[&followee_id][next_idx];
                heap.push((next_time, next_tweet_id, followee_id, next_idx));
            }
        }
        res
    }

    fn follow(&mut self, follower_id: i32, followee_id: i32) {
        self.follow_map.entry(follower_id).or_default().insert(followee_id);
    }

    fn unfollow(&mut self, follower_id: i32, followee_id: i32) {
        if let Some(set) = self.follow_map.get_mut(&follower_id) {
            set.remove(&followee_id);
        }
    }
}
```

```typescript
class Twitter {
    private count: number;
    private tweetMap: Map<number, Array<[number, number]>>;
    private followMap: Map<number, Set<number>>;

    constructor() {
        this.count = 0;
        this.tweetMap = new Map();
        this.followMap = new Map();
    }

    postTweet(userId: number, tweetId: number): void {
        if (!this.tweetMap.has(userId)) {
            this.tweetMap.set(userId, []);
        }
        this.tweetMap.get(userId)!.push([this.count++, tweetId]);
    }

    getNewsFeed(userId: number): number[] {
        const followees = this.followMap.get(userId) || new Set();
        followees.add(userId);

        const allTweets: Array<[number, number]> = [];
        for (const fId of followees) {
            const tweets = this.tweetMap.get(fId);
            if (tweets) {
                const len = tweets.length;
                for (let i = Math.max(0, len - 10); i < len; i++) {
                    allTweets.push(tweets[i]);
                }
            }
        }

        allTweets.sort((a, b) => b[0] - a[0]);
        return allTweets.slice(0, 10).map(t => t[1]);
    }

    follow(followerId: number, followeeId: number): void {
        if (!this.followMap.has(followerId)) {
            this.followMap.set(followerId, new Set());
        }
        this.followMap.get(followerId)!.add(followeeId);
    }

    unfollow(followerId: number, followeeId: number): void {
        if (this.followMap.has(followerId)) {
            this.followMap.get(followerId)!.delete(followeeId);
        }
    }
}
```

```typescript
class Twitter {
    private count: number;
    private tweetMap: Map<number, Array<[number, number]>>;
    private followMap: Map<number, Set<number>>;

    constructor() {
        this.count = 0;
        this.tweetMap = new Map();
        this.followMap = new Map();
    }

    postTweet(userId: number, tweetId: number): void {
        if (!this.tweetMap.has(userId)) {
            this.tweetMap.set(userId, []);
        }
        this.tweetMap.get(userId)!.push([this.count++, tweetId]);
    }

    getNewsFeed(userId: number): number[] {
        const followees = this.followMap.get(userId) || new Set();
        followees.add(userId);

        const allTweets: Array<[number, number]> = [];
        for (const fId of followees) {
            const tweets = this.tweetMap.get(fId);
            if (tweets) {
                const len = tweets.length;
                for (let i = Math.max(0, len - 10); i < len; i++) {
                    allTweets.push(tweets[i]);
                }
            }
        }

        allTweets.sort((a, b) => b[0] - a[0]);
        return allTweets.slice(0, 10).map(t => t[1]);
    }

    follow(followerId: number, followeeId: number): void {
        if (!this.followMap.has(followerId)) {
            this.followMap.set(followerId, new Set());
        }
        this.followMap.get(followerId)!.add(followeeId);
    }

    unfollow(followerId: number, followeeId: number): void {
        if (this.followMap.has(followerId)) {
            this.followMap.get(followerId)!.delete(followeeId);
        }
    }
}
```

---

## Find Median from Data Stream — Leetcode 295

Design a data structure that supports `addNum(num)` and `findMedian()` which returns the median of all elements so far.

### Approach — Two Heaps

Maintain a max heap for the lower half and a min heap for the upper half. Balance so the max heap has at most 1 more element than the min heap. Median is the top of the max heap (odd) or average of both tops (even).

$$
T(\text{add}) = O(\log n), \quad T(\text{findMedian}) = O(1)
$$
$$
S(n) = O(n)
$$

### Code

```python
import heapq

class MedianFinder:

    def __init__(self):
        self.lo = []  # max heap (negate values)
        self.hi = []  # min heap

    def addNum(self, num: int) -> None:
        heapq.heappush(self.lo, -num)
        heapq.heappush(self.hi, -heapq.heappop(self.lo))
        if len(self.hi) > len(self.lo):
            heapq.heappush(self.lo, -heapq.heappop(self.hi))

    def findMedian(self) -> float:
        if len(self.lo) > len(self.hi):
            return -self.lo[0]
        return (-self.lo[0] + self.hi[0]) / 2
```

```go
type IntHeap []int
func (h IntHeap) Len() int           { return len(h) }
func (h IntHeap) Less(i, j int) bool { return h[i] < h[j] }
func (h IntHeap) Swap(i, j int)      { h[i], h[j] = h[j], h[i] }
func (h *IntHeap) Push(x interface{}) {*h = append(*h, x.(int))}
func (h *IntHeap) Pop() interface{} {
	old := *h
	n := len(old)
	x := old[n-1]
	*h = old[0 : n-1]
	return x
}

type MedianFinder struct {
    small IntHeap
    large IntHeap
}


func Constructor() MedianFinder {
    return MedianFinder{small: IntHeap{}, large: IntHeap{}}
}


func (this *MedianFinder) AddNum(num int)  {
    if len(this.large) > 0 && num > this.large[0] {
        heap.Push(&this.large, num)
    } else {
        heap.Push(&this.small, -1 * num)
    }
    
    if len(this.small) > len(this.large) + 1 {
        val := -1 * heap.Pop(&this.small).(int)
        heap.Push(&this.large, val)
    }
    if len(this.large) > len(this.small) + 1 {
        val := heap.Pop(&this.large).(int)
        heap.Push(&this.small, -1 * val)
    }
}


func (this *MedianFinder) FindMedian() float64 {
    if len(this.small) > len(this.large) {
        return float64(-1 * this.small[0])
    } else if len(this.large) > len(this.small) {
        return float64(this.large[0])
    }
    return float64(-1 * this.small[0] + this.large[0]) / 2
}
```

```rust
use std::collections::BinaryHeap;
use std::cmp::Reverse;

struct MedianFinder {
    small: BinaryHeap<i32>,
    large: BinaryHeap<Reverse<i32>>,
}

impl MedianFinder {
    fn new() -> Self {
        MedianFinder {
            small: BinaryHeap::new(),
            large: BinaryHeap::new(),
        }
    }

    fn add_num(&mut self, num: i32) {
        self.small.push(num);

        if let (Some(&val), Some(&Reverse(large_min))) = (self.small.peek(), self.large.peek()) {
            if val > large_min {
                let val = self.small.pop().unwrap();
                self.large.push(Reverse(val));
            }
        }

        if self.small.len() > self.large.len() + 1 {
            let val = self.small.pop().unwrap();
            self.large.push(Reverse(val));
        } else if self.large.len() > self.small.len() {
            let Reverse(val) = self.large.pop().unwrap();
            self.small.push(val);
        }
    }

    fn find_median(&self) -> f64 {
        if self.small.len() > self.large.len() {
            *self.small.peek().unwrap() as f64
        } else {
            let small_max = *self.small.peek().unwrap() as f64;
            let Reverse(large_min) = *self.large.peek().unwrap();
            (small_max + large_min as f64) / 2.0
        }
    }
}
```

```rust
use std::collections::BinaryHeap;
use std::cmp::Reverse;

struct MedianFinder {
    small: BinaryHeap<i32>,
    large: BinaryHeap<Reverse<i32>>,
}

impl MedianFinder {
    fn new() -> Self {
        MedianFinder {
            small: BinaryHeap::new(),
            large: BinaryHeap::new(),
        }
    }

    fn add_num(&mut self, num: i32) {
        self.small.push(num);

        if let (Some(&val), Some(&Reverse(large_min))) = (self.small.peek(), self.large.peek()) {
            if val > large_min {
                let val = self.small.pop().unwrap();
                self.large.push(Reverse(val));
            }
        }

        if self.small.len() > self.large.len() + 1 {
            let val = self.small.pop().unwrap();
            self.large.push(Reverse(val));
        } else if self.large.len() > self.small.len() {
            let Reverse(val) = self.large.pop().unwrap();
            self.small.push(val);
        }
    }

    fn find_median(&self) -> f64 {
        if self.small.len() > self.large.len() {
            *self.small.peek().unwrap() as f64
        } else {
            let small_max = *self.small.peek().unwrap() as f64;
            let Reverse(large_min) = *self.large.peek().unwrap();
            (small_max + large_min as f64) / 2.0
        }
    }
}
```

```typescript
/*
 * Time Complexity: O(logn)
 * Space Complexity: O(n)
 */

class MedianFinder {
    public minHeap;
    public maxHeap;

    constructor() {
        this.minHeap = new MinPriorityQueue();
        this.maxHeap = new MaxPriorityQueue();
    }

    addNum(num: number): void {
        this.getHeap(num).enqueue(num);
        this.rebalance();
    }

    findMedian(): number {
        if (this.minHeap.size() === this.maxHeap.size()) {
            return (
                (this.minHeap.front().element + this.maxHeap.front().element) /
                2
            );
        }

        return this.maxHeap.front().element;
    }

    rebalance() {
        if (this.minHeap.size() + 1 < this.maxHeap.size()) {
            return this.minHeap.enqueue(this.maxHeap.dequeue().element);
        }

        if (this.maxHeap.size() < this.minHeap.size()) {
            return this.maxHeap.enqueue(this.minHeap.dequeue().element);
        }
    }

    getHeap(num: number) {
        if (this.maxHeap.isEmpty() || num <= this.maxHeap.front().element) {
            return this.maxHeap;
        }

        return this.minHeap;
    }
}

/**
 * Your MedianFinder object will be instantiated and called as such:
 * var obj = new MedianFinder()
 * obj.addNum(num)
 * var param_2 = obj.findMedian()
 */
```

---

# Backtracking

---

## Subsets — Leetcode 78

Given a set of distinct integers `nums`, return all possible subsets (the power set).

### Approach — Backtracking (Include/Exclude)

At each index, make a choice: include the element or skip it. Branch on the next index. Add the current subset to result at each node.

$$
T(n) = O(n \cdot 2^n), \quad S(n) = O(n)
$$

### Code

```python
class Solution:
    def subsets(self, nums: list[int]) -> list[list[int]]:
        res = []

        def backtrack(i, path):
            if i == len(nums):
                res.append(path[:])
                return
            path.append(nums[i])
            backtrack(i + 1, path)
            path.pop()
            backtrack(i + 1, path)

        backtrack(0, [])
        return res
```

```go
package main

func subsets(nums []int) [][]int {
	ans := make([][]int, 0)
	curr := make([]int, 0)
	var backtrack func(idx int)
	backtrack = func(idx int) {
		ans = append(ans, append([]int{}, curr...))
		if idx == len(nums) {
			return
		}
		for i := idx; i < len(nums); i++ {
			curr = append(curr, nums[i])
			backtrack(i + 1)
			curr = curr[:len(curr)-1]
		}
	}
	backtrack(0)
	return ans
}
```

```rust
use std::iter::FromIterator;

impl Solution {
    pub fn subsets(nums: Vec<i32>) -> Vec<Vec<i32>> {
        let n = nums.len();

        Vec::from_iter((0..1 << n).map(|bitmask| {
            Vec::from_iter((0..n).filter_map(|i| match (bitmask >> i) & 1 != 0 {
                true => Some(nums[i]),
                false => None
            }))
        }))
    }
}
```

```typescript
function subsets(nums: number[]): number[][] {
    let res: number[][] = [];
    let subset: number[] = [];
    function dfs(i: number) {
        if (i >= nums.length) {
            res.push(subset.slice());
            return;
        }

        subset.push(nums[i]);
        dfs(i + 1);

        subset.pop();
        dfs(i + 1);
    }

    dfs(0);

    return res;
}
```

---

## Combination Sum — Leetcode 39

Given an array of distinct candidates and a target, return all unique combinations where candidates sum to target. The same candidate can be reused unlimited times.

### Approach — Backtracking with Pruning

Sort candidates. At each index, try adding the candidate (if it doesn't exceed target), recurse with the same index (reuse allowed). Skip to the next index when candidate exceeds remaining target.

$$
T(n) = O(n^{t/m}), \quad S(n) = O(t/m)
$$

where $t$ is target and $m$ is the minimum candidate.

### Code

```python
class Solution:
    def combinationSum(self, candidates: list[int], target: int) -> list[list[int]]:
        res = []

        def backtrack(i, path, remaining):
            if remaining == 0:
                res.append(path[:])
                return
            for j in range(i, len(candidates)):
                if candidates[j] > remaining:
                    break
                path.append(candidates[j])
                backtrack(j, path, remaining - candidates[j])
                path.pop()

        candidates.sort()
        backtrack(0, [], target)
        return res
```

```go
package main

func combinationSum(candidates []int, target int) [][]int {
	ans := make([][]int, 0)
	curr := make([]int, 0)
	var backtrack func(idx int, currSum int, curr []int)
	backtrack = func(idx int, currSum int, curr []int) {
		if currSum == target {
			ans = append(ans, append([]int{}, curr...))
			return
		}
		if currSum > target {
			return
		}
		for i := idx; i < len(candidates); i++ {
			curr = append(curr, candidates[i])
			backtrack(i, currSum+candidates[i], curr)
			curr = curr[:len(curr)-1]
		}

	}
	backtrack(0, 0, curr)
	return ans
}
```

```rust
impl Solution {
    fn dfs(candidates: &[i32], target: i32, result: &mut Vec<Vec<i32>>, curr: &mut Vec<i32>) {
        let sum: i32 = curr.iter().sum();
        if sum == target {
            result.push(curr.to_owned());
            return;
        } else if sum > target {
            return;
        }

        for (i, &c) in candidates.iter().enumerate() {
            curr.push(c);
            Self::dfs(&candidates[i..], target, result, curr);
            curr.pop();
        }
    }

    pub fn combination_sum(candidates: Vec<i32>, target: i32) -> Vec<Vec<i32>> {
        let (mut result, mut curr) = (vec![], vec![]);
        Self::dfs(&candidates, target, &mut result, &mut curr);
        
        result
    }
}
```

```typescript
function combinationSum(candidates: number[], target: number): number[][] {
    let res: number[][] = [];

    function dfs(i: number, cur: number[], total: number) {
        if (total == target) {
            res.push(cur.slice());
            return;
        }
        if (i >= candidates.length || total > target) {
            return;
        }

        cur.push(candidates[i]);
        dfs(i, cur, total + candidates[i]);

        cur.pop();
        dfs(i + 1, cur, total);
    }

    dfs(0, [], 0);

    return res;
}
```

---

## Permutations — Leetcode 46

Given an array of distinct integers, return all possible permutations.

### Approach — Backtracking (Swap or Build)

Build the permutation incrementally. At each step, try every unused element. Mark as used, recurse, unmark (backtrack).

$$
T(n) = O(n \cdot n!), \quad S(n) = O(n)$$

### Code

```python
class Solution:
    def permute(self, nums: list[int]) -> list[list[int]]:
        res = []

        def backtrack(path, used):
            if len(path) == len(nums):
                res.append(path[:])
                return
            for i in range(len(nums)):
                if used[i]:
                    continue
                used[i] = True
                path.append(nums[i])
                backtrack(path, used)
                path.pop()
                used[i] = False

        backtrack([], [False] * len(nums))
        return res
```

```go
package main

func permute(nums []int) [][]int {
	n := len(nums)
	ans := make([][]int, 0)
	curr := make([]int, 0, n)
	vis := make(map[int]int)
	var backtrack func(idx int)
	backtrack = func(idx int) {
		if len(curr) == n {
			ans = append(ans, append([]int{}, curr...))
		}
		for i := 0; i < n; i++ {
			if vis[i] == 0 {
				vis[i]++
				curr = append(curr, nums[i])
				backtrack(i + 1)
				curr = curr[:len(curr)-1]
				vis[i]--
			}
		}
	}
	backtrack(0)
	return ans
}
```

```rust
impl Solution {
    fn backtrack(first: usize, result: &mut Vec<Vec<i32>>, nums: &mut Vec<i32>) {
        if first == nums.len() {
            result.push(nums.to_owned());
            return;
        }

        for i in first..nums.len() {
            nums.swap(first, i);
            Solution::backtrack(first + 1, result, nums);
            nums.swap(first, i);
        }
    }

    pub fn permute(nums: Vec<i32>) -> Vec<Vec<i32>> {
        let (mut result, mut nums) = (vec![], nums);
        Self::backtrack(0, &mut result, &mut nums);

        result
    }
}
```

```typescript
function permute(nums: number[]): number[][] {
    const res: number[][] = [];

    if (nums.length === 1) {
        return [nums.slice()];
    }

    for (const i of nums) {
        let n = nums.shift()!;

        let perms = permute(nums);

        for (const perm of perms) {
            perm.push(n);
        }

        perms.forEach((perm) => {
            res.push(perm);
        });

        nums.push(n);
    }

    return res;
}
```

---

## Subsets II — Leetcode 90

Given an integer array `nums` that may contain duplicates, return all possible unique subsets.

### Approach — Backtracking with Sorting

Sort the array. Skip duplicate candidates at the same recursion level: if `nums[i] == nums[i-1]` and `i > start`, continue.

$$
T(n) = O(n \cdot 2^n), \quad S(n) = O(n)
$$

### Code

```python
class Solution:
    def subsetsWithDup(self, nums: list[int]) -> list[list[int]]:
        res = []
        nums.sort()

        def backtrack(i, path):
            res.append(path[:])
            for j in range(i, len(nums)):
                if j > i and nums[j] == nums[j - 1]:
                    continue
                path.append(nums[j])
                backtrack(j + 1, path)
                path.pop()

        backtrack(0, [])
        return res
```

```go
package main

import "sort"

func subsetsWithDup(nums []int) [][]int {
	n := len(nums)
	ans := make([][]int, 0, 1<<n)
	curr := make([]int, 0, n)
	sort.Ints(nums)
	var backtrack func(idx int)
	backtrack = func(idx int) {
		ans = append(ans, append([]int{}, curr...))
		for i := idx; i < n; i++ {
			if i > idx && nums[i] == nums[i-1] {
				continue
			}
			curr = append(curr, nums[i])
			//not backtrack(idx + 1)!!
			backtrack(i + 1)
			curr = curr[:len(curr)-1]
		}
	}
	backtrack(0)
	return ans
}
```

```rust
impl Solution {
    fn backtrack(mut i: usize, result: &mut Vec<Vec<i32>>, nums: &Vec<i32>, subset: &mut Vec<i32>) {
        if i == nums.len() {
            result.push(subset.to_owned());
            return;
        }

        subset.push(nums[i]);
        Solution::backtrack(i + 1, result, nums, subset);
        subset.pop();

        while i + 1 < nums.len() && nums[i] == nums[i + 1] {
            i += 1;
        }
        Solution::backtrack(i + 1, result, nums, subset);
    }

    pub fn subsets_with_dup(nums: Vec<i32>) -> Vec<Vec<i32>> {
        let (mut nums, mut result) = (nums, vec![]);
        nums.sort();

        Solution::backtrack(0_usize, &mut result, &mut nums, &mut vec![]);
        result
    }
}
```

```typescript
function subsetsWithDup(nums: number[]): number[][] {
    let res: number[][] = [];
    nums.sort();

    function backtrack(i: number, subset: number[]) {
        if (i == nums.length) {
            res.push(subset.slice());
            return;
        }

        subset.push(nums[i]);
        backtrack(i + 1, subset);

        subset.pop();

        while (i + 1 < nums.length && nums[i] == nums[i + 1]) {
            i += 1;
        }

        backtrack(i + 1, subset);
    }

    backtrack(0, []);

    return res;
}
```

---

## Combination Sum II — Leetcode 40

Given a collection of candidates (may contain duplicates) and a target, return all unique combinations where each candidate is used at most once.

### Approach — Backtracking with Sorting

Sort candidates. At each index, skip duplicates (`nums[j] == nums[j-1]` and `j > i`). Each candidate used once (recurse with `j+1`).

$$
T(n) = O(2^n), \quad S(n) = O(n)
$$

### Code

```python
class Solution:
    def combinationSum2(self, candidates: list[int], target: int) -> list[list[int]]:
        res = []
        candidates.sort()

        def backtrack(i, path, remaining):
            if remaining == 0:
                res.append(path[:])
                return
            for j in range(i, len(candidates)):
                if j > i and candidates[j] == candidates[j - 1]:
                    continue
                if candidates[j] > remaining:
                    break
                path.append(candidates[j])
                backtrack(j + 1, path, remaining - candidates[j])
                path.pop()

        backtrack(0, [], target)
        return res
```

```go
package main

import "sort"

func combinationSum2(candidates []int, target int) [][]int {
	ans := make([][]int, 0)
	curr := make([]int, 0)
	sort.Ints(candidates)
	var backtrack func(idx int, currSum int, curr []int)
	backtrack = func(idx int, currSum int, curr []int) {
		if currSum == target {
			ans = append(ans, append([]int{}, curr...))
			return
		}
		if currSum > target {
			return
		}
		for i := idx; i < len(candidates); i++ {
			if i > idx && candidates[i] == candidates[i-1] {
				continue
			}
			curr = append(curr, candidates[i])
			backtrack(i+1, currSum+candidates[i], curr)
			curr = curr[:len(curr)-1]
		}

	}
	backtrack(0, 0, curr)
	return ans
}
```

```rust
impl Solution {
    pub fn combination_sum2(mut candidates: Vec<i32>, target: i32) -> Vec<Vec<i32>> {
        candidates.sort();
        let mut res = Vec::new();
        let mut current = Vec::new();

        fn backtrack(
            candidates: &[i32],
            target: i32,
            start: usize,
            current: &mut Vec<i32>,
            res: &mut Vec<Vec<i32>>,
        ) {
            if target == 0 {
                res.push(current.clone());
                return;
            }

            for i in start..candidates.len() {
                if candidates[i] > target {
                    break;
                }
                if i > start && candidates[i] == candidates[i - 1] {
                    continue;
                }
                current.push(candidates[i]);
                backtrack(candidates, target - candidates[i], i + 1, current, res);
                current.pop();
            }
        }

        backtrack(&candidates, target, 0, &mut current, &mut res);
        res
    }
}
```

```rust
impl Solution {
    pub fn combination_sum2(mut candidates: Vec<i32>, target: i32) -> Vec<Vec<i32>> {
        candidates.sort();
        let mut res = Vec::new();
        let mut current = Vec::new();

        fn backtrack(
            candidates: &[i32],
            target: i32,
            start: usize,
            current: &mut Vec<i32>,
            res: &mut Vec<Vec<i32>>,
        ) {
            if target == 0 {
                res.push(current.clone());
                return;
            }

            for i in start..candidates.len() {
                if candidates[i] > target {
                    break;
                }
                if i > start && candidates[i] == candidates[i - 1] {
                    continue;
                }
                current.push(candidates[i]);
                backtrack(candidates, target - candidates[i], i + 1, current, res);
                current.pop();
            }
        }

        backtrack(&candidates, target, 0, &mut current, &mut res);
        res
    }
}
```

```typescript
function combinationSum2(candidates: number[], target: number): number[][] {
    candidates.sort();

    const res: number[][] = [];

    function backtrack(cur: number[], pos: number, target: number) {
        if (target === 0) {
            res.push(cur.slice());
        }
        if (target <= 0) {
            return;
        }
        let prev = -1;

        for (let i = pos; i < candidates.length; i++) {
            if (candidates[i] == prev) {
                continue;
            }

            cur.push(candidates[i]);

            backtrack(cur, i + 1, target - candidates[i]);

            cur.pop();
            prev = candidates[i];
        }
    }

    backtrack([], 0, target);

    return res;
}
```

---

## Word Search — Leetcode 79

Given an $m \times n$ board and a word, return `true` if the word exists in the board by following adjacent cells (up/down/left/right, each cell used at most once).

### Approach — Backtracking DFS

DFS from each cell matching the first character. Mark visited cells, explore neighbors, unmark on backtrack.

$$
T(n) = O(m \cdot n \cdot 4^L), \quad S(n) = O(L)
$$

where $L$ is the word length.

### Code

```python
class Solution:
    def exist(self, board: list[list[str]], word: str) -> bool:
        ROWS, COLS = len(board), len(board[0])

        def dfs(r, c, i):
            if i == len(word):
                return True
            if r < 0 or r >= ROWS or c < 0 or c >= COLS or board[r][c] != word[i]:
                return False
            board[r][c] = "#"
            res = dfs(r + 1, c, i + 1) or dfs(r - 1, c, i + 1) or dfs(r, c + 1, i + 1) or dfs(r, c - 1, i + 1)
            board[r][c] = word[i]
            return res

        for r in range(ROWS):
            for c in range(COLS):
                if dfs(r, c, 0):
                    return True
        return False
```

```go
package main

func exist(board [][]byte, word string) bool {
	n := len(board)
	m := len(board[0])

	var dfs func(i int, j int, curr int) bool
	dfs = func(i int, j int, curr int) bool {
		if i < 0 || j < 0 || i >= n || j >= m || curr == len(word) {
			return false
		}
		if board[i][j] != word[curr] || board[i][j] == '*' {
			return false
		}
		if curr == len(word)-1 {
			return true
		}

		tmp := board[i][j]
		board[i][j] = '*'

		res := dfs(i+1, j, curr+1) || dfs(i-1, j, curr+1) || dfs(i, j-1, curr+1) || dfs(i, j+1, curr+1)

		board[i][j] = tmp

		return res
	}

	for i := 0; i < n; i++ {
		for j := 0; j < m; j++ {
			if dfs(i, j, 0) {
				return true
			}
		}
	}

	return false
}
```

```rust
#[inline(always)]
pub fn encode(c : char) -> u8 {
    c as u8 - b'A' + 1
}

#[inline]
pub fn encode_word(mut word : String, counter : &mut [i8]) -> u128 {
    let mut res : u128 = 0;
    let end_char = encode(word.chars().next_back().unwrap()) as usize;
    let start_char = encode(word.chars().next().unwrap()) as usize;
    
    if counter[end_char] > counter[start_char] {
        while let Some(c) = word.pop() {
            res <<= 6;
            let byte = encode(c);
            counter[byte as usize] -= 1;
            res |= byte as u128;
        }
    } else {
        for c in word.chars() {
            res <<= 6;
            let byte = encode(c);
            counter[byte as usize] -= 1;
            res |= byte as u128;
        }
    }
    
    res
}

impl Solution {
    pub fn exist(board: Vec<Vec<char>>, word: String) -> bool {
        if board.len() * board[0].len() < word.len() {
            return false;
        }
        
        let mut counter : [i8; 60] = [0; 60];
        let board : Vec<Vec<u8>> = board
                                    .into_iter()
                                    .map(|row| 
                                        row.into_iter().map(|ele| {
                                                let mut res = encode(ele);
                                                counter[res as usize] += 1;
                                                res
                                            })
                                        .collect()
                                    ).collect();
        
        let word = encode_word(word, &mut counter);
        
        if counter.into_iter().any(|&count| count < 0) {
           return false; 
        }
        
        let mut visited : Vec<Vec<bool>> = vec![vec![false; board[0].len()]; board.len()];
        
        for i in 0..board.len() {
            for j in 0..board[0].len() {
                if Self::backtrack(word, &board, i, j, &mut visited) {
                    return true;
                }
            }
        }
        
        false
    }
    
    #[inline(always)]
    pub fn backtrack(
        mut word : u128, 
        board : &[Vec<u8>], 
        i : usize, j : usize, 
        visited : &mut [Vec<bool>]
    ) -> bool {
        if i >= board.len() || j >= board[i].len() || word as u8 & 0b111111 != board[i][j] || visited[i][j] {
            return false;
        }
        
         visited[i][j] = true;    
        
        ({ word >>= 6; word == 0 } )
        ||(Self::backtrack(word, board, i + 1, j, visited) )
        ||(Self::backtrack(word, board, i, j + 1, visited) )
        ||(Self::backtrack(word, board, i - 1, j, visited) )
        ||(Self::backtrack(word, board, i, j - 1, visited) )
        ||({
            visited[i][j] = false;
            false
        })
        
    }
}
```

```typescript
function exist(board: string[][], word: string): boolean {
    const rowsLength = board.length;
    const colsLength = board[0].length;

    function outOfBounds(r: number, c: number) {
        return r < 0 || c < 0 || r >= rowsLength || c >= colsLength;
    }

    // idx: the index of the current character in the word we're looking for
    function dfs(row: number, col: number, idx: number): boolean {
        if (idx === word.length) {
            return true;
        }
        if (outOfBounds(row, col) || word[idx] !== board[row][col]) {
            return false;
        }

        // Mark the current cell as visited
        let currentCell = board[row][col];
        board[row][col] = '*';

        // Pass idx + 1 because we're looking for
        // the next character in the word now
        let result =
            dfs(row + 1, col, idx + 1) || // down
            dfs(row - 1, col, idx + 1) || // up
            dfs(row, col + 1, idx + 1) || // right
            dfs(row, col - 1, idx + 1); // left

        // Reset the current cell to its original value
        // because we're done visiting it
        board[row][col] = currentCell;

        return result;
    }

    // For each cell, do a depth-first search
    for (let i = 0; i < rowsLength; i++) {
        for (let j = 0; j < colsLength; j++) {
            if (dfs(i, j, 0)) {
                return true;
            }
        }
    }

    return false;
}
```

---

## Palindrome Partitioning — Leetcode 131

Given a string `s`, partition `s` such that every substring of the partition is a palindrome. Return all possible palindrome partitionings.

### Approach — Backtracking

At each position, try all possible substrings from the current index. If the substring is a palindrome, include it and recurse on the remainder.

$$
T(n) = O(n \cdot 2^n), \quad S(n) = O(n)
$$

### Code

```python
class Solution:
    def partition(self, s: str) -> list[list[str]]:
        res = []

        def backtrack(i, path):
            if i == len(s):
                res.append(path[:])
                return
            for j in range(i, len(s)):
                if s[i:j+1] == s[i:j+1][::-1]:
                    path.append(s[i:j+1])
                    backtrack(j + 1, path)
                    path.pop()

        backtrack(0, [])
        return res
```

```go
package main

func partition(s string) [][]string {
	ans := make([][]string, 0)
	curr := make([]string, 0)
	var backtrack func(idx int)
	backtrack = func(idx int) {
		if idx == len(s) {
			ans = append(ans, append([]string{}, curr...))
		}
		for i := idx; i < len(s); i++ {
			if isPalindrome(s[idx : i+1]) {
				curr = append(curr, s[idx:i+1])
				backtrack(i + 1)
				curr = curr[:len(curr)-1]
			}
		}
	}
	backtrack(0)
	return ans
}

func isPalindrome(s string) bool {
	l := 0
	r := len(s) - 1
	for l < r {
		if s[l] != s[r] {
			return false
		}
		l++
		r--
	}
	return true
}
```

```rust
impl Solution {
    pub fn partition(s: String) -> Vec<Vec<String>> {
        let mut res: Vec<Vec<String>> = Vec::new();
        let mut part: Vec<String> = Vec::new();

        Self::dfs(&s, &mut res, &mut part, 0);
        res
    }

    pub fn dfs(s: &String, res: &mut Vec<Vec<String>>, part: &mut Vec<String>, i: usize) {
        if i >= s.len() {
            res.push(part.clone());
            return;
        }

        for j in i..s.len() {
            if Self::is_palindrome(s, i, j) {
                let substr: String = s[i..j + 1].to_string();
                part.push(substr);
                Self::dfs(s, res, part, j + 1);
                part.pop();
            }
        }
    }

    pub fn is_palindrome(s: &String, mut left: usize, mut right: usize) -> bool {
        let s = s.as_bytes();
        while left < right {
            if s[left] != s[right] {
                return false;
            }
            left += 1;
            right -= 1;
        }
        return true;
    }
}
```

```typescript
function partition(s: string): string[][] {
    let res: string[][] = [];
    let part: string[] = [];

    function dfs(i: number) {
        if (i >= s.length) {
            res.push(part.slice());
            return;
        }

        for (let j = i; j < s.length; j++) {
            if (isPali(s, i, j)) {
                part.push(s.slice(i, j + 1));
                dfs(j + 1);
                part.pop();
            }
        }
    }

    dfs(0);
    return res;

    function isPali(s: string, l: number, r: number) {
        while (l < r) {
            if (s[l] != s[r]) {
                return false;
            }
            l = l + 1;
            r = r - 1;
        }
        return true;
    }
}
```

---

## Letter Combinations of a Phone Number — Leetcode 17

Given a string of digits (2-9), return all possible letter combinations that the number could represent (like phone keypad mappings).

### Approach — Backtracking

Map each digit to its letters. At each digit, try all its letters, recurse on the next digit.

$$
T(n) = O(4^n \cdot n), \quad S(n) = O(n)
$$

### Code

```python
class Solution:
    def letterCombinations(self, digits: str) -> list[str]:
        if not digits:
            return []
        res = []
        mapping = {"2": "abc", "3": "def", "4": "ghi", "5": "jkl", "6": "mno", "7": "pqrs", "8": "tuv", "9": "wxyz"}

        def backtrack(i, path):
            if i == len(digits):
                res.append(path)
                return
            for c in mapping[digits[i]]:
                backtrack(i + 1, path + c)

        backtrack(0, "")
        return res
```

```go
package main

func letterCombinations(digits string) []string {
	ans := make([]string, 0)
	if len(digits) == 0 {
		return ans
	}
	m := make(map[byte]string)
	m['2'] = "abc"
	m['3'] = "def"
	m['4'] = "ghi"
	m['5'] = "jkl"
	m['6'] = "mno"
	m['7'] = "pqrs"
	m['8'] = "tuv"
	m['9'] = "wxyz"
	curr := ""
	var backtrack func(idx int)
	backtrack = func(idx int) {
		if len(curr) == len(digits) {
			ans = append(ans, curr)
			return
		}
		dig := digits[idx]
		str := m[dig]
		for i := 0; i < len(str); i++ {
			curr += string(str[i])
			backtrack(idx + 1)
			curr = curr[:len(curr)-1]
		}
	}
	backtrack(0)
	return ans
}
```

```rust
use std::collections::HashMap;

impl Solution {
    fn backtrack(i: usize, curr_str: String, result: &mut Vec<String>, digits: &String, d_c_map: &HashMap<char, &str>) {
        if curr_str.len() == digits.len() {
            result.push(curr_str);
            return;
        }
        
        let letters = d_c_map.get(&digits.chars().nth(i).unwrap()).unwrap().to_string();
        for ch in letters.chars() {
            let mut append_str = curr_str.clone();
            append_str.push(ch);
            Self::backtrack(i + 1, append_str, result, digits, d_c_map);
        }
    }

    pub fn letter_combinations(digits: String) -> Vec<String> {
        let mut result = vec![];
        let d_c_map = HashMap::from([
            ('2', "abc"),
            ('3', "def"),
            ('4', "ghi"),
            ('5', "jkl"),
            ('6', "mno"),
            ('7', "qprs"),
            ('8', "tuv"),
            ('9', "wxyz"),
        ]);

        if !digits.is_empty() {
            Solution::backtrack(0, "".to_string(), &mut result, &digits, &d_c_map);
        }

        result
    }
}
```

```typescript
function letterCombinations(digits: string): string[] {
    let res: string[] = [];

    const digitToChar = {
        '2': 'abc',
        '3': 'def',
        '4': 'ghi',
        '5': 'jkl',
        '6': 'mno',
        '7': 'qprs',
        '8': 'tuv',
        '9': 'wxyz',
    };

    function backtrack(i: number, curStr: string) {
        if (curStr.length === digits.length) {
            res.push(curStr);
            return;
        }

        for (const c of digitToChar[digits[i]]) {
            backtrack(i + 1, curStr + c);
        }
    }

    if (digits) {
        backtrack(0, '');
    }

    return res;
}
```

---

## N-Queens — Leetcode 51

Given an integer $n$, return the number of distinct solutions to the $n$-queens puzzle, or all distinct board configurations.

### Approach — Backtracking with Sets

Place queens row by row. Use sets to track occupied columns, positive diagonals ($r + c$), and negative diagonals ($r - c$). Skip invalid placements.

$$
T(n) = O(n!), \quad S(n) = O(n^2)
$$

### Code

```python
class Solution:
    def solveNQueens(self, n: int) -> list[list[str]]:
        res = []
        cols = set()
        posDiag = set()
        negDiag = set()
        board = [["."] * n for _ in range(n)]

        def backtrack(r):
            if r == n:
                res.append(["".join(row) for row in board])
                return
            for c in range(n):
                if c in cols or (r + c) in posDiag or (r - c) in negDiag:
                    continue
                cols.add(c)
                posDiag.add(r + c)
                negDiag.add(r - c)
                board[r][c] = "Q"
                backtrack(r + 1)
                cols.remove(c)
                posDiag.remove(r + c)
                negDiag.remove(r - c)
                board[r][c] = "."

        backtrack(0)
        return res
```

```go
package main

func solveNQueens(n int) [][]string {
	ans, curr := make([][]string, 0), make([]string, 0)
	column, diag1, diag2 := make(map[int]int), make(map[int]int), make(map[int]int)
	var backtrack func(y int)
	backtrack = func(y int) {
		if y == n {
			ans = append(ans, append([]string{}, curr...))
		}
		for x := 0; x < n; x++ {
			if column[x] > 0 || diag1[x+y] > 0 || diag2[n+x-y-1] > 0 {
				continue
			}
			column[x], diag1[x+y], diag2[n+x-y-1] = 1, 1, 1
			s := ""
			for i := 0; i < n; i++ {
				if i == x {
					s += "Q"
				} else {
					s += "."
				}
			}
			curr = append(curr, s)
			backtrack(y + 1)
			column[x], diag1[x+y], diag2[n+x-y-1] = 0, 0, 0
			curr = curr[:len(curr)-1]
		}
	}
	backtrack(0)
	return ans
}
```

```rust

impl Solution {

    pub fn solve_n_queens(n: i32) -> Vec<Vec<String>> {

        let mut chessboard: Vec<Vec<i8>> = vec![vec![0;n as usize]; n as usize];
        let mut result: Vec<Vec<String>> = Vec::new();
        let directions: Vec<(isize, isize)> = vec!((-1, 1), (1, 1), (1, -1), (-1, -1));

        fn toggle_queen(row: usize, col: usize, chessboard: &mut Vec<Vec<i8>>, directions: &Vec<(isize, isize)>, toggle: i8) {

            for i in 0..chessboard.len() { chessboard[row][i] += toggle };
            for j in 0..chessboard.len() { chessboard[j][col] += toggle };

            for dir in directions {
                let mut i = row as isize + dir.0;
                let mut j = col as isize + dir.1;
                while i >= 0 && i < chessboard.len() as isize && j >= 0 && j < chessboard.len() as isize {
                    chessboard[i as usize][j as usize] += toggle;
                    i += dir.0;
                    j += dir.1;
                }
            }
            chessboard[row][col] -= 3 * toggle;
        }

        fn copy_board(chessboard: &Vec<Vec<i8>>) -> Vec<String> {
            let mut copy: Vec<char> = vec!['.'; chessboard.len()];
            let mut board: Vec<String> = Vec::with_capacity(chessboard.len());
            for i in 0..chessboard.len() {
                for j in 0..chessboard.len() {
                    if chessboard[i][j] == -1 { copy[j] = 'Q' } else { copy[j] = '.' };
                }
                board.push(copy.iter().collect());
            }
            return board;
        }

        fn backtrack( chessboard: &mut Vec<Vec<i8>>, result: &mut Vec<Vec<String>>, row: usize, directions: &Vec<(isize, isize)>) {
            if row == chessboard.len() {
                result.push(copy_board(&chessboard));
                return;
            }

            for col in 0..chessboard.len() {
                if chessboard[row][col] == 0 {
                    toggle_queen(row, col, chessboard, directions, 1);
                    backtrack(chessboard, result, row + 1, directions);
                    toggle_queen(row, col, chessboard, directions, -1);
                }
            }
            return;
        }


        backtrack(&mut chessboard, &mut result, 0, &directions);
        return result;
    }
}
```

```typescript
//check if current state is valid
const isStateValid = (state: number[], n: number) => {
    //if there are n queens inserted the state is valid
    return state.length === n;
};

//convert given state(valid) to correct answer format(a string)
const stateToString = (state: number[]) => {
    let arrs = state.map((col) => {
        let newArr = new Array(state.length).fill('.');
        newArr[col] = 'Q';
        return newArr.join('');
    });

    return arrs;
};

//recursive step
const searchRec = (state: number[], n: number, solutions: string[][]) => {
    //if current state is valid, add it to the solutions array and return, we go back to previous states (DFS)
    if (isStateValid(state, n)) return solutions.push(stateToString(state));

    //get new possible candidates (the column in which to place current queen) to add to current State, start with every column
    let candidates = new Set([...Array(n).keys()]);

    //the row in which next queen will be added
    let rowToAdd = state.length;

    //iterates previous not empty rows to discard candidates before exploring them
    for (let row = 0; row < state.length; row++) {
        //the column in which is placed the queen at current row
        let col = state[row];
        let dist = rowToAdd - row;
        //discard the whole column where queen inserte in "row" is
        candidates.delete(col);
        //right diagonal intersection of queen inserted in "row" with the row where to add new queen(new queen cannot be here)
        candidates.delete(col + dist);
        //left diagonal intersection of queen inserted in "row" with the row where to add new queen(new queen cannot be here)
        candidates.delete(col - dist);
    }

    candidates.forEach((cand) => {
        //temporarly add candidate to state
        state.push(cand);
        //explore new state with that candidate
        searchRec(state, n, solutions);
        //explored, remove the candidate to return at previous state
        state.pop();
    });

    return;
};

function solveNQueens(n: number): string[][] {
    let solutions = [];
    let start = [];

    //explore starting from empty state
    searchRec(start, n, solutions);

    return solutions;
}
```

---

# Tries

---

## Implement Trie (Prefix Tree) — Leetcode 208

Implement a trie with `insert(word)`, `search(word)`, and `startsWith(prefix)`.

### Approach — Nested HashMaps

Each trie node is a HashMap with 26 children (a-z) and an `end` flag. `insert` creates nodes along the path and marks the end. `search` traverses and checks the `end` flag. `startsWith` traverses without checking `end`.

$$
T(\text{insert}) = T(\text{search}) = T(\text{startsWith}) = O(m)
$$
$$
S(n) = O(n \cdot m)
$$

where $m$ is the word length.

### Code

```python
class TrieNode:
    def __init__(self):
        self.children = {}
        self.end = False

class Trie:
    def __init__(self):
        self.root = TrieNode()

    def insert(self, word: str) -> None:
        cur = self.root
        for c in word:
            if c not in cur.children:
                cur.children[c] = TrieNode()
            cur = cur.children[c]
        cur.end = True

    def search(self, word: str) -> bool:
        cur = self.root
        for c in word:
            if c not in cur.children:
                return False
            cur = cur.children[c]
        return cur.end

    def startsWith(self, prefix: str) -> bool:
        cur = self.root
        for c in prefix:
            if c not in cur.children:
                return False
            cur = cur.children[c]
        return True
```

```go
type Trie struct {
	children  [26]*Trie
	endOfWord bool
	root      *Trie
}

func Constructor() Trie {
	return Trie{
		children:  [26]*Trie{},
		endOfWord: false,
		root:      &Trie{}}
}

func (this *Trie) Insert(word string) {
	cur := this.root

	for i := 0; i < len(word); i++ {
		index := word[i] - 'a'
		if cur.children[index] == nil {
			cur.children[index] = &Trie{}
		}
		cur = cur.children[index]
	}

	cur.endOfWord = true
}

func (this *Trie) Search(word string) bool {
	cur := this.root

	for i := 0; i < len(word); i++ {
		index := word[i] - 'a'
		if cur.children[index] == nil {
			return false
		}
		cur = cur.children[index]
	}

	return cur.endOfWord
}

func (this *Trie) StartsWith(prefix string) bool {
	cur := this.root

	for i := 0; i < len(prefix); i++ {
		index := prefix[i] - 'a'
		if cur.children[index] == nil {
			return false
		}
		cur = cur.children[index]
	}

	return true
}
```

```rust
#[derive(Default)]
struct Trie {
    is_word_end: bool,
    children: [Option<Box<Trie>>; 26],
}

impl Trie {

    fn new() -> Self {
        Self{ ..Default::default() }
    }
    
    fn insert(&mut self, word: String) {
        let mut trie = self;
        
        for c in word.chars(){
            trie = trie.children[char_index(c)]
                .get_or_insert(Box::new(Trie::new()))
                .as_mut();
        }
        
        trie.is_word_end = true;
    }
    
    fn search(& self, word: String) -> bool {
        let mut trie = self;
        
        for c in word.chars(){
            if let Some(ref next_trie) = trie.children[char_index(c)]{
                trie = next_trie.as_ref();
            }else{
                return false;
            }
        }
        
        trie.is_word_end
    }
    
    fn starts_with(&self, prefix: String) -> bool {
        let mut trie = self;
        
        for c in prefix.chars(){
            if let Some(ref next_trie) = trie.children[char_index(c)]{
                trie = next_trie.as_ref();
            }else{
                return false;
            }
        }
        
        true
    }
}

pub fn char_index(c: char) -> usize{
    c as usize - 'a' as usize
}
```

```typescript
class TrieNode {
    children: {};
    endOfWord: boolean;
    constructor() {
        this.children = {};
        this.endOfWord = false;
    }
}

class Trie {
    root: TrieNode;
    constructor() {
        this.root = new TrieNode();
    }

    insert(word: string): void {
        let cur = this.root;

        for (const c of word) {
            if (!(c in cur.children)) {
                cur.children[c] = new TrieNode();
            }
            cur = cur.children[c];
        }
        cur.endOfWord = true;
    }

    search(word: string): boolean {
        let cur = this.root;

        for (const c of word) {
            if (!(c in cur.children)) {
                return false;
            }
            cur = cur.children[c];
        }

        return cur.endOfWord;
    }

    startsWith(prefix: string): boolean {
        let cur = this.root;

        for (const c of prefix) {
            if (!(c in cur.children)) {
                return false;
            }
            cur = cur.children[c];
        }

        return true;
    }
}

const trie = new Trie();
trie.insert('apple');
trie.search('apple'); // return True
trie.search('app'); // return False
trie.startsWith('app'); // return True
trie.insert('app');
trie.search('app'); // return True
```

---

## Design Add and Search Words Data Structure — Leetcode 211

Design a data structure that supports adding words and searching for words (where `.` can match any letter).

### Approach — Trie with DFS for Wildcards

Add words to a trie. For search, use DFS to handle `.` — try all 26 children when encountering a wildcard.

$$
T(\text{add}) = O(m), \quad T(\text{search}) = O(26^m) \text{ worst case}
$$
$$
S(n) = O(n \cdot m)
$$

### Code

```python
class TrieNode:
    def __init__(self):
        self.children = {}
        self.end = False

class WordDictionary:
    def __init__(self):
        self.root = TrieNode()

    def addWord(self, word: str) -> None:
        cur = self.root
        for c in word:
            if c not in cur.children:
                cur.children[c] = TrieNode()
            cur = cur.children[c]
        cur.end = True

    def search(self, word: str) -> bool:

        def dfs(node, j):
            if j == len(word):
                return node.end
            c = word[j]
            if c == ".":
                for child in node.children.values():
                    if dfs(child, j + 1):
                        return True
                return False
            if c not in node.children:
                return False
            return dfs(node.children[c], j + 1)

        return dfs(self.root, 0)
```

```go
type TrieNode struct {
    children map[byte]*TrieNode
    word bool
}

type WordDictionary struct {
    root *TrieNode
}


func Constructor() WordDictionary {
    return WordDictionary{root: &TrieNode{children: make(map[byte]*TrieNode)}}
}


func (this *WordDictionary) AddWord(word string)  {
    cur := this.root
    for c := 0; c < len(word); c++ {
        if _, ok := cur.children[word[c]]; !ok {
            cur.children[word[c]] = &TrieNode{children: make(map[byte]*TrieNode)}
        }
        cur = cur.children[word[c]]
    }
    cur.word = true
}


func (this *WordDictionary) Search(word string) bool {
    var dfs func(int, *TrieNode) bool
    dfs = func(j int, root *TrieNode) bool {
        cur := root
        
        for i := j; i < len(word); i++ {
            c := word[i]
            if c == '.' {
                for _, child := range cur.children {
                    if dfs(i + 1, child) {
                        return true
                    }
                }
                return false
            } else {
                if _, ok := cur.children[c]; !ok {
                    return false
                }
                cur = cur.children[c]
            }
        }
        return cur.word
    }
    
    return dfs(0, this.root)
}
```

```rust
#[derive(Default)]
struct WordDictionary {
    is_word_end: bool,
    children: [Option<Box<WordDictionary>>; 26],
}

impl WordDictionary {

    fn new() -> Self {
        Default::default()
    }
    
    fn add_word(&mut self, word: String) {
        let mut dict = self;
        
        for c in word.chars(){
            dict = dict.children[char_index(c)]
                .get_or_insert(Box::new(WordDictionary::new()))
                .as_mut();
        }
        
        dict.is_word_end = true;
    }
    
    fn search_ref(&self, word: &str) -> bool{
        let mut dict = self;
        
        for (i, c) in word.chars().enumerate(){
            if c == '.'{
                let res = dict.children
                    .iter()
                    .any(|opt|{
                        if let Some(ref next_dict) = opt{
                            next_dict.search_ref(&word[i + 1..])
                        }else{
                            false
                        }
                    });
                
                return res;
            }else{
                if let Some(ref next_dict) = dict.children[char_index(c)]{
                    dict = next_dict.as_ref();
                }else{
                    return false;
                }
            }
        }
        
        dict.is_word_end
    }
    
    fn search(&self, word: String) -> bool {
        self.search_ref(&word)
    }
}

pub fn char_index(c: char) -> usize{
    c as usize - 'a' as usize
}
```

```typescript
class TrieNode {
    children: { [key: string]: TrieNode };
    endOfWord: boolean;
    constructor() {
        this.children = {};
        this.endOfWord = false;
    }
}

class WordDictionary {
    root: TrieNode;
    constructor() {
        this.root = new TrieNode();
    }

    addWord(word: string): void {
        let cur = this.root;

        for (const c of word) {
            if (!(c in cur.children)) {
                cur.children[c] = new TrieNode();
            }
            cur = cur.children[c];
        }
        cur.endOfWord = true;
    }

    search(word: string): boolean {
        function dfs(j: number, root: TrieNode): boolean {
            let cur = root;

            for (let i = j; i < word.length; i++) {
                const c = word[i];

                if (c === '.') {
                    for (const key in cur.children) {
                        if (
                            Object.prototype.hasOwnProperty.call(
                                cur.children,
                                key,
                            )
                        ) {
                            const child = cur.children[key];
                            if (dfs(i + 1, child)) {
                                return true;
                            }
                        }
                    }
                    return false;
                } else {
                    if (!(c in cur.children)) {
                        return false;
                    }
                    cur = cur.children[c];
                }
            }

            return cur.endOfWord;
        }
        return dfs(0, this.root);
    }
}
```

---

## Word Search II — Leetcode 212

Given an $m \times n$ board of characters and a list of words, return all words that can be formed on the board by following adjacent cells (up/down/left/right, each cell used at most once).

### Approach — Trie + Backtracking DFS

Build a trie from the word list. DFS from each cell, following trie branches. Prune when no trie path continues. Mark cells as visited during exploration.

$$
T(n) = O(m \cdot n \cdot 4^L), \quad S(n) = O(W \cdot L)
$$

where $L$ is max word length and $W$ is number of words.

### Code

```python
class Solution:
    def findWords(self, board: list[list[str]], words: list[str]) -> list[str]:
        root = {}
        for word in words:
            node = root
            for c in word:
                if c not in node:
                    node[c] = {}
                node = node[c]
            node["#"] = word

        res = []
        ROWS, COLS = len(board), len(board[0])

        def dfs(r, c, node):
            ch = board[r][c]
            if ch not in node:
                return
            node = node[ch]
            if "#" in node:
                res.append(node.pop("#"))
            board[r][c] = "."
            for dr, dc in [(0, 1), (1, 0), (0, -1), (-1, 0)]:
                nr, nc = r + dr, c + dc
                if 0 <= nr < ROWS and 0 <= nc < COLS and board[nr][nc] != ".":
                    dfs(nr, nc, node)
            board[r][c] = ch

        for r in range(ROWS):
            for c in range(COLS):
                dfs(r, c, root)
        return res
```

```go
type TrieNode struct {
    children map[byte]*TrieNode
    isWord bool
    refs int
}

func (this *TrieNode) addWord(word string) {
    cur := this
    cur.refs += 1
    for c := 0; c < len(word); c++ {
        if _, ok := cur.children[word[c]]; !ok {
            cur.children[word[c]] = &TrieNode{children: make(map[byte]*TrieNode)}
        }
        cur = cur.children[word[c]]
        cur.refs += 1
    }
    cur.isWord = true
}

func (this *TrieNode) removeWord(word string) {
    cur := this
    cur.refs += 1
    for c := 0; c < len(word); c++ {
        if _, ok := cur.children[word[c]]; ok {
            cur = cur.children[word[c]];
            cur.refs -= 1
        }
    }
}

func findWords(board [][]byte, words []string) []string {
    root := &TrieNode{children: make(map[byte]*TrieNode)}
    for _, w := range words {
        root.addWord(w);
    }
    
    ROWS, COLS := len(board), len(board[0])
    res := make(map[string]bool)
    visit := make(map[int]bool)
    
    var dfs func(int, int, *TrieNode, string)
    dfs = func(r, c int, node *TrieNode, word string) {
        if
            r < 0 || r >= ROWS ||
            c < 0 || c >= COLS ||
            node.children[board[r][c]] == nil ||
            node.children[board[r][c]].refs < 1 ||
            visit[r*COLS + c] {
            return
        }
        
        visit[r*COLS + c] = true
        node = node.children[board[r][c]]
        word += string(board[r][c])
        if node.isWord {
            node.isWord = false
            res[word] = true
            root.removeWord(word)
        }
        
        dfs(r + 1, c, node, word)
        dfs(r - 1, c, node, word)
        dfs(r, c + 1, node, word)
        dfs(r, c - 1, node, word)
        visit[r*COLS + c] = false
    }
    
    for r := 0; r < ROWS; r++ {
        for c := 0; c < COLS; c++ {
            dfs(r, c, root, "")
        }
    }
    return list(res)
}

func list(mapping map[string]bool) []string {
    res := make([]string, 0, len(mapping))
    for key, _ := range mapping {
        res = append(res, key)
    }
    return res
}
```

```rust
#[derive(Default, Debug, Clone)]
struct Trie {
    is_word_end: bool,
    children: [Option<Box<Trie>>; 26],
}

impl Solution {
    pub fn find_words(mut board: Vec<Vec<char>>, words: Vec<String>) -> Vec<String> {
        let mut trie = Trie::new();
        let (m, n) = (board.len(), board[0].len());
        
        for word in words{
            trie.insert(word);
        }
        
        let mut word = String::new();
        let mut res = vec![];
        
        for i in 0..m{
            for j in 0..n{
                Self::dfs(&mut board, &mut trie, &mut res, &mut word,  i, j);
            }
        }
        res
    }
    
    pub fn dfs(
        board: &mut Vec<Vec<char>>, 
        mut trie: &mut Trie, 
        res: &mut Vec<String>, 
        word: &mut String, 
        i: usize, 
        j: usize
    ){
        let (m, n) = (board.len(), board[0].len());
        
        if  i!= usize::MAX && 
            j!= usize::MAX && 
            i < m && 
            j < n && 
            board[i][j] != '#'
        {
            let c = board[i][j];
            
            // mark as visited
            board[i][j] = '#';

            if let Some(ref mut curr_trie) = trie.children[char_index(c)]{
                trie = curr_trie.as_mut();
            
                word.push(c);
                
                if trie.is_word_end{
                    res.push(word.clone());
                    trie.is_word_end = false;
                }
                
                for (x, y) in [(i + 1, j), (i - 1, j), (i, j + 1), (i, j - 1)]{
                    Self::dfs(board, trie, res, word, x, y);
                }
                
                word.pop();
                
            }
            
            board[i][j] = c;
            
        }
    }
}

impl Trie {

    fn new() -> Self {
        Default::default()
    }
    
    fn insert(&mut self, word: String) {
        let mut trie = self;
        
        for c in word.chars(){
            trie = trie.children[char_index(c)]
                .get_or_insert(Box::new(Trie::new()))
                .as_mut();
        }
        
        trie.is_word_end = true;
    }
}

pub fn char_index(c: char) -> usize{
    c as usize - 'a' as usize
}
```

```typescript
class TrieNode {
    children = new Array<string>(26);
    word = false;
}

class Trie {
    root = new TrieNode();

    add(word: string) {
        let current = this.root;
        for (let c of word) {
            if (!current.children[c]) current.children[c] = new TrieNode();
            current = current.children[c];
        }

        current.word = true;
    }
}

function findWords(board: string[][], words: string[]): string[] {
    const trie = new Trie();
    for (let word of words) {
        trie.add(word);
    }

    const rows = board.length;
    const cols = board[0].length;
    const resultSet = new Set<string>();

    function dfs(r: number, c: number, node: TrieNode, word: string) {
        if (r < 0 || r >= rows) return;
        if (c < 0 || c >= cols) return;
        if (board[r][c] === '.') return;

        const currentChar = board[r][c];
        const currentNode = node.children[currentChar];
        if (!currentNode) return;

        const currentWord = word + currentChar;
        if (currentNode.word) {
            resultSet.add(currentWord);
        }

        const directions = [
            [r - 1, c],
            [r, c + 1],
            [r + 1, c],
            [r, c - 1],
        ];
        for (let [nr, nc] of directions) {
            dfs(nr, nc, currentNode, currentWord);
        }

        board[r][c] = '.';
        board[r][c] = currentChar;
    }

    for (let r = 0; r < rows; r++) {
        for (let c = 0; c < cols; c++) {
            dfs(r, c, trie.root, '');
        }
    }

    return [...resultSet];
}
```

---

# Graphs

---

## Number of Islands — Leetcode 200

Given an $m \times n$ grid of `'1'`s (land) and `'0'`s (water), count the number of islands. An island is formed by connecting adjacent lands horizontally or vertically.

### Approach — BFS/DFS Grid Traversal

Iterate every cell. On finding an unvisited `'1'`, increment count and run BFS/DFS to mark all connected land as visited.

$$
T(n) = O(m \cdot n), \quad S(n) = O(m \cdot n)
$$

### Code

```python
class Solution:
    def numIslands(self, grid: list[list[str]]) -> int:
        if not grid:
            return 0
        rows, cols = len(grid), len(grid[0])
        visit = set()
        count = 0

        def bfs(r, c):
            q = deque([(r, c)])
            visit.add((r, c))
            while q:
                row, col = q.popleft()
                for dr, dc in [(0,1),(0,-1),(1,0),(-1,0)]:
                    nr, nc = row+dr, col+dc
                    if 0<=nr<rows and 0<=nc<cols and grid[nr][nc]=="1" and (nr,nc) not in visit:
                        visit.add((nr, nc))
                        q.append((nr, nc))

        for r in range(rows):
            for c in range(cols):
                if grid[r][c] == "1" and (r, c) not in visit:
                    bfs(r, c)
                    count += 1
        return count
```

```go
func numIslands(grid [][]byte) int {
	m, n := len(grid), len(grid[0])
	num_islands := 0

    var dfs func (i int, j int)
    dfs = func (i int, j int) {

		if i < 0 || i >= m { return }
		if j < 0 || j >= n { return }
		if grid[i][j] == '0' { return }

		// Mark as visited so dfs doesn't loop
		grid[i][j] = '0'

        dfs(i - 1, j)
        dfs(i + 1, j)
        dfs(i, j - 1)
        dfs(i, j + 1)
    }

    for i, row := range grid {
        for j, point := range row {
            if point == '1' {
                num_islands++
                dfs(i, j)
            }
        }
    }
    return num_islands
}

```

```rust
impl Solution {
    pub fn num_islands(mut grid: Vec<Vec<char>>) -> i32 {
        fn dfs(grid: &mut Vec<Vec<char>>, x: i32, y: i32) {
            if x < 0
                || y < 0
                || x >= grid.len() as i32
                || y >= grid[0].len() as i32
                || grid[x as usize][y as usize] == '0'
            {
                return;
            }
    
            grid[x as usize][y as usize] = '0';
    
            let directions: [(i32, i32); 4] = [(0, 1), (1, 0), (0, -1), (-1, 0)];
    
            for (add_x, add_y) in directions {
                dfs(grid, x + add_x, y + add_y);
            }
        }
    
        let mut count = 0;
        for x in 0..grid.len() {
            for y in 0..grid[0].len() {
                if grid[x][y] == '1' {
                    count += 1;
                    dfs(&mut grid, x as i32, y as i32);
                }
            }
        }
    
        count
    }
}
```

```typescript
//BFS way to solve this
const bfs = (grid, r, c) => {
    const [ROWS, COLS] = [grid.length, grid[0].length];

    const directions = [
        [-1, 0],
        [1, 0],
        [0, -1],
        [0, 1],
    ];

    let queue = [[r, c]];

    //marks as visited
    grid[r][c] = '0';

    while (queue.length > 0) {
        //dequeues the first element(current)
        let [cr, cc] = queue.shift();

        directions.forEach(([dr, dc]) => {
            let [nr, nc] = [cr + dr, cc + dc];
            if (
                !(
                    nr < 0 ||
                    nc < 0 ||
                    nr >= ROWS ||
                    nc >= COLS ||
                    grid[nr][nc] === '0'
                )
            ) {
                queue.push([nr, nc]);
                grid[nr][nc] = '0';
            }
        });
    }
};

function numIslands(grid: string[][]): number {
    const [ROWS, COLS] = [grid.length, grid[0].length];

    let islands = 0;

    for (let i = 0; i < ROWS; i++) {
        for (let j = 0; j < COLS; j++) {
            if (grid[i][j] === '1') {
                bfs(grid, i, j);
                islands++;
            }
        }
    }

    return islands;
}
```

---

## Clone Graph — Leetcode 133

Given a reference to a node in a connected undirected graph, return a deep copy of the graph.

### Approach — DFS + HashMap

Map each original node to its clone. DFS recursively clone neighbors, using the map to avoid revisiting.

$$
T(n) = O(V + E), \quad S(n) = O(V)
$$

### Code

```python
class Solution:
    def cloneGraph(self, node: 'Node') -> 'Node':
        if not node:
            return None
        old_to_new = {}

        def dfs(n):
            if n in old_to_new:
                return old_to_new[n]
            copy = Node(n.val)
            old_to_new[n] = copy
            for neighbor in n.neighbors:
                copy.neighbors.append(dfs(neighbor))
            return copy

        return dfs(node)
```

```go
/**
 * Definition for a Node.
 * type Node struct {
 *     Val int
 *     Neighbors []*Node
 * }
 */

func cloneGraph(node *Node) *Node {
	if node == nil {
		return node
	}
	visited := map[*Node]*Node{}
	return clone(node, visited)
}

func clone(node *Node, visited map[*Node]*Node) *Node {
	if _, ok := visited[node]; ok {
		return visited[node]
	}

	newNode := &Node{Val: node.Val}
	visited[node] = newNode

	for _, n := range node.Neighbors {
		newNode.Neighbors = append(newNode.Neighbors, clone(n, visited))
	}
	return newNode
}
```

```rust
use std::collections::HashMap;
use std::rc::Rc;
use std::cell::RefCell;

impl Solution {
    pub fn cloneGraph(node: Option<Rc<RefCell<Node>>>) -> Option<Rc<RefCell<Node>>> {
        let node = node?;
        let mut old_to_new: HashMap<*const RefCell<Node>, Rc<RefCell<Node>>> = HashMap::new();

        fn dfs(
            curr: Rc<RefCell<Node>>,
            old_to_new: &mut HashMap<*const RefCell<Node>, Rc<RefCell<Node>>>,
        ) -> Rc<RefCell<Node>> {
            let ptr = Rc::as_ptr(&curr);
            if let Some(cloned) = old_to_new.get(&ptr) {
                return cloned.clone();
            }

            let new_node = Rc::new(RefCell::new(Node::new(curr.borrow().val)));
            old_to_new.insert(ptr, new_node.clone());

            for neighbor in &curr.borrow().neighbors {
                if let Some(n) = neighbor {
                    let neighbor_clone = dfs(n.clone(), old_to_new);
                    new_node.borrow_mut().neighbors.push(Some(neighbor_clone));
                }
            }

            new_node
        }

        Some(dfs(node, &mut old_to_new))
    }
}
```

```rust
use std::collections::HashMap;
use std::rc::Rc;
use std::cell::RefCell;

impl Solution {
    pub fn cloneGraph(node: Option<Rc<RefCell<Node>>>) -> Option<Rc<RefCell<Node>>> {
        let node = node?;
        let mut old_to_new: HashMap<*const RefCell<Node>, Rc<RefCell<Node>>> = HashMap::new();

        fn dfs(
            curr: Rc<RefCell<Node>>,
            old_to_new: &mut HashMap<*const RefCell<Node>, Rc<RefCell<Node>>>,
        ) -> Rc<RefCell<Node>> {
            let ptr = Rc::as_ptr(&curr);
            if let Some(cloned) = old_to_new.get(&ptr) {
                return cloned.clone();
            }

            let new_node = Rc::new(RefCell::new(Node::new(curr.borrow().val)));
            old_to_new.insert(ptr, new_node.clone());

            for neighbor in &curr.borrow().neighbors {
                if let Some(n) = neighbor {
                    let neighbor_clone = dfs(n.clone(), old_to_new);
                    new_node.borrow_mut().neighbors.push(Some(neighbor_clone));
                }
            }

            new_node
        }

        Some(dfs(node, &mut old_to_new))
    }
}
```

```typescript
let dfs = (node: Node, memo: Map<Node, Node>) => {
    if (node === null) return null;

    //if this node has already been visited, simply return the counterpart node of the new graph and return
    if (memo.has(node)) return memo.get(node);

    //node hasn't been already visited, create its counterpart version for the new graph
    let newNode = new Node(node.val);
    //maps to the old graph counterpart(also marked as visited)
    memo.set(node, newNode);

    //for each edge of the old node, add that edge in the new graph node
    for (let i = 0; i < node.neighbors.length; i++) {
        newNode.neighbors.push(dfs(node.neighbors[i], memo));
    }

    return newNode;
};

function cloneGraph(node: Node | null): Node | null {
    //uses a map, maps old graph nodes with new graph ones
    //it also tells us which node of the old graph have already been visited
    let memo = new Map<Node, Node>();

    return dfs(node, memo);
}
```

---

## Max Area of Island — Leetcode 695

Given an $m \times n$ binary grid, find the maximum area of an island. An island's area is the number of cells it contains.

### Approach — DFS Returning Area

DFS from each unvisited land cell, returning $1 + $ sum of DFS on four neighbors.

$$
T(n) = O(m \cdot n), \quad S(n) = O(m \cdot n)
$$

### Code

```python
class Solution:
    def maxAreaOfIsland(self, grid: list[list[int]]) -> int:
        rows, cols = len(grid), len(grid[0])
        visit = set()

        def dfs(r, c):
            if r<0 or r>=rows or c<0 or c>=cols or grid[r][c]==0 or (r,c) in visit:
                return 0
            visit.add((r, c))
            return 1 + dfs(r+1,c) + dfs(r-1,c) + dfs(r,c+1) + dfs(r,c-1)

        area = 0
        for r in range(rows):
            for c in range(cols):
                if grid[r][c] == 1 and (r, c) not in visit:
                    area = max(area, dfs(r, c))
        return area
```

```go
func maxAreaOfIsland(grid [][]int) int {
	row, col := len(grid), len(grid[0])
	res := 0

	for i := 0; i < row; i++ {
		for j := 0; j < col; j++ {
			if grid[i][j] == 1 {
				curr := dfs(grid, i, j)
				if curr > res {
					res = curr
				}
			}
		}
	}

	return res
}

func dfs(grid [][]int, row, col int) int {
	if row < 0 || row >= len(grid) || col < 0 || col >= len(grid[0]) {
		return 0
	}

	if grid[row][col] == 0 {
		return 0
	}

	grid[row][col] = 0

	return dfs(grid, row+1, col) + dfs(grid, row-1, col) + dfs(grid, row, col+1) + dfs(grid, row, col-1) + 1
}
```

```rust
impl Solution {
    pub fn max_area_of_island(grid: Vec<Vec<i32>>) -> i32 {
        fn dfs(grid: &mut Vec<Vec<i32>>, x: i32, y: i32) -> i32 {
            if x < 0
                || y < 0
                || x >= grid.len() as i32
                || y >= grid[0].len() as i32
                || grid[x as usize][y as usize] == 0
            {
                return 0;
            }

            grid[x as usize][y as usize] = 0;

            let mut count = 1;
            let directions: [(i32, i32); 4] = [(0, 1), (1, 0), (0, -1), (-1, 0)];

            for (add_x, add_y) in directions {
                count += dfs(grid, x + add_x, y + add_y);
            }

            count
        }

        let mut max_area = 0;
        let mut new_grid = grid.clone();

        for x in 0..grid.len() {
            for y in 0..grid[0].len() {
                if new_grid[x][y] == 1 {
                    max_area = max_area.max(dfs(&mut new_grid, x as i32, y as i32));
                }
            }
        }

        max_area
    }
}
```

```typescript
function maxAreaOfIsland(grid: number[][]): number {
    let directions = [
        [-1, 0],
        [1, 0],
        [0, -1],
        [0, 1],
    ];

    let rows = grid.length;
    let columns = grid[0].length;
    const dfs = (grid, r, c) => {
        let cells = 0;
        if (r < 0 || r >= rows || c < 0 || c >= columns || !grid[r][c])
            return 0;
        grid[r][c] = 0;
        directions.forEach(([dR, dC]) => (cells += dfs(grid, r + dR, c + dC)));

        return cells + 1;
    };

    let max = 0;

    for (let i = 0; i < rows; i++) {
        for (let j = 0; j < columns; j++) {
            max = Math.max(max, dfs(grid, i, j));
        }
    }

    return max;
}
```

---

## Pacific Atlantic Water Flow — Leetcode 417

Given an $m \times n$ matrix of heights, return list of cells where water can flow to both Pacific (top/left) and Atlantic (right/bottom) oceans. Water flows to adjacent cells with equal or lesser height.

### Approach — Reverse DFS from Ocean Borders

DFS from Pacific border cells and Atlantic border cells separately. Intersection of reachable sets gives the result.

$$
T(n) = O(m \cdot n), \quad S(n) = O(m \cdot n)
$$

### Code

```python
class Solution:
    def pacificAtlantic(self, heights: list[list[int]]) -> list[list[int]]:
        rows, cols = len(heights), len(heights[0])
        pac, atl = set(), set()

        def dfs(r, c, visit, prev):
            if (r,c) in visit or r<0 or c<0 or r>=rows or c>=cols or heights[r][c]<prev:
                return
            visit.add((r, c))
            for dr, dc in [(0,1),(0,-1),(1,0),(-1,0)]:
                dfs(r+dr, c+dc, visit, heights[r][c])

        for c in range(cols):
            dfs(0, c, pac, heights[0][c])
            dfs(rows-1, c, atl, heights[rows-1][c])
        for r in range(rows):
            dfs(r, 0, pac, heights[r][0])
            dfs(r, cols-1, atl, heights[r][cols-1])

        return [[r,c] for r in range(rows) for c in range(cols) if (r,c) in pac and (r,c) in atl]
```

```go
func pacificAtlantic(heights [][]int) [][]int {
    ROWS, COLS := len(heights), len(heights[0])
    pac, atl := make(map[int]bool), make(map[int] bool)
    
    var dfs func(int, int, map[int]bool, int)
    dfs = func(r, c int, visit map[int]bool, prevHeight int) {
        if (
            visit[r*COLS + c] ||
            r < 0 ||
            c < 0 ||
            r == ROWS ||
            c == COLS ||
            heights[r][c] < prevHeight) {
            return;
        }
        visit[r*COLS + c] = true
        dfs(r + 1, c, visit, heights[r][c])
        dfs(r - 1, c, visit, heights[r][c])
        dfs(r, c + 1, visit, heights[r][c])
        dfs(r, c - 1, visit, heights[r][c])
    }
    
    for c := 0; c < COLS; c++ {
        dfs(0, c, pac, heights[0][c])
        dfs(ROWS - 1, c, atl, heights[ROWS - 1][c])
    }
    
    for r := 0; r < ROWS; r++ {
        dfs(r, 0, pac, heights[r][0])
        dfs(r, COLS - 1, atl, heights[r][COLS - 1])
    }
    
    res := make([][]int, 0)
    for r := 0; r < ROWS; r++ {
        for c := 0; c < COLS; c++ {
            if pac[r*COLS + c] && atl[r*COLS + c] {
                res = append(res, []int{r, c})
            }
        }
    }
    return res
}
```

```rust
use std::collections::HashSet;

impl Solution {
    pub fn pacific_atlantic(heights: Vec<Vec<i32>>) -> Vec<Vec<i32>> {
        fn dfs(
            heights: &Vec<Vec<i32>>,
            x: i32,
            y: i32,
            visit: &mut HashSet<(i32, i32)>,
            prev: i32,
        ) {
            if x < 0
                || y < 0
                || x == heights.len() as i32
                || y == heights[0].len() as i32
                || heights[x as usize][y as usize] < prev
                || visit.contains(&(x, y))
            {
                return;
            }
            visit.insert((x, y));
            for (add_x, add_y) in [(0, 1), (1, 0), (0, -1), (-1, 0)] {
                dfs(
                    heights,
                    x + add_x,
                    y + add_y,
                    visit,
                    heights[x as usize][y as usize],
                );
            }
        }

        let (mut pac, mut atl) = (HashSet::new(), HashSet::new());
        let (n_rows, n_cols) = (heights.len(), heights[0].len());

        for x in 0..n_rows {
            dfs(&heights, x as i32, 0, &mut pac, heights[x][0]);
            dfs(
                &heights,
                x as i32,
                n_cols as i32 - 1,
                &mut atl,
                heights[x][n_cols - 1],
            );
        }

        for y in 0..n_cols {
            dfs(&heights, 0, y as i32, &mut pac, heights[0][y]);
            dfs(
                &heights,
                n_rows as i32 - 1,
                y as i32,
                &mut atl,
                heights[n_rows - 1][y],
            );
        }

        (0..n_rows)
            .flat_map(|x| (0..n_cols).map(move |y| (x, y)))
            .filter(|(x, y)| {
                pac.contains(&(*x as i32, *y as i32)) && atl.contains(&(*x as i32, *y as i32))
            })
            .map(|(x, y)| vec![x as i32, y as i32])
            .collect()
    }
}
```

```typescript
/**
 * Breath First Search implementation
 * @param matrix
 * @param queue
 * @param visited
 */
const bfs = (
    matrix: number[][],
    queue: number[][],
    visited: boolean[][],
): void => {
    let m = matrix.length,
        n = matrix[0].length;
    let directions = [
        [1, 0],
        [-1, 0],
        [0, 1],
        [0, -1],
    ];

    while (queue.length > 0) {
        const [qCordx, qCordy] = queue.shift()!;
        for (let dir of directions) {
            const x = qCordx + dir[0],
                y = qCordy + dir[1];
            if (
                !(
                    x < 0 ||
                    y < 0 ||
                    x >= m ||
                    y >= n ||
                    visited[x][y] ||
                    matrix[x][y] < matrix[qCordx][qCordy]
                )
            ) {
                visited[x][y] = true;
                queue.push([x, y]);
            }
        }
    }
};

/**
 * Creates a Matrix NXM with false values
 */
const createMatrix = (n: number, m: number): boolean[][] =>
    Array.from({ length: n }, () => Array.from({ length: m }, () => false));

function pacificAtlantic(heights: number[][]): number[][] {
    const ROWS = heights.length,
        COLS = heights[0].length;
    let pacific: boolean[][] = createMatrix(ROWS, COLS);
    let atlantic: boolean[][] = createMatrix(ROWS, COLS);
    let pacQueue: number[][] = [];
    let atlQueue: number[][] = [];
    let results: number[][] = [];

    // Set as 'true' Pacific edges
    for (let i = 0; i < ROWS; i++) {
        pacific[i][0] = true;
        atlantic[i][COLS - 1] = true;
        atlQueue.push([i, COLS - 1]);
        pacQueue.push([i, 0]);
    }
    // Set as 'true' atlantic edges
    for (let j = 0; j < COLS; j++) {
        pacific[0][j] = true;
        atlantic[ROWS - 1][j] = true;
        atlQueue.push([ROWS - 1, j]);
        pacQueue.push([0, j]);
    }

    // BFS
    bfs(heights, pacQueue, pacific);
    bfs(heights, atlQueue, atlantic);

    // Verify intersections
    for (let i = 0; i < ROWS; i++) {
        for (let j = 0; j < COLS; j++) {
            if (pacific[i][j] && atlantic[i][j]) results.push([i, j]);
        }
    }

    return results;
}
```

---

## Surrounded Regions — Leetcode 130

Given an $m \times n$ board of `'X'` and `'O'`, capture all regions surrounded by `'X'`. A region is captured by flipping all `'O'`s into `'X'`s in a surrounded region.

### Approach — Border DFS + Reverse Thinking

DFS from border `'O'` cells, mark them as `'T'` (temp). Flip all remaining `'O'` to `'X'`, then restore `'T'` back to `'O'`.

$$
T(n) = O(m \cdot n), \quad S(n) = O(m \cdot n)
$$

### Code

```python
class Solution:
    def solve(self, board: list[list[str]]) -> None:
        rows, cols = len(board), len(board[0])

        def capture(r, c):
            if r<0 or c<0 or r>=rows or c>=cols or board[r][c]!="O":
                return
            board[r][c] = "T"
            capture(r+1,c); capture(r-1,c); capture(r,c+1); capture(r,c-1)

        for r in range(rows):
            for c in range(cols):
                if board[r][c]=="O" and (r in (0,rows-1) or c in (0,cols-1)):
                    capture(r, c)
        for r in range(rows):
            for c in range(cols):
                if board[r][c]=="O": board[r][c]="X"
                elif board[r][c]=="T": board[r][c]="O"
```

```go
func solve(board [][]byte) {
	m := len(board)
	n := len(board[0])

	for i := 0; i < n; i++ {
		dfs(board, 0, i)
		dfs(board, m-1, i)
	}

	for i := 0; i < m; i++ {
		dfs(board, i, 0)
		dfs(board, i, n-1)
	}

	for i := 0; i < m; i++ {
		for j := 0; j < n; j++ {
			if board[i][j] == 'O' {
				board[i][j] = 'X'
			}

			if board[i][j] == '*' {
				board[i][j] = 'O'
			}
		}
	}
}

func dfs(board [][]byte, m int, n int) {
	if m < 0 || m >= len(board) || n < 0 || n >= len(board[0]) || board[m][n] == 'X' || board[m][n] == '*' {
		return
	}

	board[m][n] = '*'
	dfs(board, m+1, n)
	dfs(board, m-1, n)
	dfs(board, m, n+1)
	dfs(board, m, n-1)
}
```

```rust
impl Solution {
    pub fn solve(board: &mut Vec<Vec<char>>) {
        if board.is_empty() || board[0].is_empty() {
            return;
        }
        let rows = board.len();
        let cols = board[0].len();

        fn dfs(r: usize, c: usize, board: &mut Vec<Vec<char>>) {
            if board[r][c] != 'O' {
                return;
            }
            board[r][c] = 'T';

            let directions = [(0, 1), (0, -1), (1, 0), (-1, 0)];
            for (dr, dc) in directions {
                let nr = r as i32 + dr;
                let nc = c as i32 + dc;
                if nr >= 0 && nr < board.len() as i32 && nc >= 0 && nc < board[0].len() as i32 {
                    dfs(nr as usize, nc as usize, board);
                }
            }
        }

        for r in 0..rows {
            if board[r][0] == 'O' { dfs(r, 0, board); }
            if board[r][cols - 1] == 'O' { dfs(r, cols - 1, board); }
        }
        for c in 0..cols {
            if board[0][c] == 'O' { dfs(0, c, board); }
            if board[rows - 1][c] == 'O' { dfs(rows - 1, c, board); }
        }

        for r in 0..rows {
            for c in 0..cols {
                if board[r][c] == 'O' {
                    board[r][c] = 'X';
                } else if board[r][c] == 'T' {
                    board[r][c] = 'O';
                }
            }
        }
    }
}
```

```rust
impl Solution {
    pub fn solve(board: &mut Vec<Vec<char>>) {
        if board.is_empty() || board[0].is_empty() {
            return;
        }
        let rows = board.len();
        let cols = board[0].len();

        fn dfs(r: usize, c: usize, board: &mut Vec<Vec<char>>) {
            if board[r][c] != 'O' {
                return;
            }
            board[r][c] = 'T';

            let directions = [(0, 1), (0, -1), (1, 0), (-1, 0)];
            for (dr, dc) in directions {
                let nr = r as i32 + dr;
                let nc = c as i32 + dc;
                if nr >= 0 && nr < board.len() as i32 && nc >= 0 && nc < board[0].len() as i32 {
                    dfs(nr as usize, nc as usize, board);
                }
            }
        }

        for r in 0..rows {
            if board[r][0] == 'O' { dfs(r, 0, board); }
            if board[r][cols - 1] == 'O' { dfs(r, cols - 1, board); }
        }
        for c in 0..cols {
            if board[0][c] == 'O' { dfs(0, c, board); }
            if board[rows - 1][c] == 'O' { dfs(rows - 1, c, board); }
        }

        for r in 0..rows {
            for c in 0..cols {
                if board[r][c] == 'O' {
                    board[r][c] = 'X';
                } else if board[r][c] == 'T' {
                    board[r][c] = 'O';
                }
            }
        }
    }
}
```

```typescript
/**
 Do not return anything, modify board in-place instead.
 */
function solve(board: string[][]): void {
    const rowLen = board.length;
    const colLen = board[0].length;
    const lastRow = rowLen - 1;
    const lastCol = colLen - 1;

    for (let r = 0; r < rowLen; ++r) {
        markSeen(r, 0);
        markSeen(r, lastCol);
    }
    for (let c = 1; c < lastCol; ++c) {
        markSeen(0, c);
        markSeen(lastRow, c);
    }

    for (let r = 0; r < rowLen; ++r) {
        for (let c = 0; c < colLen; ++c) {
            switch (board[r][c]) {
                case 'O':
                    board[r][c] = 'X';
                    break;
                case 'A':
                    board[r][c] = 'O';
                    break;
            }
        }
    }

    function markSeen(r: number, c: number): void {
        if (!inBounds(r, c) || board[r][c] !== 'O') {
            return;
        }

        board[r][c] = 'A';

        markSeen(r - 1, c);
        markSeen(r + 1, c);
        markSeen(r, c - 1);
        markSeen(r, c + 1);
    }

    function inBounds(r: number, c: number): boolean {
        return r >= 0 && c >= 0 && r < rowLen && c < colLen;
    }
}
```

---

## Rotting Oranges — Leetcode 994

Given a grid where `0` = empty, `1` = fresh, `2` = rotten. Every minute rotten oranges rot adjacent fresh ones. Return minutes until no fresh orange remains, or `-1` if impossible.

### Approach — Multi-Source BFS

BFS from all initially rotten oranges simultaneously. Track fresh count; decrement on rot. Return time when fresh reaches 0.

$$
T(n) = O(m \cdot n), \quad S(n) = O(m \cdot n)
$$

### Code

```python
class Solution:
    def orangesRotting(self, grid: list[list[int]]) -> int:
        rows, cols = len(grid), len(grid[0])
        q = deque()
        fresh = 0
        for r in range(rows):
            for c in range(cols):
                if grid[r][c] == 2: q.append((r, c))
                elif grid[r][c] == 1: fresh += 1
        if fresh == 0: return 0
        time = 0
        while q:
            for _ in range(len(q)):
                r, c = q.popleft()
                for dr, dc in [(0,1),(0,-1),(1,0),(-1,0)]:
                    nr, nc = r+dr, c+dc
                    if 0<=nr<rows and 0<=nc<cols and grid[nr][nc]==1:
                        grid[nr][nc] = 2
                        fresh -= 1
                        q.append((nr, nc))
            time += 1
        return time-1 if fresh==0 else -1
```

```go
const ROW = 0
const COL = 1
func orangesRotting(grid [][]int) int {
    q := make([][]int, 0)
    fresh := 0
    time := 0
    
    for r := 0; r < len(grid); r++ {
        for c := 0; c < len(grid[0]); c++ {
            if grid[r][c] == 1 {
                fresh += 1
            }
            if grid[r][c] == 2 {
                q = append(q, []int{r, c})
            }
        }
    }
    
    directions := [4][2]int{{0, 1}, {0, -1}, {1, 0}, {-1, 0}}
    for fresh > 0 && len(q) != 0 {
        length := len(q)
        for i := 0; i < length; i++ {
            cell := q[0]
            q = q[1:]
            
            for _, d := range directions {
                row, col := cell[ROW] + d[ROW], cell[COL] + d[COL]

                // if in bounds and notrotten, make rotten
                // and add to q
                if(
                    row >= 0 && row < len(grid) &&
                    col >= 0 && col < len(grid[0]) &&
                    grid[row][col] == 1) {
                    grid[row][col] = 2
                    q = append(q, []int{row, col})
                    fresh -= 1
                }
            }         
        }
        time += 1
    }
    
    if fresh == 0 {
        return time;
    }
    return -1
}
```

```rust
use std::collections::VecDeque;

impl Solution {
    pub fn oranges_rotting(mut grid: Vec<Vec<i32>>) -> i32 {
        let rows = grid.len();
        let cols = grid[0].len();
        let mut queue = VecDeque::new();
        let mut fresh = 0;

        for r in 0..rows {
            for c in 0..cols {
                if grid[r][c] == 1 {
                    fresh += 1;
                } else if grid[r][c] == 2 {
                    queue.push_back((r, c));
                }
            }
        }

        let mut time = 0;
        let directions = [(0, 1), (0, -1), (1, 0), (-1, 0)];

        while !queue.is_empty() && fresh > 0 {
            let len = queue.len();
            for _ in 0..len {
                let (r, c) = queue.pop_front().unwrap();
                for (dr, dc) in directions {
                    let nr = r as i32 + dr;
                    let nc = c as i32 + dc;
                    if nr >= 0 && nr < rows as i32 && nc >= 0 && nc < cols as i32 {
                        let (nr, nc) = (nr as usize, nc as usize);
                        if grid[nr][nc] == 1 {
                            grid[nr][nc] = 2;
                            fresh -= 1;
                            queue.push_back((nr, nc));
                        }
                    }
                }
            }
            time += 1;
        }

        if fresh == 0 { time } else { -1 }
    }
}
```

```rust
use std::collections::VecDeque;

impl Solution {
    pub fn oranges_rotting(mut grid: Vec<Vec<i32>>) -> i32 {
        let rows = grid.len();
        let cols = grid[0].len();
        let mut queue = VecDeque::new();
        let mut fresh = 0;

        for r in 0..rows {
            for c in 0..cols {
                if grid[r][c] == 1 {
                    fresh += 1;
                } else if grid[r][c] == 2 {
                    queue.push_back((r, c));
                }
            }
        }

        let mut time = 0;
        let directions = [(0, 1), (0, -1), (1, 0), (-1, 0)];

        while !queue.is_empty() && fresh > 0 {
            let len = queue.len();
            for _ in 0..len {
                let (r, c) = queue.pop_front().unwrap();
                for (dr, dc) in directions {
                    let nr = r as i32 + dr;
                    let nc = c as i32 + dc;
                    if nr >= 0 && nr < rows as i32 && nc >= 0 && nc < cols as i32 {
                        let (nr, nc) = (nr as usize, nc as usize);
                        if grid[nr][nc] == 1 {
                            grid[nr][nc] = 2;
                            fresh -= 1;
                            queue.push_back((nr, nc));
                        }
                    }
                }
            }
            time += 1;
        }

        if fresh == 0 { time } else { -1 }
    }
}
```

```typescript
function orangesRotting(grid: number[][]): number {
    let [ROWS, COLS, time, fresh, q] = [grid.length, grid[0].length, 0, 0, []];
    let dirs = [
        [0, 1],
        [0, -1],
        [1, 0],
        [-1, 0],
    ];

    // count fresh oranges and add rotten oranges to queue
    for (let i = 0; i < ROWS; i++) {
        for (let j = 0; j < COLS; j++) {
            if (grid[i][j] === 1) {
                fresh++;
            }
            if (grid[i][j] === 2) {
                q.push([i, j]);
            }
        }
    }

    while (q.length > 0 && fresh > 0) {
        let qLen = q.length;

        for (let rot = 0; rot < qLen; rot++) {
            let [row, col] = q.shift();

            for (let dir of dirs) {
                let [r, c] = [row + dir[0], col + dir[1]];

                if (
                    r < 0 ||
                    r >= ROWS ||
                    c < 0 ||
                    c >= COLS ||
                    grid[r][c] !== 1
                ) {
                    continue;
                }

                grid[r][c] = 2;
                fresh--;
                q.push([r, c]);
            }
        }
        time++;
    }
    return fresh > 0 ? -1 : time;
}
```

---

## Walls and Gates — Leetcode 286

Given an $m \times n$ grid with `-1` (wall), `0` (gate), `INF` (empty room). Fill each empty room with distance to its nearest gate.

### Approach — Multi-Source BFS from Gates

BFS simultaneously from all gates. First visit = shortest distance. Leave `INF` if unreachable.

$$
T(n) = O(m \cdot n), \quad S(n) = O(m \cdot n)
$$

### Code

```python
class Solution:
    def wallsAndGates(self, rooms: list[list[int]]) -> None:
        rows, cols = len(rooms), len(rooms[0])
        q = deque()
        for r in range(rows):
            for c in range(cols):
                if rooms[r][c] == 0: q.append((r, c))
        dist = 0
        while q:
            for _ in range(len(q)):
                r, c = q.popleft()
                for dr, dc in [(0,1),(0,-1),(1,0),(-1,0)]:
                    nr, nc = r+dr, c+dc
                    if 0<=nr<rows and 0<=nc<cols and rooms[nr][nc]==2147483647:
                        rooms[nr][nc] = dist+1
                        q.append((nr, nc))
            dist += 1
```

```go
func wallsAndGates(rooms [][]int) {
	if len(rooms) == 0 || len(rooms[0]) == 0 {
		return
	}
	rows, cols := len(rooms), len(rooms[0])
	queue := [][]int{}

	for r := 0; r < rows; r++ {
		for c := 0; c < cols; c++ {
			if rooms[r][c] == 0 {
				queue = append(queue, []int{r, c})
			}
		}
	}

	dirs := [][]int{{0, 1}, {0, -1}, {1, 0}, {-1, 0}}
	dist := 0
	for len(queue) > 0 {
		size := len(queue)
		dist++
		for i := 0; i < size; i++ {
			r, c := queue[0][0], queue[0][1]
			queue = queue[1:]

			for _, d := range dirs {
				nr, nc := r+d[0], c+d[1]
				if nr >= 0 && nr < rows && nc >= 0 && nc < cols && rooms[nr][nc] == 2147483647 {
					rooms[nr][nc] = dist
					queue = append(queue, []int{nr, nc})
				}
			}
		}
	}
}
```

```go
func wallsAndGates(rooms [][]int) {
	if len(rooms) == 0 || len(rooms[0]) == 0 {
		return
	}
	rows, cols := len(rooms), len(rooms[0])
	queue := [][]int{}

	for r := 0; r < rows; r++ {
		for c := 0; c < cols; c++ {
			if rooms[r][c] == 0 {
				queue = append(queue, []int{r, c})
			}
		}
	}

	dirs := [][]int{{0, 1}, {0, -1}, {1, 0}, {-1, 0}}
	dist := 0
	for len(queue) > 0 {
		size := len(queue)
		dist++
		for i := 0; i < size; i++ {
			r, c := queue[0][0], queue[0][1]
			queue = queue[1:]

			for _, d := range dirs {
				nr, nc := r+d[0], c+d[1]
				if nr >= 0 && nr < rows && nc >= 0 && nc < cols && rooms[nr][nc] == 2147483647 {
					rooms[nr][nc] = dist
					queue = append(queue, []int{nr, nc})
				}
			}
		}
	}
}
```

```rust
use std::collections::VecDeque;

impl Solution {
    pub fn walls_and_gates(rooms: &mut Vec<Vec<i32>>) {
        if rooms.is_empty() || rooms[0].is_empty() {
            return;
        }
        let rows = rooms.len();
        let cols = rooms[0].len();
        let mut queue = VecDeque::new();

        for r in 0..rows {
            for c in 0..cols {
                if rooms[r][c] == 0 {
                    queue.push_back((r, c));
                }
            }
        }

        let directions = [(0, 1), (0, -1), (1, 0), (-1, 0)];
        while let Some((r, c)) = queue.pop_front() {
            for (dr, dc) in directions {
                let nr = r as i32 + dr;
                let nc = c as i32 + dc;
                if nr >= 0 && nr < rows as i32 && nc >= 0 && nc < cols as i32 {
                    let (nr, nc) = (nr as usize, nc as usize);
                    if rooms[nr][nc] == i32::MAX {
                        rooms[nr][nc] = rooms[r][c] + 1;
                        queue.push_back((nr, nc));
                    }
                }
            }
        }
    }
}
```

```rust
use std::collections::VecDeque;

impl Solution {
    pub fn walls_and_gates(rooms: &mut Vec<Vec<i32>>) {
        if rooms.is_empty() || rooms[0].is_empty() {
            return;
        }
        let rows = rooms.len();
        let cols = rooms[0].len();
        let mut queue = VecDeque::new();

        for r in 0..rows {
            for c in 0..cols {
                if rooms[r][c] == 0 {
                    queue.push_back((r, c));
                }
            }
        }

        let directions = [(0, 1), (0, -1), (1, 0), (-1, 0)];
        while let Some((r, c)) = queue.pop_front() {
            for (dr, dc) in directions {
                let nr = r as i32 + dr;
                let nc = c as i32 + dc;
                if nr >= 0 && nr < rows as i32 && nc >= 0 && nc < cols as i32 {
                    let (nr, nc) = (nr as usize, nc as usize);
                    if rooms[nr][nc] == i32::MAX {
                        rooms[nr][nc] = rooms[r][c] + 1;
                        queue.push_back((nr, nc));
                    }
                }
            }
        }
    }
}
```

```typescript
function wallsAndGates(rooms: number[][]): void {
    if (rooms.length === 0 || rooms[0].length === 0) return;
    const rows = rooms.length;
    const cols = rooms[0].length;
    const queue: [number, number][] = [];

    for (let r = 0; r < rows; r++) {
        for (let c = 0; c < cols; c++) {
            if (rooms[r][c] === 0) {
                queue.push([r, c]);
            }
        }
    }

    const directions = [[0, 1], [0, -1], [1, 0], [-1, 0]];
    while (queue.length > 0) {
        const [r, c] = queue.shift()!;
        for (const [dr, dc] of directions) {
            const nr = r + dr;
            const nc = c + dc;
            if (nr >= 0 && nr < rows && nc >= 0 && nc < cols && rooms[nr][nc] === 2147483647) {
                rooms[nr][nc] = rooms[r][c] + 1;
                queue.push([nr, nc]);
            }
        }
    }
}
```

```typescript
function wallsAndGates(rooms: number[][]): void {
    if (rooms.length === 0 || rooms[0].length === 0) return;
    const rows = rooms.length;
    const cols = rooms[0].length;
    const queue: [number, number][] = [];

    for (let r = 0; r < rows; r++) {
        for (let c = 0; c < cols; c++) {
            if (rooms[r][c] === 0) {
                queue.push([r, c]);
            }
        }
    }

    const directions = [[0, 1], [0, -1], [1, 0], [-1, 0]];
    while (queue.length > 0) {
        const [r, c] = queue.shift()!;
        for (const [dr, dc] of directions) {
            const nr = r + dr;
            const nc = c + dc;
            if (nr >= 0 && nr < rows && nc >= 0 && nc < cols && rooms[nr][nc] === 2147483647) {
                rooms[nr][nc] = rooms[r][c] + 1;
                queue.push([nr, nc]);
            }
        }
    }
}
```

---

## Course Schedule — Leetcode 207

Given `numCourses` and prerequisites `[a, b]` meaning `b` must be taken before `a`. Return `true` if all courses can be finished.

### Approach — DFS Cycle Detection

Build adjacency list. DFS from each node; detect cycle via visit set (in-path tracking). Clear node from prereq map on success for memoization.

$$
T(n) = O(P + N), \quad S(n) = O(P + N)
$$

where $P$ = prerequisites, $N$ = courses.

### Code

```python
class Solution:
    def canFinish(self, numCourses: int, prerequisites: list[list[int]]) -> bool:
        preMap = {i: [] for i in range(numCourses)}
        for crs, pre in prerequisites:
            preMap[crs].append(pre)
        visit = set()

        def dfs(crs):
            if crs in visit: return False
            if preMap[crs] == []: return True
            visit.add(crs)
            for pre in preMap[crs]:
                if not dfs(pre): return False
            visit.remove(crs)
            preMap[crs] = []
            return True

        for c in range(numCourses):
            if not dfs(c): return False
        return True
```

```go
func canFinish(numCourses int, prerequisites [][]int) bool {
	graph := make(map[int][]int)

	for _, prer := range prerequisites {
		graph[prer[1]] = append(graph[prer[1]], prer[0])
	}

	visitSet := make(map[int]struct{})

	var dfs func(course int) bool

	dfs = func(course int) bool {
		if _, ok := visitSet[course]; ok {
			return false
		}

		if len(graph[course]) == 0 {
			return true
		}

		visitSet[course] = struct{}{}

		for _, pre := range graph[course] {
			if !dfs(pre) {
				return false
			}
		}
		delete(visitSet, course)

		graph[course] = []int{}

		return true
	}

	for i := 0; i < numCourses; i++ {
		if !dfs(i) {
			return false
		}
	}

	return true
}
```

```rust
impl Solution {
    pub fn can_finish(num_courses: i32, prerequisites: Vec<Vec<i32>>) -> bool {
        let mut graph = vec![vec![]; num_courses as usize];
        let mut visited = vec![0; num_courses as usize];

        for edge in prerequisites {
            graph[edge[0] as usize].push(edge[1] as usize);
        }

        for i in 0..num_courses as usize {
            if !Self::dfs(i, &graph, &mut visited) {
                return false;
            }
        }

        true
    }

    fn dfs(i: usize, graph: &Vec<Vec<usize>>, visited: &mut Vec<i32>) -> bool {
        if visited[i] == 1 {
            return false;
        }

        if visited[i] == -1 {
            return true;
        }

        visited[i] = 1;

        for j in graph[i].iter() {
            if !Self::dfs(*j, graph, visited) {
                return false;
            }
        }

        visited[i] = -1;

        true
    }
}
```

```typescript
function canFinish(numCourses: number, prerequisites: number[][]): boolean {
    const graph = createGraph(numCourses, prerequisites);
    let seen = new Set();
    let seeing = new Set();

    function explore(course: number): boolean {
        if (seen.has(course)) {
            return true;
        }
        if (seeing.has(course)) {
            return false;
        }

        seeing.add(course);
        for (let neighbor of graph[course]) {
            if (!explore(neighbor)) {
                return false;
            }
        }

        seen.add(course);
        seeing.delete(course);
        return true;
    }

    for (let i = 0; i < numCourses; i++) {
        if (!explore(i)) {
            return false;
        }
    }
    return true;
}

function createGraph(numCourses: number, edges: number[][]): number[][] {
    const graph = Array.from({ length: numCourses }, () => []);

    for (let edge of edges) {
        let [a, b] = edge;

        if (!(a in graph)) {
            graph[a] = [];
        }
        if (!(b in graph)) {
            graph[b] = [];
        }
        graph[a].push(b);
    }
    return graph;
}
```

---

## Course Schedule II — Leetcode 210

Given `numCourses` and prerequisites, return the ordering of courses to finish all. Return `[]` if impossible.

### Approach — Topological Sort (Post-Order DFS)

DFS with cycle detection. Use `cycle` set for in-path tracking, `visit` set for processed nodes. Append to output in post-order, reverse at end.

$$
T(n) = O(P + N), \quad S(n) = O(P + N)
$$

### Code

```python
class Solution:
    def findOrder(self, numCourses: int, prerequisites: list[list[int]]) -> list[int]:
        preMap = {i: [] for i in range(numCourses)}
        for crs, pre in prerequisites:
            preMap[crs].append(pre)
        output = []
        visit, cycle = set(), set()

        def dfs(crs):
            if crs in cycle: return False
            if crs in visit: return True
            cycle.add(crs)
            for pre in preMap[crs]:
                if not dfs(pre): return False
            cycle.remove(crs)
            visit.add(crs)
            output.append(crs)
            return True

        for c in range(numCourses):
            if not dfs(c): return []
        return output
```

```go
const CRS = 0
const PRE = 1
func findOrder(numCourses int, prerequisites [][]int) []int {
    prereq := make([][]int, 0)
    for i := 0; i < numCourses; i++ {
        prereq = append(prereq, make([]int, 0))
    }
    for _, edge := range prerequisites {
        prereq[edge[CRS]] = append(prereq[edge[CRS]], edge[PRE])
    }
    
    output := make([]int, 0)
    visit, cycle := make([]bool, numCourses), make([]bool, numCourses)
    
    var dfs func(int) bool
    dfs = func(crs int) bool {
        if cycle[crs] {
            return false
        } else if visit[crs] {
            return true
        }
        
        cycle[crs] = true
        for _, pre := range prereq[crs] {
            if !dfs(pre) {
                return false
            }
        }
        cycle[crs] = false
        visit[crs] = true
        output = append(output, crs)
        return true
    }
    
    for c := 0; c < numCourses; c++ {
        if dfs(c) == false {
            return []int{}
        }
    }
    return output
}
```

```rust
use std::collections::VecDeque;

impl Solution {
    pub fn find_order(num_courses: i32, prerequisites: Vec<Vec<i32>>) -> Vec<i32> {
        let n = num_courses as usize;
        let mut adj = vec![vec![]; n];
        let mut indegree = vec![0; n];

        for p in &prerequisites {
            let (crs, pre) = (p[0] as usize, p[1] as usize);
            adj[pre].push(crs);
            indegree[crs] += 1;
        }

        let mut queue = VecDeque::new();
        for i in 0..n {
            if indegree[i] == 0 {
                queue.push_back(i);
            }
        }

        let mut res = Vec::new();
        while let Some(curr) = queue.pop_front() {
            res.push(curr as i32);
            for &next in &adj[curr] {
                indegree[next] -= 1;
                if indegree[next] == 0 {
                    queue.push_back(next);
                }
            }
        }

        if res.len() == n { res } else { vec![] }
    }
}
```

```rust
use std::collections::VecDeque;

impl Solution {
    pub fn find_order(num_courses: i32, prerequisites: Vec<Vec<i32>>) -> Vec<i32> {
        let n = num_courses as usize;
        let mut adj = vec![vec![]; n];
        let mut indegree = vec![0; n];

        for p in &prerequisites {
            let (crs, pre) = (p[0] as usize, p[1] as usize);
            adj[pre].push(crs);
            indegree[crs] += 1;
        }

        let mut queue = VecDeque::new();
        for i in 0..n {
            if indegree[i] == 0 {
                queue.push_back(i);
            }
        }

        let mut res = Vec::new();
        while let Some(curr) = queue.pop_front() {
            res.push(curr as i32);
            for &next in &adj[curr] {
                indegree[next] -= 1;
                if indegree[next] == 0 {
                    queue.push_back(next);
                }
            }
        }

        if res.len() == n { res } else { vec![] }
    }
}
```

```typescript
function findOrder(numCourses: number, prerequisites: number[][]): number[] {
    const prereq = [];
    for (let i = 0; i < numCourses; i++) {
        prereq[i] = [];
    }
    for (const [crs, pre] of prerequisites) {
        prereq[crs].push(pre);
    }

    const output = [];
    const visit = new Set();
    const cycle = new Set();

    function dfs(course: number): boolean {
        if (cycle.has(course)) {
            return false;
        }
        if (visit.has(course)) {
            return true;
        }

        cycle.add(course);
        for (const pre of prereq[course]) {
            if (!dfs(pre)) {
                return false;
            }
        }
        cycle.delete(course);
        visit.add(course);
        output.push(course);
        return true;
    }

    for (let j = 0; j < numCourses; j++) {
        if (!dfs(j)) {
            return [];
        }
    }

    return output;
}
```

---

## Redundant Connection — Leetcode 684

Given a tree with $n$ nodes and $n$ edges (one extra edge added), find the edge that can be removed to restore a tree. Return the last such edge in input.

### Approach — Union-Find by Rank

Track parent and rank arrays. For each edge, find root parents. If same parent = redundant connection. Otherwise union by rank.

$$
T(n) = O(n \cdot \alpha(n)), \quad S(n) = O(n)
$$

where $\alpha$ is inverse Ackermann (nearly constant).

### Code

```python
class Solution:
    def findRedundantConnection(self, edges: list[list[int]]) -> list[int]:
        par = [i for i in range(len(edges)+1)]
        rank = [1]*(len(edges)+1)

        def find(n):
            p = par[n]
            while p != par[p]:
                par[p] = par[par[p]]
                p = par[p]
            return p

        def union(n1, n2):
            p1, p2 = find(n1), find(n2)
            if p1 == p2: return False
            if rank[p1] > rank[p2]:
                par[p2] = p1
                rank[p1] += rank[p2]
            else:
                par[p1] = p2
                rank[p2] += rank[p1]
            return True

        for n1, n2 in edges:
            if not union(n1, n2):
                return [n1, n2]
```

```go
func findRedundantConnection(edges [][]int) []int {
	parent := make([]int, len(edges)+1)

	for i := 0; i < len(parent); i++ {
		parent[i] = i
	}

	for _, edge := range edges {
		if find(parent, edge[0]) == find(parent, edge[1]) {
			return edge
		}

		unify(parent, edge[0], edge[1])
	}

	return []int{}
}

func find(parent []int, num int) int {
	if parent[num] == num {
		return num
	}

	return find(parent, parent[num])
}

func unify(parent []int, x, y int) {
	parent[find(parent, y)] = find(parent, x)
}

```

```rust
use std::cmp::Ordering;

struct UnionFind {
    parent: Vec<usize>,
    rank: Vec<i32>,
}

impl UnionFind {
    fn new(n: usize) -> Self {
        UnionFind {
            parent: (0..(n + 1)).collect(),
            rank: vec![1; n + 1],
        }
    }

    fn find(&mut self, n: usize) -> usize {
        let mut p = self.parent[n];

        while p != self.parent[p] {
            self.parent[p] = self.parent[self.parent[p]];
            p = self.parent[p];
        }

        p
    }

    fn union(&mut self, n1: usize, n2: usize) -> bool {
        let p1 = self.find(n1);
        let p2 = self.find(n2);

        if p1 == p2 {
            return false;
        }
        match self.rank[p1].cmp(&self.rank[p2]) {
            Ordering::Greater => {
                self.parent[p2] = p1;
                self.rank[p1] += self.rank[p2];
            }
            _ => {
                self.parent[p1] = p2;
                self.rank[p2] = self.rank[p1];
            }
        }
        true
    }
}

impl Solution {
    pub fn find_redundant_connection(edges: Vec<Vec<i32>>) -> Vec<i32> {
        let mut union_find = UnionFind::new(edges.len() + 1);

        for edge in edges {
            let (n1, n2) = (edge[0] as usize, edge[1] as usize);
            if !union_find.union(n1, n2) {
                return vec![n1 as i32, n2 as i32];
            }
        }
        unreachable!()
    }
}
```

```typescript
function findRedundantConnection(edges: number[][]): number[] {
    let n = edges.length,
        par = new Array(n + 1).fill(0).map((_, index) => index);
    let rank = new Array(n + 1).fill(1);

    function findParent(node: number): number {
        let p = par[node];
        while (p != par[p]) {
            par[p] = par[par[p]];
            p = par[p];
        }
        return p;
    }

    function union(n1: number, n2: number): boolean {
        let p1 = findParent(n1),
            p2 = findParent(n2);
        if (p1 == p2) {
            return false;
        }

        if (rank[p1] > rank[p2]) {
            par[p2] = p1;
            rank[p1] += rank[p2];
        } else {
            par[p1] = p2;
            rank[p2] += rank[p1];
        }
        return true;
    }

    for (let [n1, n2] of edges) {
        if (!union(n1, n2)) {
            return [n1, n2];
        }
    }
}
```

---

## Number of Connected Components — Leetcode 323

Given $n$ nodes and edges, return the number of connected components in the undirected graph.

### Approach — Union-Find

Start with $n$ components. Each successful union decrements by 1.

$$
T(n) = O(n + E \cdot \alpha(n)), \quad S(n) = O(n)
$$

### Code

```python
class Solution:
    def countComponents(self, n: int, edges: list[list[int]]) -> int:
        par = [i for i in range(n)]
        rank = [1]*n

        def find(n):
            p = par[n]
            while p != par[p]:
                par[p] = par[par[p]]
                p = par[p]
            return p

        def union(n1, n2):
            p1, p2 = find(n1), find(n2)
            if p1 == p2: return 0
            if rank[p1] > rank[p2]:
                par[p2] = p1; rank[p1] += rank[p2]
            else:
                par[p1] = p2; rank[p2] += rank[p1]
            return 1

        res = n
        for n1, n2 in edges:
            res -= union(n1, n2)
        return res
```

```go
func countComponents(n int, edges [][]int) int {
	if n == 1 {
		return 1
	}

	var components int

	visited := make([]bool, n)

	graph := make(map[int][]int)

	for _, edge := range edges {
		graph[edge[0]] = append(graph[edge[0]], edge[1])
		graph[edge[1]] = append(graph[edge[1]], edge[0])
	}

	var dfs func(i int)

	dfs = func(i int) {
		visited[i] = true

		for _, j := range graph[i] {
			if !visited[j] {
				dfs(j)
			}
		}
	}

	for i := 0; i < n; i++ {
		if !visited[i] {
			components++
			dfs(i)
		}
	}

	return components
}
```

```rust
struct DSU {
    parent: Vec<usize>,
    rank: Vec<usize>,
}

impl DSU {
    fn new(n: usize) -> Self {
        DSU {
            parent: (0..n).collect(),
            rank: vec![1; n],
        }
    }

    fn find(&mut self, i: usize) -> usize {
        if self.parent[i] == i {
            i
        } else {
            self.parent[i] = self.find(self.parent[i]);
            self.parent[i]
        }
    }

    fn union(&mut self, i: usize, j: usize) -> bool {
        let root_i = self.find(i);
        let root_j = self.find(j);
        if root_i == root_j {
            return false;
        }
        if self.rank[root_i] < self.rank[root_j] {
            self.parent[root_i] = root_j;
        } else if self.rank[root_i] > self.rank[root_j] {
            self.parent[root_j] = root_i;
        } else {
            self.parent[root_j] = root_i;
            self.rank[root_i] += 1;
        }
        true
    }
}

impl Solution {
    pub fn count_components(n: i32, edges: Vec<Vec<i32>>) -> i32 {
        let n = n as usize;
        let mut dsu = DSU::new(n);
        let mut res = n as i32;
        for e in edges {
            if dsu.union(e[0] as usize, e[1] as usize) {
                res -= 1;
            }
        }
        res
    }
}
```

```rust
struct DSU {
    parent: Vec<usize>,
    rank: Vec<usize>,
}

impl DSU {
    fn new(n: usize) -> Self {
        DSU {
            parent: (0..n).collect(),
            rank: vec![1; n],
        }
    }

    fn find(&mut self, i: usize) -> usize {
        if self.parent[i] == i {
            i
        } else {
            self.parent[i] = self.find(self.parent[i]);
            self.parent[i]
        }
    }

    fn union(&mut self, i: usize, j: usize) -> bool {
        let root_i = self.find(i);
        let root_j = self.find(j);
        if root_i == root_j {
            return false;
        }
        if self.rank[root_i] < self.rank[root_j] {
            self.parent[root_i] = root_j;
        } else if self.rank[root_i] > self.rank[root_j] {
            self.parent[root_j] = root_i;
        } else {
            self.parent[root_j] = root_i;
            self.rank[root_i] += 1;
        }
        true
    }
}

impl Solution {
    pub fn count_components(n: i32, edges: Vec<Vec<i32>>) -> i32 {
        let n = n as usize;
        let mut dsu = DSU::new(n);
        let mut res = n as i32;
        for e in edges {
            if dsu.union(e[0] as usize, e[1] as usize) {
                res -= 1;
            }
        }
        res
    }
}
```

```typescript
function countComponents(n: number, edges: number[][]): number {
    const parent = Array.from({ length: n }, (_, i) => i);
    const rank = new Array(n).fill(1);

    function find(i: number): number {
        if (parent[i] === i) return i;
        return parent[i] = find(parent[i]);
    }

    function union(i: number, j: number): boolean {
        const rootI = find(i);
        const rootJ = find(j);
        if (rootI === rootJ) return false;
        if (rank[rootI] < rank[rootJ]) {
            parent[rootI] = rootJ;
        } else if (rank[rootI] > rank[rootJ]) {
            parent[rootJ] = rootI;
        } else {
            parent[rootJ] = rootI;
            rank[rootI]++;
        }
        return true;
    }

    let res = n;
    for (const [u, v] of edges) {
        if (union(u, v)) res--;
    }
    return res;
}
```

```typescript
function countComponents(n: number, edges: number[][]): number {
    const parent = Array.from({ length: n }, (_, i) => i);
    const rank = new Array(n).fill(1);

    function find(i: number): number {
        if (parent[i] === i) return i;
        return parent[i] = find(parent[i]);
    }

    function union(i: number, j: number): boolean {
        const rootI = find(i);
        const rootJ = find(j);
        if (rootI === rootJ) return false;
        if (rank[rootI] < rank[rootJ]) {
            parent[rootI] = rootJ;
        } else if (rank[rootI] > rank[rootJ]) {
            parent[rootJ] = rootI;
        } else {
            parent[rootJ] = rootI;
            rank[rootI]++;
        }
        return true;
    }

    let res = n;
    for (const [u, v] of edges) {
        if (union(u, v)) res--;
    }
    return res;
}
```

---

## Graph Valid Tree — Leetcode 261

Given $n$ nodes and edges, determine if the edges form a valid tree (connected, no cycles).

### Approach — DFS with Previous Tracking

Build adjacency list. DFS from node 0 with `prev` to avoid false-positive cycle detection. Return true iff no cycle detected AND visited count equals $n$.

$$
T(n) = O(V + E), \quad S(n) = O(V + E)
$$

### Code

```python
class Solution:
    def validTree(self, n: int, edges: list[list[int]]) -> bool:
        if n == 0: return True
        adj = {i: [] for i in range(n)}
        for n1, n2 in edges:
            adj[n1].append(n2)
            adj[n2].append(n1)
        visit = set()

        def dfs(i, prev):
            if i in visit: return False
            visit.add(i)
            for j in adj[i]:
                if j == prev: continue
                if not dfs(j, i): return False
            return True

        return dfs(0, -1) and len(visit) == n
```

```go
func validTree(n int, edges [][]int) bool {
	if len(edges) != n-1 {
		return false
	}
	parent := make([]int, n)
	for i := range parent {
		parent[i] = i
	}

	var find func(int) int
	find = func(i int) int {
		if parent[i] == i {
			return i
		}
		parent[i] = find(parent[i])
		return parent[i]
	}

	union := func(i, j int) bool {
		rootI, rootJ := find(i), find(j)
		if rootI == rootJ {
			return false
		}
		parent[rootI] = rootJ
		return true
	}

	for _, e := range edges {
		if !union(e[0], e[1]) {
			return false
		}
	}
	return true
}
```

```go
func validTree(n int, edges [][]int) bool {
	if len(edges) != n-1 {
		return false
	}
	parent := make([]int, n)
	for i := range parent {
		parent[i] = i
	}

	var find func(int) int
	find = func(i int) int {
		if parent[i] == i {
			return i
		}
		parent[i] = find(parent[i])
		return parent[i]
	}

	union := func(i, j int) bool {
		rootI, rootJ := find(i), find(j)
		if rootI == rootJ {
			return false
		}
		parent[rootI] = rootJ
		return true
	}

	for _, e := range edges {
		if !union(e[0], e[1]) {
			return false
		}
	}
	return true
}
```

```rust
impl Solution {
    pub fn valid_tree(n: i32, edges: Vec<Vec<i32>>) -> bool {
        if edges.len() != (n - 1) as usize {
            return false;
        }
        let n = n as usize;
        let mut parent: Vec<usize> = (0..n).collect();

        fn find(i: usize, parent: &mut Vec<usize>) -> usize {
            if parent[i] == i {
                i
            } else {
                let p = parent[i];
                parent[i] = find(p, parent);
                parent[i]
            }
        }

        for e in edges {
            let root_a = find(e[0] as usize, &mut parent);
            let root_b = find(e[1] as usize, &mut parent);
            if root_a == root_b {
                return false;
            }
            parent[root_a] = root_b;
        }
        true
    }
}
```

```rust
impl Solution {
    pub fn valid_tree(n: i32, edges: Vec<Vec<i32>>) -> bool {
        if edges.len() != (n - 1) as usize {
            return false;
        }
        let n = n as usize;
        let mut parent: Vec<usize> = (0..n).collect();

        fn find(i: usize, parent: &mut Vec<usize>) -> usize {
            if parent[i] == i {
                i
            } else {
                let p = parent[i];
                parent[i] = find(p, parent);
                parent[i]
            }
        }

        for e in edges {
            let root_a = find(e[0] as usize, &mut parent);
            let root_b = find(e[1] as usize, &mut parent);
            if root_a == root_b {
                return false;
            }
            parent[root_a] = root_b;
        }
        true
    }
}
```

```typescript
interface Obj {
    [key: number]: Array<number>;
}

interface Visited {
    [key: number]: boolean;
}

function validTree(n: number, edges: number[][]): boolean {
    if (n === 0) return true;

    let adjacent: Obj = {};
    let visited: Visited = {};
    for (let i = 0; i < n; i++) {
        adjacent[i] = [];
    }

    for (const val of edges) {
        const [n1, n2] = val;
        adjacent[n1].push(n2);
        adjacent[n2].push(n1);
    }

    return dfs(0, -1, visited, adjacent) && Object.keys(visited).length === n;
}

function dfs(
    node: number,
    prevNode: number,
    visited: Visited,
    adjacent: Obj,
): boolean {
    if (visited[node]) return false;
    visited[node] = true;

    for (const ele of adjacent[node]) {
        if (ele === prevNode) continue;
        if (!dfs(ele, node, visited, adjacent)) return false;
    }

    return true;
}
```

---

## Word Ladder — Leetcode 127

Given `beginWord`, `endWord`, and a word list, return the number of words in the shortest transformation sequence from `beginWord` to `endWord`, changing one character at a time.

### Approach — BFS with Pattern Adjacency List

Build pattern-to-words map (replace each char with `*`). BFS from beginWord using pattern neighbors. O($N \cdot M^2$) graph build, O($N^2 \cdot M$) BFS.

$$
T(n) = O(N \cdot M^2 + N^2 \cdot M), \quad S(n) = O(N \cdot M)
$$

where $N$ = word count, $M$ = word length.

### Code

```python
class Solution:
    def ladderLength(self, beginWord: str, endWord: str, wordList: list[str]) -> int:
        if endWord not in wordList: return 0
        wordList.append(beginWord)
        neighbors = defaultdict(list)
        for word in wordList:
            for j in range(len(word)):
                pattern = word[:j] + "*" + word[j+1:]
                neighbors[pattern].append(word)
        visit = set([beginWord])
        q = deque([beginWord])
        res = 1
        while q:
            for _ in range(len(q)):
                word = q.popleft()
                if word == endWord: return res
                for j in range(len(word)):
                    pattern = word[:j] + "*" + word[j+1:]
                    for nei in neighbors[pattern]:
                        if nei not in visit:
                            visit.add(nei)
                            q.append(nei)
            res += 1
        return 0
```

```go
func ladderLength(beginWord string, endWord string, wordList []string) int {
    if !contains(wordList, endWord) {
        return 0
    }
    
    nei := make(map[string][]string)
    wordList = append(wordList, beginWord)
    for _, word := range wordList {
        for j := 0; j < len(word); j++ {
            pattern := word[:j] + "*" + word[j + 1:]
            nei[pattern] = append(nei[pattern], word)
        }
    }
    
    visit := map[string]bool{beginWord: true}
    q := []string{beginWord}
    res := 1
    for len(q) != 0 {
        for tmp := len(q); tmp > 0; tmp-- {
            word := q[0]
            q = q[1:]
            if word == endWord {
                return res
            }
            for j := 0; j < len(word); j++ {
                pattern := word[:j] + "*" + word[j + 1:]
                for _, neiWord := range nei[pattern] {
                    if !visit[neiWord] {
                        visit[neiWord] = true
                        q = append(q, neiWord)
                    }
                }
            }
        }
        res += 1
    }
    return 0
}

func contains(s []string, word string) bool {
    for _, element := range s {
        if element == word {
            return true
        }
    }
    return false
}
```

```rust
pub fn encode(word : String) -> u64 {
    word.into_bytes().into_iter().fold(0, |mut acc, c|{
        acc <<= 5;
        acc | (c - b'a' + 1) as u64
    })
}

use std::collections::HashSet;
use std::collections::VecDeque;

impl Solution {
    pub fn ladder_length(begin_word: String, end_word: String, word_list: Vec<String>) -> i32 {
        let word_len = begin_word.len();
        let begin_word = encode(begin_word);
        let end_word = encode(end_word);
        
        let mut word_list : HashSet<u64> = word_list.into_iter().map(|word| encode(word)).collect();
        let mut frontier : VecDeque<u64> = VecDeque::with_capacity(5000);
        let mut seen : HashSet<u64> = HashSet::new();
        let mut res = 1;
        
        frontier.push_back(begin_word);
        while !frontier.is_empty() {
            let len = frontier.len();
            for _ in 0..len {
                let curr = frontier.pop_front().unwrap();
                if curr == end_word {
                    return res;
                }
                
                for i in 0..word_len {
                    let filter = !(0b11111 << (i * 5));
                    for character in 1..=26 {
                        let neighbour = ((curr & filter) | (character << (i * 5)));
                        if word_list.contains(&neighbour) && !seen.contains(&neighbour) {
                            frontier.push_back(neighbour);
                            seen.insert(neighbour);
                        }
                    }
                }
                
            }
            res += 1;
        }
        0
    }
}
```

```typescript
function ladderLength(
    beginWord: string,
    endWord: string,
    wordList: string[],
): number {
    if (!wordList.includes(endWord)) {
        return 0;
    }
    let patternMap = {};
    wordList.push(beginWord);

    for (let word of wordList) {
        for (let x = 0; x < word.length; x++) {
            const pattern = word.slice(0, x) + '*' + word.slice(x + 1);
            patternMap[pattern] = patternMap[pattern] || [];
            patternMap[pattern].push(word);
        }
    }

    let wordCount = 1,
        queue = [beginWord],
        visited = [beginWord];
    while (queue.length) {
        const levelSize = queue.length;
        for (let x = 0; x < levelSize; x++) {
            const word = queue.shift();
            if (word === endWord) {
                return wordCount;
            }

            for (let x = 0; x < word.length; x++) {
                const pattern = word.slice(0, x) + '*' + word.slice(x + 1);
                for (let nei of patternMap[pattern]) {
                    if (nei in visited) {
                        continue;
                    }
                    visited[nei] = nei;
                    queue.push(nei);
                }
            }
        }
        wordCount++;
    }
    return 0;
}
```

---

# Advanced Graph

---

## Reconstruct Itinerary — Leetcode 332

Given a list of airline tickets `[from, to]`, reconstruct the itinerary in lexical order using every ticket exactly once. Start from `'JFK'`.

### Approach — DFS + Backtracking on Sorted Adjacency List

Sort tickets. Build adjacency list. DFS greedily pick first neighbor, pop edge. If stuck, backtrack and try next. Result builds in post-order.

$$
T(n) = O(E^2), \quad S(n) = O(E)
$$

### Code

```python
class Solution:
    def findItinerary(self, tickets: list[list[str]]) -> list[str]:
        adj = defaultdict(list)
        for src, dst in sorted(tickets):
            adj[src].append(dst)
        res = ["JFK"]

        def dfs(src):
            if len(res) == len(tickets) + 1:
                return True
            if src not in adj:
                return False
            temp = list(adj[src])
            for i, dst in enumerate(temp):
                adj[src].pop(i)
                res.append(dst)
                if dfs(dst): return True
                res.pop()
                adj[src].insert(i, dst)
            return False

        dfs("JFK")
        return res
```

```go
func findItinerary(tickets [][]string) []string {

	adjMap := make(map[string][]string)

	for i := 0; i < len(tickets); i++ {
		adjMap[tickets[i][0]] = append(adjMap[tickets[i][0]], tickets[i][1])
	}

	for i := 0; i < len(tickets); i++ {
		sort.Strings(adjMap[tickets[i][0]])
	}

	res := []string{"JFK"}

	var dfs func(source string) bool

	dfs = func(src string) bool {

		if len(res) == len(tickets)+1 {
			return true
		}

		if _, ok := adjMap[src]; !ok {
			return false
		}

		destinationList := adjMap[src]

		for i, destination := range destinationList {

			adjMap[src] = append(adjMap[src][:i], adjMap[src][i+1:]...)

			res = append(res, destination)
			if dfs(destination) == true {
				return true
			}
			adjMap[src] = append(adjMap[src][:i+1], adjMap[src][i:]...)
			adjMap[src][i] = destination

			res = res[:len(res)-1]
		}

		return false
	}

	dfs("JFK")
	return res
}
```

```rust
use std::cmp::Reverse;
use std::collections::{BinaryHeap, HashMap};

impl Solution {
    pub fn find_itinerary(tickets: Vec<Vec<String>>) -> Vec<String> {
        let mut graph: HashMap<&str, BinaryHeap<Reverse<&str>>> = HashMap::new();
        for ticket in tickets.iter() {
            graph
                .entry(&ticket[0])
                .or_insert_with(BinaryHeap::new)
                .push(Reverse(&ticket[1]));
        }
        let mut answer: Vec<String> = Vec::with_capacity(tickets.len() + 1);
        let mut stack: Vec<&str> = vec!["JFK"];
        while let Some(src) = stack.last() {
            if let Some(dsts) = graph.get_mut(src) {
                if !dsts.is_empty() {
                    if let Some(dst) = dsts.pop() {
                        stack.push(dst.0);
                    }
                    continue;
                }
            }
            if let Some(last) = stack.pop() {
                answer.push(last.to_string());
            }
        }
        answer.reverse();
        answer
    }
}
```

```typescript
function findItinerary(tickets: string[][]): string[] {
    const adj: Map<string, string[]> = new Map();

    tickets.sort((a, b) => a[1].localeCompare(b[1]));

    for (const [src, dst] of tickets) {
        if (!adj.has(src)) adj.set(src, []);
        adj.get(src)!.push(dst);
    }

    const res: string[] = [];

    function dfs(src: string) {
        const dests = adj.get(src);
        while (dests && dests.length > 0) {
            const next = dests.shift()!;
            dfs(next);
        }
        res.push(src);
    }

    dfs("JFK");
    return res.reverse();
}
```

```typescript
function findItinerary(tickets: string[][]): string[] {
    const adj: Map<string, string[]> = new Map();

    tickets.sort((a, b) => a[1].localeCompare(b[1]));

    for (const [src, dst] of tickets) {
        if (!adj.has(src)) adj.set(src, []);
        adj.get(src)!.push(dst);
    }

    const res: string[] = [];

    function dfs(src: string) {
        const dests = adj.get(src);
        while (dests && dests.length > 0) {
            const next = dests.shift()!;
            dfs(next);
        }
        res.push(src);
    }

    dfs("JFK");
    return res.reverse();
}
```

---

## Min Cost to Connect All Points — Leetcode 1584

Given an array of points, return the minimum cost to connect all points. Cost = Manhattan distance between points.

### Approach — Prim's Algorithm (MST)

Build adjacency list with Manhattan distances. Use min-heap BFS: pop cheapest edge to unvisited node, add to MST, push its neighbors.

$$
T(n) = O(n^2 \log n), \quad S(n) = O(n^2)
$$

### Code

```python
class Solution:
    def minCostConnectPoints(self, points: list[list[int]]) -> int:
        n = len(points)
        adj = {i: [] for i in range(n)}
        for i in range(n):
            x1, y1 = points[i]
            for j in range(i+1, n):
                x2, y2 = points[j]
                d = abs(x1-x2) + abs(y1-y2)
                adj[i].append([d, j])
                adj[j].append([d, i])
        res = 0
        visit = set()
        minH = [[0, 0]]
        while len(visit) < n:
            cost, i = heapq.heappop(minH)
            if i in visit: continue
            visit.add(i)
            res += cost
            for nc, nei in adj[i]:
                if nei not in visit:
                    heapq.heappush(minH, [nc, nei])
        return res
```

```go
func minCostConnectPoints(points [][]int) int {

	n := len(points)
	adj := make([][][]int, n)
	for i := 0; i < n; i++ {
		x1, y1 := points[i][0], points[i][1]
		for j := i + 1; j < n; j++ {
			x2, y2 := points[j][0], points[j][1]
			dist := abs(x1-x2) + abs(y1-y2)
			adj[i] = append(adj[i], []int{dist, j})
			adj[j] = append(adj[j], []int{dist, i})
		}
	}
	// prims
	res := 0
	visited := make(map[int]bool)

	h := &IntHeap{[2]int{0, 0}}

	for len(visited) < n {
		pntObj := heap.Pop(h).([2]int)
		cost, pnt := pntObj[0], pntObj[1]

		if visited[pnt] {
			continue
		}
		res += cost
		visited[pnt] = true

		for _, neighbour := range adj[pnt] {
			nCost, nPoint := neighbour[0], neighbour[1]

			if !visited[nPoint] {
				heap.Push(h, [2]int{nCost, nPoint})
			}
		}
	}
	return res
}

func abs(n int) int {
	if n > 0 {
		return n
	}
	return -n
}

type IntHeap [][2]int

func (h IntHeap) Len() int           { return len(h) }
func (h IntHeap) Less(i, j int) bool { return h[i][0] < h[j][0] }
func (h IntHeap) Swap(i, j int)      { h[i], h[j] = h[j], h[i] }

func (h *IntHeap) Push(x interface{}) {
	*h = append(*h, x.([2]int))
}

func (h *IntHeap) Pop() interface{} {
	old := *h
	n := len(old)
	x := old[n-1]
	*h = old[:n-1]
	return x
}
```

```rust
use std::collections::BinaryHeap;
use std::cmp::Reverse;

impl Solution {
    pub fn min_cost_connect_points(points: Vec<Vec<i32>>) -> i32 {
        let n = points.len();
        let mut visited = vec![false; n];
        let mut heap = BinaryHeap::new();
        heap.push(Reverse((0, 0)));

        let mut total_cost = 0;
        let mut count = 0;

        while let Some(Reverse((cost, i))) = heap.pop() {
            if visited[i] {
                continue;
            }
            visited[i] = true;
            total_cost += cost;
            count += 1;
            if count == n {
                break;
            }

            for j in 0..n {
                if !visited[j] {
                    let dist = (points[i][0] - points[j][0]).abs() + (points[i][1] - points[j][1]).abs();
                    heap.push(Reverse((dist, j)));
                }
            }
        }

        total_cost
    }
}
```

```rust
use std::collections::BinaryHeap;
use std::cmp::Reverse;

impl Solution {
    pub fn min_cost_connect_points(points: Vec<Vec<i32>>) -> i32 {
        let n = points.len();
        let mut visited = vec![false; n];
        let mut heap = BinaryHeap::new();
        heap.push(Reverse((0, 0)));

        let mut total_cost = 0;
        let mut count = 0;

        while let Some(Reverse((cost, i))) = heap.pop() {
            if visited[i] {
                continue;
            }
            visited[i] = true;
            total_cost += cost;
            count += 1;
            if count == n {
                break;
            }

            for j in 0..n {
                if !visited[j] {
                    let dist = (points[i][0] - points[j][0]).abs() + (points[i][1] - points[j][1]).abs();
                    heap.push(Reverse((dist, j)));
                }
            }
        }

        total_cost
    }
}
```

```typescript
function getDistance(a, b) {
    return Math.abs(a[0] - b[0]) + Math.abs(a[1] - b[1]);
}

function minCostConnectPoints(points: number[][]): number {
    const n = points.length;
    const visited = new Set<string>();
    const minHeap = new MinPriorityQueue({ priority: (a) => a[2] });

    visited.add(points[0].join(','));
    for (let point of points) {
        if (visited.has(point.join(','))) continue;

        minHeap.enqueue([points[0], point, getDistance(points[0], point)]);
    }

    let result = 0;
    while (visited.size < n) {
        const { element: minEdge } = minHeap.dequeue();
        if (visited.has(minEdge[1].join(','))) continue;

        visited.add(minEdge[1].join(','));
        result += minEdge[2];

        for (let point of points) {
            if (visited.has(point.join(','))) continue;
            minHeap.enqueue([
                minEdge[1],
                point,
                getDistance(minEdge[1], point),
            ]);
        }
    }

    return result;
}
```

---

## Network Delay Time — Leetcode 743

Given a directed weighted graph with $n$ nodes and `times[i] = (u, v, w)`, return the time it takes for a signal from node `k` to reach all nodes. Return `-1` if not possible.

### Approach — Dijkstra's Algorithm

Min-heap BFS from source. Pop node with shortest path, relax neighbors. Return max distance when all visited.

$$
T(n) = O(E \log V), \quad S(n) = O(V + E)
$$

### Code

```python
class Solution:
    def networkDelayTime(self, times: list[list[int]], n: int, k: int) -> int:
        edges = defaultdict(list)
        for u, v, w in times:
            edges[u].append((v, w))
        minH = [(0, k)]
        visit = set()
        t = 0
        while minH:
            w1, n1 = heapq.heappop(minH)
            if n1 in visit: continue
            visit.add(n1)
            t = max(t, w1)
            for n2, w2 in edges[n1]:
                if n2 not in visit:
                    heapq.heappush(minH, (w1+w2, n2))
        return t if len(visit)==n else -1
```

```go
type neighbour struct {
	destination int
	weight      int
}

type heapNode struct {
	distance  int
	nodeIndex int
}

func networkDelayTime(times [][]int, n int, k int) int {
	edgeMap := make(map[int][]neighbour)
	for _, log := range times {
		edgeMap[log[0]] = append(edgeMap[log[0]], neighbour{destination: log[1], weight: log[2]})
	}

	h := &minHeap{heapNode{distance: 0, nodeIndex: k}}
	heap.Init(h)
	visited := make(map[int]bool)
	t := 0

	for !h.isEmpty() {
		hNode := heap.Pop(h).(heapNode)

		if vis := visited[hNode.nodeIndex]; vis {
			continue
		}

		t = max(t, hNode.distance)

		visited[hNode.nodeIndex] = true

		neighbours := edgeMap[hNode.nodeIndex]
		for _, neigh := range neighbours {
			if vis := visited[neigh.destination]; !vis {
				heap.Push(h, heapNode{
					distance:  neigh.weight + hNode.distance,
					nodeIndex: neigh.destination})
			}
		}
	}

	if n == len(visited) {
		return t
	}
	return -1
}

func max(a, b int) int {
	if a < b {
		return b
	}
	return a
}

type minHeap []heapNode

func (h minHeap) Len() int           { return len(h) }
func (h *minHeap) isEmpty() bool     { return len(*h) == 0 }
func (h minHeap) Less(i, j int) bool { return h[i].distance < h[j].distance }
func (h minHeap) Swap(i, j int)      { h[i], h[j] = h[j], h[i] }

func (h *minHeap) Push(x interface{}) {
	*h = append(*h, x.(heapNode))
}

func (h *minHeap) Pop() interface{} {
	l := (*h)[len(*h)-1]
	*h = (*h)[:len(*h)-1]
	return l
}
```

```rust
use std::collections::BinaryHeap;
use std::cmp::Reverse;

impl Solution {
    pub fn network_delay_time(times: Vec<Vec<i32>>, n: i32, k: i32) -> i32 {
        let n = n as usize;
        let k = k as usize;
        let mut adj = vec![vec![]; n + 1];
        for t in times {
            adj[t[0] as usize].push((t[1] as usize, t[2]));
        }

        let mut dist = vec![i32::MAX; n + 1];
        let mut heap = BinaryHeap::new();

        dist[k] = 0;
        heap.push(Reverse((0, k)));

        while let Some(Reverse((d, u))) = heap.pop() {
            if d > dist[u] {
                continue;
            }
            for &(v, w) in &adj[u] {
                if dist[u] + w < dist[v] {
                    dist[v] = dist[u] + w;
                    heap.push(Reverse((dist[v], v)));
                }
            }
        }

        let mut max_dist = 0;
        for i in 1..=n {
            if dist[i] == i32::MAX {
                return -1;
            }
            max_dist = max_dist.max(dist[i]);
        }
        max_dist
    }
}
```

```rust
use std::collections::BinaryHeap;
use std::cmp::Reverse;

impl Solution {
    pub fn network_delay_time(times: Vec<Vec<i32>>, n: i32, k: i32) -> i32 {
        let n = n as usize;
        let k = k as usize;
        let mut adj = vec![vec![]; n + 1];
        for t in times {
            adj[t[0] as usize].push((t[1] as usize, t[2]));
        }

        let mut dist = vec![i32::MAX; n + 1];
        let mut heap = BinaryHeap::new();

        dist[k] = 0;
        heap.push(Reverse((0, k)));

        while let Some(Reverse((d, u))) = heap.pop() {
            if d > dist[u] {
                continue;
            }
            for &(v, w) in &adj[u] {
                if dist[u] + w < dist[v] {
                    dist[v] = dist[u] + w;
                    heap.push(Reverse((dist[v], v)));
                }
            }
        }

        let mut max_dist = 0;
        for i in 1..=n {
            if dist[i] == i32::MAX {
                return -1;
            }
            max_dist = max_dist.max(dist[i]);
        }
        max_dist
    }
}
```

```typescript
function networkDelayTime(times: number[][], n: number, k: number): number {
    const adjList = new Map<number, [number, number][]>(
        Array.from({ length: n + 1 }, (_, i) => [i, []]),
    );
    for (let [origin, destination, weight] of times) {
        adjList.get(origin).push([destination, weight]);
    }

    const table = new Array(n + 1);
    for (let i = 1; i < table.length; i++) {
        table[i] = -1;
    }
    table[k] = 0;
    const heap = new MinPriorityQueue({ priority: (a) => a[1] });
    for (let [destination, weight] of adjList.get(k) || []) {
        heap.enqueue([destination, weight]);
    }

    while (!heap.isEmpty()) {
        const { element: minEdge } = heap.dequeue();

        if (table[minEdge[0]] !== -1 && minEdge[1] >= table[minEdge[0]])
            continue;
        table[minEdge[0]] = minEdge[1];

        for (let edge of adjList.get(minEdge[0]) || []) {
            heap.enqueue([edge[0], minEdge[1] + edge[1]]);
        }
    }

    let max = 0;
    for (let i = 1; i < table.length; i++) {
        if (table[i] === -1) return -1;
        max = Math.max(max, table[i]);
    }

    return max;
}
```

---

## Swim in Rising Water — Leetcode 778

Given an $n \times n$ grid of elevations, find the least time to swim from top-left to bottom-right. At time $t$, you can swim between cells with elevation $\leq t$.

### Approach — Modified Dijkstra (Min-Heap on Max Height)

BFS with min-heap keyed on max elevation along path. Push `max(grid[r][c], prev_time)`. Return when reaching destination.

$$
T(n) = O(n^2 \log n), \quad S(n) = O(n^2)
$$

### Code

```python
class Solution:
    def swimInWater(self, grid: list[list[int]]) -> int:
        n = len(grid)
        minH = [(grid[0][0], 0, 0)]
        visit = set([(0, 0)])
        while minH:
            t, r, c = heapq.heappop(minH)
            if r==n-1 and c==n-1: return t
            for dr, dc in [(0,1),(0,-1),(1,0),(-1,0)]:
                nr, nc = r+dr, c+dc
                if 0<=nr<n and 0<=nc<n and (nr,nc) not in visit:
                    visit.add((nr, nc))
                    heapq.heappush(minH, (max(t, grid[nr][nc]), nr, nc))
```

```go
var dirs = []int{0, 1, 0, -1, 0}

func swimInWater(grid [][]int) int {
	gridSize := len(grid)
	minTime, maxTime := grid[0][0], gridSize*gridSize-1

	for minTime < maxTime {
		middleTime := minTime + (maxTime-minTime)/2
		visited := initVisitedArray(gridSize)
		if canReach(grid, visited, 0, 0, gridSize, middleTime) {
			maxTime = middleTime
		} else {
			minTime = middleTime + 1
		}
	}
	return minTime
}

func initVisitedArray(gridSize int) [][]bool {
	visited := make([][]bool, gridSize)
	for i := range visited {
		visited[i] = make([]bool, gridSize)
	}
	return visited
}

func canReach(grid [][]int, visited [][]bool, x, y, gridSize, level int) bool {
	visited[x][y] = true
	for i := 0; i < 4; i++ {
		newX, newY := x+dirs[i], y+dirs[i+1]
		if !isValidMove(newX, newY, gridSize) {
			continue
		}
		if visited[newX][newY] || grid[newX][newY] > level {
			continue
		}
		if newX == gridSize-1 && newY == gridSize-1 {
			return true
		}
		if canReach(grid, visited, newX, newY, gridSize, level) {
			return true
		}
	}
	return false
}

func isValidMove(x, y, gridSize int) bool {
	if y < 0 || x < 0 || y >= gridSize || x >= gridSize {
		return false
	}
	return true
}
```

```rust
// https://leetcode.com/problems/swim-in-rising-water/submissions/1011351676/
// Faster than 100% and less memory than 100%

use std::collections::BinaryHeap;
#[derive(Eq, PartialEq)]
struct State {
    t: i32,
    i: usize,
    j: usize,
}

impl Ord for State {
    fn cmp(&self, other: &Self) -> std::cmp::Ordering {
        other.t.cmp(&self.t)
    }
}

impl PartialOrd for State {
    fn partial_cmp(&self, other: &Self) -> Option<std::cmp::Ordering> {
        Some(self.cmp(other))
    }
}


impl Solution {
    pub fn swim_in_water(grid: Vec<Vec<i32>>) -> i32 {
        // Problem Description: You are given an n x n integer matrix grid where each value grid[i][j] represents the elevation at that point (i, j).
        // The rain starts to fall. At time t, the depth of the water everywhere is t. You can swim from a square to another 4-directionally adjacent square if and only if the elevation of both squares individually are at most t. You can swim infinite distances in zero time. Of course, you must stay within the boundaries of the grid during your swim.
        // Return the least time until you can reach the bottom right square (n - 1, n - 1) if you start at the top left square (0, 0).
        let n = grid.len();
        let mut visited = vec![vec![false; n]; n];
        let mut heap = BinaryHeap::new();
        heap.push(State {
            t: grid[0][0],
            i: 0,
            j: 0,
        });
        let mut min_t = 0;
        // want to find the min time that can reach the bottom right square
        while let Some(State { t, i, j }) = heap.pop() {
            min_t = min_t.max(t);
            if i == n - 1 && j == n - 1 {
                return min_t;
            }
            for (di, dj) in [(1, 0), (0, 1), (-1, 0), (0, -1)].iter() {
                let ni = i as i32 + di;
                let nj = j as i32 + dj;
                if ni >= 0
                    && ni < n as i32
                    && nj >= 0
                    && nj < n as i32
                    && !visited[ni as usize][nj as usize]
                {
                    heap.push(State {
                        t: grid[ni as usize][nj as usize],
                        i: ni as usize,
                        j: nj as usize,
                    });
                    visited[ni as usize][nj as usize] = true;
                }
            }
        }
        min_t
    }
}
```

```typescript
function swimInWater(grid: number[][]): number {
    const m = grid.length;
    const n = grid[0].length;

    const heap = new MinPriorityQueue({ priority: (a) => a[0] });
    const visited = Array.from({ length: m }, () =>
        Array.from({ length: n }, () => false),
    );
    heap.enqueue([grid[0][0], 0, 0]);

    while (!heap.isEmpty()) {
        const {
            element: [weight, r, c],
        } = heap.dequeue();

        if (r === m - 1 && c === n - 1) return weight;

        const edges = [
            [r - 1, c],
            [r, c + 1],
            [r + 1, c],
            [r, c - 1],
        ];
        for (let [nr, nc] of edges) {
            if (nr < 0 || nr >= m) continue;
            if (nc < 0 || nc >= n) continue;
            if (visited[nr][nc]) continue;

            visited[nr][nc] = true;
            heap.enqueue([Math.max(grid[nr][nc], weight), nr, nc]);
        }
    }

    return 0;
}
```

---

## Alien Dictionary — Leetcode 269

Given a sorted list of words in an alien language, return a string of characters in the alien language's order. Return `""` if invalid.

### Approach — Topological Sort (Post-Order DFS)

Build character graph from adjacent word comparisons (first differing char). Post-order DFS produces reverse topological order. Detect cycles via visit states (unvisited/in-path/processed).

$$
T(n) = O(C), \quad S(n) = O(C)
$$

where $C$ = total characters across all words.

### Code

```python
class Solution:
    def alienOrder(self, words: list[str]) -> str:
        adj = defaultdict(set)
        chars = set("".join(words))
        for w in words:
            for c in w: adj[c]  # ensure all chars exist
        for i in range(len(words)-1):
            w1, w2 = words[i], words[i+1]
            minLen = min(len(w1), len(w2))
            if len(w1)>len(w2) and w1[:minLen]==w2[:minLen]:
                return ""
            for j in range(minLen):
                if w1[j] != w2[j]:
                    adj[w1[j]].add(w2[j])
                    break
        visit = {}  # False=visited, True=in path
        res = []

        def dfs(c):
            if c in visit:
                return visit[c]
            visit[c] = True
            for nei in adj[c]:
                if dfs(nei): return True
            visit[c] = False
            res.append(c)
            return False

        for c in adj:
            if dfs(c): return ""
        return "".join(res[::-1])
```

```go
func alienOrder(words []string) string {
	adj := make(map[byte]map[byte]bool)
	for i := 0; i < len(words); i++ {
		for j := 0; j < len(words[i]); j++ {
			if _, ok := adj[words[i][j]]; !ok {
				adj[words[i][j]] = make(map[byte]bool)
			}
		}
	}

	for i := 0; i < len(words)-1; i++ {
		w1, w2 := words[i], words[i+1]
		minLen := len(w1)
		if len(w2) < minLen {
			minLen = len(w2)
		}
		if len(w1) > len(w2) && w1[:minLen] == w2[:minLen] {
			return ""
		}
		for j := 0; j < minLen; j++ {
			if w1[j] != w2[j] {
				adj[w1[j]][w2[j]] = true
				break
			}
		}
	}

	visited := make(map[byte]int)
	var res []byte

	var dfs func(c byte) bool
	dfs = func(c byte) bool {
		if visited[c] == 1 {
			return true
		}
		if visited[c] == 2 {
			return false
		}
		visited[c] = 1
		for nei := range adj[c] {
			if dfs(nei) {
				return true
			}
		}
		visited[c] = 2
		res = append(res, c)
		return false
	}

	for c := range adj {
		if dfs(c) {
			return ""
		}
	}

	for i, j := 0, len(res)-1; i < j; i, j = i+1, j-1 {
		res[i], res[j] = res[j], res[i]
	}
	return string(res)
}
```

```go
func alienOrder(words []string) string {
	adj := make(map[byte]map[byte]bool)
	for i := 0; i < len(words); i++ {
		for j := 0; j < len(words[i]); j++ {
			if _, ok := adj[words[i][j]]; !ok {
				adj[words[i][j]] = make(map[byte]bool)
			}
		}
	}

	for i := 0; i < len(words)-1; i++ {
		w1, w2 := words[i], words[i+1]
		minLen := len(w1)
		if len(w2) < minLen {
			minLen = len(w2)
		}
		if len(w1) > len(w2) && w1[:minLen] == w2[:minLen] {
			return ""
		}
		for j := 0; j < minLen; j++ {
			if w1[j] != w2[j] {
				adj[w1[j]][w2[j]] = true
				break
			}
		}
	}

	visited := make(map[byte]int)
	var res []byte

	var dfs func(c byte) bool
	dfs = func(c byte) bool {
		if visited[c] == 1 {
			return true
		}
		if visited[c] == 2 {
			return false
		}
		visited[c] = 1
		for nei := range adj[c] {
			if dfs(nei) {
				return true
			}
		}
		visited[c] = 2
		res = append(res, c)
		return false
	}

	for c := range adj {
		if dfs(c) {
			return ""
		}
	}

	for i, j := 0, len(res)-1; i < j; i, j = i+1, j-1 {
		res[i], res[j] = res[j], res[i]
	}
	return string(res)
}
```

```rust
use std::collections::{HashMap, HashSet};

impl Solution {
    pub fn alien_order(words: Vec<String>) -> String {
        let mut adj: HashMap<char, HashSet<char>> = HashMap::new();
        for word in &words {
            for c in word.chars() {
                adj.entry(c).or_default();
            }
        }

        for i in 0..words.len() - 1 {
            let w1: Vec<char> = words[i].chars().collect();
            let w2: Vec<char> = words[i + 1].chars().collect();
            let min_len = w1.len().min(w2.len());

            if w1.len() > w2.len() && w1[..min_len] == w2[..min_len] {
                return String::new();
            }

            for j in 0..min_len {
                if w1[j] != w2[j] {
                    adj.entry(w1[j]).or_default().insert(w2[j]);
                    break;
                }
            }
        }

        let mut visited: HashMap<char, u8> = HashMap::new();
        let mut res = Vec::new();

        fn dfs(
            c: char,
            adj: &HashMap<char, HashSet<char>>,
            visited: &mut HashMap<char, u8>,
            res: &mut Vec<char>,
        ) -> bool {
            if let Some(&state) = visited.get(&c) {
                return state == 1;
            }
            visited.insert(c, 1);
            if let Some(neighbors) = adj.get(&c) {
                for &nei in neighbors {
                    if dfs(nei, adj, visited, res) {
                        return true;
                    }
                }
            }
            visited.insert(c, 2);
            res.push(c);
            false
        }

        for &c in adj.keys() {
            if dfs(c, &adj, &mut visited, &mut res) {
                return String::new();
            }
        }

        res.into_iter().rev().collect()
    }
}
```

```rust
use std::collections::{HashMap, HashSet};

impl Solution {
    pub fn alien_order(words: Vec<String>) -> String {
        let mut adj: HashMap<char, HashSet<char>> = HashMap::new();
        for word in &words {
            for c in word.chars() {
                adj.entry(c).or_default();
            }
        }

        for i in 0..words.len() - 1 {
            let w1: Vec<char> = words[i].chars().collect();
            let w2: Vec<char> = words[i + 1].chars().collect();
            let min_len = w1.len().min(w2.len());

            if w1.len() > w2.len() && w1[..min_len] == w2[..min_len] {
                return String::new();
            }

            for j in 0..min_len {
                if w1[j] != w2[j] {
                    adj.entry(w1[j]).or_default().insert(w2[j]);
                    break;
                }
            }
        }

        let mut visited: HashMap<char, u8> = HashMap::new();
        let mut res = Vec::new();

        fn dfs(
            c: char,
            adj: &HashMap<char, HashSet<char>>,
            visited: &mut HashMap<char, u8>,
            res: &mut Vec<char>,
        ) -> bool {
            if let Some(&state) = visited.get(&c) {
                return state == 1;
            }
            visited.insert(c, 1);
            if let Some(neighbors) = adj.get(&c) {
                for &nei in neighbors {
                    if dfs(nei, adj, visited, res) {
                        return true;
                    }
                }
            }
            visited.insert(c, 2);
            res.push(c);
            false
        }

        for &c in adj.keys() {
            if dfs(c, &adj, &mut visited, &mut res) {
                return String::new();
            }
        }

        res.into_iter().rev().collect()
    }
}
```

```typescript
function alienOrder(words: string[]): string {
    const adj: Map<string, Set<string>> = new Map();
    for (const word of words) {
        for (const c of word) {
            if (!adj.has(c)) adj.set(c, new Set());
        }
    }

    for (let i = 0; i < words.length - 1; i++) {
        const w1 = words[i];
        const w2 = words[i + 1];
        const minLen = Math.min(w1.length, w2.length);

        if (w1.length > w2.length && w1.slice(0, minLen) === w2.slice(0, minLen)) {
            return "";
        }

        for (let j = 0; j < minLen; j++) {
            if (w1[j] !== w2[j]) {
                adj.get(w1[j])!.add(w2[j]);
                break;
            }
        }
    }

    const visited: Map<string, number> = new Map();
    const res: string[] = [];

    function dfs(c: string): boolean {
        if (visited.get(c) === 1) return true;
        if (visited.get(c) === 2) return false;

        visited.set(c, 1);
        for (const nei of adj.get(c)!) {
            if (dfs(nei)) return true;
        }
        visited.set(c, 2);
        res.push(c);
        return false;
    }

    for (const c of adj.keys()) {
        if (dfs(c)) return "";
    }

    return res.reverse().join("");
}
```

```typescript
function alienOrder(words: string[]): string {
    const adj: Map<string, Set<string>> = new Map();
    for (const word of words) {
        for (const c of word) {
            if (!adj.has(c)) adj.set(c, new Set());
        }
    }

    for (let i = 0; i < words.length - 1; i++) {
        const w1 = words[i];
        const w2 = words[i + 1];
        const minLen = Math.min(w1.length, w2.length);

        if (w1.length > w2.length && w1.slice(0, minLen) === w2.slice(0, minLen)) {
            return "";
        }

        for (let j = 0; j < minLen; j++) {
            if (w1[j] !== w2[j]) {
                adj.get(w1[j])!.add(w2[j]);
                break;
            }
        }
    }

    const visited: Map<string, number> = new Map();
    const res: string[] = [];

    function dfs(c: string): boolean {
        if (visited.get(c) === 1) return true;
        if (visited.get(c) === 2) return false;

        visited.set(c, 1);
        for (const nei of adj.get(c)!) {
            if (dfs(nei)) return true;
        }
        visited.set(c, 2);
        res.push(c);
        return false;
    }

    for (const c of adj.keys()) {
        if (dfs(c)) return "";
    }

    return res.reverse().join("");
}
```

---

## Cheapest Flights Within K Stops — Leetcode 787

Given $n$ cities and flights `[src, dst, price]`, find cheapest price from `src` to `dst` with at most $K$ stops. Return `-1` if unreachable.

### Approach — Bellman-Ford (K+1 iterations)

Initialize prices to `inf`, source to `0`. Iterate $K+1$ times: for each edge, relax destination using source price + edge cost. Use temp array to prevent using updated values within same iteration.

$$
T(n) = O(E \cdot K), \quad S(n) = O(n)
$$

### Code

```python
class Solution:
    def findCheapestPrice(self, n: int, flights: list[list[int]], src: int, dst: int, k: int) -> int:
        prices = [float("inf")]*n
        prices[src] = 0
        for i in range(k+1):
            tempPrices = prices.copy()
            for s, d, p in flights:
                if prices[s] == float("inf"): continue
                if prices[s]+p < tempPrices[d]:
                    tempPrices[d] = prices[s]+p
            prices = tempPrices
        return prices[dst] if prices[dst]!=float("inf") else -1
```

```go
func findCheapestPrice(n int, flights [][]int, src int, dst int, k int) int {
	cost := make([]int, n)

	for i := 0; i < n; i++ {
		cost[i] = math.MaxUint32
	}

	cost[src] = 0

	for i := 0; i <= k; i++ {
		temp := make([]int, n)
		copy(temp, cost)

		for j := 0; j < len(flights); j++ {
			from, to, price := flights[j][0], flights[j][1], flights[j][2]

			if cost[from] != math.MaxUint32 {
				temp[to] = min(temp[to], cost[from]+price)
			}
		}

		cost = temp
	}

	if cost[dst] == math.MaxUint32 {
		return -1
	}

	return cost[dst]
}

func min(x, y int) int {
	if x > y {
		return y
	}

	return x
}
```

```rust
impl Solution {
    pub fn find_cheapest_price(n: i32, flights: Vec<Vec<i32>>, src: i32, dst: i32, k: i32) -> i32 {
        let n = n as usize;
        let mut prices = vec![i32::MAX; n];
        prices[src as usize] = 0;

        for _ in 0..=k {
            let mut tmp_prices = prices.clone();
            for f in &flights {
                let (s, d, p) = (f[0] as usize, f[1] as usize, f[2]);
                if prices[s] != i32::MAX && prices[s] + p < tmp_prices[d] {
                    tmp_prices[d] = prices[s] + p;
                }
            }
            prices = tmp_prices;
        }

        if prices[dst as usize] == i32::MAX { -1 } else { prices[dst as usize] }
    }
}
```

```rust
impl Solution {
    pub fn find_cheapest_price(n: i32, flights: Vec<Vec<i32>>, src: i32, dst: i32, k: i32) -> i32 {
        let n = n as usize;
        let mut prices = vec![i32::MAX; n];
        prices[src as usize] = 0;

        for _ in 0..=k {
            let mut tmp_prices = prices.clone();
            for f in &flights {
                let (s, d, p) = (f[0] as usize, f[1] as usize, f[2]);
                if prices[s] != i32::MAX && prices[s] + p < tmp_prices[d] {
                    tmp_prices[d] = prices[s] + p;
                }
            }
            prices = tmp_prices;
        }

        if prices[dst as usize] == i32::MAX { -1 } else { prices[dst as usize] }
    }
}
```

```typescript
function findCheapestPrice(
    n: number,
    flights: number[][],
    src: number,
    dst: number,
    k: number,
): number {
    const adjacencyList = new Map();

    for (let [start, end, cost] of flights) {
        if (adjacencyList.has(start)) {
            adjacencyList.get(start).push([end, cost]);
        } else {
            adjacencyList.set(start, [[end, cost]]);
        }
    }

    const queue = [[0, src, k + 1]];
    const visited = new Map();

    while (queue.length) {
        queue.sort((a, b) => a[0] - b[0]);

        const [cost, city, stops] = queue.shift();
        visited.set(city, stops);

        if (city === dst) {
            return cost;
        }

        if (stops <= 0 || !adjacencyList.has(city)) {
            continue;
        }

        for (let [nextCity, nextCost] of adjacencyList.get(city)) {
            if (visited.has(nextCity) && visited.get(nextCity) >= stops - 1) {
                continue;
            }

            queue.push([cost + nextCost, nextCity, stops - 1]);
        }
    }

    return -1;
}
```

---

# Concept Notes

---

## Most Common Concepts for Coding Interviews — NeetCode

A prioritized list of data structures and algorithms for interview preparation, ordered by frequency and learning efficiency.

### Priority Order

1. **Arrays** — Two Pointers, Sliding Window, Prefix Sums, Binary Search, Sorting
2. **Decision Trees** — Recursion, Backtracking, Binary Trees, combinatorics
3. **Graphs** — DFS, BFS (on both adjacency lists and matrices)
4. **HashMaps** — Frequency counting, adjacency list construction, complement lookup
5. **Heaps** — Min/Max heap, heapify in $O(n)$, log-n insert/remove
6. **Dynamic Programming** — Coin Change, Longest Common Subsequence (learn after mastering the above)

### Key Insight

> Focus on understanding deeply rather than solving hundreds of problems. Know the core patterns so well that applying them feels as natural as writing a for loop.

---

## The 5-Step DP Formula — CsMadeEz

Dynamic programming is the principle of never doing the same work twice: solve each subproblem once, store the answer, and reuse it.

### The Two Ingredients

1. **Overlapping Subproblems** — The same smaller problems appear repeatedly in the recursion tree.
2. **Optimal Substructure** — The optimal solution is built from optimal solutions to subproblems.

### The 5-Step Framework

| Step | Action |
|------|--------|
| 1. Visualize | Draw the problem to find structure (DAG, grid, etc.) |
| 2. Subproblem | Define what $C(n)$ or $E(i, j)$ represents |
| 3. Recurrence | Find how subproblems connect (the recurrence relation) |
| 4. Generalize | Write the formula for any input |
| 5. Implement | Fill the table in the right dependency order |

### Example: Coin Change

Given coins $[1, 3, 4]$ and target $6$:

**Subproblem:** $C(n) = $ minimum coins to make amount $n$

**Recurrence:**

$$
C(n) = 1 + \min_{c \in \text{coins},\; c \leq n} C(n - c)
$$

**Base case:** $C(0) = 0$

**Table fill:**

| $n$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|-----|---|---|---|---|---|---|---|
| $C(n)$ | 0 | 1 | 2 | 1 | 1 | 2 | 2 |

Answer: $C(6) = 2$ (using two 3-coins).

### Example: Edit Distance

Given strings $A$ of length $i$ and $B$ of length $j$:

**Subproblem:** $E(i, j) = $ edit distance between $A[0..i-1]$ and $B[0..j-1]$

**Recurrence:**

$$
E(i, j) = \begin{cases}
E(i-1, j-1) & \text{if } A[i-1] = B[j-1] \\
1 + \min \begin{cases}
E(i-1, j-1) & \text{replace} \\
E(i-1, j) & \text{delete} \\
E(i, j-1) & \text{insert}
\end{cases} & \text{otherwise}
\end{cases}
$$

**Base cases:**

$$
E(0, j) = j, \quad E(i, 0) = i
$$

### 5 DP Subproblem Patterns

1. **Prefix DP** — 1D array, left-to-right (Coin Change, Climbing Stairs, House Robber)
2. **Sorted Prefix DP** — Sort input first, then DP (Weighted Job Scheduling, LIS variants)
3. **Two Sequences DP** — 2D table, prefixes of two inputs (Edit Distance, LCS)
4. **Interval DP** — Subproblem is a range $[i, j]$ (Matrix Chain, Burst Balloons, Palindromes)
5. **Grid DP** — 2D input, each state is a cell (Unique Paths, Minimum Path Sum)

---

## 1-D P17 — Dynamic Programming

17 problems on 1-D DP patterns: Fibonacci/climbing stairs, house robber, palindromes, decode ways, coin change, word break, LIS, grid paths, LCS, stock with cooldown, target sum, subset partition.

---

## 99. Climbing Stairs — Leetcode 70

Climb $n$ steps. Each step: take 1 or 2 steps. Count distinct ways.

**Fibonacci pattern.** $dp[i] = dp[i+1] + dp[i+2]$.

$$
T(n) = O(n), \quad S(n) = O(1)
$$

### Code

```python
def climbStairs(n: int) -> int:
    one, two = 1, 1
    for _ in range(n - 1):
        one, two = one + two, one
    return one
```

```go
func climbStairs(n int) int {
	one, two := 1, 1

	for i := 0; i < n-1; i++ {
		sum := one + two
		one, two = two, sum
	}

	return two
}
```

```rust
impl Solution {
    pub fn climb_stairs(n: i32) -> i32 {
        std::iter::successors(Some((0, 1)), |dp| Some((dp.1, dp.0 + dp.1)))
            .take((n + 1) as usize)
            .last()
            .unwrap()
            .1
    }
}
```

```typescript
function climbStairs(n: number): number {
    let one = 1;
    let two = 1;

    for (let i = 0; i < n - 1; i++) {
        let temp = one;
        one = one + two;
        two = temp;
    }
    return one;
}
```

---

## 100. Min Cost Climbing Stairs — Leetcode 746

Cost array $cost[i]$ to step on stair $i$. Can climb 1 or 2 steps from $i$. Find min cost to reach top (index $n$, beyond last element). Can start at index 0 or 1.

**Right-to-left DP.** $cost[i] += \min(cost[i+1], cost[i+2])$.

$$
T(n) = O(n), \quad S(n) = O(1)
$$

### Code

```python
def minCostClimbingStairs(cost: list[int]) -> int:
    cost.append(0)
    for i in range(len(cost) - 3, -1, -1):
        cost[i] += min(cost[i + 1], cost[i + 2])
    return min(cost[0], cost[1])
```

```go
func minCostClimbingStairs(cost []int) int {
	n := len(cost)
	dp := make([]int, n+1)

	if n == 2 {
		return min(cost[0], cost[1])
	}

	for i := 2; i <= n; i++ {
		a := dp[i-1] + cost[i-1]
		b := dp[i-2] + cost[i-2]

		dp[i] = min(a, b)
	}

	return dp[n]
}

func min(x, y int) int {
	if x > y {
		return y
	}

	return x
}
```

```rust
//  time compexity : O(n)
// space compexity : O(1)

impl Solution {
    pub fn min_cost_climbing_stairs(mut cost: Vec<i32>) -> i32 {
        for i in 2..cost.len(){
            cost[i] += cost[i- 1].min(cost[i-2]);
        }
        
        let len = cost.len();
        
        cost[len - 1].min(cost[len - 2])
    }
}
```

```typescript
function minCostClimbingStairs(cost: number[]): number {
    cost.push(0);

    for (let i = cost.length - 3; i > -1; i--) {
        cost[i] += Math.min(cost[i + 1], cost[i + 2]);
    }

    return Math.min(cost[0], cost[1]);
}
```

---

## 101. House Robber — Leetcode 198

Rob houses in a row. Cannot rob adjacent houses. Maximize total money.

**Two-variable DP.** At each house: $rob1$ = max including prev-1 house, $rob2$ = max including prev house. New = max(rob1 + current, rob2).

$$
T(n) = O(n), \quad S(n) = O(1)
$$

### Code

```python
def rob(nums: list[int]) -> int:
    rob1, rob2 = 0, 0
    for n in nums:
        rob1, rob2 = rob2, max(rob1 + n, rob2)
    return rob2
```

```go
func rob(nums []int) int {
    dp := make([] int, len(nums)+2)
    
    for i := 2; i < len(dp); i++ {
        if dp[i-1] > dp[i-2] + nums[i-2] {
            dp[i] = dp[i-1]
        } else {
            dp[i] = dp[i-2] + nums[i-2]
        }
    }
    
    return dp[len(dp)-1]
}
```

```rust
impl Solution {
    pub fn rob(nums: Vec<i32>) -> i32 {
        nums.into_iter()
            .fold((0, 0), |loot, money| (loot.1, loot.1.max(loot.0 + money)))
            .1
    }
}



 - 
  


```

```typescript
function rob(nums: number[]): number {
    let rob1 = 0;
    let rob2 = 0;

    for (const n of nums) {
        let temp = Math.max(n + rob1, rob2);
        rob1 = rob2;
        rob2 = temp;
    }

    return rob2;
}
```

---

## 102. House Robber II — Leetcode 213

Circular arrangement. Houses are in a ring. Cannot rob adjacent.

**Reduce to House Robber.** Since first and last are adjacent, run House Robber on $nums[0:n-1]$ and $nums[1:n]$, take max.

$$
T(n) = O(n), \quad S(n) = O(1)
$$

### Code

```python
def rob(nums: list[int]) -> int:
    if len(nums) <= 2:
        return max(nums)
    def houseRobber(nums):
        rob1, rob2 = 0, 0
        for n in nums:
            rob1, rob2 = rob2, max(rob1 + n, rob2)
        return rob2
    return max(houseRobber(nums[:-1]), houseRobber(nums[1:]))
```

```go
func rob(nums []int) int {
    n := len(nums)
    
    if n == 1 {
        return nums[0]
    }
    
    if n == 2 {
        return max(nums[0], nums[1])
    }
    
    return max(robUtil(nums, 0, n-1), robUtil(nums, 1, n))
}

func robUtil(nums []int, st, end int) int {
    dp := make([]int, len(nums))
    dp[st] = nums[st]
    dp[st+1] = max(nums[st], nums[st+1])
    
    for i := st+2; i < end; i++ {
        dp[i] = max(nums[i]+dp[i-2], dp[i-1])
    }
    
    return dp[end-1]
}

func max(a, b int) int {
    if a > b {
        return a
    }
    
    return b
}
```

```rust
impl Solution {
    pub fn rob(nums: Vec<i32>) -> i32 {
        let l = nums.len();
        return match l {
            0 => 0,
            1 => nums[0],
            _ => rob_house(&nums[1..]).max(rob_house(&nums[0..l - 1])),
        };
        fn rob_house(nums: &[i32]) -> i32 {
            nums.iter()
                .fold((0, 0), |loot, money| (loot.1, loot.1.max(loot.0 + money)))
                .1
        }
    }
}
```

```typescript
function helper(nums: number[]): number {
    let rob1 = 0;
    let rob2 = 0;

    for (const n of nums) {
        let temp = Math.max(n + rob1, rob2);
        rob1 = rob2;
        rob2 = temp;
    }

    return rob2;
}

function rob(nums: number[]): number {
    return Math.max(
        nums[0],
        helper(nums.slice(0, nums.length - 1)),
        helper(nums.slice(1)),
    );
}
```

---

## 103. Longest Palindromic Substring — Leetcode 5

Find longest substring that is a palindrome.

**Expand around center.** For each index, expand outward for odd and even length palindromes.

$$
T(n) = O(n^2), \quad S(n) = O(1)
$$

### Code

```python
def longestPalindrome(s: str) -> str:
    res, resLen = "", 0
    for i in range(len(s)):
        for l, r in [(i, i), (i, i + 1)]:
            while l >= 0 and r < len(s) and s[l] == s[r]:
                if r - l + 1 > resLen:
                    res, resLen = s[l:r+1], r - l + 1
                l -= 1
                r += 1
    return res
```

```go
func longestPalindrome(s string) string {
	res, resLen := "", 0

	for i := 0; i < len(s); i++ {
		l, r := i, i
		for l >= 0 && r < len(s) && s[l] == s[r] {
			if (r - l + 1) > resLen {
				res = s[l : r+1]
				resLen = r - l + 1
			}
			l--
			r++
		}
		l, r = i, i+1
		for l >= 0 && r < len(s) && s[l] == s[r] {
			if (r - l + 1) > resLen {
				res = s[l : r+1]
				resLen = r - l + 1
			}
			l--
			r++
		}
	}
	return res
}
```

```rust
impl Solution {
    pub fn longest_palindrome(s: String) -> String {
        let s = s.chars().collect::<Vec<char>>();
        let (mut left, mut right, length): (i32, i32, i32) = (0, 0, s.len() as i32);

        if length == 1 {
            return s[0].to_string();
        }

        for i in 0..length {
            // odd length
            let (mut l, mut r) = (i, i);

            while l >= 0 && r < length && s[l as usize] == s[r as usize] {
                if r - l > right - left {
                    left = l;
                    right = r;
                }
                l -= 1;
                r += 1;
            }

            // even length
            let (mut l, mut r) = (i, i + 1);

            while l >= 0 && r < length && s[l as usize] == s[r as usize] {
                if r - l > right - left {
                    left = l;
                    right = r;
                }
                l -= 1;
                r += 1;
            }
        }

        s[left as usize..=right as usize].iter().collect::<String>()
    }
}
```

```typescript
function longestPalindrome(s: string): string {
    let res = '';
    let resLen = 0;

    for (let i = 0; i < s.length; i++) {
        let l = i;
        let r = i;

        while (l >= 0 && r < s.length && s[l] === s[r]) {
            if (r - l + 1 > resLen) {
                res = s.slice(l, r + 1);
                resLen = r - l + 1;
            }

            l -= 1;
            r += 1;
        }

        l = i;
        r = i + 1;

        while (l >= 0 && r < s.length && s[l] === s[r]) {
            if (r - l + 1 > resLen) {
                res = s.slice(l, r + 1);
                resLen = r - l + 1;
            }

            l -= 1;
            r += 1;
        }
    }

    return res;
}
```

---

## 104. Palindromic Substrings — Leetcode 647

Count all substrings that are palindromes.

**Expand around center.** Same as Longest Palindromic Substring but count instead of tracking max.

$$
T(n) = O(n^2), \quad S(n) = O(1)
$$

### Code

```python
def countSubstrings(s: str) -> int:
    res = 0
    for i in range(len(s)):
        for l, r in [(i, i), (i, i + 1)]:
            while l >= 0 and r < len(s) and s[l] == s[r]:
                res += 1
                l -= 1
                r += 1
    return res
```

```go
func countSubstrings(s string) int {
	n := len(s)
	pal := func(l, r int) int {
		count := 0
		for l >= 0 && r < n && s[l] == s[r] {
			count++
			l--
			r++
		}
		return count
	}

	count := 0
	for i := range s {
		count += pal(i, i)
		count += pal(i, i+1)
	}
	return count
}
```

```rust
impl Solution {
    pub fn count_substrings(s: String) -> i32 {
        let s = s.chars().collect::<Vec<char>>();
        let (mut count, length): (i32, i32) = (0, s.len() as i32);

        for i in 0..length {
            // odd length

            let (mut l, mut r) = (i, i);
            while l >= 0 && r < length && s[l as usize] == s[r as usize] {
                count += 1;
                l -= 1;
                r += 1;
            }

            // even length

            let (mut l, mut r) = (i, i + 1);

            while l >= 0 && r < length && s[l as usize] == s[r as usize] {
                count += 1;
                l -= 1;
                r += 1;
            }
        }

        count
    }
}
```

```typescript
function countSubstrings(s: string): number {
    let res = 0;

    for (let i = 0; i < s.length; i++) {
        let l = i;
        let r = i;

        while (l >= 0 && r < s.length && s[l] === s[r]) {
            res += 1;
            l -= 1;
            r += 1;
        }

        l = i;
        r = i + 1;

        while (l >= 0 && r < s.length && s[l] === s[r]) {
            res += 1;
            l -= 1;
            r += 1;
        }
    }

    return res;
}
```

---

## 105. Decode Ways — Leetcode 91

String of digits maps to letters (1-26). Count distinct decodings. Leading zeros invalid.

**Two-variable DP.** $dp[i] = dp[i+1]$ (single digit valid) + $dp[i+2]$ (two-digit 10-26 valid).

$$
T(n) = O(n), \quad S(n) = O(1)
$$

### Code

```python
def numDecodings(s: str) -> int:
    dp = {len(s): 1}
    for i in range(len(s) - 1, -1, -1):
        if s[i] == "0":
            dp[i] = 0
        else:
            dp[i] = dp[i + 1]
            if i + 1 < len(s) and (s[i] == "1" or s[i] == "2" and s[i+1] in "0123456"):
                dp[i] += dp[i + 2]
    return dp[0]
```

```go
func numDecodingsMemoization(s string) int {
    dp := make([]int, len(s) + 1)
    dp[len(s)] = 1
    
    var dfs func(i int) int
    dfs = func(i int) int {
        if dp[i] != 0 {
            return dp[i]
        } else if s[i] == '0' {
            return 0
        }
        
        res := dfs(i + 1)
        if i + 1 < len(s) && (
            s[i] == '1' || s[i] == '2' && (s[i + 1] >= '0' && s[i + 1] <= '6')) {
            res += dfs(i + 2)
        }
        dp[i] = res
        return res
    }
    
    return dfs(0)
}

func numDecodingsTabulation(s string) int {
    dp := make([]int, len(s) + 1)
    dp[len(s)] = 1
    for i := len(s) - 1; i >= 0; i-- {
        if s[i] == '0' {
            dp[i] = 0
        } else {
            dp[i] = dp[i + 1]
        }
        
        if i + 1 < len(s) && (
            s[i] == '1' || s[i] == '2' && (s[i + 1] >= '0' && s[i + 1] <= '6')) {
            dp[i] += dp[i + 2]
        }
    }
    return dp[0]
}
```

```rust
impl Solution {
    pub fn num_decodings_top_down(s: &str, index: usize, memo: &mut Vec<Option<i32>>) -> i32 {
        if index == s.len() {
            return 1;
        }

        if s.chars().nth(index).unwrap() == '0' {
            return 0;
        }

        if let Some(result) = memo[index] {
            return result;
        }

        let mut ways = Solution::num_decodings_top_down(s, index + 1, memo);

        if index + 1 < s.len() && (s.chars().nth(index).unwrap() == '1' || 
                                   (s.chars().nth(index).unwrap() == '2' && 
                                    s.chars().nth(index + 1).unwrap() <= '6')) {
            ways += Solution::num_decodings_top_down(s, index + 2, memo);
        }

        memo[index] = Some(ways);
        ways
    }

    pub fn num_decodings(s: String) -> i32 {
        let mut memo = vec![None; s.len()];
        Solution::num_decodings_top_down(&s, 0, &mut memo)
    }
}
```

```typescript
function numDecodings(s: string): number {
    let dp = {
        [s.length]: 1,
    };

    for (let i = s.length - 1; i > -1; i--) {
        if (s[i] == '0') {
            dp[i] = 0;
        } else {
            dp[i] = dp[i + 1];
        }
        if (
            i + 1 < s.length &&
            (s[i] == '1' || (s[i] == '2' && '0123456'.includes(s[i + 1])))
        ) {
            dp[i] += dp[i + 2];
        }
    }
    return dp[0];
}
```

---

## 106. Coin Change — Leetcode 322

Given coin denominations and target amount, find fewest coins to make amount. Unlimited coins of each type.

**Bottom-up DP.** $dp[a] = \min(dp[a], 1 + dp[a - coin])$ for each coin.

$$
T(n) = O(n \times m), \quad S(n) = O(n)
$$

where $n$ = amount, $m$ = number of coins.

### Code

```python
def coinChange(coins: list[int], amount: int) -> int:
    dp = [amount + 1] * (amount + 1)
    dp[0] = 0
    for a in range(1, amount + 1):
        for coin in coins:
            if coin <= a:
                dp[a] = min(dp[a], 1 + dp[a - coin])
    return dp[amount] if dp[amount] != amount + 1 else -1
```

```go
func coinChange(coins []int, amount int) int {
	changes := make([]int, amount+1)
	for i := range changes {
		changes[i] = amount + 1
	}
	changes[0] = 0

	for i := 1; i < amount+1; i++ {
		for _, c := range coins {
			if c <= i {
				changes[i] = min(changes[i], 1+changes[i-c])
			}
		}
	}
	if changes[amount] != amount+1 {
		return changes[amount]
	}
	return -1
}

func min(x, y int) int {
	if x < y {
		return x
	}
	return y
}
```

```rust
impl Solution {
    pub fn coin_change(coins: Vec<i32>, amount: i32) -> i32 {
        let mut change = vec![amount + 1; (amount + 1) as usize];
        change[0] = 0;
        for a in 1..=amount {
            for c in &coins {
                if a - c >= 0 {
                    change[a as usize] = change[a as usize].min(1 + change[(a - c) as usize]);
                }
            }
        }
        if change[amount as usize] == amount + 1 {
            return -1;
        }
        change[amount as usize]
    }
}
```

```typescript
function coinChange(coins: number[], amount: number): number {
    const dp = Array(amount + 1).fill(amount + 1);

    dp[0] = 0;

    for (let a = 1; a < amount + 1; a++) {
        for (const c of coins) {
            if (a - c >= 0) {
                dp[a] = Math.min(dp[a], 1 + dp[a - c]);
            }
        }
    }

    return dp[amount] != amount + 1 ? dp[amount] : -1;
}
```

---

## 107. Maximum Product Subarray — Leetcode 152

Find contiguous subarray with largest product.

**Track min and max.** Negative numbers can flip sign. Maintain current max and min at each position.

$$
T(n) = O(n), \quad S(n) = O(1)
$$

### Code

```python
def maxProduct(nums: list[int]) -> int:
    res = max(nums)
    curMin, curMax = 1, 1
    for n in nums:
        temp = curMax
        curMax = max(n * curMax, n * curMin, n)
        curMin = min(n * temp, n * curMin, n)
        res = max(res, curMax)
    return res
```

```go
func maxProduct(nums []int) int {
    res, curMin, curMax := nums[0], 1, 1
    
    for i := 0; i < len(nums); i++ {
        temp := curMax * nums[i]
        curMax = max(max(nums[i] * curMax, nums[i] * curMin), nums[i])
        curMin = min(min(temp, nums[i] * curMin), nums[i])
        res = max(res, curMax)
    }
    return res
}

// Golang does not have a built-in max for integers
func max(a int, b int) int {
    if (a > b) {
        return a
    }
    return b
}

// Golang does not have a built-in min for integers
func min(a int, b int) int {
    if (a < b) {
        return a
    }
    return b
}
```

```rust
impl Solution {
    pub fn max_product(nums: Vec<i32>) -> i32 {
        let (mut res, mut big, mut small) = (*nums.iter().max().unwrap(), 1, 1);
        for n in nums {
            let tmp = big;
            big = vec![n, big * n, small * n].into_iter().max().unwrap();
            small = vec![n, tmp * n, small * n].into_iter().min().unwrap();
            res = res.max(big);
        }
        res
    }
}
```

```typescript
function maxProduct(nums: number[]): number {
    let res = Math.max(...nums);
    let curMax = 1;
    let curMin = 1;

    for (const n of nums) {
        if (n === 0) {
            curMin = 1;
            curMax = 1;
            continue;
        }

        let temp = curMax * n;
        curMax = Math.max(n * curMax, n * curMin, n);
        curMin = Math.min(temp, n * curMin, n);
        res = Math.max(res, curMax);
    }

    return res;
}
```

---

## 108. Word Break — Leetcode 139

Given string $s$ and dictionary, can $s$ be segmented into dictionary words?

**Bottom-up DP.** $dp[i]$ = True if substring $s[i:]$ can be segmented. Check each word against prefix.

$$
T(n) = O(n^2 \times m), \quad S(n) = O(n)
$$

where $m$ = number of words in dictionary.

### Code

```python
def wordBreak(s: str, wordDict: list[str]) -> bool:
    dp = [False] * (len(s) + 1)
    dp[len(s)] = True
    for i in range(len(s) - 1, -1, -1):
        for w in wordDict:
            if i + len(w) <= len(s) and s[i:i+len(w)] == w:
                dp[i] = dp[i + len(w)]
            if dp[i]:
                break
    return dp[0]
```

```go
func wordBreak(s string, wordDict []string) bool {
    dp := make([]bool, len(s) + 1)
    dp[len(s)] = true
    
    for i := len(s) - 1; i >= 0; i-- {
        for _, w := range wordDict {
            if (i + len(w)) <= len(s) && s[i : i + len(w)] == w {
                dp[i] = dp[i + len(w)]
            }
            if dp[i] {
                break
            }
        }
    }
    return dp[0]
}
```

```rust
use std::collections::HashSet;

impl Solution {
    pub fn word_break(s: String, word_dict: Vec<String>) -> bool {
        let set: HashSet<&str> = word_dict.iter().map(|w| w.as_str()).collect();
        let mut dp = vec![false; s.len() + 1];
        dp[s.len()] = true;

        for i in (0..s.len()).rev() {
            for &w in &set {
                if i + w.len() <= s.len() && &s[i..i + w.len()] == w {
                    if dp[i + w.len()] {
                        dp[i] = true;
                        break;
                    }
                }
            }
        }

        dp[0]
    }
}
```

```rust
use std::collections::HashSet;

impl Solution {
    pub fn word_break(s: String, word_dict: Vec<String>) -> bool {
        let set: HashSet<&str> = word_dict.iter().map(|w| w.as_str()).collect();
        let mut dp = vec![false; s.len() + 1];
        dp[s.len()] = true;

        for i in (0..s.len()).rev() {
            for &w in &set {
                if i + w.len() <= s.len() && &s[i..i + w.len()] == w {
                    if dp[i + w.len()] {
                        dp[i] = true;
                        break;
                    }
                }
            }
        }

        dp[0]
    }
}
```

```typescript
function wordBreak(s: string, wordDict: string[]): boolean {
    const dp = Array(s.length + 1).fill(false);

    dp[s.length] = true;

    for (let i = s.length - 1; i > -1; i--) {
        for (const w of wordDict) {
            if (i + w.length <= s.length && s.slice(i, i + w.length) == w) {
                dp[i] = dp[i + w.length];
            }
            if (dp[i]) {
                break;
            }
        }
    }

    return dp[0];
}
```

---

## 109. Longest Increasing Subsequence — Leetcode 300

Find length of longest strictly increasing subsequence.

**Bottom-up DP.** $dp[i]$ = length of LIS starting at index $i$. For each $i$, check all $j > i$ where $nums[j] > nums[i]$.

$$
T(n) = O(n^2), \quad S(n) = O(n)
$$

### Code

```python
def lengthOfLIS(nums: list[int]) -> int:
    dp = [1] * len(nums)
    for i in range(len(nums) - 1, -1, -1):
        for j in range(i + 1, len(nums)):
            if nums[j] > nums[i]:
                dp[i] = max(dp[i], 1 + dp[j])
    return max(dp)
```

```go
func lengthOfLIS(nums []int) int {
	cache := make([]int, len(nums))
	LIS := 0
	for i := range nums {
		curMax := 0
		for j := 0; j < i+1; j++ {
			if nums[j] < nums[i] {
				if curMax < cache[j] {
					curMax = cache[j]
				}
			}
		}
		cache[i] = curMax + 1
		if cache[i] > LIS {
			LIS = cache[i]
		}
	}
	return LIS
}
```

```rust
impl Solution {
    pub fn length_of_lis(nums: Vec<i32>) -> i32 {
        let mut tails = vec![];

    for &num in &nums {
        match tails.binary_search(&num) {
            Ok(_) => {},
            Err(i) => {
                if i == tails.len() {
                    tails.push(num);
                } else {
                    tails[i] = num;
                }
            }
        }
    }
    tails.len() as i32
    }
}
```

```typescript
function lengthOfLIS(nums: number[]): number {
    const lis = Array(nums.length).fill(1);

    for (let i = nums.length - 1; i > -1; i--) {
        for (let j = i + 1; j < nums.length; j++) {
            if (nums[i] < nums[j]) {
                lis[i] = Math.max(lis[i], 1 + lis[j]);
            }
        }
    }

    return Math.max(...lis);
}
```

---

## 110. Unique Paths — Leetcode 62

$m \times n$ grid. Start top-left, end bottom-right. Can only move right or down. Count unique paths.

**Grid DP.** Each cell = sum of cell below and cell to the right. Bottom row all 1s, right column all 1s.

$$
T(n) = O(m \times n), \quad S(n) = O(n)
$$

### Code

```python
def uniquePaths(m: int, n: int) -> int:
    row = [1] * n
    for _ in range(m - 1):
        newRow = [1] * n
        for j in range(n - 2, -1, -1):
            newRow[j] = newRow[j + 1] + row[j]
        row = newRow
    return row[0]
```

```go
func uniquePaths(m int, n int) int {
	dp := make([]int, n)
	dp[0] = 1

	for i := 0; i < m; i++ {
		for j := 1; j < n; j++ {
			dp[j] += dp[j-1]
		}
	}

	return dp[n-1]
}
```

```rust
impl Solution {
    pub fn unique_paths(m: i32, n: i32) -> i32 {
        let mut bottom = vec![1; n as usize];

        for _ in 0..m - 1 {
            let mut top = vec![1; n as usize];
            for c in (0..n - 1).rev().map(|c| c as usize) {
                top[c] = bottom[c] + top[c + 1];
            }

            bottom = top;
        }

        bottom[0]
    }
}
```

```typescript
function uniquePaths(m: number, n: number): number {
    let row = new Array(n).fill(1);

    for (let i = 0; i < m - 1; i++) {
        let newRow = new Array(n).fill(1);

        for (let j = n - 2; j > -1; j--) {
            newRow[j] = newRow[j + 1] + row[j];
        }

        row = newRow;
    }

    return row[0];
}
```

---

## 111. Longest Common Subsequence — Leetcode 1143

Two strings. Find length of longest subsequence common to both.

**2D DP.** $dp[i][j]$ = LCS of $text1[0:i]$ and $text2[0:j]$. If chars match: $1 + dp[i+1][j+1]$. Else: $\max(dp[i+1][j], dp[i][j+1])$.

$$
T(n) = O(n \times m), \quad S(n) = O(n \times m)
$$

### Code

```python
def longestCommonSubsequence(text1: str, text2: str) -> int:
    dp = [[0] * (len(text2) + 1) for _ in range(len(text1) + 1)]
    for i in range(len(text1) - 1, -1, -1):
        for j in range(len(text2) - 1, -1, -1):
            if text1[i] == text2[j]:
                dp[i][j] = 1 + dp[i + 1][j + 1]
            else:
                dp[i][j] = max(dp[i + 1][j], dp[i][j + 1])
    return dp[0][0]
```

```go
func longestCommonSubsequence(text1 string, text2 string) int {
	dp := make([][]int, len(text1) + 1)

	for i := 0; i < len(dp); i++ {
		dp[i] = make([]int, len(text2) + 1)
	}

	for i := len(text1) - 1; i >= 0; i-- {
		for j := len(text2) - 1; j >= 0; j-- {
			if text1[i] == text2[j] {
				dp[i][j] = 1 + dp[i + 1][j + 1]
			} else {
				dp[i][j] = max(dp[i][j + 1], dp[i + 1][j])
			}
		}
	}
	return dp[0][0]
}

func max(a, b int) int {
	if a > b {
		return a
	}

	return b
}
```

```rust
pub fn longest_common_subsequence(text1: String, text2: String) -> i32 {
    let (text1, text2) = (text1.as_bytes(), text2.as_bytes());
    let (l1, l2) = (text1.len(), text2.len());

    let mut matrix = vec![vec![0; l2 + 1]; l1 + 1];

    for i in (0..l1).rev() {
        for j in (0..l2).rev() {
            matrix[i][j] = if text1[i] == text2[j] {
                1 + matrix[i + 1][j + 1]
            } else {
                matrix[i][j + 1].max(matrix[i + 1][j])
            };
        }
    }

    matrix[0][0]
}
```

```typescript
function longestCommonSubsequence(text1: string, text2: string): number {
    let temp: number[][] = [];
    let max: number = 0;
    for (let i = 0; i <= text1.length; i++) {
        temp.push(new Array(text2.length + 1).fill(0));
    }

    for (let i = 1; i < temp.length; i++) {
        for (let j = 1; j < temp[0].length; j++) {
            if (text1[i - 1] === text2[j - 1]) {
                temp[i][j] = temp[i - 1][j - 1] + 1;
            } else {
                temp[i][j] = Math.max(temp[i - 1][j], temp[i][j - 1]);
            }
            max = Math.max(max, temp[i][j]);
        }
    }

    return max;
}
```

---

## 112. Best Time to Buy and Sell Stock with Cooldown — Leetcode 309

Buy/sell stocks. After selling, must cooldown 1 day before buying again. Maximize profit.

**State-based DP.** Two states: buying or selling. Cache on (index, buying). Buy transitions to selling+1, sell transitions to buying+2.

$$
T(n) = O(n), \quad S(n) = O(n)
$$

### Code

```python
def maxProfit(prices: list[int]) -> int:
    dp = {}
    def dfs(i, buying):
        if i >= len(prices):
            return 0
        if (i, buying) in dp:
            return dp[(i, buying)]
        if buying:
            dp[(i, buying)] = max(dfs(i + 1, not buying) - prices[i], dfs(i + 1, buying))
        else:
            dp[(i, buying)] = max(dfs(i + 2, not buying) + prices[i], dfs(i + 1, buying))
        return dp[(i, buying)]
    return dfs(0, True)
```

```go
func maxProfit(prices []int) int {
    sold, hold, rest := 0, math.MinInt32, 0
    
    for i := 0; i < len(prices); i++ {
        prevSold := sold
        sold = hold + prices[i]
        hold = max(hold, rest - prices[i])
        rest = max(rest, prevSold)
    }
    return max(sold, rest)
}

// Golang does not have a built-in max for integers
func max(a int, b int) int {
    if (a > b) {
        return a
    }
    return b
}
```

```rust
impl Solution {
    pub fn max_profit(prices: Vec<i32>) -> i32 {
        let mut p1 = 0;
        let mut p2 = 0;

        for x in 1..=prices.len()-1 {
            let temp = p1;
            p1 = std::cmp::max(p1+prices[x]-prices[x-1], p2);
            p2 = std::cmp::max(temp, p2);
        }

        return std::cmp::max(p1, p2)
    }
}
```

```typescript
function maxProfit(prices: number[]): number {
    let [sold, hold, rest] = [0, Number.MIN_SAFE_INTEGER, 0];

    for (let i = 0; i < prices.length; i++) {
        let prevSold = sold;
        sold = hold + prices[i];
        hold = Math.max(hold, rest - prices[i]);
        rest = Math.max(rest, prevSold);
    }
    return Math.max(sold, rest);
}
```

---

## 113. Target Sum — Leetcode 494

For each number, choose + or -. Count ways to reach target.

**Memoized DFS.** Cache on (index, total). At each index: add or subtract current number.

$$
T(n) = O(n \times t), \quad S(n) = O(n \times t)
$$

where $t$ = sum of array.

### Code

```python
def findTargetSumWays(nums: list[int], target: int) -> int:
    dp = {}
    def backtrack(i, total):
        if i == len(nums):
            return 1 if total == target else 0
        if (i, total) in dp:
            return dp[(i, total)]
        dp[(i, total)] = backtrack(i + 1, total + nums[i]) + backtrack(i + 1, total - nums[i])
        return dp[(i, total)]
    return backtrack(0, 0)
```

```go
func findTargetSumWays(nums []int, target int) int {
    return findSum(nums, 0, target,  make(map[string]int))
}

func findSum(nums []int, idx int, target int, memo map[string]int) int {
    key := fmt.Sprint(idx)+"*"+fmt.Sprint(target)
    
    if val, ok := memo[key]; ok {
        return val
    }
    
    if idx == len(nums) {
        if target == 0 {
            return 1
        }
        
        return 0
    }
    
    res := findSum(nums, idx+1, target+nums[idx], memo) + findSum(nums, idx+1, target-nums[idx], memo)
    
    memo[key] = res
    
    return res
}
```

```rust
use std::collections::HashMap;

impl Solution {
    pub fn find_target_sum_ways(nums: Vec<i32>, target: i32) -> i32 {
        let mut dp = HashMap::new();
        dp.insert(0, 1);

        for &n in &nums {
            let mut next_dp = HashMap::new();
            for (&total, &count) in &dp {
                *next_dp.entry(total + n).or_insert(0) += count;
                *next_dp.entry(total - n).or_insert(0) += count;
            }
            dp = next_dp;
        }

        *dp.get(&target).unwrap_or(&0)
    }
}
```

```rust
use std::collections::HashMap;

impl Solution {
    pub fn find_target_sum_ways(nums: Vec<i32>, target: i32) -> i32 {
        let mut dp = HashMap::new();
        dp.insert(0, 1);

        for &n in &nums {
            let mut next_dp = HashMap::new();
            for (&total, &count) in &dp {
                *next_dp.entry(total + n).or_insert(0) += count;
                *next_dp.entry(total - n).or_insert(0) += count;
            }
            dp = next_dp;
        }

        *dp.get(&target).unwrap_or(&0)
    }
}
```

```typescript
function findTargetSumWays(nums: number[], target: number): number {
    // key: index, sum till index element, value: number of ways to get to that sum
    const cache = new Map();

    const backTrack = (i, sum) => {
        /*  if we're at the last element + 1 we compare the sum to our target
            if it's true, we've found a way to our sum!
        */
        if (i === nums.length) {
            if (sum === target) {
                return 1;
            }
            return 0;
        }

        // if already index, sum pair exist in our HashMap, we return the memoized result
        if (cache.has(`${i},${sum}`)) {
            return cache.get(`${i},${sum}`);
        }

        // DP: we memoize number of ways of each pair index, sum
        cache.set(
            `${i},${sum}`,
            backTrack(i + 1, sum + nums[i]) + backTrack(i + 1, sum - nums[i]),
        );

        return cache.get(`${i},${sum}`);
    };

    return backTrack(0, 0);
}

/**
 * DP - Bottom Up
 * Time O(N * M) | Space O(M)
 * https://leetcode.com/problems/target-sum/
 * @param {number[]} nums
 * @param {number} target
 * @return {number}
 */
function findTargetSumWays(nums: number[], target: number): number {
    const total = nums.reduce((a, b) => a + b);
    const m = total * 2 + 1;
    let dp = new Array(m).fill(0);
    dp[total] = 1; // base case

    for (let i = 0; i < nums.length; i++) {
        const current = new Array(m);
        const num = nums[i];

        for (let j = 0; j < current.length; j++) {
            const left = dp[j - num] ?? 0;
            const right = dp[j + num] ?? 0;

            current[j] = left + right;
        }
        dp = current;
    }

    return dp[total + target] ?? 0;
}
```

---

## 114. Partition Equal Subset Sum — Leetcode 416

Partition array into two subsets with equal sum.

**Reduce to subset sum.** If total sum is odd, return False. Else check if any subset sums to $total / 2$. Use a set of achievable sums, iterating backward.

$$
T(n) = O(n \times \text{target}), \quad S(n) = O(\text{target})
$$

### Code

```python
def canPartition(nums: list[int]) -> bool:
    if sum(nums) % 2:
        return False
    target = sum(nums) // 2
    dp = {0}
    for n in nums:
        nextDp = set()
        for t in dp:
            nextDp.add(t)
            nextDp.add(t + n)
            if t + n == target:
                return True
        dp = nextDp
    return target in dp
```

```go
func canPartitionTabulation(nums []int) bool {
    sum := sum(nums)
    if sum % 2 != 0 {
        return false
    }
    
    dp := make(map[int]bool)
    dp[0] = true
    target := sum / 2
    
    for i := len(nums) - 1; i >= 0; i-- {
        nextDP := make(map[int]bool)
        for t, _ := range dp {
            if (t + nums[i]) == target {
                return true
            }
            nextDP[t + nums[i]] = true
            nextDP[t] = true
        }
        dp = nextDP
    }
    return false
}

func sum(nums []int) int {
    res := 0
    for _, num := range nums {
        res += num
    }
    return res
}



const NUM = 0
const FREQ = 1
type byNum [][]int
func (s byNum) Len() int {return len(s)}
func (s byNum) Swap(i, j int) {s[i], s[j] = s[j], s[i]}
func (s byNum) Less(i, j int) bool {return s[i][NUM] > s[j][NUM]}

func canPartitionMemoization(nums[] int) bool {
    count := make(map[int]int)
    sum := 0
    for _, n := range nums {
        count[n] += 1
        sum += n
    }
    
    if sum % 2 != 0 {
        return false
    }
    
    numsF := make([][]int, len(count))
    idx := 0
    for num, freq := range count {
        numsF[idx] = []int{num, freq}
        idx++
    }
    sort.Sort(byNum(numsF))
    visited := make([]bool, sum/2 + 1)
    visited[0] = true
    return solveCanPartition(visited, numsF, sum/2)
}

func solveCanPartition(visited []bool, nums [][]int, target int) bool {
    if visited[target] {
        return target == 0
    }
    visited[target] = true
    
    for index := predecessor(nums, target); index < len(nums); index++ {
        nums[index][FREQ]--
        if nums[index][FREQ] >= 0 && solveCanPartition(visited, nums, target - nums[index][NUM]) {
            return true
        }
        nums[index][FREQ]++
    }
    
    return false
}

func predecessor(nums [][]int, target int) int {
    l := 0
    h := len(nums) - 1
    for h - l > 1 {
        m := (h + l)/2
        if nums[m][NUM] > target {
            l = m + 1
        } else {
            h = m
        }
    }
    
    if nums[l][0] <= target {
        return l
    } else if nums[h][0] <= target {
        return h
    } else {
        return math.MaxInt32
    }
}
```

```rust
use std::collections::HashSet;

impl Solution {
    pub fn can_partition(nums: Vec<i32>) -> bool {
        let sum: i32 = nums.iter().sum();
        if sum % 2 != 0 {
            return false;
        }
        let target = sum / 2;
        let mut dp = HashSet::new();
        dp.insert(0);

        for &n in &nums {
            let mut next_dp = dp.clone();
            for &t in &dp {
                if t + n == target {
                    return true;
                }
                next_dp.insert(t + n);
            }
            dp = next_dp;
        }

        dp.contains(&target)
    }
}
```

```rust
use std::collections::HashSet;

impl Solution {
    pub fn can_partition(nums: Vec<i32>) -> bool {
        let sum: i32 = nums.iter().sum();
        if sum % 2 != 0 {
            return false;
        }
        let target = sum / 2;
        let mut dp = HashSet::new();
        dp.insert(0);

        for &n in &nums {
            let mut next_dp = dp.clone();
            for &t in &dp {
                if t + n == target {
                    return true;
                }
                next_dp.insert(t + n);
            }
            dp = next_dp;
        }

        dp.contains(&target)
    }
}
```

```typescript
function canPartition(nums: number[]): boolean {
    const sum = nums.reduce((acc, curr) => acc + curr, 0);
    if (sum % 2 !== 0) return false;
    const target = sum / 2;

    let dp: Set<number> = new Set([0]);

    for (const n of nums) {
        const nextDp: Set<number> = new Set(dp);
        for (const t of dp) {
            if (t + n === target) return true;
            nextDp.add(t + n);
        }
        dp = nextDp;
    }

    return dp.has(target);
}
```

```typescript
function canPartition(nums: number[]): boolean {
    const sum = nums.reduce((acc, curr) => acc + curr, 0);
    if (sum % 2 !== 0) return false;
    const target = sum / 2;

    let dp: Set<number> = new Set([0]);

    for (const n of nums) {
        const nextDp: Set<number> = new Set(dp);
        for (const t of dp) {
            if (t + n === target) return true;
            nextDp.add(t + n);
        }
        dp = nextDp;
    }

    return dp.has(target);
}
```

---

## 115. Coin Change 2 — Leetcode 518

Given coin denominations and amount, count number of combinations that sum to amount. Unlimited coins. Order does not matter.

**Unbounded Knapsack.** 1D DP iterating amount then coins. $dp[a] += dp[a - coin]$.

$$
T(n) = O(n \times m), \quad S(n) = O(n)
$$

### Code

```python
def change(amount: int, coins: list[int]) -> int:
    dp = [0] * (amount + 1)
    dp[0] = 1
    for coin in coins:
        for a in range(coin, amount + 1):
            dp[a] += dp[a - coin]
    return dp[amount]
```

```go
func change(amount int, coins []int) int {

	row := make([]int, amount+1)
	row[0] = 1

	for i := len(coins) - 1; i >= 0; i-- {

		nextRow := make([]int, amount+1)
		nextRow[0] = 1

		for a := 1; a < amount+1; a++ {
			nextRow[a] = row[a]
			if a-coins[i] >= 0 {
				nextRow[a] += nextRow[a-coins[i]]
			}
		}

		row = nextRow
	}

	return row[amount]
}
```

```rust
impl Solution {
    // Time O(m*n) - Space O(n)
    pub fn change(amount: i32, coins: Vec<i32>) -> i32 {
        let n = amount as usize;
        let mut dp = vec![0; n + 1];
        dp[0] = 1;
        let mut c: usize;
        for coin in coins {
            c = coin as usize;
            for i in c..=n {
                dp[i] += dp[i - c];
            }
        }
        *dp.last().unwrap()
    }
}
```

```typescript
function change(amount: number, coins: number[]): number {
    let table = Array(amount + 1).fill(0);
    table[0] = 1;
    for (let coin of coins) {
        for (let i = 0; i < table.length; i++) {
            if (coin <= i) {
                table[i] += table[i - coin];
            }
        }
    }
    return table[amount];
}
```

---

## 116. Interleaving Strings — Leetcode 97

Given strings s1, s2, s3, check if s3 is formed by interleaving s1 and s2 (preserving character order from each).

**Memoized DFS.** Cache on (i, j) — positions in s1 and s2. At each step, try matching s3's current char from either s1 or s2.

$$
T(n) = O(mn), \quad S(n) = O(mn)
$$

### Code

```python
def isInterleave(s1: str, s2: str, s3: str) -> bool:
    if len(s1) + len(s2) != len(s3):
        return False
    dp = {}
    def dfs(i, j):
        if i == len(s1) and j == len(s2):
            return True
        if (i, j) in dp:
            return dp[(i, j)]
        res = False
        if i < len(s1) and s1[i] == s3[i + j]:
            res = dfs(i + 1, j)
        if j < len(s2) and s2[j] == s3[i + j]:
            res = res or dfs(i, j + 1)
        dp[(i, j)] = res
        return res
    return dfs(0, 0)
```

```go
var cache map[[2]int]bool
var st1 string
var st2 string
var st3 string

func isInterleave(s1 string, s2 string, s3 string) bool {
	if len(s1)+len(s2) != len(s3) {
		return false
	}
	cache = make(map[[2]int]bool)
	st1 = s1
	st2 = s2
	st3 = s3
	return dfs(0, 0)
}

func dfs(i, j int) bool {
	if i >= len(st1) && j >= len(st2) {
		return true
	}

	val, ok := cache[[2]int{i, j}]
	
	if ok {
		return val
	}
	
	if i < len(st1) && st1[i] == st3[i+j] && dfs(i+1, j) {
		return true
	}
	if j < len(st2) && st2[j] == st3[i+j] && dfs(i, j+1) {
		return true
	}
	
	cache[[2]int{i, j}] = false
	return false
}
```

```rust
impl Solution {
    pub fn is_interleave(s1: String, s2: String, s3: String) -> bool {
        if s1.len() + s2.len() != s3.len() {
            return false;
        }

        let m = s1.len();
        let n = s2.len();
        let s1_b = s1.as_bytes();
        let s2_b = s2.as_bytes();
        let s3_b = s3.as_bytes();

        let mut dp = vec![vec![false; n + 1]; m + 1];
        dp[m][n] = true;

        for i in (0..=m).rev() {
            for j in (0..=n).rev() {
                if i < m && s1_b[i] == s3_b[i + j] && dp[i + 1][j] {
                    dp[i][j] = true;
                }
                if j < n && s2_b[j] == s3_b[i + j] && dp[i][j + 1] {
                    dp[i][j] = true;
                }
            }
        }

        dp[0][0]
    }
}
```

```rust
impl Solution {
    pub fn is_interleave(s1: String, s2: String, s3: String) -> bool {
        if s1.len() + s2.len() != s3.len() {
            return false;
        }

        let m = s1.len();
        let n = s2.len();
        let s1_b = s1.as_bytes();
        let s2_b = s2.as_bytes();
        let s3_b = s3.as_bytes();

        let mut dp = vec![vec![false; n + 1]; m + 1];
        dp[m][n] = true;

        for i in (0..=m).rev() {
            for j in (0..=n).rev() {
                if i < m && s1_b[i] == s3_b[i + j] && dp[i + 1][j] {
                    dp[i][j] = true;
                }
                if j < n && s2_b[j] == s3_b[i + j] && dp[i][j + 1] {
                    dp[i][j] = true;
                }
            }
        }

        dp[0][0]
    }
}
```

```typescript
function isInterleave(s1: string, s2: string, s3: string): boolean {
    const l1 = s1.length;
    const l2 = s2.length;
    const l3 = s3.length;

    if (l1 + l2 !== l3) {
        return false;
    }

    if (!s1 || !s2 || !s3) {
        return (!s1 && !s2 && !s3) || (s1 ? s1 === s3 : s2 === s3);
    }

    const seen = new Array(l2 + 1);
    seen[l2] = true;

    for (let i = l2 - 1; i >= 0; i--) {
        seen[i] = seen[i + 1] && s2[i] === s3[l1 + i];
    }

    for (let i = l1 - 1; i >= 0; i--) {
        for (let j = l2; j >= 0; j--) {
            seen[j] =
                (seen[j] && s1[i] === s3[i + j]) ||
                (j !== l2 && seen[j + 1] && s2[j] === s3[i + j]);
        }
    }
    return seen[0];
}
```

---

## 117. Longest Increasing Path in a Matrix — Leetcode 329

Given an m x n matrix, find the length of the longest strictly increasing path. You can move up, down, left, or right.

**DFS + memoization.** Cache on (r, c). For each cell, recursively explore neighbors with greater values. Return 1 + max of valid neighbors.

$$
T(n) = O(mn), \quad S(n) = O(mn)
$$

### Code

```python
def longestIncreasingPath(matrix: list[list[int]]) -> int:
    if not matrix:
        return 0
    m, n = len(matrix), len(matrix[0])
    dp = {}
    def dfs(r, c):
        if (r, c) in dp:
            return dp[(r, c)]
        dp[(r, c)] = 1
        for dr, dc in [(0, 1), (0, -1), (1, 0), (-1, 0)]:
            nr, nc = r + dr, c + dc
            if 0 <= nr < m and 0 <= nc < n and matrix[nr][nc] > matrix[r][c]:
                dp[(r, c)] = max(dp[(r, c)], 1 + dfs(nr, nc))
        return dp[(r, c)]
    return max(dfs(r, c) for r in range(m) for c in range(n))
```

```go
func longestIncreasingPath(matrix [][]int) int {
	if len(matrix) == 0 || len(matrix[0]) == 0 {
		return 0
	}
	rows, cols := len(matrix), len(matrix[0])
	dp := make([][]int, rows)
	for i := range dp {
		dp[i] = make([]int, cols)
	}

	dirs := [][]int{{0, 1}, {0, -1}, {1, 0}, {-1, 0}}

	var dfs func(r, c, prevVal int) int
	dfs = func(r, c, prevVal int) int {
		if r < 0 || r >= rows || c < 0 || c >= cols || matrix[r][c] <= prevVal {
			return 0
		}
		if dp[r][c] != 0 {
			return dp[r][c]
		}

		res := 1
		for _, d := range dirs {
			res = max(res, 1+dfs(r+d[0], c+d[1], matrix[r][c]))
		}
		dp[r][c] = res
		return res
	}

	maxPath := 0
	for r := 0; r < rows; r++ {
		for c := 0; c < cols; c++ {
			maxPath = max(maxPath, dfs(r, c, -1))
		}
	}
	return maxPath
}

func max(a, b int) int {
	if a > b {
		return a
	}
	return b
}
```

```go
func longestIncreasingPath(matrix [][]int) int {
	if len(matrix) == 0 || len(matrix[0]) == 0 {
		return 0
	}
	rows, cols := len(matrix), len(matrix[0])
	dp := make([][]int, rows)
	for i := range dp {
		dp[i] = make([]int, cols)
	}

	dirs := [][]int{{0, 1}, {0, -1}, {1, 0}, {-1, 0}}

	var dfs func(r, c, prevVal int) int
	dfs = func(r, c, prevVal int) int {
		if r < 0 || r >= rows || c < 0 || c >= cols || matrix[r][c] <= prevVal {
			return 0
		}
		if dp[r][c] != 0 {
			return dp[r][c]
		}

		res := 1
		for _, d := range dirs {
			res = max(res, 1+dfs(r+d[0], c+d[1], matrix[r][c]))
		}
		dp[r][c] = res
		return res
	}

	maxPath := 0
	for r := 0; r < rows; r++ {
		for c := 0; c < cols; c++ {
			maxPath = max(maxPath, dfs(r, c, -1))
		}
	}
	return maxPath
}

func max(a, b int) int {
	if a > b {
		return a
	}
	return b
}
```

```rust
impl Solution {
    pub fn longest_increasing_path(matrix: Vec<Vec<i32>>) -> i32 {
        use std::cmp::max;
        use std::collections::HashMap;

        let mut dp: HashMap::<(usize, usize), i32> = HashMap::new();

        fn dfs(
            r: usize,
            c: usize,
            prevVal: i32,
            matrix: &[Vec<i32>],
            dp: &mut HashMap<(usize, usize), i32>,
        ) -> i32 {
            if r < 0
                || r >= matrix.len()
                || c < 0
                || c >= matrix[0].len()
                || matrix[r][c] <= prevVal
            {
                return 0;
            }
            if let Some(&result) = dp.get(&(r, c)) {
                return result;
            }

            let mut res = 1;
            res = max(res, 1 + dfs(r + 1, c, matrix[r][c], matrix, dp));
            res = max(res, 1 + dfs(r - 1, c, matrix[r][c], matrix, dp));
            res = max(res, 1 + dfs(r, c + 1, matrix[r][c], matrix, dp));
            res = max(res, 1 + dfs(r, c - 1, matrix[r][c], matrix, dp));
            dp.insert((r, c), res);
            res
        }

        for r in 0..matrix.len() {
            for c in 0..matrix[0].len() {
                dfs(r, c, -1, &matrix, &mut dp);
            }
        }
        *dp.values().max().unwrap_or(&1)
    }
}
```

```typescript
function longestIncreasingPath(matrix: number[][]): number {
    if (matrix.length === 0 || matrix[0].length === 0) return 0;
    const rows = matrix.length;
    const cols = matrix[0].length;
    const dp: number[][] = Array.from({ length: rows }, () => new Array(cols).fill(0));

    const directions = [[0, 1], [0, -1], [1, 0], [-1, 0]];

    function dfs(r: number, c: number, prevVal: number): number {
        if (r < 0 || r >= rows || c < 0 || c >= cols || matrix[r][c] <= prevVal) {
            return 0;
        }
        if (dp[r][c] !== 0) return dp[r][c];

        let res = 1;
        for (const [dr, dc] of directions) {
            res = Math.max(res, 1 + dfs(r + dr, c + dc, matrix[r][c]));
        }
        dp[r][c] = res;
        return res;
    }

    let maxPath = 0;
    for (let r = 0; r < rows; r++) {
        for (let c = 0; c < cols; c++) {
            maxPath = Math.max(maxPath, dfs(r, c, -1));
        }
    }
    return maxPath;
}
```

```typescript
function longestIncreasingPath(matrix: number[][]): number {
    if (matrix.length === 0 || matrix[0].length === 0) return 0;
    const rows = matrix.length;
    const cols = matrix[0].length;
    const dp: number[][] = Array.from({ length: rows }, () => new Array(cols).fill(0));

    const directions = [[0, 1], [0, -1], [1, 0], [-1, 0]];

    function dfs(r: number, c: number, prevVal: number): number {
        if (r < 0 || r >= rows || c < 0 || c >= cols || matrix[r][c] <= prevVal) {
            return 0;
        }
        if (dp[r][c] !== 0) return dp[r][c];

        let res = 1;
        for (const [dr, dc] of directions) {
            res = Math.max(res, 1 + dfs(r + dr, c + dc, matrix[r][c]));
        }
        dp[r][c] = res;
        return res;
    }

    let maxPath = 0;
    for (let r = 0; r < rows; r++) {
        for (let c = 0; c < cols; c++) {
            maxPath = Math.max(maxPath, dfs(r, c, -1));
        }
    }
    return maxPath;
}
```

---

## 118. Distinct Subsequences — Leetcode 115

Count the number of distinct subsequences of s that equal t.

**2D DP.** $dp[i][j]$ = number of ways to form t[0:j] from s[0:i]. If s[i-1] == t[j-1], $dp[i][j] = dp[i-1][j-1] + dp[i-1][j]$. Else $dp[i][j] = dp[i-1][j]$.

$$
T(n) = O(mn), \quad S(n) = O(mn)
$$

### Code

```python
def numDistinct(s: str, t: str) -> int:
    m, n = len(s), len(t)
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    for i in range(m + 1):
        dp[i][0] = 1
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if s[i - 1] == t[j - 1]:
                dp[i][j] = dp[i - 1][j - 1] + dp[i - 1][j]
            else:
                dp[i][j] = dp[i - 1][j]
    return dp[m][n]
```

```go
func numDistinct(s string, t string) int {
	m, n := len(s), len(t)
	dp := make([][]int, m+1)
	for i := range dp {
		dp[i] = make([]int, n+1)
		dp[i][n] = 1
	}

	for i := m - 1; i >= 0; i-- {
		for j := n - 1; j >= 0; j-- {
			if s[i] == t[j] {
				dp[i][j] = dp[i+1][j+1] + dp[i+1][j]
			} else {
				dp[i][j] = dp[i+1][j]
			}
		}
	}

	return dp[0][0]
}
```

```go
func numDistinct(s string, t string) int {
	m, n := len(s), len(t)
	dp := make([][]int, m+1)
	for i := range dp {
		dp[i] = make([]int, n+1)
		dp[i][n] = 1
	}

	for i := m - 1; i >= 0; i-- {
		for j := n - 1; j >= 0; j-- {
			if s[i] == t[j] {
				dp[i][j] = dp[i+1][j+1] + dp[i+1][j]
			} else {
				dp[i][j] = dp[i+1][j]
			}
		}
	}

	return dp[0][0]
}
```

```rust
impl Solution {
    pub fn num_distinct(s: String, t: String) -> i32 {
        let m = s.len();
        let n = t.len();
        let s_b = s.as_bytes();
        let t_b = t.as_bytes();

        let mut dp = vec![vec![0u64; n + 1]; m + 1];
        for i in 0..=m {
            dp[i][n] = 1;
        }

        for i in (0..m).rev() {
            for j in (0..n).rev() {
                if s_b[i] == t_b[j] {
                    dp[i][j] = dp[i + 1][j + 1] + dp[i + 1][j];
                } else {
                    dp[i][j] = dp[i + 1][j];
                }
            }
        }

        dp[0][0] as i32
    }
}
```

```rust
impl Solution {
    pub fn num_distinct(s: String, t: String) -> i32 {
        let m = s.len();
        let n = t.len();
        let s_b = s.as_bytes();
        let t_b = t.as_bytes();

        let mut dp = vec![vec![0u64; n + 1]; m + 1];
        for i in 0..=m {
            dp[i][n] = 1;
        }

        for i in (0..m).rev() {
            for j in (0..n).rev() {
                if s_b[i] == t_b[j] {
                    dp[i][j] = dp[i + 1][j + 1] + dp[i + 1][j];
                } else {
                    dp[i][j] = dp[i + 1][j];
                }
            }
        }

        dp[0][0] as i32
    }
}
```

```typescript
function numDistinct(s: string, t: string): number {
    const sLen = s.length;
    const tLen = t.length;

    if (sLen < tLen) {
        return 0;
    }

    const cache = new Array(tLen).fill(0);
    for (let r = sLen - 1; r >= 0; r--) {
        let prev = 1;
        for (let c = tLen - 1; c >= 0; c--) {
            const curr = cache[c];
            if (s[r] === t[c]) {
                cache[c] += prev;
            }
            prev = curr;
        }
    }
    return cache[0];
}
```

---

## 119. Edit Distance — Leetcode 72

Convert word1 to word2 using minimum operations: insert, delete, or replace one character.

**2D DP.** $dp[i][j]$ = min edits to convert word1[0:i] to word2[0:j]. If characters match, $dp[i][j] = dp[i-1][j-1]$. Else $dp[i][j] = 1 + \min(dp[i-1][j], dp[i][j-1], dp[i-1][j-1])$.

$$
T(n) = O(mn), \quad S(n) = O(mn)
$$

### Code

```python
def minDistance(word1: str, word2: str) -> int:
    m, n = len(word1), len(word2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    for i in range(m + 1):
        dp[i][0] = i
    for j in range(n + 1):
        dp[0][j] = j
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if word1[i - 1] == word2[j - 1]:
                dp[i][j] = dp[i - 1][j - 1]
            else:
                dp[i][j] = 1 + min(dp[i - 1][j], dp[i][j - 1], dp[i - 1][j - 1])
    return dp[m][n]
```

```go
func minDistance(word1 string, word2 string) int {
	m, n := len(word1), len(word2)
	dp := make([][]int, m+1)
	for i := range dp {
		dp[i] = make([]int, n+1)
	}

	for i := 0; i <= m; i++ {
		dp[i][n] = m - i
	}
	for j := 0; j <= n; j++ {
		dp[m][j] = n - j
	}

	for i := m - 1; i >= 0; i-- {
		for j := n - 1; j >= 0; j-- {
			if word1[i] == word2[j] {
				dp[i][j] = dp[i+1][j+1]
			} else {
				dp[i][j] = 1 + min(dp[i+1][j], min(dp[i][j+1], dp[i+1][j+1]))
			}
		}
	}

	return dp[0][0]
}

func min(a, b int) int {
	if a < b {
		return a
	}
	return b
}
```

```go
func minDistance(word1 string, word2 string) int {
	m, n := len(word1), len(word2)
	dp := make([][]int, m+1)
	for i := range dp {
		dp[i] = make([]int, n+1)
	}

	for i := 0; i <= m; i++ {
		dp[i][n] = m - i
	}
	for j := 0; j <= n; j++ {
		dp[m][j] = n - j
	}

	for i := m - 1; i >= 0; i-- {
		for j := n - 1; j >= 0; j-- {
			if word1[i] == word2[j] {
				dp[i][j] = dp[i+1][j+1]
			} else {
				dp[i][j] = 1 + min(dp[i+1][j], min(dp[i][j+1], dp[i+1][j+1]))
			}
		}
	}

	return dp[0][0]
}

func min(a, b int) int {
	if a < b {
		return a
	}
	return b
}
```

```rust
impl Solution {
    pub fn min_distance(word1: String, word2: String) -> i32 {
        use std::cmp::min;
        let (m, n) = (word1.len(), word2.len());
        let w1: Vec<char> = word1.chars().collect();
        let w2: Vec<char> = word2.chars().collect();
        let mut dp: Vec<usize> = (0..m + 1).collect();
        let mut temp;
        for i in 0..n {
            temp = vec![0; m + 1];
            temp[0] = i + 1;
            for j in 0..m {
                temp[j + 1] = if w1[j] == w2[i] {
                    dp[j]
                } else {
                    min(temp[j], min(dp[j + 1], dp[j])) + 1
                };
            }
            dp = temp;
        }
        dp[dp.len() - 1] as i32
    }
}
```

```typescript
function minDistance(word1: string, word2: string): number {
    let dp = Array.from(
        { length: word2.length + 1 },
        (_, i) => word2.length - i,
    );

    for (let i = word1.length - 1; i >= 0; i--) {
        const current = new Array(word2.length + 1);
        current[current.length - 1] = dp[current.length - 1] + 1;

        for (let j = word2.length - 1; j >= 0; j--) {
            if (word1[i] === word2[j]) {
                current[j] = dp[j + 1];
            } else {
                current[j] = 1 + Math.min(dp[j], current[j + 1], dp[j + 1]);
            }
        }

        dp = current;
    }

    return dp[0];
}
```

---

## 120. Burst Balloons — Leetcode 312

Burst all balloons to maximize coins. Bursting balloon i earns nums[left] * nums[i] * nums[right] where left and right are adjacent remaining balloons.

**Interval DP.** $dp[i][j]$ = max coins from bursting balloons in range [i, j]. For each range, try every balloon k as the last one burst: $dp[i][j] = \max(dp[i][k-1] + dp[k+1][j] + nums[i-1]*nums[k]*nums[j+1])$.

$$
T(n) = O(n^3), \quad S(n) = O(n^2)
$$

### Code

```python
def maxCoins(nums: list[int]) -> int:
    nums = [1] + nums + [1]
    n = len(nums)
    dp = [[0] * n for _ in range(n)]
    for length in range(1, n - 1):
        for i in range(1, n - length):
            j = i + length - 1
            for k in range(i, j + 1):
                dp[i][j] = max(dp[i][j], dp[i][k - 1] + dp[k + 1][j] + nums[i - 1] * nums[k] * nums[j + 1])
    return dp[1][n - 2]
```

```go
func maxCoins(nums []int) int {
	vals := make([]int, 0, len(nums)+2)
	vals = append(vals, 1)
	vals = append(vals, nums...)
	vals = append(vals, 1)

	n := len(vals)
	dp := make([][]int, n)
	for i := range dp {
		dp[i] = make([]int, n)
	}

	for length := 1; length <= len(nums); length++ {
		for l := 1; l <= len(nums)-length+1; l++ {
			r := l + length - 1
			for i := l; i <= r; i++ {
				coins := vals[l-1] * vals[i] * vals[r+1]
				coins += dp[l][i-1] + dp[i+1][r]
				if coins > dp[l][r] {
					dp[l][r] = coins
				}
			}
		}
	}

	return dp[1][len(nums)]
}
```

```go
func maxCoins(nums []int) int {
	vals := make([]int, 0, len(nums)+2)
	vals = append(vals, 1)
	vals = append(vals, nums...)
	vals = append(vals, 1)

	n := len(vals)
	dp := make([][]int, n)
	for i := range dp {
		dp[i] = make([]int, n)
	}

	for length := 1; length <= len(nums); length++ {
		for l := 1; l <= len(nums)-length+1; l++ {
			r := l + length - 1
			for i := l; i <= r; i++ {
				coins := vals[l-1] * vals[i] * vals[r+1]
				coins += dp[l][i-1] + dp[i+1][r]
				if coins > dp[l][r] {
					dp[l][r] = coins
				}
			}
		}
	}

	return dp[1][len(nums)]
}
```

```rust
impl Solution {
    pub fn max_coins(nums: Vec<i32>) -> i32 {
        let mut vals = vec![1];
        vals.extend(nums);
        vals.push(1);

        let n = vals.len();
        let mut dp = vec![vec![0; n]; n];

        let len_nums = n - 2;
        for length in 1..=len_nums {
            for l in 1..=(len_nums - length + 1) {
                let r = l + length - 1;
                for i in l..=r {
                    let coins = vals[l - 1] * vals[i] * vals[r + 1] + dp[l][i - 1] + dp[i + 1][r];
                    dp[l][r] = dp[l][r].max(coins);
                }
            }
        }

        dp[1][len_nums]
    }
}
```

```rust
impl Solution {
    pub fn max_coins(nums: Vec<i32>) -> i32 {
        let mut vals = vec![1];
        vals.extend(nums);
        vals.push(1);

        let n = vals.len();
        let mut dp = vec![vec![0; n]; n];

        let len_nums = n - 2;
        for length in 1..=len_nums {
            for l in 1..=(len_nums - length + 1) {
                let r = l + length - 1;
                for i in l..=r {
                    let coins = vals[l - 1] * vals[i] * vals[r + 1] + dp[l][i - 1] + dp[i + 1][r];
                    dp[l][r] = dp[l][r].max(coins);
                }
            }
        }

        dp[1][len_nums]
    }
}
```

```typescript
function maxCoins(nums: number[]): number {
    let vals = [1, ...nums, 1];
    let n = nums.length;
    let dp = [...Array(n + 2)].map(() => Array(n + 2).fill(0));

    for (let len = 1; len <= n; len++) {
        for (let i = 1; i + len <= n + 1; i++) {
            let j = i + len - 1;
            for (let k = i; k <= j; k++) {
                dp[i][j] = Math.max(
                    dp[i][j],
                    dp[i][k - 1] +
                        vals[i - 1] * vals[k] * vals[j + 1] +
                        dp[k + 1][j],
                );
            }
        }
    }

    return dp[1][n];
}
```

---

## 121. Regular Expression Matching — Leetcode 10

Implement regular expression matching with '.' (any single char) and '*' (zero or more of preceding char).

**2D DP.** $dp[i][j]$ = True if s[0:i] matches p[0:j]. If p[j-1] == '*', check zero occurrences ($dp[i][j-2]$) or one+ occurrences ($dp[i-1][j]$ if p[j-2] matches s[i-1]). Else if chars match, $dp[i][j] = dp[i-1][j-1]$.

$$
T(n) = O(mn), \quad S(n) = O(mn)
$$

### Code

```python
def isMatch(s: str, p: str) -> bool:
    m, n = len(s), len(p)
    dp = [[False] * (n + 1) for _ in range(m + 1)]
    dp[0][0] = True
    for j in range(2, n + 1):
        if p[j - 1] == '*':
            dp[0][j] = dp[0][j - 2]
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if p[j - 1] == '*':
                dp[i][j] = dp[i][j - 2] or (p[j - 2] in (s[i - 1], '.') and dp[i - 1][j])
            elif p[j - 1] in (s[i - 1], '.'):
                dp[i][j] = dp[i - 1][j - 1]
    return dp[m][n]
```

```go
func isMatch(s string, p string) bool {
    // dp[i][j] is true if p[:i] matches s[:j]
    dp := make([][]bool, len(p) + 1)
    for i := 0; i < len(p) + 1; i++ {
        dp[i] = make([]bool, len(s) + 1)
        for j := 0; j < len(s) + 1; j++ {
            dp[i][j] = false
        }
    }

    dp[0][0] = true

    // Base case for i = 0 is already set up, as empty pattern can only match empty string
    // But a nonempty pattern can match an empty string, so we do base cases for j = 0
    for i := 1; i < len(p); i++ {
        if p[i] == '*' {
            dp[i + 1][0] = dp[i - 1][0]
        }
    }
    
    // Now for the general case
    for i := 0; i < len(p); i++ {
        for j := 0; j < len(s); j++ {
            if p[i] == '.' || p[i] == s[j] {
                // Single character matches
                dp[i + 1][j + 1] = dp[i][j]
            } else if p[i] == '*' {
                // Wildcard - check that the character matches
                // or if we can have 0 repetitions of the previous char
                dp[i + 1][j + 1] = dp[i - 1][j + 1] || dp[i][j + 1]
                if p[i - 1] == '.' || p[i - 1] == s[j] {
                    if dp[i + 1][j] {
                        dp[i + 1][j + 1] = dp[i + 1][j]
                    }
                }
            }
        }
    }

    return dp[len(p)][len(s)]
}
```

```rust
impl Solution {
    pub fn is_match(s: String, p: String) -> bool {
        let s_b = s.as_bytes();
        let p_b = p.as_bytes();
        let m = s.len();
        let n = p.len();

        let mut dp = vec![vec![false; n + 1]; m + 1];
        dp[m][n] = true;

        for i in (0..=m).rev() {
            for j in (0..n).rev() {
                let first_match = i < m && (s_b[i] == p_b[j] || p_b[j] == b'.');
                if j + 1 < n && p_b[j + 1] == b'*' {
                    dp[i][j] = dp[i][j + 2] || (first_match && dp[i + 1][j]);
                } else {
                    dp[i][j] = first_match && dp[i + 1][j + 1];
                }
            }
        }

        dp[0][0]
    }
}
```

```rust
impl Solution {
    pub fn is_match(s: String, p: String) -> bool {
        let s_b = s.as_bytes();
        let p_b = p.as_bytes();
        let m = s.len();
        let n = p.len();

        let mut dp = vec![vec![false; n + 1]; m + 1];
        dp[m][n] = true;

        for i in (0..=m).rev() {
            for j in (0..n).rev() {
                let first_match = i < m && (s_b[i] == p_b[j] || p_b[j] == b'.');
                if j + 1 < n && p_b[j + 1] == b'*' {
                    dp[i][j] = dp[i][j + 2] || (first_match && dp[i + 1][j]);
                } else {
                    dp[i][j] = first_match && dp[i + 1][j + 1];
                }
            }
        }

        dp[0][0]
    }
}
```

```typescript
function isMatch(s: string, p: string): boolean {
    let lenS = s.length;
    let lenP = p.length;
    let map = {};

    return check(0, 0);

    function check(idxS: number, idxP: number): boolean {
        if (map[idxS + ':' + idxP] !== undefined) {
            return map[idxS + ':' + idxP];
        }

        if (idxS > lenS) {
            return false;
        }

        if (idxS === lenS && idxP === lenP) {
            return true;
        }

        if (p[idxP] === '.' || p[idxP] === s[idxS]) {
            map[idxS + ':' + idxP] =
                p[idxP + 1] === '*'
                    ? check(idxS + 1, idxP) || check(idxS, idxP + 2)
                    : check(idxS + 1, idxP + 1);
        } else {
            map[idxS + ':' + idxP] =
                p[idxP + 1] === '*' ? check(idxS, idxP + 2) : false;
        }

        return map[idxS + ':' + idxP];
    }
}
```

---

## 122. Maximum Subarray — Leetcode 53

Find the contiguous subarray with the largest sum.

**Kadane's Algorithm.** Track current sum. If sum goes negative, reset to 0. At each step, update max with current sum.

$$
T(n) = O(n), \quad S(n) = O(1)
$$

### Code

```python
def maxSubArray(nums: list[int]) -> int:
    max_sum = nums[0]
    cur_sum = 0
    for n in nums:
        cur_sum = max(cur_sum, 0)
        cur_sum += n
        max_sum = max(max_sum, cur_sum)
    return max_sum
```

```go
func maxSubArray(nums []int) int {
    result, total := nums[0], 0
    
    for i := 0; i < len(nums); i++ {
        total += nums[i]
        result = max(result, total)
        if total < 0 {
            total = 0
        }
    }
    return result
}

// Golang does not have a built-in max for integers
func max(a int, b int) int {
    if a > b {
        return a
    }
    return b
}
```

```rust
impl Solution {
    pub fn max_sub_array(nums: Vec<i32>) -> i32 {
        let mut res = nums[0];
        let mut sum = 0;

        for n in nums {
            if sum < 0 {
                sum = 0;
            }

            sum += n;
            res = res.max(sum);
        }

        res
    }
}
```

```typescript
function maxSubArray(nums: number[]): number {
    let maxSub = nums[0];
    let curSum = 0;

    for (const n of nums) {
        if (curSum < 0) {
            curSum = 0;
        }
        curSum += n;
        maxSub = Math.max(maxSub, curSum);
    }

    return maxSub;
}
```

---

## 123. Jump Game — Leetcode 55

Determine if you can reach the last index starting from index 0. Each element represents the max jump length from that position.

**Greedy reach.** Track the farthest reachable index. If current index exceeds farthest, return False.

$$
T(n) = O(n), \quad S(n) = O(1)
$$

### Code

```python
def canJump(nums: list[int]) -> bool:
    farthest = 0
    for i in range(len(nums)):
        if i > farthest:
            return False
        farthest = max(farthest, i + nums[i])
    return True
```

```go
func canJump(nums []int) bool {
    goal := len(nums) - 1
    
    for i := len(nums) - 2; i >= 0; i-- {
        if i + nums[i] >= goal {
            goal = i
        }
    }
    return goal == 0
}
```

```rust
pub fn can_jump(nums: Vec<i32>) -> bool {
    let mut goal = nums.len() - 1;

    for i in (0..goal).rev() {
        if i + nums[i] as usize >= goal {
            goal = i;
        }
    }

    goal == 0
}
```

```typescript
function canJump(nums: number[]): boolean {
    let goal = nums.length - 1;

    for (let i = nums.length - 2; i >= 0; i--) {
        if (i + nums[i] >= goal) {
            goal = i;
        }
    }
    return goal == 0;
}
```

---

## 124. Jump Game II — Leetcode 45

Find the minimum number of jumps to reach the last index (guaranteed reachable).

**BFS greedy.** Track current range [l, r] and farthest reachable. Each iteration represents one jump.

$$
T(n) = O(n), \quad S(n) = O(1)
$$

### Code

```python
def jump(nums: list[int]) -> int:
    jumps = 0
    cur_end = 0
    farthest = 0
    for i in range(len(nums) - 1):
        farthest = max(farthest, i + nums[i])
        if i == cur_end:
            jumps += 1
            cur_end = farthest
    return jumps
```

```go
func jump(nums []int) int {
    step, end, max := 0, 0, 0
    
    for i := 0; i < len(nums)-1; i++ {
        if i + nums[i] > max {
            max = i+nums[i]
        }
        
        if i == end {
            step++;
            end = max
        }
    }
    
    return step
}
```

```rust
impl Solution {
    pub fn jump(nums: Vec<i32>) -> i32 {
        let mut res = 0;
        let mut l = 0;
        let mut r = 0;

        while r < nums.len() - 1 {
            let mut max_jump = 0;
            for i in l..=r {
                max_jump = max_jump.max(i + nums[i] as usize);
            }

            l = r + 1;
            r = max_jump;
            res += 1;
        }

        return res;
    }
}
```

```typescript
function jump(nums: number[]): number {
    let left = 0;
    let right = 0;
    let res = 0;

    while (right < nums.length - 1) {
        let maxJump = 0;
        for (let i = left; i <= right; i++) {
            maxJump = Math.max(maxJump, i + nums[i]);
        }
        left = right + 1;
        right = maxJump;
        res += 1;
    }
    return res;
}
```

---

## 125. Gas Station — Leetcode 134

Find the unique starting gas station to complete a circular route. Each station has gas[i] and costs[i].

**Net surplus.** If total gas >= total cost, a solution exists. Track net surplus; if it goes negative, restart from next station.

$$
T(n) = O(n), \quad S(n) = O(1)
$$

### Code

```python
def canCompleteCircuit(gas: list[int], cost: list[int]) -> int:
    total_surplus = 0
    surplus = 0
    start = 0
    for i in range(len(gas)):
        total_surplus += gas[i] - cost[i]
        surplus += gas[i] - cost[i]
        if surplus < 0:
            surplus = 0
            start = i + 1
    return start if total_surplus >= 0 else -1
```

```go
func canCompleteCircuit(gas []int, cost []int) int {
	sumGas := 0
	sumCost := 0

	for idx, _ := range gas {
		sumGas += gas[idx]
		sumCost += cost[idx]
	}

	if sumGas < sumCost {
		return -1
	}

	res := 0
	total := 0

	for idx, _ := range gas {
		total += gas[idx] - cost[idx]

		if total < 0 {
			total = 0
			res = idx + 1
		}
	}

	return res
}
```

```rust
impl Solution {
    pub fn can_complete_circuit(gas: Vec<i32>, cost: Vec<i32>) -> i32 {
        let total_gas: i32 = gas.iter().sum();
        let total_cost: i32 = cost.iter().sum();
        if total_gas < total_cost {
            return -1;
        }

        let mut total = 0;
        let mut start = 0;

        for i in 0..gas.len() {
            total += gas[i] - cost[i];
            if total < 0 {
                total = 0;
                start = i + 1;
            }
        }

        start as i32
    }
}
```

```rust
impl Solution {
    pub fn can_complete_circuit(gas: Vec<i32>, cost: Vec<i32>) -> i32 {
        let total_gas: i32 = gas.iter().sum();
        let total_cost: i32 = cost.iter().sum();
        if total_gas < total_cost {
            return -1;
        }

        let mut total = 0;
        let mut start = 0;

        for i in 0..gas.len() {
            total += gas[i] - cost[i];
            if total < 0 {
                total = 0;
                start = i + 1;
            }
        }

        start as i32
    }
}
```

```typescript
function canCompleteCircuit(gas: number[], cost: number[]): number {
    let res = 0;
    let netDistance = 0;

    // Checks if there is enough gas to complete a cycle
    if (gas.reduce((a, b) => a + b) - cost.reduce((a, b) => a + b) < 0) {
        return -1;
    }

    // finds positive netDistance to check if cycle can be completed
    for (let i = 0; i < gas.length; i++) {
        netDistance += gas[i] - cost[i];

        // resets net Distance and gets gas starting gas station
        if (netDistance < 0) {
            netDistance = 0;
            res = i + 1;
        }
    }
    return res;
}
```

---

## 126. Hand of Straights — Leetcode 846

Determine if hand can be reorganized into groups of groupSize consecutive cards.

**Min-heap greedy.** Count frequencies, use min-heap. For each group, pop the smallest card and decrement counts of the next groupSize-1 consecutive cards.

$$
T(n) = O(n \log n), \quad S(n) = O(n)
$$

### Code

```python
def isNStraightHand(hand: list[int], groupSize: int) -> bool:
    if len(hand) % groupSize:
        return False
    count = {}
    for n in hand:
        count[n] = count.get(n, 0) + 1
    import heapq
    heap = list(count.keys())
    heapq.heapify(heap)
    while heap:
        first = heap[0]
        for i in range(first, first + groupSize):
            if i not in count:
                return False
            count[i] -= 1
            if count[i] == 0:
                if i != heap[0]:
                    return False
                heapq.heappop(heap)
    return True
```

```go
func isNStraightHand(hand []int, groupSize int) bool {

	if len(hand)%groupSize != 0 {
		return false
	}

	countMap := make(map[int]int)

	for _, num := range hand {
		countMap[num]++
	}

	var minHeap []int

	for uniqueNum, _ := range countMap {
		minHeap = append(minHeap, uniqueNum)
	}

	sort.Ints(minHeap)

	for len(minHeap) != 0 {
		first := minHeap[0]

		for i := first; i < groupSize+first; i++ {
			if _, ok := countMap[i]; !ok {
				return false
			}

			countMap[i]--
			val := countMap[i]

			if val == 0 {
				if i != minHeap[0] {
					return false
				}

				minHeap = minHeap[1:]
			}

		}

	}
	return true

}
```

```rust
use std::collections::BTreeMap;

impl Solution {
    pub fn is_n_straight_hand(hand: Vec<i32>, group_size: i32) -> bool {
        if hand.len() % group_size as usize != 0 {
            return false;
        }

        let mut count = BTreeMap::new();
        for &card in &hand {
            *count.entry(card).or_insert(0) += 1;
        }

        while let Some((&first, &cnt)) = count.iter().next() {
            if cnt == 0 {
                count.remove(&first);
                continue;
            }
            for i in 0..group_size {
                let card = first + i;
                match count.get_mut(&card) {
                    Some(c) if *c >= cnt => {
                        *c -= cnt;
                    }
                    _ => return false,
                }
            }
        }

        true
    }
}
```

```rust
use std::collections::BTreeMap;

impl Solution {
    pub fn is_n_straight_hand(hand: Vec<i32>, group_size: i32) -> bool {
        if hand.len() % group_size as usize != 0 {
            return false;
        }

        let mut count = BTreeMap::new();
        for &card in &hand {
            *count.entry(card).or_insert(0) += 1;
        }

        while let Some((&first, &cnt)) = count.iter().next() {
            if cnt == 0 {
                count.remove(&first);
                continue;
            }
            for i in 0..group_size {
                let card = first + i;
                match count.get_mut(&card) {
                    Some(c) if *c >= cnt => {
                        *c -= cnt;
                    }
                    _ => return false,
                }
            }
        }

        true
    }
}
```

```typescript
function isNStraightHand(hand: number[], groupSize: number): boolean {
    if (hand.length % groupSize) {
        return false;
    }

    let count = {};
    for (let n in hand) {
        if (!count.hasOwnProperty(hand[n])) {
            count[hand[n]] = 0;
        }

        count[hand[n]]++;
    }

    let sortUniqHand = [...new Set(hand)].sort((a, b) => b - a);
    while (sortUniqHand.length > 0) {
        let first = sortUniqHand[sortUniqHand.length - 1];
        for (let i = first; i < first + groupSize; i++) {
            if (!count.hasOwnProperty(i)) {
                return false;
            }

            count[i]--;
            if (count[i] === 0) {
                if (i !== sortUniqHand[sortUniqHand.length - 1]) {
                    return false;
                }

                sortUniqHand.pop();
            }
        }
    }
    return true;
}
```

---

## 127. Merge Triplets to Form Target Triplet — Leetcode 1899

Given triplets and a target triplet, find the maximum triplet that can be formed by merging triplets where no value exceeds target.

**Greedy filter + merge.** Filter out any triplet with a value > target. Merge remaining by taking max at each position.

$$
T(n) = O(n), \quad S(n) = O(1)
$$

### Code

```python
def mergeTriplets(triplets: list[list[int]], target: list[int]) -> list[int]:
    result = [0, 0, 0]
    for t in triplets:
        if t[0] <= target[0] and t[1] <= target[1] and t[2] <= target[2]:
            result[0] = max(result[0], t[0])
            result[1] = max(result[1], t[1])
            result[2] = max(result[2], t[2])
    return result if result == target else []
```

```go
func mergeTriplets(triplets [][]int, target []int) bool {
	matched := make([]bool, 3)

	for _, t := range triplets {
		if t[0] > target[0] || t[1] > target[1] || t[2] > target[2] {
			continue
		}
		for i := 0; i < 3; i++ {
			if t[i] == target[i] {
				matched[i] = true
			}
		}
	}

	return matched[0] && matched[1] && matched[2]
}
```

```go
func mergeTriplets(triplets [][]int, target []int) bool {
	matched := make([]bool, 3)

	for _, t := range triplets {
		if t[0] > target[0] || t[1] > target[1] || t[2] > target[2] {
			continue
		}
		for i := 0; i < 3; i++ {
			if t[i] == target[i] {
				matched[i] = true
			}
		}
	}

	return matched[0] && matched[1] && matched[2]
}
```

```rust
impl Solution {
    pub fn merge_triplets(triplets: Vec<Vec<i32>>, target: Vec<i32>) -> bool {
        let mut matched = [false; 3];

        for t in triplets {
            if t[0] > target[0] || t[1] > target[1] || t[2] > target[2] {
                continue;
            }
            for i in 0..3 {
                if t[i] == target[i] {
                    matched[i] = true;
                }
            }
        }

        matched[0] && matched[1] && matched[2]
    }
}
```

```rust
impl Solution {
    pub fn merge_triplets(triplets: Vec<Vec<i32>>, target: Vec<i32>) -> bool {
        let mut matched = [false; 3];

        for t in triplets {
            if t[0] > target[0] || t[1] > target[1] || t[2] > target[2] {
                continue;
            }
            for i in 0..3 {
                if t[i] == target[i] {
                    matched[i] = true;
                }
            }
        }

        matched[0] && matched[1] && matched[2]
    }
}
```

```typescript
function mergeTriplets(triplets: number[][], target: number[]): boolean {
    let good = new Set();

    for (let t in triplets) {
        let triplet = triplets[t];
        if (
            triplet[0] > target[0] ||
            triplet[1] > target[1] ||
            triplet[2] > target[2]
        ) {
            continue;
        }

        for (let i = 0; i < triplet.length; i++) {
            if (triplet[i] === target[i]) {
                good.add(i);
            }
        }
    }
    return good.size === 3;
}
```

---

## 128. Partition Labels — Leetcode 763

Partition a string into as many parts as possible so each letter appears in at most one part.

**Last-index greedy.** Build a hashmap of each character's last occurrence. Scan left to right, extending partition end to the last occurrence of each character seen.

$$
T(n) = O(n), \quad S(n) = O(1)
$$

### Code

```python
def partitionLabels(s: str) -> list[int]:
    last = {c: i for i, c in enumerate(s)}
    result = []
    size = end = 0
    for i, c in enumerate(s):
        size += 1
        end = max(end, last[c])
        if i == end:
            result.append(size)
            size = 0
    return result
```

```go
func partitionLabels(s string) []int {
	mapCharToIndex := map[byte]int{}

	for idx := 0; idx < len(s); idx++ {
		mapCharToIndex[s[idx]] = idx
	}

	st, lastIdx := 0, 0
	res := []int{}

	for end := 0; end < len(s); end++ {
		curr := s[end]
		idx := mapCharToIndex[curr]

		if idx > lastIdx {
			lastIdx = idx
		}

		if end == lastIdx {
			res = append(res, lastIdx-st+1)
			st = lastIdx + 1
		}
	}

	return res
}
```

```rust
use std::collections::HashMap;

impl Solution {
    pub fn partition_labels(s: String) -> Vec<i32> {
        let mut last = HashMap::new();
        for (i, c) in s.chars().enumerate() {
            last.insert(c, i);
        }

        let mut res = Vec::new();
        let mut size = 0;
        let mut end = 0;

        for (i, c) in s.chars().enumerate() {
            size += 1;
            end = end.max(*last.get(&c).unwrap());
            if i == end {
                res.push(size);
                size = 0;
            }
        }

        res
    }
}
```

```rust
use std::collections::HashMap;

impl Solution {
    pub fn partition_labels(s: String) -> Vec<i32> {
        let mut last = HashMap::new();
        for (i, c) in s.chars().enumerate() {
            last.insert(c, i);
        }

        let mut res = Vec::new();
        let mut size = 0;
        let mut end = 0;

        for (i, c) in s.chars().enumerate() {
            size += 1;
            end = end.max(*last.get(&c).unwrap());
            if i == end {
                res.push(size);
                size = 0;
            }
        }

        res
    }
}
```

```typescript
function partitionLabels(s: string): number[] {
    const last: Map<string, number> = new Map();
    for (let i = 0; i < s.length; i++) {
        last.set(s[i], i);
    }

    const res: number[] = [];
    let size = 0;
    let end = 0;

    for (let i = 0; i < s.length; i++) {
        size++;
        end = Math.max(end, last.get(s[i])!);
        if (i === end) {
            res.push(size);
            size = 0;
        }
    }

    return res;
}
```

```typescript
function partitionLabels(s: string): number[] {
    const last: Map<string, number> = new Map();
    for (let i = 0; i < s.length; i++) {
        last.set(s[i], i);
    }

    const res: number[] = [];
    let size = 0;
    let end = 0;

    for (let i = 0; i < s.length; i++) {
        size++;
        end = Math.max(end, last.get(s[i])!);
        if (i === end) {
            res.push(size);
            size = 0;
        }
    }

    return res;
}
```

---

## 129. Valid Parenthesis String — Leetcode 678

Determine if a string with '(', ')', and '*' can be valid. '*' can be '(', ')', or empty.

**Min-max range tracking.** Track the range of possible open parenthesis counts (leftMin, leftMax). '(' increments both, ')' decrements both, '*' adjusts range. Invalid if leftMax < 0.

$$
T(n) = O(n), \quad S(n) = O(1)
$$

### Code

```python
def checkValidString(s: str) -> bool:
    left_min = left_max = 0
    for c in s:
        if c == '(':
            left_min += 1
            left_max += 1
        elif c == ')':
            left_min -= 1
            left_max -= 1
        else:
            left_min -= 1
            left_max += 1
        if left_max < 0:
            return False
        if left_min < 0:
            left_min = 0
    return left_min == 0
```

```go
func checkValidString(s string) bool {
	minLeft, maxLeft := 0, 0

	for i := range s {
		if s[i] == '(' {
			minLeft++
			maxLeft++
		} else if s[i] == ')' {
			minLeft--
			maxLeft--
		} else {
			minLeft--
			maxLeft++
		}
		if maxLeft < 0 {
			return false
		}
		if minLeft < 0 {
			minLeft = 0
		}
	}
	return minLeft == 0
}
```

```rust
impl Solution {
    pub fn check_valid_string(s: String) -> bool {
        let mut left_min = 0;
        let mut left_max = 0;

        for c in s.chars() {
            match c {
                '(' => {
                    left_min = left_min + 1;
                    left_max = left_max + 1;
                }
                ')' => {
                    left_min = left_min - 1;
                    left_max = left_max - 1;
                }
                _ => {
                    left_min = left_min - 1;
                    left_max = left_max + 1;
                }
            }
            if left_max < 0 {
                return false;
            }
            if left_min < 0 {
                left_min = 0;
            }
        }
        left_min == 0
    }
}
```

```typescript
function checkValidString(s: string): boolean {
    let leftMin = 0;
    let leftMax = 0;

    for (let c of s) {
        if (c === '(') {
            leftMin++;
            leftMax++;
        } else if (c === ')') {
            leftMin--;
            leftMax--;
        } else {
            leftMin--;
            leftMax++;
        }

        if (leftMax < 0) {
            return false;
        }

        if (leftMin < 0) {
            leftMin = 0;
        }
    }

    return leftMin === 0;
}
```

---

## 130. Insert Interval — Leetcode 57

Insert a new interval into a list of non-overlapping intervals, merging if necessary.

**Linear merge.** Iterate through intervals: add non-overlapping ones directly, merge overlapping ones by updating start/end.

$$
T(n) = O(n), \quad S(n) = O(n)
$$

### Code

```python
def insert(intervals: list[list[int]], newInterval: list[int]) -> list[list[int]]:
    result = []
    for i, interval in enumerate(intervals):
        if interval[1] < newInterval[0]:
            result.append(interval)
        elif interval[0] > newInterval[1]:
            result.append(newInterval)
            return result + intervals[i:]
        else:
            newInterval = [min(interval[0], newInterval[0]), max(interval[1], newInterval[1])]
    result.append(newInterval)
    return result
```

```go
func insert(intervals [][]int, newInterval []int) [][]int {

	res := [][]int{}

	for i, currInt := range intervals {
		currStart, currEnd := currInt[0], currInt[1]
		newIntStart, newIntEnd := newInterval[0], newInterval[1]

		if newIntEnd < currStart {
			res = append(res, newInterval)

			res = append(res, intervals[i:]...)

			return res
		} else if newIntStart > currEnd {

			res = append(res, currInt)

		} else {
			newInterval[0] = min(newIntStart, currStart)
			newInterval[1] = max(newIntEnd, currEnd)

		}
	}

	res = append(res, newInterval)

	return res

}
func min(a, b int) int {
	if a > b {
		return b
	}
	return a
}

func max(a, b int) int {
	if a > b {
		return a
	}
	return b
}
```

```rust
pub fn insert(intervals: Vec<Vec<i32>>, mut new_interval: Vec<i32>) -> Vec<Vec<i32>> {
    let mut res: Vec<Vec<i32>> = Vec::new();

    for i in 0..intervals.len() {
        if new_interval[1] < intervals[i][0] {
            res.push(new_interval.clone());
            return [res, intervals[i..].to_vec()].concat().to_vec();
        } else if new_interval[0] > intervals[i][1] {
            res.push(intervals[i].clone());
        } else {
            new_interval = vec![
                new_interval[0].min(intervals[i][0]),
                new_interval[1].max(intervals[i][1]),
            ];
        }
    }

    res.push(new_interval);

    res
}
```

```typescript
function insert(intervals: number[][], newInterval: number[]): number[][] {
    const { beforeIndex, before } = getBefore(intervals, newInterval);
    const afterIndex = mergeIntervals(intervals, newInterval, beforeIndex);
    const after = intervals.slice(afterIndex);

    return [...before, newInterval, ...after];
}

const getBefore = (intervals, newInterval, index = 0, before = []) => {
    const hasGap = ([prevStart, prevEnd], [currStart, currEnd]) =>
        prevEnd < currStart;

    while (index < intervals.length && hasGap(intervals[index], newInterval)) {
        const current = intervals[index];
        before.push(current);
        index++;
    }
    return { beforeIndex: index, before };
};

const mergeIntervals = (intervals, newInterval, index) => {
    const hasOverlap = ([prevStart, prevEnd], [currStart, currEnd]) =>
        currStart <= prevEnd;

    while (
        index < intervals.length &&
        hasOverlap(newInterval, intervals[index])
    ) {
        const current = intervals[index];
        newInterval[0] = Math.min(newInterval[0], current[0]);
        newInterval[1] = Math.max(newInterval[1], current[1]);
        index++;
    }
    return index;
};
```

---

## 131. Merge Intervals — Leetcode 56

Given an array of intervals, merge all overlapping intervals.

**Sort + merge.** Sort by start time. Iterate and merge when current start <= previous end by extending end to max.

$$
T(n) = O(n \log n), \quad S(n) = O(n)
$$

### Code

```python
def merge(intervals: list[list[int]]) -> list[list[int]]:
    intervals.sort(key=lambda x: x[0])
    result = [intervals[0]]
    for start, end in intervals[1:]:
        if start <= result[-1][1]:
            result[-1][1] = max(result[-1][1], end)
        else:
            result.append([start, end])
    return result
```

```go
import "sort"

func merge(intervals [][]int) [][]int {
	const (
		start = 0
		end   = 1
	)

	sort.SliceStable(intervals, func(i, j int) bool {
		return intervals[i][start] < intervals[j][start]
	})

	res := [][]int{intervals[0]}
	for i := 1; i < len(intervals); i++ {
		currResLastIndex := len(res) - 1
		currEnd := res[currResLastIndex]
		curr := intervals[i]

		if currEnd[end] < curr[start] {
			res = append(res, curr)
		} else if currEnd[end] < curr[end] {
			res[currResLastIndex][end] = curr[end]
		}
	}

	return res
}
```

```rust
impl Solution {
    pub fn merge(mut intervals: Vec<Vec<i32>>) -> Vec<Vec<i32>> {
        intervals.sort_by(|a, b| a[0].cmp(&b[0]));
        let acc = vec![intervals.first().unwrap().clone()];
        intervals.into_iter().skip(1).fold(acc, |mut acc, e| {
            let last = acc.last().unwrap();
            if e[0] <= last[1] {
                acc.last_mut().unwrap()[1] = last[1].max(e[1]);
            } else {
                acc.push(e)
            }
            acc
        })
    }
}
```

```typescript
function merge(intervals: number[][]): number[][] {
    intervals.sort(([aStart, aEnd], [bStart, bEnd]) =>
        aStart !== bStart ? aStart - bStart : aEnd - bEnd,
    );

    return mergeInterval(intervals);
}

function mergeInterval(intervals: number[][]): number[][] {
    let merged = [];
    let prev = intervals.shift();

    for (const curr of intervals) {
        const [prevStart, prevEnd] = prev;
        const [currStart, currEnd] = curr;

        // Overlap occurs
        if (currStart <= prevEnd) {
            prev[1] = Math.max(prev[1], curr[1]);
            continue;
        }

        merged.push(prev);
        prev = curr;
    }
    return [...merged, prev];
}
```

---

## 132. Non-Overlapping Intervals — Leetcode 435

Find the minimum number of intervals to remove to make the rest non-overlapping.

**Sort + greedy.** Sort by end time. Keep intervals with earliest end that don't overlap with previous. Removals = total - count kept.

$$
T(n) = O(n \log n), \quad S(n) = O(1)
$$

### Code

```python
def eraseOverlapIntervals(intervals: list[list[int]]) -> int:
    intervals.sort(key=lambda x: x[1])
    prev_end = intervals[0][1]
    count = 1
    for start, end in intervals[1:]:
        if start >= prev_end:
            count += 1
            prev_end = end
    return len(intervals) - count
```

```go
func eraseOverlapIntervals(intervals [][]int) int {
	const (
		start = 0
		end   = 1
	)
	sort.Slice(intervals, func(i, j int) bool { return intervals[i][start] < intervals[j][start] })

	numRemovals := 0
	currEnd := intervals[0][end]

	for i := 1; i < len(intervals); i++ {
		currInterval := intervals[i]

		if currInterval[start] < currEnd {
			numRemovals += 1
			currEnd = min(currInterval[end], currEnd)
		} else {
			currEnd = currInterval[end]
		}
	}

	return numRemovals
}

func min(i, j int) int {
	if i < j {
		return i
	} else {
		return j
	}
}
```

```rust
impl Solution {
    pub fn erase_overlap_intervals(mut intervals: Vec<Vec<i32>>) -> i32 {
        intervals.sort_by(|a, b| a[0].cmp(&b[0]));

        let mut res = 0;
        let mut prev_end = intervals[0][1];

        for interval in intervals.iter().skip(1) {
            let start = interval[0];
            let end = interval[1];

            if start >= prev_end {
                prev_end = end;
            } else {
                res += 1;
                prev_end = prev_end.min(end);
            }
        }

        res
    }
}
```

```typescript
function eraseOverlapIntervals(intervals: number[][]): number {
    intervals.sort(([aStart, aEnd], [bStart, bEnd]) =>
        aEnd !== bEnd ? aEnd - bEnd : aStart - bStart,
    );

    return getGaps(intervals);
}

function getGaps(intervals: number[][]): number {
    let gaps = 0;
    const prev = intervals.shift();

    for (const curr of intervals) {
        const [prevStart, prevEnd] = prev;
        const [currStart, currEnd] = curr;

        const hasGap = prevEnd <= currStart;
        if (!hasGap) {
            continue;
        }

        prev[1] = curr[1];
        gaps++;
    }
    return intervals.length - gaps;
}
```

---

## 133. Meeting Rooms — Leetcode 252

Determine if a person can attend all meetings (no overlaps).

**Sort + scan.** Sort by start time. If any meeting starts before the previous ends, return False.

$$
T(n) = O(n \log n), \quad S(n) = O(1)
$$

### Code

```python
def canAttendMeetings(intervals: list[list[int]]) -> bool:
    intervals.sort()
    for i in range(1, len(intervals)):
        if intervals[i][0] < intervals[i - 1][1]:
            return False
    return True
```

```go
/**
 * Definition of Interval:
 * type Interval struct {
 *     Start, End int
 * }
 */

/**
 * @param intervals: an array of meeting time intervals
 * @return: if a person could attend all meetings
 */

import "sort"

func CanAttendMeetings(intervals []*Interval) bool {
	// Write your code here
	sort.Slice(intervals, func(i, j int) bool {
		return intervals[i].Start < intervals[j].Start
	})

	for i := 1; i < len(intervals); i++ {
		if intervals[i].Start < intervals[i - 1].End {
			return false
		}
	}
	return true
}
```

```rust
impl Solution {
    pub fn can_attend_meetings(mut intervals: Vec<Vec<i32>>) -> bool {
        intervals.sort_by_key(|i| i[0]);
        for i in 1..intervals.len() {
            if intervals[i][0] < intervals[i - 1][1] {
                return false;
            }
        }
        true
    }
}
```

```rust
impl Solution {
    pub fn can_attend_meetings(mut intervals: Vec<Vec<i32>>) -> bool {
        intervals.sort_by_key(|i| i[0]);
        for i in 1..intervals.len() {
            if intervals[i][0] < intervals[i - 1][1] {
                return false;
            }
        }
        true
    }
}
```

```typescript
function canAttendMeetings(intervals: number[][]): boolean {
    intervals.sort((a, b) => a[0] - b[0]);
    for (let i = 1; i < intervals.length; i++) {
        if (intervals[i][0] < intervals[i - 1][1]) {
            return false;
        }
    }
    return true;
}
```

```typescript
function canAttendMeetings(intervals: number[][]): boolean {
    intervals.sort((a, b) => a[0] - b[0]);
    for (let i = 1; i < intervals.length; i++) {
        if (intervals[i][0] < intervals[i - 1][1]) {
            return false;
        }
    }
    return true;
}
```

---

## 134. Meeting Rooms II — Leetcode 253

Find the minimum number of conference rooms required.

**Two-pointer sweep.** Sort start and end times separately. Compare pointers: increment on start (new meeting), decrement on end (meeting over). Track max count.

$$
T(n) = O(n \log n), \quad S(n) = O(n)
$$

### Code

```python
def minMeetingRooms(intervals: list[list[int]]) -> int:
    starts = sorted(i[0] for i in intervals)
    ends = sorted(i[1] for i in intervals)
    s = e = count = result = 0
    while s < len(intervals):
        if starts[s] < ends[e]:
            count += 1
            s += 1
        else:
            count -= 1
            e += 1
        result = max(result, count)
    return result
```

```go
import "sort"

func minMeetingRooms(intervals [][]int) int {
	starts := make([]int, len(intervals))
	ends := make([]int, len(intervals))

	for i, it := range intervals {
		starts[i] = it[0]
		ends[i] = it[1]
	}

	sort.Ints(starts)
	sort.Ints(ends)

	res, count := 0, 0
	s, e := 0, 0

	for s < len(intervals) {
		if starts[s] < ends[e] {
			s++
			count++
		} else {
			e++
			count--
		}
		if count > res {
			res = count
		}
	}

	return res
}
```

```rust
impl Solution {
    pub fn can_attend_meetings(mut intervals: Vec<Vec<i32>>) -> bool {
        intervals.sort_by_key(|i| i[0]);
        for i in 1..intervals.len() {
            if intervals[i][0] < intervals[i - 1][1] {
                return false;
            }
        }
        true
    }
}
```

```rust
// Interval is a struct with fields `start:i32` & `end:i32`
pub fn can_attend_meetings(intervals: Vec<Interval>) -> bool {
    let mut intervals = intervals;
    intervals.sort_unstable_by(|a, b| a.start.cmp(&b.start));

    for i in 0..intervals.len() - 1 {
        if intervals[i].end > intervals[i + 1].start {
            return false;
        }
    }

    true
}
```

```typescript
function minMeetingRooms(intervals: number[][]): number {
    const starts = intervals.map(i => i[0]).sort((a, b) => a - b);
    const ends = intervals.map(i => i[1]).sort((a, b) => a - b);

    let res = 0;
    let count = 0;
    let s = 0;
    let e = 0;

    while (s < intervals.length) {
        if (starts[s] < ends[e]) {
            s++;
            count++;
        } else {
            e++;
            count--;
        }
        res = Math.max(res, count);
    }

    return res;
}
```

```typescript
function canAttendMeetings(intervals: number[][]): boolean {
    intervals.sort((a, b) => a[0] - b[0]);
    for (let i = 1; i < intervals.length; i++) {
        if (intervals[i][0] < intervals[i - 1][1]) {
            return false;
        }
    }
    return true;
}
```

---

## 135. Minimum Interval to Include Each Query — Leetcode 1851

Given intervals and queries, for each query return the size of the smallest interval containing it, or -1 if none.

**Min-heap + sweep line.** Sort intervals by left, queries by value. For each query, add all intervals where left <= query to min-heap keyed by (size, right). Pop intervals where right < query. Top of heap is answer.

$$
T(n) = O(n \log n + q \log q), \quad S(n) = O(n + q)
$$

### Code

```python
import heapq

def minInterval(intervals: list[list[int]], queries: list[int]) -> list[int]:
    intervals.sort()
    sorted_q = sorted((q, i) for i, q in enumerate(queries))
    result = [-1] * len(queries)
    heap = []
    i = 0
    for q, qi in sorted_q:
        while i < len(intervals) and intervals[i][0] <= q:
            l, r = intervals[i]
            heapq.heappush(heap, (r - l + 1, r))
            i += 1
        while heap and heap[0][1] < q:
            heapq.heappop(heap)
        if heap:
            result[qi] = heap[0][0]
    return result
```

```go
import (
	"container/heap"
	"sort"
)

type Item struct {
	length int
	end    int
}

type MinHeap []Item

func (h MinHeap) Len() int           { return len(h) }
func (h MinHeap) Less(i, j int) bool { return h[i].length < h[j].length }
func (h MinHeap) Swap(i, j int)      { h[i], h[j] = h[j], h[i] }
func (h *MinHeap) Push(x interface{}) { *h = append(*h, x.(Item)) }
func (h *MinHeap) Pop() interface{} {
	old := *h
	n := len(old)
	x := old[n-1]
	*h = old[0 : n-1]
	return x
}

func minInterval(intervals [][]int, queries []int) []int {
	sort.Slice(intervals, func(i, j int) bool {
		return intervals[i][0] < intervals[j][0]
	})

	qWithIdx := make([][2]int, len(queries))
	for i, q := range queries {
		qWithIdx[i] = [2]int{q, i}
	}
	sort.Slice(qWithIdx, func(i, j int) bool {
		return qWithIdx[i][0] < qWithIdx[j][0]
	})

	res := make([]int, len(queries))
	for i := range res {
		res[i] = -1
	}

	h := &MinHeap{}
	heap.Init(h)
	i := 0

	for _, q := range qWithIdx {
		qVal, qIdx := q[0], q[1]

		for i < len(intervals) && intervals[i][0] <= qVal {
			l, r := intervals[i][0], intervals[i][1]
			heap.Push(h, Item{length: r - l + 1, end: r})
			i++
		}

		for h.Len() > 0 && (*h)[0].end < qVal {
			heap.Pop(h)
		}

		if h.Len() > 0 {
			res[qIdx] = (*h)[0].length
		}
	}

	return res
}
```

```go
import (
	"container/heap"
	"sort"
)

type Item struct {
	length int
	end    int
}

type MinHeap []Item

func (h MinHeap) Len() int           { return len(h) }
func (h MinHeap) Less(i, j int) bool { return h[i].length < h[j].length }
func (h MinHeap) Swap(i, j int)      { h[i], h[j] = h[j], h[i] }
func (h *MinHeap) Push(x interface{}) { *h = append(*h, x.(Item)) }
func (h *MinHeap) Pop() interface{} {
	old := *h
	n := len(old)
	x := old[n-1]
	*h = old[0 : n-1]
	return x
}

func minInterval(intervals [][]int, queries []int) []int {
	sort.Slice(intervals, func(i, j int) bool {
		return intervals[i][0] < intervals[j][0]
	})

	qWithIdx := make([][2]int, len(queries))
	for i, q := range queries {
		qWithIdx[i] = [2]int{q, i}
	}
	sort.Slice(qWithIdx, func(i, j int) bool {
		return qWithIdx[i][0] < qWithIdx[j][0]
	})

	res := make([]int, len(queries))
	for i := range res {
		res[i] = -1
	}

	h := &MinHeap{}
	heap.Init(h)
	i := 0

	for _, q := range qWithIdx {
		qVal, qIdx := q[0], q[1]

		for i < len(intervals) && intervals[i][0] <= qVal {
			l, r := intervals[i][0], intervals[i][1]
			heap.Push(h, Item{length: r - l + 1, end: r})
			i++
		}

		for h.Len() > 0 && (*h)[0].end < qVal {
			heap.Pop(h)
		}

		if h.Len() > 0 {
			res[qIdx] = (*h)[0].length
		}
	}

	return res
}
```

```rust
use std::collections::BinaryHeap;
use std::cmp::Reverse;

impl Solution {
    pub fn min_interval(mut intervals: Vec<Vec<i32>>, queries: Vec<i32>) -> Vec<i32> {
        intervals.sort_by_key(|i| i[0]);
        let mut q_with_idx: Vec<(i32, usize)> = queries.into_iter().enumerate().map(|(i, q)| (q, i)).collect();
        q_with_idx.sort_by_key(|&(q, _)| q);

        let mut res = vec![-1; q_with_idx.len()];
        let mut heap = BinaryHeap::new();
        let mut i = 0;

        for (q_val, q_idx) in q_with_idx {
            while i < intervals.len() && intervals[i][0] <= q_val {
                let l = intervals[i][0];
                let r = intervals[i][1];
                heap.push(Reverse((r - l + 1, r)));
                i += 1;
            }

            while let Some(&Reverse((_, end))) = heap.peek() {
                if end < q_val {
                    heap.pop();
                } else {
                    break;
                }
            }

            if let Some(&Reverse((length, _))) = heap.peek() {
                res[q_idx] = length;
            }
        }

        res
    }
}
```

```rust
use std::collections::BinaryHeap;
use std::cmp::Reverse;

impl Solution {
    pub fn min_interval(mut intervals: Vec<Vec<i32>>, queries: Vec<i32>) -> Vec<i32> {
        intervals.sort_by_key(|i| i[0]);
        let mut q_with_idx: Vec<(i32, usize)> = queries.into_iter().enumerate().map(|(i, q)| (q, i)).collect();
        q_with_idx.sort_by_key(|&(q, _)| q);

        let mut res = vec![-1; q_with_idx.len()];
        let mut heap = BinaryHeap::new();
        let mut i = 0;

        for (q_val, q_idx) in q_with_idx {
            while i < intervals.len() && intervals[i][0] <= q_val {
                let l = intervals[i][0];
                let r = intervals[i][1];
                heap.push(Reverse((r - l + 1, r)));
                i += 1;
            }

            while let Some(&Reverse((_, end))) = heap.peek() {
                if end < q_val {
                    heap.pop();
                } else {
                    break;
                }
            }

            if let Some(&Reverse((length, _))) = heap.peek() {
                res[q_idx] = length;
            }
        }

        res
    }
}
```

```typescript
function minInterval(intervals: number[][], queries: number[]): number[] {
    intervals.sort((a, b) => a[0] - b[0]);
    const qWithIdx = queries.map((q, i) => [q, i]).sort((a, b) => a[0] - b[0]);

    const res = new Array(queries.length).fill(-1);
    const minHeap: Array<[number, number]> = [];

    let i = 0;
    for (const [qVal, qIdx] of qWithIdx) {
        while (i < intervals.length && intervals[i][0] <= qVal) {
            const [l, r] = intervals[i];
            const length = r - l + 1;
            let inserted = false;
            for (let j = 0; j < minHeap.length; j++) {
                if (length < minHeap[j][0]) {
                    minHeap.splice(j, 0, [length, r]);
                    inserted = true;
                    break;
                }
            }
            if (!inserted) minHeap.push([length, r]);
            i++;
        }

        while (minHeap.length > 0 && minHeap[0][1] < qVal) {
            minHeap.shift();
        }

        if (minHeap.length > 0) {
            res[qIdx] = minHeap[0][0];
        }
    }

    return res;
}
```

```typescript
function minInterval(intervals: number[][], queries: number[]): number[] {
    intervals.sort((a, b) => a[0] - b[0]);
    const qWithIdx = queries.map((q, i) => [q, i]).sort((a, b) => a[0] - b[0]);

    const res = new Array(queries.length).fill(-1);
    const minHeap: Array<[number, number]> = [];

    let i = 0;
    for (const [qVal, qIdx] of qWithIdx) {
        while (i < intervals.length && intervals[i][0] <= qVal) {
            const [l, r] = intervals[i];
            const length = r - l + 1;
            let inserted = false;
            for (let j = 0; j < minHeap.length; j++) {
                if (length < minHeap[j][0]) {
                    minHeap.splice(j, 0, [length, r]);
                    inserted = true;
                    break;
                }
            }
            if (!inserted) minHeap.push([length, r]);
            i++;
        }

        while (minHeap.length > 0 && minHeap[0][1] < qVal) {
            minHeap.shift();
        }

        if (minHeap.length > 0) {
            res[qIdx] = minHeap[0][0];
        }
    }

    return res;
}
```

---

## 136. Rotate Image — Leetcode 48

Rotate an n x n matrix 90 degrees clockwise in-place.

**Transpose + reverse.** Transpose the matrix (swap matrix[i][j] with matrix[j][i]), then reverse each row.

$$
T(n) = O(n^2), \quad S(n) = O(1)
$$

### Code

```python
def rotate(matrix: list[list[int]]) -> None:
    n = len(matrix)
    for i in range(n):
        for j in range(i + 1, n):
            matrix[i][j], matrix[j][i] = matrix[j][i], matrix[i][j]
    for row in matrix:
        row.reverse()
```

```go
func rotate(matrix [][]int)  {
    left, right := 0, len(matrix) - 1
    for left < right {
        for i := 0; i < right - left; i++ {
            top, bottom := left, right
            
            // save the topleft
            topLeft := matrix[top][left + i]

            // move bottom left into top left
            matrix[top][left + i] = matrix[bottom - i][left]

            // move bottom right into bottom left
            matrix[bottom - i][left] = matrix[bottom][right - i]

            // move top right into bottom right
            matrix[bottom][right - i] = matrix[top + i][right]

            // move top left into top right
            matrix[top + i][right] = topLeft
        }
        right -= 1
        left += 1
    }
}
```

```rust
impl Solution {
    pub fn rotate(matrix: &mut [Vec<i32>]) {
        matrix.reverse();
        let len = matrix.len();
        for i in 0..len { 
            for j in i..len  { 
                let x = matrix[i][j];
                let y = matrix[j][i];
                matrix[j][i] = x;
                matrix[i][j] = y;
            }
        }
    }
}
```

```typescript
function rotate(matrix: number[][]): void {
    let l = 0;
    let r = matrix.length - 1;

    while (l < r) {
        for (let i = 0; i < r - l; i++) {
            let top = l;
            let bottom = r;

            let topLeft = matrix[top][l + i];

            matrix[top][l + i] = matrix[bottom - i][l];
            matrix[bottom - i][l] = matrix[bottom][r - i];
            matrix[bottom][r - i] = matrix[top + i][r];
            matrix[top + i][r] = topLeft;
        }
        r -= 1;
        l += 1;
    }
}
```

---

## 137. Spiral Matrix — Leetcode 54

Return all elements of a matrix in spiral order.

**Four boundaries.** Maintain top, bottom, left, right pointers. Traverse right, down, left, up, shrinking boundaries after each pass.

$$
T(n) = O(mn), \quad S(n) = O(1)
$$

### Code

```python
def spiralOrder(matrix: list[list[int]]) -> list[int]:
    result = []
    left, right = 0, len(matrix[0])
    top, bottom = 0, len(matrix)
    while left < right and top < bottom:
        for i in range(left, right):
            result.append(matrix[top][i])
        top += 1
        for i in range(top, bottom):
            result.append(matrix[i][right - 1])
        right -= 1
        if top < bottom:
            for i in range(right - 1, left - 1, -1):
                result.append(matrix[bottom - 1][i])
            bottom -= 1
        if left < right:
            for i in range(bottom - 1, top - 1, -1):
                result.append(matrix[i][left])
            left += 1
    return result
```

```go
var visited = 200 // -100 <= matrix[i][j] <= 100

func spiralOrder(matrix [][]int) []int {
	n, m := len(matrix[0]), len(matrix)
	x, y, dx, dy := 0, 0, 1, 0
	ans := make([]int, 0)
	for i := 0; i < m*n; i++ {
		if !(0 <= x+dx && x+dx < n) || !(0 <= y+dy && y+dy < m) || matrix[y+dy][x+dx] == visited {
			dx, dy = -dy, dx
		}
		ans = append(ans, matrix[y][x])
		matrix[y][x] = visited
		x, y = x+dx, y+dy
	}
	return ans
}
```

```rust
impl Solution {
    pub fn spiral_order(matrix: Vec<Vec<i32>>) -> Vec<i32> {
        let mut res = Vec::new();
        if matrix.is_empty() || matrix[0].is_empty() {
            return res;
        }

        let mut left = 0;
        let mut right = matrix[0].len() as i32 - 1;
        let mut top = 0;
        let mut bottom = matrix.len() as i32 - 1;

        while left <= right && top <= bottom {
            for i in left..=right {
                res.push(matrix[top as usize][i as usize]);
            }
            top += 1;

            for i in top..=bottom {
                res.push(matrix[i as usize][right as usize]);
            }
            right -= 1;

            if top <= bottom {
                for i in (left..=right).rev() {
                    res.push(matrix[bottom as usize][i as usize]);
                }
                bottom -= 1;
            }

            if left <= right {
                for i in (top..=bottom).rev() {
                    res.push(matrix[i as usize][left as usize]);
                }
                left += 1;
            }
        }

        res
    }
}
```

```rust
impl Solution {
    pub fn spiral_order(matrix: Vec<Vec<i32>>) -> Vec<i32> {
        let mut res = Vec::new();
        if matrix.is_empty() || matrix[0].is_empty() {
            return res;
        }

        let mut left = 0;
        let mut right = matrix[0].len() as i32 - 1;
        let mut top = 0;
        let mut bottom = matrix.len() as i32 - 1;

        while left <= right && top <= bottom {
            for i in left..=right {
                res.push(matrix[top as usize][i as usize]);
            }
            top += 1;

            for i in top..=bottom {
                res.push(matrix[i as usize][right as usize]);
            }
            right -= 1;

            if top <= bottom {
                for i in (left..=right).rev() {
                    res.push(matrix[bottom as usize][i as usize]);
                }
                bottom -= 1;
            }

            if left <= right {
                for i in (top..=bottom).rev() {
                    res.push(matrix[i as usize][left as usize]);
                }
                left += 1;
            }
        }

        res
    }
}
```

```typescript
function spiralOrder(matrix: number[][]): number[] {
    const res: number[] = [];
    let left = 0;
    let right = matrix[0].length;
    let top = 0;
    let bottom = matrix.length;

    while (left < right && top < bottom) {
        // get every i in the top row
        for (let i = left; i < right; i++) {
            res.push(matrix[top][i]);
        }
        top += 1;

        // get every i in the right column
        for (let i = top; i < bottom; i++) {
            res.push(matrix[i][right - 1]);
        }
        right -= 1;

        if (!(left < right && top < bottom)) {
            break;
        }

        // get ever i in the bottom row
        for (let i = right - 1; i > left - 1; i--) {
            res.push(matrix[bottom - 1][i]);
        }
        bottom -= 1;

        // get evet i in the left column
        for (let i = bottom - 1; i > top - 1; i--) {
            res.push(matrix[i][left]);
        }
        left += 1;
    }

    return res;
}
```

---

## 138. Set Matrix Zeroes — Leetcode 73

If an element is 0, set its entire row and column to 0. Do it in-place.

**First row/col as markers.** Use first row and first column to track which rows/cols need zeroing. Use one extra variable for the first row.

$$
T(n) = O(mn), \quad S(n) = O(1)
$$

### Code

```python
def setZeroes(matrix: list[list[int]]) -> None:
    m, n = len(matrix), len(matrix[0])
    first_row_zero = False
    for j in range(n):
        if matrix[0][j] == 0:
            first_row_zero = True
    for i in range(1, m):
        for j in range(n):
            if matrix[i][j] == 0:
                matrix[0][j] = 0
                matrix[i][0] = 0
    for i in range(1, m):
        for j in range(n):
            if matrix[0][j] == 0 or matrix[i][0] == 0:
                matrix[i][j] = 0
    if first_row_zero:
        for j in range(n):
            matrix[0][j] = 0
```

```go
func setZeroes(matrix [][]int) {
	m, n := len(matrix), len(matrix[0])
	isCol := false

	for i := 0; i < m; i++ {
		if matrix[i][0] == 0 {
			isCol = true
		}

		for j := 1; j < n; j++ {
			if matrix[i][j] == 0 {
				matrix[i][0] = 0
				matrix[0][j] = 0
			}
		}
	}

	for i := 1; i < m; i++ {
		for j := 1; j < n; j++ {
			if matrix[i][0] == 0 || matrix[0][j] == 0 {
				matrix[i][j] = 0
			}
		}
	}

	if matrix[0][0] == 0 {
		for j := 0; j < n; j++ {
			matrix[0][j] = 0
		}
	}

	if isCol {
		for i := 0; i < m; i++ {
			matrix[i][0] = 0
		}
	}
}
```

```rust
impl Solution {
    pub fn set_zeroes(matrix: &mut Vec<Vec<i32>>) {
        let rows = matrix.len();
        let cols = matrix[0].len();
        let mut row_zero = false;

        for r in 0..rows {
            for c in 0..cols {
                if matrix[r][c] == 0 {
                    matrix[0][c] = 0;
                    if r > 0 {
                        matrix[r][0] = 0;
                    } else {
                        row_zero = true;
                    }
                }
            }
        }

        for r in 1..rows {
            for c in 1..cols {
                if matrix[0][c] == 0 || matrix[r][0] == 0 {
                    matrix[r][c] = 0;
                }
            }
        }

        if matrix[0][0] == 0 {
            for r in 0..rows {
                matrix[r][0] = 0;
            }
        }

        if row_zero {
            for c in 0..cols {
                matrix[0][c] = 0;
            }
        }
    }
}
```

```rust
impl Solution {
    pub fn set_zeroes(matrix: &mut Vec<Vec<i32>>) {
        let rows = matrix.len();
        let cols = matrix[0].len();
        let mut row_zero = false;

        for r in 0..rows {
            for c in 0..cols {
                if matrix[r][c] == 0 {
                    matrix[0][c] = 0;
                    if r > 0 {
                        matrix[r][0] = 0;
                    } else {
                        row_zero = true;
                    }
                }
            }
        }

        for r in 1..rows {
            for c in 1..cols {
                if matrix[0][c] == 0 || matrix[r][0] == 0 {
                    matrix[r][c] = 0;
                }
            }
        }

        if matrix[0][0] == 0 {
            for r in 0..rows {
                matrix[r][0] = 0;
            }
        }

        if row_zero {
            for c in 0..cols {
                matrix[0][c] = 0;
            }
        }
    }
}
```

```typescript
/**
 Do not return anything, modify matrix in-place instead.
 */
function setZeroes(matrix: number[][]): void {
    let row = new Array(matrix.length);
    let col = new Array(matrix[0].length);

    for (let i = 0; i < row.length; i++) {
        for (let j = 0; j < col.length; j++) {
            if (matrix[i][j] === 0) {
                row[i] = 0;
                col[j] = 0;
            }
        }
    }

    for (let i = 0; i < row.length; i++) {
        for (let j = 0; j < col.length; j++) {
            if (row[i] == 0 || col[j] == 0) {
                matrix[i][j] = 0;
            }
        }
    }
}
```

---

## 139. Happy Number — Leetcode 202

Determine if a number is happy (repeatedly sum squares of digits until 1 or cycle).

**HashSet or Floyd's cycle.** Track visited numbers. If we reach 1, happy. If we revisit a number, not happy.

$$
T(n) = O(\log n), \quad S(n) = O(\log n)
$$

### Code

```python
def isHappy(n: int) -> bool:
    visit = set()
    while n not in visit:
        visit.add(n)
        n = sum(int(d) ** 2 for d in str(n))
    return n == 1
```

```go
func isHappy(n int) bool {
    
	total := 0
	alreadySeen := make(map[int]bool)
	for {

		// if we have seen this number
		if seen := alreadySeen[n]; seen {
			break
		}

		alreadySeen[n] = true

		// split n into its individual digits.
		strn := fmt.Sprint(n)

		// get the length
		length := len(strn)

		// compute sum of digits
		for i := 0; i < length; i++ {
			digit, _ := strconv.Atoi(string(strn[i]))
			total += (digit * digit)
		}
		if total == 1 {
			return true
		}

		// reassign n to total
		n = total
		total = 0
   }
    
return false
}
```

```rust
impl Solution {
    pub fn is_happy(mut n: i32) -> bool {
        loop {
            let mut s = 0;
            while n > 0 {
                s += (n % 10).pow(2);
                n /= 10;
            }
            match s {
                1 | 4 => break s == 1,
                _ => n = s,
            }
        }
    }
}
```

```typescript
function isHappy(n: number): boolean {
    const visit = new Set();

    while (!visit.has(n)) {
        visit.add(n);
        n = sumOfSquares(n);

        if (n == 1) return true;
    }

    return false;
}

function sumOfSquares(n: number): number {
    let output = 0;

    while (n) {
        let digit = n % 10;
        digit = digit ** 2;
        output += digit;
        n = Math.floor(n / 10);
    }

    return output;
}
```

---

## 140. Plus One — Leetcode 66

Increment a number represented as a digit array by one.

**Carry propagation.** Iterate from rightmost digit. If digit < 9, increment and return. If digit is 9, set to 0 and carry. If carry remains, prepend 1.

$$
T(n) = O(n), \quad S(n) = O(1)
$$

### Code

```python
def plusOne(digits: list[int]) -> list[int]:
    for i in range(len(digits) - 1, -1, -1):
        if digits[i] < 9:
            digits[i] += 1
            return digits
        digits[i] = 0
    return [1] + digits
```

```go
func plusOne(digits []int) []int {
    for i := len(digits) - 1; i >= 0; i-- {
        if digits[i] < 9 {
            digits[i] += 1
            return digits
        }
        digits[i] = 0
    }
    digits[0] = 1
    digits = append(digits, 0)
    return digits
}
```

```rust
impl Solution {
    pub fn plus_one(mut digits: Vec<i32>) -> Vec<i32> {
        let mut carry : u8 = 1;
        
        digits = digits
                .into_iter()
                .rev()
                .map(
                        |digit| {
                            let val : u8 = digit as u8 + carry;
                            carry = val / 10;
                            (val % 10) as i32
                    }
                )
                .collect();
        digits.reverse();

        if carry == 1 {
            digits.insert(0, 1);
        }
        digits
    }
}
```

```typescript
function plusOne(digits: number[]): number[] {
    return (BigInt(digits.join('')) + BigInt(1))
        .toString()
        .split('')
        .map((item) => Number(item));
}
```

---

## 141. Pow(x, n) — Leetcode 50

Implement power function x^n.

**Divide and conquer.** $x^n = (x^{n/2})^2$ if n even, $x \cdot x^{n-1}$ if n odd. Handle negative n by inverting result.

$$
T(n) = O(\log n), \quad S(n) = O(\log n)
$$

### Code

```python
def myPow(x: float, n: int) -> float:
    def helper(x, n):
        if x == 0:
            return 0
        if n == 0:
            return 1
        result = helper(x, n // 2)
        result = result * result
        return x * result if n % 2 else result
    result = helper(x, abs(n))
    return result if n >= 0 else 1 / result
```

```go
func myPow(x float64, n int) float64 {
	var helper func(x float64, n int) float64
	helper = func(x float64, n int) float64 {
		if x == 0 {
			return 0
		}
		if n == 0 {
			return 1
		}

		res := helper(x*x, n/2)
		if n%2 != 0 {
			return x * res
		}
		return res
	}

	res := helper(x, n)
	if n < 0 {
		return 1 / res
	}
	return res
}
```

```go
func myPow(x float64, n int) float64 {
	var helper func(x float64, n int) float64
	helper = func(x float64, n int) float64 {
		if x == 0 {
			return 0
		}
		if n == 0 {
			return 1
		}

		res := helper(x*x, n/2)
		if n%2 != 0 {
			return x * res
		}
		return res
	}

	res := helper(x, n)
	if n < 0 {
		return 1 / res
	}
	return res
}
```

```rust
impl Solution {
    pub fn my_pow(x: f64, n: i32) -> f64 {
        fn helper(x: f64, n: i32) -> f64 {
            match (x, n) {
                (0.0, _) => 0.0,
                (_, 0) => 1.0,
                _ => {
                    let res = helper(x * x, n / 2);
                    if n % 2 == 0 {
                        res
                    } else {
                        x * res
                    }
                }
            }
        }

        let res = helper(x, n.abs());

        if n >= 0 {
            res
        } else {
            1.0 / res
        }
    }
}
```

```typescript
function myPow(x: number, n: number): number {
    function helper(x: number, n: number): number {
        if (x == 0) return 0;
        if (n == 0) return 1;

        let res = helper(x * x, Math.floor(n / 2));
        return n % 2 ? x * res : res;
    }

    let res = helper(x, Math.abs(n));
    return n >= 0 ? res : 1 / res;
}
```

---

## 142. Multiply Strings — Leetcode 43

Multiply two numbers represented as strings without using big integer libraries.

**Grade-school multiplication.** Place product of digits[i1] and digits[i2] at position i1+i2. Handle carries. Result length is at most len(num1)+len(num2).

$$
T(n) = O(mn), \quad S(n) = O(m+n)
$$

### Code

```python
def multiply(num1: str, num2: str) -> str:
    if num1 == "0" or num2 == "0":
        return "0"
    m, n = len(num1), len(num2)
    result = [0] * (m + n)
    for i1 in range(m - 1, -1, -1):
        for i2 in range(n - 1, -1, -1):
            digit = int(num1[i1]) * int(num2[i2])
            p1, p2 = i1 + i2, i1 + i2 + 1
            total = digit + result[p2]
            result[p2] = total % 10
            result[p1] += total // 10
    result_str = "".join(str(d) for d in result)
    return result_str.lstrip("0")
```

```go
import "strings"

func multiply(num1 string, num2 string) string {
	if num1 == "0" || num2 == "0" {
		return "0"
	}

	res := make([]int, len(num1)+len(num2))

	for i := len(num1) - 1; i >= 0; i-- {
		n1 := int(num1[i] - '0')
		for j := len(num2) - 1; j >= 0; j-- {
			n2 := int(num2[j] - '0')
			sum := n1*n2 + res[i+j+1]
			res[i+j+1] = sum % 10
			res[i+j] += sum / 10
		}
	}

	sb := strings.Builder{}
	start := 0
	for start < len(res) && res[start] == 0 {
		start++
	}
	for i := start; i < len(res); i++ {
		sb.WriteByte(byte(res[i] + '0'))
	}

	return sb.String()
}
```

```go
import "strings"

func multiply(num1 string, num2 string) string {
	if num1 == "0" || num2 == "0" {
		return "0"
	}

	res := make([]int, len(num1)+len(num2))

	for i := len(num1) - 1; i >= 0; i-- {
		n1 := int(num1[i] - '0')
		for j := len(num2) - 1; j >= 0; j-- {
			n2 := int(num2[j] - '0')
			sum := n1*n2 + res[i+j+1]
			res[i+j+1] = sum % 10
			res[i+j] += sum / 10
		}
	}

	sb := strings.Builder{}
	start := 0
	for start < len(res) && res[start] == 0 {
		start++
	}
	for i := start; i < len(res); i++ {
		sb.WriteByte(byte(res[i] + '0'))
	}

	return sb.String()
}
```

```rust
impl Solution {
    pub fn multiply(num1: String, num2: String) -> String {
        if num1 == "0" || num2 == "0" {
            return String::from('0');
        }

        let n1 = num1.chars().rev().collect::<String>();
        let n2 = num2.chars().rev().collect::<String>();
        let mut res = vec![0; n1.len() + n2.len()];
        for (i1, c1) in n1.chars().enumerate() {
            for (i2, c2) in n2.chars().enumerate() {
                let digit = (c1.to_digit(10).unwrap_or(0) * c2.to_digit(10).unwrap_or(0));
                res[i1 + i2] += digit;
                res[i1 + i2 + 1] += res[i1 + i2] / 10;
                res[i1 + i2] %= 10;
            }
        }

        while let Some(&0) = res.last() {
            res.pop();
        }

        res.into_iter()
            .rev()
            .map(|digit| char::from_digit(digit as u32, 10).unwrap())
            .collect()
    }
}
```

```typescript
function multiply(num1: string, num2: string): string {
    if (num1 === '0' || num2 === '0') {
        return '0';
    }

    let maxLength: number = num1.length + num2.length;
    let result: Array<number> = Array(maxLength).fill(0);
    for (let i = num2.length - 1; i >= 0; i--) {
        let idx = maxLength - (num2.length - i);

        for (let j = num1.length - 1; j >= 0; j--) {
            const product =
                result[idx] +
                parseInt(num1.charAt(j)) * parseInt(num2.charAt(i));
            result[idx] = Math.floor(product % 10);
            result[idx - 1] = Math.floor(product / 10) + result[idx - 1];
            idx--;
        }
    }
    if (result[0] === 0) return result.slice(1).join('');
    else return result.join('');
}
```

---

## 143. Detect Squares — Leetcode 2013

Design a data structure to add points and count squares formed with a query point.

**HashMap + diagonal check.** Store point counts in a hashmap. For each query, iterate stored points as diagonal candidates. Check if the other two corners exist using O(1) lookups.

$$
T(n) = O(n) \text{ per query}, \quad S(n) = O(n)
$$

### Code

```python
from collections import defaultdict

class DetectSquares:
    def __init__(self):
        self.points = []
        self.count = defaultdict(int)
    def add(self, point: list[int]) -> None:
        self.points.append(point)
        self.count[(point[0], point[1])] += 1
    def count(self, point: list[int]) -> int:
        result = 0
        px, py = point
        for x, y in self.points:
            if abs(x - px) != abs(y - py) or x == px or y == py:
                continue
            result += self.count[(x, py)] * self.count[(px, y)]
        return result
```

```go
type DetectSquares struct {
	pts map[[2]int]int
}

func Constructor() DetectSquares {
	return DetectSquares{
		pts: make(map[[2]int]int),
	}
}

func (this *DetectSquares) Add(point []int) {
	p := [2]int{point[0], point[1]}
	this.pts[p]++
}

func (this *DetectSquares) Count(point []int) int {
	px, py := point[0], point[1]
	res := 0

	for p, count := range this.pts {
		x, y := p[0], p[1]
		if (abs(py-y) != abs(px-x)) || px == x || py == y {
			continue
		}
		res += count * this.pts[[2]int{x, py}] * this.pts[[2]int{px, y}]
	}

	return res
}

func abs(a int) int {
	if a < 0 {
		return -a
	}
	return a
}
```

```go
type DetectSquares struct {
	pts map[[2]int]int
}

func Constructor() DetectSquares {
	return DetectSquares{
		pts: make(map[[2]int]int),
	}
}

func (this *DetectSquares) Add(point []int) {
	p := [2]int{point[0], point[1]}
	this.pts[p]++
}

func (this *DetectSquares) Count(point []int) int {
	px, py := point[0], point[1]
	res := 0

	for p, count := range this.pts {
		x, y := p[0], p[1]
		if (abs(py-y) != abs(px-x)) || px == x || py == y {
			continue
		}
		res += count * this.pts[[2]int{x, py}] * this.pts[[2]int{px, y}]
	}

	return res
}

func abs(a int) int {
	if a < 0 {
		return -a
	}
	return a
}
```

```rust
use std::collections::HashMap;

struct DetectSquares {
    points: Vec<(i32, i32)>,
    counts: HashMap<(i32, i32), i32>
}

impl DetectSquares {

    fn new() -> Self {
        Self {
            points: vec![],
            counts: HashMap::new()
        }
    }
    
    fn add(&mut self, point: Vec<i32>) {
        let p = (point[0], point[1]);
        self.points.push(p);
        *self.counts.entry(p).or_default() += 1;
    }
    
    fn count(&self, point: Vec<i32>) -> i32 {
        let mut res = 0;
        let (px, py) = (point[0], point[1]);
        for (x, y) in self.points.iter() {
            if (py - y).abs() != (px - x).abs() || *x == px || *y == py {
                continue;
            }
            res += self.counts.get(&(*x, py)).unwrap_or(&0) * self.counts.get(&(px,*y)).unwrap_or(&0);
        }

        res
    }
}
```

```typescript
class DetectSquares {
    private pts: Map<string, number>;
    private ptList: Array<[number, number]>;

    constructor() {
        this.pts = new Map();
        this.ptList = [];
    }

    add(point: number[]): void {
        const key = `${point[0]},${point[1]}`;
        this.pts.set(key, (this.pts.get(key) || 0) + 1);
        this.ptList.push([point[0], point[1]]);
    }

    count(point: number[]): number {
        const [px, py] = point;
        let res = 0;

        for (const [x, y] of this.ptList) {
            if (Math.abs(py - y) !== Math.abs(px - x) || px === x || py === y) {
                continue;
            }
            const p1 = this.pts.get(`${x},${py}`) || 0;
            const p2 = this.pts.get(`${px},${y}`) || 0;
            res += p1 * p2;
        }

        return res;
    }
}
```

```typescript
class DetectSquares {
    private pts: Map<string, number>;
    private ptList: Array<[number, number]>;

    constructor() {
        this.pts = new Map();
        this.ptList = [];
    }

    add(point: number[]): void {
        const key = `${point[0]},${point[1]}`;
        this.pts.set(key, (this.pts.get(key) || 0) + 1);
        this.ptList.push([point[0], point[1]]);
    }

    count(point: number[]): number {
        const [px, py] = point;
        let res = 0;

        for (const [x, y] of this.ptList) {
            if (Math.abs(py - y) !== Math.abs(px - x) || px === x || py === y) {
                continue;
            }
            const p1 = this.pts.get(`${x},${py}`) || 0;
            const p2 = this.pts.get(`${px},${y}`) || 0;
            res += p1 * p2;
        }

        return res;
    }
}
```

---

## 144. Single Number — Leetcode 136

Find the element that appears only once in an array where all others appear twice.

**XOR all.** XOR cancels duplicates: $a \oplus a = 0$, $a \oplus 0 = a$. Result is the single number.

$$
T(n) = O(n), \quad S(n) = O(1)
$$

### Code

```python
def singleNumber(nums: list[int]) -> int:
    result = 0
    for n in nums:
        result ^= n
    return result
```

```go
func singleNumber(nums []int) int {
	res := 0

	for _, num := range nums {
		res ^= num
	}

	return res
}
```

```rust
impl Solution {
    pub fn single_number(nums: Vec<i32>) -> i32 {
        let mut res = 0;
        for n in nums {
            res ^= n;
        }
        res
    }
}
```

```typescript
function singleNumber(nums: number[]): number {
    let res = 0;

    for (let i = 0; i < nums.length; i++) {
        res = nums[i] ^ res;
    }

    return res;
}
```

---

## 145. Number of 1 Bits — Leetcode 191

Count the number of 1-bits in the binary representation of an unsigned integer.

**Mod/shift or n & (n-1).** Solution 1: mod 2 + right shift. Solution 2: $n \& (n-1)$ clears the rightmost 1-bit, runs only as many times as there are 1-bits.

$$
T(n) = O(1), \quad S(n) = O(1)
$$

### Code

```python
def hammingWeight(n: int) -> int:
    result = 0
    while n:
        result += n % 2
        n = n >> 1
    return result
```

```go
func hammingWeight(num uint32) int {
    res := 0
    for num > 0 {
        num &= num - 1
        res += 1
    }
    return res
}
```

```rust
impl Solution {
    pub fn hammingWeight(mut n: u32) -> i32 {
        let mut count = 0;

        while n > 0 {
            n = n & (n - 1);
            count += 1;
        }

        count
    }
}
```

```typescript
function hammingWeight(n: number): number {
    let base2 = n.toString(2).split('');
    let count = 0;

    base2.forEach((item) => {
        if (item === '1') {
            count += 1;
        }
    });

    return count;
}
```

---

## 146. Counting Bits — Leetcode 338

Given n, return an array where ans[i] is the number of 1-bits in binary representation of i.

**DP with offset.** $dp[i] = 1 + dp[i - \text{offset}]$ where offset is the highest power of 2 less than or equal to i.

$$
T(n) = O(n), \quad S(n) = O(n)
$$

### Code

```python
def countBits(n: int) -> list[int]:
    dp = [0] * (n + 1)
    offset = 1
    for i in range(1, n + 1):
        if offset * 2 == i:
            offset = i
        dp[i] = 1 + dp[i - offset]
    return dp
```

```go
func countBits(n int) []int {
    dp := make([]int, n + 1)
    offset := 1
    
    for i := 1; i <= n; i++ {
        if offset * 2 == i {
            offset = i
        }
        dp[i] = 1 + dp[i - offset]
    }
    return dp
}
```

```rust
impl Solution {
    pub fn count_bits(n: i32) -> Vec<i32> {
        let mut ans = Vec::new();

        for i in 0..=n {
            ans.push(set_bits(i));
        }

        ans
    }
}

pub fn set_bits(mut n: i32) -> i32 {
    let mut count = 0;

    while n > 0 {
        n = n & (n - 1);
        count += 1;
    }

    count
}

```

```typescript
function countBits(n: number): number[] {
    const ans: number[] = [];

    for (let i = 0; i < n + 1; i++) {
        ans.push(hammingWeight(i));
    }

    return ans;
}

function hammingWeight(n: number): number {
    let base2 = n.toString(2).split('');
    let count = 0;

    base2.forEach((item) => {
        if (item === '1') {
            count += 1;
        }
    });

    return count;
}
```

---

## 147. Reverse Bits — Leetcode 190

Reverse the bits of a 32-bit unsigned integer.

**Bit-by-bit.** Extract each bit from n using AND with 1, place it in the reversed position using OR and left shift.

$$
T(n) = O(1), \quad S(n) = O(1)
$$

### Code

```python
def reverseBits(n: int) -> int:
    result = 0
    for i in range(32):
        bit = (n >> i) & 1
        result = result | (bit << (31 - i))
    return result
```

```go
func reverseBits(num uint32) uint32 {
    var res uint32 = 0
    for i := 0; i < 32; i++ {
        bit := (num >> i) & 1
        res = res | (bit << (31 - i))
    }
    return res
}
```

```rust
impl Solution {
    pub fn reverse_bits(mut x: u32) -> u32 {
        (0..32).fold(0, |mut res, _| {
            res = (res << 1) | (x & 1);
            x >>= 1;
            res
        })
    }
}
```

```typescript
function reverseBits(n: number): number {
    let result = 0b0;

    for (let i = 0; i < 32; i++) {
        const bit = n & 0b1;
        result <<= 1;
        result |= bit;
        n >>= 1;
    }
    return result >>> 0;
}
```

---

## 148. Missing Number — Leetcode 268

Given an array of n distinct numbers in range [0, n], find the missing number.

**XOR or Gauss sum.** XOR: xor all indices and all values, duplicates cancel. Sum: expected sum minus actual sum.

$$
T(n) = O(n), \quad S(n) = O(1)
$$

### Code

```python
def missingNumber(nums: list[int]) -> int:
    result = len(nums)
    for i, n in enumerate(nums):
        result ^= i ^ n
    return result
```

```go
func missingNumber(nums []int) int {
    res := len(nums)
    
    for i := 0; i < len(nums); i++ {
        res += i - nums[i]
    }
    return res
}
```

```rust
impl Solution {
    pub fn missing_number(nums: Vec<i32>) -> i32 {
        let length = nums.len() as i32;
        let mut ans = length;
        for i in 0..length {
            ans ^= i ^ nums[i as usize];
        }
        ans
    }
}
```

```typescript
function missingNumber(nums: number[]): number {
    let sum: number = 0;
    let total: number = (nums.length * (nums.length + 1)) / 2;
    for (let i = 0; i < nums.length; i++) {
        sum += nums[i];
    }
    return total - sum;
}
```

---

## 149. Sum of Two Integers — Leetcode 371

Return the sum of two integers without using + or - operators.

**XOR + AND carry.** XOR gives sum without carry. AND + left shift gives carry. Repeat until carry is 0.

$$
T(n) = O(1), \quad S(n) = O(1)
$$

### Code

```python
def getSum(a: int, b: int) -> int:
    MASK = 0xFFFFFFFF
    while b != 0:
        carry = (a & b) << 1
        a = (a ^ b) & MASK
        b = carry & MASK
    return a if a <= 0x7FFFFFFF else ~(a ^ MASK)
```

```go
func getSum(a int, b int) int {
    for b != 0 {
        temp := (a & b) << 1
        a = (a ^ b)
        b = temp 
    }
    return a
}
```

```rust
impl Solution {
    pub fn get_sum(a: i32, b: i32) -> i32 {
        fn recurse(a: i32, b: i32) -> i32 {
            if (a & b) << 1 == 0 {
                return a ^ b;
            }

            recurse(a ^ b, (a & b) << 1)
        }

        recurse(a, b)
    }
}
```

```typescript
function getSum(a: number, b: number): number {
    let res = a;
    let secondInt = b;

    while (secondInt != 0) {
        let temp = (res & secondInt) << 1;
        res ^= secondInt;
        secondInt = temp;
    }
    return res;
}
```

---

## 150. Reverse Integer — Leetcode 7

Reverse digits of a signed 32-bit integer. Return 0 if overflow.

**Mod 10 + overflow check.** Extract digits with mod 10, build reversed number. Check overflow before each multiplication.

$$
T(n) = O(\log x), \quad S(n) = O(1)
$$

### Code

```python
def reverse(x: int) -> int:
    MIN, MAX = -2**31, 2**31 - 1
    result = 0
    while x != 0:
        digit = int(str(x % 10)) if x > 0 else -int(str(-x % 10))
        x = int(x / 10)
        if result > MAX // 10 or (result == MAX // 10 and digit > 7):
            return 0
        if result < MIN // 10 or (result == MIN // 10 and digit < -8):
            return 0
        result = result * 10 + digit
    return result
```

```go
func reverse(x int) int {
	negative := x < 0
	num := 0

	if negative {
		x = -x
	}

	for x > 0 {
		if math.MaxInt32/10 < num {
			return 0
		}

		num = 10*num + x%10
		x /= 10
	}

	if negative {
		return -num
	}

	return num
}
```

```rust
use std::i32::{MAX, MIN};

impl Solution {
    pub fn reverse(x: i32) -> i32 {
        let mut res = 0;
        let mut x = x;
        while x != 0 {
            let digit = x % 10;
            x /= 10;

            if res > MAX / 10 || (res == MAX / 10 && digit > MAX % 10) {
                return 0;
            }
            if res < MIN / 10 || (res == MIN / 10 && digit < MIN % 10) {
                return 0;
            }

            res = (res * 10) + digit;
        }
        res
    }
}
```

```typescript
const reverse = (x: number): number => {
    const max: number = 2 ** 31 - 1;
    const min: number = -(2 ** 31);

    let result: number = 0;
    while (x !== 0) {
        const digit = x % 10;
        x = Math.trunc(x / 10);

        if (result > max / 10 || (result === max / 10 && digit >= max % 10)) {
            return 0;
        } else if (
            result < min / 10 ||
            (result === max / 10 && digit <= min % 10)
        ) {
            return 0;
        } else {
            result = result * 10 + digit;
        }
    }

    return result;
};
```
