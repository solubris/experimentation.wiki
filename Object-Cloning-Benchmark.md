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
JDK    Benchmark                               (strategy)   Mode  Cnt      Score      Error  Units
JDK.11 CloningBench.large                           CLONE  thrpt   20   5240.264 ±  101.668  ops/s
JDK.11 CloningBench.large      COPY_WITH_BUILDER_ALL_ARGS  thrpt   20   3711.563 ±   99.253  ops/s
JDK.11 CloningBench.large   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   20   3093.465 ±  897.450  ops/s
JDK.11 CloningBench.large      COPY_WITH_REUSABLE_BUILDER  thrpt   20   3554.340 ±  271.224  ops/s
JDK.11 CloningBench.large      COPY_WITH_COPY_CONSTRUCTOR  thrpt   20   3798.551 ±   88.969  ops/s
JDK.11 CloningBench.large   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20   3754.651 ±   87.120  ops/s
JDK.11 CloningBench.medium                          CLONE  thrpt   20   8128.781 ±  131.394  ops/s
JDK.11 CloningBench.medium     COPY_WITH_BUILDER_ALL_ARGS  thrpt   20   7012.019 ±  144.301  ops/s
JDK.11 CloningBench.medium  COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   20   6999.962 ±  118.406  ops/s
JDK.11 CloningBench.medium     COPY_WITH_REUSABLE_BUILDER  thrpt   20   6645.933 ±  189.342  ops/s
JDK.11 CloningBench.medium     COPY_WITH_COPY_CONSTRUCTOR  thrpt   20   8572.372 ±  196.797  ops/s
JDK.11 CloningBench.medium  COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20   8532.549 ±  187.648  ops/s
JDK.11 CloningBench.small                           CLONE  thrpt   20  10493.559 ± 1372.832  ops/s
JDK.11 CloningBench.small      COPY_WITH_BUILDER_ALL_ARGS  thrpt   20   9277.643 ±  120.404  ops/s
JDK.11 CloningBench.small   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   20   9382.978 ±  177.282  ops/s
JDK.11 CloningBench.small      COPY_WITH_REUSABLE_BUILDER  thrpt   20   9337.244 ±  150.420  ops/s
JDK.11 CloningBench.small      COPY_WITH_COPY_CONSTRUCTOR  thrpt   20  12151.003 ±  368.492  ops/s
JDK.11 CloningBench.small   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20  11949.520 ±  196.178  ops/s
JDK.14 CloningBench.large                           CLONE  thrpt   20  3724.473 ±  67.238  ops/s
JDK.14 CloningBench.large      COPY_WITH_BUILDER_ALL_ARGS  thrpt   20  2698.724 ±  60.540  ops/s
JDK.14 CloningBench.large   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   20  2637.842 ±  57.003  ops/s
JDK.14 CloningBench.large      COPY_WITH_REUSABLE_BUILDER  thrpt   20  2425.109 ± 126.367  ops/s
JDK.14 CloningBench.large      COPY_WITH_COPY_CONSTRUCTOR  thrpt   20  2731.811 ±  54.167  ops/s
JDK.14 CloningBench.large   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20  2637.351 ±  60.590  ops/s
JDK.14 CloningBench.medium                          CLONE  thrpt   20  6804.835 ± 107.639  ops/s
JDK.14 CloningBench.medium     COPY_WITH_BUILDER_ALL_ARGS  thrpt   20  5504.529 ± 156.353  ops/s
JDK.14 CloningBench.medium  COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   20  5483.514 ± 125.635  ops/s
JDK.14 CloningBench.medium     COPY_WITH_REUSABLE_BUILDER  thrpt   20  5224.501 ±  87.924  ops/s
JDK.14 CloningBench.medium     COPY_WITH_COPY_CONSTRUCTOR  thrpt   20  6954.551 ±  65.611  ops/s
JDK.14 CloningBench.medium  COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20  6830.661 ± 119.352  ops/s
JDK.14 CloningBench.small                           CLONE  thrpt   20  8549.896 ± 200.845  ops/s
JDK.14 CloningBench.small      COPY_WITH_BUILDER_ALL_ARGS  thrpt   20  6926.420 ± 236.862  ops/s
JDK.14 CloningBench.small   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   20  7283.411 ±  85.717  ops/s
JDK.14 CloningBench.small      COPY_WITH_REUSABLE_BUILDER  thrpt   20  7132.466 ± 219.953  ops/s
JDK.14 CloningBench.small      COPY_WITH_COPY_CONSTRUCTOR  thrpt   20  9470.555 ± 162.024  ops/s
JDK.14 CloningBench.small   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20  9563.711 ± 137.092  ops/s
JDK.17 CloningBench.large                           CLONE  thrpt   20   5860.107 ± 126.805  ops/s
JDK.17 CloningBench.large      COPY_WITH_BUILDER_ALL_ARGS  thrpt   20   3663.842 ± 103.540  ops/s
JDK.17 CloningBench.large   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   20   3674.939 ± 109.763  ops/s
JDK.17 CloningBench.large      COPY_WITH_REUSABLE_BUILDER  thrpt   20   3643.535 ±  61.396  ops/s
JDK.17 CloningBench.large      COPY_WITH_COPY_CONSTRUCTOR  thrpt   20   4948.810 ± 108.767  ops/s
JDK.17 CloningBench.large   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20   4430.562 ± 128.661  ops/s
JDK.17 CloningBench.medium                          CLONE  thrpt   20   8166.007 ± 197.361  ops/s
JDK.17 CloningBench.medium     COPY_WITH_BUILDER_ALL_ARGS  thrpt   20   7370.319 ± 253.445  ops/s
JDK.17 CloningBench.medium  COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   20   7108.167 ± 371.933  ops/s
JDK.17 CloningBench.medium     COPY_WITH_REUSABLE_BUILDER  thrpt   20   6855.777 ± 107.247  ops/s
JDK.17 CloningBench.medium     COPY_WITH_COPY_CONSTRUCTOR  thrpt   20   9060.998 ± 172.136  ops/s
JDK.17 CloningBench.medium  COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20   8861.177 ± 136.496  ops/s
JDK.17 CloningBench.small                           CLONE  thrpt   20  10557.506 ± 211.234  ops/s
JDK.17 CloningBench.small      COPY_WITH_BUILDER_ALL_ARGS  thrpt   20  10369.827 ± 262.992  ops/s
JDK.17 CloningBench.small   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   20   9481.471 ± 135.233  ops/s
JDK.17 CloningBench.small      COPY_WITH_REUSABLE_BUILDER  thrpt   20   9146.890 ± 534.802  ops/s
JDK.17 CloningBench.small      COPY_WITH_COPY_CONSTRUCTOR  thrpt   20  12372.289 ± 310.854  ops/s
JDK.17 CloningBench.small   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20  11966.681 ± 501.973  ops/s
JDK.8  CloningBench.large                           CLONE  thrpt   20  5032.693 ±   22.936  ops/s
JDK.8  CloningBench.large      COPY_WITH_BUILDER_ALL_ARGS  thrpt   20  3630.299 ±  246.530  ops/s
JDK.8  CloningBench.large   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   20  3652.449 ±  213.062  ops/s
JDK.8  CloningBench.large      COPY_WITH_REUSABLE_BUILDER  thrpt   20  3402.654 ±  176.773  ops/s
JDK.8  CloningBench.large      COPY_WITH_COPY_CONSTRUCTOR  thrpt   20  4004.836 ±   53.637  ops/s
JDK.8  CloningBench.large   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20  4075.246 ±   64.673  ops/s
JDK.8  CloningBench.medium                          CLONE  thrpt   20  7379.507 ±  110.705  ops/s
JDK.8  CloningBench.medium     COPY_WITH_BUILDER_ALL_ARGS  thrpt   20  6161.958 ±  171.620  ops/s
JDK.8  CloningBench.medium  COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   20  6225.527 ±   67.815  ops/s
JDK.8  CloningBench.medium     COPY_WITH_REUSABLE_BUILDER  thrpt   20  6216.534 ±  150.938  ops/s
JDK.8  CloningBench.medium     COPY_WITH_COPY_CONSTRUCTOR  thrpt   20  6307.633 ±  227.060  ops/s
JDK.8  CloningBench.medium  COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20  6392.855 ±  107.891  ops/s
JDK.8  CloningBench.small                           CLONE  thrpt   20  8935.874 ±  110.880  ops/s
JDK.8  CloningBench.small      COPY_WITH_BUILDER_ALL_ARGS  thrpt   20  8455.160 ±  176.298  ops/s
JDK.8  CloningBench.small   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   20  6740.788 ± 1001.539  ops/s
JDK.8  CloningBench.small      COPY_WITH_REUSABLE_BUILDER  thrpt   20  8439.873 ±  209.210  ops/s
JDK.8  CloningBench.small      COPY_WITH_COPY_CONSTRUCTOR  thrpt   20  9396.896 ±  195.365  ops/s
JDK.8  CloningBench.small   COPY_WITH_ALL_ARG_CONSTRUCTOR
JDK    Benchmark                               (strategy)   Mode  Cnt      Score      Error  Units
JDK.11 CloningBench.large                           CLONE  thrpt   20   5240.264 ±  101.668  ops/s
JDK.11 CloningBench.large   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20   3754.651 ±   87.120  ops/s
JDK.11 CloningBench.medium                          CLONE  thrpt   20   8128.781 ±  131.394  ops/s
JDK.11 CloningBench.medium  COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20   8532.549 ±  187.648  ops/s
JDK.11 CloningBench.small                           CLONE  thrpt   20  10493.559 ± 1372.832  ops/s
JDK.11 CloningBench.small   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20  11949.520 ±  196.178  ops/s
JDK.14 CloningBench.large                           CLONE  thrpt   20  3724.473 ±  67.238  ops/s
JDK.14 CloningBench.large   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20  2637.351 ±  60.590  ops/s
JDK.14 CloningBench.medium                          CLONE  thrpt   20  6804.835 ± 107.639  ops/s
JDK.14 CloningBench.medium  COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20  6830.661 ± 119.352  ops/s
JDK.14 CloningBench.small                           CLONE  thrpt   20  8549.896 ± 200.845  ops/s
JDK.14 CloningBench.small   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20  9563.711 ± 137.092  ops/s
JDK.17 CloningBench.large                           CLONE  thrpt   20   5860.107 ± 126.805  ops/s
JDK.17 CloningBench.large   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20   4430.562 ± 128.661  ops/s
JDK.17 CloningBench.medium                          CLONE  thrpt   20   8166.007 ± 197.361  ops/s
JDK.17 CloningBench.medium  COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20   8861.177 ± 136.496  ops/s
JDK.17 CloningBench.small                           CLONE  thrpt   20  10557.506 ± 211.234  ops/s
JDK.17 CloningBench.small   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20  11966.681 ± 501.973  ops/s
JDK.8  CloningBench.large                           CLONE  thrpt   20  5032.693 ±   22.936  ops/s
JDK.8  CloningBench.large   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20  4075.246 ±   64.673  ops/s
JDK.8  CloningBench.medium                          CLONE  thrpt   20  7379.507 ±  110.705  ops/s
JDK.8  CloningBench.medium  COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20  6392.855 ±  107.891  ops/s
JDK.8  CloningBench.small                           CLONE  thrpt   20  8935.874 ±  110.880  ops/s
JDK.8  CloningBench.small   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20  9377.075 ±  138.255  ops/s
```

## Findings

- CLONE vs COPY_WITH_ALL_ARG_CONSTRUCTOR

```bench::CloningBench.*JDK.8.*(CLONE|COPY_WITH_ALL_ARG_CONSTRUCTOR)
JDK    Benchmark                               (strategy)   Mode  Cnt      Score      Error  Units
JDK.11 CloningBench.large                           CLONE  thrpt   20   5240.264 ±  101.668  ops/s
JDK.11 CloningBench.large      COPY_WITH_BUILDER_ALL_ARGS  thrpt   20   3711.563 ±   99.253  ops/s
JDK.11 CloningBench.large   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   20   3093.465 ±  897.450  ops/s
JDK.11 CloningBench.large      COPY_WITH_REUSABLE_BUILDER  thrpt   20   3554.340 ±  271.224  ops/s
JDK.11 CloningBench.large      COPY_WITH_COPY_CONSTRUCTOR  thrpt   20   3798.551 ±   88.969  ops/s
JDK.11 CloningBench.large   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20   3754.651 ±   87.120  ops/s
JDK.11 CloningBench.medium                          CLONE  thrpt   20   8128.781 ±  131.394  ops/s
JDK.11 CloningBench.medium     COPY_WITH_BUILDER_ALL_ARGS  thrpt   20   7012.019 ±  144.301  ops/s
JDK.11 CloningBench.medium  COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   20   6999.962 ±  118.406  ops/s
JDK.11 CloningBench.medium     COPY_WITH_REUSABLE_BUILDER  thrpt   20   6645.933 ±  189.342  ops/s
JDK.11 CloningBench.medium     COPY_WITH_COPY_CONSTRUCTOR  thrpt   20   8572.372 ±  196.797  ops/s
JDK.11 CloningBench.medium  COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20   8532.549 ±  187.648  ops/s
JDK.11 CloningBench.small                           CLONE  thrpt   20  10493.559 ± 1372.832  ops/s
JDK.11 CloningBench.small      COPY_WITH_BUILDER_ALL_ARGS  thrpt   20   9277.643 ±  120.404  ops/s
JDK.11 CloningBench.small   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   20   9382.978 ±  177.282  ops/s
JDK.11 CloningBench.small      COPY_WITH_REUSABLE_BUILDER  thrpt   20   9337.244 ±  150.420  ops/s
JDK.11 CloningBench.small      COPY_WITH_COPY_CONSTRUCTOR  thrpt   20  12151.003 ±  368.492  ops/s
JDK.11 CloningBench.small   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20  11949.520 ±  196.178  ops/s
JDK.14 CloningBench.large                           CLONE  thrpt   20  3724.473 ±  67.238  ops/s
JDK.14 CloningBench.large      COPY_WITH_BUILDER_ALL_ARGS  thrpt   20  2698.724 ±  60.540  ops/s
JDK.14 CloningBench.large   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   20  2637.842 ±  57.003  ops/s
JDK.14 CloningBench.large      COPY_WITH_REUSABLE_BUILDER  thrpt   20  2425.109 ± 126.367  ops/s
JDK.14 CloningBench.large      COPY_WITH_COPY_CONSTRUCTOR  thrpt   20  2731.811 ±  54.167  ops/s
JDK.14 CloningBench.large   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20  2637.351 ±  60.590  ops/s
JDK.14 CloningBench.medium                          CLONE  thrpt   20  6804.835 ± 107.639  ops/s
JDK.14 CloningBench.medium     COPY_WITH_BUILDER_ALL_ARGS  thrpt   20  5504.529 ± 156.353  ops/s
JDK.14 CloningBench.medium  COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   20  5483.514 ± 125.635  ops/s
JDK.14 CloningBench.medium     COPY_WITH_REUSABLE_BUILDER  thrpt   20  5224.501 ±  87.924  ops/s
JDK.14 CloningBench.medium     COPY_WITH_COPY_CONSTRUCTOR  thrpt   20  6954.551 ±  65.611  ops/s
JDK.14 CloningBench.medium  COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20  6830.661 ± 119.352  ops/s
JDK.14 CloningBench.small                           CLONE  thrpt   20  8549.896 ± 200.845  ops/s
JDK.14 CloningBench.small      COPY_WITH_BUILDER_ALL_ARGS  thrpt   20  6926.420 ± 236.862  ops/s
JDK.14 CloningBench.small   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   20  7283.411 ±  85.717  ops/s
JDK.14 CloningBench.small      COPY_WITH_REUSABLE_BUILDER  thrpt   20  7132.466 ± 219.953  ops/s
JDK.14 CloningBench.small      COPY_WITH_COPY_CONSTRUCTOR  thrpt   20  9470.555 ± 162.024  ops/s
JDK.14 CloningBench.small   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20  9563.711 ± 137.092  ops/s
JDK.17 CloningBench.large                           CLONE  thrpt   20   5860.107 ± 126.805  ops/s
JDK.17 CloningBench.large      COPY_WITH_BUILDER_ALL_ARGS  thrpt   20   3663.842 ± 103.540  ops/s
JDK.17 CloningBench.large   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   20   3674.939 ± 109.763  ops/s
JDK.17 CloningBench.large      COPY_WITH_REUSABLE_BUILDER  thrpt   20   3643.535 ±  61.396  ops/s
JDK.17 CloningBench.large      COPY_WITH_COPY_CONSTRUCTOR  thrpt   20   4948.810 ± 108.767  ops/s
JDK.17 CloningBench.large   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20   4430.562 ± 128.661  ops/s
JDK.17 CloningBench.medium                          CLONE  thrpt   20   8166.007 ± 197.361  ops/s
JDK.17 CloningBench.medium     COPY_WITH_BUILDER_ALL_ARGS  thrpt   20   7370.319 ± 253.445  ops/s
JDK.17 CloningBench.medium  COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   20   7108.167 ± 371.933  ops/s
JDK.17 CloningBench.medium     COPY_WITH_REUSABLE_BUILDER  thrpt   20   6855.777 ± 107.247  ops/s
JDK.17 CloningBench.medium     COPY_WITH_COPY_CONSTRUCTOR  thrpt   20   9060.998 ± 172.136  ops/s
JDK.17 CloningBench.medium  COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20   8861.177 ± 136.496  ops/s
JDK.17 CloningBench.small                           CLONE  thrpt   20  10557.506 ± 211.234  ops/s
JDK.17 CloningBench.small      COPY_WITH_BUILDER_ALL_ARGS  thrpt   20  10369.827 ± 262.992  ops/s
JDK.17 CloningBench.small   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   20   9481.471 ± 135.233  ops/s
JDK.17 CloningBench.small      COPY_WITH_REUSABLE_BUILDER  thrpt   20   9146.890 ± 534.802  ops/s
JDK.17 CloningBench.small      COPY_WITH_COPY_CONSTRUCTOR  thrpt   20  12372.289 ± 310.854  ops/s
JDK.17 CloningBench.small   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20  11966.681 ± 501.973  ops/s
JDK.8  CloningBench.large                           CLONE  thrpt   20  5032.693 ±   22.936  ops/s
JDK.8  CloningBench.large      COPY_WITH_BUILDER_ALL_ARGS  thrpt   20  3630.299 ±  246.530  ops/s
JDK.8  CloningBench.large   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   20  3652.449 ±  213.062  ops/s
JDK.8  CloningBench.large      COPY_WITH_REUSABLE_BUILDER  thrpt   20  3402.654 ±  176.773  ops/s
JDK.8  CloningBench.large      COPY_WITH_COPY_CONSTRUCTOR  thrpt   20  4004.836 ±   53.637  ops/s
JDK.8  CloningBench.large   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20  4075.246 ±   64.673  ops/s
JDK.8  CloningBench.medium                          CLONE  thrpt   20  7379.507 ±  110.705  ops/s
JDK.8  CloningBench.medium     COPY_WITH_BUILDER_ALL_ARGS  thrpt   20  6161.958 ±  171.620  ops/s
JDK.8  CloningBench.medium  COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   20  6225.527 ±   67.815  ops/s
JDK.8  CloningBench.medium     COPY_WITH_REUSABLE_BUILDER  thrpt   20  6216.534 ±  150.938  ops/s
JDK.8  CloningBench.medium     COPY_WITH_COPY_CONSTRUCTOR  thrpt   20  6307.633 ±  227.060  ops/s
JDK.8  CloningBench.medium  COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20  6392.855 ±  107.891  ops/s
JDK.8  CloningBench.small                           CLONE  thrpt   20  8935.874 ±  110.880  ops/s
JDK.8  CloningBench.small      COPY_WITH_BUILDER_ALL_ARGS  thrpt   20  8455.160 ±  176.298  ops/s
JDK.8  CloningBench.small   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   20  6740.788 ± 1001.539  ops/s
JDK.8  CloningBench.small      COPY_WITH_REUSABLE_BUILDER  thrpt   20  8439.873 ±  209.210  ops/s
JDK.8  CloningBench.small      COPY_WITH_COPY_CONSTRUCTOR  thrpt   20  9396.896 ±  195.365  ops/s
JDK.8  CloningBench.small   COPY_WITH_ALL_ARG_CONSTRUCTOR
JDK    Benchmark                               (strategy)   Mode  Cnt      Score      Error  Units
JDK.11 CloningBench.large                           CLONE  thrpt   20   5240.264 ±  101.668  ops/s
JDK.11 CloningBench.large   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20   3754.651 ±   87.120  ops/s
JDK.11 CloningBench.medium                          CLONE  thrpt   20   8128.781 ±  131.394  ops/s
JDK.11 CloningBench.medium  COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20   8532.549 ±  187.648  ops/s
JDK.11 CloningBench.small                           CLONE  thrpt   20  10493.559 ± 1372.832  ops/s
JDK.11 CloningBench.small   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20  11949.520 ±  196.178  ops/s
JDK.14 CloningBench.large                           CLONE  thrpt   20  3724.473 ±  67.238  ops/s
JDK.14 CloningBench.large   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20  2637.351 ±  60.590  ops/s
JDK.14 CloningBench.medium                          CLONE  thrpt   20  6804.835 ± 107.639  ops/s
JDK.14 CloningBench.medium  COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20  6830.661 ± 119.352  ops/s
JDK.14 CloningBench.small                           CLONE  thrpt   20  8549.896 ± 200.845  ops/s
JDK.14 CloningBench.small   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20  9563.711 ± 137.092  ops/s
JDK.17 CloningBench.large                           CLONE  thrpt   20   5860.107 ± 126.805  ops/s
JDK.17 CloningBench.large   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20   4430.562 ± 128.661  ops/s
JDK.17 CloningBench.medium                          CLONE  thrpt   20   8166.007 ± 197.361  ops/s
JDK.17 CloningBench.medium  COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20   8861.177 ± 136.496  ops/s
JDK.17 CloningBench.small                           CLONE  thrpt   20  10557.506 ± 211.234  ops/s
JDK.17 CloningBench.small   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20  11966.681 ± 501.973  ops/s
JDK.8  CloningBench.large                           CLONE  thrpt   20  5032.693 ±   22.936  ops/s
JDK.8  CloningBench.large   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20  4075.246 ±   64.673  ops/s
JDK.8  CloningBench.medium                          CLONE  thrpt   20  7379.507 ±  110.705  ops/s
JDK.8  CloningBench.medium  COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20  6392.855 ±  107.891  ops/s
JDK.8  CloningBench.small                           CLONE  thrpt   20  8935.874 ±  110.880  ops/s
JDK.8  CloningBench.small   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   20  9377.075 ±  138.255  ops/s
```

## Discussion



## Conclusions

- Clone is only worth considering for medium to large objects (objects with 8+ fields)
- Using an all arg constructor over single arg has little impact
- Using a builder does have an impact especially for smaller objects
