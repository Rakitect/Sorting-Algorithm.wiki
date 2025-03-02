Welcome to the Sorting Algorithms wiki!
## Big O notation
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


