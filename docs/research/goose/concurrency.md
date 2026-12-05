# Concurrency, threads, and asynchronous behavior

Primary sources: [tutorial §14](https://aardappel.github.io/goose/docs/tutorial.html#14-threads-that-share-nothing)
and [reference §22](https://aardappel.github.io/goose/docs/reference.html#22-threads).

## Documented model

- Goose managed memory is never shared between threads. A `thread_fn` worker
  and everything it calls is compiled as a **separate program** with its own
  data stacks and its own copies of the globals it uses, captured at spawn
  ([reference §22](https://aardappel.github.io/goose/docs/reference.html#22-threads)).
- Consequently there are no Goose locks, atomics, or memory-ordering
  operations. A worker incrementing a global changes only its copy
  ([tutorial §14](https://aardappel.github.io/goose/docs/tutorial.html#14-threads-that-share-nothing)).
- Values cross threads through **typed queues**, one queue per type:
  `qput(v) -> bool` (non-blocking; false when full), `qget<T>()` (blocking),
  `qget<T>(ms)` and `qpoll<T>()` (bounded/non-blocking), and `qlimit<T>(n)`.
  A transferred value must be **flat**: no references or slices at any
  depth, though it may contain variable-size data
  ([reference §22](https://aardappel.github.io/goose/docs/reference.html#22-threads)).
- Lifecycle: `thread_spawn(worker, args…) -> i64`, `thread_wait(id)`,
  `hardware_threads()`. A worker return releases its own storage; queued
  messages outlive their sender; workers still running when `main` returns
  are killed ([reference §22](https://aardappel.github.io/goose/docs/reference.html#22-threads)).
- `thread_spawn_contained` isolates a worker abort from the process;
  `thread_wait(id, msg)` can collect its abort text. Stack overflow,
  `exit(code)`, and main-thread aborts still end the program
  ([reference §22](https://aardappel.github.io/goose/docs/reference.html#22-threads)).
- Threaded programs require `goose build`; the in-process TinyCC backend
  cannot place thread-local storage
  ([tutorial §14](https://aardappel.github.io/goose/docs/tutorial.html#14-threads-that-share-nothing);
  [command line §2](https://aardappel.github.io/goose/docs/command_line.html#2-running-a-program)).

## Async and engine modules

- The inspected docs describe threads and queues, not an `async`/`await` or
  event-loop language feature. Asynchronous operations are **UNKNOWN**; do
  not assume they exist.
- `audio`, `physics`, and `ui` are documented as main-thread APIs. For audio,
  calls reachable from `thread_fn` are rejected; for physics and ui they are
  a compile error ([stdlib](https://aardappel.github.io/goose/docs/stdlib.html)).
  The inspected gfx sections do not state a thread rule, and the official games
  call gfx from `main`. gfx worker-call behavior is **UNKNOWN**. 
- `gfx::frame()` ends a frame and reports whether the window/device remains
  usable; `gfx::delta_time()` reports frame time, and `WAIT_WHEN_IDLE` lets
  the loop block when nothing changed
  ([stdlib: gfx, Device/window/frames](https://aardappel.github.io/goose/docs/stdlib.html#device-window-and-frames)).
- Audio provides an offline mixer mode (`open_offline`, `render`) as well as
  a device-backed mode ([stdlib: audio](https://aardappel.github.io/goose/docs/stdlib.html#audio)).
- Physics runs its own Box3D worker threads internally when
  `WorldDef.workers` is set; results are documented as independent of worker
  count ([stdlib: physics](https://aardappel.github.io/goose/docs/stdlib.html#physics)).

## Engine-relevant implications

- Fact: background asset loading can be built with a worker plus typed
  queues if the payload is flat. Slices/references cannot cross the queue.
- Inference: a job system should use queues of flat job/result records and
  copy results back; shared scene graphs or GPU handles cannot be passed
  directly between workers.
- Inference: audio/UI/physics access is main-thread under the documented
  APIs, so frame orchestration must gather worker results before submission.
  Treat rendering from a worker as unsupported unless a targeted gfx test
  establishes otherwise.
- Inference: data-race freedom is bought with copying/isolation; the cost
  for large assets and large simulation snapshots needs measurement.
- The docs mention no subprocess or networking support in v1's library, so
  those are UNKNOWN / not provided by the inspected standard library
  ([tutorial §18](https://aardappel.github.io/goose/docs/tutorial.html#18-limitations)).