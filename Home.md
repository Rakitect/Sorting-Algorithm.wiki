Welcome to the Sorting Algorithms wiki!
## Big O notation
*  O(1)
   * O(1) means the time to access something is independent of the number of items in the collection. 
   *  O(1) does not necessarily mean "quickly". It means that the time it takes is constant
   * An example of O(1) would be an ArrayList accessing its element with index.
* O(N)
   * It would mean the time to access an item is a proportional to the number (N) of items in the collection.
O(log N) 
   * It would mean  means that the running time grows in proportion to the logarithm of the input size.
   * Produces a growth curve that peaks at the beginning and slowly flattens out as the size of the data sets increase.
   * Doubling the size of the input data set has little effect on its growth
   * Log2  demonstrates an algorithm that runs in log2(n). Notice the post operation of the for loop multiples the current value of i by 2, so i goes from 1 to 2 to 4 to 8 to 16 to 32 ... 
`  for(int i = 0; i < n; i = i * 2)`
  `{`
[SortingMethod.pdf](https://github.com/user-attachments/files/18814698/SortingMethod.pdf)

     `print(“%d”,i);`
  `}`

