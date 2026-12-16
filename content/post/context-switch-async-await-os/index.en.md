---
title: "The Cost of Context Switching and Asynchronous Processing (async/await)"
description: "The significance of OS process/thread management and the event loop."
date: 2026-09-27T14:20:15+09:00
slug: context-switch-async-await-os
categories: ["computer-science", "algorithms"]
tags: ["tech", "os", "async", "concurrency", "performance"]
image: eyecatch.jpg
---

In modern software development, performance and scalability are inseparable and crucial themes. Especially in systems handling high-traffic web servers or real-time communication, "how efficiently requests are processed" determines the life or death of the system.

To address this problem, many modern programming languages provide asynchronous processing syntax such as `async` / `await`. However, why is asynchronous processing necessary? Why is the simple model of "assigning one thread per request" as in the past reaching its limits?

The answer is deeply rooted in the mechanism and cost of "context switching" at the OS (Operating System) kernel level, as well as the constraints of hardware architecture. In this article, we will deeply explore and explain everything from the OS process and thread management mechanisms, the hardware costs of context switching, the C10K problem, event-driven architecture (epoll/kqueue), to the mechanics of user-space coroutines and `async/await`.

## 1. Basics of OS Process and Thread Management

### 1.1 What is a Process
A process is an OS-level unit for managing a running program, its resources, and its execution state. Many operating systems give each process a virtual address space, but processes can also share regions through mechanisms such as shared memory. Internal structures and names vary by OS; PCB is a conceptual model, and it is not universally accurate to describe a process as owning one set of register state. Linux primarily represents runnable processes and threads as tasks managed through structures such as `task_struct`.

### 1.2 The Emergence of Threads and Lightweighting
Threads provide multiple execution flows within a process. Some operating systems use `fork` to create processes, but concurrency has not always required processes alone. The relative costs of creating and switching between processes and threads depend on the OS, implementation, and workload.

Threads in the same process usually share a virtual address space and regions such as the heap. Each thread has its own stack and execution state, including an instruction position and registers. How an OS represents and manages threads is implementation-specific; TCB is a conceptual term, not a universal kernel structure name.

```mermaid
graph TD
    P[Process] --> T1[Thread 1]
    P --> T2[Thread 2]
    P --> T3[Thread 3]
    
    T1 -.-> S1[Specific Stack/Registers]
    T2 -.-> S2[Specific Stack/Registers]
    T3 -.-> S3[Specific Stack/Registers]
    
    P ==> M[Shared Memory: Heap/Code/Data]
```

By sharing memory, the cost of thread creation and communication has significantly dropped compared to processes, but the fundamental overhead of "scheduling and switching by the kernel" continues to exist.

## 2. The True Cost of Context Switching

In a multitasking OS, to make it appear as though multiple threads are being executed simultaneously on limited CPU cores, the OS rapidly switches the threads executing via time-slicing. Also, when a thread waits (blocks) for the completion of disk I/O or network communication, the OS switches to yield the CPU to another thread. This switching operation is called a **Context Switch**.

Context switching is by no means free. Its cost goes beyond mere software processing overhead and significantly impacts the hardware cache architecture.

### 2.1 Saving and Restoring Registers and States
When switching threads, the kernel preserves enough processor state to resume the interrupted execution and restores the next thread's state. The details and state involved vary by CPU, OS, and kind of switch, so there is no fixed cycle count for the cost. Kernel entry and exit, scheduling, synchronization, and cache locality also affect measured cost.

### 2.2 TLB (Translation Lookaside Buffer) Management
The TLB caches virtual-address translations. Switching to another address space requires TLB management, but it does not necessarily clear every entry each time. Hardware features such as PCID and OS optimizations can tag entries for reuse or invalidate only selected ranges. A TLB miss may require a page-table walk, but accesses do not all require one immediately after a process switch.

### 2.3 CPU Cache and Data Locality
A thread switch does not itself invalidate the CPU cache. However, if the next thread uses different data, cache-capacity contention or poorer locality can increase cache misses. The impact depends on the CPU, thread placement, data sets, and workload.

Context switches therefore have direct costs such as saving and restoring state, and may also have indirect costs when cache or TLB locality worsens. Measurement under the target workload is needed to determine which costs dominate.

## 3. The C10K Problem and the Limits of "Thread-per-Connection"

In the early days of the widespread use of the Internet, web servers (for example, early Apache) adopted a model of **"allocating one OS thread (or process) per network connection"** (Thread-per-connection).

This model had the advantage of extremely simple code. When calling a function to read data from the network, the thread simply had to block (sleep) until the data arrived.

```c
// Pseudocode for the Thread-per-connection model
void handle_connection(int socket) {
    char buffer[1024];
    // This thread is blocked (stopped) by the kernel until data arrives
    int bytes = read(socket, buffer, 1024); 
    process_data(buffer, bytes);
    write(socket, response);
}
```

As connection counts grow, assigning an OS thread to every connection can make resources such as stack address space, scheduling, and synchronization a concern. The design challenge of handling many connections efficiently is known as the **C10K problem**. There is no universal threshold at which 10,000 connections must fail; outcomes depend on the OS, configuration, activity per connection, and memory use.

### Limit Reason 1: Memory Exhaustion
OS threads usually need virtual address space for stacks and other management resources. Defaults vary by OS, runtime, and configuration, and reserved virtual space is not necessarily resident physical memory. Required memory cannot be inferred as “tens of GB” from the connection count alone; check actual stack use and configuration.

### Limit Reason 2: Context Switch Storm
Under workloads where many threads frequently become runnable, scheduling, switching, and data locality can affect performance. But having many threads asleep while waiting for I/O does not by itself mean that most CPU time is spent switching them. Measure the workload to identify the actual bottleneck.

## 4. Event-Driven Architecture and Non-blocking I/O

To solve the C10K problem, a model combining **Event-Driven Architecture** and **Non-blocking I/O** emerged. Nginx, Node.js, Redis, and others adopted this architecture to achieve overwhelming performance.

### 4.1 Non-blocking I/O
When operating a socket in non-blocking mode, even if the data has not yet arrived, the kernel does not block the thread and immediately returns an error (`EAGAIN` or `EWOULDBLOCK`). This allows a single thread to continue with other processing without entering a waiting state.

### 4.2 Kernel-level Event Notification Mechanisms (epoll / kqueue)
However, sequentially asking "has the data arrived?" (polling) thousands of non-blocking sockets is the height of inefficiency.

Therefore, the OS kernel provided advanced system calls for **I/O Multiplexing**.
- Linux: **`epoll`**
- BSD/macOS: **`kqueue`**
- Windows: **IOCP (I/O Completion Ports)**

With `select` and `poll`, callers provide the set of watched descriptors on each call and inspect the results, which can add work when the set is large. Linux `epoll` keeps an interest list and ready list in the kernel and reports descriptors that are ready, making it suitable for large watched sets. Describing all of `epoll` as O(1) is inaccurate: costs depend on the operation, registrations, and number of events processed.

### 4.3 The Birth of the Event Loop
Combining event notification with non-blocking I/O can allow a small number of threads to handle many connections. An event loop waits for notifications and runs the corresponding tasks. The appropriate thread count and connection capacity depend on the workload and runtime.

```mermaid
graph TD
    Start["Start Event Loop"] --> Wait["Wait for events with epoll_wait() etc. (Delegate to OS)"]
    Wait -- "Event Occurred (e.g., socket receive)" --> Dispatch["Enqueue to callback or task queue"]
    Dispatch --> Execute["Dequeue and execute processing"]
    Execute -- "Issue non-blocking I/O" --> Start
```

An event loop works with OS notification mechanisms to process events. This can avoid dedicating a thread to every connection, but it does not eliminate system calls, scheduling, or OS context switches. Nor is using all CPU capacity the goal; the design can handle idle connections with fewer execution resources.

## 5. User-Space Coroutines and async/await

While the event-driven architecture was a perfect solution in terms of performance, it brought great pain to programmers. This was **Callback Hell**.

Having to register a callback function for every I/O operation fragmented the execution flow of the code, making error handling and complex state management difficult.

### 5.1 Coroutines and Moving Context Switches to User Space
To solve this complexity while maintaining performance, concepts like "**Coroutines**" or "**Green Threads**" became popular. Go's Goroutines are a prime example.

Go goroutines are one example of a runtime assigning many logical execution units to a smaller set of OS threads. How blocking I/O is handled depends on the runtime and I/O API: a runtime may run another unit, an OS thread may block, or event notification may be used. User-space scheduling can avoid a kernel-scheduler switch in some cases, but it does not always avoid system calls or OS context switches. Costs should be measured for the implementation and environment rather than assigned a fixed nanosecond value.

### 5.2 async/await: Suspending and Resuming Asynchronous Work
Furthermore, many modern languages (C#, JavaScript/TypeScript, Python, Rust, etc.) introduced `async` and `await`, integrating this asynchronous processing as language syntax.

`async/await` syntax makes suspension and resumption points in asynchronous code easier to express. Compiler transformations, Future/Promise models, and runtime scheduling differ by implementation. Using an async function does not by itself guarantee a particular event loop or `epoll`.

If the Future or Promise being awaited is not yet complete, the async function can suspend and return control to its runtime scheduler. How state is stored and how I/O completion is notified varies by language and runtime. In Rust, when a Future's `poll` returns `Pending`, the executor arranges for the task to be polled again later. An `await` need not suspend when its Future is already ready.

```rust
// Conceptual Rust async example; runnable code needs appropriate types, traits, and an executor
async fn fetch_data() -> Result<Data, Error> {
    // Start network connection asynchronously
    let mut stream = TcpStream::connect("example.com").await?; 
    // If the Future is Pending, the function can suspend; the executor polls it again later.
    
    let mut buffer = Vec::new();
    // This async read API is non-blocking; `await` alone does not guarantee that for every API.
    stream.read_to_end(&mut buffer).await?;
    
    Ok(parse(buffer))
}
```

In Rust, an `async fn` returns a Future, and the compiler generates an anonymous type that holds its state. Actual costs depend on where the Future is stored, allocation choices, the executor, and the I/O implementation; dynamic allocation is not always absent or minimal.

## 6. Challenges of Asynchronous Processing: "What Color is Your Function?"

While `async/await` is powerful, it is not a silver bullet. The most well-known architectural challenge is the "function coloring problem."

In some languages, awaiting asynchronous work requires the caller to be async as well (the function-coloring problem), while crossing into synchronous APIs may require an explicit bridge such as starting an executor. The exact rules and solutions differ by language and runtime.

With a cooperatively scheduled executor, CPU-bound work that runs for a long time without yielding can delay other tasks on the same execution thread. Moving CPU work to a separate thread pool or dividing it into yielding pieces can help. How blocking I/O is handled also depends on the executor, so this is not a universal rule for every async environment.

## 7. Conclusion

`async` / `await` is one of several ways to structure latency-bound work. Performance depends on the OS, language, runtime, I/O implementation, and workload.

- To reduce the stack and scheduling resources that may be required by one OS thread per connection.
- To save depleting **memory resources (thread stacks)**.
- Some runtimes use OS notification mechanisms such as **epoll/kqueue/IOCP**.
- And to **free developers** from the complexity of asynchronous callbacks.

`async/await` is one design that combines OS I/O notifications, runtime scheduling, and language features. Understanding its mechanics and measuring the target workload helps choose an appropriate concurrency model.


## References

- [Linux man-pages: epoll(7)](https://man7.org/linux/man-pages/man7/epoll.7.html)
- [Linux kernel documentation: Cache and TLB Flushing](https://www.kernel.org/doc/html/latest/core-api/cachetlb.html)
- [Linux kernel documentation: Page Table Isolation and PCID](https://www.kernel.org/doc/html/v5.18/x86/pti.html)
- [The Rust Reference: Await expressions](https://doc.rust-lang.org/reference/expressions/await-expr.html)
- [The Go Programming Language: Effective Go, Goroutines](https://go.dev/doc/effective_go)
