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
- ARRAY_LIST_KNOWN_SIZE: presized array list
- STREAM_BUILDER: Stream.Builder

## Findings

StreamBuilderBench

```bench::StreamBuilderBench
StreamBuilderBench.buildTheStream             20000             ARRAY_LIST  thrpt    3  4296.128 ± 165.601  ops/s
StreamBuilderBench.buildTheStream             20000  ARRAY_LIST_KNOWN_SIZE  thrpt    3  6982.237 ± 747.088  ops/s
StreamBuilderBench.buildTheStream             20000         STREAM_BUILDER  thrpt    3  5268.078 ± 139.398  ops/s
StreamBuilderBench.buildTheStream            200000             ARRAY_LIST  thrpt    3    80.684 ±  19.308  ops/s
StreamBuilderBench.buildTheStream            200000  ARRAY_LIST_KNOWN_SIZE  thrpt    3    96.853 ±   5.537  ops/s
StreamBuilderBench.buildTheStream            200000         STREAM_BUILDER  thrpt    3   187.373 ±  26.910  ops/s
StreamBuilderBench.buildTheStreamAndCountIt   20000             ARRAY_LIST  thrpt    3  2710.210 ± 121.561  ops/s
StreamBuilderBench.buildTheStreamAndCountIt   20000  ARRAY_LIST_KNOWN_SIZE  thrpt    3  3972.618 ± 301.367  ops/s
StreamBuilderBench.buildTheStreamAndCountIt   20000         STREAM_BUILDER  thrpt    3  3074.363 ±  35.820  ops/s
StreamBuilderBench.buildTheStreamAndCountIt  200000             ARRAY_LIST  thrpt    3    63.159 ±   5.180  ops/s
StreamBuilderBench.buildTheStreamAndCountIt  200000  ARRAY_LIST_KNOWN_SIZE  thrpt    3    78.327 ±   6.744  ops/s
StreamBuilderBench.buildTheStreamAndCountIt  200000         STREAM_BUILDER  thrpt    3   124.198 ±  22.223  ops/s
```

This shows how much more efficient using a stream build is to build a stream of unknown size than using an array list.
The ARRAY_LIST_KNOWN_SIZE strategy shows what happens if the array list of a known size.
This demonstrates that the array resizing is the only thing making the array list slower.
The buildTheStreamAndCountIt benchmark shows that the array list is more efficient for iteration.
However, the stream builder is still more efficient overall.
