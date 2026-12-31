# opeyml

`opeyml` is a declarative macro library (`macro_rules!`-only, zero `unsafe`) for manipulating `serde_yaml::Value` trees in Rust without runtime path parsing.

It lowers YAML path expressions (`.foo.bar[3].baz`) directly into inline `serde_yaml::Value` reference traversals, `Mapping::entry` chains, and statically sized container allocations at compile time—providing both **auto-vivification** (Genesis Mode) and **non-destructive validated access** (Strict Mode) with zero procedural macro overhead.

> **Note:** `opeyml` is the YAML counterpart to [`opejson`](https://github.com/rhetro/opejson), sharing the same declarative macro architecture and API split for `serde_yaml::Value`.

## Design Philosophy

1. **Zero Runtime Path Parsing:** Traditional dynamic path utilities tokenize path strings at runtime. `opeyml` expands path declarations directly into inline `get` / `get_mut` and `Mapping::entry` chains at compile time, with no intermediate path representation, no dynamic dispatch, and zero `unsafe` code.
2. **Static Capacity Forging:** When assigning literal sequences (`[...]`) or mappings (`{ k: v, ... }`), `opeyml` counts elements at compile time and pre-allocates `Vec::with_capacity` and `serde_yaml::Mapping::with_capacity` to minimize incremental reallocations.
3. **Explicit Mode Separation:** Permissive tree construction (`opeyml::genesis`) and validated operations on existing paths (`opeyml::strict`) are separated into distinct modules to prevent accidental data loss.

## Installation

Add `opeyml` and `serde_yaml` to your `Cargo.toml`:

```toml
[dependencies]
opeyml = "0.1.1"
serde_yaml = "0.9"
```

## Architectural Boundaries

### 1. Genesis Mode (`opeyml::genesis::*`)

Designed for structural creation, expansion, and merging:

* **`suture!`**: Safe auto-vivification. Creates missing mappings/sequences through `Null` slots; stops without overwriting existing scalars.
* **`force_suture!`**: Destructive auto-vivification. Overwrites incompatible intermediate scalars or containers to construct the target path.
* **`implant!`**: Null-only assignment. Writes only when the target is missing or `Null`, preserving existing non-`Null` values.
* **`graft!`**: Structural merge/append. Extends `Mapping`s, appends `Sequence`s, or replaces mismatched types.
* **`mesh!`**: Pre-allocated multi-dimensional sequence deployment (`Vec::with_capacity` at each dimension).
* **`acquire!`**: Checked read returning `Result<&Value, opeyml::Error>` (`Error::PathNotFound` with the requested path on failure).

### 2. Strict Mode (`opeyml::strict::*`)

Designed for non-destructive probing and validated updates on existing paths:

* **`biopsy!`**: Read-only probe returning `Option<&Value>` with zero path-parsing overhead.
* **`incise!`**: Strict write returning `Option<()>`. Succeeds only if the full path already exists.
* **`excise!`**: Removes and returns a mapping entry or sequence element (`Option<Value>`).

## Quick Start

### Deep Mutation (Genesis)

```rust
use opeyml::genesis::*;
use serde_yaml::Value;

fn main() {
    let mut doc = Value::Null;

    // Automatically builds intermediate mappings and sequences
    suture!(doc, .metadata.name = "nginx");
    suture!(doc, .spec.containers[0].image = "nginx:latest");

    // Appends to the sequence
    graft!(doc, .spec.containers[0].env = [ { "RUST_LOG": "debug" } ]);
}
```

### Precision Read & Write (Strict)

```rust
use opeyml::strict::*;
use serde_yaml::Value;

fn main() {
    let mut doc = Value::Null;

    // Read-only probe (no path parsing)
    if let Some(version) = biopsy!(&doc, .system.kernel.version) {
        println!("Kernel: {}", version.as_str().unwrap());
    }

    // Strict update (returns None if the path does not exist)
    let _ = incise!(doc, .system.kernel.version = "6.2.0");
}
```

## Heterogeneous Key Routing

`opeyml` supports mixing identifiers, literals, numeric YAML keys, sequence indices, and runtime expressions in a single path:

* `.ident` — Identifier key (`.metadata`)
* `."literal"` — String literal key (`."http-status"`)
* `.404` — Numeric mapping key (`.404`)
* `.(expr)` — Dynamic runtime expression (`.(var_name)`)
* `[index]` — Sequence index (`[0]`, cast via `as usize`)

```rust
use opeyml::genesis::*;
use serde_yaml::Value;

fn main() {
    let mut doc = Value::Null;
    let trace_id = "x-request-id";

    // Mix identifiers, dynamic variables, and numeric keys in a single path
    suture!(doc, .metadata.annotations.(trace_id) = "0xdeadbeef");
    suture!(doc, .openapi.responses.404.description = "Not Found");
}
```

## Comparison with Standard `serde_yaml`

| Operation | Standard `serde_yaml::Value` | `opeyml` |
| :--- | :--- | :--- |
| **Deep Path Write** | 10+ lines of `match` / `as_mapping_mut` | `suture!(doc, .a.b.c = 1);` |
| **Safe Read** | Nested `if let` chains | `biopsy!(&doc, .a.b.c)` |
| **Strict Update** | Manual `Option` checks | `incise!(doc, .a.b.c = 1);` |
| **Sequence Append** | `.as_sequence_mut().unwrap().push(...)` | `graft!(doc, .arr = [1]);` |
| **Multi-Dim Sequence** | Hand-written loops / nested `vec!` | `mesh!(doc, [3][3]);` |

## Testing & Performance

* **Test Coverage:** 18 integration tests + 3 doc-tests covering heterogeneous keys, multi-entry capacity forging, auto-vivification, type transitions, and extreme sequence gaps.
* **Throughput** (`cargo test --release --test benchmark_test -- --nocapture` on AMD Ryzen 5 7430U, 6C/12T, 16GB DDR4-3200):
  * **256-Level Deep Penetration:** `314.9 µs`
  * **100,000 Massive Sutures:** `36.84 ms`
  * **Aggregate Throughput:** `~2,698,499 operations/sec`
  * **1,000,000 Nodes `mesh!` Allocation:** `36.39 ms`
  * **100,000 Sequential `graft!` Appends:** `21.41 ms`
  * **100,000 Destructive `force_suture!` Overwrites:** `16.80 ms`

*Note: Runtime cost is bounded by `serde_yaml::Mapping` (`IndexMap`) allocations and lookups, as path routing is fully lowered at compile time.*

## License

This project is licensed under either of

* Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE) or [http://www.apache.org/licenses/LICENSE-2.0](http://www.apache.org/licenses/LICENSE-2.0))
* MIT license ([LICENSE-MIT](LICENSE-MIT) or [http://opensource.org/licenses/MIT](http://opensource.org/licenses/MIT))

at your option.
