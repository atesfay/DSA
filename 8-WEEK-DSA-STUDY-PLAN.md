# 8-Week FAANG-Ready Data Structures & Algorithms Study Plan

A structured, day-by-day plan to master DSA and become interview-ready at top-tier tech companies.  
**Assumption:** You have intermediate programming knowledge (loops, functions, basic OOP, one language fluency).

---

## Table of Contents
1. [Overview & Milestones](#overview--milestones)
2. [Weekly Breakdown](#weekly-breakdown)
3. [Pattern & Technique Reference](#pattern--technique-reference)
4. [Resource Index](#resource-index)

---

## Overview & Milestones

| Week | Focus | Milestone Checkpoint |
|------|--------|----------------------|
| 1 | Arrays, Strings, Complexity, Two Pointers | Solve 15+ Easy array/string problems; explain time/space complexity |
| 2 | Hash Maps, Sets, Sliding Window | Solve 10+ Sliding Window / Hash problems; explain when to use which |
| 3 | Linked Lists, Stacks, Queues | Implement LL/Stack/Queue from scratch; solve 12+ problems |
| 4 | Binary Search, Binary Trees, DFS/BFS | Solve 15+ tree/BS problems; trace recursion and BFS/DFS |
| 5 | Graphs, DFS/BFS on Graphs, Topological Sort | Solve 10+ graph problems; explain adjacency list vs matrix |
| 6 | Dynamic Programming (1D & 2D) | Solve 12+ DP problems; write recurrence and tabulation |
| 7 | Greedy, Backtracking, Advanced DP | Solve 10+ Greedy + 8+ Backtracking; identify pattern from problem |
| 8 | Revision, Mock Interviews, System Design Lite | Complete 2+ full mock interviews; revise weak areas |

---

## Weekly Breakdown

---

## Week 1: Foundations, Arrays, Strings & Two Pointers

**Learning objectives:**  
- Explain Big O, Omega, Theta; analyze loops and recursion.  
- Use arrays and strings confidently; apply Two Pointers for in-place and order-based problems.

### Day 1 – Complexity & Array Basics
| Task | Details |
|------|--------|
| **Conceptual review** | Big O, Ω, Θ; best/average/worst case; space vs time; amortized analysis. |
| **Patterns** | Iteration, prefix sums, in-place updates. |
| **Techniques** | Loop analysis, counting, frequency arrays. |
| **Video** | [Big O – NeetCode](https://www.youtube.com/watch?v=__vX2sjlp7U) (or [Big O – freeCodeCamp](https://www.youtube.com/watch?v=Mo4vesaut8g)). |
| **LeetCode** | **Easy:** [217. Contains Duplicate](https://leetcode.com/problems/contains-duplicate/), [1. Two Sum](https://leetcode.com/problems/two-sum/), [66. Plus One](https://leetcode.com/problems/plus-one/), [268. Missing Number](https://leetcode.com/problems/missing-number/). |

### Day 2 – Strings & Character Handling
| Task | Details |
|------|--------|
| **Conceptual review** | String as array of chars; immutability (e.g. in Java/Python); ASCII/Unicode. |
| **Patterns** | Character frequency, palindrome checks, string builders. |
| **Techniques** | Two pointers on string, hash for counts. |
| **Video** | [String Algorithms – Abdul Bari](https://www.youtube.com/watch?v=zA3qwcwQKkY) (basics) or NeetCode string playlist. |
| **LeetCode** | **Easy:** [344. Reverse String](https://leetcode.com/problems/reverse-string/), [387. First Unique Character](https://leetcode.com/problems/first-unique-character-in-a-string/), [242. Valid Anagram](https://leetcode.com/problems/valid-anagram/), [125. Valid Palindrome](https://leetcode.com/problems/valid-palindrome/). |

### Day 3 – Two Pointers (Same Direction & Opposite)
| Task | Details |
|------|--------|
| **Conceptual review** | When to use same-direction vs opposite-direction pointers; in-place vs extra space. |
| **Patterns** | Opposite ends (palindrome, two sum on sorted array), same direction (partition, remove duplicates). |
| **Techniques** | Collision/slow-fast pointers. |
| **Video** | [Two Pointers – NeetCode](https://www.youtube.com/watch?v=NZ4pkIVnqbo) or [take U forward – Two Pointers](https://www.youtube.com/watch?v=-gjxg6Pln50). |
| **LeetCode** | **Easy:** [26. Remove Duplicates from Sorted Array](https://leetcode.com/problems/remove-duplicates-from-sorted-array/), [283. Move Zeroes](https://leetcode.com/problems/move-zeroes/). **Medium:** [15. 3Sum](https://leetcode.com/problems/3sum/), [11. Container With Most Water](https://leetcode.com/problems/container-with-most-water/), [167. Two Sum II](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/). |

### Day 4 – More Arrays (Subarrays, Prefix Sum)
| Task | Details |
|------|--------|
| **Conceptual review** | Subarray vs subsequence; prefix sum for range sums in O(1). |
| **Patterns** | Prefix sum, cumulative frequency. |
| **Techniques** | Prefix sum, brute force → optimized. |
| **Video** | [Prefix Sum – take U forward](https://www.youtube.com/watch?v=pVS3yhlzrlQ) or similar. |
| **LeetCode** | **Easy:** [53. Maximum Subarray](https://leetcode.com/problems/maximum-subarray/) (Kadane), [724. Find Pivot Index](https://leetcode.com/problems/find-pivot-index/). **Medium:** [560. Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k/), [238. Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self/). |

### Day 5 – Consolidation & Easy–Medium Mix
| Task | Details |
|------|--------|
| **Practice** | Re-solve 3 problems from Day 1–4 without looking; time yourself. |
| **New problems** | **Medium:** [75. Sort Colors](https://leetcode.com/problems/sort-colors/), [18. 4Sum](https://leetcode.com/problems/4sum/), [443. String Compression](https://leetcode.com/problems/string-compression/). |
| **Objective** | Explain your approach and complexity for each. |

### Day 6 – Week 1 Revision & Checklist
| Task | Details |
|------|--------|
| **Revision** | Rewrite Big O for one nested-loop and one recursive example; list when you’d use Two Pointers vs single pass. |
| **Mock** | Pick 2 random Easy/Medium from Week 1 list; do them in 25 mins each (interview-style). |
| **Checkpoint** | Can you solve 15+ Easy array/string problems and explain time/space complexity? |

---

## Week 2: Hash Maps, Sets & Sliding Window

**Learning objectives:**  
- Use hash maps/sets for O(1) lookups and counting; handle collisions and key design.  
- Apply fixed-size and variable-size sliding window with clear invariants.

### Day 1 – Hash Maps & Sets
| Task | Details |
|------|--------|
| **Conceptual review** | Hash function, collision handling (chaining, open addressing); average O(1) insert/lookup. |
| **Patterns** | Frequency map, “seen” set, two-pass (count then iterate). |
| **Techniques** | Map for counts, set for uniqueness. |
| **Video** | [Hash Tables – William Fiset](https://www.youtube.com/watch?v=KyUTuwz_b7Q) or [NeetCode – Hash Maps](https://www.youtube.com/watch?v=2Bld63Lu_9o). |
| **LeetCode** | **Easy:** [349. Intersection of Two Arrays](https://leetcode.com/problems/intersection-of-two-arrays/), [202. Happy Number](https://leetcode.com/problems/happy-number/), [383. Ransom Note](https://leetcode.com/problems/ransom-note/). **Medium:** [49. Group Anagrams](https://leetcode.com/problems/group-anagrams/), [36. Valid Sudoku](https://leetcode.com/problems/valid-sudoku/). |

### Day 2 – Sliding Window (Fixed Size)
| Task | Details |
|------|--------|
| **Conceptual review** | Window of fixed length k; update window in O(1) when sliding. |
| **Patterns** | Max/min in window, sum/product in window. |
| **Techniques** | Expand to k, then slide (add right, remove left). |
| **Video** | [Sliding Window – NeetCode](https://www.youtube.com/watch?v=GcW4mgmgSbw) or [Aditya Verma – Sliding Window](https://www.youtube.com/watch?v=KtpqeN0Goro). |
| **LeetCode** | **Easy:** [643. Maximum Average Subarray I](https://leetcode.com/problems/maximum-average-subarray-i/). **Medium:** [438. Find All Anagrams in a String](https://leetcode.com/problems/find-all-anagrams-in-a-string/), [567. Permutation in String](https://leetcode.com/problems/permutation-in-string/), [239. Sliding Window Maximum](https://leetcode.com/problems/sliding-window-maximum/) (Hard – deque). |

### Day 3 – Sliding Window (Variable Size)
| Task | Details |
|------|--------|
| **Conceptual review** | Expand until condition met, then shrink from left; maintain invariant. |
| **Patterns** | Longest/shortest subarray with sum ≥ k or at most k distinct. |
| **Techniques** | Two pointers (left/right), map/set for window state. |
| **Video** | [Variable Sliding Window – Aditya Verma](https://www.youtube.com/watch?v=L6cffskouPQ) or NeetCode. |
| **LeetCode** | **Medium:** [3. Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/), [904. Fruit Into Baskets](https://leetcode.com/problems/fruit-into-baskets/), [424. Longest Repeating Character Replacement](https://leetcode.com/problems/longest-repeating-character-replacement/), [76. Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring/) (Hard). |

### Day 4 – Hash + Sliding Window Combined
| Task | Details |
|------|--------|
| **Practice** | Problems that need both: frequency in window + sliding. |
| **LeetCode** | **Medium:** [992. Subarrays with K Different Integers](https://leetcode.com/problems/subarrays-with-k-different-integers/), [1248. Count Nice Subarrays](https://leetcode.com/problems/count-nice-subarrays/) (or similar). Revisit [560. Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k/) with hash map (no sliding window). |

### Day 5 – Consolidation
| Task | Details |
|------|--------|
| **Practice** | Re-solve 2 hash and 2 sliding-window problems without hints. |
| **New** | **Medium:** [525. Contiguous Array](https://leetcode.com/problems/contiguous-array/), [454. 4Sum II](https://leetcode.com/problems/4sum-ii/). |

### Day 6 – Week 2 Revision & Mock
| Task | Details |
|------|--------|
| **Revision** | When to use fixed vs variable window? When is hash map better than two pointers? |
| **Mock** | 1 Sliding Window + 1 Hash Map problem in 45 mins total. |
| **Checkpoint** | Can you solve 10+ Sliding Window / Hash problems and explain the pattern? |

---

## Week 3: Linked Lists, Stacks & Queues

**Learning objectives:**  
- Implement singly/doubly linked list, stack, queue; know when to use each.  
- Handle dummy nodes, fast/slow pointers, and stack-based parsing.

### Day 1 – Singly Linked Lists
| Task | Details |
|------|--------|
| **Conceptual review** | Node (value, next); head; traversal; insert/delete at head, tail, middle. |
| **Patterns** | Dummy node, two pointers (fast/slow), reverse in place. |
| **Techniques** | Iterative reverse, merge two lists. |
| **Video** | [Linked List – NeetCode](https://www.youtube.com/watch?v=G0_I-ZF0S38) or [Abdul Bari – Linked List](https://www.youtube.com/watch?v=B31LgI4Y4DQ). |
| **LeetCode** | **Easy:** [206. Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/), [21. Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists/), [83. Remove Duplicates from Sorted List](https://leetcode.com/problems/remove-duplicates-from-sorted-list/), [141. Linked List Cycle](https://leetcode.com/problems/linked-list-cycle/). |

### Day 2 – Fast & Slow Pointers (Linked List)
| Task | Details |
|------|--------|
| **Conceptual review** | Cycle detection; middle of list; nth from end. |
| **Patterns** | Floyd’s cycle detection, middle node, palindrome check via middle + reverse. |
| **Video** | [Floyd's Algorithm – NeetCode](https://www.youtube.com/watch?v=gBTe7lFR3vc). |
| **LeetCode** | **Easy:** [876. Middle of the Linked List](https://leetcode.com/problems/middle-of-the-linked-list/). **Medium:** [142. Linked List Cycle II](https://leetcode.com/problems/linked-list-cycle-ii/), [19. Remove Nth Node From End](https://leetcode.com/problems/remove-nth-node-from-end-of-list/), [234. Palindrome Linked List](https://leetcode.com/problems/palindrome-linked-list/), [2. Add Two Numbers](https://leetcode.com/problems/add-two-numbers/). |

### Day 3 – Doubly Linked List & More LL
| Task | Details |
|------|--------|
| **Conceptual review** | prev/next; LRU cache uses DLL + map. |
| **LeetCode** | **Medium:** [146. LRU Cache](https://leetcode.com/problems/lru-cache/) (implement with DLL + HashMap), [24. Swap Nodes in Pairs](https://leetcode.com/problems/swap-nodes-in-pairs/), [61. Rotate List](https://leetcode.com/problems/rotate-list/). **Hard:** [23. Merge k Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists/) (heap or divide-and-conquer). |

### Day 4 – Stacks
| Task | Details |
|------|--------|
| **Conceptual review** | LIFO; push/pop/peek; array vs linked list implementation. |
| **Patterns** | Matching brackets, monotonic stack, next greater element. |
| **Video** | [Stacks – Back To Back SWE](https://www.youtube.com/watch?v=KcNt6v_56cc) or NeetCode. |
| **LeetCode** | **Easy:** [20. Valid Parentheses](https://leetcode.com/problems/valid-parentheses/), [155. Min Stack](https://leetcode.com/problems/min-stack/). **Medium:** [739. Daily Temperatures](https://leetcode.com/problems/daily-temperatures/), [503. Next Greater Element II](https://leetcode.com/problems/next-greater-element-ii/), [394. Decode String](https://leetcode.com/problems/decode-string/). |

### Day 5 – Queues & Deques
| Task | Details |
|------|--------|
| **Conceptual review** | FIFO; queue and deque; BFS uses queue. |
| **Patterns** | BFS (later week), sliding window max with deque. |
| **LeetCode** | **Easy:** [225. Implement Stack using Queues](https://leetcode.com/problems/implement-stack-using-queues/). **Medium:** [622. Design Circular Queue](https://leetcode.com/problems/design-circular-queue/). Revisit [239. Sliding Window Maximum](https://leetcode.com/problems/sliding-window-maximum/) with deque. |

### Day 6 – Week 3 Revision & Mock
| Task | Details |
|------|--------|
| **Revision** | Implement from scratch: SLL (add at tail, delete by value), Stack (push, pop, getMin), Queue (enqueue, dequeue). |
| **Mock** | 1 Linked List + 1 Stack/Queue problem in 45 mins. |
| **Checkpoint** | Can you implement LL/Stack/Queue and solve 12+ problems? |

---

## Week 4: Binary Search & Binary Trees (DFS/BFS)

**Learning objectives:**  
- Use binary search on sorted arrays and on answer space; avoid off-by-one errors.  
- Traverse trees with recursion and iteration; use DFS/BFS for path and level problems.

### Day 1 – Binary Search (Classic & Variants)
| Task | Details |
|------|--------|
| **Conceptual review** | Sorted array; mid = left + (right-left)/2; when to use left=mid+1 vs right=mid. |
| **Patterns** | Find exact, first occurrence, last occurrence, search in rotated array. |
| **Video** | [Binary Search – Errichto](https://www.youtube.com/watch?v=GU7DpgVINic) or [NeetCode – Binary Search](https://www.youtube.com/watch?v=s4DPM8ct1pI). |
| **LeetCode** | **Easy:** [704. Binary Search](https://leetcode.com/problems/binary-search/), [35. Search Insert Position](https://leetcode.com/problems/search-insert-position/). **Medium:** [34. Find First and Last Position](https://leetcode.com/problems/find-first-and-last-position-of-element-in-sorted-array/), [33. Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/), [153. Find Minimum in Rotated Sorted Array](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/). |

### Day 2 – Binary Search on Answer & 2D
| Task | Details |
|------|--------|
| **Conceptual review** | “Find minimum x such that condition(x)” → binary search on value space. |
| **LeetCode** | **Medium:** [875. Koko Eating Bananas](https://leetcode.com/problems/koko-eating-bananas/), [74. Search a 2D Matrix](https://leetcode.com/problems/search-a-2d-matrix/), [240. Search a 2D Matrix II](https://leetcode.com/problems/search-a-2d-matrix-ii/). **Hard:** [4. Median of Two Sorted Arrays](https://leetcode.com/problems/median-of-two-sorted-arrays/) (optional). |

### Day 3 – Tree Basics & Recursive DFS
| Task | Details |
|------|--------|
| **Conceptual review** | Binary tree; inorder/preorder/postorder; recursion = DFS. |
| **Patterns** | Base case (null); recurse left, recurse right; combine results. |
| **Video** | [Tree Traversals – William Fiset](https://www.youtube.com/watch?v=WLvU5EQVZqY) or [NeetCode – Trees](https://www.youtube.com/watch?v=0qj4kRcuKTs). |
| **LeetCode** | **Easy:** [94. Binary Tree Inorder Traversal](https://leetcode.com/problems/binary-tree-inorder-traversal/), [104. Maximum Depth](https://leetcode.com/problems/maximum-depth-of-binary-tree/), [226. Invert Binary Tree](https://leetcode.com/problems/invert-binary-tree/), [543. Diameter of Binary Tree](https://leetcode.com/problems/diameter-of-binary-tree/). |

### Day 4 – BFS & Level-Order
| Task | Details |
|------|--------|
| **Conceptual review** | Queue; level-by-level; when BFS vs DFS (shortest path in unweighted, levels). |
| **Video** | [BFS – NeetCode](https://www.youtube.com/watch?v=09_LlHjoEiY) or take U forward. |
| **LeetCode** | **Easy:** [102. Binary Tree Level Order Traversal](https://leetcode.com/problems/binary-tree-level-order-traversal/), [107. Level Order II](https://leetcode.com/problems/binary-tree-level-order-traversal-ii/). **Medium:** [199. Binary Tree Right Side View](https://leetcode.com/problems/binary-tree-right-side-view/), [103. Binary Tree Zigzag Level Order](https://leetcode.com/problems/binary-tree-zigzag-level-order-traversal/). |

### Day 5 – BST & Tree Problems
| Task | Details |
|------|--------|
| **Conceptual review** | BST property: left < root < right; inorder of BST is sorted. |
| **LeetCode** | **Easy:** [98. Validate BST](https://leetcode.com/problems/validate-binary-search-tree/), [700. Search in a BST](https://leetcode.com/problems/search-in-a-binary-search-tree/). **Medium:** [230. Kth Smallest in BST](https://leetcode.com/problems/kth-smallest-element-in-a-bst/), [236. Lowest Common Ancestor of a Binary Tree](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/), [105. Construct Binary Tree from Preorder and Inorder](https://leetcode.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal/). |

### Day 6 – Week 4 Revision & Mock
| Task | Details |
|------|--------|
| **Revision** | Implement: binary search (lower_bound style), DFS preorder, BFS level order; state BST property. |
| **Mock** | 1 Binary Search + 1 Tree (DFS/BFS) in 45 mins. |
| **Checkpoint** | Can you solve 15+ tree/BS problems and trace recursion/BFS/DFS? |

---

## Week 5: Graphs (Representations, DFS/BFS, Topological Sort)

**Learning objectives:**  
- Represent graphs (adjacency list vs matrix); directed vs undirected, weighted.  
- Implement graph DFS/BFS; cycle detection; topological sort; number of components.

### Day 1 – Graph Representation & DFS/BFS
| Task | Details |
|------|--------|
| **Conceptual review** | Adjacency list (list of lists or map of list); when to use matrix. |
| **Patterns** | Visited set; recursive DFS; iterative BFS with queue. |
| **Video** | [Graphs – William Fiset](https://www.youtube.com/watch?v=09_LlHjoEiY) or [NeetCode – Graphs](https://www.youtube.com/watch?v=ee6LfjztvcQ). |
| **LeetCode** | **Medium:** [200. Number of Islands](https://leetcode.com/problems/number-of-islands/), [133. Clone Graph](https://leetcode.com/problems/clone-graph/), [797. All Paths From Source to Target](https://leetcode.com/problems/all-paths-from-source-to-target/). |

### Day 2 – BFS Shortest Path & Multi-Source
| Task | Details |
|------|--------|
| **Conceptual review** | BFS gives shortest path in unweighted graph; multi-source BFS (start from all 0s). |
| **LeetCode** | **Medium:** [542. 01 Matrix](https://leetcode.com/problems/01-matrix/), [994. Rotting Oranges](https://leetcode.com/problems/rotting-oranges/), [1162. As Far from Land as Possible](https://leetcode.com/problems/as-far-from-land-as-possible/). |

### Day 3 – Topological Sort (Kahn & DFS)
| Task | Details |
|------|--------|
| **Conceptual review** | DAG; in-degree; Kahn (BFS with queue of in-degree 0); DFS post-order reverse. |
| **Video** | [Topological Sort – take U forward](https://www.youtube.com/watch?v=5eZ8R3PMfCY) or Abdul Bari. |
| **LeetCode** | **Medium:** [207. Course Schedule](https://leetcode.com/problems/course-schedule/), [210. Course Schedule II](https://leetcode.com/problems/course-schedule-ii/), [802. Find Eventual Safe States](https://leetcode.com/problems/find-eventual-safe-states/). |

### Day 4 – Cycle Detection & More Graph
| Task | Details |
|------|--------|
| **Conceptual review** | Directed: DFS with recursion stack (gray/black); undirected: parent to avoid back edge. |
| **LeetCode** | **Medium:** [684. Redundant Connection](https://leetcode.com/problems/redundant-connection/), [785. Is Graph Bipartite?](https://leetcode.com/problems/is-graph-bipartite/), [417. Pacific Atlantic Water Flow](https://leetcode.com/problems/pacific-atlantic-water-flow/). |

### Day 5 – Consolidation
| Task | Details |
|------|--------|
| **Practice** | Re-solve 2 graph DFS/BFS and 1 topological sort. |
| **New** | **Hard:** [127. Word Ladder](https://leetcode.com/problems/word-ladder/), [269. Alien Dictionary](https://leetcode.com/problems/alien-dictionary/) (premium – optional). |

### Day 6 – Week 5 Revision & Mock
| Task | Details |
|------|--------|
| **Revision** | Implement BFS and DFS on adjacency list; explain Kahn’s algo; when is a graph not a DAG? |
| **Mock** | 1 graph traversal + 1 topological sort in 45 mins. |
| **Checkpoint** | Can you solve 10+ graph problems and explain adjacency list vs matrix? |

---

## Week 6: Dynamic Programming (1D & 2D)

**Learning objectives:**  
- Define recurrence; implement memoization and tabulation; reduce space when possible.  
- Apply DP to 1D (linear, subsequence) and 2D (grid, two sequences) problems.

### Day 1 – DP Fundamentals (Memoization & Tabulation)
| Task | Details |
|------|--------|
| **Conceptual review** | Overlapping subproblems; optimal substructure; top-down (memo) vs bottom-up (table). |
| **Video** | [DP – take U forward](https://www.youtube.com/watch?v=tyB0ztf0DNY) or [NeetCode – DP](https://www.youtube.com/watch?v=oBt53YbR9Kk). |
| **LeetCode** | **Easy:** [70. Climbing Stairs](https://leetcode.com/problems/climbing-stairs/), [509. Fibonacci Number](https://leetcode.com/problems/fibonacci-number/). **Medium:** [198. House Robber](https://leetcode.com/problems/house-robber/), [322. Coin Change](https://leetcode.com/problems/coin-change/). |

### Day 2 – 1D DP (Sequences & Subsequences)
| Task | Details |
|------|--------|
| **Conceptual review** | State = index (and maybe one more); recurrence from previous states. |
| **LeetCode** | **Medium:** [300. Longest Increasing Subsequence](https://leetcode.com/problems/longest-increasing-subsequence/), [139. Word Break](https://leetcode.com/problems/word-break/), [91. Decode Ways](https://leetcode.com/problems/decode-ways/), [5. Longest Palindromic Substring](https://leetcode.com/problems/longest-palindromic-substring/). |

### Day 3 – 2D DP (Grids)
| Task | Details |
|------|--------|
| **Conceptual review** | State = (row, col); fill table row-by-row or diagonal. |
| **LeetCode** | **Medium:** [62. Unique Paths](https://leetcode.com/problems/unique-paths/), [63. Unique Paths II](https://leetcode.com/problems/unique-paths-ii/), [64. Minimum Path Sum](https://leetcode.com/problems/minimum-path-sum/), [120. Triangle](https://leetcode.com/problems/triangle/). |

### Day 4 – 2D DP (Two Sequences)
| Task | Details |
|------|--------|
| **Conceptual review** | State = (i, j) on two arrays/strings; LCS, edit distance. |
| **Video** | [LCS – take U forward](https://www.youtube.com/watch?v=NPZn9jBrX8U). |
| **LeetCode** | **Medium:** [1143. Longest Common Subsequence](https://leetcode.com/problems/longest-common-subsequence/), [72. Edit Distance](https://leetcode.com/problems/edit-distance/), [516. Longest Palindromic Subsequence](https://leetcode.com/problems/longest-palindromic-subsequence/). |

### Day 5 – DP on Strings & Intervals
| Task | Details |
|------|--------|
| **LeetCode** | **Medium:** [1312. Minimum Insertion Steps to Make a String Palindrome](https://leetcode.com/problems/minimum-insertion-steps-to-make-a-string-palindrome/), [221. Maximal Square](https://leetcode.com/problems/maximal-square/). **Hard:** [10. Regular Expression Matching](https://leetcode.com/problems/regular-expression-matching/) (optional). |

### Day 6 – Week 6 Revision & Mock
| Task | Details |
|------|--------|
| **Revision** | Write recurrence and table for Climbing Stairs, House Robber, LCS; explain space optimization. |
| **Mock** | 1D DP + 1 2D DP problem in 45 mins. |
| **Checkpoint** | Can you solve 12+ DP problems and write recurrence + tabulation? |

---

## Week 7: Greedy, Backtracking & Advanced DP

**Learning objectives:**  
- Identify when greedy is correct (exchange argument, optimal substructure).  
- Implement backtracking with pruning; combine with DP where useful.

### Day 1 – Greedy (Intervals & Scheduling)
| Task | Details |
|------|--------|
| **Conceptual review** | Greedy choice property; sort by end time or start time. |
| **Video** | [Greedy – take U forward](https://www.youtube.com/watch?v=II6ziNnub1Q) or NeetCode. |
| **LeetCode** | **Medium:** [55. Jump Game](https://leetcode.com/problems/jump-game/), [45. Jump Game II](https://leetcode.com/problems/jump-game-ii/), [435. Non-overlapping Intervals](https://leetcode.com/problems/non-overlapping-intervals/), [56. Merge Intervals](https://leetcode.com/problems/merge-intervals/), [253. Meeting Rooms II](https://leetcode.com/problems/meeting-rooms-ii/) (premium). |

### Day 2 – Greedy (Other)
| Task | Details |
|------|--------|
| **LeetCode** | **Medium:** [122. Best Time to Buy and Sell Stock II](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-ii/), [763. Partition Labels](https://leetcode.com/problems/partition-labels/), [134. Gas Station](https://leetcode.com/problems/gas-station/), [406. Queue Reconstruction by Height](https://leetcode.com/problems/queue-reconstruction-by-height/). **Hard:** [135. Candy](https://leetcode.com/problems/candy/) (optional). |

### Day 3 – Backtracking (Subsets & Permutations)
| Task | Details |
|------|--------|
| **Conceptual review** | Choice, constraint, goal; explore, backtrack, prune. |
| **Video** | [Backtracking – NeetCode](https://www.youtube.com/watch?v=Zq4upTEaQyM) or take U forward. |
| **LeetCode** | **Medium:** [78. Subsets](https://leetcode.com/problems/subsets/), [90. Subsets II](https://leetcode.com/problems/subsets-ii/), [46. Permutations](https://leetcode.com/problems/permutations/), [47. Permutations II](https://leetcode.com/problems/permutations-ii/). |

### Day 4 – Backtracking (Combinations & Constraints)
| Task | Details |
|------|--------|
| **LeetCode** | **Medium:** [39. Combination Sum](https://leetcode.com/problems/combination-sum/), [40. Combination Sum II](https://leetcode.com/problems/combination-sum-ii/), [17. Letter Combinations of a Phone Number](https://leetcode.com/problems/letter-combinations-of-a-phone-number/), [79. Word Search](https://leetcode.com/problems/word-search/). |

### Day 5 – Advanced DP & Greedy vs DP
| Task | Details |
|------|--------|
| **Conceptual review** | When greedy fails (e.g. coin change with arbitrary coins); DP for counting/optimization. |
| **LeetCode** | **Hard:** [32. Longest Valid Parentheses](https://leetcode.com/problems/longest-valid-parentheses/), [85. Maximal Rectangle](https://leetcode.com/problems/maximal-rectangle/) (optional). Revisit one Greedy and one Backtracking. |

### Day 6 – Week 7 Revision & Mock
| Task | Details |
|------|--------|
| **Revision** | Explain one greedy proof idea; write backtrack template (subsets/permutations). |
| **Mock** | 1 Greedy + 1 Backtracking in 45 mins. |
| **Checkpoint** | Can you identify pattern (Greedy vs Backtracking vs DP) from problem statement? |

---

## Week 8: Revision, Mock Interviews & Polish

**Learning objectives:**  
- Revise weak areas; simulate full interviews; improve communication and time management.

### Day 1 – Weak Area Deep Dive
| Task | Details |
|------|--------|
| **Action** | List 2–3 topics you struggled with (e.g. DP, graphs, sliding window). |
| **Plan** | Rewatch 1 video per topic; re-solve 3 problems per topic. |

### Day 2 – Pattern Recap
| Task | Details |
|------|--------|
| **Action** | From [Pattern & Technique Reference](#pattern--technique-reference), for each pattern: name 1 problem and outline solution in 2 mins. |
| **Practice** | Pick 2 Medium from different patterns; do them in 50 mins total. |

### Day 3 – Mock Interview 1
| Task | Details |
|------|--------|
| **Format** | 45–60 mins: intro, 1–2 coding questions (e.g. from NeetCode 150 or Blind 75), discuss approach and complexity. |
| **Tool** | Pramp, Interviewing.io, or a friend; record yourself and review. |

### Day 4 – System Design Lite (Optional)
| Task | Details |
|------|--------|
| **Conceptual review** | High-level design: scale, bottlenecks, caching, DB choice; not full system design. |
| **Video** | [System Design – ByteByteGo](https://www.youtube.com/watch?v=m8Icp_Cid5o) or [Gaurav Sen – Basics](https://www.youtube.com/watch?v=UzLMhqg3WcA). |
| **Focus** | How would you design a rate limiter, cache, or tiny URL? (High level only.) |

### Day 5 – Mock Interview 2
| Task | Details |
|------|--------|
| **Format** | Same as Day 3; different question set. Focus on clarity and edge cases. |

### Day 6 – Final Checklist & Mindset
| Task | Details |
|------|--------|
| **Checklist** | Can you implement from scratch: LL, Stack, Queue, BST insert, BFS/DFS on graph, DP recurrence for 2 problems? |
| **Mindset** | Rest; review “how to communicate in interview” (think aloud, clarify, test with examples). |

---

## Pattern & Technique Reference

| Pattern / Technique | When to Use | Example Problems |
|---------------------|-------------|-------------------|
| **Two Pointers** | Sorted array pair sum, in-place partition, palindrome | Two Sum II, 3Sum, Move Zeroes |
| **Sliding Window** | Subarray/substring with constraint (sum, distinct count) | Longest Substring Without Repeating, Min Window Substring |
| **Hash Map/Set** | O(1) lookup, count, “seen” check | Two Sum, Group Anagrams, Longest Substring |
| **Binary Search** | Sorted data or “min/max such that condition” | Binary Search, Koko Eating Bananas |
| **DFS/BFS (Tree)** | Traversal, path, level order | Max Depth, Level Order, Right Side View |
| **DFS/BFS (Graph)** | Components, shortest path (unweighted) | Number of Islands, Word Ladder |
| **Topological Sort** | Ordering with dependencies (DAG) | Course Schedule, Alien Dictionary |
| **Dynamic Programming** | Overlapping subproblems, optimal substructure | Climbing Stairs, LCS, Coin Change |
| **Greedy** | Local choice leads to global optimum | Jump Game, Merge Intervals, Partition Labels |
| **Backtracking** | Enumerate all possibilities with constraints | Subsets, Permutations, Combination Sum |
| **Monotonic Stack** | Next greater/smaller element | Daily Temperatures, Largest Rectangle |
| **Fast & Slow Pointers** | Cycle, middle, nth from end (LL) | Linked List Cycle, Middle of LL |

---

## Resource Index

### YouTube Channels (high-quality, widely used)
- **NeetCode** – Clear explanations, problem walkthroughs, patterns.  
  [NeetCode – YouTube](https://www.youtube.com/c/NeetCode)
- **take U forward (Striver)** – DSA series, DP, graphs, arrays.  
  [take U forward – YouTube](https://www.youtube.com/c/takeUforward)
- **Abdul Bari** – Algorithms and data structures theory.  
  [Abdul Bari – YouTube](https://www.youtube.com/c/AbdulBari)
- **William Fiset** – Data structures and graph theory.  
  [William Fiset – YouTube](https://www.youtube.com/c/WilliamFiset-videos)
- **Back To Back SWE** – Stacks, queues, trees, system design.  
  [Back To Back SWE – YouTube](https://www.youtube.com/c/BackToBackSWE)
- **freeCodeCamp** – Full DSA courses.  
  [freeCodeCamp – YouTube](https://www.youtube.com/c/Freecodecamp)
- **Aditya Verma** – Sliding window, DP, recursion.  
  [Aditya Verma – YouTube](https://www.youtube.com/c/AdityaVermaTheProgrammingLord)
- **Tech Dose** – Competitive programming and interview problems.  
  [Tech Dose – YouTube](https://www.youtube.com/c/TechDose4u)

### Curated Lists
- **NeetCode 150** – [neetcode.io](https://neetcode.io/) (by pattern).
- **Blind 75** – [LeetCode – Blind 75](https://leetcode.com/list/xi4ci4ig/) (classic set).
- **Grind 169** – Extended list building on Blind 75.

### Practice Platforms
- **LeetCode** – [leetcode.com](https://leetcode.com/)
- **Optional:** Codeforces/AtCoder for speed and variety.

---

## Quick Reference: LeetCode by Pattern

- **Two Pointers:** 15, 11, 167, 26, 283, 75  
- **Sliding Window:** 3, 76, 239, 424, 438, 567  
- **Hash:** 1, 49, 242, 560, 525  
- **Binary Search:** 33, 34, 74, 153, 875  
- **Trees (DFS/BFS):** 94, 102, 104, 226, 230, 236  
- **Graphs:** 200, 207, 210, 542, 994, 127  
- **DP:** 70, 198, 300, 322, 1143, 72  
- **Greedy:** 55, 56, 435, 763, 406  
- **Backtracking:** 78, 46, 39, 79  

Use this plan as a living schedule: adjust days if you need more time on a topic, and always prioritize understanding and clean code over quantity. Good luck with your FAANG prep.
