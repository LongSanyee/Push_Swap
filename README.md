# Push Swap

**C · Linked lists · Sorting algorithms**

Sort a stack of distinct integers using a second stack and a small instruction set. The program prints the operations, so a separate checker can replay them and verify the result.

## Run the sorter and checker

```sh
cd pushswap
make
make bonus
./push_swap 3 2 1
```

For this input the program prints `ra` followed by `sa`.

| Step | Stack A, top first | Stack B |
| --- | --- | --- |
| Start | 3, 2, 1 | Empty |
| `ra` moves the top to the bottom | 2, 1, 3 | Empty |
| `sa` swaps the first two values | 1, 2, 3 | Empty |

Try a longer sequence and count its instructions.

```sh
set -- 7 -3 42 0 9 1 4
./push_swap "$@" | ./checker "$@"
./push_swap "$@" | wc -l
```

The checker prints `OK` when A is sorted and B is empty.

## How the sorter chooses moves

- [Input and dispatch](pushswap/src/main.c) build the stacks and reject duplicate values.
- [Index assignment](pushswap/src/sort2.c) maps each value to its rank so gaps between numbers do not affect the sorting strategy.
- [Small stacks](pushswap/src/sort.c) use dedicated routines. [Larger stacks](pushswap/src/sort4.c) move groups of ranks to B, then bring the largest remaining values back to A.

**Known edge case** — the current dispatcher skips exactly six values. For example, `7 -3 42 0 9 1` produces no moves and the [checker](pushswap/bonus/main.c) reports `KO`.
