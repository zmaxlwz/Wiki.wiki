## B+ tree

* B+ tree is used for indexes in databases.
* Every internal node only contains keys, and each leaf node contains both keys and data.
* Each leaf node is linked by pointers, for easy linear search in neighboring regions.
* The height of the tree is small, only 4-5 levels, and each internal nodes contains hundreds of keys.
* If there are k keys in one internal node, then there will be k+1 branches from this node.
* Assuming the number of keys in one internal node is n, then f/2 <= n <= f, where f is the max capacity.

