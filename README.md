# push_swap

A C program that sorts a list of integers using two stacks and a small fixed set of operations, and prints the operations it used.

This is a 42 school project.

## Overview

`push_swap` takes integers as arguments and puts them on stack `a`. Stack `b` starts empty. The program prints a sequence of stack operations that leaves `a` sorted in ascending order (smallest on top). The goal is to sort with as few operations as possible.

The stacks are singly linked lists. Very small inputs get hand-written routines. Larger inputs use a binary LSD radix sort on the rank of each number, which needs only `pb`, `pa` and `ra`.

## Operations

All eleven operations are implemented in `src/operations*.c`:

| Op | Effect |
|----|--------|
| `sa` / `sb` | Swap the top two elements of `a` / `b` |
| `ss` | `sa` and `sb` together |
| `pa` | Move the top of `b` onto `a` |
| `pb` | Move the top of `a` onto `b` |
| `ra` / `rb` | Rotate `a` / `b` up (top goes to the bottom) |
| `rr` | `ra` and `rb` together |
| `rra` / `rrb` | Rotate `a` / `b` down (bottom goes to the top) |
| `rrr` | `rra` and `rrb` together |

The sorting code itself only emits `sa`, `pa`, `pb`, `ra` and `rra`.

## How it works

```mermaid
flowchart TD
    A[check_errors: validate every token] --> B[ps_parse: build stack a]
    B --> C{duplicates?}
    C -- yes --> E[print Error to stderr, exit 1]
    C -- no --> D[set_idx: replace values by rank 0..n-1]
    D --> F{already sorted?}
    F -- yes --> G[print nothing]
    F -- no --> H{size}
    H -- 2 --> I[sa]
    H -- 3 --> J[sort_three]
    H -- 4 --> K[sort_four]
    H -- 5 --> L[sort_five]
    H -- 6 or more --> M[sort_radix]
```

- **3 numbers** (`sort_three`): compares the three values and applies one of five fixed sequences (`sa`, `ra`, `rra`, `sa`+`ra`, or `sa`+`rra`). At most 2 operations.
- **4 numbers** (`sort_four`): rotates down with `rra` until the minimum is on top, pushes it to `b`, sorts the remaining three, then pushes it back.
- **5 numbers** (`sort_five`): twice, finds the minimum and brings it to the top using `ra` if it is in the upper half or `rra` otherwise, then pushes it to `b`. It sorts the last three and pushes both back with `pa`.
- **6 or more numbers** (`sort_radix`): each value is first replaced by its rank (`set_idx`), so negative numbers and large gaps do not matter. For every bit of the largest rank, from least to most significant, the program walks through all of `a`: elements with that bit set are rotated (`ra`), elements with the bit clear are pushed to `b` (`pb`). Then everything in `b` is pushed back (`pa`). After the last bit, `a` is sorted.

## Build

Requirements: a C compiler (`cc`) and `make`. The `libft` and `ft_printf` libraries are included in `libs/` and are built by the main Makefile.

```sh
git clone https://github.com/Tuncayarda/push_swap.git
cd push_swap
make
```

> [!WARNING]
> On macOS with Apple clang 21, plain `make` fails. `-Werror` turns a `-Wmisleading-indentation` warning in `src/error_handler.c` into an error. Until that line is fixed, build with:
>
> ```sh
> make CFLAGS="-Wall -Wextra -Werror -Wno-misleading-indentation"
> ```

The binary is `./push_swap`. Other targets: `make clean`, `make fclean`, `make re`.

## Usage

Numbers can be passed as separate arguments or as one quoted string separated by spaces.

```
$ ./push_swap 4 2 5 1 3
rra
rra
pb
ra
ra
pb
ra
pa
pa
```

```
$ ./push_swap "3 2 1"
sa
rra
```

Counting operations for 100 random numbers:

```
$ ARG=$(python3 -c "import random; print(*random.sample(range(-1000, 1000), 100))"); ./push_swap $ARG | wc -l
    1084
```

### Error handling

On invalid input the program prints `Error` to stderr and exits with status 1. Tested behaviour:

| Input | Result |
|-------|--------|
| `./push_swap 1 2 2` (duplicate) | `Error` |
| `./push_swap 1 abc 3` (non-numeric) | `Error` |
| `./push_swap 1 - 2` / `./push_swap 1 +-2` | `Error` |
| `./push_swap 2147483648` / `./push_swap -2147483649` (outside `int`) | `Error` |
| `./push_swap ""` or an argument with only spaces | `Error` |
| `./push_swap` (no arguments) | `Error` |
| `./push_swap 2147483647 -2147483648 0` | `ra` |
| `./push_swap +5 -3` (explicit sign) | `sa` |
| `./push_swap 1 2 3` (already sorted) or a single number | no output, exit 0 |

## Measured operation counts

| Numbers | Runs | Average | Worst |
|--------:|-----:|--------:|------:|
| 3 | 100 | 1.3 | 2 |
| 5 | 100 | 7.3 | 10 |
| 100 | 100 | 1084 | 1084 |
| 500 | 100 | 6784 | 6784 |

How this was measured: a Python script generated 100 inputs per size, each a random sample of distinct integers from -100000 to 99999. It ran `push_swap` on each input, counted the output lines, and replayed the operations on a simulated pair of stacks to confirm that `a` ended sorted and `b` empty. All 400 runs sorted correctly. I also tested every permutation of 3, 4 and 5 elements. All of them sort correctly, with a worst case of 2, 7 and 10 operations.

For 6 or more numbers the count depends only on the input size, not on the order. Radix always does the same number of passes and touches every element in each pass. The only exception is input that is already sorted, which produces no output.

## Project structure

```
inc/push_swap.h       stack type and prototypes
src/push_swap.c       main and size-based dispatch
src/error_handler*.c  argument validation and duplicate check
src/parse.c           arguments -> linked list
src/algorithms.c      sort_three, sort_four, sort_five
src/radix.c           radix sort for 6+ elements
src/operations*.c     the eleven stack operations
src/stack_utils*.c    list helpers, rank indexing, is_sorted
libs/                 libft and ft_printf
```

## Known limitations

- Calling the program with no arguments prints `Error` instead of printing nothing.
- For larger inputs the operation count is fixed (1084 for 100 numbers, 6784 for 500). The radix approach does not take advantage of partially sorted input, and the combined operations `ss`, `rr` and `rrr` are never used.
- There is no checker program in this repository.
