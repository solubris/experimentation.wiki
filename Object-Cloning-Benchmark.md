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
JDK.11 CloningBench.large                       CLONE  avgt   15  35.450 ± 2.446  ns/op
JDK.11 CloningBench.large       BUILDER_COPY_ALL_ARGS  avgt   15  45.064 ± 3.443  ns/op
JDK.11 CloningBench.large        BUILDER_COPY_ONE_ARG  avgt   15  45.679 ± 2.504  ns/op
JDK.11 CloningBench.large     BUILDER_COPY_WITH_REUSE  avgt   15  50.851 ± 4.810  ns/op
JDK.11 CloningBench.large    CONSTRUCTOR_COPY_ONE_ARG  avgt   15  49.565 ± 1.842  ns/op
JDK.11 CloningBench.large   CONSTRUCTOR_COPY_ALL_ARGS  avgt   15  49.729 ± 2.290  ns/op
JDK.11 CloningBench.medium                      CLONE  avgt   15  14.825 ± 0.647  ns/op
JDK.11 CloningBench.medium      BUILDER_COPY_ALL_ARGS  avgt   15  16.173 ± 0.950  ns/op
JDK.11 CloningBench.medium       BUILDER_COPY_ONE_ARG  avgt   15  15.556 ± 0.463  ns/op
JDK.11 CloningBench.medium    BUILDER_COPY_WITH_REUSE  avgt   15  16.533 ± 0.875  ns/op
JDK.11 CloningBench.medium   CONSTRUCTOR_COPY_ONE_ARG  avgt   15  15.575 ± 0.555  ns/op
JDK.11 CloningBench.medium  CONSTRUCTOR_COPY_ALL_ARGS  avgt   15  15.929 ± 0.547  ns/op
JDK.11 CloningBench.small                       CLONE  avgt   15   8.284 ± 0.281  ns/op
JDK.11 CloningBench.small       BUILDER_COPY_ALL_ARGS  avgt   15   9.334 ± 0.298  ns/op
JDK.11 CloningBench.small        BUILDER_COPY_ONE_ARG  avgt   15   8.878 ± 0.193  ns/op
JDK.11 CloningBench.small     BUILDER_COPY_WITH_REUSE  avgt   15   9.000 ± 0.426  ns/op
JDK.11 CloningBench.small    CONSTRUCTOR_COPY_ONE_ARG  avgt   15   8.766 ± 0.255  ns/op
JDK.11 CloningBench.small   CONSTRUCTOR_COPY_ALL_ARGS  avgt   15   9.051 ± 0.289  ns/op
JDK.14 CloningBench.large                       CLONE  avgt   15  36.222 ± 1.049  ns/op
JDK.14 CloningBench.large       BUILDER_COPY_ALL_ARGS  avgt   15  57.885 ± 2.020  ns/op
JDK.14 CloningBench.large        BUILDER_COPY_ONE_ARG  avgt   15  63.146 ± 0.882  ns/op
JDK.14 CloningBench.large     BUILDER_COPY_WITH_REUSE  avgt   15  55.055 ± 2.224  ns/op
JDK.14 CloningBench.large    CONSTRUCTOR_COPY_ONE_ARG  avgt   15  48.850 ± 4.398  ns/op
JDK.14 CloningBench.large   CONSTRUCTOR_COPY_ALL_ARGS  avgt   15  46.328 ± 0.960  ns/op
JDK.14 CloningBench.medium                      CLONE  avgt   15  14.261 ± 0.556  ns/op
JDK.14 CloningBench.medium      BUILDER_COPY_ALL_ARGS  avgt   15  14.822 ± 0.096  ns/op
JDK.14 CloningBench.medium       BUILDER_COPY_ONE_ARG  avgt   15  15.804 ± 0.191  ns/op
JDK.14 CloningBench.medium    BUILDER_COPY_WITH_REUSE  avgt   15  16.729 ± 1.183  ns/op
JDK.14 CloningBench.medium   CONSTRUCTOR_COPY_ONE_ARG  avgt   15  19.985 ± 0.570  ns/op
JDK.14 CloningBench.medium  CONSTRUCTOR_COPY_ALL_ARGS  avgt   15  16.959 ± 1.974  ns/op
JDK.14 CloningBench.small                       CLONE  avgt   15   9.012 ± 0.098  ns/op
JDK.14 CloningBench.small       BUILDER_COPY_ALL_ARGS  avgt   15   8.687 ± 0.077  ns/op
JDK.14 CloningBench.small        BUILDER_COPY_ONE_ARG  avgt   15   8.894 ± 0.167  ns/op
JDK.14 CloningBench.small     BUILDER_COPY_WITH_REUSE  avgt   15   9.034 ± 0.210  ns/op
JDK.14 CloningBench.small    CONSTRUCTOR_COPY_ONE_ARG  avgt   15  10.489 ± 2.295  ns/op
JDK.14 CloningBench.small   CONSTRUCTOR_COPY_ALL_ARGS  avgt   15   9.086 ± 0.179  ns/op
JDK.17 CloningBench.large                       CLONE  avgt   15  37.967 ± 0.516  ns/op
JDK.17 CloningBench.large       BUILDER_COPY_ALL_ARGS  avgt   15  52.466 ± 1.107  ns/op
JDK.17 CloningBench.large        BUILDER_COPY_ONE_ARG  avgt   15  54.409 ± 1.254  ns/op
JDK.17 CloningBench.large     BUILDER_COPY_WITH_REUSE  avgt   15  57.274 ± 1.656  ns/op
JDK.17 CloningBench.large    CONSTRUCTOR_COPY_ONE_ARG  avgt   15  45.252 ± 0.588  ns/op
JDK.17 CloningBench.large   CONSTRUCTOR_COPY_ALL_ARGS  avgt   15  48.622 ± 1.164  ns/op
JDK.17 CloningBench.medium                      CLONE  avgt   15  15.275 ± 0.537  ns/op
JDK.17 CloningBench.medium      BUILDER_COPY_ALL_ARGS  avgt   15  16.814 ± 0.489  ns/op
JDK.17 CloningBench.medium       BUILDER_COPY_ONE_ARG  avgt   15  16.130 ± 0.544  ns/op
JDK.17 CloningBench.medium    BUILDER_COPY_WITH_REUSE  avgt   15  15.247 ± 0.495  ns/op
JDK.17 CloningBench.medium   CONSTRUCTOR_COPY_ONE_ARG  avgt   15  16.414 ± 0.540  ns/op
JDK.17 CloningBench.medium  CONSTRUCTOR_COPY_ALL_ARGS  avgt   15  17.285 ± 0.539  ns/op
JDK.17 CloningBench.small                       CLONE  avgt   15   7.671 ± 0.047  ns/op
JDK.17 CloningBench.small       BUILDER_COPY_ALL_ARGS  avgt   15   8.438 ± 0.106  ns/op
JDK.17 CloningBench.small        BUILDER_COPY_ONE_ARG  avgt   15   8.481 ± 0.089  ns/op
JDK.17 CloningBench.small     BUILDER_COPY_WITH_REUSE  avgt   15   8.409 ± 0.077  ns/op
JDK.17 CloningBench.small    CONSTRUCTOR_COPY_ONE_ARG  avgt   15   8.838 ± 0.067  ns/op
JDK.17 CloningBench.small   CONSTRUCTOR_COPY_ALL_ARGS  avgt   15   8.825 ± 0.052  ns/op
JDK.8  CloningBench.large                       CLONE  avgt   15  52.754 ± 1.252  ns/op
JDK.8  CloningBench.large       BUILDER_COPY_ALL_ARGS  avgt   15  67.796 ± 2.217  ns/op
JDK.8  CloningBench.large        BUILDER_COPY_ONE_ARG  avgt   15  66.209 ± 2.722  ns/op
JDK.8  CloningBench.large     BUILDER_COPY_WITH_REUSE  avgt   15  69.861 ± 3.057  ns/op
JDK.8  CloningBench.large    CONSTRUCTOR_COPY_ONE_ARG  avgt   15  53.092 ± 1.451  ns/op
JDK.8  CloningBench.large   CONSTRUCTOR_COPY_ALL_ARGS  avgt   15  53.843 ± 1.323  ns/op
JDK.8  CloningBench.medium                      CLONE  avgt   15  18.855 ± 0.702  ns/op
JDK.8  CloningBench.medium      BUILDER_COPY_ALL_ARGS  avgt   15  19.917 ± 1.270  ns/op
JDK.8  CloningBench.medium       BUILDER_COPY_ONE_ARG  avgt   15  19.787 ± 1.060  ns/op
JDK.8  CloningBench.medium    BUILDER_COPY_WITH_REUSE  avgt   15  22.961 ± 1.294  ns/op
JDK.8  CloningBench.medium   CONSTRUCTOR_COPY_ONE_ARG  avgt   15  17.718 ± 0.546  ns/op
JDK.8  CloningBench.medium  CONSTRUCTOR_COPY_ALL_ARGS  avgt   15  18.325 ± 1.034  ns/op
JDK.8  CloningBench.small                       CLONE  avgt   15  10.695 ± 0.124  ns/op
JDK.8  CloningBench.small       BUILDER_COPY_ALL_ARGS  avgt   15  10.373 ± 0.144  ns/op
JDK.8  CloningBench.small        BUILDER_COPY_ONE_ARG  avgt   15  10.446 ± 0.175  ns/op
JDK.8  CloningBench.small     BUILDER_COPY_WITH_REUSE  avgt   15  10.288 ± 0.106  ns/op
JDK.8  CloningBench.small    CONSTRUCTOR_COPY_ONE_ARG  avgt   15  10.202 ± 0.098  ns/op
JDK.8  CloningBench.small   CONSTRUCTOR_COPY_ALL_ARGS  avgt   15  10.193 ± 0.167  ns/op
```

## Findings

### CLONE vs CONSTRUCTOR_COPY_ALL_ARGS

CONSTRUCTOR_COPY_ALL_ARGS was chosen because it was the most efficient of the other strategies.

```bench::JDK.*CloningBench.*(CLONE|CONSTRUCTOR_COPY_ALL_ARGS)
JDK    Benchmark                           (strategy)  Mode  Cnt   Score   Error  Units
JDK.11 CloningBench.large                       CLONE  avgt   15  35.450 ± 2.446  ns/op
JDK.11 CloningBench.large   CONSTRUCTOR_COPY_ALL_ARGS  avgt   15  49.729 ± 2.290  ns/op
JDK.11 CloningBench.medium                      CLONE  avgt   15  14.825 ± 0.647  ns/op
JDK.11 CloningBench.medium  CONSTRUCTOR_COPY_ALL_ARGS  avgt   15  15.929 ± 0.547  ns/op
JDK.11 CloningBench.small                       CLONE  avgt   15   8.284 ± 0.281  ns/op
JDK.11 CloningBench.small   CONSTRUCTOR_COPY_ALL_ARGS  avgt   15   9.051 ± 0.289  ns/op
JDK.14 CloningBench.large                       CLONE  avgt   15  36.222 ± 1.049  ns/op
JDK.14 CloningBench.large   CONSTRUCTOR_COPY_ALL_ARGS  avgt   15  46.328 ± 0.960  ns/op
JDK.14 CloningBench.medium                      CLONE  avgt   15  14.261 ± 0.556  ns/op
JDK.14 CloningBench.medium  CONSTRUCTOR_COPY_ALL_ARGS  avgt   15  16.959 ± 1.974  ns/op
JDK.14 CloningBench.small                       CLONE  avgt   15   9.012 ± 0.098  ns/op
JDK.14 CloningBench.small   CONSTRUCTOR_COPY_ALL_ARGS  avgt   15   9.086 ± 0.179  ns/op
JDK.17 CloningBench.large                       CLONE  avgt   15  37.967 ± 0.516  ns/op
JDK.17 CloningBench.large   CONSTRUCTOR_COPY_ALL_ARGS  avgt   15  48.622 ± 1.164  ns/op
JDK.17 CloningBench.medium                      CLONE  avgt   15  15.275 ± 0.537  ns/op
JDK.17 CloningBench.medium  CONSTRUCTOR_COPY_ALL_ARGS  avgt   15  17.285 ± 0.539  ns/op
JDK.17 CloningBench.small                       CLONE  avgt   15   7.671 ± 0.047  ns/op
JDK.17 CloningBench.small   CONSTRUCTOR_COPY_ALL_ARGS  avgt   15   8.825 ± 0.052  ns/op
JDK.8  CloningBench.large                       CLONE  avgt   15  52.754 ± 1.252  ns/op
JDK.8  CloningBench.large   CONSTRUCTOR_COPY_ALL_ARGS  avgt   15  53.843 ± 1.323  ns/op
JDK.8  CloningBench.medium                      CLONE  avgt   15  18.855 ± 0.702  ns/op
JDK.8  CloningBench.medium  CONSTRUCTOR_COPY_ALL_ARGS  avgt   15  18.325 ± 1.034  ns/op
JDK.8  CloningBench.small                       CLONE  avgt   15  10.695 ± 0.124  ns/op
JDK.8  CloningBench.small   CONSTRUCTOR_COPY_ALL_ARGS  avgt   15  10.193 ± 0.167  ns/op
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
JDK.11 CloningBench.large       BUILDER_COPY_ALL_ARGS  avgt   15  45.064 ± 3.443  ns/op
JDK.11 CloningBench.large        BUILDER_COPY_ONE_ARG  avgt   15  45.679 ± 2.504  ns/op
JDK.11 CloningBench.large    CONSTRUCTOR_COPY_ONE_ARG  avgt   15  49.565 ± 1.842  ns/op
JDK.11 CloningBench.large   CONSTRUCTOR_COPY_ALL_ARGS  avgt   15  49.729 ± 2.290  ns/op
JDK.11 CloningBench.medium      BUILDER_COPY_ALL_ARGS  avgt   15  16.173 ± 0.950  ns/op
JDK.11 CloningBench.medium       BUILDER_COPY_ONE_ARG  avgt   15  15.556 ± 0.463  ns/op
JDK.11 CloningBench.medium   CONSTRUCTOR_COPY_ONE_ARG  avgt   15  15.575 ± 0.555  ns/op
JDK.11 CloningBench.medium  CONSTRUCTOR_COPY_ALL_ARGS  avgt   15  15.929 ± 0.547  ns/op
JDK.11 CloningBench.small       BUILDER_COPY_ALL_ARGS  avgt   15   9.334 ± 0.298  ns/op
JDK.11 CloningBench.small        BUILDER_COPY_ONE_ARG  avgt   15   8.878 ± 0.193  ns/op
JDK.11 CloningBench.small    CONSTRUCTOR_COPY_ONE_ARG  avgt   15   8.766 ± 0.255  ns/op
JDK.11 CloningBench.small   CONSTRUCTOR_COPY_ALL_ARGS  avgt   15   9.051 ± 0.289  ns/op
JDK.14 CloningBench.large       BUILDER_COPY_ALL_ARGS  avgt   15  57.885 ± 2.020  ns/op
JDK.14 CloningBench.large        BUILDER_COPY_ONE_ARG  avgt   15  63.146 ± 0.882  ns/op
JDK.14 CloningBench.large    CONSTRUCTOR_COPY_ONE_ARG  avgt   15  48.850 ± 4.398  ns/op
JDK.14 CloningBench.large   CONSTRUCTOR_COPY_ALL_ARGS  avgt   15  46.328 ± 0.960  ns/op
JDK.14 CloningBench.medium      BUILDER_COPY_ALL_ARGS  avgt   15  14.822 ± 0.096  ns/op
JDK.14 CloningBench.medium       BUILDER_COPY_ONE_ARG  avgt   15  15.804 ± 0.191  ns/op
JDK.14 CloningBench.medium   CONSTRUCTOR_COPY_ONE_ARG  avgt   15  19.985 ± 0.570  ns/op
JDK.14 CloningBench.medium  CONSTRUCTOR_COPY_ALL_ARGS  avgt   15  16.959 ± 1.974  ns/op
JDK.14 CloningBench.small       BUILDER_COPY_ALL_ARGS  avgt   15   8.687 ± 0.077  ns/op
JDK.14 CloningBench.small        BUILDER_COPY_ONE_ARG  avgt   15   8.894 ± 0.167  ns/op
JDK.14 CloningBench.small    CONSTRUCTOR_COPY_ONE_ARG  avgt   15  10.489 ± 2.295  ns/op
JDK.14 CloningBench.small   CONSTRUCTOR_COPY_ALL_ARGS  avgt   15   9.086 ± 0.179  ns/op
JDK.17 CloningBench.large       BUILDER_COPY_ALL_ARGS  avgt   15  52.466 ± 1.107  ns/op
JDK.17 CloningBench.large        BUILDER_COPY_ONE_ARG  avgt   15  54.409 ± 1.254  ns/op
JDK.17 CloningBench.large    CONSTRUCTOR_COPY_ONE_ARG  avgt   15  45.252 ± 0.588  ns/op
JDK.17 CloningBench.large   CONSTRUCTOR_COPY_ALL_ARGS  avgt   15  48.622 ± 1.164  ns/op
JDK.17 CloningBench.medium      BUILDER_COPY_ALL_ARGS  avgt   15  16.814 ± 0.489  ns/op
JDK.17 CloningBench.medium       BUILDER_COPY_ONE_ARG  avgt   15  16.130 ± 0.544  ns/op
JDK.17 CloningBench.medium   CONSTRUCTOR_COPY_ONE_ARG  avgt   15  16.414 ± 0.540  ns/op
JDK.17 CloningBench.medium  CONSTRUCTOR_COPY_ALL_ARGS  avgt   15  17.285 ± 0.539  ns/op
JDK.17 CloningBench.small       BUILDER_COPY_ALL_ARGS  avgt   15   8.438 ± 0.106  ns/op
JDK.17 CloningBench.small        BUILDER_COPY_ONE_ARG  avgt   15   8.481 ± 0.089  ns/op
JDK.17 CloningBench.small    CONSTRUCTOR_COPY_ONE_ARG  avgt   15   8.838 ± 0.067  ns/op
JDK.17 CloningBench.small   CONSTRUCTOR_COPY_ALL_ARGS  avgt   15   8.825 ± 0.052  ns/op
JDK.8  CloningBench.large       BUILDER_COPY_ALL_ARGS  avgt   15  67.796 ± 2.217  ns/op
JDK.8  CloningBench.large        BUILDER_COPY_ONE_ARG  avgt   15  66.209 ± 2.722  ns/op
JDK.8  CloningBench.large    CONSTRUCTOR_COPY_ONE_ARG  avgt   15  53.092 ± 1.451  ns/op
JDK.8  CloningBench.large   CONSTRUCTOR_COPY_ALL_ARGS  avgt   15  53.843 ± 1.323  ns/op
JDK.8  CloningBench.medium      BUILDER_COPY_ALL_ARGS  avgt   15  19.917 ± 1.270  ns/op
JDK.8  CloningBench.medium       BUILDER_COPY_ONE_ARG  avgt   15  19.787 ± 1.060  ns/op
JDK.8  CloningBench.medium   CONSTRUCTOR_COPY_ONE_ARG  avgt   15  17.718 ± 0.546  ns/op
JDK.8  CloningBench.medium  CONSTRUCTOR_COPY_ALL_ARGS  avgt   15  18.325 ± 1.034  ns/op
JDK.8  CloningBench.small       BUILDER_COPY_ALL_ARGS  avgt   15  10.373 ± 0.144  ns/op
JDK.8  CloningBench.small        BUILDER_COPY_ONE_ARG  avgt   15  10.446 ± 0.175  ns/op
JDK.8  CloningBench.small    CONSTRUCTOR_COPY_ONE_ARG  avgt   15  10.202 ± 0.098  ns/op
JDK.8  CloningBench.small   CONSTRUCTOR_COPY_ALL_ARGS  avgt   15  10.193 ± 0.167  ns/op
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
