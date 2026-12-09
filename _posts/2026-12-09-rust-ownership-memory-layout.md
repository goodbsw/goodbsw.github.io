---
layout: default
title: "Understanding Rust Ownership Through Memory Layout and Compiler Experiments"
permalink: /posts/rust-ownership-memory-layout/
---

# Understanding Rust Ownership Through Memory Layout and Compiler Experiments

*An infrastructure engineer's journey into Rust and high-performance data processing.*

## Introduction

As a Site Reliability Engineer, I have spent much of my career operating production infrastructure, investigating memory pressure, troubleshooting performance issues, and improving system reliability.

However, operating infrastructure software and building it require different perspectives.

As part of my transition toward infrastructure software engineering, I have started exploring Rust through small, practical experiments. My long-term goal is to build a telemetry processing engine and understand the engineering decisions behind systems such as Vector.

My first investigation focuses on a fundamental question:

**How does Rust manage dynamically allocated memory without relying on a garbage collector?**

Rather than approaching ownership purely as a language feature, I wanted to understand its relationship with memory layout, resource management, and data movement.

## 1. What Does a Rust String Actually Store?

Consider the following program:

```rust
fn main() {
    let s = String::from("hello");

    println!("Stack address: {:p}", &s);
    println!("Heap address:  {:p}", s.as_ptr());

    println!("String size:   {}", std::mem::size_of_val(&s));
    println!("Length:        {}", s.len());
    println!("Capacity:      {}", s.capacity());
}
```

I ran this experiment using Rust 1.95.0 on an Apple Silicon machine.

The observed output was:

```text
Stack address: 0x16cec5f60
Heap address:  0x102fd9d80
String size:   24
Length:        5
Capacity:      5
```

At first glance, a 24-byte String containing only five bytes of text might seem surprising.

The explanation is that a Rust String manages three pieces of information:

| Component | Purpose | Size on the tested platform |
|---|---|---:|
| Pointer | Address of the allocated buffer | 8 bytes |
| Length | Number of bytes currently used | 8 bytes |
| Capacity | Available buffer capacity | 8 bytes |
| Total | String object | 24 bytes |

The actual UTF-8 string data resides in a separately allocated buffer.

Conceptually, the relationship looks like this:

```text
String object
+-----------------------+
| Pointer               |------+
| Length:   5           |      |
| Capacity: 5           |      |
+-----------------------+      |
                               v
Heap allocation
                         +-----------+
                         | h e l l o |
                         +-----------+
```

The diagram represents the logical structure, not a guaranteed physical field ordering.

An important distinction is that `size_of_val()` reports the size of the String object itself. It does not recursively include the memory owned by the object.

## 2. Does a Longer String Require a Larger String Object?

To investigate further, I changed the input:

```rust
let s = String::from("hello world");
```

The observed output included:

```text
Stack address: 0x16b649f60
Heap address:  0x104e4da90
String size:   24
Length:        11
```

The string length increased from five to eleven bytes, but the String object remained 24 bytes.

| Input | String object size | Data length |
|---|---:|---:|
| hello | 24 bytes | 5 bytes |
| hello world | 24 bytes | 11 bytes |

This experiment illustrates the difference between the size of an object and the size of the dynamically allocated data it owns.

The pointer still occupies the same amount of space. The length and capacity fields still use the same integer type. Only their stored values and the underlying buffer requirements may change.

For infrastructure software, this distinction matters when estimating the memory footprint of buffered events.

Measuring the size of an event structure alone may significantly underestimate the memory consumed by its dynamically allocated payloads.

## 3. Ownership Transfer and Compiler-Enforced Safety

Next, I tested what happens when a String is assigned to another variable.

```rust
fn main() {
    let s1 = String::from("hello");
    let s2 = s1;

    println!("s1: {}", s1);
    println!("s2: {}", s2);
}
```

Running:

```bash
cargo check
```

produced the following compiler error:

```text
error[E0382]: borrow of moved value: `s1`
```

The compiler also identified the ownership transfer:

```text
value moved here
```

This occurs because String does not implement the Copy trait.

Assigning `s1` to `s2` transfers ownership instead of creating an independent copy of the string data.

Conceptually:

```text
Before move:

s1 (owner) ------> Heap buffer

After move:

s1 (moved)

s2 (owner) ------> Same heap buffer
```

The original variable can no longer be used unless it is appropriately reinitialized.

This is a compile-time restriction, not a runtime ownership check.

The program is rejected before it can execute the invalid operation.

## 4. Why Ownership Matters for Memory Safety

A dynamically allocated buffer must eventually be released.

If two independent owners were allowed to manage the same allocation without coordination, both could attempt to release it.

That could result in a double-free error.

Rust prevents this particular problem through its ownership rules.

When ownership is transferred, the previous owner no longer has responsibility for destroying that value. Under normal scope-based destruction, the current owner is responsible for releasing its resources.

This design provides deterministic resource management without requiring a tracing garbage collector.

The principle extends beyond memory. Resource ownership is also relevant to file descriptors, network connections, and synchronization primitives.

## 5. Implications for Telemetry Processing Systems

Consider a simplified telemetry processing pipeline:

```text
Source
   |
   v
Transform
   |
   v
Sink
```

Each event may contain a dynamically allocated payload.

If every processing stage independently copied that payload, the system could incur additional allocation and memory-copying costs.

Ownership transfer provides a way to hand an event to another processing stage without requiring a deep copy of its String payload.

For example, consider a hypothetical workload:

- 100,000 events per second
- 4 KiB payload per event
- One unnecessary deep copy per event

The additional logical payload-copy volume would be approximately:

```text
100,000 × 4,096 bytes
= 409,600,000 bytes/second
≈ 390.63 MiB/second
```

This is a theoretical calculation, not a benchmark result.

Actual CPU overhead, memory bandwidth consumption, and throughput would depend on the allocator, processor architecture, workload, compiler optimizations, and surrounding implementation.

Nevertheless, it demonstrates why ownership and allocation strategies deserve attention when designing high-throughput infrastructure software.

## 6. What These Experiments Demonstrate—and What They Do Not

The experiments directly confirmed that:

- A String object occupies 24 bytes on the tested ARM64 platform.
- The object address differs from the address of its string data.
- Increasing the string length from five to eleven bytes did not increase the String object's size.
- Rust rejects borrowing a String after its ownership has been transferred.

The experiments did not directly measure:

- The runtime cost of moving or cloning a String.
- Actual allocator overhead.
- The timing of heap deallocation.
- End-to-end telemetry processing throughput.

These will require additional experiments.

## Conclusion

Rust ownership initially appeared to be a language-specific constraint.

After examining its relationship with memory layout and compiler behavior, I began to see it as a resource management model with important implications for infrastructure software.

My main takeaway is that understanding ownership requires distinguishing three separate concepts:

- Where data is stored.
- Who owns the data.
- When its resources can be released.

These distinctions will become increasingly important as I move from small Rust programs toward building concurrent, resource-bounded telemetry processing pipelines.

The next step is to investigate Copy, Clone, and the cost of moving data through a system.

## References

- [The Rust Programming Language — Understanding Ownership](https://doc.rust-lang.org/book/ch04-01-what-is-ownership.html)

- [Rust Standard Library — String](https://doc.rust-lang.org/std/string/struct.String.html)

- [Rust Compiler Error E0382](https://doc.rust-lang.org/error_codes/E0382.html)

- [Vector](https://github.com/vectordotdev/vector)
