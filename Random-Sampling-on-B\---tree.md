## Random Sampling on B+ tree

These methods are from [Frank Olken's thesis](http://courses.cs.washington.edu/courses/cse590q/05au/papers/Olken-Sampling.pdf).

* Iterative Random Sampling: 
Begin from the root of a B+ tree, follow a random branch from each internal node along a path down to leaf, and compute the accept/reject probability when following the path, finally, select a random data record from the leaf node, and use the accept/reject sampling method to determine if select or drop this sample. To select k samples, need to repeat this process for n times, where n >= k, until k samples are collected.

* Iterative abort-early:
The difference between this method and the algorithm above is that in each internal node along a path, this algorithm will run accept/reject method, if it is a reject, this iteration will be aborted early.

* Batch Random Sampling:
It is the batch version of Iterative Random Sampling. Rather than follow a single path in each iteration, this algorithm will generate a multinomial probability vector for each branch in an internal node, and follow each branch with a non-zero probability simultaneously.

* Batch abort-early:
It is the batch version of Iterative abort-early algorithm. The difference between this algorithm and Batch Random Sampling is that this algorithm will abort early for some paths.

