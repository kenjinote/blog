---
title: "The Evolution of Garbage Collection (GC)"
description: "From Mark & Sweep to modern ZGC/Shenandoah. A deep dive into the journey from the struggles of manual memory management to the latest technologies achieving millisecond pause times."
date: 2026-09-27T14:20:15+09:00
slug: garbage-collection-history-zgc
categories: ["computer-science", "algorithms"]
tags: ["tech", "garbage-collection", "memory-management", "java", "performance"]
image: eyecatch.jpg
---

# The Evolution of Garbage Collection (GC): From Manual Management to ZGC

In modern software development, being able to program without worrying about memory management is entirely thanks to the evolution of a technology called "Garbage Collection" (GC). Many programming languages widely used today, such as Java, C#, Python, JavaScript, and Go, have some form of garbage collection built-in.

However, the road to this point was by no means smooth. It began in an era where programmers had full control over memory allocation and deallocation, and there has been a history of gradually automating memory management while fighting numerous bugs that arose as programs became more complex.

In this article, we will unravel the history of memory management in computer science, diving deep from the limitations of manual memory management to the evolution of reference counting, mark and sweep, generational GC, G1GC, and the modern marvels of ZGC and Shenandoah, exploring them from the perspectives of algorithms and architecture.

---

## 1. The Era of Chaos: Manual Memory Management and Its Limitations

In environments that do not use tracing garbage collection, such as C and C++, programmers explicitly manage allocation and object lifetimes. Rust uses a different approach, with the compiler checking ownership and borrowing rules.

### The World of `malloc` and `free`

In C, the `malloc` family of functions is used for dynamic memory allocation, and `free` is used for deallocation.

```c
#include <stdlib.h>
#include <stdio.h>

void process_data() {
    // Allocate memory for 100 integers on the heap
    int* data = (int*)malloc(100 * sizeof(int));
    if (data == NULL) {
        // Error handling if memory allocation fails
        return;
    }

    // Process using the data
    for (int i = 0; i < 100; i++) {
        data[i] = i * 2;
    }

    // Free the memory once processing is complete
    free(data);
}
```

The biggest advantages of this approach are "control" and "performance." Programmers explicitly request and release memory. In C, `malloc` usually obtains memory from a process allocator, and `free` returns the block to that allocator; whether the allocator returns it to the OS depends on its implementation and the situation. Explicit control was especially valuable in early computer systems with severe hardware constraints.

### The Three Deadly Sins Caused by Manual Management

However, as software scaled to tens of thousands or millions of lines of code, and multiple threads became intricately intertwined, manual memory management exceeded the limits of human cognition. As a result, serious bugs like the following began to occur frequently.

1. **Memory Leak**
   The problem of forgetting to free allocated memory. When memory leaks occur in server applications running for long periods, available memory gradually decreases, eventually leading to the process being forcibly terminated by the OS (OOM: Out Of Memory).

2. **Dangling Pointers and Use-After-Free**
   A bug where a pointer to a memory region continues to be used even after the memory has been freed using `free`. The freed memory region might have been newly allocated for other data, and accessing or writing to it can destroy completely unrelated data. This became a hotbed for security vulnerabilities (like arbitrary code execution).

3. **Double Free**
   The problem of calling `free` twice on the same memory region. It destroys the internal data structures of the memory allocator (such as the free list), causing crashes and fatal security flaws.

```c
// Example of Use-After-Free
int* ptr = malloc(sizeof(int));
*ptr = 42;
free(ptr);
// ... complex processing ...
*ptr = 100; // DANGER! Writing to an already freed memory region
```

To address these problems, concepts like RAII (Resource Acquisition Is Initialization) and smart pointers were introduced in C++, but garbage collection was born from the idea: "Can't we just take memory management away from the programmer and leave it to the system?"

---

## 2. The First Step Toward Automation: Reference Counting

The first major approach to overcome the limitations of manual memory management was "reference counting." It is still widely used today in Python, PHP, Objective-C/Swift (ARC: Automatic Reference Counting), and C++'s `std::shared_ptr`.

Implementation details vary. CPython and PHP use cycle collectors in addition to reference counting. Swift/Objective-C ARC and C++ `std::shared_ptr` have different mechanics, and their ownership models are not identical.

### Basic Principles of Reference Counting

The following is a simplified model. It is strong references that are counted, not the number of variables. Where and how the counter is maintained depends on the implementation; it may be in an object header or a control block for shared ownership.

- When an object is newly created and assigned to a variable, the count is set to `1`.
- When another variable starts referencing the object, the count is incremented by `+1`.
- When a reference is lost, such as a variable going out of scope, the count is decremented by `-1`.
- When the strong-reference count reaches `0`, no owning strong references remain, and the object is normally destroyed. When and how memory is returned to the operating system depends on the allocator.

```mermaid
graph TD;
    Root1["Root Variable (Scope)"] -- "ref count: 2" --> ObjA["Object A"];
    Root2["Another Variable"] -- "ref count: 2" --> ObjA;
    ObjA -- "ref count: 1" --> ObjB["Object B"];
```

### Pros and Cons of Reference Counting

**Pros:**
1. **Deterministic Deallocation:** Memory is freed the exact moment references drop to zero, making the resource lifecycle easy to predict.
2. **Effect on Pause Time:** Reference counting does not normally require a stop-the-world phase that scans the entire heap. However, counter updates and destruction at zero happen during the operation; cascading deallocations can cause a long pause.

**Cons:**
1. **Counter Update Overhead:** Adding or dropping a reference requires counter bookkeeping. When an object is shared across threads, atomic operations or other synchronization may be needed, and this management cost can affect performance.
2. **Circular References:** Reference counting alone cannot reclaim a cycle that is no longer reachable from outside. A cycle collector or an ownership design that breaks strong-reference cycles is needed.

CPython and PHP use cycle collectors as well. With Swift/Objective-C ARC and C++ `std::shared_ptr`, weak references (such as `std::weak_ptr`) may be needed to break cycles of strong references.

---

## 3. The Challenge of Eradication: Mark and Sweep and Tracing GC

"Tracing Garbage Collection" was what fundamentally solved the circular reference problem and achieved true automated memory management, with its representative algorithm being "Mark and Sweep."

John McCarthy's 1960 paper on LISP describes an early system for automatic memory management. Mark & Sweep is one tracing GC algorithm: it marks reachable objects and reclaims unmarked memory. Modern collectors use different algorithms; for example, Go uses mark-sweep, while V8's major GC uses mark-compact.

### The Concept of Reachability

Unlike reference counting, Mark and Sweep does not track "who is referencing what." Instead, it makes life-or-death decisions based on "whether an object can be reached by tracing from the program's starting points (Reachability)."

The starting points, called **GC Roots**, include the following:
- Local variables on the call stack of the currently executing thread
- Global variables, static variables
- CPU registers

### The Two Phases of Mark and Sweep

As the name suggests, the algorithm consists of two phases:

1. **Mark Phase:**
   Starting from the GC Roots, it follows pointers and marks all accessible objects as "Live." This is often implemented by setting a single bit (mark bit) in the object header.

2. **Sweep Phase:**
   It traverses (sweeps) the entire heap memory from beginning to end. Objects that are not marked are judged to be "garbage that is no longer reachable from the program," and their memory space is reclaimed and returned to the Free List. Marked objects have their marks cleared for the next GC.

```mermaid
graph TD;
    Root["GC Root"] --> Obj1["Object 1 (Marked)"];
    Root --> Obj2["Object 2 (Marked)"];
    Obj1 --> Obj3["Object 3 (Marked)"];
    Obj4["Object 4 (Unmarked / Garbage)"] --> Obj5["Object 5 (Unmarked / Garbage)"];
    Obj5 --> Obj4;
```
*(In the diagram above, Obj4 and Obj5 have a circular reference, but since they cannot be reached from the GC Root, they are collected together as Garbage.)*

### Stop-The-World (STW) and Fragmentation

Mark and Sweep seemed like a perfect method for solving circular references, but it came with significant costs.

The first cost is **Stop-The-World (STW)**.
If application threads (mutators) change object references during marking, a collector may miss live objects. Simple stop-the-world implementations therefore pause application threads during GC to preserve consistency. Pause duration depends on the collector, heap, and application; large heaps can make it substantial.

The second cost is **Memory Fragmentation**.
The sites where garbage is collected during the sweep phase are scattered throughout the heap like Swiss cheese. Even if the total free space is sufficient, large contiguous memory blocks cannot be allocated, resulting in an OutOfMemoryError.

To resolve this, a technique called "Mark and Compact" was introduced. By moving (compacting) live objects to one side of the memory space, it creates a massive contiguous free space. However, because the locations (memory addresses) of objects change, all pointers referencing those objects must be rewritten, causing an even longer STW.

---

## 4. The Birth of Generational GC and the Introduction of Heuristics

To overcome the inefficiency of "scanning the entire heap every time" in Mark and Sweep, "Generational Garbage Collection" was devised. This can be considered one of the most successful heuristics (optimizations based on rules of thumb) in computer science.

### Weak Generational Hypothesis

Researchers from companies like IBM profiled the memory of various applications and discovered a powerful rule:

**"Most newly allocated objects become unneeded (die) very quickly."**
**"Older objects tend to survive for a long time."**

For example, strings created temporarily in a loop or DTO objects storing method return values become garbage within a few milliseconds. On the other hand, cached data or connection pools survive until the application terminates.

### Splitting the Heap: Young and Old

Based on this hypothesis, Generational GC logically divides the heap memory.

1. **Young Generation:**
   The place where newly created objects are initially allocated. The Young area is further divided into an "Eden space" and two "Survivor spaces (From/To)."
   Objects are first allocated in Eden. When Eden fills up, a **Minor GC** occurs.
   Minor GC performs mark and copy only within the Young generation. Surviving objects move to a Survivor space, and only objects that survive several Minor GCs (accumulate age) are promoted to the Old generation as "long-lived objects."
   Because there are many short-lived objects, the number of surviving objects in the Young generation is very small, allowing the copying to finish quickly and keeping STW times extremely short.

2. **Old Generation (Tenured):**
   The area where long-surviving objects are placed. In classic generational collectors, collection of the Old generation or the whole heap depends on occupancy, available space, and collector-specific conditions. The rule "Old fills up, then Full GC" is a simplification; the terms Major GC and Full GC and their triggers vary by collector.
   A Full GC can take time. Generational collection reclaims short-lived objects in the Young generation and aims to reduce how often the Old generation needs collection, but actual frequency depends on the application and collector.

```mermaid
graph TD;
    subgraph "Young Generation"
    Eden["Eden Space"]
    S0["Survivor 0 (From)"]
    S1["Survivor 1 (To)"]
    end
    subgraph "Old Generation"
    Old["Tenured Space"]
    end
    Eden -- "Minor GC (Survive)" --> S0;
    S0 -- "Minor GC (Survive)" --> S1;
    S1 -- "Age Threshold Reached" --> Old;
```

### Optimization via Card Table

There was another technical challenge to realizing Generational GC: "If an object in the Old generation references an object in the Young generation, how can we safely execute a GC solely on the Young generation (Minor GC)?" Tracing only from the GC roots would necessitate scanning the entire Old generation.

To resolve this, a data structure called a "Card Table" was introduced. The Old generation is divided into small pages (cards), and a Write Barrier records a card as "Dirty" when a reference from Old to Young is written. A Minor GC scans these Dirty cards in addition to the GC roots, reducing the need to scan the entire Old generation every time.

With the advent of Generational GC (such as CMS: Concurrent Mark Sweep), Java gained an overwhelming market share in the enterprise space.

---

## 5. Handling Massive Heaps: The Rise of G1GC (Garbage-First GC)

As memory prices dropped and server memory capacities grew massively from gigabytes to tens or hundreds of gigabytes, the traditional Generational GC architecture faced a new wall.
When a Full GC occurs on a heap of tens of gigabytes, even when using a concurrent GC like CMS, STW pauses measuring in seconds would occur when resolving fragmentation (compaction).

To solve this, **G1GC (Garbage-First GC)** was adopted as the default GC starting from Java 9.

### Region-Based Architecture

The biggest feature of G1GC is that it abandoned the traditional physical division of massive contiguous memory spaces into "Young" and "Old" generations.
Instead, it divided the entire heap into thousands of small areas called "Regions," typically 1MB to 32MB in size, resembling squares on a chessboard.

Each region dynamically takes on the role of Eden, Survivor, or Old.

### The Meaning of "Garbage-First" and Predictive Modeling

The name "Garbage-First" comes from its collection strategy.
Through concurrent marking (performing mark processing alongside application execution), G1GC is constantly calculating "how much garbage is in each region (how few live objects there are)."

During GC, instead of compacting the entire heap at once, G1GC **"prioritizes collecting regions that contain the most garbage and are highly efficient to collect (have few live objects)."**

Furthermore, G1GC features soft real-time capabilities, attempting to adhere to a "pause time target" specified by the user (e.g., 200 milliseconds). Based on historical GC statistical data, it heuristically calculates "how many regions can be collected (copied) this time within 200 milliseconds" and dynamically determines the number of regions to collect (CSet: Collection Set).

This allows a pause-time target to be set, but the target is not a guarantee. Actual pauses vary with factors such as the root set, collection set, and heap state.

---

## 6. The Zenith of Modern GC: The Millisecond World Forged by ZGC and Shenandoah

G1GC improved large-heap collection by selecting regions and offering a pause-time goal, but it does not eliminate pauses, and pause time does not simply grow in proportion to heap size. Actual pauses depend on the work being done, the root set, and the application workload. ZGC and Shenandoah are designed to perform more of this work concurrently and keep pauses short.

ZGC and Shenandoah are low-latency collectors that perform much of their work concurrently with the application. The Oracle JDK 24 guide says ZGC does not stop application threads for more than one millisecond. The OpenJDK Shenandoah guide says pauses are largely dominated by scanning and updating the root set. These are performance characteristics, not hard real-time deadline guarantees.

### Concurrent Relocation

In a stop-the-world compacting collector, moving objects requires updating references so the application does not follow stale addresses. The application threads are paused during this work; otherwise, they could access an object at its old address.

ZGC and Shenandoah perform much of object relocation and reference updating concurrently with the application. This keeps pauses short, but does not eliminate them: brief pauses can still be needed for setup, root-set scanning and updating, and coordination between threads.

### ZGC's Core Technology: Colored Pointers and Load Barriers

ZGC, spearheaded by Oracle, employs a technology called **Colored Pointers** that uses characteristics of 64-bit architectures. In JDK 24 and later, ZGC is generational; its non-generational mode was removed (JEP 490).

In the colored-pointer scheme used by ZGC on supported 64-bit configurations, 44 bits are used for addresses, allowing an address space of up to 16 TB. The usable range depends on the JVM implementation and platform. The diagram below is a simplified illustration of this design.
These color bits record states such as "Is this pointer already marked?" or "Is the object this pointer refers to being relocated?"

```
[ Unused ] [ Marked0 ] [ Marked1 ] [ Remapped ] [ Finalizable ] [   Object Address (44 bits)   ]
   ...          1           0           0              0        1010101010101010...
```

When an object reference is loaded, JIT/compiler-generated code applies a load barrier to inspect the pointer metadata. The barrier is implemented with machine instructions, but it is misleading to describe it as a tiny assembly instruction dynamically inserted at every source-code read.

**How the Load Barrier Works:**
1. An application thread reads a pointer.
2. It checks the "color (metadata)" of the pointer.
3. If the object is "being moved to another location by the GC (or has been moved, but this pointer still points to the old address)," the load barrier intervenes.
4. It looks up the "Forwarding Table" managed by ZGC and retrieves the correct new address.
5. It rewrites the pointer itself to the new address (Self-Healing) and returns the object at the new address to the application.

With this self-healing mechanism, application threads can reach the correct object while GC threads relocate objects. Oracle guidance says ZGC pause times are independent of heap size, but that does not mean identical pauses for every heap size; root processing and workload still affect them. The OpenJDK Shenandoah guide likewise says root-set scanning and updating largely determine its pauses.

### Shenandoah's Core Technology: Brooks Pointers

Shenandoah GC, driven by Red Hat, also achieves concurrent relocation, but its approach is different.

Shenandoah places a forwarding pointer called a **Brooks Pointer** before the header region of every object.
Normally, this pointer points to "itself." However, when the GC begins copying an object to a new region, it atomically rewrites the old object's Brooks Pointer to the "new object's address."

By always routing through this Brooks Pointer when the application reads or writes to an object (Read Barrier / Write Barrier), it transparently guides access to the new object even while it is being moved.

---

## Conclusion: The Future of Memory Management

Beginning with the era of chaos with C's `malloc/free`, to Mark and Sweep born in LISP, Generational GC that supported the enterprise, G1GC taming massive heaps, and ZGC and Shenandoah achieving extreme low latency.

The history of garbage collection is also a history of attempts to manage software complexity. Modern collectors use hardware and algorithmic advances to perform much of their work concurrently and keep pauses short. Brief pauses can still be needed for root processing and coordination, so it is not accurate to say that fully concurrent, stop-free GC has become a reality.

While other approaches like static memory management via "compile-time ownership models" like Rust are emerging, garbage collection will continue to be an indispensable infrastructure in large-scale applications dealing with dynamic and complex object graphs.
Perhaps it is worth taking a moment occasionally to reflect on the algorithms of GC, quietly but with transcendent skill, continuing to manage memory in the background.

---
*References: [McCarthy's 1960 Lisp paper](https://www-formal.stanford.edu/jmc/recursive/), [Go GC guide](https://go.dev/doc/gc-guide), [V8 GC article](https://v8.dev/blog/trash-talk), [Oracle JDK 24 ZGC guide](https://docs.oracle.com/en/java/javase/24/gctuning/z-garbage-collector.html), [OpenJDK Shenandoah performance guidelines](https://wiki.openjdk.org/display/shenandoah/Main), [JEP 333](https://openjdk.org/jeps/333), [JEP 189](https://openjdk.org/jeps/189), [JEP 439](https://openjdk.org/jeps/439), and [JEP 490](https://openjdk.org/jeps/490).*
