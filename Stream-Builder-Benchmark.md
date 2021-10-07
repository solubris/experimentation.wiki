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
Benchmark                                      (size)             (strategy)   Mode  Cnt      Score      Error  Units
StreamBuilderBench.buildTheStream               10000             ARRAY_LIST  thrpt    3   7533.796 ±  537.342  ops/s
StreamBuilderBench.buildTheStream               10000  ARRAY_LIST_KNOWN_SIZE  thrpt    3  16148.997 ± 1683.691  ops/s
StreamBuilderBench.buildTheStream               10000         STREAM_BUILDER  thrpt    3   8674.894 ±  635.924  ops/s
StreamBuilderBench.buildTheStream              100000             ARRAY_LIST  thrpt    3   1235.782 ±  201.829  ops/s
StreamBuilderBench.buildTheStream              100000  ARRAY_LIST_KNOWN_SIZE  thrpt    3   1535.566 ±  112.704  ops/s
StreamBuilderBench.buildTheStream              100000         STREAM_BUILDER  thrpt    3   1555.314 ±  719.981  ops/s
StreamBuilderBench.buildTheStream             1000000             ARRAY_LIST  thrpt    3     11.912 ±    1.272  ops/s
StreamBuilderBench.buildTheStream             1000000  ARRAY_LIST_KNOWN_SIZE  thrpt    3     21.466 ±    1.549  ops/s
StreamBuilderBench.buildTheStream             1000000         STREAM_BUILDER  thrpt    3     23.004 ±    1.502  ops/s
StreamBuilderBench.buildTheStream            10000000             ARRAY_LIST  thrpt    3      1.099 ±    0.449  ops/s
StreamBuilderBench.buildTheStream            10000000  ARRAY_LIST_KNOWN_SIZE  thrpt    3      1.652 ±    2.157  ops/s
StreamBuilderBench.buildTheStream            10000000         STREAM_BUILDER  thrpt    3      1.803 ±    1.306  ops/s
StreamBuilderBench.buildTheStreamAndCountIt     10000             ARRAY_LIST  thrpt    3   7250.714 ±  101.519  ops/s
StreamBuilderBench.buildTheStreamAndCountIt     10000  ARRAY_LIST_KNOWN_SIZE  thrpt    3   8842.148 ± 1486.637  ops/s
StreamBuilderBench.buildTheStreamAndCountIt     10000         STREAM_BUILDER  thrpt    3   6255.098 ±  342.758  ops/s
StreamBuilderBench.buildTheStreamAndCountIt    100000             ARRAY_LIST  thrpt    3    704.972 ±   37.416  ops/s
StreamBuilderBench.buildTheStreamAndCountIt    100000  ARRAY_LIST_KNOWN_SIZE  thrpt    3    800.948 ±   53.049  ops/s
StreamBuilderBench.buildTheStreamAndCountIt    100000         STREAM_BUILDER  thrpt    3    738.498 ±    2.891  ops/s
StreamBuilderBench.buildTheStreamAndCountIt   1000000             ARRAY_LIST  thrpt    3     10.240 ±    1.156  ops/s
StreamBuilderBench.buildTheStreamAndCountIt   1000000  ARRAY_LIST_KNOWN_SIZE  thrpt    3     17.402 ±    1.706  ops/s
StreamBuilderBench.buildTheStreamAndCountIt   1000000         STREAM_BUILDER  thrpt    3     18.276 ±    8.163  ops/s
StreamBuilderBench.buildTheStreamAndCountIt  10000000             ARRAY_LIST  thrpt    3      0.903 ±    0.788  ops/s
StreamBuilderBench.buildTheStreamAndCountIt  10000000  ARRAY_LIST_KNOWN_SIZE  thrpt    3      1.508 ±    2.166  ops/s
StreamBuilderBench.buildTheStreamAndCountIt  10000000         STREAM_BUILDER  thrpt    3      1.487 ±    0.797  ops/s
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
