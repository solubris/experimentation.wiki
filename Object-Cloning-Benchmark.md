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
JDK    Benchmark                               (strategy)   Mode  Cnt     Score     Error  Units
JDK.11 CloningBench.large                           CLONE  thrpt   20  3274.852 ±  89.724  ops/s
JDK.11 CloningBench.large      COPY_WITH_BUILDER_ALL_ARGS  thrpt   20  2577.680 ±  50.469  ops/s
JDK.11 CloningBench.large   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   20  2612.928 ±  36.013  ops/s
JDK.11 CloningBench.large      COPY_WITH_REUSABLE_BUILDER  thrpt   20  2329.391 ± 108.195  ops/s
JDK.11 CloningBench.large      COPY_WITH_COPY_CONSTRUCTOR  thrpt   20  2694.133 ±  49.189  ops/s
JDK.11 CloningBench.large   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20  2709.161 ±  28.338  ops/s
JDK.11 CloningBench.medium                          CLONE  thrpt   20  6635.942 ±  96.847  ops/s
JDK.11 CloningBench.medium     COPY_WITH_BUILDER_ALL_ARGS  thrpt   20  5524.429 ±  82.536  ops/s
JDK.11 CloningBench.medium  COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   20  5580.863 ±  59.343  ops/s
JDK.11 CloningBench.medium     COPY_WITH_REUSABLE_BUILDER  thrpt   20  5154.609 ±  87.886  ops/s
JDK.11 CloningBench.medium     COPY_WITH_COPY_CONSTRUCTOR  thrpt   20  6856.776 ±  86.274  ops/s
JDK.11 CloningBench.medium  COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20  6850.449 ± 108.700  ops/s
JDK.11 CloningBench.small                           CLONE  thrpt   20  8658.575 ± 177.949  ops/s
JDK.11 CloningBench.small      COPY_WITH_BUILDER_ALL_ARGS  thrpt   20  7233.702 ± 110.049  ops/s
JDK.11 CloningBench.small   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   20  7271.602 ± 103.199  ops/s
JDK.11 CloningBench.small      COPY_WITH_REUSABLE_BUILDER  thrpt   20  7000.321 ±  74.660  ops/s
JDK.11 CloningBench.small      COPY_WITH_COPY_CONSTRUCTOR  thrpt   20  9244.951 ± 110.105  ops/s
JDK.11 CloningBench.small   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20  9336.383 ±  63.442  ops/s
JDK.14 CloningBench.large                           CLONE  thrpt   20   4415.077 ± 102.680  ops/s
JDK.14 CloningBench.large      COPY_WITH_BUILDER_ALL_ARGS  thrpt   20   3321.978 ±  58.711  ops/s
JDK.14 CloningBench.large   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   20   3314.231 ±  50.907  ops/s
JDK.14 CloningBench.large      COPY_WITH_REUSABLE_BUILDER  thrpt   20   3204.496 ± 202.717  ops/s
JDK.14 CloningBench.large      COPY_WITH_COPY_CONSTRUCTOR  thrpt   20   3504.607 ±  70.166  ops/s
JDK.14 CloningBench.large   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20   3309.908 ±  76.583  ops/s
JDK.14 CloningBench.medium                          CLONE  thrpt   20   8837.882 ± 150.804  ops/s
JDK.14 CloningBench.medium     COPY_WITH_BUILDER_ALL_ARGS  thrpt   20   7212.873 ± 122.989  ops/s
JDK.14 CloningBench.medium  COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   20   7072.650 ± 273.056  ops/s
JDK.14 CloningBench.medium     COPY_WITH_REUSABLE_BUILDER  thrpt   20   6705.856 ± 157.915  ops/s
JDK.14 CloningBench.medium     COPY_WITH_COPY_CONSTRUCTOR  thrpt   20   8914.100 ± 142.656  ops/s
JDK.14 CloningBench.medium  COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20   8817.518 ± 217.292  ops/s
JDK.14 CloningBench.small                           CLONE  thrpt   20  11518.311 ± 185.694  ops/s
JDK.14 CloningBench.small      COPY_WITH_BUILDER_ALL_ARGS  thrpt   20   9476.892 ± 156.114  ops/s
JDK.14 CloningBench.small   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   20   9392.784 ± 189.025  ops/s
JDK.14 CloningBench.small      COPY_WITH_REUSABLE_BUILDER  thrpt   20   9482.915 ± 168.718  ops/s
JDK.14 CloningBench.small      COPY_WITH_COPY_CONSTRUCTOR  thrpt   20  12250.562 ± 268.067  ops/s
JDK.14 CloningBench.small   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20  12348.481 ± 252.215  ops/s
JDK.17 CloningBench.large                           CLONE  thrpt   20   5236.234 ±  34.776  ops/s
JDK.17 CloningBench.large      COPY_WITH_BUILDER_ALL_ARGS  thrpt   20   3215.503 ± 100.734  ops/s
JDK.17 CloningBench.large   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   20   3242.426 ±  88.614  ops/s
JDK.17 CloningBench.large      COPY_WITH_REUSABLE_BUILDER  thrpt   20   3246.438 ±  43.157  ops/s
JDK.17 CloningBench.large      COPY_WITH_COPY_CONSTRUCTOR  thrpt   20   4264.586 ± 106.205  ops/s
JDK.17 CloningBench.large   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20   3864.529 ± 100.859  ops/s
JDK.17 CloningBench.medium                          CLONE  thrpt   20   7175.139 ±  67.037  ops/s
JDK.17 CloningBench.medium     COPY_WITH_BUILDER_ALL_ARGS  thrpt   20   5773.304 ±  50.770  ops/s
JDK.17 CloningBench.medium  COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   20   5749.328 ±  74.135  ops/s
JDK.17 CloningBench.medium     COPY_WITH_REUSABLE_BUILDER  thrpt   20   5393.052 ±  73.044  ops/s
JDK.17 CloningBench.medium     COPY_WITH_COPY_CONSTRUCTOR  thrpt   20   7382.240 ±  84.887  ops/s
JDK.17 CloningBench.medium  COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20   7110.053 ±  52.130  ops/s
JDK.17 CloningBench.small                           CLONE  thrpt   20   9154.944 ±  67.444  ops/s
JDK.17 CloningBench.small      COPY_WITH_BUILDER_ALL_ARGS  thrpt   20   7654.581 ±  86.941  ops/s
JDK.17 CloningBench.small   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   20   7643.600 ±  76.043  ops/s
JDK.17 CloningBench.small      COPY_WITH_REUSABLE_BUILDER  thrpt   20   7490.779 ± 144.006  ops/s
JDK.17 CloningBench.small      COPY_WITH_COPY_CONSTRUCTOR  thrpt   20  10737.880 ± 116.824  ops/s
JDK.17 CloningBench.small   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20  10741.908 ±  69.758  ops/s
JDK.8  CloningBench.large                           CLONE  thrpt   20   5442.356 ±  13.275  ops/s
JDK.8  CloningBench.large      COPY_WITH_BUILDER_ALL_ARGS  thrpt   20   3772.780 ± 252.258  ops/s
JDK.8  CloningBench.large   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   20   3776.268 ± 252.797  ops/s
JDK.8  CloningBench.large      COPY_WITH_REUSABLE_BUILDER  thrpt   20   3756.471 ± 100.875  ops/s
JDK.8  CloningBench.large      COPY_WITH_COPY_CONSTRUCTOR  thrpt   20   4482.162 ±  44.153  ops/s
JDK.8  CloningBench.large   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20   4481.750 ±  46.512  ops/s
JDK.8  CloningBench.medium                          CLONE  thrpt   20   8284.574 ±  16.059  ops/s
JDK.8  CloningBench.medium     COPY_WITH_BUILDER_ALL_ARGS  thrpt   20   6555.990 ±  14.345  ops/s
JDK.8  CloningBench.medium  COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   20   6568.477 ±  18.212  ops/s
JDK.8  CloningBench.medium     COPY_WITH_REUSABLE_BUILDER  thrpt   20   6520.294 ±  19.394  ops/s
JDK.8  CloningBench.medium     COPY_WITH_COPY_CONSTRUCTOR  thrpt   20   7521.029 ±  48.733  ops/s
JDK.8  CloningBench.medium  COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20   7580.264 ±  15.031  ops/s
JDK.8  CloningBench.small                           CLONE  thrpt   20   9666.413 ±  79.021  ops/s
JDK.8  CloningBench.small      COPY_WITH_BUILDER_ALL_ARGS  thrpt   20   9316.125 ±  26.411  ops/s
JDK.8  CloningBench.small   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   20   9340.250 ±  17.352  ops/s
JDK.8  CloningBench.small      COPY_WITH_REUSABLE_BUILDER  thrpt   20   9202.286 ±  23.716  ops/s
JDK.8  CloningBench.small      COPY_WITH_COPY_CONSTRUCTOR  thrpt   20  10173.878 ±  31.337  ops/s
JDK.8  CloningBench.small   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20  10164.006 ±  30.187  ops/s
```

## Findings

- CLONE vs COPY_WITH_ALL_ARG_CONSTRUCTOR

```bench::CloningBench.*JDK.8.*(CLONE|COPY_WITH_ALL_ARG_CONSTRUCTOR)
```

## Discussion



## Conclusions

- Clone is only worth considering for medium to large objects (objects with 8+ fields)
- Using an all arg constructor over single arg has little impact
- Using a builder does have an impact especially for smaller objects
