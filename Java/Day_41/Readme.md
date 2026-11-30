# LeetCode 2215 – Find the Difference of Two Arrays

**Difficulty:** Easy

## Problem
Find the distinct elements that exist in the first array but not the second, and vice versa.

## Approach
1. Create two HashSets.
2. Store the elements of both arrays.
3. Find elements in the first set that are absent from the second.
4. Find elements in the second set that are absent from the first.
5. Store the results in two ArrayLists.
6. Return both lists.

## Java Solution

```java
import java.util.*;

class Solution {
    public List<List<Integer>> findDifference(int[] nums1, int[] nums2) {
        HashSet<Integer> set1 = new HashSet<>();
        HashSet<Integer> set2 = new HashSet<>();

        for (int num : nums1) {
            set1.add(num);
        }

        for (int num : nums2) {
            set2.add(num);
        }

        List<Integer> list1 = new ArrayList<>();
        List<Integer> list2 = new ArrayList<>();

        for (int num : set1) {
            if (!set2.contains(num)) {
                list1.add(num);
            }
        }

        for (int num : set2) {
            if (!set1.contains(num)) {
                list2.add(num);
            }
        }

        return Arrays.asList(list1, list2);
    }
}
```

## Complexity
- Time Complexity: O(n + m) average.
- Space Complexity: O(n + m).

## Key Learning
- HashSet
- add()
- contains()
- ArrayList
- Finding unique elements