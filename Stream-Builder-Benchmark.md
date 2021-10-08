# Stream.Builder vs ArrayList.stream()

## Hypothesis

Stream.Builder is more efficient than ArrayList.stream() for larger data sets

## Rationale

Stream.Builder uses an internal data structure that doesn't require array resizing so avoids the copy of data to a new array.
The copy operation is very fast but still could affect the efficiency of larger datasets.

## Experiments

Using JMH the following experiments were devised:

### buildTheStream

Creates the stream of the given size using the given strategy.

### buildTheStreamAndCountIt

After creating the stream, it iterates the stream.  This is might show the efficiency of iteration, as the stream produced by the Stream.Builder should be less efficient.

### Strategies

- ARRAY_LIST: unsized array list
```java
   Stream<Long> arrayListStream(int size) {
        List<Long> buffer = new ArrayList<>();
        for (long i = 0; i < size; i++) {
            buffer.add(i);
        }
        return buffer.stream();
    }
```
- ARRAY_LIST_KNOWN_SIZE: presized array list
```java
    Stream<Long> arrayListStreamWithKnownSize(int size) {
        List<Long> buffer = new ArrayList<>(size);
        for (long i = 0; i < size; i++) {
            buffer.add(i);
        }
        return buffer.stream();
    }
```
- STREAM_BUILDER: Stream.Builder
```java
    static Stream<Long> streamBuilder(int size) {
        Stream.Builder<Long> buffer = Stream.builder();
        for (long i = 0; i < size; i++) {
            buffer.add(i);
        }
        return buffer.build();
    }
```

## Results

StreamBuilderBench

```bench::StreamBuilderBench
Benchmark                                    (size)             (strategy)   Mode  Cnt     Score      Error  Units
StreamBuilderBench.buildTheStream            100000             ARRAY_LIST  thrpt    3   829.130 ±  354.226  ops/s
StreamBuilderBench.buildTheStream            100000  ARRAY_LIST_KNOWN_SIZE  thrpt    3  1324.035 ± 1764.360  ops/s
StreamBuilderBench.buildTheStream            100000         STREAM_BUILDER  thrpt    3  1110.120 ±  374.040  ops/s
StreamBuilderBench.buildTheStreamAndCountIt  100000             ARRAY_LIST  thrpt    3  1000.984 ±  267.306  ops/s
StreamBuilderBench.buildTheStreamAndCountIt  100000  ARRAY_LIST_KNOWN_SIZE  thrpt    3  1158.439 ±  504.076  ops/s
StreamBuilderBench.buildTheStreamAndCountIt  100000         STREAM_BUILDER  thrpt    3   978.061 ±  249.451  ops/s
```

## Findings

### ARRAY_LIST vs STREAM_BUILDER

From size=100000 up, STREAM_BUILDER is more efficient, in some case twice as efficient

### ARRAY_LIST_KNOWN_SIZE vs STREAM_BUILDER

These have a similar performance which proves that the array resizing is a significant cause of inefficiency.

Notes:
- size=10000 is twice as efficient, perhaps there is some compiler optimisations happening for smaller sizes
- sometimes the STREAM_BUILDER is more efficient which is surprising, this requires further investigation
- ARRAY_LIST_KNOWN_SIZE can't be used where the size is unknown, like reading from an external source

### buildTheStream vs buildTheStreamAndCountIt

buildTheStreamAndCountIt shows that the efficiency of the STREAM_BUILDER is not quite as great over the ARRAY_LIST strategy.
This means there is a small overhead to the less efficient iteration in the STREAM_BUILDER.  However, this overhead doesn't seem to be enough to decide on which approach is more efficient.

## Discussion

Why is the STREAM_BUILDER more efficient than the ARRAY_LIST_KNOWN_SIZE in some cases?

The arrayList stores the data as an Object[], so each get() needs to cast the value.
Whereas Stream.Builder stores the data as an E[], so only needs to cast when creating the array.
However, this would only affect buildTheStreamAndCountIt which is not the case.


## Conclusions
