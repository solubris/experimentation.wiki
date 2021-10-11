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
```

## Findings


## Discussion



## Conclusions
