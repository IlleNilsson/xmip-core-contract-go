# xmip-core-contract-go

An example, and no part of Xmip: a content contract written in Go, built as
a C shared library a node opens through the module boundary,
`include/xmip_module.h` in
[xmip-core-abi](https://github.com/IlleNilsson/xmip-core-abi) (ADR-0012).

**It embeds the Go runtime in the process that loads it.** cgo builds it with
`-buildmode=c-shared`, and opening that library starts Go's scheduler and
garbage collector inside the host. ADR-0018, amendment 2026-10-05, keeps
every runtime but Rust's and .NET's out of Xmip's own processes unless
configuration invites it, so this shows a module of one's own, never one of
Xmip's. The owner mounted it as an example on 2026-11-28: *Mount them all*.

## What it shows

- `contract.go`: `Judge`, the one function that is the contract's, exported
  to C by cgo. The identity contract holds everything.
- `bridge.c`: what Go cannot write itself, a C table of its own functions.
  It holds the entrypoint, the contract table and the lifecycle as the C
  example in `example/contract-c_cpp` does, and calls `Judge` for the
  verdict.
- `probe.go` and `contract_test.go`: `go test` drives the library as a host
  would, through a probe written in C against the header's own types: a
  foreign ABI version refused, a Stream read three bytes at a time to its
  end, the bound descriptor implied and an unknown key not found.

## Where it stands

Mounted at `example/contract-go` (ADR-0016, amendment 2026-11-28). It needs
Go and a C compiler for cgo, with `module/foundation/abi/include` on the
include path; nothing in the estate builds, tests or loads it yet (open
problem 236).
