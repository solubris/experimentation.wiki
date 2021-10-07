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
Benchmark                                      (size)             (strategy)   Mode  Cnt         Score         Error  Units
StreamBuilderBench.buildTheStream                   1             ARRAY_LIST  thrpt    3  16587443.325 ± 1997872.093  ops/s
StreamBuilderBench.buildTheStream                   1  ARRAY_LIST_KNOWN_SIZE  thrpt    3  19043803.137 ± 1425481.103  ops/s
StreamBuilderBench.buildTheStream                   1         STREAM_BUILDER  thrpt    3  23216328.210 ± 2281627.625  ops/s
StreamBuilderBench.buildTheStream                  10             ARRAY_LIST  thrpt    3   8761377.446 ± 1057418.158  ops/s
StreamBuilderBench.buildTheStream                  10  ARRAY_LIST_KNOWN_SIZE  thrpt    3   8938693.456 ±  764546.644  ops/s
StreamBuilderBench.buildTheStream                  10         STREAM_BUILDER  thrpt    3   8663212.037 ±  948759.954  ops/s
StreamBuilderBench.buildTheStream                 100             ARRAY_LIST  thrpt    3   1140565.522 ±  125087.261  ops/s
StreamBuilderBench.buildTheStream                 100  ARRAY_LIST_KNOWN_SIZE  thrpt    3   1474042.836 ±  157398.659  ops/s
StreamBuilderBench.buildTheStream                 100         STREAM_BUILDER  thrpt    3    932174.521 ±   26070.196  ops/s
StreamBuilderBench.buildTheStream                1000             ARRAY_LIST  thrpt    3    119491.474 ±    5266.896  ops/s
StreamBuilderBench.buildTheStream                1000  ARRAY_LIST_KNOWN_SIZE  thrpt    3    134650.471 ±   19204.518  ops/s
StreamBuilderBench.buildTheStream                1000         STREAM_BUILDER  thrpt    3     92774.360 ±    8314.532  ops/s
StreamBuilderBench.buildTheStream               10000             ARRAY_LIST  thrpt    3     12097.057 ±     365.080  ops/s
StreamBuilderBench.buildTheStream               10000  ARRAY_LIST_KNOWN_SIZE  thrpt    3     13783.036 ±    1224.030  ops/s
StreamBuilderBench.buildTheStream               10000         STREAM_BUILDER  thrpt    3      9028.387 ±     871.438  ops/s
StreamBuilderBench.buildTheStream              100000             ARRAY_LIST  thrpt    3      1098.400 ±     467.505  ops/s
StreamBuilderBench.buildTheStream              100000  ARRAY_LIST_KNOWN_SIZE  thrpt    3      1367.493 ±      49.724  ops/s
StreamBuilderBench.buildTheStream              100000         STREAM_BUILDER  thrpt    3      1251.673 ±      74.864  ops/s
StreamBuilderBench.buildTheStream             1000000             ARRAY_LIST  thrpt    3        10.976 ±       4.374  ops/s
StreamBuilderBench.buildTheStream             1000000  ARRAY_LIST_KNOWN_SIZE  thrpt    3        20.040 ±       3.721  ops/s
StreamBuilderBench.buildTheStream             1000000         STREAM_BUILDER  thrpt    3        21.355 ±       3.440  ops/s
StreamBuilderBench.buildTheStream            10000000             ARRAY_LIST  thrpt    3         1.173 ±       0.172  ops/s
StreamBuilderBench.buildTheStream            10000000  ARRAY_LIST_KNOWN_SIZE  thrpt    3         1.547 ±       3.676  ops/s
StreamBuilderBench.buildTheStream            10000000         STREAM_BUILDER  thrpt    3         1.696 ±       0.977  ops/s
StreamBuilderBench.buildTheStreamAndCountIt         1             ARRAY_LIST  thrpt    3  11985072.951 ± 1713789.259  ops/s
StreamBuilderBench.buildTheStreamAndCountIt         1  ARRAY_LIST_KNOWN_SIZE  thrpt    3  13797227.204 ±  627374.604  ops/s
StreamBuilderBench.buildTheStreamAndCountIt         1         STREAM_BUILDER  thrpt    3  18558959.800 ± 1380914.831  ops/s
StreamBuilderBench.buildTheStreamAndCountIt        10             ARRAY_LIST  thrpt    3   5317030.242 ±  299315.694  ops/s
StreamBuilderBench.buildTheStreamAndCountIt        10  ARRAY_LIST_KNOWN_SIZE  thrpt    3   5317651.154 ±  502165.964  ops/s
StreamBuilderBench.buildTheStreamAndCountIt        10         STREAM_BUILDER  thrpt    3   4907208.854 ±  490931.542  ops/s
StreamBuilderBench.buildTheStreamAndCountIt       100             ARRAY_LIST  thrpt    3    664496.546 ±   53756.939  ops/s
StreamBuilderBench.buildTheStreamAndCountIt       100  ARRAY_LIST_KNOWN_SIZE  thrpt    3    752480.020 ±   58480.768  ops/s
StreamBuilderBench.buildTheStreamAndCountIt       100         STREAM_BUILDER  thrpt    3    619916.981 ±   20575.187  ops/s
StreamBuilderBench.buildTheStreamAndCountIt      1000             ARRAY_LIST  thrpt    3     72344.525 ±    8984.250  ops/s
StreamBuilderBench.buildTheStreamAndCountIt      1000  ARRAY_LIST_KNOWN_SIZE  thrpt    3     75350.915 ±    4287.343  ops/s
StreamBuilderBench.buildTheStreamAndCountIt      1000         STREAM_BUILDER  thrpt    3     63226.443 ±    8940.882  ops/s
StreamBuilderBench.buildTheStreamAndCountIt     10000             ARRAY_LIST  thrpt    3      5461.308 ±     301.252  ops/s
StreamBuilderBench.buildTheStreamAndCountIt     10000  ARRAY_LIST_KNOWN_SIZE  thrpt    3      8169.047 ±     841.356  ops/s
StreamBuilderBench.buildTheStreamAndCountIt     10000         STREAM_BUILDER  thrpt    3      6147.299 ±     729.821  ops/s
StreamBuilderBench.buildTheStreamAndCountIt    100000             ARRAY_LIST  thrpt    3       663.827 ±       6.989  ops/s
StreamBuilderBench.buildTheStreamAndCountIt    100000  ARRAY_LIST_KNOWN_SIZE  thrpt    3       713.587 ±      10.934  ops/s
StreamBuilderBench.buildTheStreamAndCountIt    100000         STREAM_BUILDER  thrpt    3       590.030 ±      84.453  ops/s
StreamBuilderBench.buildTheStreamAndCountIt   1000000             ARRAY_LIST  thrpt    3         9.139 ±       5.554  ops/s
StreamBuilderBench.buildTheStreamAndCountIt   1000000  ARRAY_LIST_KNOWN_SIZE  thrpt    3        16.114 ±       1.096  ops/s
StreamBuilderBench.buildTheStreamAndCountIt   1000000         STREAM_BUILDER  thrpt    3        16.714 ±       1.248  ops/s
StreamBuilderBench.buildTheStreamAndCountIt  10000000             ARRAY_LIST  thrpt    3         0.865 ±       1.009  ops/s
StreamBuilderBench.buildTheStreamAndCountIt  10000000  ARRAY_LIST_KNOWN_SIZE  thrpt    3         1.375 ±       1.584  ops/s
StreamBuilderBench.buildTheStreamAndCountIt  10000000         STREAM_BUILDER  thrpt    3         1.374 ±       0.137  ops/s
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
