t c# pprof Guide for Go Performance Profiling

## What is pprof?

pprof is Go's built-in profiling tool that collects and analyzes runtime data to identify:

- CPU bottlenecks
- Memory leaks and allocation patterns
- Goroutine leaks
- Lock contention
- Blocking operations

The benchmark server has pprof enabled on `http://localhost:6060`

---

## Quick Start

### 1. Start the Server

```bash
go run main.go
```

### 2. Generate Load (in another terminal)

```bash
# Test the GC-heavy endpoint
echo "GET http://localhost:8080/gc" | vegeta attack -duration=60s -rate=100 > results.bin
```

### 3. Collect and Analyze Profiles

---

## Available Profiles and How to Use Them

### **CPU Profile** - Where is CPU time spent?

**Collect 30 seconds of CPU data:**

```bash
curl http://localhost:6060/debug/pprof/profile?seconds=30 -o cpu.prof
```

**Analyze interactively:**

```bash
go tool pprof cpu.prof
```

**Common pprof commands (once inside):**

```
(pprof) top           # Show top 10 functions by CPU time
(pprof) top20         # Show top 20 functions
(pprof) list <func>   # Show source code of specific function
(pprof) web           # Open interactive graph in browser (requires graphviz)
(pprof) pdf           # Generate PDF (requires graphviz)
```

**One-liner to see top consumers:**

```bash
go tool pprof -top cpu.prof
```

**Generate flamegraph (visual representation):**

```bash
go tool pprof -http=:8081 cpu.prof
# Opens browser with interactive flame graph
```

---

### **Heap Profile** - Memory allocation analysis

**Collect current heap snapshot:**

```bash
curl http://localhost:6060/debug/pprof/heap -o heap.prof
```

**Analyze:**

```bash
go tool pprof heap.prof
```

**Useful commands:**

```
(pprof) top           # Functions allocating most memory
(pprof) top -cum      # Cumulative allocations
(pprof) list <func>   # Source code with allocation info
```

**Compare two heap snapshots (detect memory leaks):**

```bash
# Take first snapshot
curl http://localhost:6060/debug/pprof/heap -o heap1.prof

# Generate load, wait...
echo "GET http://localhost:8080/gc" | vegeta attack -duration=60s -rate=100

# Take second snapshot
curl http://localhost:6060/debug/pprof/heap -o heap2.prof

# Compare
go tool pprof -base=heap1.prof heap2.prof
```

**View in browser:**

```bash
go tool pprof -http=:8081 heap.prof
```

---

### **Allocs Profile** - All allocations (not just live objects)

**Collect:**

```bash
curl http://localhost:6060/debug/pprof/allocs -o allocs.prof
```

**Analyze:**

```bash
go tool pprof -http=:8081 allocs.prof
```

This shows ALL allocations, including those that were freed, giving you a complete picture of allocation patterns.

---

### **Goroutine Profile** - Detect goroutine leaks

**Collect:**

```bash
curl http://localhost:6060/debug/pprof/goroutine -o goroutine.prof
```

**Analyze:**

```bash
go tool pprof goroutine.prof
```

**Check current goroutine count:**

```bash
curl http://localhost:6060/debug/pprof/goroutine?debug=1
```

**Compare snapshots to detect leaks:**

```bash
curl http://localhost:6060/debug/pprof/goroutine -o goroutine1.prof
# ... generate load ...
curl http://localhost:6060/debug/pprof/goroutine -o goroutine2.prof
go tool pprof -base=goroutine1.prof goroutine2.prof
```

---

### **Block Profile** - Where goroutines block

**Enable block profiling (add to your main.go):**

```go
import "runtime"
runtime.SetBlockProfileRate(1)  // Sample every blocking event
```

**Collect:**

```bash
curl http://localhost:6060/debug/pprof/block -o block.prof
```

**Analyze:**

```bash
go tool pprof -http=:8081 block.prof
```

Shows where goroutines spend time waiting on channels, mutexes, etc.

---

### **Mutex Profile** - Lock contention

**Enable mutex profiling (add to your main.go):**

```go
import "runtime"
runtime.SetMutexProfileFraction(1)  // Sample every mutex contention
```

**Collect:**

```bash
curl http://localhost:6060/debug/pprof/mutex -o mutex.prof
```

**Analyze:**

```bash
go tool pprof -http=:8081 mutex.prof
```

---

## Practical Workflow: Finding Performance Issues

### Example 1: CPU Bottleneck in `/gc` endpoint

**Step 1: Start server**

```bash
go run main.go
```

**Step 2: Generate load in another terminal**

```bash
echo "GET http://localhost:8080/gc" | vegeta attack -duration=60s -rate=200 -workers=10 > results.bin &
```

**Step 3: Collect CPU profile (30 seconds) while load is running**

```bash
curl http://localhost:6060/debug/pprof/profile?seconds=30 -o cpu.prof
```

**Step 4: Analyze**

```bash
go tool pprof -http=:8081 cpu.prof
```

You'll see:

- Which functions consume most CPU
- Call graphs showing hot paths
- Flame graphs for visual analysis

### Example 2: Memory Leak Detection in `/gc` endpoint

**Step 1: Take baseline heap snapshot**

```bash
curl http://localhost:6060/debug/pprof/heap -o heap_before.prof
```

**Step 2: Generate sustained load**

```bash
echo "GET http://localhost:8080/gc" | vegeta attack -duration=120s -rate=100 > results.bin
```

**Step 3: Take second snapshot**

```bash
curl http://localhost:6060/debug/pprof/heap -o heap_after.prof
```

**Step 4: Compare to see what grew**

```bash
go tool pprof -http=:8081 -base=heap_before.prof heap_after.prof
```

This shows memory growth - potential leaks will stand out.

### Example 3: Analyzing `/gc` endpoint's allocation pattern

```bash
# Generate load
echo "GET http://localhost:8080/gc" | vegeta attack -duration=30s -rate=100 &

# Collect allocs profile
sleep 5
curl http://localhost:6060/debug/pprof/allocs?seconds=20 -o allocs.prof

# Analyze
go tool pprof -http=:8081 allocs.prof
```

You'll see the 10KB allocations in `gcHeavyHandler` clearly.

---

## Visual Analysis Tools

### Flame Graph (Built-in)

```bash
go tool pprof -http=:8081 cpu.prof
```

Opens browser with:

- **Top** - Table of top consumers
- **Graph** - Call graph visualization
- **Flame Graph** - Width = time/memory, height = call stack depth
- **Source** - Annotated source code
- **Disasm** - Assembly with annotations

### Command-line Quick Views

**Top 10 CPU consumers:**

```bash
go tool pprof -top -nodecount=10 cpu.prof
```

**Top 10 memory allocators:**

```bash
go tool pprof -top -nodecount=10 heap.prof
```

**Function-level detail:**

```bash
go tool pprof -list=gcHeavyHandler heap.prof
```

---

## Understanding pprof Output

### Sample Output Explanation

```
(pprof) top
Showing nodes accounting for 2.5s, 83.33% of 3s total
      flat  flat%   sum%        cum   cum%
     1.2s 40.00% 40.00%      1.5s 50.00%  main.gcHeavyHandler
     0.8s 26.67% 66.67%      0.8s 26.67%  runtime.mallocgc
     0.5s 16.67% 83.33%      0.5s 16.67%  runtime.memmove
```

**Columns explained:**

- `flat`: Time spent in this function only (excluding callees)
- `flat%`: Percentage of total time
- `sum%`: Cumulative percentage
- `cum`: Time spent in this function + all its callees
- `cum%`: Cumulative time percentage

---

## Tips and Best Practices

1. **Profile under load**: Always generate realistic load when profiling
2. **Profile long enough**: 30-60 seconds for CPU, longer for memory
3. **Use comparison**: Compare before/after snapshots to see growth
4. **Focus on top offenders**: 80/20 rule - fix the biggest issues first
5. **Validate fixes**: Profile again after optimization
6. **Use flame graphs**: Visual representation is easier to understand
7. **Save profiles**: Keep profiles for regression testing

---

## Common Patterns to Look For

### Memory Issues

- Rapid heap growth → look at allocs profile
- High GC pressure → reduce allocations
- Growing goroutine count → goroutine leak
- `longLivedData` growing unbounded → fix retention logic

### CPU Issues

- Hot loops → optimize or reduce iterations
- Expensive JSON marshaling → consider alternatives
- Regex compilation in hot path → compile once
- String concatenation in loops → use strings.Builder

### Concurrency Issues

- High block profile → channel or mutex bottleneck
- High mutex profile → lock contention, consider sharding
- Growing goroutines → missing done signals

---

## Integration with Your Benchmark Server

Your server has three endpoints perfect for profiling:

### `/fast` - Baseline (minimal allocations)

```bash
echo "GET http://localhost:8080/fast" | vegeta attack -duration=60s -rate=1000 > results.bin &
curl http://localhost:6060/debug/pprof/profile?seconds=30 -o fast_cpu.prof
go tool pprof -http=:8081 fast_cpu.prof
```

Expected: Very low CPU and memory usage

### `/slow` - I/O simulation (time.Sleep)

```bash
echo "GET http://localhost:8080/slow" | vegeta attack -duration=60s -rate=100 > results.bin &
curl http://localhost:6060/debug/pprof/goroutine -o slow_goroutine.prof
```

Expected: Many goroutines sleeping

### `/gc` - Memory pressure

```bash
echo "GET http://localhost:8080/gc" | vegeta attack -duration=60s -rate=100 > results.bin &
curl http://localhost:6060/debug/pprof/heap -o gc_heap.prof
curl http://localhost:6060/debug/pprof/allocs -o gc_allocs.prof
```

Expected: High allocation rate, GC pressure

---

## Quick Reference

| Profile Type | URL                               | When to Use                          |
| ------------ | --------------------------------- | ------------------------------------ |
| CPU          | `/debug/pprof/profile?seconds=30` | Slow performance, high CPU           |
| Heap         | `/debug/pprof/heap`               | High memory usage, suspected leaks   |
| Allocs       | `/debug/pprof/allocs`             | Understand all allocations           |
| Goroutine    | `/debug/pprof/goroutine`          | Goroutine leaks, concurrency issues  |
| Block        | `/debug/pprof/block`              | Goroutines waiting on channels/locks |
| Mutex        | `/debug/pprof/mutex`              | Lock contention                      |
| Threadcreate | `/debug/pprof/threadcreate`       | Thread creation analysis             |

---

## Further Reading

- Official pprof docs: https://pkg.go.dev/net/http/pprof
- Go blog on profiling: https://go.dev/blog/pprof
- Flame graphs: http://www.brendangregg.com/flamegraphs.html
