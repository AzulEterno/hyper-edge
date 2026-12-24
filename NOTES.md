# hyper-edge: purpose and attribution

This repository is an independent development fork of
[hyper](https://github.com/hyperium/hyper), based on upstream
1.13.1. Its purpose is to evaluate and carry selected fixes and improvements
while we eagerly wait for them to land upstream and appear in official releases.

We do not want to take credit for the upstream project or for fixes written by
other contributors. Credit belongs to the original authors and pull-request
authors. Our role here is integration, testing, and temporary maintenance;
renaming a package or carrying a patch does not make that work our own.

Preserve upstream copyright notices, licenses, author attribution, and commit
history. Record the original pull request and commit when carrying a change.
When an official release includes a carried fix, update the upstream base and
remove the redundant local patch. This is not an official Hyperium release or
an endorsement by its maintainers.

## Package identity

The Cargo package is named `hyper-edge`. Its Rust library target remains `hyper`
so existing source imports and upstream tests can retain their familiar names.
The package version currently matches the upstream base; the distinct package
name identifies this fork. Upstream documentation links describe the upstream API.

These development checkouts use sibling path dependencies where needed:
`hyper-util-edge` uses `hyper-edge`, and `hyper-edge` uses `hyper-h2-edge`.
Dependency aliases preserve the source names `hyper` and `h2`. Consumers must
select the renamed packages explicitly; they do not automatically replace the
original crates elsewhere in a dependency graph.

## Upstream correctness fix

Carry [hyperium/hyper#4233](https://github.com/hyperium/hyper/pull/4233),
commit `3d1547cbec5b843b0bfd1fbebf93e12002add535`: finish flushing both Hyper and
transport buffers before HTTP/1 upgrade handoff. The earlier conditional flush missed
transport-owned bytes. Both upstream regressions live in `src/tests/upgrade_flush.rs`.
