class Solution:
    def longestSubarray(self, arr, k):
        # dictionary to store (prefix_sum: first_occurrence_index)
        prefix_map = {}
        current_sum = 0
        max_length = 0
        
        for i in range(len(arr)):
            current_sum += arr[i]
            
            # Case 1: The current prefix itself equals k
            if current_sum == k:
                max_length = i + 1
            
            # Case 2: Check if (current_sum - k) has occurred before
            # If it has, the elements between that index and 'i' sum to k
            diff = current_sum - k
            if diff in prefix_map:
                max_length = max(max_length, i - prefix_map[diff])
            
            # Case 3: Store current_sum in map if it's not already there
            # We only store the FIRST occurrence to keep the subarray as long as possible
            if current_sum not in prefix_map:
                prefix_map[current_sum] = i
                
        return max_length
