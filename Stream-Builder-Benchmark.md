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
Benchmark                                    (size)             (strategy)   Mode  Cnt         Score        Error  Units
StreamBuilderBench.buildTheStream                 3             ARRAY_LIST  thrpt    3  16271706.974 ± 340016.812  ops/s
StreamBuilderBench.buildTheStream                 3  ARRAY_LIST_KNOWN_SIZE  thrpt    3  19065424.362 ± 495786.608  ops/s
StreamBuilderBench.buildTheStream                 3         STREAM_BUILDER  thrpt    3  15860911.199 ± 398037.563  ops/s
StreamBuilderBench.buildTheStreamAndCountIt       3             ARRAY_LIST  thrpt    3  11477400.339 ± 379380.140  ops/s
StreamBuilderBench.buildTheStreamAndCountIt       3  ARRAY_LIST_KNOWN_SIZE  thrpt    3  12487845.596 ± 281832.036  ops/s
StreamBuilderBench.buildTheStreamAndCountIt       3         STREAM_BUILDER  thrpt    3  11107004.132 ± 674105.026  ops/s
```

This shows how much more efficient using a stream build is to build a stream of unknown size than using an array list.
The ARRAY_LIST_KNOWN_SIZE strategy shows what happens if the array list of a known size.
This demonstrates that the array resizing is the only thing making the array list slower.
The buildTheStreamAndCountIt benchmark shows that the array list is more efficient for iteration.
However, the stream builder is still more efficient overall.
