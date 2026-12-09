# Crossline — Traffic Analytics Database in C

**Start here · Project 1 of 2.** Build a system that answers “How many cars crossed this camera’s counting line from left to right between 09:00 and 09:15?” Begin with six observations you can check by eye. Each later stage supplies part of the same answer, from tracking a vehicle in a frame to returning a count for cameras selected on a PieGIS map.

## First build · `traffic-count`

Work in this directory. You’ll need a C compiler and a text editor. Create `observations.csv` with the following contents. Each row gives one vehicle’s position in pixels at a time in milliseconds. The rows are in time order, and several vehicles can appear at the same time.

```csv
time_ms,vehicle_id,x,y
0,7,90,40
0,9,120,60
100,7,100,40
100,9,115,60
200,7,110,40
200,9,105,60
```

Draw the segment from `(100, 20)` to `(100, 80)` on paper. Vehicle 7 starts on its left, touches it at 100 ms, and emerges on its right at 200 ms. Vehicle 9 stays on its right. Your program should print one event, timestamped when the change of side is confirmed.

```text
time_ms,vehicle_id,direction
200,7,left-to-right
```

1. Create `traffic_count.c`. Read the header and parse each row into a struct. Print the parsed observations first. Verify that both vehicles survive parsing and that a malformed row reports its line number.
2. Track each vehicle separately. For the first observation, record which side it occupies. When it lands on the line, remember its previous side. When it moves clear, its new side tells you whether it crossed or turned back. A vehicle first seen on the line needs an observed side before it can register a crossing.
3. Count only paths that meet the finite segment, including its endpoints. Treat movement between observations as straight. For a direct side change, interpolate the height where the path reaches `x = 100`. For a run of points on the line, remember whether that part of the path overlaps the segment. Emit one event on confirmation, then update the vehicle’s side so a later return crossing can count.
4. Compile and run from this directory after writing the source file.

```sh
cc -std=c17 -Wall -Wextra -Wpedantic -g traffic_count.c -o traffic-count
./traffic-count observations.csv
```

**Finish line for the first build**

| Experiment | Expected result |
| --- | --- |
| Run the six rows above. | One event for vehicle 7 at 200 ms. |
| In the original sample, change vehicle 7’s final `x` from 110 to 90. | Zero events. Touching the line and turning back contributes nothing. |
| In the original sample, change all three of vehicle 7’s `y` values to 90. | Zero events. The path passes beyond the end of the segment. |
| Replace the data rows with `0,7,90,10` and `100,7,110,30`. | One left-to-right event at 100 ms. The path meets the endpoint at `(100, 20)`. |
| Append `300,7,90,40` to the original sample. | A second event, right-to-left at 300 ms. |

## Build order

| Stage | What to implement and learn | How to check it |
| --- | --- | --- |
| 1. Offline counter | The exercise above covers C structs, parsing, geometry, per-vehicle state, and tests. | Save the sample inputs and expected events so you can rerun them after every change. |
| 2. Tracker | Turn a sequence of bounding boxes into vehicle IDs and positions. Start with a consistent point on each box and match across frames using predicted position and box overlap. Then train a small match scorer in C using labeled pairs and gradient descent. | Hand-label IDs and crossings in a short clip. On a separate held-out clip with labels, compare ID swaps and missed or duplicate crossings for both matchers. |
| 3. Storage engine | Append events with camera, line, time, vehicle, and direction to a versioned binary file. Answer time-range queries with a scan, then build a time index. A growing on-disk index gives you a reason to study B+ trees. | Count events in half-open windows such as `[09:00, 09:15)`. Compare the event IDs and bytes read by the scan and index, including events exactly on a window boundary. |
| 4. Recoverable service | Send batches over TCP. Define message lengths, stable event IDs for retries, and when a write is durable enough to acknowledge. Handle partial reads, slow clients, and concurrent senders. | Stop the server after a durable write but before the client receives its acknowledgement. Restart and resend. Each event should appear once. |
| 5. Spatial queries | Store camera locations and query crossings within a map rectangle and time window. Build a reference scan, then an R-tree. Try filtering by time first and by location first. | Compare both plans with the scan. Measure records visited for a small map area over a long period and a large area over a short period. The result can supply a PieGIS map layer. |
| 6. Camera deployment | Connect a detector to the tracker and counter. Run the pipeline on a supported device and profile frame processing, buffer ownership, and inference. | Replay the same labeled clip before and after a change. Report counting errors by direction, peak memory, and processing time per frame. |

## Moving from the example to the footage

The archive contains [videos](../Videos/), [RetinaNet arrays](../Arrays_RetinaNet/), and the [framewise](../labels_framewise_csv.csv) and [secondwise](../labels_secondwise.csv) label files. Those CSVs lack the observation header used above. Before writing an importer, inspect one clip and its corresponding arrays, establish what a row represents, and verify the frame timing and coordinate system. If persistent vehicle IDs are unavailable, hand-label a short sequence so you can evaluate the tracker.

For a deeper mathematics exercise, predict the next position from the last two observations. Then implement a Kalman filter and temporarily hide selected detections. Compare position error and crossing accuracy with your earlier predictor. That experiment gives the covariance matrices and uncertainty estimates a concrete meaning.

Keep the counter independent of CSV parsing, networking, and the detector so you can replay the same observations through it at every stage. Keep the simple tracker and full scan as references when you add faster or learned implementations.

Continue with [NearVec — Vector Search Database in C](../nearvec/README.md).
