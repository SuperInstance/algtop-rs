# algtop-rs

> Algebraic topology in Rust. Homology, cohomology, and the shape of spaces.

## Features

- **Simplicial complexes** — build and compute with simplicial complexes
- **Homology** — simplicial and singular homology groups
- **Cohomology** — cohomology rings and operations
- **Mayer-Vietoris** — decomposition sequences
- **Poincaré duality** — for closed manifolds
- **Homotopy groups** — fundamental group and higher homotopy
- **CW complexes** — cell complexes and their topology
- **Euler characteristic** — classical and Betti-number based
- **Network topology** — model graphs as simplicial complexes

## Usage

```toml
cargo add algtop-rs
```

```rust
use algtop_rs::simplicial::*;

let mut sc = SimplicialComplex::new();
sc.add_simplex(&[0, 1, 2]);
let homology = sc.homology(3);
for (dim, group) in homology.iter().enumerate() {
    println!("H_{} = {:?}", dim, group);
}
```

## License

MIT OR Apache-2.0

## Proving ground

Measured on the ProArt proving ground, 2026-12-27:

- cargo test on ProArt (CARGO_BUILD_JOBS=2): 76 passed, 0 failed.
- cargo clippy --all-targets: rc=0, 4 warning lines.
- no example/bench in repo; test counts above are the measured record.
