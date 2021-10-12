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
JDK.11 CloningBench.large                           CLONE  thrpt   15  3231.874 ± 162.128  ops/s
JDK.11 CloningBench.large      COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  2514.526 ± 121.963  ops/s
JDK.11 CloningBench.large   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  2515.028 ±  46.914  ops/s
JDK.11 CloningBench.large      COPY_WITH_REUSABLE_BUILDER  thrpt   15  2491.587 ±  59.827  ops/s
JDK.11 CloningBench.large      COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  2880.036 ±  34.803  ops/s
JDK.11 CloningBench.large   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  2891.061 ±  46.607  ops/s
JDK.11 CloningBench.medium                          CLONE  thrpt   15  5355.911 ±  54.863  ops/s
JDK.11 CloningBench.medium     COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  4579.418 ±  70.542  ops/s
JDK.11 CloningBench.medium  COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  4610.664 ±  60.237  ops/s
JDK.11 CloningBench.medium     COPY_WITH_REUSABLE_BUILDER  thrpt   15  4327.440 ± 252.299  ops/s
JDK.11 CloningBench.medium     COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  5408.281 ±  76.938  ops/s
JDK.11 CloningBench.medium  COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  5381.009 ± 106.542  ops/s
JDK.11 CloningBench.small                           CLONE  thrpt   15  7155.875 ± 118.863  ops/s
JDK.11 CloningBench.small      COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  6157.677 ± 136.330  ops/s
JDK.11 CloningBench.small   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  6204.147 ± 124.857  ops/s
JDK.11 CloningBench.small      COPY_WITH_REUSABLE_BUILDER  thrpt   15  6074.108 ± 117.380  ops/s
JDK.11 CloningBench.small      COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  7547.363 ± 158.306  ops/s
JDK.11 CloningBench.small   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  7674.062 ± 108.117  ops/s
JDK.14 CloningBench.large                           CLONE  thrpt   15  3254.805 ±  84.209  ops/s
JDK.14 CloningBench.large      COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  2433.673 ±  67.993  ops/s
JDK.14 CloningBench.large   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  2438.914 ±  82.931  ops/s
JDK.14 CloningBench.large      COPY_WITH_REUSABLE_BUILDER  thrpt   15  2409.427 ±  46.674  ops/s
JDK.14 CloningBench.large      COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  2777.856 ±  93.744  ops/s
JDK.14 CloningBench.large   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  2696.230 ± 131.602  ops/s
JDK.14 CloningBench.medium                          CLONE  thrpt   15  5251.232 ± 131.276  ops/s
JDK.14 CloningBench.medium     COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  4407.084 ± 223.742  ops/s
JDK.14 CloningBench.medium  COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  4367.002 ± 151.819  ops/s
JDK.14 CloningBench.medium     COPY_WITH_REUSABLE_BUILDER  thrpt   15  4121.544 ± 210.949  ops/s
JDK.14 CloningBench.medium     COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  5289.110 ± 170.099  ops/s
JDK.14 CloningBench.medium  COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  5351.389 ± 140.766  ops/s
JDK.14 CloningBench.small                           CLONE  thrpt   15  7203.415 ± 156.841  ops/s
JDK.14 CloningBench.small      COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  6322.470 ± 194.727  ops/s
JDK.14 CloningBench.small   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  6589.391 ± 160.944  ops/s
JDK.14 CloningBench.small      COPY_WITH_REUSABLE_BUILDER  thrpt   15  5863.322 ± 301.064  ops/s
JDK.14 CloningBench.small      COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  6737.122 ± 175.101  ops/s
JDK.14 CloningBench.small   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  6711.479 ± 150.188  ops/s
JDK.17 CloningBench.large                           CLONE  thrpt   15  3726.598 ± 28.777  ops/s
JDK.17 CloningBench.large      COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  3017.550 ± 28.927  ops/s
JDK.17 CloningBench.large   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  3126.239 ± 37.999  ops/s
JDK.17 CloningBench.large      COPY_WITH_REUSABLE_BUILDER  thrpt   15  3102.477 ± 34.687  ops/s
JDK.17 CloningBench.large      COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  3543.711 ± 85.470  ops/s
JDK.17 CloningBench.large   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  3367.881 ± 39.084  ops/s
JDK.17 CloningBench.medium                          CLONE  thrpt   15  6013.930 ± 14.940  ops/s
JDK.17 CloningBench.medium     COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  5518.452 ± 30.990  ops/s
JDK.17 CloningBench.medium  COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  5496.958 ± 26.125  ops/s
JDK.17 CloningBench.medium     COPY_WITH_REUSABLE_BUILDER  thrpt   15  5315.043 ± 33.335  ops/s
JDK.17 CloningBench.medium     COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  6333.439 ± 23.712  ops/s
JDK.17 CloningBench.medium  COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  6150.873 ± 34.535  ops/s
JDK.17 CloningBench.small                           CLONE  thrpt   15  8616.905 ± 45.824  ops/s
JDK.17 CloningBench.small      COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  7321.248 ± 69.313  ops/s
JDK.17 CloningBench.small   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  7380.923 ± 54.442  ops/s
JDK.17 CloningBench.small      COPY_WITH_REUSABLE_BUILDER  thrpt   15  7543.405 ± 52.974  ops/s
JDK.17 CloningBench.small      COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  9448.717 ± 58.786  ops/s
JDK.17 CloningBench.small   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  9221.465 ± 62.081  ops/s
JDK.8  CloningBench.large                           CLONE  thrpt   15  3182.330 ±  69.652  ops/s
JDK.8  CloningBench.large      COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  2497.875 ±  39.890  ops/s
JDK.8  CloningBench.large   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  2501.105 ±  73.932  ops/s
JDK.8  CloningBench.large      COPY_WITH_REUSABLE_BUILDER  thrpt   15  2475.854 ±  40.824  ops/s
JDK.8  CloningBench.large      COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  2992.526 ±  84.847  ops/s
JDK.8  CloningBench.large   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  3006.285 ±  35.777  ops/s
JDK.8  CloningBench.medium                          CLONE  thrpt   15  5106.832 ±  81.856  ops/s
JDK.8  CloningBench.medium     COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  4416.655 ± 106.650  ops/s
JDK.8  CloningBench.medium  COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  4361.298 ±  74.231  ops/s
JDK.8  CloningBench.medium     COPY_WITH_REUSABLE_BUILDER  thrpt   15  4331.403 ± 104.663  ops/s
JDK.8  CloningBench.medium     COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  5018.117 ±  76.830  ops/s
JDK.8  CloningBench.medium  COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  4971.767 ±  60.379  ops/s
JDK.8  CloningBench.small                           CLONE  thrpt   15  6853.971 ± 283.846  ops/s
JDK.8  CloningBench.small      COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  6184.921 ± 245.393  ops/s
JDK.8  CloningBench.small   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  6221.296 ± 306.425  ops/s
JDK.8  CloningBench.small      COPY_WITH_REUSABLE_BUILDER  thrpt   15  5855.054 ± 208.705  ops/s
JDK.8  CloningBench.small      COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  7038.360 ± 117.466  ops/s
JDK.8  CloningBench.small   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  6772.435 ± 236.156  ops/s
```

## Findings

- CLONE vs COPY_WITH_ALL_ARG_CONSTRUCTOR

```bench::JDK.8.*CloningBench.*(CLONE|COPY_WITH_ALL_ARG_CONSTRUCTOR)
JDK    Benchmark                               (strategy)   Mode  Cnt     Score     Error  Units
JDK.11 CloningBench.large                           CLONE  thrpt   15  3435.848 ±  75.595  ops/s
JDK.11 CloningBench.large      COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  2637.526 ±  83.007  ops/s
JDK.11 CloningBench.large   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  2595.862 ±  31.369  ops/s
JDK.11 CloningBench.large      COPY_WITH_REUSABLE_BUILDER  thrpt   15  2596.618 ±  23.313  ops/s
JDK.11 CloningBench.large      COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  2853.704 ±  53.091  ops/s
JDK.11 CloningBench.large   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  2817.670 ±  67.001  ops/s
JDK.11 CloningBench.medium                          CLONE  thrpt   15  5564.588 ±  87.882  ops/s
JDK.11 CloningBench.medium     COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  4571.120 ±  64.990  ops/s
JDK.11 CloningBench.medium  COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  4583.403 ± 110.460  ops/s
JDK.11 CloningBench.medium     COPY_WITH_REUSABLE_BUILDER  thrpt   15  4048.628 ±  49.844  ops/s
JDK.11 CloningBench.medium     COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  5606.128 ± 104.217  ops/s
JDK.11 CloningBench.medium  COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  5691.469 ±  74.897  ops/s
JDK.11 CloningBench.small                           CLONE  thrpt   15  7370.420 ± 234.756  ops/s
JDK.11 CloningBench.small      COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  6113.475 ± 110.607  ops/s
JDK.11 CloningBench.small   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  6113.395 ±  90.405  ops/s
JDK.11 CloningBench.small      COPY_WITH_REUSABLE_BUILDER  thrpt   15  5865.418 ±  83.200  ops/s
JDK.11 CloningBench.small      COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  7922.529 ± 119.347  ops/s
JDK.11 CloningBench.small   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  7952.625 ± 142.851  ops/s
JDK.14 CloningBench.large                           CLONE  thrpt   15  3908.768 ±   63.495  ops/s
JDK.14 CloningBench.large      COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  2738.719 ±   87.421  ops/s
JDK.14 CloningBench.large   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  2762.960 ±   84.569  ops/s
JDK.14 CloningBench.large      COPY_WITH_REUSABLE_BUILDER  thrpt   15  2715.759 ±   34.023  ops/s
JDK.14 CloningBench.large      COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  3091.033 ±   46.845  ops/s
JDK.14 CloningBench.large   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  2873.461 ±  102.292  ops/s
JDK.14 CloningBench.medium                          CLONE  thrpt   15  5903.990 ±   86.068  ops/s
JDK.14 CloningBench.medium     COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  3470.952 ±   81.173  ops/s
JDK.14 CloningBench.medium  COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  4862.451 ±   74.655  ops/s
JDK.14 CloningBench.medium     COPY_WITH_REUSABLE_BUILDER  thrpt   15  4587.033 ±  118.217  ops/s
JDK.14 CloningBench.medium     COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  5896.377 ±   74.696  ops/s
JDK.14 CloningBench.medium  COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  6029.338 ±  121.795  ops/s
JDK.14 CloningBench.small                           CLONE  thrpt   15  7861.792 ±  123.984  ops/s
JDK.14 CloningBench.small      COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  6609.438 ±  110.895  ops/s
JDK.14 CloningBench.small   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  6618.731 ±  110.006  ops/s
JDK.14 CloningBench.small      COPY_WITH_REUSABLE_BUILDER  thrpt   15  5904.892 ±  644.637  ops/s
JDK.14 CloningBench.small      COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  8578.498 ±  164.297  ops/s
JDK.14 CloningBench.small   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  7417.869 ± 1161.304  ops/s
JDK.17 CloningBench.large                           CLONE  thrpt   15  3951.386 ±  69.048  ops/s
JDK.17 CloningBench.large      COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  2847.772 ±  71.723  ops/s
JDK.17 CloningBench.large   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  2824.611 ±  64.217  ops/s
JDK.17 CloningBench.large      COPY_WITH_REUSABLE_BUILDER  thrpt   15  2754.065 ±  30.522  ops/s
JDK.17 CloningBench.large      COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  3481.185 ±  44.122  ops/s
JDK.17 CloningBench.large   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  3262.878 ±  44.614  ops/s
JDK.17 CloningBench.medium                          CLONE  thrpt   15  5841.774 ±  70.079  ops/s
JDK.17 CloningBench.medium     COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  4673.786 ±  51.014  ops/s
JDK.17 CloningBench.medium  COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  4641.089 ±  52.688  ops/s
JDK.17 CloningBench.medium     COPY_WITH_REUSABLE_BUILDER  thrpt   15  4468.001 ±  72.380  ops/s
JDK.17 CloningBench.medium     COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  5929.955 ±  46.655  ops/s
JDK.17 CloningBench.medium  COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  5602.456 ±  43.313  ops/s
JDK.17 CloningBench.small                           CLONE  thrpt   15  8796.201 ± 103.632  ops/s
JDK.17 CloningBench.small      COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  6359.415 ±  74.325  ops/s
JDK.17 CloningBench.small   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  6435.518 ±  74.528  ops/s
JDK.17 CloningBench.small      COPY_WITH_REUSABLE_BUILDER  thrpt   15  6093.412 ± 107.484  ops/s
JDK.17 CloningBench.small      COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  8776.017 ± 103.399  ops/s
JDK.17 CloningBench.small   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  8878.773 ± 124.761  ops/s
JDK.8  CloningBench.large                           CLONE  thrpt   15  3236.948 ± 117.879  ops/s
JDK.8  CloningBench.large      COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  2512.719 ±  65.450  ops/s
JDK.8  CloningBench.large   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  2509.975 ±  45.540  ops/s
JDK.8  CloningBench.large      COPY_WITH_REUSABLE_BUILDER  thrpt   15  2496.066 ±  46.552  ops/s
JDK.8  CloningBench.large      COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  3063.010 ±  69.222  ops/s
JDK.8  CloningBench.large   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  3080.486 ±  70.134  ops/s
JDK.8  CloningBench.medium                          CLONE  thrpt   15  5252.684 ±  88.684  ops/s
JDK.8  CloningBench.medium     COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  4467.442 ± 105.532  ops/s
JDK.8  CloningBench.medium  COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  4436.426 ± 128.865  ops/s
JDK.8  CloningBench.medium     COPY_WITH_REUSABLE_BUILDER  thrpt   15  4511.128 ±  92.603  ops/s
JDK.8  CloningBench.medium     COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  4997.207 ±  84.668  ops/s
JDK.8  CloningBench.medium  COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  5082.712 ±  67.912  ops/s
JDK.8  CloningBench.small                           CLONE  thrpt   15  6972.438 ± 151.004  ops/s
JDK.8  CloningBench.small      COPY_WITH_BUILDER_ALL_ARGS  thrpt   15  6407.419 ± 182.588  ops/s
JDK.8  CloningBench.small   COPY_WITH_BUILDER_CONSTRUCTOR  thrpt   15  5808.261 ± 585.803  ops/s
JDK.8  CloningBench.small      COPY_WITH_REUSABLE_BUILDER  thrpt   15  6245.070 ± 245.375  ops/s
JDK.8  CloningBench.small      COPY_WITH_COPY_CONSTRUCTOR  thrpt   15  7037.651 ± 150.911  ops/s
JDK.8  CloningBench.small   COPY_WITH_ALL_ARG_CONSTRUCTOR
JDK    Benchmark                               (strategy)   Mode  Cnt     Score     Error  Units
JDK.8  CloningBench.large                           CLONE  thrpt   15  3182.330 ±  69.652  ops/s
JDK.8  CloningBench.large   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  3006.285 ±  35.777  ops/s
JDK.8  CloningBench.medium                          CLONE  thrpt   15  5106.832 ±  81.856  ops/s
JDK.8  CloningBench.medium  COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  4971.767 ±  60.379  ops/s
JDK.8  CloningBench.small                           CLONE  thrpt   15  6853.971 ± 283.846  ops/s
JDK.8  CloningBench.small   COPY_WITH_ALL_ARG_CONSTRUCTOR  thrpt   15  6772.435 ± 236.156  ops/s
```

## Discussion



## Conclusions

- Clone is only worth considering for medium to large objects (objects with 8+ fields)
- Using an all arg constructor over single arg has little impact
- Using a builder does have an impact especially for smaller objects
