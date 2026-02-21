# Adder Compiler

## Overview
This project implements a simple compiler for the Adder language.  
Adder supports 32-bit integers and three unary operations: `add1`, `sub1`, and `negate`.

## Files
- `src/main.rs` — Rust compiler source code  
- `runtime/start.rs` — Runtime entry point  
- `Makefile` — Build and run tests  
- `test/` — Directory with test `.snek` files  
- `transcript.txt` — Terminal output demonstrating compiler working  

## How to Build and Run
1. Compile a `.snek` file to assembly:

```bash
make test/37.run```

2. Run the compiled program:

```./test/37.run```

## Supported Operations
- Numbers — evaluate to themselves

- add1(e) — evaluate e and add 1

- sub1(e) — evaluate e and subtract 1

- negate(e) — evaluate e and multiply by -1
