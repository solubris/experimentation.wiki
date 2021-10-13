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
JDK.11 CloningBench.large                           CLONE  thrpt   15  3010.023 ±  62.470  ops/s
JDK.11 CloningBench.large      COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  2496.363 ±  43.638  ops/s
JDK.11 CloningBench.large   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  2532.309 ±  31.576  ops/s
JDK.11 CloningBench.large      COPY_WITH_REUSABLE_BUILDER  thrpt   15  2500.259 ±  51.780  ops/s
JDK.11 CloningBench.large      COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  2877.055 ±  47.585  ops/s
JDK.11 CloningBench.large   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  2871.979 ±  59.479  ops/s
JDK.11 CloningBench.medium                          CLONE  thrpt   15  5401.125 ± 130.442  ops/s
JDK.11 CloningBench.medium     COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  4692.357 ± 184.159  ops/s
JDK.11 CloningBench.medium  COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  4740.714 ± 112.360  ops/s
JDK.11 CloningBench.medium     COPY_WITH_REUSABLE_BUILDER  thrpt   15  4698.718 ±  90.931  ops/s
JDK.11 CloningBench.medium     COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  5433.281 ± 143.561  ops/s
JDK.11 CloningBench.medium  COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  5378.182 ± 135.259  ops/s
JDK.11 CloningBench.small                           CLONE  thrpt   15  7067.295 ± 221.121  ops/s
JDK.11 CloningBench.small      COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  6320.592 ± 259.353  ops/s
JDK.11 CloningBench.small   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  6153.025 ± 309.660  ops/s
JDK.11 CloningBench.small      COPY_WITH_REUSABLE_BUILDER  thrpt   15  6431.154 ± 118.567  ops/s
JDK.11 CloningBench.small      COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  7883.823 ± 221.192  ops/s
JDK.11 CloningBench.small   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  7988.392 ± 223.482  ops/s
JDK.14 CloningBench.large                           CLONE  thrpt   15  3124.290 ±  86.887  ops/s
JDK.14 CloningBench.large      COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  2382.851 ±  33.072  ops/s
JDK.14 CloningBench.large   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  2383.873 ±  35.329  ops/s
JDK.14 CloningBench.large      COPY_WITH_REUSABLE_BUILDER  thrpt   15  2381.657 ±  37.405  ops/s
JDK.14 CloningBench.large      COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  2739.028 ±  52.933  ops/s
JDK.14 CloningBench.large   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  2696.911 ±  78.612  ops/s
JDK.14 CloningBench.medium                          CLONE  thrpt   15  5264.139 ±  57.151  ops/s
JDK.14 CloningBench.medium     COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  4516.988 ±  81.562  ops/s
JDK.14 CloningBench.medium  COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  4467.858 ±  93.518  ops/s
JDK.14 CloningBench.medium     COPY_WITH_REUSABLE_BUILDER  thrpt   15  4403.916 ±  86.079  ops/s
JDK.14 CloningBench.medium     COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  5214.584 ±  77.264  ops/s
JDK.14 CloningBench.medium  COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  5216.773 ±  79.956  ops/s
JDK.14 CloningBench.small                           CLONE  thrpt   15  7076.009 ± 143.884  ops/s
JDK.14 CloningBench.small      COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  6138.986 ±  76.356  ops/s
JDK.14 CloningBench.small   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  6123.993 ±  94.164  ops/s
JDK.14 CloningBench.small      COPY_WITH_REUSABLE_BUILDER  thrpt   15  6019.598 ± 115.275  ops/s
JDK.14 CloningBench.small      COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  7550.613 ± 128.548  ops/s
JDK.14 CloningBench.small   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  7488.510 ±  99.076  ops/s
JDK.17 CloningBench.large                           CLONE  thrpt   15  3942.410 ±  89.328  ops/s
JDK.17 CloningBench.large      COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  2850.744 ±  84.698  ops/s
JDK.17 CloningBench.large   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  2852.857 ±  65.437  ops/s
JDK.17 CloningBench.large      COPY_WITH_REUSABLE_BUILDER  thrpt   15  2766.508 ±  42.966  ops/s
JDK.17 CloningBench.large      COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  3498.382 ±  50.020  ops/s
JDK.17 CloningBench.large   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  3299.071 ±  81.860  ops/s
JDK.17 CloningBench.medium                          CLONE  thrpt   15  5789.602 ± 106.557  ops/s
JDK.17 CloningBench.medium     COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  4316.161 ± 563.210  ops/s
JDK.17 CloningBench.medium  COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  4726.631 ±  65.169  ops/s
JDK.17 CloningBench.medium     COPY_WITH_REUSABLE_BUILDER  thrpt   15  4538.620 ± 148.040  ops/s
JDK.17 CloningBench.medium     COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  5819.217 ±  82.261  ops/s
JDK.17 CloningBench.medium  COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  5652.039 ±  85.473  ops/s
JDK.17 CloningBench.small                           CLONE  thrpt   15  7666.513 ± 135.264  ops/s
JDK.17 CloningBench.small      COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  6349.347 ± 164.355  ops/s
JDK.17 CloningBench.small   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  6416.777 ± 135.184  ops/s
JDK.17 CloningBench.small      COPY_WITH_REUSABLE_BUILDER  thrpt   15  6124.120 ±  91.904  ops/s
JDK.17 CloningBench.small      COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  8849.250 ± 130.721  ops/s
JDK.17 CloningBench.small   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  8735.998 ± 126.743  ops/s
JDK.8  CloningBench.large                           CLONE  thrpt   15  3650.244 ±  94.357  ops/s
JDK.8  CloningBench.large      COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  2915.551 ±  81.835  ops/s
JDK.8  CloningBench.large   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  2927.737 ±  78.713  ops/s
JDK.8  CloningBench.large      COPY_WITH_REUSABLE_BUILDER  thrpt   15  2811.572 ± 102.442  ops/s
JDK.8  CloningBench.large      COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  3473.372 ±  56.810  ops/s
JDK.8  CloningBench.large   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  3456.804 ±  76.009  ops/s
JDK.8  CloningBench.medium                          CLONE  thrpt   15  5901.301 ± 217.254  ops/s
JDK.8  CloningBench.medium     COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  5195.290 ± 133.438  ops/s
JDK.8  CloningBench.medium  COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  5108.252 ± 216.435  ops/s
JDK.8  CloningBench.medium     COPY_WITH_REUSABLE_BUILDER  thrpt   15  4947.232 ± 168.631  ops/s
JDK.8  CloningBench.medium     COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  5853.924 ± 141.273  ops/s
JDK.8  CloningBench.medium  COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  5642.910 ± 213.569  ops/s
JDK.8  CloningBench.small                           CLONE  thrpt   15  8184.925 ± 169.883  ops/s
JDK.8  CloningBench.small      COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  7193.174 ± 206.783  ops/s
JDK.8  CloningBench.small   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  7613.165 ± 213.514  ops/s
JDK.8  CloningBench.small      COPY_WITH_REUSABLE_BUILDER  thrpt   15  7183.488 ± 196.590  ops/s
JDK.8  CloningBench.small      COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  8088.765 ± 286.939  ops/s
JDK.8  CloningBench.small   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  7950.850 ± 351.177  ops/s
```

## Findings

- CLONE vs CONSTRUCTOR_COPY_ALL_ARGS

```bench::JDK.*CloningBench.*(CLONE|COPY_WITH_ALL_ARG_CONSTRUCTOR)
JDK    Benchmark                               (strategy)   Mode  Cnt     Score     Error  Units
JDK.11 CloningBench.large                           CLONE  thrpt   15  3010.023 ±  62.470  ops/s
JDK.11 CloningBench.large      COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  2496.363 ±  43.638  ops/s
JDK.11 CloningBench.large   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  2532.309 ±  31.576  ops/s
JDK.11 CloningBench.large      COPY_WITH_REUSABLE_BUILDER  thrpt   15  2500.259 ±  51.780  ops/s
JDK.11 CloningBench.large      COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  2877.055 ±  47.585  ops/s
JDK.11 CloningBench.large   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  2871.979 ±  59.479  ops/s
JDK.11 CloningBench.medium                          CLONE  thrpt   15  5401.125 ± 130.442  ops/s
JDK.11 CloningBench.medium     COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  4692.357 ± 184.159  ops/s
JDK.11 CloningBench.medium  COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  4740.714 ± 112.360  ops/s
JDK.11 CloningBench.medium     COPY_WITH_REUSABLE_BUILDER  thrpt   15  4698.718 ±  90.931  ops/s
JDK.11 CloningBench.medium     COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  5433.281 ± 143.561  ops/s
JDK.11 CloningBench.medium  COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  5378.182 ± 135.259  ops/s
JDK.11 CloningBench.small                           CLONE  thrpt   15  7067.295 ± 221.121  ops/s
JDK.11 CloningBench.small      COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  6320.592 ± 259.353  ops/s
JDK.11 CloningBench.small   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  6153.025 ± 309.660  ops/s
JDK.11 CloningBench.small      COPY_WITH_REUSABLE_BUILDER  thrpt   15  6431.154 ± 118.567  ops/s
JDK.11 CloningBench.small      COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  7883.823 ± 221.192  ops/s
JDK.11 CloningBench.small   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  7988.392 ± 223.482  ops/s
JDK.14 CloningBench.large                           CLONE  thrpt   15  3124.290 ±  86.887  ops/s
JDK.14 CloningBench.large      COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  2382.851 ±  33.072  ops/s
JDK.14 CloningBench.large   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  2383.873 ±  35.329  ops/s
JDK.14 CloningBench.large      COPY_WITH_REUSABLE_BUILDER  thrpt   15  2381.657 ±  37.405  ops/s
JDK.14 CloningBench.large      COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  2739.028 ±  52.933  ops/s
JDK.14 CloningBench.large   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  2696.911 ±  78.612  ops/s
JDK.14 CloningBench.medium                          CLONE  thrpt   15  5264.139 ±  57.151  ops/s
JDK.14 CloningBench.medium     COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  4516.988 ±  81.562  ops/s
JDK.14 CloningBench.medium  COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  4467.858 ±  93.518  ops/s
JDK.14 CloningBench.medium     COPY_WITH_REUSABLE_BUILDER  thrpt   15  4403.916 ±  86.079  ops/s
JDK.14 CloningBench.medium     COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  5214.584 ±  77.264  ops/s
JDK.14 CloningBench.medium  COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  5216.773 ±  79.956  ops/s
JDK.14 CloningBench.small                           CLONE  thrpt   15  7076.009 ± 143.884  ops/s
JDK.14 CloningBench.small      COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  6138.986 ±  76.356  ops/s
JDK.14 CloningBench.small   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  6123.993 ±  94.164  ops/s
JDK.14 CloningBench.small      COPY_WITH_REUSABLE_BUILDER  thrpt   15  6019.598 ± 115.275  ops/s
JDK.14 CloningBench.small      COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  7550.613 ± 128.548  ops/s
JDK.14 CloningBench.small   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  7488.510 ±  99.076  ops/s
JDK.17 CloningBench.large                           CLONE  thrpt   15  3942.410 ±  89.328  ops/s
JDK.17 CloningBench.large      COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  2850.744 ±  84.698  ops/s
JDK.17 CloningBench.large   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  2852.857 ±  65.437  ops/s
JDK.17 CloningBench.large      COPY_WITH_REUSABLE_BUILDER  thrpt   15  2766.508 ±  42.966  ops/s
JDK.17 CloningBench.large      COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  3498.382 ±  50.020  ops/s
JDK.17 CloningBench.large   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  3299.071 ±  81.860  ops/s
JDK.17 CloningBench.medium                          CLONE  thrpt   15  5789.602 ± 106.557  ops/s
JDK.17 CloningBench.medium     COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  4316.161 ± 563.210  ops/s
JDK.17 CloningBench.medium  COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  4726.631 ±  65.169  ops/s
JDK.17 CloningBench.medium     COPY_WITH_REUSABLE_BUILDER  thrpt   15  4538.620 ± 148.040  ops/s
JDK.17 CloningBench.medium     COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  5819.217 ±  82.261  ops/s
JDK.17 CloningBench.medium  COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  5652.039 ±  85.473  ops/s
JDK.17 CloningBench.small                           CLONE  thrpt   15  7666.513 ± 135.264  ops/s
JDK.17 CloningBench.small      COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  6349.347 ± 164.355  ops/s
JDK.17 CloningBench.small   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  6416.777 ± 135.184  ops/s
JDK.17 CloningBench.small      COPY_WITH_REUSABLE_BUILDER  thrpt   15  6124.120 ±  91.904  ops/s
JDK.17 CloningBench.small      COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  8849.250 ± 130.721  ops/s
JDK.17 CloningBench.small   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  8735.998 ± 126.743  ops/s
JDK.8  CloningBench.large                           CLONE  thrpt   15  3650.244 ±  94.357  ops/s
JDK.8  CloningBench.large      COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  2915.551 ±  81.835  ops/s
JDK.8  CloningBench.large   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  2927.737 ±  78.713  ops/s
JDK.8  CloningBench.large      COPY_WITH_REUSABLE_BUILDER  thrpt   15  2811.572 ± 102.442  ops/s
JDK.8  CloningBench.large      COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  3473.372 ±  56.810  ops/s
JDK.8  CloningBench.large   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  3456.804 ±  76.009  ops/s
JDK.8  CloningBench.medium                          CLONE  thrpt   15  5901.301 ± 217.254  ops/s
JDK.8  CloningBench.medium     COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  5195.290 ± 133.438  ops/s
JDK.8  CloningBench.medium  COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  5108.252 ± 216.435  ops/s
JDK.8  CloningBench.medium     COPY_WITH_REUSABLE_BUILDER  thrpt   15  4947.232 ± 168.631  ops/s
JDK.8  CloningBench.medium     COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  5853.924 ± 141.273  ops/s
JDK.8  CloningBench.medium  COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  5642.910 ± 213.569  ops/s
JDK.8  CloningBench.small                           CLONE  thrpt   15  8184.925 ± 169.883  ops/s
JDK.8  CloningBench.small      COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  7193.174 ± 206.783  ops/s
JDK.8  CloningBench.small   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  7613.165 ± 213.514  ops/s
JDK.8  CloningBench.small      COPY_WITH_REUSABLE_BUILDER  thrpt   15  7183.488 ± 196.590  ops/s
JDK.8  CloningBench.small      COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  8088.765 ± 286.939  ops/s
JDK.8  CloningBench.small   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  7950.850 ± 351.177  ops/s
```

## Discussion



## Conclusions

- Clone is only worth considering for medium to large objects (objects with 8+ fields)
- Using an all arg constructor over single arg has little impact
- Using a builder does have an impact especially for smaller objects
