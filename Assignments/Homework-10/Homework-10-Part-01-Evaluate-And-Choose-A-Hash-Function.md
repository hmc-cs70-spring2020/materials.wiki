## Background

Although your hash table will store arbitrary elements, you'll ultimately use a hash table of strings to implement a
spell-checker. To do so, you'll need to provide a function to hash strings. Your hash function *must* have the following
signature:

```c++
size_t myhash(const std::string& s)
```

The function is already declared in the header `stringhash.hpp`. You will add code to define it in `stringhash.cpp`.

You are not expected to devise your own hashing strategy from scratch. Instead, you'll find and evaluate existing hash functions. 

## To complete this part of the assignment

- **Find hash functions.** Find (at least) three hash functions on strings and add their implementations to `stringhash.cpp` (replacing the three dummy functions currently there). Be sure to update the contents of the `hashInfo` list at the bottom of `stringhash.cpp`, as described in the comment above `hashInfo`.

    * You may copy code from any source for the hash functions _except_ for (1) the work of prior CS 70 students and (2) the STL's `std::hash` function. For example, the lecture notes describe one simple yet effective hash function for strings (and you can find many more examples in textbooks and online). However, if you do a web search for hash functions, you will need to be careful not to copy implementation code for hash *tables* themselves. 

    * Remember that whenever you use code that you have not written yourselves (such as your hash function or the `primes` functions), you must include proper attribution. Failing to do so is plagiarism and is an honor code violation.

- **Determine hash function properties.** Use the provided `stringhash-test` program to determine properties of your selected hash functions. You can build it using `make stringhash-test`.

    * The `stringhash-test` program takes two command-line arguments: (1) a desired number of hash table buckets to simulate, and (2) the file name of dictionary of words. We have provided three files of words: `smalldict.words` (about 350 words), `ispell.words` (about 35,000 words), and `web2` (about 250,000 words) in `/home/student/data`.  

    * The hash-function testing code gives some "avalanche" information about hash functions.  One of the properties we'd like hash functions to have is that they destroy patterns in the input. But if very similar keys produce very similar hash values, then in a situation where we're hashing values with only slight differences, we might not get a nice uniform distribution out. 
    
        The avalanche test is telling you: "if we hash a string of a specific length and then change one bit at random, how different is the new hash value from the original hash value (in terms of the average number of bits in the 64-bit number that change)?" 

        All other things being equal, we'd prefer small changes to the input to produce big changes in the hash value.  But hashing speed and the spread of hash values also impact the performance of a hash table.
        
    * To get useful information about the relative speed of your three hash functions, make sure you do your final testing with a reasonably large dictionary (e.g., `ispell.words`). Otherwise, you'll probably find that (because computers are fast) a small number of words can be hashed in 0 ms (rounded to the closest millisecond) regardless of the algorithm used.

- **Choose and Explain.** Using these results, select one of your hash functions to use in the rest of the assignment. Briefly document the rationale for your choice of hash function in `mainpage.dox`. 

## Next Step

Move on to the next step of this assignment.

[[Part 2: HashSet Design|Homework-10-Part-02-HashSet-Design]]
