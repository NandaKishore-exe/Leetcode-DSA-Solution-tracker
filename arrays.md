# DSA Solution Tracker

Topic-wise record of LeetCode problems I have solved. Current study topic: **Arrays**.

This file is only for recording completed solutions and learning notes. Pre-problem practice sheets and blank starter templates are kept separate for local practice.

## Progress overview

| Topic | LeetCode # | Problem | Difficulty | Status |
|---|---:|---|---|---|
| Arrays | 1 | [Two Sum](https://leetcode.com/problems/two-sum/) | Easy | Accepted — solution not yet recorded |
| Arrays | 217 | [Contains Duplicate](https://leetcode.com/problems/contains-duplicate/) | Easy | Accepted |
| Arrays | 219 | [Contains Duplicate II](https://leetcode.com/problems/contains-duplicate-ii/) | Easy | Accepted |

---

# Arrays

## 1. [Two Sum](https://leetcode.com/problems/two-sum/)

- **LeetCode number:** 1
- **Difficulty:** Easy
- **Status:** Accepted
- **Topics:** Array, HashMap
- **Pattern:** HashMap + Complement lookup

### Problem

Given an integer array `nums` and an integer `target`, return the indices of two distinct elements whose sum equals `target`. Assume exactly one valid answer exists.

### Examples / test cases

| Input | Expected output |
|---|---|
| `nums = [2,7,11,15], target = 9` | `[0,1]` |
| `nums = [3,2,4], target = 6` | `[1,2]` |
| `nums = [3,3], target = 6` | `[0,1]` |

### Accepted Java solution

```java
class Solution {
    public int[] twoSum(int[] nums, int target) {
        Map<Integer, Integer> map = new HashMap<>();

        for(int i = 0; i < nums.length; i++){
            int complement = target - nums[i];

            if(map.containsKey(complement)){
                return new int[] {map.get(complement), i};
            }

            map.put(nums[i], i);
        }

        return new int[] {};
    }
}
```

### Accepted JavaScript solution

```javascript
var twoSum = function(nums, target){
    const map = new Map();

    for(let i = 0;  i < nums.length; i++){
        let complement = target - nums[i];

        if(map.has(complement)){
            return [map.get(complement), i]
        }

        map.set(nums[i], i);
    }

    return []
}
```

### Algorithm steps

1. Create a HashMap / Map to store each number and its index.
2. Traverse the array from left to right.
3. For the current number, calculate its complement: `target - nums[i]`.
4. Check whether the complement already exists in the map.
5. If it exists, return the stored complement index and the current index.
6. Otherwise, store the current number and its index in the map.
7. If no pair is found after traversing the array, return an empty array.

### Dry run

Input: `nums = [2,7,11,15]`, `target = 9`

| Index | Current value | Complement | Map before check | Action |
|---:|---:|---:|---|---|
| 0 | 2 | 7 | `{}` | 7 not found; store `2 → 0` |
| 1 | 7 | 2 | `{2 → 0}` | 2 found; return `[0,1]` |

### Complexity

- **Time:** O(n) average — one traversal, with average O(1) HashMap / Map lookup and insertion.
- **Auxiliary space:** O(n) — in the worst case, the map stores up to n values.

### Notes

- Store both the number and its index: `number → index`.
- Check for the complement before inserting the current number. This prevents using the same array element twice.
- Java: `HashMap.containsKey()` and `HashMap.get()`.
- JavaScript: `Map.has()` and `Map.get()`.

---

## 217. [Contains Duplicate](https://leetcode.com/problems/contains-duplicate/)

- **LeetCode number:** 217
- **Difficulty:** Easy
- **Status:** Accepted
- **Topics:** Array, HashSet
- **Solved:** 17 December 2026 (based on shared practice screenshots)

### Problem

Given an integer array `nums`, return `true` if any value appears at least twice in the array, and return `false` if every element is distinct.

### Examples / test cases

| Input | Expected output |
|---|---|
| `nums = [1,2,3,1]` | `true` |
| `nums = [1,2,3,4]` | `false` |
| `nums = [1,1,1,3,3,4,3,2,4,2]` | `true` |

### Constraints

- `1 <= nums.length <= 10^5`
- `-10^9 <= nums[i] <= 10^9`

### Accepted Java solution

```java
class Solution {
    public boolean containsDuplicate(int[] nums) {
        HashSet<Integer> seenNumbers = new HashSet<>();

        for (int i = 0; i < nums.length; i++) {
            if (seenNumbers.contains(nums[i])) {
                return true;
            }

            seenNumbers.add(nums[i]);
        }

        return false;
    }
}
```

### JavaScript equivalent

```javascript
var containsDuplicate = function(nums) {
    const seenNumbers = new Set();

    for (let i = 0; i < nums.length; i++) {
        if (seenNumbers.has(nums[i])) {
            return true;
        }

        seenNumbers.add(nums[i]);
    }

    return false;
};
```

### Algorithm steps

1. Create an empty `HashSet` named `seenNumbers`.
2. Traverse the array from left to right.
3. For each number, check whether it already exists in the set.
4. If it exists, return `true` immediately.
5. Otherwise, add the number to the set.
6. If the loop completes without finding a duplicate, return `false`.

### Dry run

Input: `nums = [1,2,3,1]`

| Index | Current value | Set before check | Action | Set after action |
|---:|---:|---|---|---|
| 0 | 1 | `{}` | Not present; add 1 | `{1}` |
| 1 | 2 | `{1}` | Not present; add 2 | `{1,2}` |
| 2 | 3 | `{1,2}` | Not present; add 3 | `{1,2,3}` |
| 3 | 1 | `{1,2,3}` | Already present; return `true` | `{1,2,3}` |

### Complexity analysis

- **Time:** O(n) average — one traversal; HashSet lookup and insertion are average O(1).
- **Auxiliary space:** O(n) worst case — if all values are distinct, the set stores all n values.

### Key learning

- A HashSet stores unique values.
- Check whether the current value exists before inserting it.
- Java: `HashSet.contains(value)`.
- JavaScript: `Set.has(value)`.
- **Pattern:** Hashing / membership lookup.

---

## 219. [Contains Duplicate II](https://leetcode.com/problems/contains-duplicate-ii/)

- **LeetCode number:** 219
- **Difficulty:** Easy
- **Status:** Accepted
- **Topics:** Array, HashSet, Sliding Window
- **Solved:** 17 December 2026 (based on shared practice screenshots)

### Problem

Given an integer array `nums` and an integer `k`, return `true` if there are two distinct indices `i` and `j` in the array such that `nums[i] == nums[j]` and `abs(i - j) <= k`. Otherwise, return `false`.

### Examples / test cases

| Input | Expected output |
|---|---|
| `nums = [1,2,3,1], k = 3` | `true` |
| `nums = [1,0,1,1], k = 1` | `true` |
| `nums = [1,2,3,1,2,3], k = 2` | `false` |

### Constraints

- `1 <= nums.length <= 10^5`
- `-10^9 <= nums[i] <= 10^9`
- `0 <= k <= 10^5`

### Accepted Java solution

```java
class Solution {
    public boolean containsNearbyDuplicate(int[] nums, int k) {
        Set<Integer> set = new HashSet<>();

        for (int i = 0; i < nums.length; i++) {
            if (set.contains(nums[i])) {
                return true;
            }

            set.add(nums[i]);

            if (set.size() > k) {
                set.remove(nums[i - k]);
            }
        }

        return false;
    }
}
```

### JavaScript equivalent

```javascript
var containsNearbyDuplicate = function(nums, k) {
    const set = new Set();

    for (let i = 0; i < nums.length; i++) {
        if (set.has(nums[i])) {
            return true;
        }

        set.add(nums[i]);

        if (set.size > k) {
            set.delete(nums[i - k]);
        }
    }

    return false;
};
```

### Algorithm steps

1. Create an empty `HashSet` to store values in the current sliding window.
2. Traverse the array from left to right.
3. Before adding the current number, check whether it is already in the set.
4. If it is present, return `true`: the same value exists within the previous `k` indices.
5. Otherwise, add the current number to the set.
6. If the set size becomes greater than `k`, remove `nums[i - k]`, the value that is now outside the window.
7. If the loop completes, return `false`.

### Dry run — Example 1

Input: `nums = [1,2,3,1]`, `k = 3`

| Index | Current value | Set before check | Action | Result |
|---:|---:|---|---|---|
| 0 | 1 | `{}` | Add 1; size 1 is not greater than 3 | `{1}` |
| 1 | 2 | `{1}` | Add 2; size 2 is not greater than 3 | `{1,2}` |
| 2 | 3 | `{1,2}` | Add 3; size 3 is not greater than 3 | `{1,2,3}` |
| 3 | 1 | `{1,2,3}` | 1 already exists; return `true` | `{1,2,3}` |

The duplicate values are at indices 0 and 3. Their distance is `|3 - 0| = 3`, which satisfies `3 <= k`.

### Why remove `nums[i - k]`?

The set should contain only the previous `k` elements before checking the next current element. Once the window advances, the element at index `i - k` is too far away and must be removed.

For example, with `k = 2`, after adding the value at index `2`, remove `nums[2 - 2]`, which is `nums[0]`. This leaves the two most recent values in the set.

The duplicate check happens **before** adding the current value. That ensures the set represents earlier elements, not the current element itself.

### Complexity analysis

- **Time:** O(n) average — one array traversal; HashSet `contains`, `add`, and `remove` are average O(1).
- **Auxiliary space:** O(min(n, k)) — the set stores at most the recent `k` distinct values (or fewer if the array is shorter).

### Key learning

- The HashSet represents the recent sliding window.
- Check for a duplicate before adding the current element.
- `nums[i - k]` identifies the outgoing value when shrinking the window.
- Java: `contains`, `add`, `remove`, `size()`.
- JavaScript: `has`, `add`, `delete`, `size`.
- **Pattern:** Sliding Window + HashSet.

---

## Current topic progress — Arrays

| Completed problem | Main pattern |
|---|---|
| #1 Two Sum | HashMap (solution notes pending) |
| #217 Contains Duplicate | HashSet |
| #219 Contains Duplicate II | Sliding Window + HashSet |
