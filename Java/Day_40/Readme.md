# LeetCode 1389 – Create Target Array in the Given Order

**Difficulty:** Easy

## Problem
Create a target array by inserting each element from the nums array at its corresponding position in the index array.

## Approach
1. Create an empty ArrayList.
2. Traverse the nums array.
3. Insert each element at its specified index.
4. Create a new integer array.
5. Copy the ArrayList elements into the result array.
6. Return the result.

## Java Solution

```java
import java.util.ArrayList;

class Solution {
    public int[] createTargetArray(int[] nums, int[] index) {
        ArrayList<Integer> list = new ArrayList<>();

        for (int i = 0; i < nums.length; i++) {
            list.add(index[i], nums[i]);
        }

        int[] result = new int[list.size()];

        for (int i = 0; i < list.size(); i++) {
            result[i] = list.get(i);
        }

        return result;
    }
}
```

## Complexity
- Time Complexity: O(n²)
- Space Complexity: O(n)

## Key Learning
- ArrayList
- add(index, value)
- get(index)
- size()
- Converting ArrayList into an array