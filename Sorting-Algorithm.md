Welcome to the Sorting Algorithms wiki!
# Big O notation
- O(1)
   - O(1) means the time to access something is independent of the number of items in the collection. 
   - O(1) does not necessarily mean "quickly". It means that the time it takes is constant
   - An example of O(1) would be an Array-List accessing its element with index.

- O(N)
   - It would mean the time to access an item is a proportional to the number (N) of items in the collection.

- O(N²)
   - It denotes an algorithm whose growth doubles with each addition to the input data set. 

- O(2ⁿ)
   - It would mean the time to access an item is a proportional to the number (N) of items in the collection.
   - Mainly those involving exponential growth, recursion, and combinatorial problems. Here are some key algorithms and concepts where O(2ⁿ) time complexity or 2ⁿ pattern occurs: Hanoi Tower and Fibonacci series.

- O(log N) 
   - It would mean  means that the running time grows in proportion to the logarithm of the input size.
   - Produces a growth curve that peaks at the beginning and slowly flattens out as the size of the data sets increase.
   - Doubling the size of the input data set has little effect on its growth
   - Log2  demonstrates an algorithm that runs in log2(n). Notice the post operation of the for loop multiples the current value of i by 2, so i goes from 1 to 2 to 4 to 8 to 16 to 32 ... 
  - Binary search is a best example. Binary search divides the search space by 2 in each step, reducing the number of elements to check exponentially.
      - Example: Find X = 9 in the sorted array [1, 3, 5, 7, 9, 11, 13, 15].
         - Middle element: 7 (too small, search right half)
         - New range: [9, 11, 13, 15], Middle = 11 (too big, search left half)
         - New range: [9], Middle = 9 (Found!)

# Sorting Algorithms
- ## Bubble Sorting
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
- ## Merge Sorting
   Merge Sort is a divide and conquer sorting algorithm that recursively divides the array into two halves, sorts them, and then merges them back together. It is stable and efficient for large datasets.
  - Algorithm
     - Divide: Recursively split the array into two halves until each subarray has one element.
     - Conquer: Recursively sort each half.
     - Merge: Combine the sorted halves into a single sorted array.
  - Time Complexity
     - Divide step: Recursively splits array into two halves → O(log N)
     - Merge step: Merging takes O(N)
     - Total complexity: O(N log N)
  - Space Complexity
    | Approach | Space Complexity | Explanation |
    |-------|-----|---------|
    | Recursive Merge Sort | O(N) | Extra space used for merging subarrays |
    | Iterative Merge Sort | O(1) | Use the same array |

- ## Insertion Sorting
   Insertion Sort is a simple and efficient sorting algorithm that builds the sorted array one element at a time by inserting each element into its correct position. It is commonly used for small datasets or nearly sorted data.
   - Algorithm
      - Insertion sort involves finding the right place for a given element in a sorted list.
      - At first, we compare the first two elements and sort them by comparing them. 
      - Then we pick the third element and find its proper position among the previous two sorted elements. 
      - This procedure repeats till the last element. 
  - Time Complexity
    | Case | Time Complexity | Explanation |
    | - | - | - |
    | Best Case (Already Sorted) | O(N) | Only one pass, no swaps needed (early exit) |
    | Worst Case (Reverse Sorted) | O(N²) | Maximum comparisons and swaps required |
    | Average Case | O(N²) | Every element is compared approximately N times |
  - Space Complexity: O(1): Insertion Sort is an in-place sorting algorithm, meaning it does not require extra memory except Only a few extra variables are used
- ## Selection Sorting
   Selection Sort is a simple, in-place sorting algorithm that repeatedly finds the smallest element and swaps it with the first unsorted element. It is not stable but is useful when memory usage is a concern..
   - Algorithm
      - Set the initial unsorted index to 0 (indicating the first unsorted element).
      - Identify the smallest element in the unsorted portion of the array (from the unsorted index to the end).
      - Swap the smallest element with the first unsorted element.
      - Increment the unsorted index by 1 and repeat the process until the entire array is sorted.
   - Time Complexity
     | Case | Time Complexity | Explanation |
     | - | - | - |
     | Best Case (Already Sorted) | O(N) | No early termination (still finds min element each time) |
     | Worst Case (Reverse Sorted) | O(N²) | Every element must be compared to find the minimum |
     | Average Case | O(N²) | About N/2 comparisons per element |
   - Space Complexity: O(1): Selection Sort is an in-place sorting algorithm, meaning it does not require extra memory.
- ## Quick Sorting
   Quick Sort is a divide-and-conquer sorting algorithm that selects a pivot element, partitions the array around the pivot, and recursively sorts the left and right subarrays. It is one of the fastest sorting algorithms for large datasets.
   - Algorithm
      -  Partition the array:
         - Select a pivot element.
         - Initialize the partition index at 0.
         - Iterate through the array:
         - If an element is smaller than the pivot, 
            - swap it with the element at the partition index.
            - Increment the partition index after each swap.
         - Return the partition index as the pivot’s final position.
      -  Recursively apply Quick Sort to the left and right subarrays based on the partition index.

Repeat the process until the entire array is sorted.
   - Time Complexity
     | Case | Time Complexity | Explanation |
     | - | - | - |
     | Best Case (Balanced) |O(N log N) | Pivot divides array evenly |
     | Worst Case (Unbalanced) | O(N²) | Pivot is always the smallest or largest element |
     | Average Case | O(N log N) | Random pivots typically create balanced splits |

       - The array is split into log N levels (recursion depth).
       - Each level requires O(N) operations to partition the array.
       - Total work = O(N log N)
   - Space Complexity: O(1): Quick Sort is an in-place sorting algorithm, meaning it does not require extra memory.
# Summary
|Sorting Algorithm | Time Complexity (Best) | Time Complexity (Worst) | Space Complexity | Stable? | Best Use Case |
| -- | -- | -- | -- | -- | -- |
| Bubble Sort | O(N) | O(N²) | O(1) | Yes | Small datasets, simple cases |
| Insertion Sort| O(N) | O(N²) | O(1) | Yes | Small or nearly sorted data |
| Selection Sort| O(N²)	| O(N²) | O(1) | No | Small datasets, memory-limited cases |
| Merge Sort| O(N log N) | O(N log N) | O(N) | Yes | Large datasets, linked lists |
| Quick Sort| O(N log N) | O(N²) | O(log N) (recursive) | No | General-purpose, large datasets |