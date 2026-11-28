# CSE233 Operating Systems - Assignment 2

Lab 5 C examples: process creation with `fork()`, multi-file compilation and linking, and dynamic library dependencies at runtime.

## Contents

| File | What it shows |
| --- | --- |
| `process_creation` | `fork()` demo: the parent and the child each print their own PID |
| `file1.c`, `file2.c` | Multi-file program: `hello()` is defined in `file1.c` and called from `main()` in `file2.c` |
| `simple_program.c` | Minimal program used to inspect the shared libraries it needs with `ldd` |
| `answers.txt` | Written answers on what the linker and the loader do |
| `Makefile` | Build targets for all the examples |

## Build and run

```bash
make        # build the programs
make run    # run them and print ldd output for simple_program
make clean  # remove the built binaries
```

Requirements: `gcc`, `make`, and Linux.

The compiled binaries `process_creation` and `simple_program` are already in the repo; `make clean && make` rebuilds them.

## Note

`process_creation.c` is not in the repo yet, so `make` stops at that target until the source is added. The other targets build from the included sources.

## License

MIT - see [LICENSE](LICENSE).
