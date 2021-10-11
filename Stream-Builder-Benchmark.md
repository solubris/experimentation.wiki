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

- UNSIZED_ARRAY_LIST: unsized array list
```java
    Stream<Long> arrayListStream(int size, Long[] longs) {
        List<Long> buffer = new ArrayList<>();
        for (int i = 0; i < size; i++) {
            buffer.add(longs[i & (longs.length-1)]);
        }
        return buffer.stream();
    }
```
- SIZED_ARRAY_LIST: presized array list
```java
    Stream<Long> arrayListStreamWithKnownSize(int size, Long[] longs) {
        List<Long> buffer = new ArrayList<>(size);
        for (int i = 0; i < size; i++) {
            buffer.add(longs[i & (longs.length-1)]);
        }
        return buffer.stream();
    }
```
- STREAM_BUILDER: Stream.Builder
```java
    Stream<Long> streamBuilder(int size, Long[] longs) {
        Stream.Builder<Long> buffer = Stream.builder();
        for (int i = 0; i < size; i++) {
            buffer.add(longs[i & (longs.length-1)]);
        }
        return buffer.build();
    }
```

## Results

StreamBuilderBench

```bench::StreamBuilderBench
JDK    Benchmark                                    (size)          (strategy)   Mode  Cnt     Score     Error  Units
JDK.11 StreamBuilderBench.buildTheStream            100000  UNSIZED_ARRAY_LIST  thrpt   15  1678.934 ±  83.740  ops/s
JDK.11 StreamBuilderBench.buildTheStream            100000    SIZED_ARRAY_LIST  thrpt   15  2291.494 ± 336.508  ops/s
JDK.11 StreamBuilderBench.buildTheStream            100000      STREAM_BUILDER  thrpt   15  2161.944 ±   4.570  ops/s
JDK.11 StreamBuilderBench.buildTheStreamAndCountIt  100000  UNSIZED_ARRAY_LIST  thrpt   15  1517.335 ±  26.406  ops/s
JDK.11 StreamBuilderBench.buildTheStreamAndCountIt  100000    SIZED_ARRAY_LIST  thrpt   15  2067.140 ±  31.064  ops/s
JDK.11 StreamBuilderBench.buildTheStreamAndCountIt  100000      STREAM_BUILDER  thrpt   15  1929.650 ±  27.192  ops/s
JDK.14 StreamBuilderBench.buildTheStream            100000  UNSIZED_ARRAY_LIST  thrpt   15  1678.827 ± 44.828  ops/s
JDK.14 StreamBuilderBench.buildTheStream            100000    SIZED_ARRAY_LIST  thrpt   15  2083.778 ± 70.558  ops/s
JDK.14 StreamBuilderBench.buildTheStream            100000      STREAM_BUILDER  thrpt   15  1444.162 ± 80.473  ops/s
JDK.14 StreamBuilderBench.buildTheStreamAndCountIt  100000  UNSIZED_ARRAY_LIST  thrpt   15  1347.136 ± 37.826  ops/s
JDK.14 StreamBuilderBench.buildTheStreamAndCountIt  100000    SIZED_ARRAY_LIST  thrpt   15  1846.468 ± 32.158  ops/s
JDK.14 StreamBuilderBench.buildTheStreamAndCountIt  100000      STREAM_BUILDER  thrpt   15  1266.915 ± 23.864  ops/s
JDK.17 StreamBuilderBench.buildTheStream            100000  UNSIZED_ARRAY_LIST  thrpt   15  1407.247 ± 44.975  ops/s
JDK.17 StreamBuilderBench.buildTheStream            100000    SIZED_ARRAY_LIST  thrpt   15  1876.621 ± 61.560  ops/s
JDK.17 StreamBuilderBench.buildTheStream            100000      STREAM_BUILDER  thrpt   15  1171.431 ± 14.004  ops/s
JDK.17 StreamBuilderBench.buildTheStreamAndCountIt  100000  UNSIZED_ARRAY_LIST  thrpt   15  1285.786 ± 21.993  ops/s
JDK.17 StreamBuilderBench.buildTheStreamAndCountIt  100000    SIZED_ARRAY_LIST  thrpt   15  1758.692 ± 93.664  ops/s
JDK.17 StreamBuilderBench.buildTheStreamAndCountIt  100000      STREAM_BUILDER  thrpt   15  1694.343 ± 28.562  ops/s
JDK.8  StreamBuilderBench.buildTheStream            100000  UNSIZED_ARRAY_LIST  thrpt   15  1041.077 ±  28.555  ops/s
JDK.8  StreamBuilderBench.buildTheStream            100000    SIZED_ARRAY_LIST  thrpt   15  1549.924 ± 274.682  ops/s
JDK.8  StreamBuilderBench.buildTheStream            100000      STREAM_BUILDER  thrpt   15  1681.833 ±  77.584  ops/s
JDK.8  StreamBuilderBench.buildTheStreamAndCountIt  100000  UNSIZED_ARRAY_LIST  thrpt   15  1513.843 ±  40.605  ops/s
JDK.8  StreamBuilderBench.buildTheStreamAndCountIt  100000    SIZED_ARRAY_LIST  thrpt   15  1539.917 ±  84.378  ops/s
JDK.8  StreamBuilderBench.buildTheStreamAndCountIt  100000      STREAM_BUILDER  thrpt   15  1366.040 ±  61.609  ops/s
```

## Findings

### UNSIZED_ARRAY_LIST vs STREAM_BUILDER

From size=100000 up, STREAM_BUILDER is more efficient, in some case twice as efficient

### SIZED_ARRAY_LIST vs STREAM_BUILDER

These have a similar performance which proves that the array resizing is a significant cause of inefficiency.

Notes:
- size=10000 is twice as efficient, perhaps there is some compiler optimisations happening for smaller sizes
- sometimes the STREAM_BUILDER is more efficient which is surprising, this requires further investigation
- SIZED_ARRAY_LIST can't be used where the size is unknown, like reading from an external source

### buildTheStream vs buildTheStreamAndCountIt

buildTheStreamAndCountIt shows that the efficiency of the STREAM_BUILDER is not quite as great over the UNSIZED_ARRAY_LIST strategy.
This means there is a small overhead to the less efficient iteration in the STREAM_BUILDER.  However, this overhead doesn't seem to be enough to decide on which approach is more efficient.

## Discussion

Why is the STREAM_BUILDER more efficient than the SIZED_ARRAY_LIST in some cases?

The arrayList stores the data as an Object[], so each get() needs to cast the value.
Whereas Stream.Builder stores the data as an E[], so only needs to cast when creating the array.
However, this would only affect buildTheStreamAndCountIt which is not the case.


## Conclusions
