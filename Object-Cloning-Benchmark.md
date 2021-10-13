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
JDK.11 CloningBench.large                       CLONE  thrpt   20   334.776 ± 11.418  ops/s
JDK.11 CloningBench.large       BUILDER_COPY_ALL_ARGS  thrpt   20   269.647 ±  9.805  ops/s
JDK.11 CloningBench.large        BUILDER_COPY_ONE_ARG  thrpt   20   268.664 ± 16.520  ops/s
JDK.11 CloningBench.large     BUILDER_COPY_WITH_REUSE  thrpt   20   259.702 ±  7.028  ops/s
JDK.11 CloningBench.large    CONSTRUCTOR_COPY_ONE_ARG  thrpt   20   287.342 ± 14.660  ops/s
JDK.11 CloningBench.large   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   20   285.717 ±  9.498  ops/s
JDK.11 CloningBench.medium                      CLONE  thrpt   20   848.945 ±  8.155  ops/s
JDK.11 CloningBench.medium      BUILDER_COPY_ALL_ARGS  thrpt   20   783.310 ± 12.786  ops/s
JDK.11 CloningBench.medium       BUILDER_COPY_ONE_ARG  thrpt   20   787.583 ± 10.044  ops/s
JDK.11 CloningBench.medium    BUILDER_COPY_WITH_REUSE  thrpt   20   776.119 ±  8.861  ops/s
JDK.11 CloningBench.medium   CONSTRUCTOR_COPY_ONE_ARG  thrpt   20   797.726 ± 12.838  ops/s
JDK.11 CloningBench.medium  CONSTRUCTOR_COPY_ALL_ARGS  thrpt   20   789.643 ± 14.125  ops/s
JDK.11 CloningBench.small                       CLONE  thrpt   20  1377.809 ± 16.717  ops/s
JDK.11 CloningBench.small       BUILDER_COPY_ALL_ARGS  thrpt   20  1330.544 ± 16.474  ops/s
JDK.11 CloningBench.small        BUILDER_COPY_ONE_ARG  thrpt   20  1325.168 ± 15.180  ops/s
JDK.11 CloningBench.small     BUILDER_COPY_WITH_REUSE  thrpt   20  1310.729 ± 11.692  ops/s
JDK.11 CloningBench.small    CONSTRUCTOR_COPY_ONE_ARG  thrpt   20  1301.190 ± 10.587  ops/s
JDK.11 CloningBench.small   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   20  1298.080 ± 13.821  ops/s
JDK.14 CloningBench.large                       CLONE  thrpt   20   359.366 ±  2.735  ops/s
JDK.14 CloningBench.large       BUILDER_COPY_ALL_ARGS  thrpt   20   274.925 ±  2.559  ops/s
JDK.14 CloningBench.large        BUILDER_COPY_ONE_ARG  thrpt   20   268.687 ±  6.203  ops/s
JDK.14 CloningBench.large     BUILDER_COPY_WITH_REUSE  thrpt   20   249.518 ± 15.858  ops/s
JDK.14 CloningBench.large    CONSTRUCTOR_COPY_ONE_ARG  thrpt   20   244.000 ± 29.943  ops/s
JDK.14 CloningBench.large   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   20   252.505 ± 21.988  ops/s
JDK.14 CloningBench.medium                      CLONE  thrpt   20   731.993 ± 12.952  ops/s
JDK.14 CloningBench.medium      BUILDER_COPY_ALL_ARGS  thrpt   20   653.285 ±  4.128  ops/s
JDK.14 CloningBench.medium       BUILDER_COPY_ONE_ARG  thrpt   20   678.568 ± 10.389  ops/s
JDK.14 CloningBench.medium    BUILDER_COPY_WITH_REUSE  thrpt   20   680.323 ±  7.029  ops/s
JDK.14 CloningBench.medium   CONSTRUCTOR_COPY_ONE_ARG  thrpt   20   697.326 ±  5.987  ops/s
JDK.14 CloningBench.medium  CONSTRUCTOR_COPY_ALL_ARGS  thrpt   20   695.159 ±  5.835  ops/s
JDK.14 CloningBench.small                       CLONE  thrpt   20  1258.813 ± 11.360  ops/s
JDK.14 CloningBench.small       BUILDER_COPY_ALL_ARGS  thrpt   20  1194.330 ± 12.763  ops/s
JDK.14 CloningBench.small        BUILDER_COPY_ONE_ARG  thrpt   20  1168.673 ± 10.183  ops/s
JDK.14 CloningBench.small     BUILDER_COPY_WITH_REUSE  thrpt   20  1181.543 ± 13.401  ops/s
JDK.14 CloningBench.small    CONSTRUCTOR_COPY_ONE_ARG  thrpt   20  1082.339 ±  7.371  ops/s
JDK.14 CloningBench.small   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   20  1079.876 ±  4.882  ops/s
JDK.17 CloningBench.large                       CLONE  thrpt   20   364.530 ±  9.532  ops/s
JDK.17 CloningBench.large       BUILDER_COPY_ALL_ARGS  thrpt   20   244.788 ±  5.984  ops/s
JDK.17 CloningBench.large        BUILDER_COPY_ONE_ARG  thrpt   20   236.096 ±  4.769  ops/s
JDK.17 CloningBench.large     BUILDER_COPY_WITH_REUSE  thrpt   20   227.983 ±  3.832  ops/s
JDK.17 CloningBench.large    CONSTRUCTOR_COPY_ONE_ARG  thrpt   20   270.285 ±  7.014  ops/s
JDK.17 CloningBench.large   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   20   257.722 ±  5.301  ops/s
JDK.17 CloningBench.medium                      CLONE  thrpt   20   722.201 ± 18.847  ops/s
JDK.17 CloningBench.medium      BUILDER_COPY_ALL_ARGS  thrpt   20   704.345 ± 10.902  ops/s
JDK.17 CloningBench.medium       BUILDER_COPY_ONE_ARG  thrpt   20   641.510 ± 13.459  ops/s
JDK.17 CloningBench.medium    BUILDER_COPY_WITH_REUSE  thrpt   20   649.215 ±  8.792  ops/s
JDK.17 CloningBench.medium   CONSTRUCTOR_COPY_ONE_ARG  thrpt   20   672.056 ± 17.194  ops/s
JDK.17 CloningBench.medium  CONSTRUCTOR_COPY_ALL_ARGS  thrpt   20   638.503 ±  8.250  ops/s
JDK.17 CloningBench.small                       CLONE  thrpt   20  1338.027 ± 18.668  ops/s
JDK.17 CloningBench.small       BUILDER_COPY_ALL_ARGS  thrpt   20  1252.379 ± 23.906  ops/s
JDK.17 CloningBench.small        BUILDER_COPY_ONE_ARG  thrpt   20  1281.747 ± 12.683  ops/s
JDK.17 CloningBench.small     BUILDER_COPY_WITH_REUSE  thrpt   20  1257.881 ± 14.292  ops/s
JDK.17 CloningBench.small    CONSTRUCTOR_COPY_ONE_ARG  thrpt   20  1192.604 ± 13.189  ops/s
JDK.17 CloningBench.small   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   20  1223.663 ± 16.966  ops/s
JDK.8  CloningBench.large                       CLONE  thrpt   20   277.405 ±  4.448  ops/s
JDK.8  CloningBench.large       BUILDER_COPY_ALL_ARGS  thrpt   20   196.161 ±  3.932  ops/s
JDK.8  CloningBench.large        BUILDER_COPY_ONE_ARG  thrpt   20   194.951 ±  3.392  ops/s
JDK.8  CloningBench.large     BUILDER_COPY_WITH_REUSE  thrpt   20   192.194 ±  3.517  ops/s
JDK.8  CloningBench.large    CONSTRUCTOR_COPY_ONE_ARG  thrpt   20   226.360 ±  4.832  ops/s
JDK.8  CloningBench.large   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   20   240.013 ±  6.647  ops/s
JDK.8  CloningBench.medium                      CLONE  thrpt   20   600.413 ± 15.886  ops/s
JDK.8  CloningBench.medium      BUILDER_COPY_ALL_ARGS  thrpt   20   613.414 ± 13.066  ops/s
JDK.8  CloningBench.medium       BUILDER_COPY_ONE_ARG  thrpt   20   591.687 ± 16.665  ops/s
JDK.8  CloningBench.medium    BUILDER_COPY_WITH_REUSE  thrpt   20   493.215 ± 13.100  ops/s
JDK.8  CloningBench.medium   CONSTRUCTOR_COPY_ONE_ARG  thrpt   20   622.683 ± 15.606  ops/s
JDK.8  CloningBench.medium  CONSTRUCTOR_COPY_ALL_ARGS  thrpt   20   624.145 ± 14.419  ops/s
JDK.8  CloningBench.small                       CLONE  thrpt   20  1065.443 ± 11.767  ops/s
JDK.8  CloningBench.small       BUILDER_COPY_ALL_ARGS  thrpt   20  1132.902 ± 11.839  ops/s
JDK.8  CloningBench.small        BUILDER_COPY_ONE_ARG  thrpt   20  1130.420 ± 10.404  ops/s
JDK.8  CloningBench.small     BUILDER_COPY_WITH_REUSE  thrpt   20  1124.280 ± 15.550  ops/s
JDK.8  CloningBench.small    CONSTRUCTOR_COPY_ONE_ARG  thrpt   20  1152.278 ±  8.909  ops/s
JDK.8  CloningBench.small   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   20  1157.121 ±  9.982  ops/s
```

## Findings

### CLONE vs CONSTRUCTOR_COPY_ALL_ARGS

CONSTRUCTOR_COPY_ALL_ARGS was chosen because it was the most efficient of the other strategies.

```bench::JDK.*CloningBench.*(CLONE|CONSTRUCTOR_COPY_ALL_ARGS)
JDK    Benchmark                           (strategy)   Mode  Cnt     Score    Error  Units
JDK.11 CloningBench.large                       CLONE  thrpt   20   334.776 ± 11.418  ops/s
JDK.11 CloningBench.large   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   20   285.717 ±  9.498  ops/s
JDK.11 CloningBench.medium                      CLONE  thrpt   20   848.945 ±  8.155  ops/s
JDK.11 CloningBench.medium  CONSTRUCTOR_COPY_ALL_ARGS  thrpt   20   789.643 ± 14.125  ops/s
JDK.11 CloningBench.small                       CLONE  thrpt   20  1377.809 ± 16.717  ops/s
JDK.11 CloningBench.small   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   20  1298.080 ± 13.821  ops/s
JDK.14 CloningBench.large                       CLONE  thrpt   20   359.366 ±  2.735  ops/s
JDK.14 CloningBench.large   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   20   252.505 ± 21.988  ops/s
JDK.14 CloningBench.medium                      CLONE  thrpt   20   731.993 ± 12.952  ops/s
JDK.14 CloningBench.medium  CONSTRUCTOR_COPY_ALL_ARGS  thrpt   20   695.159 ±  5.835  ops/s
JDK.14 CloningBench.small                       CLONE  thrpt   20  1258.813 ± 11.360  ops/s
JDK.14 CloningBench.small   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   20  1079.876 ±  4.882  ops/s
JDK.17 CloningBench.large                       CLONE  thrpt   20   364.530 ±  9.532  ops/s
JDK.17 CloningBench.large   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   20   257.722 ±  5.301  ops/s
JDK.17 CloningBench.medium                      CLONE  thrpt   20   722.201 ± 18.847  ops/s
JDK.17 CloningBench.medium  CONSTRUCTOR_COPY_ALL_ARGS  thrpt   20   638.503 ±  8.250  ops/s
JDK.17 CloningBench.small                       CLONE  thrpt   20  1338.027 ± 18.668  ops/s
JDK.17 CloningBench.small   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   20  1223.663 ± 16.966  ops/s
JDK.8  CloningBench.large                       CLONE  thrpt   20   277.405 ±  4.448  ops/s
JDK.8  CloningBench.large   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   20   240.013 ±  6.647  ops/s
JDK.8  CloningBench.medium                      CLONE  thrpt   20   600.413 ± 15.886  ops/s
JDK.8  CloningBench.medium  CONSTRUCTOR_COPY_ALL_ARGS  thrpt   20   624.145 ± 14.419  ops/s
JDK.8  CloningBench.small                       CLONE  thrpt   20  1065.443 ± 11.767  ops/s
JDK.8  CloningBench.small   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   20  1157.121 ±  9.982  ops/s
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
JDK    Benchmark                           (strategy)   Mode  Cnt     Score    Error  Units
JDK.11 CloningBench.large       BUILDER_COPY_ALL_ARGS  thrpt   20   269.647 ±  9.805  ops/s
JDK.11 CloningBench.large        BUILDER_COPY_ONE_ARG  thrpt   20   268.664 ± 16.520  ops/s
JDK.11 CloningBench.large    CONSTRUCTOR_COPY_ONE_ARG  thrpt   20   287.342 ± 14.660  ops/s
JDK.11 CloningBench.large   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   20   285.717 ±  9.498  ops/s
JDK.11 CloningBench.medium      BUILDER_COPY_ALL_ARGS  thrpt   20   783.310 ± 12.786  ops/s
JDK.11 CloningBench.medium       BUILDER_COPY_ONE_ARG  thrpt   20   787.583 ± 10.044  ops/s
JDK.11 CloningBench.medium   CONSTRUCTOR_COPY_ONE_ARG  thrpt   20   797.726 ± 12.838  ops/s
JDK.11 CloningBench.medium  CONSTRUCTOR_COPY_ALL_ARGS  thrpt   20   789.643 ± 14.125  ops/s
JDK.11 CloningBench.small       BUILDER_COPY_ALL_ARGS  thrpt   20  1330.544 ± 16.474  ops/s
JDK.11 CloningBench.small        BUILDER_COPY_ONE_ARG  thrpt   20  1325.168 ± 15.180  ops/s
JDK.11 CloningBench.small    CONSTRUCTOR_COPY_ONE_ARG  thrpt   20  1301.190 ± 10.587  ops/s
JDK.11 CloningBench.small   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   20  1298.080 ± 13.821  ops/s
JDK.14 CloningBench.large       BUILDER_COPY_ALL_ARGS  thrpt   20   274.925 ±  2.559  ops/s
JDK.14 CloningBench.large        BUILDER_COPY_ONE_ARG  thrpt   20   268.687 ±  6.203  ops/s
JDK.14 CloningBench.large    CONSTRUCTOR_COPY_ONE_ARG  thrpt   20   244.000 ± 29.943  ops/s
JDK.14 CloningBench.large   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   20   252.505 ± 21.988  ops/s
JDK.14 CloningBench.medium      BUILDER_COPY_ALL_ARGS  thrpt   20   653.285 ±  4.128  ops/s
JDK.14 CloningBench.medium       BUILDER_COPY_ONE_ARG  thrpt   20   678.568 ± 10.389  ops/s
JDK.14 CloningBench.medium   CONSTRUCTOR_COPY_ONE_ARG  thrpt   20   697.326 ±  5.987  ops/s
JDK.14 CloningBench.medium  CONSTRUCTOR_COPY_ALL_ARGS  thrpt   20   695.159 ±  5.835  ops/s
JDK.14 CloningBench.small       BUILDER_COPY_ALL_ARGS  thrpt   20  1194.330 ± 12.763  ops/s
JDK.14 CloningBench.small        BUILDER_COPY_ONE_ARG  thrpt   20  1168.673 ± 10.183  ops/s
JDK.14 CloningBench.small    CONSTRUCTOR_COPY_ONE_ARG  thrpt   20  1082.339 ±  7.371  ops/s
JDK.14 CloningBench.small   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   20  1079.876 ±  4.882  ops/s
JDK.17 CloningBench.large       BUILDER_COPY_ALL_ARGS  thrpt   20   244.788 ±  5.984  ops/s
JDK.17 CloningBench.large        BUILDER_COPY_ONE_ARG  thrpt   20   236.096 ±  4.769  ops/s
JDK.17 CloningBench.large    CONSTRUCTOR_COPY_ONE_ARG  thrpt   20   270.285 ±  7.014  ops/s
JDK.17 CloningBench.large   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   20   257.722 ±  5.301  ops/s
JDK.17 CloningBench.medium      BUILDER_COPY_ALL_ARGS  thrpt   20   704.345 ± 10.902  ops/s
JDK.17 CloningBench.medium       BUILDER_COPY_ONE_ARG  thrpt   20   641.510 ± 13.459  ops/s
JDK.17 CloningBench.medium   CONSTRUCTOR_COPY_ONE_ARG  thrpt   20   672.056 ± 17.194  ops/s
JDK.17 CloningBench.medium  CONSTRUCTOR_COPY_ALL_ARGS  thrpt   20   638.503 ±  8.250  ops/s
JDK.17 CloningBench.small       BUILDER_COPY_ALL_ARGS  thrpt   20  1252.379 ± 23.906  ops/s
JDK.17 CloningBench.small        BUILDER_COPY_ONE_ARG  thrpt   20  1281.747 ± 12.683  ops/s
JDK.17 CloningBench.small    CONSTRUCTOR_COPY_ONE_ARG  thrpt   20  1192.604 ± 13.189  ops/s
JDK.17 CloningBench.small   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   20  1223.663 ± 16.966  ops/s
JDK.8  CloningBench.large       BUILDER_COPY_ALL_ARGS  thrpt   20   196.161 ±  3.932  ops/s
JDK.8  CloningBench.large        BUILDER_COPY_ONE_ARG  thrpt   20   194.951 ±  3.392  ops/s
JDK.8  CloningBench.large    CONSTRUCTOR_COPY_ONE_ARG  thrpt   20   226.360 ±  4.832  ops/s
JDK.8  CloningBench.large   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   20   240.013 ±  6.647  ops/s
JDK.8  CloningBench.medium      BUILDER_COPY_ALL_ARGS  thrpt   20   613.414 ± 13.066  ops/s
JDK.8  CloningBench.medium       BUILDER_COPY_ONE_ARG  thrpt   20   591.687 ± 16.665  ops/s
JDK.8  CloningBench.medium   CONSTRUCTOR_COPY_ONE_ARG  thrpt   20   622.683 ± 15.606  ops/s
JDK.8  CloningBench.medium  CONSTRUCTOR_COPY_ALL_ARGS  thrpt   20   624.145 ± 14.419  ops/s
JDK.8  CloningBench.small       BUILDER_COPY_ALL_ARGS  thrpt   20  1132.902 ± 11.839  ops/s
JDK.8  CloningBench.small        BUILDER_COPY_ONE_ARG  thrpt   20  1130.420 ± 10.404  ops/s
JDK.8  CloningBench.small    CONSTRUCTOR_COPY_ONE_ARG  thrpt   20  1152.278 ±  8.909  ops/s
JDK.8  CloningBench.small   CONSTRUCTOR_COPY_ALL_ARGS  thrpt   20  1157.121 ±  9.982  ops/s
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
