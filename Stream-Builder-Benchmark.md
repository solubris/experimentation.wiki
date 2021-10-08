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
JDK    Benchmark                                     (size)          (strategy)   Mode  Cnt   Score   Error  Units
JDK.11 StreamBuilderBench.buildTheStream            1000000  UNSIZED_ARRAY_LIST  thrpt    3  66.875 ± 2.018  ops/s
JDK.11 StreamBuilderBench.buildTheStream            1000000    SIZED_ARRAY_LIST  thrpt    3  81.073 ± 0.784  ops/s
JDK.11 StreamBuilderBench.buildTheStream            1000000      STREAM_BUILDER  thrpt    3  85.327 ± 2.189  ops/s
JDK.11 StreamBuilderBench.buildTheStreamAndCountIt  1000000  UNSIZED_ARRAY_LIST  thrpt    3  63.461 ± 4.034  ops/s
JDK.11 StreamBuilderBench.buildTheStreamAndCountIt  1000000    SIZED_ARRAY_LIST  thrpt    3  74.319 ± 3.061  ops/s
JDK.11 StreamBuilderBench.buildTheStreamAndCountIt  1000000      STREAM_BUILDER  thrpt    3  80.275 ± 4.403  ops/s
JDK.16 StreamBuilderBench.buildTheStream            1000000  UNSIZED_ARRAY_LIST  thrpt    3  31.566 ±   8.481  ops/s
JDK.16 StreamBuilderBench.buildTheStream            1000000    SIZED_ARRAY_LIST  thrpt    3  67.893 ± 158.275  ops/s
JDK.16 StreamBuilderBench.buildTheStream            1000000      STREAM_BUILDER  thrpt    3  56.348 ±   5.738  ops/s
JDK.16 StreamBuilderBench.buildTheStreamAndCountIt  1000000  UNSIZED_ARRAY_LIST  thrpt    3  29.922 ±   5.289  ops/s
JDK.16 StreamBuilderBench.buildTheStreamAndCountIt  1000000    SIZED_ARRAY_LIST  thrpt    3  67.299 ±  56.923  ops/s
JDK.16 StreamBuilderBench.buildTheStreamAndCountIt  1000000      STREAM_BUILDER  thrpt    3  53.852 ±  18.586  ops/s
JDK.17 StreamBuilderBench.buildTheStream            1000000  UNSIZED_ARRAY_LIST  thrpt    3  18.733 ±  7.261  ops/s
JDK.17 StreamBuilderBench.buildTheStream            1000000    SIZED_ARRAY_LIST  thrpt    3  78.750 ± 19.671  ops/s
JDK.17 StreamBuilderBench.buildTheStream            1000000      STREAM_BUILDER  thrpt    3  56.228 ± 60.747  ops/s
JDK.17 StreamBuilderBench.buildTheStreamAndCountIt  1000000  UNSIZED_ARRAY_LIST  thrpt    3  23.028 ± 11.782  ops/s
JDK.17 StreamBuilderBench.buildTheStreamAndCountIt  1000000    SIZED_ARRAY_LIST  thrpt    3  74.414 ± 20.104  ops/s
JDK.17 StreamBuilderBench.buildTheStreamAndCountIt  1000000      STREAM_BUILDER  thrpt    3  68.015 ± 14.644  ops/s
JDK.8  StreamBuilderBench.buildTheStream            1000000  UNSIZED_ARRAY_LIST  thrpt    3  103.296 ± 175.144  ops/s
JDK.8  StreamBuilderBench.buildTheStream            1000000    SIZED_ARRAY_LIST  thrpt    3  130.587 ±  29.857  ops/s
JDK.8  StreamBuilderBench.buildTheStream            1000000      STREAM_BUILDER  thrpt    3  151.784 ±  32.940  ops/s
JDK.8  StreamBuilderBench.buildTheStreamAndCountIt  1000000  UNSIZED_ARRAY_LIST  thrpt    3  101.401 ±  28.499  ops/s
JDK.8  StreamBuilderBench.buildTheStreamAndCountIt  1000000    SIZED_ARRAY_LIST  thrpt    3  124.858 ± 146.554  ops/s
JDK.8  StreamBuilderBench.buildTheStreamAndCountIt  1000000      STREAM_BUILDER  thrpt    3  130.162 ±  28.137  ops/s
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
