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
JDK.11 CloningBench.large                       CLONE  thrpt   15   273.615 ±  8.085  ops/s
JDK.11 CloningBench.large       BUILDER_COPY_ALL_ARGS  thrpt   15   239.893 ± 11.235  ops/s
JDK.11 CloningBench.large        BUILDER_COPY_ONE_ARG  thrpt   15   224.596 ± 20.600  ops/s
JDK.11 CloningBench.large     BUILDER_COPY_WITH_REUSE  thrpt   15   199.478 ±  5.176  ops/s
JDK.11 CloningBench.large    CONSTRUCTOR_COPY_ONE_ARG  thrpt   15   241.237 ± 12.153  ops/s
JDK.11 CloningBench.large   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15   271.665 ±  9.866  ops/s
JDK.11 CloningBench.medium                      CLONE  thrpt   15   680.474 ± 24.896  ops/s
JDK.11 CloningBench.medium      BUILDER_COPY_ALL_ARGS  thrpt   15   636.211 ± 15.472  ops/s
JDK.11 CloningBench.medium       BUILDER_COPY_ONE_ARG  thrpt   15   632.795 ± 16.760  ops/s
JDK.11 CloningBench.medium    BUILDER_COPY_WITH_REUSE  thrpt   15   668.214 ±  8.303  ops/s
JDK.11 CloningBench.medium   CONSTRUCTOR_COPY_ONE_ARG  thrpt   15   648.805 ± 13.319  ops/s
JDK.11 CloningBench.medium  CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15   659.897 ± 16.761  ops/s
JDK.11 CloningBench.small                       CLONE  thrpt   15  1052.085 ± 12.858  ops/s
JDK.11 CloningBench.small       BUILDER_COPY_ALL_ARGS  thrpt   15  1031.220 ± 27.164  ops/s
JDK.11 CloningBench.small        BUILDER_COPY_ONE_ARG  thrpt   15  1013.009 ± 19.856  ops/s
JDK.11 CloningBench.small     BUILDER_COPY_WITH_REUSE  thrpt   15  1016.743 ± 24.485  ops/s
JDK.11 CloningBench.small    CONSTRUCTOR_COPY_ONE_ARG  thrpt   15  1032.234 ± 34.300  ops/s
JDK.11 CloningBench.small   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15  1010.194 ± 14.801  ops/s
JDK.14 CloningBench.large                       CLONE  thrpt   15   256.374 ±  5.480  ops/s
JDK.14 CloningBench.large       BUILDER_COPY_ALL_ARGS  thrpt   15   176.007 ±  4.482  ops/s
JDK.14 CloningBench.large        BUILDER_COPY_ONE_ARG  thrpt   15   173.938 ±  3.511  ops/s
JDK.14 CloningBench.large     BUILDER_COPY_WITH_REUSE  thrpt   15   170.197 ±  3.604  ops/s
JDK.14 CloningBench.large    CONSTRUCTOR_COPY_ONE_ARG  thrpt   15   210.684 ±  3.085  ops/s
JDK.14 CloningBench.large   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15   189.367 ±  3.081  ops/s
JDK.14 CloningBench.medium                      CLONE  thrpt   15   755.824 ± 47.880  ops/s
JDK.14 CloningBench.medium      BUILDER_COPY_ALL_ARGS  thrpt   15   644.951 ± 18.577  ops/s
JDK.14 CloningBench.medium       BUILDER_COPY_ONE_ARG  thrpt   15   661.407 ± 11.308  ops/s
JDK.14 CloningBench.medium    BUILDER_COPY_WITH_REUSE  thrpt   15   632.152 ± 10.817  ops/s
JDK.14 CloningBench.medium   CONSTRUCTOR_COPY_ONE_ARG  thrpt   15   653.944 ± 12.271  ops/s
JDK.14 CloningBench.medium  CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15   634.980 ± 10.642  ops/s
JDK.14 CloningBench.small                       CLONE  thrpt   15  1294.598 ± 14.761  ops/s
JDK.14 CloningBench.small       BUILDER_COPY_ALL_ARGS  thrpt   15  1189.410 ± 18.407  ops/s
JDK.14 CloningBench.small        BUILDER_COPY_ONE_ARG  thrpt   15  1181.932 ± 11.929  ops/s
JDK.14 CloningBench.small     BUILDER_COPY_WITH_REUSE  thrpt   15  1182.644 ± 12.675  ops/s
JDK.14 CloningBench.small    CONSTRUCTOR_COPY_ONE_ARG  thrpt   15  1172.144 ± 15.527  ops/s
JDK.14 CloningBench.small   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15  1188.309 ±  8.279  ops/s
JDK.17 CloningBench.large                       CLONE  thrpt   15   344.486 ±  6.082  ops/s
JDK.17 CloningBench.large       BUILDER_COPY_ALL_ARGS  thrpt   15   249.686 ±  4.078  ops/s
JDK.17 CloningBench.large        BUILDER_COPY_ONE_ARG  thrpt   15   255.099 ±  4.977  ops/s
JDK.17 CloningBench.large     BUILDER_COPY_WITH_REUSE  thrpt   15   240.971 ±  5.163  ops/s
JDK.17 CloningBench.large    CONSTRUCTOR_COPY_ONE_ARG  thrpt   15   277.520 ±  4.682  ops/s
JDK.17 CloningBench.large   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15   259.783 ±  6.468  ops/s
JDK.17 CloningBench.medium                      CLONE  thrpt   15   731.030 ±  5.390  ops/s
JDK.17 CloningBench.medium      BUILDER_COPY_ALL_ARGS  thrpt   15   705.453 ± 11.559  ops/s
JDK.17 CloningBench.medium       BUILDER_COPY_ONE_ARG  thrpt   15   655.135 ± 62.027  ops/s
JDK.17 CloningBench.medium    BUILDER_COPY_WITH_REUSE  thrpt   15   629.752 ±  8.869  ops/s
JDK.17 CloningBench.medium   CONSTRUCTOR_COPY_ONE_ARG  thrpt   15   667.308 ± 17.348  ops/s
JDK.17 CloningBench.medium  CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15   659.989 ±  5.873  ops/s
JDK.17 CloningBench.small                       CLONE  thrpt   15  1186.305 ± 14.753  ops/s
JDK.17 CloningBench.small       BUILDER_COPY_ALL_ARGS  thrpt   15  1166.699 ± 14.608  ops/s
JDK.17 CloningBench.small        BUILDER_COPY_ONE_ARG  thrpt   15  1172.351 ± 12.091  ops/s
JDK.17 CloningBench.small     BUILDER_COPY_WITH_REUSE  thrpt   15  1187.265 ± 14.307  ops/s
JDK.17 CloningBench.small    CONSTRUCTOR_COPY_ONE_ARG  thrpt   15  1148.729 ±  8.004  ops/s
JDK.17 CloningBench.small   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15  1124.931 ± 17.241  ops/s
JDK.8  CloningBench.large                       CLONE  thrpt   15   215.339 ± 12.212  ops/s
JDK.8  CloningBench.large       BUILDER_COPY_ALL_ARGS  thrpt   15   188.791 ±  4.690  ops/s
JDK.8  CloningBench.large        BUILDER_COPY_ONE_ARG  thrpt   15   209.931 ±  6.850  ops/s
JDK.8  CloningBench.large     BUILDER_COPY_WITH_REUSE  thrpt   15   190.441 ±  6.992  ops/s
JDK.8  CloningBench.large    CONSTRUCTOR_COPY_ONE_ARG  thrpt   15   211.009 ±  4.572  ops/s
JDK.8  CloningBench.large   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15   222.029 ±  9.867  ops/s
JDK.8  CloningBench.medium                      CLONE  thrpt   15   620.066 ±  7.163  ops/s
JDK.8  CloningBench.medium      BUILDER_COPY_ALL_ARGS  thrpt   15   601.281 ± 27.966  ops/s
JDK.8  CloningBench.medium       BUILDER_COPY_ONE_ARG  thrpt   15   577.097 ± 51.851  ops/s
JDK.8  CloningBench.medium    BUILDER_COPY_WITH_REUSE  thrpt   15   500.384 ± 24.622  ops/s
JDK.8  CloningBench.medium   CONSTRUCTOR_COPY_ONE_ARG  thrpt   15   623.213 ± 21.136  ops/s
JDK.8  CloningBench.medium  CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15   625.909 ± 20.458  ops/s
JDK.8  CloningBench.small                       CLONE  thrpt   15  1033.064 ±  4.583  ops/s
JDK.8  CloningBench.small       BUILDER_COPY_ALL_ARGS  thrpt   15  1037.075 ±  3.469  ops/s
JDK.8  CloningBench.small        BUILDER_COPY_ONE_ARG  thrpt   15  1038.377 ±  4.963  ops/s
JDK.8  CloningBench.small     BUILDER_COPY_WITH_REUSE  thrpt   15  1040.672 ±  2.944  ops/s
JDK.8  CloningBench.small    CONSTRUCTOR_COPY_ONE_ARG  thrpt   15  1043.629 ±  3.491  ops/s
JDK.8  CloningBench.small   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15  1044.181 ±  2.572  ops/s
```

## Findings

### CLONE vs CONSTRUCTOR_COPY_ALL_ARGS

CONSTRUCTOR_COPY_ALL_ARGS was chosen because it was the most efficient of the other strategies.

```bench::JDK.*CloningBench.*(CLONE|CONSTRUCTOR_COPY_ALL_ARGS)
JDK    Benchmark                           (strategy)   Mode  Cnt     Score    Error  Units
JDK.11 CloningBench.large                       CLONE  thrpt   15   273.615 ±  8.085  ops/s
JDK.11 CloningBench.large   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15   271.665 ±  9.866  ops/s
JDK.11 CloningBench.medium                      CLONE  thrpt   15   680.474 ± 24.896  ops/s
JDK.11 CloningBench.medium  CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15   659.897 ± 16.761  ops/s
JDK.11 CloningBench.small                       CLONE  thrpt   15  1052.085 ± 12.858  ops/s
JDK.11 CloningBench.small   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15  1010.194 ± 14.801  ops/s
JDK.14 CloningBench.large                       CLONE  thrpt   15   256.374 ±  5.480  ops/s
JDK.14 CloningBench.large   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15   189.367 ±  3.081  ops/s
JDK.14 CloningBench.medium                      CLONE  thrpt   15   755.824 ± 47.880  ops/s
JDK.14 CloningBench.medium  CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15   634.980 ± 10.642  ops/s
JDK.14 CloningBench.small                       CLONE  thrpt   15  1294.598 ± 14.761  ops/s
JDK.14 CloningBench.small   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15  1188.309 ±  8.279  ops/s
JDK.17 CloningBench.large                       CLONE  thrpt   15   344.486 ±  6.082  ops/s
JDK.17 CloningBench.large   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15   259.783 ±  6.468  ops/s
JDK.17 CloningBench.medium                      CLONE  thrpt   15   731.030 ±  5.390  ops/s
JDK.17 CloningBench.medium  CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15   659.989 ±  5.873  ops/s
JDK.17 CloningBench.small                       CLONE  thrpt   15  1186.305 ± 14.753  ops/s
JDK.17 CloningBench.small   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15  1124.931 ± 17.241  ops/s
JDK.8  CloningBench.large                       CLONE  thrpt   15   215.339 ± 12.212  ops/s
JDK.8  CloningBench.large   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15   222.029 ±  9.867  ops/s
JDK.8  CloningBench.medium                      CLONE  thrpt   15   620.066 ±  7.163  ops/s
JDK.8  CloningBench.medium  CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15   625.909 ± 20.458  ops/s
JDK.8  CloningBench.small                       CLONE  thrpt   15  1033.064 ±  4.583  ops/s
JDK.8  CloningBench.small   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   15  1044.181 ±  2.572  ops/s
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
