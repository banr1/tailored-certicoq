# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

CertiCoq is a verified compiler for Gallina (Coq's specification language) targeting Clight (C subset). It supports two backends: C code generation via Clight and WebAssembly generation.

## Build Commands

```bash
# Full build (theories + libraries)
make all

# Build the CertiCoq plugin (requires theories)
make plugin

# Build vanilla plugin variant (no optimizations)
make cplugin

# Build C runtime support
make runtime

# Build bootstrapped compiler
make bootstrap

# Install everything
make install

# Clean build artifacts
make clean
```

## Dependencies

Requires: Coq 8.20, OCaml >= 4.13, coq-compcert 3.14, coq-equations 1.3.1+8.20, coq-metacoq-erasure-plugin 1.3.4+8.20, coq-wasm 2.2.0

Install via opam:
```bash
git submodule update --init
opam pin -n -y submodules/metacoq
opam pin -n -y .
opam install coq-certicoq
```

## Testing

```bash
# Run benchmark suite (compiles tests.v and executes)
make -C benchmarks all

# Run just benchmarks compilation
make -C benchmarks tests

# Build executables from generated C
make -C benchmarks exec

# Run benchmarks (default 10 iterations)
make -C benchmarks run

# Run WebAssembly tests
make -C benchmarks run_wasm
```

## Architecture

### Compilation Pipeline

1. **MetaCoq Reification** - Coq AST → Template-Coq AST
2. **LambdaBoxMut** (`theories/LambdaBoxMut/`) - Mutual inductive lambda box representation
3. **LambdaBoxLocal** (`theories/LambdaBoxLocal/`) - DeBruijn indices as N, let-binds global definitions
4. **LambdaANF** (`theories/LambdaANF/`) - Administrative Normal Form transformation (60+ files)
5. **Codegen** (`theories/Codegen/`) - C code generation via Clight
6. **CodegenWasm** (`theories/CodegenWasm/`) - WebAssembly backend

The toplevel pipeline is in `theories/Compiler/pipeline.v`.

### Key Directories

- `theories/` - Coq implementation of the compiler
- `plugin/` - Main CertiCoq plugin (optimized extraction)
- `cplugin/` - Vanilla plugin (no OCaml optimizations)
- `runtime/` - C runtime support (GC, primitives)
- `benchmarks/` - Test suite and performance benchmarks
- `bootstrap/` - Self-compiled CertiCoq plugins
- `libraries/` - Utility libraries (maps, hash maps)

### Plugin Usage

```coq
From CertiCoq.Plugin Require Import CertiCoq.

(* Basic compilation *)
CertiCoq Compile definition_name.

(* With optimizations *)
CertiCoq Compile -ext "_opt" definition_name.

(* Generate glue code for FFI *)
CertiCoq Generate Glue -file "glue_name" [ type1, type2 ].

(* Show help *)
CertiCoq -help.
```

Output: `FullyQualified.Name.c` file in current directory, compilable with gcc or CompCert.

## Adding Compiler Phases

When adding a new phase, update `../_PluginProject` with .ml/.mli files (lowercase first letter) and add module name to `certicoq_plugin.mllib` respecting dependency order. Rebuild with:
```bash
make -f Makefile.plugin clean && make -f Makefile.plugin all
```
