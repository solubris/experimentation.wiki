# Object clone() vs copy()

## Hypothesis

Using the native clone is faster than explicit copy

## Rationale

The native clone can use a system memcpy which is very efficient.
The manual copy (which means creating a new class and copying over all the fields) could be much less efficient since constructors and getters must be called.

There are different ways to do the manual copy:
- copy constructor
- builder
- setters (on mutable object)

## Experiments

Using JMH the following experiments were devised:

### small

Clones/copies a small object with 4 fields

### small

Clones/copies a small object with 8 fields

### small

Clones/copies a small object with 16 fields

### Strategies

- CLONE
- CONSTRUCTOR_COPY_ALL_ARGS
- CONSTRUCTOR_COPY_ONE_ARG
- BUILDER_COPY_ALL_ARGS
- BUILDER_COPY_ONE_ARG
- BUILDER_COPY_WITH_REUSE


## Results

CloningBench

```bench::CloningBench
JDK    Benchmark                           (strategy)  Mode  Cnt   Score   Error  Units
JDK.11 CloningBench.large                       CLONE  avgt   15  32.896 ± 0.674  ns/op
JDK.11 CloningBench.large       BUILDER_COPY_ALL_ARGS  avgt   15  48.222 ± 6.368  ns/op
JDK.11 CloningBench.large        BUILDER_COPY_ONE_ARG  avgt   15  41.804 ± 1.374  ns/op
JDK.11 CloningBench.large     BUILDER_COPY_WITH_REUSE  avgt   15  44.601 ± 1.518  ns/op
JDK.11 CloningBench.large    CONSTRUCTOR_COPY_ONE_ARG  avgt   15  38.163 ± 0.989  ns/op
JDK.11 CloningBench.large   CONSTRUCTOR_COPY_ALL_ARGS  avgt   15  36.383 ± 0.567  ns/op
JDK.11 CloningBench.medium                      CLONE  avgt   15  12.753 ± 0.187  ns/op
JDK.11 CloningBench.medium      BUILDER_COPY_ALL_ARGS  avgt   15  14.330 ± 0.257  ns/op
JDK.11 CloningBench.medium       BUILDER_COPY_ONE_ARG  avgt   15  14.290 ± 0.219  ns/op
JDK.11 CloningBench.medium    BUILDER_COPY_WITH_REUSE  avgt   15  14.428 ± 0.188  ns/op
JDK.11 CloningBench.medium   CONSTRUCTOR_COPY_ONE_ARG  avgt   15  14.212 ± 0.269  ns/op
JDK.11 CloningBench.medium  CONSTRUCTOR_COPY_ALL_ARGS  avgt   15  14.134 ± 0.252  ns/op
JDK.11 CloningBench.small                       CLONE  avgt   15   7.787 ± 0.149  ns/op
JDK.11 CloningBench.small       BUILDER_COPY_ALL_ARGS  avgt   15   8.555 ± 0.094  ns/op
JDK.11 CloningBench.small        BUILDER_COPY_ONE_ARG  avgt   15   8.445 ± 0.158  ns/op
JDK.11 CloningBench.small     BUILDER_COPY_WITH_REUSE  avgt   15   8.430 ± 0.104  ns/op
JDK.11 CloningBench.small    CONSTRUCTOR_COPY_ONE_ARG  avgt   15   8.555 ± 0.212  ns/op
JDK.11 CloningBench.small   CONSTRUCTOR_COPY_ALL_ARGS  avgt   15   8.342 ± 0.162  ns/op
JDK.14 CloningBench.large                       CLONE  avgt   15  29.675 ± 1.308  ns/op
JDK.14 CloningBench.large       BUILDER_COPY_ALL_ARGS  avgt   15  48.145 ± 1.145  ns/op
JDK.14 CloningBench.large        BUILDER_COPY_ONE_ARG  avgt   15  47.851 ± 1.211  ns/op
JDK.14 CloningBench.large     BUILDER_COPY_WITH_REUSE  avgt   15  48.368 ± 1.490  ns/op
JDK.14 CloningBench.large    CONSTRUCTOR_COPY_ONE_ARG  avgt   15  44.833 ± 1.202  ns/op
JDK.14 CloningBench.large   CONSTRUCTOR_COPY_ALL_ARGS  avgt   15  47.658 ± 1.194  ns/op
JDK.14 CloningBench.medium                      CLONE  avgt   15  13.423 ± 0.361  ns/op
JDK.14 CloningBench.medium      BUILDER_COPY_ALL_ARGS  avgt   15  14.603 ± 0.245  ns/op
JDK.14 CloningBench.medium       BUILDER_COPY_ONE_ARG  avgt   15  14.490 ± 0.178  ns/op
JDK.14 CloningBench.medium    BUILDER_COPY_WITH_REUSE  avgt   15  15.755 ± 0.552  ns/op
JDK.14 CloningBench.medium   CONSTRUCTOR_COPY_ONE_ARG  avgt   15  16.038 ± 1.547  ns/op
JDK.14 CloningBench.medium  CONSTRUCTOR_COPY_ALL_ARGS  avgt   15  14.831 ± 0.266  ns/op
JDK.14 CloningBench.small                       CLONE  avgt   15   7.776 ± 0.148  ns/op
JDK.14 CloningBench.small       BUILDER_COPY_ALL_ARGS  avgt   15   8.328 ± 0.132  ns/op
JDK.14 CloningBench.small        BUILDER_COPY_ONE_ARG  avgt   15   8.368 ± 0.144  ns/op
JDK.14 CloningBench.small     BUILDER_COPY_WITH_REUSE  avgt   15   8.370 ± 0.256  ns/op
JDK.14 CloningBench.small    CONSTRUCTOR_COPY_ONE_ARG  avgt   15   8.463 ± 0.197  ns/op
JDK.14 CloningBench.small   CONSTRUCTOR_COPY_ALL_ARGS  avgt   15   8.356 ± 0.149  ns/op
JDK.17 CloningBench.large                       CLONE  avgt   15  33.639 ± 0.934  ns/op
JDK.17 CloningBench.large       BUILDER_COPY_ALL_ARGS  avgt   15  42.043 ± 1.160  ns/op
JDK.17 CloningBench.large        BUILDER_COPY_ONE_ARG  avgt   15  41.166 ± 2.207  ns/op
JDK.17 CloningBench.large     BUILDER_COPY_WITH_REUSE  avgt   15  42.235 ± 1.541  ns/op
JDK.17 CloningBench.large    CONSTRUCTOR_COPY_ONE_ARG  avgt   15  34.322 ± 1.238  ns/op
JDK.17 CloningBench.large   CONSTRUCTOR_COPY_ALL_ARGS  avgt   15  36.309 ± 1.032  ns/op
JDK.17 CloningBench.medium                      CLONE  avgt   15  14.614 ± 0.165  ns/op
JDK.17 CloningBench.medium      BUILDER_COPY_ALL_ARGS  avgt   15  15.300 ± 0.159  ns/op
JDK.17 CloningBench.medium       BUILDER_COPY_ONE_ARG  avgt   15  14.956 ± 0.210  ns/op
JDK.17 CloningBench.medium    BUILDER_COPY_WITH_REUSE  avgt   15  14.979 ± 0.261  ns/op
JDK.17 CloningBench.medium   CONSTRUCTOR_COPY_ONE_ARG  avgt   15  14.991 ± 0.422  ns/op
JDK.17 CloningBench.medium  CONSTRUCTOR_COPY_ALL_ARGS  avgt   15  16.745 ± 0.397  ns/op
JDK.17 CloningBench.small                       CLONE  avgt   15   9.246 ± 0.109  ns/op
JDK.17 CloningBench.small       BUILDER_COPY_ALL_ARGS  avgt   15   9.653 ± 0.153  ns/op
JDK.17 CloningBench.small        BUILDER_COPY_ONE_ARG  avgt   15   9.679 ± 0.120  ns/op
JDK.17 CloningBench.small     BUILDER_COPY_WITH_REUSE  avgt   15   9.766 ± 0.100  ns/op
JDK.17 CloningBench.small    CONSTRUCTOR_COPY_ONE_ARG  avgt   15  10.001 ± 0.122  ns/op
JDK.17 CloningBench.small   CONSTRUCTOR_COPY_ALL_ARGS  avgt   15   9.670 ± 0.255  ns/op
JDK.8  CloningBench.large                       CLONE  avgt   15  39.502 ± 1.781  ns/op
JDK.8  CloningBench.large       BUILDER_COPY_ALL_ARGS  avgt   15  53.809 ± 1.116  ns/op
JDK.8  CloningBench.large        BUILDER_COPY_ONE_ARG  avgt   15  51.310 ± 1.350  ns/op
JDK.8  CloningBench.large     BUILDER_COPY_WITH_REUSE  avgt   15  54.775 ± 2.351  ns/op
JDK.8  CloningBench.large    CONSTRUCTOR_COPY_ONE_ARG  avgt   15  45.682 ± 1.594  ns/op
JDK.8  CloningBench.large   CONSTRUCTOR_COPY_ALL_ARGS  avgt   15  44.104 ± 3.028  ns/op
JDK.8  CloningBench.medium                      CLONE  avgt   15  16.012 ± 0.890  ns/op
JDK.8  CloningBench.medium      BUILDER_COPY_ALL_ARGS  avgt   15  16.854 ± 0.731  ns/op
JDK.8  CloningBench.medium       BUILDER_COPY_ONE_ARG  avgt   15  16.141 ± 0.655  ns/op
JDK.8  CloningBench.medium    BUILDER_COPY_WITH_REUSE  avgt   15  19.387 ± 1.124  ns/op
JDK.8  CloningBench.medium   CONSTRUCTOR_COPY_ONE_ARG  avgt   15  16.274 ± 0.834  ns/op
JDK.8  CloningBench.medium  CONSTRUCTOR_COPY_ALL_ARGS  avgt   15  15.681 ± 0.497  ns/op
JDK.8  CloningBench.small                       CLONE  avgt   15   9.346 ± 0.052  ns/op
JDK.8  CloningBench.small       BUILDER_COPY_ALL_ARGS  avgt   15   8.982 ± 0.037  ns/op
JDK.8  CloningBench.small        BUILDER_COPY_ONE_ARG  avgt   15   9.030 ± 0.060  ns/op
JDK.8  CloningBench.small     BUILDER_COPY_WITH_REUSE  avgt   15   9.010 ± 0.088  ns/op
JDK.8  CloningBench.small    CONSTRUCTOR_COPY_ONE_ARG  avgt   15   8.836 ± 0.064  ns/op
JDK.8  CloningBench.small   CONSTRUCTOR_COPY_ALL_ARGS  avgt   15   8.752 ± 0.062  ns/op
```

## Findings

### CLONE vs CONSTRUCTOR_COPY_ALL_ARGS

CONSTRUCTOR_COPY_ALL_ARGS was chosen because it was the most efficient of the other strategies.

```bench::JDK.*CloningBench.*(CLONE|CONSTRUCTOR_COPY_ALL_ARGS)
JDK    Benchmark                           (strategy)  Mode  Cnt   Score   Error  Units
JDK.11 CloningBench.large                       CLONE  avgt   15  32.896 ± 0.674  ns/op
JDK.11 CloningBench.large   CONSTRUCTOR_COPY_ALL_ARGS  avgt   15  36.383 ± 0.567  ns/op
JDK.11 CloningBench.medium                      CLONE  avgt   15  12.753 ± 0.187  ns/op
JDK.11 CloningBench.medium  CONSTRUCTOR_COPY_ALL_ARGS  avgt   15  14.134 ± 0.252  ns/op
JDK.11 CloningBench.small                       CLONE  avgt   15   7.787 ± 0.149  ns/op
JDK.11 CloningBench.small   CONSTRUCTOR_COPY_ALL_ARGS  avgt   15   8.342 ± 0.162  ns/op
JDK.14 CloningBench.large                       CLONE  avgt   15  29.675 ± 1.308  ns/op
JDK.14 CloningBench.large   CONSTRUCTOR_COPY_ALL_ARGS  avgt   15  47.658 ± 1.194  ns/op
JDK.14 CloningBench.medium                      CLONE  avgt   15  13.423 ± 0.361  ns/op
JDK.14 CloningBench.medium  CONSTRUCTOR_COPY_ALL_ARGS  avgt   15  14.831 ± 0.266  ns/op
JDK.14 CloningBench.small                       CLONE  avgt   15   7.776 ± 0.148  ns/op
JDK.14 CloningBench.small   CONSTRUCTOR_COPY_ALL_ARGS  avgt   15   8.356 ± 0.149  ns/op
JDK.17 CloningBench.large                       CLONE  avgt   15  33.639 ± 0.934  ns/op
JDK.17 CloningBench.large   CONSTRUCTOR_COPY_ALL_ARGS  avgt   15  36.309 ± 1.032  ns/op
JDK.17 CloningBench.medium                      CLONE  avgt   15  14.614 ± 0.165  ns/op
JDK.17 CloningBench.medium  CONSTRUCTOR_COPY_ALL_ARGS  avgt   15  16.745 ± 0.397  ns/op
JDK.17 CloningBench.small                       CLONE  avgt   15   9.246 ± 0.109  ns/op
JDK.17 CloningBench.small   CONSTRUCTOR_COPY_ALL_ARGS  avgt   15   9.670 ± 0.255  ns/op
JDK.8  CloningBench.large                       CLONE  avgt   15  39.502 ± 1.781  ns/op
JDK.8  CloningBench.large   CONSTRUCTOR_COPY_ALL_ARGS  avgt   15  44.104 ± 3.028  ns/op
JDK.8  CloningBench.medium                      CLONE  avgt   15  16.012 ± 0.890  ns/op
JDK.8  CloningBench.medium  CONSTRUCTOR_COPY_ALL_ARGS  avgt   15  15.681 ± 0.497  ns/op
JDK.8  CloningBench.small                       CLONE  avgt   15   9.346 ± 0.052  ns/op
JDK.8  CloningBench.small   CONSTRUCTOR_COPY_ALL_ARGS  avgt   15   8.752 ± 0.062  ns/op
```

The above results show that in some cases the clone is significantly more efficient:
- JDK 17, large
- JDK 14, large

And in all cases it is more efficient for large objects.

For medium and small object clone can be less efficient but not significantly.
Since clone is a non-standard approach and it is mostly useful for immutable objects, its not really worth using unless the object is large.
And even than, it would need to be benchmarked to prove itself.

### ALL_ARGS vs ONE_ARG


```bench::JDK.*CloningBench.*(ALL_ARGS|ONE_ARG)
JDK    Benchmark                           (strategy)  Mode  Cnt   Score   Error  Units
JDK.11 CloningBench.large       BUILDER_COPY_ALL_ARGS  avgt   15  48.222 ± 6.368  ns/op
JDK.11 CloningBench.large        BUILDER_COPY_ONE_ARG  avgt   15  41.804 ± 1.374  ns/op
JDK.11 CloningBench.large    CONSTRUCTOR_COPY_ONE_ARG  avgt   15  38.163 ± 0.989  ns/op
JDK.11 CloningBench.large   CONSTRUCTOR_COPY_ALL_ARGS  avgt   15  36.383 ± 0.567  ns/op
JDK.11 CloningBench.medium      BUILDER_COPY_ALL_ARGS  avgt   15  14.330 ± 0.257  ns/op
JDK.11 CloningBench.medium       BUILDER_COPY_ONE_ARG  avgt   15  14.290 ± 0.219  ns/op
JDK.11 CloningBench.medium   CONSTRUCTOR_COPY_ONE_ARG  avgt   15  14.212 ± 0.269  ns/op
JDK.11 CloningBench.medium  CONSTRUCTOR_COPY_ALL_ARGS  avgt   15  14.134 ± 0.252  ns/op
JDK.11 CloningBench.small       BUILDER_COPY_ALL_ARGS  avgt   15   8.555 ± 0.094  ns/op
JDK.11 CloningBench.small        BUILDER_COPY_ONE_ARG  avgt   15   8.445 ± 0.158  ns/op
JDK.11 CloningBench.small    CONSTRUCTOR_COPY_ONE_ARG  avgt   15   8.555 ± 0.212  ns/op
JDK.11 CloningBench.small   CONSTRUCTOR_COPY_ALL_ARGS  avgt   15   8.342 ± 0.162  ns/op
JDK.14 CloningBench.large       BUILDER_COPY_ALL_ARGS  avgt   15  48.145 ± 1.145  ns/op
JDK.14 CloningBench.large        BUILDER_COPY_ONE_ARG  avgt   15  47.851 ± 1.211  ns/op
JDK.14 CloningBench.large    CONSTRUCTOR_COPY_ONE_ARG  avgt   15  44.833 ± 1.202  ns/op
JDK.14 CloningBench.large   CONSTRUCTOR_COPY_ALL_ARGS  avgt   15  47.658 ± 1.194  ns/op
JDK.14 CloningBench.medium      BUILDER_COPY_ALL_ARGS  avgt   15  14.603 ± 0.245  ns/op
JDK.14 CloningBench.medium       BUILDER_COPY_ONE_ARG  avgt   15  14.490 ± 0.178  ns/op
JDK.14 CloningBench.medium   CONSTRUCTOR_COPY_ONE_ARG  avgt   15  16.038 ± 1.547  ns/op
JDK.14 CloningBench.medium  CONSTRUCTOR_COPY_ALL_ARGS  avgt   15  14.831 ± 0.266  ns/op
JDK.14 CloningBench.small       BUILDER_COPY_ALL_ARGS  avgt   15   8.328 ± 0.132  ns/op
JDK.14 CloningBench.small        BUILDER_COPY_ONE_ARG  avgt   15   8.368 ± 0.144  ns/op
JDK.14 CloningBench.small    CONSTRUCTOR_COPY_ONE_ARG  avgt   15   8.463 ± 0.197  ns/op
JDK.14 CloningBench.small   CONSTRUCTOR_COPY_ALL_ARGS  avgt   15   8.356 ± 0.149  ns/op
JDK.17 CloningBench.large       BUILDER_COPY_ALL_ARGS  avgt   15  42.043 ± 1.160  ns/op
JDK.17 CloningBench.large        BUILDER_COPY_ONE_ARG  avgt   15  41.166 ± 2.207  ns/op
JDK.17 CloningBench.large    CONSTRUCTOR_COPY_ONE_ARG  avgt   15  34.322 ± 1.238  ns/op
JDK.17 CloningBench.large   CONSTRUCTOR_COPY_ALL_ARGS  avgt   15  36.309 ± 1.032  ns/op
JDK.17 CloningBench.medium      BUILDER_COPY_ALL_ARGS  avgt   15  15.300 ± 0.159  ns/op
JDK.17 CloningBench.medium       BUILDER_COPY_ONE_ARG  avgt   15  14.956 ± 0.210  ns/op
JDK.17 CloningBench.medium   CONSTRUCTOR_COPY_ONE_ARG  avgt   15  14.991 ± 0.422  ns/op
JDK.17 CloningBench.medium  CONSTRUCTOR_COPY_ALL_ARGS  avgt   15  16.745 ± 0.397  ns/op
JDK.17 CloningBench.small       BUILDER_COPY_ALL_ARGS  avgt   15   9.653 ± 0.153  ns/op
JDK.17 CloningBench.small        BUILDER_COPY_ONE_ARG  avgt   15   9.679 ± 0.120  ns/op
JDK.17 CloningBench.small    CONSTRUCTOR_COPY_ONE_ARG  avgt   15  10.001 ± 0.122  ns/op
JDK.17 CloningBench.small   CONSTRUCTOR_COPY_ALL_ARGS  avgt   15   9.670 ± 0.255  ns/op
JDK.8  CloningBench.large       BUILDER_COPY_ALL_ARGS  avgt   15  53.809 ± 1.116  ns/op
JDK.8  CloningBench.large        BUILDER_COPY_ONE_ARG  avgt   15  51.310 ± 1.350  ns/op
JDK.8  CloningBench.large    CONSTRUCTOR_COPY_ONE_ARG  avgt   15  45.682 ± 1.594  ns/op
JDK.8  CloningBench.large   CONSTRUCTOR_COPY_ALL_ARGS  avgt   15  44.104 ± 3.028  ns/op
JDK.8  CloningBench.medium      BUILDER_COPY_ALL_ARGS  avgt   15  16.854 ± 0.731  ns/op
JDK.8  CloningBench.medium       BUILDER_COPY_ONE_ARG  avgt   15  16.141 ± 0.655  ns/op
JDK.8  CloningBench.medium   CONSTRUCTOR_COPY_ONE_ARG  avgt   15  16.274 ± 0.834  ns/op
JDK.8  CloningBench.medium  CONSTRUCTOR_COPY_ALL_ARGS  avgt   15  15.681 ± 0.497  ns/op
JDK.8  CloningBench.small       BUILDER_COPY_ALL_ARGS  avgt   15   8.982 ± 0.037  ns/op
JDK.8  CloningBench.small        BUILDER_COPY_ONE_ARG  avgt   15   9.030 ± 0.060  ns/op
JDK.8  CloningBench.small    CONSTRUCTOR_COPY_ONE_ARG  avgt   15   8.836 ± 0.064  ns/op
JDK.8  CloningBench.small   CONSTRUCTOR_COPY_ALL_ARGS  avgt   15   8.752 ± 0.062  ns/op
```


### BUILDER vs CONSTRUCTOR


### BUILDER_REUSE



## Discussion



## Conclusions

The jdk seems to very good at optimising the code, so none of these strategies show a significant advantage.
There might a case to use clone for large objects, but the scenario would need to be benchmarked to see if it indeed did help.

Summary:
- Clone is only worth considering for medium to large objects (objects with 8+ fields)
- Using an all arg constructor over single arg has little impact
- Using a builder does have an impact especially for smaller objects, but it's not significant
- Reusing the builder can make it slower, so it's not really worth considering (except where its reused locally or to minimise gc)
