## Background

In this step, you will implement the `HashSet` member functions that give information about the performance of your class. All of the functions implemented in this step must execute in O(1) expected amortized time.

## To complete this part of the assignment

- **Implement functions.** Implement `buckets()`, `reallocations()`, `collisions()`, and `maximal()`.

    * Note that all four of these functions will change whenever the hash table expands. In particular, `collisions` and `maximal` are statistics relating to the *current* hash table representation. When a hash table is resized, throw away any data you were storing for these values and start over at zero. 

    * If you use an open addressing representation, `collisions` should only care about the first non-empty bucket.

    *  The required function `maximal` does not need to return the precise length of the longest chain (separate chaining) or the precise length of the longest cluster (linear probing) in the table.  

        It's too expensive to calculate the length of the actual longest `std::forward_list` in a separate chaining hash table (particularly since forward_lists save space by not having a size data member) or to calculate the size of the actual biggest cluster in an open-addressing table.

        But we can get a lower bound on chain length/cluster size by counting how many steps each insert/exists takes (walking down a list or probing buckets), keeping track of the maximum number of steps observed in any single operation, and returning that as the result of `maximal()`. More precisely, keep track of the maximal number of steps-observed-since-the-last-hash-table-resize.

- **Implement `showStatistics`.** Implement a `std::ostream& showStatistics(std::ostream& out) const` member function that prints information about the hash table in the format `n expansions, load factor f, c collisions, longest run l`  (where `n`, `c`, and `l` are integers, and `f` is a `double`), followed by a newline.

## Helpful Hints

* If you get excessive numbers of collisions, be sure your hash function is returning values that are well spread out.  Test it with "nearby" values such as *aaa*,  *aab*, *baa*, and so forth.

* You might wonder how a `const` method for searching your hash table can update the hash table statistics for `maximal`, since `const` methods aren't supposed to change their object.

     C++ has an escape hatch for exactly this purpose.  If you declare a data member as `mutable` in your header file, e.g.,  

    ```c++
    mutable size_t maximal_;
    ```
 
    then the compiler will let you update it even within a const method. This is very useful for cases like we have here, where calling `exists` shouldn't change the observable behavior of the set (in terms of what is or is not in the set), but we do want it to update private bookkeeping information. 
    
    (There's also a more general const_cast operator that lets you totally ignore constness whenever you want, but that's overkill here.)

## Next Step

Move on to the next step of this assignment.

[[Part 6: Survey|Homework-10-Part-06-Survey]]
