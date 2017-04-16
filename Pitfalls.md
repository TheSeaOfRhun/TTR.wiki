A list of pitfalls in the configuration interface should be taken note of. Also, a bug in the implementation of the `BM25` document distance algorithm is explained here.

1. Specifying the stop-words-file does not switch on the *removal of
   stop words*. It has to be switched on by another specification (See
   the parameters `[u]` and `[v]` in [Indexing](https://github.com/TheSeaOfRhun/TTR/wiki/Indexing)).

2. Specifying a models parameter through a single specification,
   dubbed as *term frequency normalization* is confusing because
   models have more than one parameter to be set and the parameters
   themselves can range from fractions to large integers. This kind of
   specification does not stipulate that the user also mention the
   model for which it is meant. (See `[i]` in [Search](https://github.com/TheSeaOfRhun/TTR/wiki/Search) for a table of
   values.)

3. Specifying the tags to *process* does not implicitly exclude the
   remaining tags from being processed. The set of *do not process*
   items, has to be specified again as a list of things to *skip*. It
   is unclear what would happend if the two lists have items in
   common, or, one of the lists is empty. (See `[x]`, `[y]` in [Indexing](https://github.com/TheSeaOfRhun/TTR/wiki/Indexing),
   and, `[n]`, `[o]` in [Search](https://github.com/TheSeaOfRhun/TTR/wiki/Search))

4. Two models in Terrier-4.0, named `BM25` and `TF_IDF` is a source of
   confusion. The `BM25` has two unconventional variations (which I
   label `A` and `B`) in the source code [BM25.java](https://github.com/TheSeaOfRhun/TTR/blob/master/src/core/org/terrier/matching/models/BM25.java) which I cannot trace
   to any IR literature. In type `A` the constant `K1` is absent from the
   numerator, and, in type `B` a factor `2 * tf` is present in the
   denominator (`K = c + tf` is set, and then the expression `K + tf`
   shows up, which reduces to `c + 2 * tf`). It could either be a bug,
   or, a tweak to improve performance, as is often done to tune a 
   algorithm. Lastly, the `TF_IDF` model is actually a
   variation of the `BM25` formula as shown.

   Note that there are two polymorphic functions (one deprecated) that
   implement the two types of `BM25`; `A` and `B` in `BM25.java`. Which means either of the two could be executed, depending on configuration parameters that the user may be unaware of.

```   
   BM25 (A)
   
   k1 = 1.2
   k3 = 8.0
   b  = 0.75
   w  = tf / (k1 * (1.0 - b + b * (dl / adl)) + tf) * log((N - n + 0.5) / (n + 0.5)) * (((k3 + 1.0) * tfq) / (k3 + tfq))
```

```       
   BM25 (B)
   
   k1 = 1.2
   k3 = 8.0
   b  = 0.75
   w  = ((k1 + 1.0) * tf) / (k1 * (1.0 - b + b * (dl / adl)) + 2.0 * tf) * log((N - n + 0.5) / (n + 0.5))  * (((k3 + 1.0) * tfq) / (k3 + tfq))
```

```
   TF_IDF
   
   k1 = 1.2
   b  = 0.75
   w  = (k1 * tf) / (k1 * (1.0 - b + b * (dl / adl)) + tf) * log((N / n) + 1.0)
```
