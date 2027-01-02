# 16 - Node.js Fundamentals

Docs 11–15 covered the data layer. This document starts the application layer: **Node.js**, the runtime in which the backend code of this series is written. It explains **how Node.js works inside** (so that its behavior under load is predictable), not how to build an API (that is doc 17).

1. **Architecture** (16.1): what Node.js is made of (V8, libuv, the C++ layer) and which part does which job.
2. **The event loop** (16.2): the mechanism that lets one thread serve thousands of connections, its phases, its ordering rules, and what happens when you block it.
3. **Asynchronous programming** (16.3): callbacks, promises, `async`/`await`, event emitters, buffers and streams.
4. **Concurrency** (16.4): the thread pool, worker threads, the `cluster` module and child processes: how Node.js uses more than one CPU core.

Depends on: doc 02 (processes, threads, blocking vs non-blocking I/O, I/O multiplexing, file descriptors, system calls, race conditions), doc 01 (CPU-bound vs I/O-bound work), doc 05 and 06 (TCP sockets and HTTP, which are what a Node.js server mostly handles). Used by: doc 17 (building APIs), and later docs on load balancing, caching, queues, Docker and Kubernetes, where "how many Node.js processes, and how are they scaled" is the core question.

> **How the examples were checked.** Every output below was produced by running the code shown.
>
> - JavaScript ran on **Node.js v22.24.0** (V8 12.4, libuv 1.51) on Linux, on a machine with **2 CPU cores**. Timings vary from run to run; where a number matters, the program repeats the measurement and the text says whether it shows the best or the median.
> - The **mini event loop** in 16.2.6 was written from scratch in **C** and in **C++** (compiled with `gcc`/`g++` 13, no warnings with `-Wall -Wextra`) directly on Linux's `epoll`, and tested with a Python client. libuv itself was not available to compile against, so these programs reproduce the *structure* of libuv's loop, not libuv's code.
> - The **Python (`asyncio`)** comparison ran on Python 3.13. The **C#** listing is **illustrative only** (no .NET runtime was available), so it has no output shown.
> - Lines starting with `--` or `[ ... ms]` in transcripts are printed by the programs themselves.

---

# 16.0 What Node.js Is

**Node.js** is a program that lets JavaScript run **outside the browser**, as a server-side or command-line program. It is the combination of:

```text
 ┌───────────────────────────────────────────────────────────────────────────┐
 │  YOUR CODE (JavaScript) and npm packages                                  │
 ├───────────────────────────────────────────────────────────────────────────┤
 │  Node.js standard library (JavaScript): fs, net, http, crypto, stream ... │
 ├───────────────────────────────────────────────────────────────────────────┤
 │  Node.js C++ bindings: glue between JavaScript and the C/C++ libraries    │
 ├──────────────────────┬────────────────────────────────────────────────────┤
 │  V8                  │  libuv                  OpenSSL, zlib, llhttp, ... │
 │  runs the JavaScript │  event loop, async I/O,  (TLS, compression, HTTP   │
 │  code, manages memory│  timers, thread pool     parsing)                  │
 └──────────────────────┴────────────────────────────────────────────────────┘
                         │ system calls: epoll, read, write, accept, ...
 ┌───────────────────────▼───────────────────────────────────────────────────┐
 │  Operating system kernel (doc 02): sockets, files, processes, threads     │
 └───────────────────────────────────────────────────────────────────────────┘
```

**The core idea of the whole design**, which every later section builds on:

> Your JavaScript runs on **one thread**. That thread never waits for I/O. Instead it asks the operating system to do the I/O and to **notify** it when the result is ready, and meanwhile it runs other JavaScript. A loop (the **event loop**) repeatedly picks up whatever notification is ready and runs the JavaScript function registered for it.

This makes Node.js very good at **I/O-bound** servers (many connections that mostly wait for a database, a network call or a disk), and poor at **CPU-bound** work done directly on that thread (it blocks everything else, 16.2.5). The remedies (thread pool, workers, processes) are in 16.4.

---

# 16.1 Node.js Architecture

## 16.1.1 V8: The JavaScript Engine

**V8** is Google's open-source JavaScript engine (it is also the engine in Chrome). Its job is to take JavaScript source code and execute it:

1. **Parse** the source into an abstract syntax tree.
2. **Run it quickly** in an interpreter (Ignition) that produces bytecode, and then **compile hot code to machine code** with optimizing compilers (TurboFan, and intermediate tiers). This is *just-in-time (JIT)* compilation: code that runs often gets faster while the program runs.
3. **Manage memory**: allocate objects on the **heap** and free them with a **garbage collector**. V8's collector is *generational* (new objects are collected often and cheaply, survivors are promoted to an "old" space collected less often), and does much of its work concurrently on helper threads. The old-space size is capped (adjustable with `--max-old-space-size`), and exceeding it terminates the process with an out-of-memory error.
4. Provide the **call stack** (one stack per JavaScript thread) where function calls are tracked, and the **microtask queue** where promise callbacks wait (16.2).

What V8 does **not** have: no files, no sockets, no timers, no HTTP, no event loop. These are not part of the JavaScript language. A browser supplies different ones (the DOM, `fetch`, `setTimeout`); Node.js supplies its own.

## 16.1.2 The Node.js Runtime Layer

Node.js embeds V8 and adds:

- **Built-in modules** written in JavaScript on top of C++ bindings: `fs` (files), `net` (TCP), `http`/`https`/`http2`, `dns`, `crypto`, `zlib`, `stream`, `events`, `child_process`, `worker_threads`, `cluster`, `os`, `path`, `url` and more.
- **Embedded C libraries**: OpenSSL (TLS and cryptography, doc 06), zlib (compression), `llhttp` (HTTP/1.x parsing), `nghttp2` (HTTP/2), c-ares (asynchronous DNS queries).
- **The module system** (CommonJS `require` and ES modules `import`), the global `process` object, and the glue that connects V8 to libuv.

The versions this document ran on (`process.versions` holds the version of every embedded component):

```js
console.log("Node.js  ", process.versions.node);
console.log("V8       ", process.versions.v8);
console.log("libuv    ", process.versions.uv);
console.log("OpenSSL  ", process.versions.openssl);
console.log("platform ", process.platform, process.arch);
```

```text
Node.js   22.24.0
V8        12.4.254.21-node.57
libuv     1.51.0
OpenSSL   3.5.10
platform  linux x64
```

## 16.1.3 libuv: The Event Loop and Asynchronous I/O Library

**libuv** is a C library (originally written for Node.js) that gives every operating system the same asynchronous I/O interface. It provides:

- the **event loop** itself (16.2),
- **handles** (long-lived objects such as timers, TCP sockets, child processes) and **requests** (short-lived operations such as one file read),
- a **thread pool** for operations that have no non-blocking form in the kernel (16.4.2),
- one portable API over each OS's notification mechanism: **`epoll`** on Linux, **`kqueue`** on macOS and BSD, **IOCP** on Windows. These are the I/O multiplexing system calls introduced in doc 02: "tell me which of these thousands of file descriptors is ready".

Node.js's `net` and `http` modules, timers, and child processes are all libuv handles.

## 16.1.4 What Runs Where

The statement "Node.js is single-threaded" is precise only for **your JavaScript**. Different kinds of work are executed by different parts of the system:

| Operation | Executed by | Uses a thread other than the main one? |
|---|---|---|
| Your JavaScript, promise callbacks, event handlers | V8 on the **main thread** | No |
| `setTimeout`, `setInterval`, `setImmediate` | The event loop's own bookkeeping | No (no thread is waiting; the loop computes how long to sleep) |
| **Network I/O**: TCP/UDP sockets, HTTP clients and servers, TLS data transfer | The **OS kernel**, via `epoll`; libuv is notified | No |
| **File system** (`fs.readFile`, `fs.writeFile`, ...) | A **libuv thread pool** thread runs the blocking system call | Yes |
| `dns.lookup` (used by default when connecting to a hostname) | Thread pool (it calls the blocking `getaddrinfo`) | Yes |
| `crypto.pbkdf2`, `scrypt`, `randomBytes`, async `zlib` | Thread pool | Yes |
| `dns.resolve*` | c-ares, over the network | No |
| `child_process` | The OS runs the other process; libuv watches its pipes | No (a new process) |
| `worker_threads` | Another thread with its own V8 and event loop | Yes (16.4.3) |

Why files go to a thread pool while sockets do not: `epoll` can tell you when a **socket** has data ready, but a **regular file** on disk is always reported as "ready", and reading it can still block the thread for as long as the disk takes. The only way to keep the main thread free is to let another thread make the blocking call.

## 16.1.5 Threads in a Node.js Process

A Node.js process is not literally one thread. The program below lists its threads by name (from `/proc`), before and after the first file operation:

```js
const fs = require("fs");
const names = () => fs.readdirSync("/proc/self/task").map((t) => fs.readFileSync(`/proc/self/task/${t}/comm`, "utf8").trim());
const show = (label) => { const n = names(); const c = {}; n.forEach((x) => (c[x] = (c[x] || 0) + 1)); console.log(`${label} (${n.length} threads):`, JSON.stringify(c)); };
show("at startup        ");
fs.readFile(__filename, () => show("after first fs op "));
```

```text
at startup         (7 threads): {"node":6,"DelayedTaskSche":1}
after first fs op  (11 threads): {"node":6,"DelayedTaskSche":1,"libuv-worker":4}
```

- At startup there are 7 threads: the **main thread** (where your JavaScript runs) plus background threads started by V8 and Node.js (V8 uses them for compiling code and parts of garbage collection; they appear with the name `node`), and a V8 task scheduler.
- The **first file operation creates the libuv pool**: 4 `libuv-worker` threads appear (the default pool size, 16.4.2). The pool is created lazily, the first time something needs it.

**Your JavaScript functions still run only on the main thread.** The pool threads run only the blocking C system call (for example the actual `read()`), then notify the event loop, and the *callback* runs on the main thread.

## 16.1.6 Why This Design: Many Connections With Few Threads

The alternative is **one thread (or process) per connection**, the classic model of older servers (doc 02, doc 07). Each thread needs its own stack (by default 8 MiB of reserved address space on Linux) and the kernel must switch between them (context switches, doc 02). For $10{,}000$ simultaneous connections:

$$10{,}000 \times 8\ \text{MiB} = 80{,}000\ \text{MiB} \approx 78\ \text{GiB of reserved stack space}$$

(only the touched part of each stack is resident, but the bookkeeping and the context switching remain). An event loop instead keeps **a small state object per connection** (a few kilobytes) and uses one thread.

The same reasoning gives the capacity of a Node.js process. **Little's law** relates the average number of requests in flight $L$ to the arrival rate $\lambda$ and the average time each spends in the system $W$:

$$L = \lambda \, W$$

A service handling $\lambda = 1000$ requests per second where each request waits $W = 200$ ms for a database has $L = 1000 \times 0.2 = 200$ requests in flight at any moment. In a thread-per-request server that is 200 blocked threads; in Node.js it is 200 pending callbacks, and the single thread is idle most of the time. The limit comes from the **CPU time** each request needs on the main thread. If a request needs $c$ seconds of JavaScript execution, one process can complete at most

$$\lambda_{\max} = \frac{1}{c}$$

requests per second: $c = 2$ ms gives at most $500$ requests per second per process, **regardless of how long the requests wait for the database**. That bound is why CPU work on the main thread is the thing to protect (16.2.5) and why scaling across cores uses several processes (16.4.4).

---

# 16.2 The Event Loop

## 16.2.1 The Model: Call Stack, Queues and the Loop

Four pieces are involved in running JavaScript in Node.js:

| Piece | What it is |
|---|---|
| **Call stack** | Where V8 tracks the functions currently executing. One stack per thread. A function runs **to completion** before anything else can run on that thread. |
| **Node APIs / libuv** | The part that performs or delegates the actual waiting: timers, sockets, file reads in the pool. |
| **Queues** | Lists of callbacks whose events have happened and that are waiting for the stack to be empty. |
| **Event loop** | The loop that, whenever the call stack is empty, takes the next callback from a queue and runs it on the stack. |

```text
   ┌─────────────┐    asks for work    ┌──────────────────────┐
   │ Call stack  │ ──────────────────► │ Node APIs / libuv    │  timers, sockets (OS), file reads (pool) ...
   │ (your JS)   │                     │ (waits in parallel)  │
   └──────▲──────┘                     └──────────┬───────────┘
          │ runs callback                         │ event happened
          │ when stack is empty                   ▼
   ┌──────┴──────┐                     ┌──────────────────────┐
   │ Event loop  │ ◄────────────────── │ Queues of callbacks  │
   └─────────────┘     picks next      └──────────────────────┘
```

The life of one asynchronous call, `fs.readFile(path, callback)`:

1. Your code calls `fs.readFile`. A stack frame runs, a C++ binding creates a libuv **request** and hands it to the **thread pool**, and `readFile` **returns immediately**. The stack unwinds, and the main thread continues with whatever comes next.
2. A pool thread performs the blocking `open`/`read`/`close` system calls. The main thread is not involved.
3. When the pool thread finishes, it records the result and **wakes the event loop** (libuv uses an internal descriptor that the loop is watching).
4. In its next pass the loop finds this completed request and calls `callback` **on the main thread**. V8 pushes a frame for it, and the callback runs to completion.

For a **network** event the same sequence happens without the pool: step 2 is the kernel receiving packets, and step 3 is `epoll_wait` returning with that socket marked readable.

**Run-to-completion** is the central rule: while one callback runs, **no other JavaScript runs**, not a timer, not a request handler. This makes JavaScript code free of data races (two callbacks never interleave in the middle), and also means that **one slow callback delays everything** (16.2.5).

## 16.2.2 The Phases of the Loop

libuv runs the loop as a fixed sequence of **phases**, each with its own queue. One trip through all of them is an **iteration** (a "tick"):

```text
      ┌───────────────────────────────┐
  ┌──►│ 1. timers                     │  callbacks of setTimeout / setInterval whose time has come
  │   └───────────────┬───────────────┘
  │   ┌───────────────▼───────────────┐
  │   │ 2. pending callbacks          │  a few deferred system callbacks (some network errors)
  │   └───────────────┬───────────────┘
  │   ┌───────────────▼───────────────┐
  │   │ 3. idle, prepare              │  internal use
  │   └───────────────┬───────────────┘
  │   ┌───────────────▼───────────────┐
  │   │ 4. poll                       │  wait for I/O events (epoll_wait), run I/O callbacks
  │   └───────────────┬───────────────┘
  │   ┌───────────────▼───────────────┐
  │   │ 5. check                      │  callbacks of setImmediate
  │   └───────────────┬───────────────┘
  │   ┌───────────────▼───────────────┐
  │   │ 6. close callbacks            │  e.g. socket.on("close")
  └───┴───────────────────────────────┘

  Between EVERY two callbacks (and after the main script): run the process.nextTick queue,
  then the promise (microtask) queue, until both are empty.
```

The poll phase is where the loop spends its idle time. Before it blocks, the loop decides **how long it may sleep**:

- if there are `setImmediate` callbacks waiting, it does **not sleep** (timeout 0);
- otherwise it sleeps **until the nearest timer is due**;
- if there are no timers, it sleeps until some I/O arrives; and if there is nothing left to wait for (no timers, no open sockets, no pending requests), **the loop ends and the process exits**. This is why a script with no pending work simply finishes.

### Two kinds of queue: macrotasks and microtasks

- **Macrotasks** are the callbacks of the phases above: a timer, an I/O completion, an immediate.
- **Microtasks** are `process.nextTick` callbacks and promise reactions (`.then`, `await` continuations, `queueMicrotask`). They are run **right after the current callback finishes and before the loop moves on**: first the entire `nextTick` queue, then the entire promise queue, repeating until both are empty.

Since Node.js 11 this draining happens after **each individual** timer or immediate callback, not once per phase.

**One exception: the top level of an ES module.** An ES module (`.mjs`, or `"type": "module"`) is itself evaluated as part of a promise job, so at its top level the promise queue is already being drained, and promise callbacks run **before** `process.nextTick` callbacks. The same two lines give a different order:

```js
process.nextTick(() => console.log("nextTick"));
Promise.resolve().then(() => console.log("promise.then"));
```

```text
CommonJS file (.cjs):   nextTick, then promise.then
ES module (.mjs):       promise.then, then nextTick
```

The programs in this document are CommonJS (they use `require`). Inside ordinary callbacks (timers, I/O) the `nextTick`-first rule applies.

## 16.2.3 Execution Order, Verified

This program schedules one of each kind of callback, from the main script and from inside an I/O callback. The numbers in the messages are the order predicted by the rules above:

```js
const fs = require("fs");

console.log("1  script start (synchronous)");

setTimeout(() => console.log("5  setTimeout 0"), 0);
setImmediate(() => console.log("6  setImmediate"));
process.nextTick(() => console.log("3  process.nextTick"));
Promise.resolve().then(() => console.log("4  promise.then"));
queueMicrotask(() => console.log("4  queueMicrotask"));

fs.readFile(__filename, () => {
  console.log("7  fs.readFile callback (poll phase)");
  setTimeout(() => console.log("9     inside the I/O callback: setTimeout 0"), 0);
  setImmediate(() => console.log("8     inside the I/O callback: setImmediate"));
  process.nextTick(() => console.log("7a    inside the I/O callback: process.nextTick"));
  Promise.resolve().then(() => console.log("7b    inside the I/O callback: promise.then"));
});

console.log("2  script end (synchronous)");
```

```text
1  script start (synchronous)
2  script end (synchronous)
3  process.nextTick
4  promise.then
4  queueMicrotask
5  setTimeout 0
6  setImmediate
7  fs.readFile callback (poll phase)
7a    inside the I/O callback: process.nextTick
7b    inside the I/O callback: promise.then
8     inside the I/O callback: setImmediate
9     inside the I/O callback: setTimeout 0
```

Reading the output against the rules:

1. **`1`, `2`**: the main script runs to completion first. Nothing asynchronous can run while the stack is busy.
2. **`3` nextTick, then `4` promise microtasks**: after the script finishes, the microtask draining runs, `nextTick` before promises.
3. **`5` timer**: the loop starts; the timers phase finds the 0 ms timer due (Node.js treats 0 as 1 ms).
4. **`6` setImmediate**: the check phase, at the end of the first iteration.
5. **`7` `fs.readFile` callback**: the file was read by a pool thread, and its completion was reported to the loop only after the first iteration had already passed through the poll and check phases. Right after it returns: `7a` nextTick, `7b` promise.
6. **`8` before `9`**: inside an I/O callback the loop is in the poll phase, so the **next phase is check**: `setImmediate` runs before the timer, because the timers phase only comes at the *start of the next iteration*. **Inside an I/O callback, `setImmediate` always runs before `setTimeout(…, 0)`.**

From the **main script** the order of `setTimeout(0)` and `setImmediate` is **not guaranteed**: it depends on whether 1 ms has passed by the time the loop reaches the timers phase. The program below was run 20 times and counts which one fired first:

```js
// From the main module, which fires first: setTimeout(0) or setImmediate? It depends on how long startup took.
let first = "";
setTimeout(() => { first ||= "setTimeout"; }, 0);
setImmediate(() => { first ||= "setImmediate"; });
setTimeout(() => process.stdout.write(first + "\n"), 20);
```

```text
     20 setImmediate
```

On this machine `setImmediate` won all 20 times, but another machine or load level can give the other order, so never depend on it.

**Practical rules from this section:**

- Use `setImmediate` to "continue in the next loop iteration, after pending I/O". Use `process.nextTick` only for the rare case of "before anything else, even I/O".
- **Do not recurse with `process.nextTick` or promises forever**: the microtask queue is drained completely before the loop moves on, so an endless chain of microtasks **starves I/O and timers**.

## 16.2.4 Timers Are Lower Bounds

`setTimeout(fn, 100)` means "run `fn` **no earlier than** 100 ms from now", never "exactly at". It runs when the loop reaches the timers phase after that time, and only if the stack is free. The next program runs a 10 ms interval, blocks the thread for 300 ms at $t = 100$ ms, and records when the timer fires:

```js
// Measure how late a 10 ms timer fires. A healthy loop fires it at about 10 ms; a blocked loop fires it late.
const t0 = Date.now();
let last = Date.now(), worst = 0, ticks = 0;
const timer = setInterval(() => {
  const now = Date.now();
  const gap = now - last;                       // should be ~10 ms
  if (gap > 30) console.log(`t=${String(now - t0).padStart(4)} ms  timer fired ${gap} ms after the previous one (expected ~10)`);
  worst = Math.max(worst, gap); ticks++; last = now;
}, 10);

setTimeout(() => {
  console.log(`t=${String(Date.now() - t0).padStart(4)} ms  starting a synchronous 300 ms loop`);
  const end = Date.now() + 300;
  while (Date.now() < end) { /* the single JavaScript thread is busy: nothing else can run */ }
  console.log(`t=${String(Date.now() - t0).padStart(4)} ms  loop finished`);
}, 100);

setTimeout(() => {
  clearInterval(timer);
  console.log(`ticks in 500 ms: ${ticks} (an idle loop would give about 50), worst gap: ${worst} ms`);
}, 500);
```

```text
t= 100 ms  starting a synchronous 300 ms loop
t= 405 ms  loop finished
t= 405 ms  timer fired 312 ms after the previous one (expected ~10)
ticks in 500 ms: 19 (an idle loop would give about 50), worst gap: 312 ms
```

An idle loop would have fired about 50 times in 500 ms; this one fired 19 times. The interval callback was due at about 110 ms but **ran at 405 ms**, 312 ms after the previous one.

### Measuring event loop delay

In production, the standard health measure for a Node.js process is the **event loop delay**: how late the loop runs a timer it should have run on time. Node.js provides it in `perf_hooks`:

```js
// monitorEventLoopDelay samples how late the loop runs a 10 ms timer, and keeps a histogram.
const { monitorEventLoopDelay } = require("perf_hooks");
const h = monitorEventLoopDelay({ resolution: 10 });
h.enable();

const spin = (ms) => { const end = Date.now() + ms; while (Date.now() < end) {} };
const ms = (ns) => (ns / 1e6).toFixed(1).padStart(6);

setTimeout(() => {
  h.disable();
  console.log("event loop delay over ~1.2 s, with one 300 ms synchronous block in it:");
  console.log(`  min ${ms(h.min)} ms   mean ${ms(h.mean)} ms   p50 ${ms(h.percentile(50))} ms   p99 ${ms(h.percentile(99))} ms   max ${ms(h.max)} ms`);
}, 1200);
setTimeout(() => spin(300), 500);
```

```text
event loop delay over ~1.2 s, with one 300 ms synchronous block in it:
  min   10.1 ms   mean   13.5 ms   p50   10.2 ms   p99   10.5 ms   max  300.9 ms
```

The 10 ms of baseline is the sampling interval itself. Most samples are fine (median 10.2 ms), and the single 300 ms block shows up as `max 300.9 ms`. Averages hide this: **the maximum and the high percentiles are the numbers that matter**. Anything that makes the delay grow (CPU-heavy handlers, huge JSON parsing, synchronous file calls) is delaying **every** request, not only its own.

## 16.2.5 Blocking the Event Loop

Because of run-to-completion, a callback that **computes for $B$ seconds** makes every other connection wait up to $B$ seconds. This experiment runs one HTTP server in two modes and sends it one slow request followed 50 ms later by three fast ones.

```js
const http = require("http");
const mode = process.argv[2];                       // "blocking" or "nonblocking"

http.createServer((req, res) => {
  if (req.url === "/slow") {
    if (mode === "blocking") {
      const end = Date.now() + 500;
      while (Date.now() < end) { /* CPU-bound work on the one JavaScript thread */ }
      res.end("slow done\n");
    } else {
      setTimeout(() => res.end("slow done\n"), 500);  // waiting (a timer, like waiting for a database) does not use the thread
    }
  } else {
    res.end("fast\n");
  }
}).listen(3100, () => console.log(`server (${mode}) listening`));
```

```js
// Fire one /slow request, then 50 ms later three /fast requests, and time each response.
const http = require("http");
const agent = new http.Agent({ keepAlive: false });
const t0 = Date.now();
function get(path, label) {
  return new Promise((resolve) => {
    const sent = Date.now();
    http.get({ host: "127.0.0.1", port: 3100, path, agent }, (res) => {
      res.resume();
      res.on("end", () => { console.log(`${label.padEnd(8)} sent at t=${String(sent - t0).padStart(3)} ms, answered after ${String(Date.now() - sent).padStart(3)} ms`); resolve(); });
    });
  });
}
(async () => {
  const slow = get("/slow", "/slow");
  await new Promise((r) => setTimeout(r, 50));
  await Promise.all([get("/fast", "/fast 1"), get("/fast", "/fast 2"), get("/fast", "/fast 3")]);
  await slow;
})();
```

```text
--- server mode: blocking
/slow    sent at t=  0 ms, answered after 516 ms
/fast 1  sent at t= 57 ms, answered after 461 ms
/fast 2  sent at t= 57 ms, answered after 461 ms
/fast 3  sent at t= 57 ms, answered after 461 ms
--- server mode: nonblocking
/fast 1  sent at t= 53 ms, answered after   5 ms
/fast 2  sent at t= 54 ms, answered after   5 ms
/fast 3  sent at t= 54 ms, answered after   5 ms
/slow    sent at t=  0 ms, answered after 508 ms
```

- **Blocking mode**: the `/slow` handler spins the CPU for 500 ms. The three `/fast` requests were sent at $t = 57$ ms but **could not even be read** until the loop was free; each was answered **461 ms** after it was sent, that is at $t = 57 + 461 = 518$ ms, right after the slow handler finished. The fast endpoint became as slow as the slow one.
- **Non-blocking mode**: `/slow` also takes 500 ms from the client's point of view, but it spends them **waiting on a timer**, which costs the thread nothing. The fast requests were answered in **5 ms**.

The difference is not how long the request takes, but **whether the thread is occupied while it takes it**. A database query, an HTTP call to another service and a file read are all "waiting" and are safe. These are **not**:

| Blocking the loop | Why | What to do instead |
|---|---|---|
| Long loops, heavy computation, image processing | CPU-bound work on the main thread | Worker threads (16.4.3), or a separate service |
| `fs.readFileSync`, `execSync`, `pbkdf2Sync` and other `*Sync` functions | The main thread waits for the call | Use the async versions (fine at startup, before serving traffic) |
| `JSON.parse` / `JSON.stringify` on huge documents | CPU-bound, cannot be interrupted | Stream the data, parse in pieces, or use a worker |
| A regular expression with catastrophic backtracking on user input ("ReDoS") | Runtime can grow exponentially with input length | Safe patterns, input length limits |
| Huge synchronous loops over big arrays | Same as any heavy computation | Slice the work (below) |

### Slicing long work

If CPU work cannot be moved off the thread, it can be cut into small pieces with a **yield to the event loop** (`setImmediate`) between pieces, so that timers and I/O can run in between. The same 300 ms of work, in one block and in 60 slices of 5 ms:

```js
// The same 300 ms of CPU work done two ways, while a 10 ms timer tries to keep running.
const spin = (ms) => { const end = performance.now() + ms; while (performance.now() < end) {} };

async function measure(label, work) {
  let last = performance.now(), worst = 0;
  const timer = setInterval(() => { const now = performance.now(); worst = Math.max(worst, now - last); last = now; }, 10);
  const t0 = performance.now();
  await work();
  const total = performance.now() - t0;
  await new Promise((resolve) => setTimeout(resolve, 25));   // give the timer a chance to fire once more, so a delay caused by the work is recorded
  clearInterval(timer);
  console.log(`${label.padEnd(44)} total ${total.toFixed(0).padStart(4)} ms   worst timer delay ${worst.toFixed(0).padStart(4)} ms`);
}

(async () => {
  await measure("one 300 ms block", async () => { await new Promise((r) => setImmediate(r)); spin(300); });

  await measure("60 slices of 5 ms, yielding between slices", async () => {
    for (let i = 0; i < 60; i++) {
      spin(5);                                          // a small piece of the work
      await new Promise((resolve) => setImmediate(resolve));   // let the event loop run other callbacks (timers, I/O), then continue
    }
  });
})();
```

```text
one 300 ms block                             total  300 ms   worst timer delay  300 ms
60 slices of 5 ms, yielding between slices   total  304 ms   worst timer delay   11 ms
```

The total time is the same (about 300 ms), but the worst delay seen by other callbacks drops from **300 ms to 11 ms**. Slicing keeps the loop responsive; it does **not** make the work faster, and it still occupies the single thread. To use another core, use workers (16.4.3).

## 16.2.6 The Event Loop in C and C++

To see that the event loop is not magic, here is a complete one in about 100 lines of C, using Linux's `epoll` system call directly. It has the same four ingredients as libuv's loop: **timers** (`setTimeout`), **immediates** (`setImmediate`), **I/O watchers** (callbacks attached to file descriptors) and the **loop** that cycles through timers, poll and check. On top of it is a small application: a TCP echo server plus a few timers, running on a single thread.

### The three `epoll` system calls

| Call | Purpose |
|---|---|
| `epoll_create1(0)` | Create an epoll instance: a kernel object holding a set of watched descriptors |
| `epoll_ctl(epfd, EPOLL_CTL_ADD, fd, &event)` | Add (or remove, `EPOLL_CTL_DEL`) a descriptor to watch, with the events of interest (`EPOLLIN` = "readable") |
| `epoll_wait(epfd, events, max, timeout_ms)` | **Sleep until** at least one watched descriptor is ready or the timeout passes, then report which are ready |

`epoll_wait` is the one blocking call in the whole loop: it is where the thread sleeps without using CPU. A listening socket is "readable" when a client is waiting to be accepted; a connected socket is "readable" when data has arrived or the peer has closed.

**C** (compile: `gcc -O2 -Wall -Wextra -o miniloop_c miniloop.c -lm`)

```c
/* A miniature event loop in C: timers + immediates + epoll, on ONE thread. Same structure as Node's libuv loop. */
#define _GNU_SOURCE
#include <arpa/inet.h>
#include <fcntl.h>
#include <math.h>
#include <netinet/in.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/epoll.h>
#include <sys/socket.h>
#include <time.h>
#include <unistd.h>

static double now_ms(void) { struct timespec ts; clock_gettime(CLOCK_MONOTONIC, &ts); return ts.tv_sec * 1000.0 + ts.tv_nsec / 1e6; }
static double t0;
#define LOG(...) do { printf("[%6.1f ms] ", now_ms() - t0); printf(__VA_ARGS__); printf("\n"); fflush(stdout); } while (0)

typedef void (*callback)(void *arg);

/* ---- timers: what setTimeout does ---- */
typedef struct { int active; double due; callback cb; void *arg; } Timer;
static Timer timers[16];
static void set_timeout(callback cb, void *arg, double delay_ms) {
  for (int i = 0; i < 16; i++) if (!timers[i].active) { timers[i] = (Timer){1, now_ms() + delay_ms, cb, arg}; return; }
}

/* ---- immediates: what setImmediate does (run once, right after the poll phase) ---- */
typedef struct { callback cb; void *arg; } Immediate;
static Immediate immediates[16];
static int n_immediates;
static void set_immediate(callback cb, void *arg) { immediates[n_immediates++] = (Immediate){cb, arg}; }

/* ---- I/O watchers: "call me when this file descriptor is readable" ---- */
typedef struct { int fd; void (*on_readable)(int fd); } Watcher;
static Watcher watchers[64];
static int n_watchers, epfd;
static void watch(int fd, void (*cb)(int)) {
  struct epoll_event ev = {.events = EPOLLIN, .data.fd = fd};
  epoll_ctl(epfd, EPOLL_CTL_ADD, fd, &ev);
  watchers[n_watchers++] = (Watcher){fd, cb};
}
static void unwatch(int fd) {
  epoll_ctl(epfd, EPOLL_CTL_DEL, fd, NULL);
  for (int i = 0; i < n_watchers; i++) if (watchers[i].fd == fd) { watchers[i] = watchers[--n_watchers]; break; }
}

/* ---- the event loop ---- */
static void run_loop(void) {
  for (;;) {
    /* 1. TIMERS phase: run every timer whose time has come */
    double now = now_ms();
    for (int i = 0; i < 16; i++) if (timers[i].active && timers[i].due <= now) { timers[i].active = 0; timers[i].cb(timers[i].arg); }

    /* 2. decide how long the poll phase may sleep */
    int has_timer = 0; double next_due = 0;
    for (int i = 0; i < 16; i++) if (timers[i].active && (!has_timer || timers[i].due < next_due)) { has_timer = 1; next_due = timers[i].due; }
    if (!has_timer && n_immediates == 0 && n_watchers == 0) break;              /* nothing left that could ever happen: the loop ends */
    int timeout = -1;                                                           /* -1 = sleep until some I/O arrives */
    if (n_immediates > 0) timeout = 0;                                          /* work is waiting: do not sleep */
    else if (has_timer) timeout = (int)ceil(fmax(0.0, next_due - now_ms()));    /* sleep only until the nearest timer */

    /* 3. POLL phase: ask the OS which descriptors are ready (this is where the thread sleeps) */
    struct epoll_event events[16];
    int n = epoll_wait(epfd, events, 16, timeout);
    for (int i = 0; i < n; i++)
      for (int w = 0; w < n_watchers; w++) if (watchers[w].fd == events[i].data.fd) { watchers[w].on_readable(events[i].data.fd); break; }

    /* 4. CHECK phase: run the immediates that were queued before this phase started */
    int count = n_immediates; Immediate batch[16];
    memcpy(batch, immediates, sizeof(Immediate) * count); n_immediates = 0;
    for (int i = 0; i < count; i++) batch[i].cb(batch[i].arg);
  }
}

/* ---- the application: an echo server, plus a few timers ---- */
static int listener, closed_clients;

static void on_client_readable(int fd) {
  char buf[256];
  ssize_t n = read(fd, buf, sizeof buf - 1);
  if (n > 0) {
    if (write(fd, buf, n) < 0) perror("write");                                 /* echo the bytes straight back */
    buf[n] = 0; for (char *p = buf; *p; p++) if (*p == '\n') *p = 0;
    LOG("fd %d sent %zd bytes: \"%s\"  -> echoed back", fd, n, buf);
  } else {
    LOG("fd %d closed by the client", fd);
    unwatch(fd); close(fd);
    if (++closed_clients == 3) { LOG("all 3 clients are done: stop listening"); unwatch(listener); close(listener); }
  }
}
static void on_connection(int fd) {
  int c = accept(fd, NULL, NULL);
  LOG("accepted connection, new fd %d", c);
  watch(c, on_client_readable);
}
static void say(void *arg) { LOG("%s", (const char *)arg); }

int main(int argc, char **argv) {
  int port = argc > 1 ? atoi(argv[1]) : 5555;
  t0 = now_ms();
  epfd = epoll_create1(0);

  listener = socket(AF_INET, SOCK_STREAM, 0);
  int yes = 1; setsockopt(listener, SOL_SOCKET, SO_REUSEADDR, &yes, sizeof yes);
  struct sockaddr_in addr = {.sin_family = AF_INET, .sin_port = htons(port)};
  inet_pton(AF_INET, "127.0.0.1", &addr.sin_addr);
  if (bind(listener, (struct sockaddr *)&addr, sizeof addr) || listen(listener, 16)) { perror("bind/listen"); return 1; }
  watch(listener, on_connection);

  LOG("script start");
  set_timeout(say, "timer: setTimeout 150 ms", 150);
  set_timeout(say, "timer: setTimeout 0 ms", 0);
  set_immediate(say, "immediate: setImmediate");
  LOG("script end; entering the event loop (listening on port %d)", port);
  run_loop();

  FILE *f = fopen("/proc/self/status", "r"); char line[128];
  while (fgets(line, sizeof line, f)) if (!strncmp(line, "Threads:", 8)) LOG("the loop is over. OS threads used by this process: %s", line + 9);
  return 0;
}
```

How it maps to what you know from Node.js:

| In `miniloop.c` | In Node.js / libuv |
|---|---|
| `set_timeout`, the `timers[]` array | `setTimeout` (libuv keeps timers in a min-heap; an array is enough here) |
| `set_immediate`, the `immediates[]` array | `setImmediate`, the check phase |
| `watch(fd, callback)` | A libuv handle (`uv_tcp_t` ...) with a read callback; `net.Server.on("connection")` |
| the `timeout` computed before `epoll_wait` | The poll phase's sleep rule in 16.2.2 |
| the loop ends when no timers, immediates or watchers remain | The process exits when the loop has nothing left to wait for |

A client written in Python opens three connections, sends one message on each in the order C, A, B and reads the echoes:

```python
import socket, sys, time
port = int(sys.argv[1])
def log(m): print(f"client: {m}", flush=True)
a, b, c = (socket.create_connection(("127.0.0.1", port)) for _ in range(3))
log("opened 3 connections A, B, C at the same moment")
time.sleep(0.05); c.sendall(b"message from C\n"); log("C sent its message first")
time.sleep(0.03); a.sendall(b"message from A\n"); log("A sent")
time.sleep(0.03); b.sendall(b"message from B\n"); log("B sent")
for name, s in (("A", a), ("B", b), ("C", c)): log(f"{name} received the echo: {s.recv(100).decode().strip()!r}")
time.sleep(0.2)
for s in (a, b, c): s.close()
log("closed all three")
```

Server output (run with `./miniloop_c 5555`, client with `python3 miniloop_client.py 5555`), then the client's output:

```text
[   0.0 ms] script start
[   0.1 ms] script end; entering the event loop (listening on port 5555)
[   0.1 ms] timer: setTimeout 0 ms
[   0.1 ms] immediate: setImmediate
[ 125.7 ms] accepted connection, new fd 5
[ 125.7 ms] accepted connection, new fd 6
[ 125.7 ms] accepted connection, new fd 7
[ 150.8 ms] timer: setTimeout 150 ms
[ 176.1 ms] fd 7 sent 15 bytes: "message from C"  -> echoed back
[ 206.6 ms] fd 5 sent 15 bytes: "message from A"  -> echoed back
[ 237.1 ms] fd 6 sent 15 bytes: "message from B"  -> echoed back
[ 437.6 ms] fd 5 closed by the client
[ 437.7 ms] fd 6 closed by the client
[ 437.7 ms] fd 7 closed by the client
[ 437.7 ms] all 3 clients are done: stop listening
[ 437.8 ms] the loop is over. OS threads used by this process: 1
```

```text
client: opened 3 connections A, B, C at the same moment
client: C sent its message first
client: A sent
client: B sent
client: A received the echo: 'message from A'
client: B received the echo: 'message from B'
client: C received the echo: 'message from C'
client: closed all three
```

What the output shows:

- **Order of the first iteration**: the script ran to the end (`script end`), then the loop's first timers phase ran the 0 ms timer, and the check phase ran the immediate. The 150 ms timer waits.
- **Sleeping costs nothing**: between 0.1 ms and about 125 ms nothing happened, and the thread was inside `epoll_wait` (the loop computed a timeout of 150 ms, the nearest timer, and slept).
- **One wake-up, three connections**: all three connections were accepted at the same instant, in the same loop iteration, by the same thread.
- **The 150 ms timer fired on time** (at 150.8 ms), between the accepts and the first message: timers and I/O share one thread without any locks.
- **Messages were handled in arrival order** (C, A, B) with 30 ms between them, one callback at a time.
- **The last line**: the whole process used **1 OS thread** to serve all of this.

**C++** (compile: `g++ -std=c++17 -O2 -Wall -Wextra -o miniloop_cpp miniloop.cpp`). The same loop as a class: callbacks are `std::function` objects, so handlers can be **closures** that capture the loop and the application state, exactly like JavaScript callbacks.

```cpp
// The same miniature event loop in C++17: timers + immediates + epoll, on ONE thread.
#include <arpa/inet.h>
#include <sys/epoll.h>
#include <sys/socket.h>
#include <unistd.h>

#include <algorithm>
#include <chrono>
#include <cmath>
#include <cstdio>
#include <cstdlib>
#include <cstring>
#include <fstream>
#include <functional>
#include <map>
#include <string>
#include <vector>

using Clock = std::chrono::steady_clock;
using Callback = std::function<void()>;

static const auto t0 = Clock::now();
static double elapsed_ms() { return std::chrono::duration<double, std::milli>(Clock::now() - t0).count(); }
#define LOG(...) do { std::printf("[%6.1f ms] ", elapsed_ms()); std::printf(__VA_ARGS__); std::printf("\n"); std::fflush(stdout); } while (0)

class EventLoop {
  struct Timer { double due; Callback cb; };
  std::vector<Timer> timers_;                        // setTimeout
  std::vector<Callback> immediates_;                 // setImmediate
  std::map<int, std::function<void(int)>> watchers_; // file descriptor -> "readable" handler
  int epfd_ = epoll_create1(0);

 public:
  void set_timeout(Callback cb, double delay_ms) { timers_.push_back({elapsed_ms() + delay_ms, std::move(cb)}); }
  void set_immediate(Callback cb) { immediates_.push_back(std::move(cb)); }
  void watch(int fd, std::function<void(int)> on_readable) {
    epoll_event ev{}; ev.events = EPOLLIN; ev.data.fd = fd;
    epoll_ctl(epfd_, EPOLL_CTL_ADD, fd, &ev);
    watchers_[fd] = std::move(on_readable);
  }
  void unwatch(int fd) { epoll_ctl(epfd_, EPOLL_CTL_DEL, fd, nullptr); watchers_.erase(fd); }

  void run() {
    for (;;) {
      // 1. TIMERS phase: run every timer whose time has come
      double now = elapsed_ms();
      std::vector<Timer> due, later;
      for (auto &t : timers_) (t.due <= now ? due : later).push_back(std::move(t));
      timers_ = std::move(later);
      for (auto &t : due) t.cb();

      // 2. decide how long the poll phase may sleep
      if (timers_.empty() && immediates_.empty() && watchers_.empty()) break;       // nothing left that could ever happen
      int timeout = -1;                                                             // -1 = sleep until some I/O arrives
      if (!immediates_.empty()) timeout = 0;                                        // work is waiting: do not sleep
      else if (!timers_.empty()) {
        double next = std::min_element(timers_.begin(), timers_.end(), [](auto &a, auto &b) { return a.due < b.due; })->due;
        timeout = (int)std::ceil(std::max(0.0, next - elapsed_ms()));               // sleep only until the nearest timer
      }

      // 3. POLL phase: ask the OS which descriptors are ready (this is where the thread sleeps)
      epoll_event events[16];
      int n = epoll_wait(epfd_, events, 16, timeout);
      for (int i = 0; i < n; i++) {
        auto it = watchers_.find(events[i].data.fd);
        if (it != watchers_.end()) { auto handler = it->second; handler(events[i].data.fd); }
      }

      // 4. CHECK phase: run the immediates that were queued before this phase started
      std::vector<Callback> batch; batch.swap(immediates_);
      for (auto &cb : batch) cb();
    }
  }
};

int main(int argc, char **argv) {
  int port = argc > 1 ? std::atoi(argv[1]) : 5555;
  EventLoop loop;

  int listener = socket(AF_INET, SOCK_STREAM, 0);
  int yes = 1; setsockopt(listener, SOL_SOCKET, SO_REUSEADDR, &yes, sizeof yes);
  sockaddr_in addr{}; addr.sin_family = AF_INET; addr.sin_port = htons(port); inet_pton(AF_INET, "127.0.0.1", &addr.sin_addr);
  if (bind(listener, (sockaddr *)&addr, sizeof addr) || listen(listener, 16)) { std::perror("bind/listen"); return 1; }

  int closed_clients = 0;
  loop.watch(listener, [&](int fd) {
    int c = accept(fd, nullptr, nullptr);
    LOG("accepted connection, new fd %d", c);
    loop.watch(c, [&](int client) {                  // the handler is a closure: it can use loop and closed_clients
      char buf[256];
      ssize_t n = read(client, buf, sizeof buf - 1);
      if (n > 0) {
        if (write(client, buf, n) < 0) std::perror("write");   // echo the bytes straight back
        std::string text(buf, n); text.erase(std::remove(text.begin(), text.end(), '\n'), text.end());
        LOG("fd %d sent %zd bytes: \"%s\"  -> echoed back", client, n, text.c_str());
      } else {
        LOG("fd %d closed by the client", client);
        loop.unwatch(client); close(client);
        if (++closed_clients == 3) { LOG("all 3 clients are done: stop listening"); loop.unwatch(listener); close(listener); }
      }
    });
  });

  LOG("script start");
  loop.set_timeout([] { LOG("timer: setTimeout 150 ms"); }, 150);
  loop.set_timeout([] { LOG("timer: setTimeout 0 ms"); }, 0);
  loop.set_immediate([] { LOG("immediate: setImmediate"); });
  LOG("script end; entering the event loop (listening on port %d)", port);
  loop.run();

  std::ifstream status("/proc/self/status"); std::string line;
  while (std::getline(status, line)) if (line.rfind("Threads:", 0) == 0) LOG("the loop is over. OS threads used by this process: %s", line.substr(9).c_str());
}
```

Running it against the same client produces the same sequence of events (the client output is byte-identical; only the millisecond timestamps differ from run to run):

```text
[   0.0 ms] script start
[   0.1 ms] script end; entering the event loop (listening on port 5556)
[   0.1 ms] timer: setTimeout 0 ms
[   0.1 ms] immediate: setImmediate
[ 122.1 ms] accepted connection, new fd 5
[ 122.2 ms] accepted connection, new fd 6
[ 122.2 ms] accepted connection, new fd 7
[ 150.3 ms] timer: setTimeout 150 ms
[ 172.5 ms] fd 7 sent 15 bytes: "message from C"  -> echoed back
[ 202.9 ms] fd 5 sent 15 bytes: "message from A"  -> echoed back
[ 233.3 ms] fd 6 sent 15 bytes: "message from B"  -> echoed back
[ 434.0 ms] fd 5 closed by the client
[ 434.1 ms] fd 6 closed by the client
[ 434.1 ms] fd 7 closed by the client
[ 434.1 ms] all 3 clients are done: stop listening
[ 434.3 ms] the loop is over. OS threads used by this process: 1
```

What libuv adds to this skeleton: portability (`kqueue`, IOCP, and others instead of `epoll`), the **thread pool** with its completion notifications, handles for TCP, UDP, pipes, child processes, file system watching and signals, a timer heap, write queues, and years of edge-case handling. The structure is the one above.

## 16.2.7 The Same Idea in Python and C#

Other languages have the same single-threaded, loop-based model for I/O:

**Python (`asyncio`)**: the loop is `asyncio.run`; `async def` functions are coroutines, `await` suspends one coroutine and lets the loop run others, `asyncio.gather` is `Promise.all`. A blocking call (`time.sleep`) blocks the whole loop exactly as a long synchronous loop does in Node.js, and `asyncio.to_thread` moves a blocking call to a thread.

```python
import asyncio, time

async def fetch(name, seconds):
    await asyncio.sleep(seconds)               # like `await sleep(ms)` in Node: suspends THIS coroutine, the loop runs others
    return name

async def main():
    loop = asyncio.get_running_loop()

    print("1. ordering of the first loop iteration")
    print("   start (synchronous)")
    loop.call_later(0, print, "   call_later(0)         (a timer that is already due)")
    loop.call_soon(print, "   call_soon             (queued to run on the next pass of the loop)")
    async def task_body():
        print("   task body runs when the main coroutine first awaits")
    task = asyncio.create_task(task_body())
    print("   end of the synchronous part")
    await task                                   # suspends main: now the loop runs the queued callbacks and the task

    print("2. three independent 100 ms operations")
    t = time.perf_counter()
    await fetch("a", 0.1); await fetch("b", 0.1); await fetch("c", 0.1)
    print(f"   one after another: {(time.perf_counter() - t) * 1000:.0f} ms")
    t = time.perf_counter()
    await asyncio.gather(fetch("a", 0.1), fetch("b", 0.1), fetch("c", 0.1))
    print(f"   asyncio.gather   : {(time.perf_counter() - t) * 1000:.0f} ms")

    async def ticker(counter):
        while True:
            await asyncio.sleep(0.01); counter[0] += 1

    print("3. blocking the loop (a 10 ms ticker counts how often the loop gets to run it during 300 ms of waiting)")
    for label, wait in (("time.sleep(0.3)         blocks the whole loop", lambda: asyncio.sleep(0)),
                        ("await asyncio.sleep(0.3) lets the loop run    ", lambda: asyncio.sleep(0.3)),
                        ("await to_thread(sleep)   blocking call in a thread", lambda: asyncio.to_thread(time.sleep, 0.3))):
        counter = [0]; tk = asyncio.create_task(ticker(counter)); await asyncio.sleep(0)
        if label.startswith("time.sleep"): time.sleep(0.3)         # the blocking call: nothing else can run meanwhile
        else: await wait()
        await asyncio.sleep(0.001); tk.cancel()
        print(f"   {label}: ticker fired {counter[0]:2d} times")

asyncio.run(main())
```

```text
1. ordering of the first loop iteration
   start (synchronous)
   end of the synchronous part
   call_soon             (queued to run on the next pass of the loop)
   task body runs when the main coroutine first awaits
   call_later(0)         (a timer that is already due)
2. three independent 100 ms operations
   one after another: 301 ms
   asyncio.gather   : 101 ms
3. blocking the loop (a 10 ms ticker counts how often the loop gets to run it during 300 ms of waiting)
   time.sleep(0.3)         blocks the whole loop: ticker fired  1 times
   await asyncio.sleep(0.3) lets the loop run    : ticker fired 29 times
   await to_thread(sleep)   blocking call in a thread: ticker fired 29 times
```

- `time.sleep(0.3)` froze the loop: the 10 ms ticker ran **once** in 300 ms. `await asyncio.sleep(0.3)` suspended only its own coroutine: the ticker ran **29** times. This is the same experiment as 16.2.4, and the same result.
- One by one: 301 ms; with `gather`: 100 ms (the same arithmetic as 16.3.4).

**C# (`async`/`await`, illustrative, not run)**: the same keywords in the same roles. One important difference: in C#, the continuation after an `await` runs, by default, **on a thread-pool thread** (there is no single event-loop thread unless the application has a synchronization context, as UI applications do). So C# code can run on several threads, and shared data needs locks; JavaScript code never does between `await` points.

```csharp
using System;
using System.Diagnostics;
using System.Threading.Tasks;

class Program
{
    static async Task<string> Fetch(string name, int ms)
    {
        await Task.Delay(ms);                    // suspends this method; no thread is blocked while waiting
        return name;
    }

    static async Task Main()
    {
        var sw = Stopwatch.StartNew();
        await Fetch("a", 100); await Fetch("b", 100); await Fetch("c", 100);
        Console.WriteLine($"one after another: {sw.ElapsedMilliseconds} ms");        // about 300

        sw.Restart();
        await Task.WhenAll(Fetch("a", 100), Fetch("b", 100), Fetch("c", 100));
        Console.WriteLine($"Task.WhenAll     : {sw.ElapsedMilliseconds} ms");        // about 100

        // CPU-bound work is moved to the thread pool explicitly:
        long primes = await Task.Run(() => CountPrimes(3_000_000));
        Console.WriteLine($"primes below 3,000,000: {primes}");
    }

    static long CountPrimes(int limit)
    {
        long count = 0;
        for (int n = 2; n < limit; n++)
        {
            bool prime = true;
            for (long d = 2; d * d <= n; d++) if (n % d == 0) { prime = false; break; }
            if (prime) count++;
        }
        return count;
    }
}
```

---

# 16.3 Asynchronous Programming

## 16.3.1 The Problem Asynchrony Solves

A request handler often has to **wait**: for a database, for another service, for a file. If the code simply waited (like a normal function call), the single thread would be stuck. So in Node.js every operation that waits is **asynchronous**: the call returns immediately, and the result is delivered **later**, to code that you provide. The language offers three ways to provide that code, which are three generations of the same idea: **callbacks**, **promises** and **`async`/`await`**. The program below does the same two dependent steps ("get the user, then get that user's orders") in all three styles, so the differences can be compared directly.

```js
const fs = require("fs");
const { promisify } = require("util");

const sleep = (ms, value) => new Promise((resolve) => setTimeout(resolve, ms, value));
const t0 = Date.now();
const at = () => `t=${String(Date.now() - t0).padStart(4)} ms`;

// --- 1. callback style: error-first callbacks, and the nesting ("callback hell") when steps depend on each other
function getUserCb(id, cb) { setTimeout(() => (id < 0 ? cb(new Error("no such user")) : cb(null, { id, name: "user" + id })), 100); }
function getOrdersCb(user, cb) { setTimeout(() => cb(null, [user.name + "-order-1", user.name + "-order-2"]), 100); }

// --- 2. the same two steps with promises, then with async/await
const getUser = promisify(getUserCb);               // wraps an error-first callback function into one that returns a promise
const getOrders = promisify(getOrdersCb);

async function main() {
  console.log(`${at()}  1. callbacks`);
  await new Promise((done) => {
    getUserCb(7, (err, user) => {
      if (err) return console.log("   error:", err.message), done();
      getOrdersCb(user, (err2, orders) => {
        if (err2) return console.log("   error:", err2.message), done();
        console.log(`${at()}     callbacks result:`, orders);
        done();
      });
    });
  });

  console.log(`${at()}  2. promise chain`);
  await getUser(7).then(getOrders).then((orders) => console.log(`${at()}     promise result:`, orders));

  console.log(`${at()}  3. async/await (reads like synchronous code; the thread is NOT blocked while waiting)`);
  let ticks = 0;
  const ticker = setInterval(() => ticks++, 10);   // a 10 ms timer that keeps firing while the function above is suspended in `await`
  const orders = await getOrders(await getUser(7));
  clearInterval(ticker);
  console.log(`${at()}     async/await result:`, orders, `(a 10 ms timer fired ${ticks} times meanwhile)`);

  console.log(`\n--- sequential await vs concurrent promises: three independent 100 ms operations`);
  let s = Date.now();
  await sleep(100); await sleep(100); await sleep(100);
  console.log(`  await one after another : ${Date.now() - s} ms`);
  s = Date.now();
  await Promise.all([sleep(100), sleep(100), sleep(100)]);
  console.log(`  Promise.all             : ${Date.now() - s} ms`);

  console.log(`\n--- error handling`);
  try { await getUser(-1); } catch (e) { console.log("  try/catch around await caught:", e.message); }
  const results = await Promise.allSettled([sleep(10, "ok"), getUser(-1), sleep(20, "also ok")]);
  console.log("  Promise.allSettled:", results.map((r) => r.status + (r.reason ? `(${r.reason.message})` : `(${r.value})`)).join(", "));
  try { await Promise.all([sleep(50, "slow"), Promise.reject(new Error("fast failure"))]); } catch (e) { console.log("  Promise.all rejects as soon as ONE rejects:", e.message); }
  console.log("  Promise.race:", await Promise.race([sleep(50, "slow"), sleep(10, "fast")]));

  console.log(`\n--- a promise runs its executor immediately, and its result is delivered later (as a microtask)`);
  const p = new Promise((resolve) => { console.log("  executor runs synchronously"); resolve(42); });
  p.then((v) => console.log("  .then runs later, value =", v));
  console.log("  code after creating the promise runs first");
  await p;
}
main();
```

```text
t=   0 ms  1. callbacks
t= 204 ms     callbacks result: [ 'user7-order-1', 'user7-order-2' ]
t= 205 ms  2. promise chain
t= 406 ms     promise result: [ 'user7-order-1', 'user7-order-2' ]
t= 406 ms  3. async/await (reads like synchronous code; the thread is NOT blocked while waiting)
t= 607 ms     async/await result: [ 'user7-order-1', 'user7-order-2' ] (a 10 ms timer fired 19 times meanwhile)

--- sequential await vs concurrent promises: three independent 100 ms operations
  await one after another : 302 ms
  Promise.all             : 100 ms

--- error handling
  try/catch around await caught: no such user
  Promise.allSettled: fulfilled(ok), rejected(no such user), fulfilled(also ok)
  Promise.all rejects as soon as ONE rejects: fast failure
  Promise.race: fast

--- a promise runs its executor immediately, and its result is delivered later (as a microtask)
  executor runs synchronously
  code after creating the promise runs first
  .then runs later, value = 42
```

## 16.3.2 Callbacks

A **callback** is a function passed to an operation, to be called when the operation finishes. Node.js uses one convention everywhere, the **error-first callback**: the first argument is an error (or `null`), the rest are results.

```js
fs.readFile("config.json", (err, data) => {
  if (err) return handleError(err);   // always check err first
  use(data);
});
```

Problems, all visible in section 1 of the program above:

- **Nesting.** Each dependent step goes one level deeper ("callback hell" or the "pyramid of doom"); with five dependent steps the code drifts to the right and becomes hard to follow.
- **Error handling is manual and repeated** at every level: `try`/`catch` cannot catch an error thrown inside a callback that runs *later*, because by then the `try` block has already exited and its stack frame is gone.
- **Inversion of control.** You hand your continuation to someone else's code; you must trust it to call back exactly once, and either always asynchronously or always synchronously.

Callbacks are still the base mechanism (the built-in APIs are callbacks underneath), and `util.promisify` (used above) wraps an error-first callback function into a function that returns a promise.

## 16.3.3 Promises

A **promise** is an object that represents a **value that will exist later**. It is in exactly one of three states and can change state only once:

```text
              ┌──────────────► fulfilled (has a value)
   pending ───┤
              └──────────────► rejected  (has a reason, usually an Error)
```

```js
const p = new Promise((resolve, reject) => { /* start work; call resolve(value) or reject(error) */ });
p.then((value) => ...)      // runs when fulfilled
 .catch((error) => ...)     // runs when rejected
 .finally(() => ...);       // runs either way
```

Facts that explain the output above:

- The function passed to `new Promise` (the **executor**) runs **immediately and synchronously**. Only the `.then` callbacks are delayed: they run as **microtasks**, after the current code finishes (the last block of the output: "executor runs synchronously", "code after creating the promise runs first", then ".then runs later").
- `.then` returns a **new promise**, which is what makes a chain: if the callback returns a value, the next promise is fulfilled with it; if it returns a promise, the chain waits for it; if it throws, the next promise is rejected. That is why one `.catch` at the end handles an error from any step above it.

**Combinators** (shown in the "error handling" part of the output) combine several promises:

| Function | Result | Rejects when |
|---|---|---|
| `Promise.all([...])` | Array of all values, in input order | **Any** one rejects (immediately; the others keep running but their results are ignored) |
| `Promise.allSettled([...])` | Array of `{status, value/reason}` for every promise | Never |
| `Promise.race([...])` | The first promise to **settle** (value or error) | The first one to settle is a rejection |
| `Promise.any([...])` | The first to **fulfill** | All reject |

### Unhandled rejections

A rejected promise that nobody handles is a bug that would otherwise be silent. Since Node.js 15, such a rejection **terminates the process** with exit code 1 by default:

```js
// What does Node do with a rejected promise that nobody handles?
process.on("exit", (code) => console.log(`process exits with code ${code}`));
setTimeout(() => console.log("timer scheduled before the rejection: never runs, the process is already dead"), 100);
Promise.reject(new Error("nobody catches this"));
```

```text
process exits with code 1
```

(Node.js also printed the `Error: nobody catches this` stack trace on standard error.) The timer scheduled 100 ms later never ran. In a server this means **one forgotten `.catch` can take down every connection of the process**. Handle errors on every promise chain (or use `try`/`catch` with `await`), and treat a `process.on("unhandledRejection")` handler as a place to log and shut down cleanly, not as a way to keep going.

## 16.3.4 `async` / `await`

`async`/`await` is **syntax on top of promises**, written to look like sequential code:

```js
async function showOrders(id) {
  const user = await getUser(id);        // suspends THIS function until the promise settles
  const orders = await getOrders(user);
  return orders;                         // an async function always returns a promise
}
```

- An `async` function **always returns a promise**: its `return` value fulfils it, an exception rejects it.
- `await promise` **suspends the function, not the thread**. The function's local state is saved, the call stack unwinds, and the event loop runs other callbacks. When the promise settles, the rest of the function is scheduled as a **microtask** and continues from the `await`. Section 3 of the output shows it: a 10 ms timer fired **19 times** in the 200 ms during which `showOrders`-style code was "waiting".
- A rejected promise becomes a thrown exception at the `await`, so ordinary `try`/`catch` works (section "error handling", first line).

### The most common mistake: awaiting in sequence what could run concurrently

Three independent 100 ms operations, from the output:

| Code | Time |
|---|---|
| `await a(); await b(); await c();` | **302 ms** |
| `await Promise.all([a(), b(), c()])` | **101 ms** |

If the operations take $t_1, \dots, t_n$:

$$T_{\text{sequential}} = \sum_{i=1}^{n} t_i \qquad\qquad T_{\text{concurrent}} = \max_i\, t_i$$

Use sequential `await` only when step $i+1$ **needs the result** of step $i$. Independent calls (three database queries for one page, calls to three services) should start together and be awaited together.

### Concurrency with a limit

Starting **everything** at once is also wrong when there are thousands of items: 10,000 simultaneous database queries exhaust the database's connection limit, and 10,000 simultaneous HTTP requests exhaust sockets and the other side. The standard pattern is a **concurrency limit**: $k$ "lanes", each taking the next item when it finishes the previous one:

```js
const sleep = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

// Run fn(item) for every item, but never more than `limit` at the same time.
async function mapLimit(items, limit, fn) {
  const results = new Array(items.length);
  let next = 0;
  async function lane() {                              // one "lane" takes the next item whenever it is free
    while (next < items.length) { const i = next++; results[i] = await fn(items[i]); }
  }
  await Promise.all(Array.from({ length: Math.min(limit, items.length) }, lane));
  return results;
}

(async () => {
  const items = Array.from({ length: 20 }, (_, i) => i);
  for (const limit of [1, 5, 20]) {
    let running = 0, peak = 0;
    const t0 = Date.now();
    await mapLimit(items, limit, async () => { peak = Math.max(peak, ++running); await sleep(50); running--; });
    console.log(`20 tasks of 50 ms, limit ${String(limit).padStart(2)}: took ${String(Date.now() - t0).padStart(4)} ms, at most ${peak} running at once   (ceil(20/${limit}) x 50 = ${Math.ceil(20 / limit) * 50} ms)`);
  }
})();
```

```text
20 tasks of 50 ms, limit  1: took 1008 ms, at most 1 running at once   (ceil(20/1) x 50 = 1000 ms)
20 tasks of 50 ms, limit  5: took  201 ms, at most 5 running at once   (ceil(20/5) x 50 = 200 ms)
20 tasks of 50 ms, limit 20: took   50 ms, at most 20 running at once   (ceil(20/20) x 50 = 50 ms)
```

For $n$ tasks of equal duration $t$ and limit $k$:

$$T \approx \left\lceil \frac{n}{k} \right\rceil t$$

and the measured times match the formula: 1008 ms vs 1000, 201 ms vs 200, 50 ms vs 50. The choice of $k$ is the throttle between speed and the load you put on the thing you are calling.

Two more details:

- `for (const x of items) await f(x)` is sequential ($k = 1$). `items.forEach(async x => await f(x))` is **not** awaited at all (`forEach` ignores the returned promises), a frequent bug.
- **Top-level `await`** is available inside ES modules (`.mjs` files, or `"type": "module"`), not in CommonJS.

## 16.3.5 EventEmitter

Many Node.js objects (servers, sockets, streams, child processes) report what happens to them through **events**. They all inherit from `EventEmitter` (module `events`), an implementation of the **Observer pattern** (doc 10):

- `emitter.on(name, listener)`: register a listener.
- `emitter.once(name, listener)`: register a listener that removes itself after its first call.
- `emitter.emit(name, ...args)`: call every listener of that event with these arguments.
- `emitter.off(name, listener)`: remove a listener.

```js
const EventEmitter = require("events");

class OrderService extends EventEmitter {
  place(id) {
    console.log(`  place(${id}) starts`);
    this.emit("placed", id);                       // listeners run NOW, synchronously, in the order they were added
    console.log(`  place(${id}) ends (after every listener returned)`);
  }
}

const orders = new OrderService();
orders.on("placed", (id) => console.log(`    listener 1: send e-mail for order ${id}`));
orders.on("placed", (id) => console.log(`    listener 2: update inventory for order ${id}`));
orders.once("placed", (id) => console.log(`    once-listener: first order only (${id})`));

console.log("1. emit is synchronous:");
orders.place(1);
orders.place(2);
console.log("   listeners now:", orders.listenerCount("placed"), "(the once-listener removed itself)");

console.log("\n2. emitting 'error' with no listener throws:");
try { orders.emit("error", new Error("payment gateway down")); } catch (e) { console.log("   thrown to the caller of emit():", e.message); }
orders.on("error", (e) => console.log("   handled by an 'error' listener:", e.message));
orders.emit("error", new Error("payment gateway down"));

console.log("\n3. a throwing listener stops the later listeners and propagates to emit()'s caller:");
const bad = new EventEmitter();
bad.on("x", () => { throw new Error("listener 1 failed"); });
bad.on("x", () => console.log("   listener 2 (never runs)"));
try { bad.emit("x"); } catch (e) { console.log("   emit threw:", e.message); }

console.log("\n4. adding more than 10 listeners to one event warns about a probable leak:");
const leaky = new EventEmitter();
for (let i = 0; i < 11; i++) leaky.on("tick", () => {});
console.log("   listeners:", leaky.listenerCount("tick"), " getMaxListeners():", leaky.getMaxListeners());

console.log("\n5. listeners are called with `this` = the emitter, but an arrow function has no own `this`:");
const e2 = new EventEmitter();
e2.on("a", function () { console.log("   function listener, this === emitter:", this === e2); });
e2.on("a", () => console.log("   arrow listener,    this === emitter:", this === e2, "(an arrow function keeps the `this` of the code around it)"));
e2.emit("a");
```

```text
1. emit is synchronous:
  place(1) starts
    listener 1: send e-mail for order 1
    listener 2: update inventory for order 1
    once-listener: first order only (1)
  place(1) ends (after every listener returned)
  place(2) starts
    listener 1: send e-mail for order 2
    listener 2: update inventory for order 2
  place(2) ends (after every listener returned)
   listeners now: 2 (the once-listener removed itself)

2. emitting 'error' with no listener throws:
   thrown to the caller of emit(): payment gateway down
   handled by an 'error' listener: payment gateway down

3. a throwing listener stops the later listeners and propagates to emit()'s caller:
   emit threw: listener 1 failed

4. adding more than 10 listeners to one event warns about a probable leak:
   listeners: 11  getMaxListeners(): 10

5. listeners are called with `this` = the emitter, but an arrow function has no own `this`:
   function listener, this === emitter: true
   arrow listener,    this === emitter: false (an arrow function keeps the `this` of the code around it)
(node:27741) MaxListenersExceededWarning: Possible EventEmitter memory leak detected. 11 tick listeners added to [EventEmitter]. MaxListeners is 10. Use emitter.setMaxListeners() to increase limit
(Use `node --trace-warnings ...` to show where the warning was created)
```

The five behaviors that matter:

1. **`emit` is synchronous.** All listeners run, in registration order, **before `emit` returns**. Events are not queued for later. (A listener that needs to do slow work should start an asynchronous operation and return.)
2. **The `error` event is special.** Emitting `error` with **no listener throws** the error to the caller of `emit` (and, if nothing catches it, crashes the process). Every emitter that can fail (sockets, streams, child processes) needs an `error` listener.
3. **A throwing listener** stops the remaining listeners and propagates out of `emit`.
4. **Listener leak warning**: more than 10 listeners on one event is *probably* a bug (for example adding a listener inside a request handler and never removing it). Node.js prints `MaxListenersExceededWarning` (shown last in the output, on standard error, because warnings are emitted asynchronously). Fix the leak; raise the limit with `setMaxListeners` only when many listeners are intended.
5. **`this`** inside a normal function listener is the emitter; an arrow function keeps the `this` of the surrounding code.

## 16.3.6 Buffers

JavaScript strings are text, but networks and files carry **bytes**. A **`Buffer`** is Node.js's fixed-size block of raw bytes. It is a subclass of `Uint8Array`, allocated **outside V8's garbage-collected heap**, which is why it can be handed to the kernel for reading and writing without copying through the JavaScript heap.

```js
const { StringDecoder } = require("string_decoder");

console.log("1. A string is characters; a Buffer is bytes");
const text = "héllo €😀";
const buf = Buffer.from(text, "utf8");
console.log("   text.length              :", text.length, "(UTF-16 code units; the emoji counts as 2)");
console.log("   Buffer.byteLength(text)  :", Buffer.byteLength(text), "(bytes in UTF-8: é=2, €=3, 😀=4)");
console.log("   buf                      :", buf);
console.log("   buf.toString('hex')      :", buf.toString("hex"));
console.log("   buf.toString('base64')   :", buf.toString("base64"));
console.log("   buf.toString('utf8')     :", buf.toString("utf8"));

console.log("\n2. A Buffer is a fixed-size block of memory (it cannot grow); it is a Uint8Array");
const b = Buffer.alloc(8);                                    // zero-filled
console.log("   Buffer.alloc(8)          :", b, " instanceof Uint8Array:", b instanceof Uint8Array);
b.writeUInt32BE(0x01020304, 0);                               // big-endian: most significant byte first
b.writeUInt32LE(0x01020304, 4);                               // little-endian: least significant byte first
console.log("   after writing 0x01020304 as BE then LE:", b, " (bytes 01 02 03 04 | 04 03 02 01)");
console.log("   readUInt16BE(0) / readUInt16LE(0)     :", b.readUInt16BE(0), "/", b.readUInt16LE(0), " (0x0102 = 258 / 0x0201 = 513)");

console.log("\n3. subarray() does NOT copy: it is a view of the same memory");
const whole = Buffer.from("abcdef");
const view = whole.subarray(1, 4);
view[0] = 0x5a;                                               // 'Z'
console.log("   view.toString()  :", view.toString(), "   whole.toString():", whole.toString(), "(changing the view changed the original)");
const copy = Buffer.from(whole);                              // Buffer.from(buffer) copies
copy[0] = 0x51;
console.log("   copy changed to  :", copy.toString(), "   whole unchanged:", whole.toString());

console.log("\n4. Splitting a multi-byte character across chunks corrupts it, unless a StringDecoder is used");
const euro = Buffer.from("€");                                 // 3 bytes: e2 82 ac
const part1 = euro.subarray(0, 2), part2 = euro.subarray(2);
console.log("   chunk 1 + chunk 2 decoded separately :", JSON.stringify(part1.toString() + part2.toString()));
const dec = new StringDecoder("utf8");
console.log("   decoded with StringDecoder           :", JSON.stringify(dec.write(part1) + dec.write(part2)));

console.log("\n5. Encoding size: base64 turns every 3 bytes into 4 characters");
const raw = Buffer.alloc(300, 7);
console.log(`   ${raw.length} bytes -> ${raw.toString("base64").length} base64 characters (4 * ceil(300 / 3) = ${4 * Math.ceil(300 / 3)})`);

console.log("\n6. Buffer.concat and Buffer.compare");
const joined = Buffer.concat([Buffer.from("he"), Buffer.from("llo")]);
console.log("   concat:", joined.toString(), "  equals 'hello':", joined.equals(Buffer.from("hello")), "  compare('a','b'):", Buffer.compare(Buffer.from("a"), Buffer.from("b")));
```

```text
1. A string is characters; a Buffer is bytes
   text.length              : 9 (UTF-16 code units; the emoji counts as 2)
   Buffer.byteLength(text)  : 14 (bytes in UTF-8: é=2, €=3, 😀=4)
   buf                      : <Buffer 68 c3 a9 6c 6c 6f 20 e2 82 ac f0 9f 98 80>
   buf.toString('hex')      : 68c3a96c6c6f20e282acf09f9880
   buf.toString('base64')   : aMOpbGxvIOKCrPCfmIA=
   buf.toString('utf8')     : héllo €😀

2. A Buffer is a fixed-size block of memory (it cannot grow); it is a Uint8Array
   Buffer.alloc(8)          : <Buffer 00 00 00 00 00 00 00 00>  instanceof Uint8Array: true
   after writing 0x01020304 as BE then LE: <Buffer 01 02 03 04 04 03 02 01>  (bytes 01 02 03 04 | 04 03 02 01)
   readUInt16BE(0) / readUInt16LE(0)     : 258 / 513  (0x0102 = 258 / 0x0201 = 513)

3. subarray() does NOT copy: it is a view of the same memory
   view.toString()  : Zcd    whole.toString(): aZcdef (changing the view changed the original)
   copy changed to  : QZcdef    whole unchanged: aZcdef

4. Splitting a multi-byte character across chunks corrupts it, unless a StringDecoder is used
   chunk 1 + chunk 2 decoded separately : "��"
   decoded with StringDecoder           : "€"

5. Encoding size: base64 turns every 3 bytes into 4 characters
   300 bytes -> 400 base64 characters (4 * ceil(300 / 3) = 400)

6. Buffer.concat and Buffer.compare
   concat: hello   equals 'hello': true   compare('a','b'): -1
```

What each section demonstrates:

1. **Characters vs bytes.** `"héllo €😀"` is 9 UTF-16 code units but **14 bytes** in UTF-8, because UTF-8 uses 1 byte for ASCII, 2 for `é`, 3 for `€`, 4 for the emoji. `Content-Length` (doc 06) counts bytes, so use `Buffer.byteLength(text)`, never `text.length`. The same bytes can be written as text in different **encodings** (`utf8`, `hex`, `base64`).
2. **Fixed size, and byte order.** A `Buffer` cannot grow. A 32-bit number occupies 4 bytes, and the order matters: **big-endian** (most significant byte first, the "network byte order" used in protocol headers, docs 04 and 05) stores `0x01020304` as `01 02 03 04`; **little-endian** (most CPUs) stores `04 03 02 01`. Reading the same two bytes as 16-bit big- or little-endian gives $258 = 1 \cdot 256 + 2$ or $513 = 2 \cdot 256 + 1$.
3. **`subarray` shares memory.** Changing the view changed the original. `Buffer.from(buffer)` makes a copy. (`Buffer.slice` is the older name for `subarray`; it also shares.) Use shared views for speed, copies when the data must be independent.
4. **Chunk boundaries and multi-byte characters.** A network read can end in the middle of a character. Decoding each chunk separately produced two replacement characters instead of `€`. A **`StringDecoder`** keeps the incomplete bytes until the rest arrive. (Streams do this for you when you set an encoding.)
5. **Encoding size.** Base64 maps every 3 bytes to 4 characters, so the encoded size is $4 \lceil n/3 \rceil$: 300 bytes become 400 characters, an overhead of one third.
6. **Joining and comparing.** `Buffer.concat` copies several buffers into one.

Two safety notes: **`Buffer.alloc(n)` is zero-filled; `Buffer.allocUnsafe(n)` is not** (it can contain old memory contents, so use it only when every byte will be overwritten before use), and never build one with the long-deprecated `new Buffer(n)`.

## 16.3.7 Streams

A **stream** processes data **piece by piece** (in **chunks**) instead of all at once. Reading a file, receiving an HTTP request body, compressing, encrypting: all are streams. Why it matters, measured:

```js
const fs = require("fs");
const t0 = Date.now();
fs.readFile("big.bin", (err, data) => {
  console.log(`fs.readFile        : read ${data.length} bytes, peak process memory ${(process.resourceUsage().maxRSS / 1024).toFixed(0)} MiB, ${Date.now() - t0} ms`);
});
```

```js
const fs = require("fs");
const t0 = Date.now();
let total = 0, chunks = 0;
fs.createReadStream("big.bin")                      // 64 KiB chunks by default
  .on("data", (chunk) => { total += chunk.length; chunks++; })
  .on("end", () => {
    console.log(`createReadStream   : read ${total} bytes in ${chunks} chunks, peak process memory ${(process.resourceUsage().maxRSS / 1024).toFixed(0)} MiB, ${Date.now() - t0} ms`);
  });
```

(the test file `big.bin` is 256 MiB of zeros, made with `head -c 268435456 /dev/zero > big.bin`)

```text
fs.readFile        : read 268435456 bytes, peak process memory 291 MiB, 160 ms
createReadStream   : read 268435456 bytes in 4096 chunks, peak process memory 78 MiB, 268 ms
baseline: an empty Node.js process uses about 35 MiB
```

Reading the 256 MiB file with `readFile` needs the **whole file in memory** (peak 291 MiB, on top of the 35 MiB a bare process uses). Reading it as a stream in 4096 chunks of 64 KiB peaks at 78 MiB, which does not grow with the file size: **memory is proportional to the chunk size, not the data size**. With 100 concurrent requests, that is the difference between about 28 GiB and a few hundred MiB.

### The four kinds of stream

| Type | Direction | Examples |
|---|---|---|
| **Readable** | data comes out | `fs.createReadStream`, HTTP request (on a server), `process.stdin` |
| **Writable** | data goes in | `fs.createWriteStream`, HTTP response (on a server), `process.stdout` |
| **Duplex** | both, independent | TCP socket |
| **Transform** | Duplex where the output is computed from the input | `zlib.createGzip()`, `crypto.createCipheriv` |

### Backpressure: a fast producer and a slow consumer

If a source produces data faster than the destination can take it, the surplus must wait somewhere. Without a rule, it waits **in memory**, growing without limit. The rule in Node.js streams is **backpressure**:

- Every stream has an internal buffer with a size target, the **`highWaterMark`** (64 KiB by default for byte streams in Node.js 22, which this document ran on; older versions used 16 KiB).
- `writable.write(chunk)` **returns `false`** when the buffer has reached the highWaterMark. That means: "stop; I am full".
- When the buffer has emptied, the writable emits **`drain`**: "you may continue".

The program below writes 2000 chunks of 64 KiB (125 MiB total) into a consumer that needs 1 ms per chunk. In `ignore` mode the producer ignores the return value; in `respect` mode it waits for `drain` whenever `write` returns `false`:

```js
// A fast producer and a slow consumer. Does the producer respect write()'s return value?
const { Writable } = require("stream");
const mode = process.argv[2];                       // "ignore" or "respect"
const CHUNKS = 2000, CHUNK = 64 * 1024;             // 2000 x 64 KiB = 125 MiB in total

let consumed = 0;
const slow = new Writable({
  highWaterMark: 256 * 1024,                        // the internal buffer is "full" at 256 KiB
  write(chunk, _enc, done) { setTimeout(() => { consumed++; done(); }, 1); },    // the consumer needs 1 ms per chunk
});

let peakBuffered = 0, falseReturns = 0;
const t0 = Date.now();

(async () => {
  for (let i = 0; i < CHUNKS; i++) {
    const ok = slow.write(Buffer.alloc(CHUNK, 1));
    peakBuffered = Math.max(peakBuffered, slow.writableLength);
    if (!ok) {
      falseReturns++;
      if (mode === "respect") await new Promise((resolve) => slow.once("drain", resolve));   // wait until the buffer has emptied
    }
  }
  slow.end();
  slow.on("finish", () => {
    const rssMiB = (process.resourceUsage().maxRSS / 1024).toFixed(0);
    console.log(`${mode.padEnd(7)}  peak buffered in the stream: ${(peakBuffered / 1048576).toFixed(1).padStart(6)} MiB   write() returned false ${String(falseReturns).padStart(4)} times   peak process memory (RSS): ${rssMiB.padStart(4)} MiB   total ${Date.now() - t0} ms`);
  });
})();
```

```text
ignore   peak buffered in the stream:  125.0 MiB   write() returned false 1997 times   peak process memory (RSS):  168 MiB   total 2324 ms
respect  peak buffered in the stream:    0.3 MiB   write() returned false  500 times   peak process memory (RSS):   74 MiB   total 2314 ms
```

|  | Ignores backpressure | Respects backpressure |
|---|---|---|
| Buffered inside the stream at the peak | **125 MiB** (everything) | **0.3 MiB** |
| Process memory at the peak | 168 MiB | 74 MiB |
| Total time | 2324 ms | 2314 ms |

**Same total time** (the speed is set by the consumer, so a producer that runs ahead gains nothing), but **0.3 MiB buffered instead of 125 MiB**, and less than half the peak process memory. With larger data or many connections the ignoring version runs out of memory. In `respect` mode `write` returned `false` 500 times, once for every 4 chunks, because 4 chunks of 64 KiB fill the 256 KiB highWaterMark.

You rarely write this logic by hand. **`pipe()`** and, preferably, **`stream.pipeline()`** do it for you: they stop reading when the destination is full and resume on `drain`. `pipeline` also **destroys every stream in the chain if one fails**, which `pipe` does not (a failure in `pipe` leaves file handles and sockets open: a leak).

```js
const fs = require("fs");
const zlib = require("zlib");
const { Transform } = require("stream");
const { pipeline } = require("stream/promises");

// A Transform stream: text in, upper-case text out, counting lines on the way through.
class UpperCaseCounter extends Transform {
  lines = 0;
  _transform(chunk, _encoding, callback) {
    for (const byte of chunk) if (byte === 10) this.lines++;     // count '\n' bytes
    callback(null, chunk.toString("utf8").toUpperCase());        // (safe here: the text is ASCII, see the Buffer section for multi-byte text)
  }
}

(async () => {
  // make a test file: 200,000 lines of text
  const lines = [];
  for (let i = 0; i < 200000; i++) lines.push(`line ${i}: the quick brown fox jumps over the lazy dog`);
  fs.writeFileSync("input.txt", lines.join("\n") + "\n");

  const counter = new UpperCaseCounter();
  await pipeline(
    fs.createReadStream("input.txt"),
    counter,
    zlib.createGzip(),
    fs.createWriteStream("output.txt.gz"),
  );
  const before = fs.statSync("input.txt").size, after = fs.statSync("output.txt.gz").size;
  console.log(`1. pipeline: file -> upper-case -> gzip -> file`);
  console.log(`   lines counted: ${counter.lines}   input ${before} bytes   gzip output ${after} bytes   ratio ${(before / after).toFixed(1)}x`);

  // read it back through gunzip and check the first line
  let first = "";
  for await (const chunk of fs.createReadStream("output.txt.gz").pipe(zlib.createGunzip())) { first = chunk.toString().split("\n")[0]; break; }
  console.log(`   first line after gunzip: ${first}`);

  // error handling: pipeline() destroys EVERY stream in the chain when one fails, and rejects once
  console.log(`2. error in the middle of a pipeline (input file does not exist):`);
  try {
    await pipeline(fs.createReadStream("does-not-exist.txt"), zlib.createGzip(), fs.createWriteStream("never.gz"));
  } catch (e) { console.log(`   pipeline rejected with: ${e.code} (${e.syscall})`); }

  // async iteration: a Readable is an async iterable; the loop body is the consumer, so backpressure is automatic
  let n = 0;
  for await (const chunk of fs.createReadStream("input.txt", { highWaterMark: 1024 * 1024 })) n++;
  console.log(`3. for await over a read stream with 1 MiB chunks: ${n} chunks`);
})();
```

```text
1. pipeline: file -> upper-case -> gzip -> file
   lines counted: 200000   input 11288890 bytes   gzip output 522289 bytes   ratio 21.6x
   first line after gunzip: LINE 0: THE QUICK BROWN FOX JUMPS OVER THE LAZY DOG
2. error in the middle of a pipeline (input file does not exist):
   pipeline rejected with: ENOENT (open)
3. for await over a read stream with 1 MiB chunks: 11 chunks
```

1. A file is read, transformed by a custom `Transform` (upper-casing, counting lines), compressed with gzip and written out: no stage holds more than a few chunks. The 11.3 MB text compressed to 0.5 MB (ratio 21.6, very repetitive text).
2. An error in the first stage (the input file does not exist) makes `pipeline` **reject once** with the error, and the rest of the chain is cleaned up.
3. A Readable is an **async iterable**: `for await (const chunk of readable)` consumes it chunk by chunk, with backpressure automatic (the loop body is the consumer; the stream is not asked for the next chunk until the body finishes).

In a web server, `req` (the request body) is a Readable and `res` (the response) is a Writable, so **uploading, downloading and proxying large files should be done by piping streams**, never by collecting the body into a string (doc 17).

---

# 16.4 Node.js Concurrency

## 16.4.1 Concurrency, Parallelism and Where Node.js Stands

- **Concurrency**: many tasks are **in progress** at the same time (interleaved). One thread can be concurrent: it switches between tasks whenever one has to wait.
- **Parallelism**: many tasks are **executing at the same instant**, on different CPU cores.

Node.js gives you **concurrency for free** on one thread (the event loop, 16.2): thousands of connections in flight. It gives you **parallelism only through extra threads or processes**:

| Need | Mechanism | Memory shared with the main thread? |
|---|---|---|
| Blocking system calls (files, DNS lookup, crypto, zlib) done without blocking the loop | **libuv thread pool** (16.4.2), automatic | n/a (C code, no JavaScript) |
| Run **your JavaScript** in parallel (CPU-bound work) | **`worker_threads`** (16.4.3) | Only if you use `SharedArrayBuffer` |
| Use **all CPU cores for a server** | **`cluster`** or several processes behind a load balancer (16.4.4) | No (separate processes) |
| Run **another program**, or isolate failures | **`child_process`** (16.4.5) | No |

## 16.4.2 The libuv Thread Pool

By default the pool has **4 threads**, created on first use (16.1.5). Its size is set with the environment variable `UV_THREADPOOL_SIZE` (up to 1024), which must be set **before the pool is first used**, in practice when starting the process. A job in the pool occupies one thread for its entire duration.

The experiment runs 8 PBKDF2 hash computations (each about 90 ms of CPU when run alone) with different pool sizes. The machine has **2 cores**. Each row is the **median of 7 runs**:

```js
// 8 CPU-heavy jobs (PBKDF2 runs in libuv's worker pool). How long does the whole batch take?
// Run with UV_THREADPOOL_SIZE=1, 2, 4, 8 to change the size of the pool.
const crypto = require("crypto");
const JOBS = 8;
const t0 = Date.now();
let done = 0;
for (let i = 1; i <= JOBS; i++) {
  crypto.pbkdf2("password", "salt", 200000, 64, "sha512", () => {
    if (process.env.VERBOSE) console.log(`  job ${i} finished at ${String(Date.now() - t0).padStart(5)} ms`);
    if (++done === JOBS) console.log(Date.now() - t0);
  });
}
```

```text
pool size   total time for 8 jobs, ms (median of 7 runs)   speed-up vs pool size 1   all 7 runs
        1                                          742                      1.00x   [642, 695, 736, 742, 746, 750, 915]
        2                                          383                      1.94x   [353, 373, 378, 383, 422, 442, 458]
        4                                          379                      1.96x   [356, 374, 374, 379, 380, 452, 487]
        8                                          388                      1.91x   [368, 374, 376, 388, 389, 457, 611]
```

| Pool size $P$ | Measured | Predicted $\lceil J/\min(P, C)\rceil \cdot t$ |
|---|---|---|
| 1 | 742 ms | $\lceil 8/1 \rceil \times 90 = 720$ ms |
| 2 | 383 ms | $\lceil 8/2 \rceil \times 90 = 360$ ms |
| 4 | 379 ms | $\lceil 8/2 \rceil \times 90 = 360$ ms |
| 8 | 388 ms | $\lceil 8/2 \rceil \times 90 = 360$ ms |

where $J = 8$ is the number of jobs, $C = 2$ the number of cores and $t = 90$ ms the single-job time. The measured values agree with the formula within about 8%.

The lesson: **for CPU-bound work, the pool helps only up to the number of cores.** Beyond that, extra threads just share the same cores. The per-job view for $P = 4$ shows two "waves" of four jobs, each wave slower (about 180 ms per job) because four threads share two cores:

```text
  job 1 finished at   180 ms
  job 4 finished at   183 ms
  job 2 finished at   188 ms
  job 3 finished at   196 ms
  job 5 finished at   362 ms
  job 6 finished at   363 ms
  job 7 finished at   369 ms
  job 8 finished at   370 ms
370
```

For **I/O-like blocking work** (slow DNS lookups, file reads on a slow disk or network file system), threads spend their time **waiting, not computing**, so a pool larger than the core count does help.

### One shared pool, so one kind of work can starve another

The pool is shared by `fs`, `dns.lookup`, `crypto`, `zlib` and others. When all threads are busy, new jobs **queue**. The program below reads a tiny file (a normal read takes well under a millisecond) while four long hashing jobs fill the default pool of 4:

```js
// The thread pool is shared by fs, dns.lookup, crypto and zlib. What happens to a tiny file read when the pool is busy?
const fs = require("fs");
const crypto = require("crypto");

function timeRead(label) {
  return new Promise((resolve) => {
    const t = process.hrtime.bigint();
    fs.readFile(__filename, () => { console.log(`${label.padEnd(52)} ${(Number(process.hrtime.bigint() - t) / 1e6).toFixed(1).padStart(7)} ms`); resolve(); });
  });
}

(async () => {
  await timeRead("1. small file read, pool idle");
  await timeRead("   (again, pool already created)");

  for (let i = 0; i < 4; i++) crypto.pbkdf2("pw", "salt", 1_000_000, 64, "sha512", () => {});   // 4 long jobs occupy all 4 pool threads
  await timeRead("2. same read while 4 pbkdf2 jobs occupy the pool");
  await timeRead("3. same read right after (pool free again)");
})();
```

```text
1. small file read, pool idle                            2.1 ms
   (again, pool already created)                         0.2 ms
2. same read while 4 pbkdf2 jobs occupy the pool       938.6 ms
3. same read right after (pool free again)               0.1 ms
```

The small file read took **938 ms** instead of 0.2 ms, because it waited in the queue behind the hashing jobs. In a server, an endpoint that does heavy `crypto` or `zlib` work (for example, password hashing at login) can therefore **slow every file read and every DNS lookup in the process**. Remedies: raise `UV_THREADPOOL_SIZE` (not beyond what the cores can serve for CPU-bound jobs), limit how many such jobs run at once (16.3.4), or move them to workers.

## 16.4.3 Worker Threads

`worker_threads` runs **JavaScript in another thread**. Each worker has its **own V8 instance, heap and event loop**, so a worker computing for a second does not block the main thread's event loop.

- **No shared JavaScript objects.** Threads communicate with **messages** (`postMessage`): the data is **copied** (the structured clone algorithm). Large `ArrayBuffer`s can be **transferred** (ownership moves, no copy).
- **Shared memory** exists only through **`SharedArrayBuffer`**: raw bytes visible to several threads. Concurrent access then needs **`Atomics`** operations, for the same reasons as in doc 02 (race conditions).
- Starting a worker costs time and memory (a whole new V8 instance), so workers are created **once and reused**, as a pool.

A worker pool for a CPU-bound job (counting primes below a limit by trial division). The range is cut into 30 small tasks; each worker takes the next task when it is free (cutting the range into one large piece per worker would be unbalanced, because numbers near the top cost more to test):

```js
const { Worker, isMainThread, parentPort } = require("worker_threads");

// CPU-bound job: count the primes in [from, to) by trial division.
function countPrimes(from, to) {
  let count = 0;
  for (let n = Math.max(from, 2); n < to; n++) {
    let prime = true;
    for (let d = 2; d * d <= n; d++) if (n % d === 0) { prime = false; break; }
    if (prime) count++;
  }
  return count;
}

if (!isMainThread) {                                    // ---------- this branch runs inside each worker thread
  parentPort.on("message", ({ from, to }) => parentPort.postMessage(countPrimes(from, to)));
  return;
}

// ---------- this part runs on the main thread
const RUNS = Number(process.env.RUNS || 5);
const LIMIT = Number(process.env.LIMIT || 3_000_000), CHUNK = LIMIT / 30;   // 30 small tasks: later ranges cost more, so one big range per worker would be unbalanced
const tasks = Array.from({ length: LIMIT / CHUNK }, (_, i) => ({ from: i * CHUNK, to: (i + 1) * CHUNK }));

// A tiny worker pool: k threads, each takes the next task from the shared queue as soon as it is free.
function runPool(k) {
  return new Promise((resolve, reject) => {
    const queue = tasks.slice();
    let total = 0, pending = tasks.length;
    const workers = Array.from({ length: k }, () => new Worker(__filename));
    const feed = (w) => { const t = queue.shift(); if (t) w.postMessage(t); };
    for (const w of workers) {
      w.on("message", (count) => {
        total += count;
        if (--pending === 0) { workers.forEach((x) => x.terminate()); resolve(total); } else feed(w);
      });
      w.on("error", reject);
      feed(w);
    }
  });
}

async function timed(fn) {
  let ticks = 0;
  const timer = setInterval(() => ticks++, 10);         // how often can the main thread run other callbacks meanwhile?
  const t0 = Date.now();
  const result = await fn();
  const ms = Date.now() - t0;
  clearInterval(timer);
  return { result, ms, ticks };
}

(async () => {
  console.log(`counting primes below ${LIMIT.toLocaleString("en")} on a machine with 2 CPU cores (best of ${RUNS} runs each)\n`);
  console.log("method                               primes    time     speed-up   10 ms timer fired");
  let base;
  const configs = [["main thread (blocks the loop)", () => new Promise((r) => setImmediate(() => r(countPrimes(0, LIMIT))))],
                   ["1 worker thread", () => runPool(1)], ["2 worker threads", () => runPool(2)], ["4 worker threads", () => runPool(4)]];
  for (const [label, fn] of configs) {
    let best;
    for (let i = 0; i < RUNS; i++) { const r = await timed(fn); if (!best || r.ms < best.ms) best = r; }
    base ??= best.ms;
    console.log(`${label.padEnd(34)} ${String(best.result).padStart(8)} ${String(best.ms).padStart(6)} ms ${(base / best.ms).toFixed(2).padStart(8)}x ${String(best.ticks).padStart(12)} times`);
  }
})();
```

Counting primes below 12,000,000 (best of 3 runs):

```text
counting primes below 12,000,000 on a machine with 2 CPU cores (best of 3 runs each)

method                               primes    time     speed-up   10 ms timer fired
main thread (blocks the loop)        788060   4089 ms     1.00x            0 times
1 worker thread                      788060   4105 ms     1.00x          401 times
2 worker threads                     788060   2199 ms     1.86x          216 times
4 worker threads                     788060   2139 ms     1.91x          209 times
```

| | Time | Speed-up | Main thread's 10 ms timer |
|---|---|---|---|
| Main thread | 4089 ms | 1.00× | fired **0** times (loop frozen) |
| 1 worker | 4105 ms | 1.00× | fired 401 times (loop responsive) |
| 2 workers | 2199 ms | 1.86× | fired 216 times |
| 4 workers | 2139 ms | 1.91× | fired 209 times |

Three observations:

1. **The main thread stays responsive** while workers compute: the timer kept firing (about every 10 ms). With the same work on the main thread, it fired zero times. This, not raw speed, is the main reason to use a worker with a single task.
2. **Speed-up stops at the number of cores**: 2 workers gave $1.86\times$, and 4 workers on 2 cores gave only $1.91\times$.
3. **Speed-up is below the ideal $2\times$.** **Amdahl's law** gives the speed-up with $n$ processors when a fraction $p$ of the work can be parallelized:

$$S(n) = \frac{1}{(1-p) + \dfrac{p}{n}}$$

Solving $S(2) = 1.86$ for $p$: $\frac{1}{1.86} = 1 - \frac{p}{2} \Rightarrow p \approx 0.92$. About 8% of the time was not parallel: starting the workers, passing messages, and sharing the hardware with the operating system. The cost of starting a worker was measured directly:

```js
const { Worker, isMainThread, parentPort } = require("worker_threads");
if (!isMainThread) { parentPort.on("message", (x) => parentPort.postMessage(x)); return; }
(async () => {
  for (let i = 1; i <= 3; i++) {
    const t0 = process.hrtime.bigint();
    const w = new Worker(__filename);
    await new Promise((resolve) => { w.once("message", resolve); w.postMessage("ping"); });
    const startup = Number(process.hrtime.bigint() - t0) / 1e6;
    const t1 = process.hrtime.bigint();
    await new Promise((resolve) => { w.once("message", resolve); w.postMessage("ping"); });
    const roundTrip = Number(process.hrtime.bigint() - t1) / 1e6;
    console.log(`worker ${i}: start + first reply ${startup.toFixed(1)} ms, later message round trip ${roundTrip.toFixed(2)} ms`);
    await w.terminate();
  }
})();
```

```text
worker 1: start + first reply 34.4 ms, later message round trip 0.68 ms
worker 2: start + first reply 26.2 ms, later message round trip 0.31 ms
worker 3: start + first reply 24.9 ms, later message round trip 0.27 ms
```

Starting a worker and getting its first reply takes **25–34 ms**, and a message round trip afterwards takes **0.3–0.7 ms**. Start-up time matters when the job is short. The same program with a limit of 3,000,000 (best of 5 runs, about 0.5 s of work) is noisier: the main-thread baseline itself came out between 486 ms and 602 ms in two separate runs on this shared machine, which is why the 1-worker row below even looks faster than the main thread:

```text
counting primes below 3,000,000 on a machine with 2 CPU cores (best of 5 runs each)

method                               primes    time     speed-up   10 ms timer fired
main thread (blocks the loop)        216816    602 ms     1.00x            0 times
1 worker thread                      216816    508 ms     1.19x           50 times
2 worker threads                     216816    328 ms     1.84x           31 times
4 worker threads                     216816    346 ms     1.74x           31 times
```

For work that takes a few milliseconds, a worker's start-up and message cost is larger than the work. **Use workers for work that takes tens of milliseconds or more, and keep them alive between jobs.**

### Sharing memory: the race condition, demonstrated

Two threads each add 1 to the same counter 5,000,000 times. The correct total is 10,000,000.

```js
// Two threads add 1 to the same counter 5,000,000 times each. Expected total: 10,000,000.
const { Worker, isMainThread, workerData } = require("worker_threads");
const N = 5_000_000;

if (!isMainThread) {
  const counter = new Int32Array(workerData.sab);
  if (workerData.safe) for (let i = 0; i < N; i++) Atomics.add(counter, 0, 1);   // one indivisible read-modify-write
  else for (let i = 0; i < N; i++) counter[0] = counter[0] + 1;                    // read, add, write: three separate steps
  return;
}

function run(safe) {
  const sab = new SharedArrayBuffer(4);                 // memory shared by all threads (normal JS objects are copied, never shared)
  const counter = new Int32Array(sab);
  const workers = [0, 1].map(() => new Worker(__filename, { workerData: { sab, safe } }));
  return Promise.all(workers.map((w) => new Promise((resolve) => w.once("exit", resolve)))).then(() => counter[0]);
}

(async () => {
  for (let attempt = 1; attempt <= 3; attempt++) console.log(`plain  counter[0] = counter[0] + 1   run ${attempt}: ${(await run(false)).toLocaleString("en")} of 10,000,000`);
  for (let attempt = 1; attempt <= 3; attempt++) console.log(`Atomics.add(counter, 0, 1)         run ${attempt}: ${(await run(true)).toLocaleString("en")} of 10,000,000`);
})();
```

```text
plain  counter[0] = counter[0] + 1   run 1: 6,006,891 of 10,000,000
plain  counter[0] = counter[0] + 1   run 2: 6,911,041 of 10,000,000
plain  counter[0] = counter[0] + 1   run 3: 5,769,169 of 10,000,000
Atomics.add(counter, 0, 1)         run 1: 10,000,000 of 10,000,000
Atomics.add(counter, 0, 1)         run 2: 10,000,000 of 10,000,000
Atomics.add(counter, 0, 1)         run 3: 10,000,000 of 10,000,000
```

`counter[0] = counter[0] + 1` is **three steps** (read, add, write). When two threads interleave them, one thread overwrites the other's update, and the total is **wrong and different on every run** (5.8 to 6.9 million of 10 million here). `Atomics.add` performs the whole read-modify-write as one indivisible operation and was right in all three runs. This is the lost-update problem of doc 14 (which was between database transactions), now in memory, and the cure is the same: make the read-modify-write indivisible. Ordinary JavaScript on the main thread has **no such race**, because callbacks never interleave; it appears only once you share memory between threads.

## 16.4.4 The `cluster` Module

One Node.js process uses one core for JavaScript. To use all $C$ cores for a server, run $C$ processes. The **`cluster`** module does this: a **primary** process forks **workers**, which are full, separate Node.js processes (own V8, own memory, own event loop), and **all workers can listen on the same port**.

How it works: the primary process owns the listening socket. On Linux and macOS it accepts each incoming connection and hands it to a worker in **round-robin** order. (On Windows it leaves the distribution to the operating system.) The experiment: two workers, 12 requests (each on a new connection), then a worker killed with `SIGKILL` while the service keeps running:

```js
const cluster = require("cluster");
const http = require("http");

if (cluster.isPrimary) {
  console.log(`primary  pid ${process.pid}: forking 2 workers (each is a separate OS process with its own V8 and event loop)`);
  for (let i = 0; i < 2; i++) cluster.fork();
  let ready = 0;
  cluster.on("listening", (worker, address) => {
    console.log(`primary  pid ${process.pid}: worker ${worker.id} (pid ${worker.process.pid}) is listening on port ${address.port}`);
    if (++ready === 2) clientPhase();
  });
  cluster.on("exit", (worker, code, signal) => {
    console.log(`primary  pid ${process.pid}: worker ${worker.id} (pid ${worker.process.pid}) died (${signal || "code " + code})${shuttingDown ? "" : " -> forking a replacement"}`);
    if (!shuttingDown) cluster.fork();
  });

  let shuttingDown = false;
  const hits = {};
  const ask = () => new Promise((resolve) => http.get({ port: 3200, agent: false }, (res) => {
    let body = ""; res.on("data", (c) => (body += c)); res.on("end", () => { hits[body] = (hits[body] || 0) + 1; resolve(); });
  }));

  async function clientPhase() {
    console.log("\n--- 1. twelve requests (a new connection each)");
    for (let i = 0; i < 12; i++) await ask();
    console.log("responses per worker pid:", JSON.stringify(hits));

    console.log("\n--- 2. kill one worker with SIGKILL while the service keeps running");
    const victim = Object.values(cluster.workers)[0];
    victim.process.kill("SIGKILL");
    await new Promise((r) => setTimeout(r, 400));
    for (const k of Object.keys(hits)) delete hits[k];
    for (let i = 0; i < 12; i++) await ask();
    console.log("requests were still answered; responses per worker pid:", JSON.stringify(hits));
    shuttingDown = true;
    for (const w of Object.values(cluster.workers)) w.process.kill();
  }
} else {
  http.createServer((req, res) => res.end(String(process.pid))).listen(3200);   // every worker listens on the SAME port
}
```

```text
primary  pid 28069: forking 2 workers (each is a separate OS process with its own V8 and event loop)
primary  pid 28069: worker 1 (pid 28077) is listening on port 3200
primary  pid 28069: worker 2 (pid 28078) is listening on port 3200

--- 1. twelve requests (a new connection each)
responses per worker pid: {"28077":6,"28078":6}

--- 2. kill one worker with SIGKILL while the service keeps running
primary  pid 28069: worker 1 (pid 28077) died (SIGKILL) -> forking a replacement
primary  pid 28069: worker 3 (pid 28095) is listening on port 3200
requests were still answered; responses per worker pid: {"28078":6,"28095":6}
primary  pid 28069: worker 2 (pid 28078) died (SIGTERM)
primary  pid 28069: worker 3 (pid 28095) died (SIGTERM)
```

- Each worker has its own process id; the 12 requests were split **6 and 6**: round-robin.
- When worker 1 was killed, the primary received the `exit` event and **forked a replacement** (worker 3, a new pid), and the next 12 requests were all answered (6 by the surviving worker 2, 6 by the replacement). One crashing process does not take the service down.

Consequences to design for:

- **No shared memory between workers.** An in-memory cache, session store, counter or rate limiter in one worker is **invisible to the others**, so each request may see a different copy. State that must be shared goes into a database or a store such as Redis (doc 24).
- **Capacity.** With per-process throughput $\lambda_{\max} = 1/c$ (16.1.6), $W$ workers on $C$ cores give about $\min(W, C)\cdot\dfrac{1}{c}$ requests per second. More workers than cores adds nothing for CPU-bound handlers.
- **In production**, the same effect is usually achieved *outside* Node.js: a **process manager** (such as PM2, which has a cluster mode), or **several containers** (doc 29) behind a **load balancer** (doc 22) or an orchestrator (doc 44). These also work across several machines, which `cluster` cannot.

## 16.4.5 Child Processes

`child_process` starts **another program** (not necessarily Node.js) as a separate operating-system process and connects to it with pipes. The four functions differ in how they run the program and how the output comes back:

| Function | Runs through a shell? | Output delivered | Use for |
|---|---|---|---|
| `spawn(cmd, args)` | No | As **streams**, while it runs (no size limit) | Long-running programs, large output |
| `execFile(cmd, args)` | No | **Buffered** in one callback (default limit 1 MiB) | Run a program and get its small output |
| `exec(commandString)` | **Yes** | Buffered | Shell features (pipes, wildcards) in trusted strings |
| `fork(modulePath)` | No | **Message channel** (IPC) to a new Node.js process | Another Node.js script you want to talk to |

```js
const { spawn, execFile, exec, fork } = require("child_process");
const { promisify } = require("util");

(async () => {
  console.log("1. spawn: start a program, get its stdout as a STREAM while it runs (no size limit)");
  await new Promise((resolve) => {
    const p = spawn("sh", ["-c", "echo first line; sleep 0.1; echo second line; echo oops >&2; exit 3"]);
    p.stdout.on("data", (d) => process.stdout.write(`   stdout chunk: ${JSON.stringify(d.toString())}\n`));
    p.stderr.on("data", (d) => process.stdout.write(`   stderr chunk: ${JSON.stringify(d.toString())}\n`));
    p.on("close", (code) => { console.log(`   exited with code ${code}`); resolve(); });
  });

  console.log("2. execFile: run a program with an argument ARRAY (no shell), get all output in one go (buffered, default limit 1 MiB)");
  const { stdout } = await promisify(execFile)("echo", ["hello", "$HOME; not interpreted"]);
  console.log(`   ${JSON.stringify(stdout)}   (the $HOME and ; are passed as plain text)`);

  console.log("3. exec: runs the string through a SHELL, so shell syntax works, and so does shell injection");
  const out = await promisify(exec)("echo hello; echo from a shell | tr a-z A-Z");
  console.log(`   ${JSON.stringify(out.stdout)}`);
  const evil = "x; echo INJECTED";                       // imagine this came from an HTTP request
  console.log(`   exec("echo " + userInput) with userInput = ${JSON.stringify(evil)} printed: ${JSON.stringify((await promisify(exec)("echo " + evil)).stdout)}`);
  console.log(`   execFile("echo", [userInput]) printed:                                    ${JSON.stringify((await promisify(execFile)("echo", [evil])).stdout)}`);

  console.log("4. fork: start another Node.js process with a built-in message channel (IPC)");
  const child = fork(__dirname + "/child_worker.js");
  const replies = [];
  child.on("message", (m) => { replies.push(m); console.log(`   parent received: ${JSON.stringify(m)}`); if (replies.length === 3) child.send({ cmd: "quit" }); });
  console.log(`   parent pid ${process.pid}, child pid ${child.pid}`);
  child.send({ cmd: "square", n: 7 }); child.send({ cmd: "square", n: 12 }); child.send({ cmd: "pid" });
  await new Promise((resolve) => child.on("exit", (code) => { console.log(`   child exited with code ${code}`); resolve(); }));
})();
```

```js
process.on("message", (msg) => {
  if (msg.cmd === "square") process.send({ square: msg.n * msg.n });
  else if (msg.cmd === "pid") process.send({ myPid: process.pid });
  else if (msg.cmd === "quit") process.exit(0);
});
```

```text
1. spawn: start a program, get its stdout as a STREAM while it runs (no size limit)
   stdout chunk: "first line\n"
   stdout chunk: "second line\n"
   stderr chunk: "oops\n"
   exited with code 3
2. execFile: run a program with an argument ARRAY (no shell), get all output in one go (buffered, default limit 1 MiB)
   "hello $HOME; not interpreted\n"   (the $HOME and ; are passed as plain text)
3. exec: runs the string through a SHELL, so shell syntax works, and so does shell injection
   "hello\nFROM A SHELL\n"
   exec("echo " + userInput) with userInput = "x; echo INJECTED" printed: "x\nINJECTED\n"
   execFile("echo", [userInput]) printed:                                    "x; echo INJECTED\n"
4. fork: start another Node.js process with a built-in message channel (IPC)
   parent pid 28105, child pid 28121
   parent received: {"square":49}
   parent received: {"square":144}
   parent received: {"myPid":28121}
   child exited with code 0
```

- **`spawn`** delivered the output while the program was still running, chunk by chunk, with `stdout` and `stderr` separate, and reported the exit code (3).
- **Shell injection.** `exec` runs its string **through a shell**. When the string contains user input, the shell interprets whatever the input contains: the input `x; echo INJECTED` ran a **second command**. `execFile` passes the input as one plain argument, and it was printed as text. A real attacker would use a destructive command instead of `echo`. **Never build a shell command string from untrusted input; use `execFile` or `spawn` with an argument array** (doc 18 treats this as "command injection").
- **`fork`** created a second Node.js process with an automatic message channel: `child.send` and `process.on("message")` pass messages (serialized, copied).

**Child processes versus worker threads**: a child process has **full isolation** (a crash, a memory leak or a native-module fault stays inside it; it can be a different program or language) at the price of more memory and start-up time. A worker thread is lighter and can share memory, but it lives and dies with the process.

## 16.4.6 Choosing the Tool

| Situation | Tool |
|---|---|
| Waiting for a database, an HTTP call, a file | Nothing special: `async`/`await` on the main thread |
| Many such operations at once | `Promise.all`, with a concurrency limit (16.3.4) |
| Heavy hashing, compression, encryption | Already in the thread pool; do not queue too many at once; raise `UV_THREADPOOL_SIZE` if needed |
| CPU-bound JavaScript that takes more than a few milliseconds (image processing, large parsing, computation) | **Worker threads** in a pool |
| Use all CPU cores to serve more requests | **Several processes** (`cluster`, PM2, or containers behind a load balancer) |
| Run an external program, or isolate unsafe code | **`child_process`** |
| Work that must survive a restart or run on other machines | A **message queue** and separate worker services (doc 25) |

---

# Key Takeaways

- **Node.js = V8 + libuv + C++ glue.** V8 runs JavaScript (JIT-compiled, garbage-collected) and knows nothing about I/O. libuv provides the event loop, asynchronous I/O (`epoll`, `kqueue`, IOCP), timers and a thread pool.
- **Your JavaScript runs on one thread.** That thread hands waiting to the OS (network I/O via `epoll`) or to the **libuv pool** (files, `dns.lookup`, `crypto`, `zlib`), and runs the callback when the result is ready. Concurrency comes from never waiting, not from threads.
- **One request needing $c$ seconds of CPU limits a process to $1/c$ requests per second**, however long it waits on I/O. Concurrency in flight follows Little's law $L = \lambda W$.
- **The event loop** cycles through phases: timers, pending, poll (where it sleeps), check (`setImmediate`), close. After every callback the `nextTick` queue and then the promise microtasks run to exhaustion. Order measured (CommonJS): sync code, `nextTick`, promises, timers, immediates (at the top level of an ES module, promises run before `nextTick`); inside an I/O callback `setImmediate` beats `setTimeout`. `setTimeout` is a **lower bound**.
- **Never block the loop**: one 500 ms synchronous handler made 5 ms requests take 461 ms. Avoid `*Sync` calls, heavy loops, huge `JSON.parse`, catastrophic regexes. Measure **event loop delay** (max and p99). Slice work with `setImmediate`, or move it to a worker.
- **The loop is a short program**: timers, immediates and an `epoll_wait` that sleeps until the nearest timer or an I/O event, all on one OS thread (verified in C and C++). Python `asyncio` and C# `async`/`await` use the same idea (C# continuations run on pool threads).
- **Callbacks → promises → `async`/`await`**: the same mechanism with better composition and error handling. A promise's executor runs synchronously, its `.then` callbacks run as microtasks, and `await` suspends the function, not the thread. **Unhandled rejections kill the process.**
- **Independent awaits should run together**: $T_{\text{seq}} = \sum t_i$ vs $T_{\text{conc}} = \max t_i$ (302 ms vs 101 ms). **Limit concurrency** with $k$ lanes: $T \approx \lceil n/k \rceil\, t$.
- **`EventEmitter`**: `emit` is synchronous; an `error` event without a listener throws; more than 10 listeners warns of a leak.
- **Buffers are bytes**, not text: `byteLength` ≠ `length`, mind endianness, `subarray` shares memory, decode chunked text with a `StringDecoder`, and `allocUnsafe` is not zeroed.
- **Streams** keep memory proportional to the chunk size (78 MiB vs 291 MiB for a 256 MiB file). **Respect backpressure** (`write()` returning `false`, then `drain`), or let **`pipeline`** do it (and clean up on errors): ignoring it buffered 125 MiB instead of 0.3 MiB.
- **Concurrency tools**: the **thread pool** (default 4; helps CPU-bound work only up to the core count; shared, so heavy `crypto` can starve `fs`), **worker threads** (parallel JavaScript, 25–34 ms to start, keep them in a pool, shared memory needs `Atomics`), **`cluster`** (one process per core, no shared memory, restarts crashed workers), **`child_process`** (other programs; never build `exec` strings from user input).
- **Speed-up is limited by cores and the serial fraction** (Amdahl's law): measured $1.86\times$ on 2 cores with a parallel fraction of about 92%.
