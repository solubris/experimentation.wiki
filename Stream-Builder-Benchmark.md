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
StreamBuilderBench.buildTheStream                   1  UNSIZED_ARRAY_LIST  thrpt    3  13926578.842 ± 1313235.536  ops/s
StreamBuilderBench.buildTheStream                   1    SIZED_ARRAY_LIST  thrpt    3  15385134.000 ± 1348005.802  ops/s
StreamBuilderBench.buildTheStream                   1      STREAM_BUILDER  thrpt    3  22873383.567 ± 1285762.517  ops/s
StreamBuilderBench.buildTheStream                  10  UNSIZED_ARRAY_LIST  thrpt    3   7559989.699 ±  348082.128  ops/s
StreamBuilderBench.buildTheStream                  10    SIZED_ARRAY_LIST  thrpt    3   8372856.986 ±  426737.740  ops/s
StreamBuilderBench.buildTheStream                  10      STREAM_BUILDER  thrpt    3   8281871.144 ± 1761416.761  ops/s
StreamBuilderBench.buildTheStream                 100  UNSIZED_ARRAY_LIST  thrpt    3   1072839.426 ±   41430.265  ops/s
StreamBuilderBench.buildTheStream                 100    SIZED_ARRAY_LIST  thrpt    3   1565552.375 ±  228057.063  ops/s
StreamBuilderBench.buildTheStream                 100      STREAM_BUILDER  thrpt    3   1187471.889 ±  213971.505  ops/s
StreamBuilderBench.buildTheStream                1000  UNSIZED_ARRAY_LIST  thrpt    3    107172.499 ±    7070.982  ops/s
StreamBuilderBench.buildTheStream                1000    SIZED_ARRAY_LIST  thrpt    3    145597.135 ±   10101.084  ops/s
StreamBuilderBench.buildTheStream                1000      STREAM_BUILDER  thrpt    3    194927.703 ±   29248.806  ops/s
StreamBuilderBench.buildTheStream               10000  UNSIZED_ARRAY_LIST  thrpt    3     10971.995 ±    2230.221  ops/s
StreamBuilderBench.buildTheStream               10000    SIZED_ARRAY_LIST  thrpt    3     14861.467 ±    3942.109  ops/s
StreamBuilderBench.buildTheStream               10000      STREAM_BUILDER  thrpt    3     14888.458 ±    1710.828  ops/s
StreamBuilderBench.buildTheStream              100000  UNSIZED_ARRAY_LIST  thrpt    3       985.297 ±      23.425  ops/s
StreamBuilderBench.buildTheStream              100000    SIZED_ARRAY_LIST  thrpt    3      1384.209 ±    1383.206  ops/s
StreamBuilderBench.buildTheStream              100000      STREAM_BUILDER  thrpt    3      1333.620 ±     702.880  ops/s
StreamBuilderBench.buildTheStream             1000000  UNSIZED_ARRAY_LIST  thrpt    3       103.311 ±     192.809  ops/s
StreamBuilderBench.buildTheStream             1000000    SIZED_ARRAY_LIST  thrpt    3       119.893 ±      88.566  ops/s
StreamBuilderBench.buildTheStream             1000000      STREAM_BUILDER  thrpt    3       139.057 ±      19.060  ops/s
StreamBuilderBench.buildTheStream            10000000  UNSIZED_ARRAY_LIST  thrpt    3         8.587 ±       2.144  ops/s
StreamBuilderBench.buildTheStream            10000000    SIZED_ARRAY_LIST  thrpt    3        14.640 ±       3.290  ops/s
StreamBuilderBench.buildTheStream            10000000      STREAM_BUILDER  thrpt    3        18.346 ±       1.330  ops/s
StreamBuilderBench.buildTheStreamAndCountIt         1  UNSIZED_ARRAY_LIST  thrpt    3  11827307.922 ±  369665.860  ops/s
StreamBuilderBench.buildTheStreamAndCountIt         1    SIZED_ARRAY_LIST  thrpt    3  12556944.623 ±  534778.701  ops/s
StreamBuilderBench.buildTheStreamAndCountIt         1      STREAM_BUILDER  thrpt    3  20245305.622 ± 1282750.758  ops/s
StreamBuilderBench.buildTheStreamAndCountIt        10  UNSIZED_ARRAY_LIST  thrpt    3   6467873.111 ±  460896.800  ops/s
StreamBuilderBench.buildTheStreamAndCountIt        10    SIZED_ARRAY_LIST  thrpt    3   7386913.971 ±  939803.181  ops/s
StreamBuilderBench.buildTheStreamAndCountIt        10      STREAM_BUILDER  thrpt    3   7486909.384 ± 1522269.752  ops/s
StreamBuilderBench.buildTheStreamAndCountIt       100  UNSIZED_ARRAY_LIST  thrpt    3    901378.383 ±  219491.430  ops/s
StreamBuilderBench.buildTheStreamAndCountIt       100    SIZED_ARRAY_LIST  thrpt    3   1387049.920 ±  235151.385  ops/s
StreamBuilderBench.buildTheStreamAndCountIt       100      STREAM_BUILDER  thrpt    3    934910.999 ±  102390.961  ops/s
StreamBuilderBench.buildTheStreamAndCountIt      1000  UNSIZED_ARRAY_LIST  thrpt    3    116563.620 ±   22840.408  ops/s
StreamBuilderBench.buildTheStreamAndCountIt      1000    SIZED_ARRAY_LIST  thrpt    3    125697.998 ±   25612.961  ops/s
StreamBuilderBench.buildTheStreamAndCountIt      1000      STREAM_BUILDER  thrpt    3    137386.012 ±   10421.842  ops/s
StreamBuilderBench.buildTheStreamAndCountIt     10000  UNSIZED_ARRAY_LIST  thrpt    3      9281.197 ±    1203.388  ops/s
StreamBuilderBench.buildTheStreamAndCountIt     10000    SIZED_ARRAY_LIST  thrpt    3     12927.925 ±     679.288  ops/s
StreamBuilderBench.buildTheStreamAndCountIt     10000      STREAM_BUILDER  thrpt    3     14622.745 ±    1340.464  ops/s
StreamBuilderBench.buildTheStreamAndCountIt    100000  UNSIZED_ARRAY_LIST  thrpt    3      1088.014 ±     358.700  ops/s
StreamBuilderBench.buildTheStreamAndCountIt    100000    SIZED_ARRAY_LIST  thrpt    3      1186.774 ±    1147.775  ops/s
StreamBuilderBench.buildTheStreamAndCountIt    100000      STREAM_BUILDER  thrpt    3      1153.696 ±     243.389  ops/s
StreamBuilderBench.buildTheStreamAndCountIt   1000000  UNSIZED_ARRAY_LIST  thrpt    3        91.975 ±      20.941  ops/s
StreamBuilderBench.buildTheStreamAndCountIt   1000000    SIZED_ARRAY_LIST  thrpt    3       115.196 ±     272.651  ops/s
StreamBuilderBench.buildTheStreamAndCountIt   1000000      STREAM_BUILDER  thrpt    3       124.254 ±     143.125  ops/s
StreamBuilderBench.buildTheStreamAndCountIt  10000000  UNSIZED_ARRAY_LIST  thrpt    3         7.681 ±       1.278  ops/s
StreamBuilderBench.buildTheStreamAndCountIt  10000000    SIZED_ARRAY_LIST  thrpt    3        12.470 ±       1.508  ops/s
StreamBuilderBench.buildTheStreamAndCountIt  10000000      STREAM_BUILDER  thrpt    3        14.307 ±       4.663  ops/s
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
