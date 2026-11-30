# Push-swap

A **stack-sorting algorithm** and companion verifier (`checker`) written in **C** (42 School algorithms project). The objective is to sort a list of unique integers in ascending order using two stacks (`A` and `B`) and a restricted set of operations while minimizing the total number of moves.

## Algorithm

- **Input validation & indexing** (`check_arguments.c`, `init.c`) — Detects non-integers, overflows, and duplicates, and assigns normalized sorted indices.
- **Cost-based greedy insertion** (`algorithm.c`, `cost.c`, `move.c`) — Partitions elements into stack `B`, sorts the remaining elements in stack `A`, then iteratively computes target positions and rotation costs (`ra`/`rra`, `rb`/`rrb`, combined `rr`/`rrr`) to push the cheapest element back into its exact sorted slot.
- **Bonus Checker (`checker`)** (`checker_bonus.c`) — Reads a sequence of stack instructions from standard input and prints `OK` if stack `A` ends up sorted with stack `B` empty, or `KO` otherwise.

## Allowed Operations

| Operation | Description |
| :--- | :--- |
| `sa` / `sb` / `ss` | Swap the top two elements of stack A / B / both |
| `pa` / `pb` | Push the top element from B→A / A→B |
| `ra` / `rb` / `rr` | Rotate stack A / B / both upward |
| `rra` / `rrb` / `rrr` | Reverse-rotate stack A / B / both downward |

## Build & Run

```bash
# Build push_swap
make

# Sort a list of integers
./push_swap 4 67 3 87 23

# Build and run with the bonus checker
make bonus
ARG="4 67 3 87 23"; ./push_swap $ARG | ./checker $ARG
```
