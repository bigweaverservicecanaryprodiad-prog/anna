# Anna Benchmarks

This directory contains benchmark comparisons for timely-dataflow and differential-dataflow implementations. These benchmarks were moved from the [Hydro](https://github.com/hydro-project/hydro) repository to consolidate timely/differential-dataflow dependencies.

## Benchmarks

- **timely_fan_in** - Tests data fan-in patterns with multiple input streams
- **timely_fan_out** - Tests data fan-out patterns with multiple output streams
- **timely_join** - Tests join operations with different data types (usize, String)
- **timely_reachability** - Graph reachability computation using both timely and differential-dataflow
- **timely_fork_join** - Fork-join pattern with iterative splitting and merging
- **timely_arithmetic** - Pipeline of arithmetic operations
- **timely_identity** - Pipeline of identity/map operations
- **timely_upcase** - String manipulation benchmarks (uppercase, concatenation)

## Running Benchmarks

```bash
cargo bench
```

## Data Files

- `reachability_edges.txt` - Graph edges for reachability benchmark
- `reachability_reachable.txt` - Expected reachable vertices for validation
