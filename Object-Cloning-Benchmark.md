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
- COPY_WITH_BUILDER_ALL_ARGS
- COPY_WITH_BUILDER_CONSTRUCTOR
- COPY_WITH_REUSABLE_BUILDER
- COPY_WITH_COPY_CONSTRUCTOR
- COPY_WITH_ALL_ARG_CONSTRUCTOR


## Results

CloningBench

```bench::CloningBench
JDK    Benchmark                               (strategy)   Mode  Cnt     Score    Error  Units
JDK.11 CloningBench.large                           CLONE  thrpt   15   244.807 ± 14.579  ops/s
JDK.11 CloningBench.large           BUILDER_COPY_ALL_ARGS  thrpt   15   215.866 ± 15.134  ops/s
JDK.11 CloningBench.large   BUILDER_COPY_WITH_CONSTRUCTOR  thrpt   15   228.533 ±  6.841  ops/s
JDK.11 CloningBench.large         BUILDER_COPY_WITH_REUSE  thrpt   15   222.166 ± 14.339  ops/s
JDK.11 CloningBench.large        CONSTRUCTOR_COPY_ONE_ARG  thrpt   15   262.375 ±  9.891  ops/s
JDK.11 CloningBench.large       CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15   255.016 ±  8.114  ops/s
JDK.11 CloningBench.medium                          CLONE  thrpt   15   685.448 ±  9.432  ops/s
JDK.11 CloningBench.medium          BUILDER_COPY_ALL_ARGS  thrpt   15   646.416 ±  7.853  ops/s
JDK.11 CloningBench.medium  BUILDER_COPY_WITH_CONSTRUCTOR  thrpt   15   645.318 ±  6.626  ops/s
JDK.11 CloningBench.medium        BUILDER_COPY_WITH_REUSE  thrpt   15   638.933 ±  8.866  ops/s
JDK.11 CloningBench.medium       CONSTRUCTOR_COPY_ONE_ARG  thrpt   15   651.761 ±  7.468  ops/s
JDK.11 CloningBench.medium      CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15   648.380 ± 11.606  ops/s
JDK.11 CloningBench.small                           CLONE  thrpt   15  1076.366 ±  7.643  ops/s
JDK.11 CloningBench.small           BUILDER_COPY_ALL_ARGS  thrpt   15  1017.435 ± 12.503  ops/s
JDK.11 CloningBench.small   BUILDER_COPY_WITH_CONSTRUCTOR  thrpt   15  1021.157 ± 13.707  ops/s
JDK.11 CloningBench.small         BUILDER_COPY_WITH_REUSE  thrpt   15  1035.189 ± 10.891  ops/s
JDK.11 CloningBench.small        CONSTRUCTOR_COPY_ONE_ARG  thrpt   15  1033.587 ±  8.712  ops/s
JDK.11 CloningBench.small       CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15  1024.595 ± 14.047  ops/s
JDK.14 CloningBench.large                           CLONE  thrpt   15   359.103 ±  7.113  ops/s
JDK.14 CloningBench.large           BUILDER_COPY_ALL_ARGS  thrpt   15   270.696 ±  7.760  ops/s
JDK.14 CloningBench.large   BUILDER_COPY_WITH_CONSTRUCTOR  thrpt   15   277.884 ±  7.550  ops/s
JDK.14 CloningBench.large         BUILDER_COPY_WITH_REUSE  thrpt   15   267.312 ±  6.551  ops/s
JDK.14 CloningBench.large        CONSTRUCTOR_COPY_ONE_ARG  thrpt   15   281.477 ± 10.249  ops/s
JDK.14 CloningBench.large       CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15   267.208 ± 10.705  ops/s
JDK.14 CloningBench.medium                          CLONE  thrpt   15   753.426 ±  9.941  ops/s
JDK.14 CloningBench.medium          BUILDER_COPY_ALL_ARGS  thrpt   15   694.065 ± 14.980  ops/s
JDK.14 CloningBench.medium  BUILDER_COPY_WITH_CONSTRUCTOR  thrpt   15   714.626 ±  5.137  ops/s
JDK.14 CloningBench.medium        BUILDER_COPY_WITH_REUSE  thrpt   15   689.426 ±  5.784  ops/s
JDK.14 CloningBench.medium       CONSTRUCTOR_COPY_ONE_ARG  thrpt   15   708.623 ± 11.575  ops/s
JDK.14 CloningBench.medium      CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15   693.403 ±  7.492  ops/s
JDK.14 CloningBench.small                           CLONE  thrpt   15  1282.394 ±  8.923  ops/s
JDK.14 CloningBench.small           BUILDER_COPY_ALL_ARGS  thrpt   15  1189.934 ±  6.975  ops/s
JDK.14 CloningBench.small   BUILDER_COPY_WITH_CONSTRUCTOR  thrpt   15  1188.259 ± 14.987  ops/s
JDK.14 CloningBench.small         BUILDER_COPY_WITH_REUSE  thrpt   15  1202.082 ±  7.283  ops/s
JDK.14 CloningBench.small        CONSTRUCTOR_COPY_ONE_ARG  thrpt   15  1078.757 ± 15.908  ops/s
JDK.14 CloningBench.small       CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15  1074.341 ± 12.776  ops/s
JDK.17 CloningBench.large                           CLONE  thrpt   15   205.741 ±  3.457  ops/s
JDK.17 CloningBench.large           BUILDER_COPY_ALL_ARGS  thrpt   15   159.438 ±  1.506  ops/s
JDK.17 CloningBench.large   BUILDER_COPY_WITH_CONSTRUCTOR  thrpt   15   161.043 ±  1.529  ops/s
JDK.17 CloningBench.large         BUILDER_COPY_WITH_REUSE  thrpt   15   157.654 ±  1.770  ops/s
JDK.17 CloningBench.large        CONSTRUCTOR_COPY_ONE_ARG  thrpt   15   181.757 ±  2.816  ops/s
JDK.17 CloningBench.large       CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15   174.039 ±  1.801  ops/s
JDK.17 CloningBench.medium                          CLONE  thrpt   15   472.224 ± 20.832  ops/s
JDK.17 CloningBench.medium          BUILDER_COPY_ALL_ARGS  thrpt   15   427.841 ± 20.547  ops/s
JDK.17 CloningBench.medium  BUILDER_COPY_WITH_CONSTRUCTOR  thrpt   15   425.704 ± 18.566  ops/s
JDK.17 CloningBench.medium        BUILDER_COPY_WITH_REUSE  thrpt   15   438.589 ± 10.707  ops/s
JDK.17 CloningBench.medium       CONSTRUCTOR_COPY_ONE_ARG  thrpt   15   469.047 ± 24.599  ops/s
JDK.17 CloningBench.medium      CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15   427.835 ± 14.912  ops/s
JDK.17 CloningBench.small                           CLONE  thrpt   15  1016.573 ± 12.422  ops/s
JDK.17 CloningBench.small           BUILDER_COPY_ALL_ARGS  thrpt   15   987.537 ± 11.131  ops/s
JDK.17 CloningBench.small   BUILDER_COPY_WITH_CONSTRUCTOR  thrpt   15   965.383 ± 13.308  ops/s
JDK.17 CloningBench.small         BUILDER_COPY_WITH_REUSE  thrpt   15   973.564 ± 13.680  ops/s
JDK.17 CloningBench.small        CONSTRUCTOR_COPY_ONE_ARG  thrpt   15   941.841 ± 13.830  ops/s
JDK.17 CloningBench.small       CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15   929.223 ± 14.085  ops/s
JDK.8  CloningBench.large                           CLONE  thrpt   15   222.038 ±  2.007  ops/s
JDK.8  CloningBench.large           BUILDER_COPY_ALL_ARGS  thrpt   15   156.351 ±  2.822  ops/s
JDK.8  CloningBench.large   BUILDER_COPY_WITH_CONSTRUCTOR  thrpt   15   153.716 ±  2.598  ops/s
JDK.8  CloningBench.large         BUILDER_COPY_WITH_REUSE  thrpt   15   149.842 ±  1.307  ops/s
JDK.8  CloningBench.large        CONSTRUCTOR_COPY_ONE_ARG  thrpt   15   194.301 ±  6.226  ops/s
JDK.8  CloningBench.large       CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15   196.328 ±  1.568  ops/s
JDK.8  CloningBench.medium                          CLONE  thrpt   15   421.603 ± 16.714  ops/s
JDK.8  CloningBench.medium          BUILDER_COPY_ALL_ARGS  thrpt   15   411.720 ± 14.433  ops/s
JDK.8  CloningBench.medium  BUILDER_COPY_WITH_CONSTRUCTOR  thrpt   15   417.777 ± 16.812  ops/s
JDK.8  CloningBench.medium        BUILDER_COPY_WITH_REUSE  thrpt   15   336.747 ± 10.851  ops/s
JDK.8  CloningBench.medium       CONSTRUCTOR_COPY_ONE_ARG  thrpt   15   435.273 ± 20.751  ops/s
JDK.8  CloningBench.medium      CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15   447.473 ± 23.031  ops/s
JDK.8  CloningBench.small                           CLONE  thrpt   15   986.022 ± 26.741  ops/s
JDK.8  CloningBench.small           BUILDER_COPY_ALL_ARGS  thrpt   15  1054.058 ± 19.289  ops/s
JDK.8  CloningBench.small   BUILDER_COPY_WITH_CONSTRUCTOR  thrpt   15  1084.588 ± 24.394  ops/s
JDK.8  CloningBench.small         BUILDER_COPY_WITH_REUSE  thrpt   15  1077.162 ± 14.212  ops/s
JDK.8  CloningBench.small        CONSTRUCTOR_COPY_ONE_ARG  thrpt   15  1110.147 ± 18.590  ops/s
JDK.8  CloningBench.small       CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15  1135.097 ± 15.015  ops/s
```

## Findings

- CLONE vs CONSTRUCTOR_COPY_ALL_ARGS

```bench::JDK.*CloningBench.*(CLONE|COPY_WITH_ALL_ARG_CONSTRUCTOR)
JDK    Benchmark                               (strategy)   Mode  Cnt     Score    Error  Units
JDK.11 CloningBench.large                           CLONE  thrpt   15   244.807 ± 14.579  ops/s
JDK.11 CloningBench.medium                          CLONE  thrpt   15   685.448 ±  9.432  ops/s
JDK.11 CloningBench.small                           CLONE  thrpt   15  1076.366 ±  7.643  ops/s
JDK.14 CloningBench.large                           CLONE  thrpt   15   359.103 ±  7.113  ops/s
JDK.14 CloningBench.medium                          CLONE  thrpt   15   753.426 ±  9.941  ops/s
JDK.14 CloningBench.small                           CLONE  thrpt   15  1282.394 ±  8.923  ops/s
JDK.17 CloningBench.large                           CLONE  thrpt   15   205.741 ±  3.457  ops/s
JDK.17 CloningBench.medium                          CLONE  thrpt   15   472.224 ± 20.832  ops/s
JDK.17 CloningBench.small                           CLONE  thrpt   15  1016.573 ± 12.422  ops/s
JDK.8  CloningBench.large                           CLONE  thrpt   15   222.038 ±  2.007  ops/s
JDK.8  CloningBench.medium                          CLONE  thrpt   15   421.603 ± 16.714  ops/s
JDK.8  CloningBench.small                           CLONE  thrpt   15   986.022 ± 26.741  ops/s
```

## Discussion



## Conclusions

- Clone is only worth considering for medium to large objects (objects with 8+ fields)
- Using an all arg constructor over single arg has little impact
- Using a builder does have an impact especially for smaller objects
