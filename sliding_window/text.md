
1. Fixed-Size Window

Use this when the problem specifies a constant window length k (such as maximum sum or average of k consecutive elements).
• Initialize: Compute the result for the first k elements and record it as your initial best answer.
• Slide: Move both window boundaries forward by one step at a time.
• Update incrementally: Subtract the element leaving the left side and add the new element entering on the right.
• Track: Update your best result after each shift.

2. Variable-Size Window (Expand & Shrink)

Use this when finding the longest, shortest, or valid contiguous range that satisfies a condition (such as longest substring without repeating characters or minimum subarray meeting a target).
• Expand (right pointer): Advance right to include a new element and update your window state.
• Shrink (left pointer): While the window violates the problem condition (or is valid and you want a smaller window), update state to remove arr[left] and increment left.
• Record: Update the answer when the window meets the target criteria.


3. Auxiliary Data Structures

Use hash maps, hash sets, or frequency arrays alongside pointers when tracking uniqueness, character counts, or window extrema:
• Uniqueness / At most K distinct: Track counts per element/character and shrink from the left whenever distinct count or duplicate count exceeds the limit.
• Target matching (e.g., anagrams or minimum window substring): Track required counts versus current window counts to know when all conditions are satisfied.
