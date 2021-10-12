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
JDK    Benchmark                               (strategy)   Mode  Cnt     Score      Error  Units
JDK.11 CloningBench.large                           CLONE  thrpt   15  3927.036 ±   59.749  ops/s
JDK.11 CloningBench.large      COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  3157.950 ±   63.386  ops/s
JDK.11 CloningBench.large   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  3177.706 ±   85.974  ops/s
JDK.11 CloningBench.large      COPY_WITH_REUSABLE_BUILDER  thrpt   15  3144.075 ±   32.759  ops/s
JDK.11 CloningBench.large      COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  3437.789 ±  119.079  ops/s
JDK.11 CloningBench.large   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  3428.651 ±   35.722  ops/s
JDK.11 CloningBench.medium                          CLONE  thrpt   15  6629.884 ±   63.952  ops/s
JDK.11 CloningBench.medium     COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  5586.258 ±  181.934  ops/s
JDK.11 CloningBench.medium  COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  5449.563 ±  104.007  ops/s
JDK.11 CloningBench.medium     COPY_WITH_REUSABLE_BUILDER  thrpt   15  5365.583 ±   37.882  ops/s
JDK.11 CloningBench.medium     COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  6725.431 ±   46.330  ops/s
JDK.11 CloningBench.medium  COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  6740.439 ±   49.176  ops/s
JDK.11 CloningBench.small                           CLONE  thrpt   15  8680.207 ±  441.648  ops/s
JDK.11 CloningBench.small      COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  7205.751 ± 1199.909  ops/s
JDK.11 CloningBench.small   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  7373.385 ±  508.761  ops/s
JDK.11 CloningBench.small      COPY_WITH_REUSABLE_BUILDER  thrpt   15  7220.827 ±   59.133  ops/s
JDK.11 CloningBench.small      COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  9583.890 ±  102.998  ops/s
JDK.11 CloningBench.small   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  9539.653 ±  250.390  ops/s
JDK.14 CloningBench.large                           CLONE  thrpt   15  3312.463 ±  81.403  ops/s
JDK.14 CloningBench.large      COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  2479.755 ±  75.553  ops/s
JDK.14 CloningBench.large   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  2514.478 ±  47.881  ops/s
JDK.14 CloningBench.large      COPY_WITH_REUSABLE_BUILDER  thrpt   15  2438.158 ±  58.276  ops/s
JDK.14 CloningBench.large      COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  2864.122 ±  59.482  ops/s
JDK.14 CloningBench.large   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  2730.754 ±  98.163  ops/s
JDK.14 CloningBench.medium                          CLONE  thrpt   15  5448.008 ±  84.996  ops/s
JDK.14 CloningBench.medium     COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  4450.945 ± 121.662  ops/s
JDK.14 CloningBench.medium  COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  4629.083 ± 118.991  ops/s
JDK.14 CloningBench.medium     COPY_WITH_REUSABLE_BUILDER  thrpt   15  4359.759 ± 122.058  ops/s
JDK.14 CloningBench.medium     COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  5238.799 ± 106.643  ops/s
JDK.14 CloningBench.medium  COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  5332.107 ±  99.949  ops/s
JDK.14 CloningBench.small                           CLONE  thrpt   15  7156.913 ± 172.740  ops/s
JDK.14 CloningBench.small      COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  6226.298 ± 229.099  ops/s
JDK.14 CloningBench.small   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  6271.772 ± 152.247  ops/s
JDK.14 CloningBench.small      COPY_WITH_REUSABLE_BUILDER  thrpt   15  6205.667 ± 149.533  ops/s
JDK.14 CloningBench.small      COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  7407.183 ± 407.283  ops/s
JDK.14 CloningBench.small   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  7544.933 ± 111.585  ops/s
JDK.17 CloningBench.large                           CLONE  thrpt   15  3257.439 ±  87.886  ops/s
JDK.17 CloningBench.large      COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  2541.901 ±  46.094  ops/s
JDK.17 CloningBench.large   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  2567.062 ±  37.424  ops/s
JDK.17 CloningBench.large      COPY_WITH_REUSABLE_BUILDER  thrpt   15  2490.437 ±  28.951  ops/s
JDK.17 CloningBench.large      COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  3079.683 ±  56.848  ops/s
JDK.17 CloningBench.large   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  2866.423 ±  69.179  ops/s
JDK.17 CloningBench.medium                          CLONE  thrpt   15  5263.284 ±  55.666  ops/s
JDK.17 CloningBench.medium     COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  4430.981 ± 189.037  ops/s
JDK.17 CloningBench.medium  COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  4445.754 ± 192.619  ops/s
JDK.17 CloningBench.medium     COPY_WITH_REUSABLE_BUILDER  thrpt   15  4245.829 ±  33.912  ops/s
JDK.17 CloningBench.medium     COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  5368.303 ±  79.787  ops/s
JDK.17 CloningBench.medium  COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  5160.772 ±  53.662  ops/s
JDK.17 CloningBench.small                           CLONE  thrpt   15  7129.119 ± 106.374  ops/s
JDK.17 CloningBench.small      COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  6016.703 ±  76.222  ops/s
JDK.17 CloningBench.small   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  5908.288 ± 141.125  ops/s
JDK.17 CloningBench.small      COPY_WITH_REUSABLE_BUILDER  thrpt   15  5886.927 ±  83.496  ops/s
JDK.17 CloningBench.small      COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  7816.768 ±  75.334  ops/s
JDK.17 CloningBench.small   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  8162.461 ±  51.989  ops/s
JDK.8  CloningBench.large                           CLONE  thrpt   15  3805.932 ±  92.995  ops/s
JDK.8  CloningBench.large      COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  2900.136 ±  88.787  ops/s
JDK.8  CloningBench.large   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  2936.544 ±  90.977  ops/s
JDK.8  CloningBench.large      COPY_WITH_REUSABLE_BUILDER  thrpt   15  2812.872 ±  73.753  ops/s
JDK.8  CloningBench.large      COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  3497.828 ±  75.263  ops/s
JDK.8  CloningBench.large   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  3555.987 ± 105.553  ops/s
JDK.8  CloningBench.medium                          CLONE  thrpt   15  6108.075 ± 160.596  ops/s
JDK.8  CloningBench.medium     COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  4750.906 ± 106.948  ops/s
JDK.8  CloningBench.medium  COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  4974.491 ± 106.186  ops/s
JDK.8  CloningBench.medium     COPY_WITH_REUSABLE_BUILDER  thrpt   15  4610.878 ± 213.548  ops/s
JDK.8  CloningBench.medium     COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  5627.684 ± 209.577  ops/s
JDK.8  CloningBench.medium  COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  5718.328 ± 131.784  ops/s
JDK.8  CloningBench.small                           CLONE  thrpt   15  7992.167 ± 194.352  ops/s
JDK.8  CloningBench.small      COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  7258.495 ± 270.726  ops/s
JDK.8  CloningBench.small   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  6987.139 ± 247.243  ops/s
JDK.8  CloningBench.small      COPY_WITH_REUSABLE_BUILDER  thrpt   15  6843.088 ± 241.549  ops/s
JDK.8  CloningBench.small      COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  7983.932 ± 222.156  ops/s
JDK.8  CloningBench.small   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  7755.339 ± 198.587  ops/s
```

## Findings

- CLONE vs COPY_WITH_ALL_ARG_CONSTRUCTOR

```bench::JDK.8.*CloningBench.*(CLONE|COPY_WITH_ALL_ARG_CONSTRUCTOR)
JDK    Benchmark                               (strategy)   Mode  Cnt     Score      Error  Units
JDK.8  CloningBench.large                           CLONE  thrpt   15  3805.932 ±  92.995  ops/s
JDK.8  CloningBench.large   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  3555.987 ± 105.553  ops/s
JDK.8  CloningBench.medium                          CLONE  thrpt   15  6108.075 ± 160.596  ops/s
JDK.8  CloningBench.medium  COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  5718.328 ± 131.784  ops/s
JDK.8  CloningBench.small                           CLONE  thrpt   15  7992.167 ± 194.352  ops/s
JDK.8  CloningBench.small   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  7755.339 ± 198.587  ops/s
```

## Discussion



## Conclusions

- Clone is only worth considering for medium to large objects (objects with 8+ fields)
- Using an all arg constructor over single arg has little impact
- Using a builder does have an impact especially for smaller objects
