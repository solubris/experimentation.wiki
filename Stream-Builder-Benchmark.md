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
Benchmark                                      (size)          (strategy)   Mode  Cnt         Score         Error  Units
StreamBuilderBench.buildTheStream                   1  UNSIZED_ARRAY_LIST  thrpt    3  16114525.237 ± 1205865.447  ops/s
StreamBuilderBench.buildTheStream                   1    SIZED_ARRAY_LIST  thrpt    3  16780679.816 ± 3451578.828  ops/s
StreamBuilderBench.buildTheStream                   1      STREAM_BUILDER  thrpt    3  26732799.698 ±  451751.577  ops/s
StreamBuilderBench.buildTheStream                  10  UNSIZED_ARRAY_LIST  thrpt    3   9208549.636 ± 1359510.460  ops/s
StreamBuilderBench.buildTheStream                  10    SIZED_ARRAY_LIST  thrpt    3   9704509.809 ±  883748.596  ops/s
StreamBuilderBench.buildTheStream                  10      STREAM_BUILDER  thrpt    3  10123294.064 ± 2061481.578  ops/s
StreamBuilderBench.buildTheStream                 100  UNSIZED_ARRAY_LIST  thrpt    3   1270177.580 ±  103204.454  ops/s
StreamBuilderBench.buildTheStream                 100    SIZED_ARRAY_LIST  thrpt    3   1792934.804 ±   48086.136  ops/s
StreamBuilderBench.buildTheStream                 100      STREAM_BUILDER  thrpt    3   1245096.186 ±  231720.998  ops/s
StreamBuilderBench.buildTheStream                1000  UNSIZED_ARRAY_LIST  thrpt    3    119437.658 ±   13020.029  ops/s
StreamBuilderBench.buildTheStream                1000    SIZED_ARRAY_LIST  thrpt    3    191517.404 ±   42592.087  ops/s
StreamBuilderBench.buildTheStream                1000      STREAM_BUILDER  thrpt    3    240613.069 ±   60950.323  ops/s
StreamBuilderBench.buildTheStream               10000  UNSIZED_ARRAY_LIST  thrpt    3     12142.740 ±    2018.819  ops/s
StreamBuilderBench.buildTheStream               10000    SIZED_ARRAY_LIST  thrpt    3     19147.385 ±    1424.693  ops/s
StreamBuilderBench.buildTheStream               10000      STREAM_BUILDER  thrpt    3     18095.476 ±    1999.273  ops/s
StreamBuilderBench.buildTheStream              100000  UNSIZED_ARRAY_LIST  thrpt    3      1013.127 ±     139.777  ops/s
StreamBuilderBench.buildTheStream              100000    SIZED_ARRAY_LIST  thrpt    3      1646.587 ±     464.675  ops/s
StreamBuilderBench.buildTheStream              100000      STREAM_BUILDER  thrpt    3      1373.386 ±     374.347  ops/s
StreamBuilderBench.buildTheStream             1000000  UNSIZED_ARRAY_LIST  thrpt    3       106.504 ±     253.032  ops/s
StreamBuilderBench.buildTheStream             1000000    SIZED_ARRAY_LIST  thrpt    3       130.317 ±      29.494  ops/s
StreamBuilderBench.buildTheStream             1000000      STREAM_BUILDER  thrpt    3       149.815 ±       8.671  ops/s
StreamBuilderBench.buildTheStream            10000000  UNSIZED_ARRAY_LIST  thrpt    3         9.226 ±       1.396  ops/s
StreamBuilderBench.buildTheStream            10000000    SIZED_ARRAY_LIST  thrpt    3        19.705 ±       3.466  ops/s
StreamBuilderBench.buildTheStream            10000000      STREAM_BUILDER  thrpt    3        22.343 ±       6.338  ops/s
StreamBuilderBench.buildTheStreamAndCountIt         1  UNSIZED_ARRAY_LIST  thrpt    3  13421886.250 ± 5943936.462  ops/s
StreamBuilderBench.buildTheStreamAndCountIt         1    SIZED_ARRAY_LIST  thrpt    3  14602884.551 ± 2401409.466  ops/s
StreamBuilderBench.buildTheStreamAndCountIt         1      STREAM_BUILDER  thrpt    3  23582357.694 ± 8008160.215  ops/s
StreamBuilderBench.buildTheStreamAndCountIt        10  UNSIZED_ARRAY_LIST  thrpt    3   7526577.124 ± 1983996.160  ops/s
StreamBuilderBench.buildTheStreamAndCountIt        10    SIZED_ARRAY_LIST  thrpt    3   8036050.193 ± 1851537.681  ops/s
StreamBuilderBench.buildTheStreamAndCountIt        10      STREAM_BUILDER  thrpt    3   8879928.497 ±  816256.596  ops/s
StreamBuilderBench.buildTheStreamAndCountIt       100  UNSIZED_ARRAY_LIST  thrpt    3   1034545.236 ±  360842.200  ops/s
StreamBuilderBench.buildTheStreamAndCountIt       100    SIZED_ARRAY_LIST  thrpt    3   1561882.121 ±   92618.224  ops/s
StreamBuilderBench.buildTheStreamAndCountIt       100      STREAM_BUILDER  thrpt    3   1468095.269 ±  181116.739  ops/s
StreamBuilderBench.buildTheStreamAndCountIt      1000  UNSIZED_ARRAY_LIST  thrpt    3    102112.390 ±   30119.620  ops/s
StreamBuilderBench.buildTheStreamAndCountIt      1000    SIZED_ARRAY_LIST  thrpt    3    171305.254 ±   24305.941  ops/s
StreamBuilderBench.buildTheStreamAndCountIt      1000      STREAM_BUILDER  thrpt    3    196601.289 ±   17283.492  ops/s
StreamBuilderBench.buildTheStreamAndCountIt     10000  UNSIZED_ARRAY_LIST  thrpt    3     10127.941 ±    2320.801  ops/s
StreamBuilderBench.buildTheStreamAndCountIt     10000    SIZED_ARRAY_LIST  thrpt    3     17329.186 ±    2521.701  ops/s
StreamBuilderBench.buildTheStreamAndCountIt     10000      STREAM_BUILDER  thrpt    3     15744.566 ±     764.597  ops/s
StreamBuilderBench.buildTheStreamAndCountIt    100000  UNSIZED_ARRAY_LIST  thrpt    3      1336.654 ±     252.346  ops/s
StreamBuilderBench.buildTheStreamAndCountIt    100000    SIZED_ARRAY_LIST  thrpt    3      1482.607 ±     132.699  ops/s
StreamBuilderBench.buildTheStreamAndCountIt    100000      STREAM_BUILDER  thrpt    3      1179.710 ±     784.615  ops/s
StreamBuilderBench.buildTheStreamAndCountIt   1000000  UNSIZED_ARRAY_LIST  thrpt    3       109.339 ±     109.634  ops/s
StreamBuilderBench.buildTheStreamAndCountIt   1000000    SIZED_ARRAY_LIST  thrpt    3       131.265 ±      20.387  ops/s
StreamBuilderBench.buildTheStreamAndCountIt   1000000      STREAM_BUILDER  thrpt    3       130.768 ±       4.734  ops/s
StreamBuilderBench.buildTheStreamAndCountIt  10000000  UNSIZED_ARRAY_LIST  thrpt    3         8.353 ±       0.616  ops/s
StreamBuilderBench.buildTheStreamAndCountIt  10000000    SIZED_ARRAY_LIST  thrpt    3        16.093 ±       3.154  ops/s
StreamBuilderBench.buildTheStreamAndCountIt  10000000      STREAM_BUILDER  thrpt    3        16.540 ±       3.341  ops/s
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
