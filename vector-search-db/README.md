# Vector search database in C

**Project 2 of 2 · Start after the [traffic analytics database](../traffic-analytics-db/README.md).** Build a database that accepts a vector of numbers and returns the IDs of the closest stored vectors. A future client could send a set of audio features and ask for the ten most similar clips. Your first client will ask for the two nearest points on a line.

## First build · `vector-search`

Work in this directory with a C compiler and a text editor. Create `points.csv` with these three two-dimensional vectors.

```csv
id,x,y
10,0,0
20,2,0
30,5,0
```

For a query at `(1.5, 0)`, the **squared Euclidean distances** to IDs 10, 20, and 30 are `2.25`, `0.25`, and `12.25`. Smaller distances come first. Taking the square root preserves the order, so you can rank the squared distances directly.

1. Create `vector_search.c`. Read the rows into a contiguous array of records. Give each record an integer ID and two coordinates. Start with unique IDs and finite coordinates.
2. Write a squared-distance function. For each point, calculate `dx * dx + dy * dy`, using the differences between its coordinates and the query’s. Check the three values above before writing the ranking code.
3. Score every record, sort by increasing distance, and break ties by increasing ID. Return the first `k` IDs, or all available IDs if there are fewer. Keep this simple implementation as the reference for every subsequent index.
4. Have the command accept a CSV path, query `x`, query `y`, and `k`, in that order. Compile and run it from this directory after writing the source file.

```sh
cc -std=c17 -Wall -Wextra -Wpedantic -g vector_search.c -o vector-search
./vector-search points.csv 1.5 0 2
```

Expected output, in nearest-first order

```text
20
10
```

**Finish line for the first build**

| Experiment | Expected IDs, in order |
| --- | --- |
| Query `(1.5, 0)` with `k = 2`. | `20, 10` |
| Query `(1, 0)` with `k = 1`. | `10` wins the equal-distance tie, even if you reverse the CSV rows. |
| Query `(1.5, 0)` with `k = 5`. | `20, 10, 30` |
| Use a header-only file, or request `k = 0`. | Empty output. |
| Add `40,1.5,3` and query `(1.5, 0)` with `k = 4`. | `20, 10, 40, 30`. This catches an implementation that ignores the second coordinate. |

## Build order

| Stage | What to implement and learn | How to check it |
| --- | --- | --- |
| 1. Exact search | Start with the scan and sort above. Generalize to a fixed dimension per collection, then implement a bounded max-heap that keeps the best `k` candidates during a scan. | Compare ordered IDs with the reference on random inputs, equal distances, and ties at the last result. Measure the effect of varying `k`. |
| 2. Persistent storage | Add `put`, `get`, and `delete`. Specify the on-disk byte format, append updates and deletions, and rebuild an ID index on startup. Define how recovery handles an incomplete final record. | Update one ID, delete another, restart, and check both lookup and search. Truncate a test copy partway through its last record and verify recovery of the complete earlier records. |
| 3. TCP server | Expose the same operations over a length-prefixed protocol. Validate message sizes and vector dimensions before allocating memory. | Split one request across several writes, then combine two requests in one write. The client should receive one correct response per request in both cases. |
| 4. Concurrent access | Start with one writer and multiple readers. Specify when a change becomes visible and when an acknowledged write must survive a restart. | Search while a writer replaces a vector. Each query should see a complete version. Restart after an acknowledged durable write and verify its contents. |
| 5. Learned search index | Train k-means in C, assign stored vectors to their nearest centers, and search the lists belonging to the centers closest to a query. This is an inverted-file index. | On held-out queries, vary the number of lists searched. Record latency and recall@10, the fraction of the exact ten nearest IDs returned. With all lists searched and the same tie rule, results should match the scan. |
| 6. Performance engineering | Profile a repeatable workload. Use the measured bottleneck to choose an experiment with memory layout, SIMD distance calculations, or product quantization for compressed vectors. | Fix the data, queries, compiler flags, and hardware. Report memory use, recall, and median and 95th-percentile query latency before and after each change. |

## What to carry over from Project 1

Reuse your approach to crash tests, partial TCP messages, and comparing an index against a scan. Vector search adds a new engineering decision. An approximate index may save time while missing a true neighbor. Plot recall against query latency to see how much accuracy a faster configuration costs on your own data.

When you have a second search algorithm, give both algorithms the same C interface and specify who owns the input vectors and result buffer. That gives you a concrete use for the Strategy design pattern and lets one test harness exercise both implementations. For a worked reference on the indexing trade-offs, see [the Faiss research paper](https://arxiv.org/abs/2401.08281).
