# Bubble Sorting
  Bubble Sort is a simple comparison-based sorting algorithm that repeatedly swaps adjacent elements if they are in the wrong order. This process continues until the array is fully sorted.
  - Algorithm:
     - Step 1: Start by comparing the first and second elements in the array.
     - Step 2: If the first element is greater than the second, swap them.
     - Step 3: Move to the next adjacent pair and repeat the comparison/swapping process until reaching the last element.
     - Step 4: If swaps occur, Repeat the entire process for N - 1 passes (since the last element gets sorted after each pass).
     - Step 5: If no swaps occur in a complete pass, the list is already sorted, and we can break the loop early.
  - Time Complexity

    | Case | Time Complexity | Explanation |
    | - | - | - |
    | Best Case (Already Sorted) | O(N) | Only one pass, no swaps needed (early exit) |
    | Worst Case (Reverse Sorted) | O(N²) | Maximum comparisons and swaps required |
    | Average Case | O(N²) | Every element is compared approximately N times |
  - Space Complexity: O(1) (Constant Space) Bubble Sort is an in-place algorithm (does not use extra memory).