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
JDK    Benchmark                           (strategy)   Mode  Cnt     Score    Error  Units
JDK.11 CloningBench.large                       CLONE  thrpt   15   318.217 ± 15.103  ops/s
JDK.11 CloningBench.large       BUILDER_COPY_ALL_ARGS  thrpt   15   259.168 ± 12.698  ops/s
JDK.11 CloningBench.large        BUILDER_COPY_ONE_ARG  thrpt   15   245.348 ± 17.806  ops/s
JDK.11 CloningBench.large     BUILDER_COPY_WITH_REUSE  thrpt   15   252.849 ± 12.987  ops/s
JDK.11 CloningBench.large    CONSTRUCTOR_COPY_ONE_ARG  thrpt   15   292.195 ± 10.734  ops/s
JDK.11 CloningBench.large   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15   293.023 ± 10.376  ops/s
JDK.11 CloningBench.medium                      CLONE  thrpt   15   845.166 ± 21.083  ops/s
JDK.11 CloningBench.medium      BUILDER_COPY_ALL_ARGS  thrpt   15   798.560 ± 10.188  ops/s
JDK.11 CloningBench.medium       BUILDER_COPY_ONE_ARG  thrpt   15   772.846 ± 12.079  ops/s
JDK.11 CloningBench.medium    BUILDER_COPY_WITH_REUSE  thrpt   15   753.236 ± 28.611  ops/s
JDK.11 CloningBench.medium   CONSTRUCTOR_COPY_ONE_ARG  thrpt   15   786.382 ± 25.551  ops/s
JDK.11 CloningBench.medium  CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15   772.811 ± 26.829  ops/s
JDK.11 CloningBench.small                       CLONE  thrpt   15  1359.142 ± 26.215  ops/s
JDK.11 CloningBench.small       BUILDER_COPY_ALL_ARGS  thrpt   15  1329.480 ± 30.589  ops/s
JDK.11 CloningBench.small        BUILDER_COPY_ONE_ARG  thrpt   15  1345.714 ± 11.497  ops/s
JDK.11 CloningBench.small     BUILDER_COPY_WITH_REUSE  thrpt   15  1364.948 ± 14.319  ops/s
JDK.11 CloningBench.small    CONSTRUCTOR_COPY_ONE_ARG  thrpt   15  1287.669 ± 81.128  ops/s
JDK.11 CloningBench.small   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15  1310.827 ± 11.078  ops/s
JDK.14 CloningBench.large                       CLONE  thrpt   15   277.686 ± 11.883  ops/s
JDK.14 CloningBench.large       BUILDER_COPY_ALL_ARGS  thrpt   15   190.830 ±  8.541  ops/s
JDK.14 CloningBench.large        BUILDER_COPY_ONE_ARG  thrpt   15   201.437 ±  7.333  ops/s
JDK.14 CloningBench.large     BUILDER_COPY_WITH_REUSE  thrpt   15   186.294 ±  3.383  ops/s
JDK.14 CloningBench.large    CONSTRUCTOR_COPY_ONE_ARG  thrpt   15   188.581 ±  8.244  ops/s
JDK.14 CloningBench.large   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15   188.796 ±  7.891  ops/s
JDK.14 CloningBench.medium                      CLONE  thrpt   15   626.497 ± 11.420  ops/s
JDK.14 CloningBench.medium      BUILDER_COPY_ALL_ARGS  thrpt   15   652.581 ± 12.434  ops/s
JDK.14 CloningBench.medium       BUILDER_COPY_ONE_ARG  thrpt   15   628.833 ± 11.408  ops/s
JDK.14 CloningBench.medium    BUILDER_COPY_WITH_REUSE  thrpt   15   566.852 ± 22.032  ops/s
JDK.14 CloningBench.medium   CONSTRUCTOR_COPY_ONE_ARG  thrpt   15   655.725 ±  7.426  ops/s
JDK.14 CloningBench.medium  CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15   653.997 ±  6.838  ops/s
JDK.14 CloningBench.small                       CLONE  thrpt   15  1210.231 ±  5.108  ops/s
JDK.14 CloningBench.small       BUILDER_COPY_ALL_ARGS  thrpt   15  1137.449 ±  9.388  ops/s
JDK.14 CloningBench.small        BUILDER_COPY_ONE_ARG  thrpt   15  1135.713 ±  9.226  ops/s
JDK.14 CloningBench.small     BUILDER_COPY_WITH_REUSE  thrpt   15  1139.502 ±  6.744  ops/s
JDK.14 CloningBench.small    CONSTRUCTOR_COPY_ONE_ARG  thrpt   15  1087.653 ±  5.143  ops/s
JDK.14 CloningBench.small   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15  1088.041 ±  6.646  ops/s
JDK.17 CloningBench.large                       CLONE  thrpt   15   334.930 ± 21.068  ops/s
JDK.17 CloningBench.large       BUILDER_COPY_ALL_ARGS  thrpt   15   222.669 ± 13.423  ops/s
JDK.17 CloningBench.large        BUILDER_COPY_ONE_ARG  thrpt   15   218.165 ±  9.894  ops/s
JDK.17 CloningBench.large     BUILDER_COPY_WITH_REUSE  thrpt   15   211.476 ±  8.652  ops/s
JDK.17 CloningBench.large    CONSTRUCTOR_COPY_ONE_ARG  thrpt   15   251.493 ± 17.948  ops/s
JDK.17 CloningBench.large   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15   224.074 ± 14.795  ops/s
JDK.17 CloningBench.medium                      CLONE  thrpt   15   645.906 ± 39.644  ops/s
JDK.17 CloningBench.medium      BUILDER_COPY_ALL_ARGS  thrpt   15   631.787 ± 31.633  ops/s
JDK.17 CloningBench.medium       BUILDER_COPY_ONE_ARG  thrpt   15   605.667 ± 36.281  ops/s
JDK.17 CloningBench.medium    BUILDER_COPY_WITH_REUSE  thrpt   15   636.964 ± 44.579  ops/s
JDK.17 CloningBench.medium   CONSTRUCTOR_COPY_ONE_ARG  thrpt   15   612.960 ± 33.990  ops/s
JDK.17 CloningBench.medium  CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15   552.752 ± 37.837  ops/s
JDK.17 CloningBench.small                       CLONE  thrpt   15  1289.753 ± 40.991  ops/s
JDK.17 CloningBench.small       BUILDER_COPY_ALL_ARGS  thrpt   15  1186.277 ± 46.820  ops/s
JDK.17 CloningBench.small        BUILDER_COPY_ONE_ARG  thrpt   15  1161.770 ± 45.625  ops/s
JDK.17 CloningBench.small     BUILDER_COPY_WITH_REUSE  thrpt   15  1239.464 ± 46.179  ops/s
JDK.17 CloningBench.small    CONSTRUCTOR_COPY_ONE_ARG  thrpt   15  1131.884 ± 35.718  ops/s
JDK.17 CloningBench.small   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15  1134.549 ± 30.892  ops/s
JDK.8  CloningBench.large                       CLONE  thrpt   15   358.337 ± 3.811  ops/s
JDK.8  CloningBench.large       BUILDER_COPY_ALL_ARGS  thrpt   15   279.995 ± 4.112  ops/s
JDK.8  CloningBench.large        BUILDER_COPY_ONE_ARG  thrpt   15   264.087 ± 4.210  ops/s
JDK.8  CloningBench.large     BUILDER_COPY_WITH_REUSE  thrpt   15   269.611 ± 4.403  ops/s
JDK.8  CloningBench.large    CONSTRUCTOR_COPY_ONE_ARG  thrpt   15   324.227 ± 7.385  ops/s
JDK.8  CloningBench.large   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15   325.051 ± 8.987  ops/s
JDK.8  CloningBench.medium                      CLONE  thrpt   15   767.485 ± 3.620  ops/s
JDK.8  CloningBench.medium      BUILDER_COPY_ALL_ARGS  thrpt   15   753.773 ± 3.031  ops/s
JDK.8  CloningBench.medium       BUILDER_COPY_ONE_ARG  thrpt   15   743.149 ± 2.462  ops/s
JDK.8  CloningBench.medium    BUILDER_COPY_WITH_REUSE  thrpt   15   630.023 ± 3.317  ops/s
JDK.8  CloningBench.medium   CONSTRUCTOR_COPY_ONE_ARG  thrpt   15   738.710 ± 5.700  ops/s
JDK.8  CloningBench.medium  CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15   772.452 ± 3.137  ops/s
JDK.8  CloningBench.small                       CLONE  thrpt   15  1191.441 ± 3.589  ops/s
JDK.8  CloningBench.small       BUILDER_COPY_ALL_ARGS  thrpt   15  1266.293 ± 5.032  ops/s
JDK.8  CloningBench.small        BUILDER_COPY_ONE_ARG  thrpt   15  1268.251 ± 5.305  ops/s
JDK.8  CloningBench.small     BUILDER_COPY_WITH_REUSE  thrpt   15  1246.290 ± 4.182  ops/s
JDK.8  CloningBench.small    CONSTRUCTOR_COPY_ONE_ARG  thrpt   15  1272.443 ± 6.166  ops/s
JDK.8  CloningBench.small   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15  1265.004 ± 4.425  ops/s
```

## Findings

### CLONE vs CONSTRUCTOR_COPY_ALL_ARGS

CONSTRUCTOR_COPY_ALL_ARGS was chosen because it was the most efficient of the other strategies.

```bench::JDK.*CloningBench.*(CLONE|CONSTRUCTOR_COPY_ALL_ARGS)
JDK    Benchmark                           (strategy)   Mode  Cnt     Score    Error  Units
JDK.11 CloningBench.large                       CLONE  thrpt   15   318.217 ± 15.103  ops/s
JDK.11 CloningBench.large   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15   293.023 ± 10.376  ops/s
JDK.11 CloningBench.medium                      CLONE  thrpt   15   845.166 ± 21.083  ops/s
JDK.11 CloningBench.medium  CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15   772.811 ± 26.829  ops/s
JDK.11 CloningBench.small                       CLONE  thrpt   15  1359.142 ± 26.215  ops/s
JDK.11 CloningBench.small   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15  1310.827 ± 11.078  ops/s
JDK.14 CloningBench.large                       CLONE  thrpt   15   277.686 ± 11.883  ops/s
JDK.14 CloningBench.large   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15   188.796 ±  7.891  ops/s
JDK.14 CloningBench.medium                      CLONE  thrpt   15   626.497 ± 11.420  ops/s
JDK.14 CloningBench.medium  CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15   653.997 ±  6.838  ops/s
JDK.14 CloningBench.small                       CLONE  thrpt   15  1210.231 ±  5.108  ops/s
JDK.14 CloningBench.small   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15  1088.041 ±  6.646  ops/s
JDK.17 CloningBench.large                       CLONE  thrpt   15   334.930 ± 21.068  ops/s
JDK.17 CloningBench.large   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15   224.074 ± 14.795  ops/s
JDK.17 CloningBench.medium                      CLONE  thrpt   15   645.906 ± 39.644  ops/s
JDK.17 CloningBench.medium  CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15   552.752 ± 37.837  ops/s
JDK.17 CloningBench.small                       CLONE  thrpt   15  1289.753 ± 40.991  ops/s
JDK.17 CloningBench.small   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15  1134.549 ± 30.892  ops/s
JDK.8  CloningBench.large                       CLONE  thrpt   15   358.337 ± 3.811  ops/s
JDK.8  CloningBench.large   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15   325.051 ± 8.987  ops/s
JDK.8  CloningBench.medium                      CLONE  thrpt   15   767.485 ± 3.620  ops/s
JDK.8  CloningBench.medium  CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15   772.452 ± 3.137  ops/s
JDK.8  CloningBench.small                       CLONE  thrpt   15  1191.441 ± 3.589  ops/s
JDK.8  CloningBench.small   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15  1265.004 ± 4.425  ops/s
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
```


## Discussion



## Conclusions

The jdk seems to very good at optimising the code, so none of these strategies show a significant advantage.
There might a case to use clone for large objects, but the scenario would need to be benchmarked to see if it indeed did help.

Summary:
- Clone is only worth considering for medium to large objects (objects with 8+ fields)
- Using an all arg constructor over single arg has little impact
- Using a builder does have an impact especially for smaller objects, but it's not significant
- Reusing the builder can make it slower, so it's not really worth considering (except where its reused locally or to minimise gc)
