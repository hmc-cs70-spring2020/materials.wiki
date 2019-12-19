Suppose we want to write a summation for the following loop: 

```
int total = 0;
for(int i = 1; i <= N; i += 2) {
    for (j = 1; j <= i; ++j) {
        total++;
    }
}

cout << total << endl;
```

If we "unwrap" what will happen in this code, we get: 

```
i     j     value
=================
1     1     1
3     1     1
3     2     1
3     3     1
5     1     1
5     2     1
5     3     1
5     4     1
5     5     1
7     1     1
...   ...  ...
N     N     1
```

Using methods we've seen previously, we would write the _inner_ summation as: 

![\sum_{j=1}^i 1](https://latex.codecogs.com/gif.latex?%5Csum_%7Bj%3D1%7D%5Ei%201)

We run into trouble with the outer loop, though. Summation loop variables can only increase by 1, but `i` increases by 2. 

To get around that, we need a **change of variables**. 

**Step 1**: Define a substitute variable that will "stand in" for `i` but that will behave the right way for a summation. That means that it will start at 1 and will increase by 1 each time through the loop. We typically give this variable a name that shows it's related to the original loop variable from our code. In this example, we'll call it `i'`. 


**Step 2**: Write equations for converting between `i` and `i'`.

We can unroll the relationship between `i` and `i`':

```
i'    i
========
1     1
2     3
3     5
4     7
5     9
...   ...
???   N
```

And then write equations that relate the two: 

![i = 2i' - 1](https://latex.codecogs.com/gif.latex?i%20%3D%202i%27%20-%201)

![i' =  \frac{i+1}{2}](https://latex.codecogs.com/gif.latex?i%27%20%3D%20%5Cfrac%7Bi&plus;1%7D%7B2%7D)

Now we can solve for `i'` when `i = N` :

![{i}' = \frac{i+1}{2} = \frac{N+1}{2}](https://latex.codecogs.com/gif.latex?%5Cfrac%7BN&plus;1%7D%7B2%7D)

**Step 3**: Re-write the summation in terms of `i'`

The outer summation can now be written with `i'`, starting at `1` and going to `N+1/2`:

![\sum_{i'=1}^{(N+1)/2}\sum_{j=1}^i 1](https://latex.codecogs.com/gif.latex?%5Csum_%7Bi%27%3D1%7D%5E%7B%28N&plus;1%29/2%7D%5Csum_%7Bj%3D1%7D%5Ei%201)

But the inner loop still uses `i`, and `i` isn't defined in our summation. We replace it with the equivalent expression using `i'`, which is `2i' - 1`: 

![\sum_{i'=1}^{(N+1)/2}\sum_{j=1}^{2i'-1} 1](https://latex.codecogs.com/gif.latex?%5Csum_%7Bi%27%3D1%7D%5E%7B%28N&plus;1%29/2%7D%5Csum_%7Bj%3D1%7D%5E%7B2i%27-1%7D%201)