*This project has been created as part of the 42 curriculum by kisella, tobillet.*

# 🌙 ft_push_swap

## 💜 Description

`push_swap` is a 42 school group algorithm project completed by **Louise** (`kisella`) and **Tom Billet** (`tobillet`).

The objective is to sort a stack of integers using only two stacks (`a` and `b`) and a restricted set of 11 operations (`sa`, `sb`, `ss`, `pa`, `pb`, `ra`, `rb`, `rr`, `rra`, `rrb`, `rrr`). The program calculates and outputs the shortest sequence of instructions that sorts stack `a` in ascending order (smallest value on top).

This project explores algorithmic complexity in time and space, operation optimization, and disorder measurement.

Four distinct sorting strategies are embedded into a single executable and selectable at runtime:

| Flag | Strategy | Theoretical Complexity Class |
| ----- | ----- | ----- |
| `--simple` | Selection sort adapted for two stacks | $O(n^2)$ |
| `--medium` | Chunk-based partitioning | $O(n\sqrt{n})$ |
| `--complex` | LSD Radix sort on normalized ranks | $O(n \log n)$ |
| `--adaptive` | Dynamic dispatch based on initial disorder (default) | Regime-dependent |

*Note: All complexity classes represent the count of generated Push_swap operations, as mandated by the subject.*

## 🔮 Available Operations

**🔄 Swaps**
* `sa` — Swap the first two elements at the top of stack `a`.
* `sb` — Swap the first two elements at the top of stack `b`.
* `ss` — Execute `sa` and `sb` simultaneously.

**📥 Pushes**
* `pa` — Take the top element of stack `b` and push it to stack `a`.
* `pb` — Take the top element of stack `a` and push it to stack `b`.

**🌀 Rotations**
* `ra` — Shift all elements of stack `a` up by 1 (top becomes bottom).
* `rb` — Shift all elements of stack `b` up by 1 (top becomes bottom).
* `rr` — Execute `ra` and `rb` simultaneously.

**⏪ Reverse Rotations**
* `rra` — Shift all elements of stack `a` down by 1 (bottom becomes top).
* `rrb` — Shift all elements of stack `b` down by 1 (bottom becomes top).
* `rrr` — Execute `rra` and `rrb` simultaneously.

## ☕ Instructions

### 🌸 Compilation

Compile the `push_swap` executable:

```bash
make
```

Remove object files:

```bash
make clean
```

Remove object files and binary:

```bash
make fclean
```

Recompile everything:

```bash
make re
```

*The bundled `Libft` is automatically built via its own Makefile and linked.*

### 💜 Usage

```bash
./push_swap [--simple|--medium|--complex|--adaptive] [--bench] <integers...>
```

* **Default Behavior:** If no strategy selector is specified, `--adaptive` is used.
* **Input Formats:** Arguments can be provided as separate numbers (`./push_swap 3 2 1`) or in a single quoted string (`./push_swap "3 2 1"`).
* **Benchmark Mode:** `--bench` outputs diagnostic metrics on `stderr` while keeping operations on `stdout`.
* **Error Handling:** Inputs containing non-integers, numbers exceeding `INT_MIN`/`INT_MAX`, or duplicates trigger an `Error\n` message on `stderr` and exit with status `1`.

### ✨ Usage Examples

```console
$ ./push_swap 2 1 3 6 5 8
ra
pb
rra
pb
pb
ra
pb
ra
pb
pb
pa
pa
pa
pa
pa
pa

$ ARG="4 67 3 87 23"; ./push_swap --adaptive $ARG | wc -l
9

$ ./push_swap --bench 2 1 3 6 5 8 2>&1 >/dev/null
[bench] disorder: 13.33%
[bench] strategy: Adaptive / O(n^2)
[bench] total_ops: 16
[bench] sa: 0 sb: 0 ss: 0 pa: 6 pb: 6
[bench] ra: 3 rb: 0 rr: 0 rra: 1 rrb: 0 rrr: 0

$ ./push_swap --adaptive 0 one 2 3
Error
```

## 📜 Project Structure

* 📄 `push_swap.h` — Global header containing structures, prototypes, and macros.
* 📄 `main.c` — Program entry point, flag parsing, strategy dispatch, and memory cleanup.
* 📄 `parsing.c`, `parsing_numbers.c`, `parsing_int.c` — Robust argument validation and conversion.
* 📄 `stack.c`, `stack_more.c`, `stack_rank.c` — Doubly-linked stack representation, index ranking, and state checks.
* 📄 `disorder.c` — Inversion-based disorder metric calculation.
* 📄 `operations.c`, `operations_push.c`, `operations_rotate.c` — Core 11 stack manipulators with operation counters.
* 📄 `algo_simple.c`, `algo_selection.c` — Hardcoded tiny-sorts ($n \le 5$) and $O(n^2)$ selection sort.
* 📄 `algo_medium.c` — $O(n\sqrt{n})$ chunk-partitioning algorithm.
* 📄 `algo_complex.c` — $O(n \log n)$ Radix LSD algorithm.
* 📄 `algo_adaptive.c` — Disorder threshold evaluator and dynamic regime selector.
* 📄 `bench.c` — Formatting and printing benchmark metrics to `stderr`.
* 📄 `get_val.c` — Search helpers (min, max, target positions).
* 📁 `Libft/` — Custom C library.
* 📄 `Makefile` — Rules: `$(NAME)`, `all`, `clean`, `fclean`, `re`.

## 🕯️ Technical Considerations

* 💻 Written in C strictly adhering to the 42 Norm.
* 🛡️ Zero memory leaks (validated with Valgrind). Heap allocations for stacks, node lists, and parsing are fully freed before exiting.
* ⚡ **No Relinking:** Makefile dependencies correctly avoid rebuilding unchanged files.
* 🔢 **Integer Overflow Prevention:** Numbers are validated digit-by-digit during ASCII-to-integer conversion against `INT_MAX` ($2147483647$) and `INT_MIN` ($-2147483648$).
* 📍 **Rank Indexing:** Stack values are mapped to relative indexes $0 \dots n-1$ prior to sorting. This simplifies bitwise operations for Radix and simplifies range comparisons.

## 🔮 Algorithm and Justification

### 1. Groundwork & Metrics

**Disorder Metric (**$d$**)**

Before executing any operations, the disorder metric is evaluated by counting inverted pairs relative to total possible pairs:

$$
d = \frac{\text{mistakes}}{\frac{n(n - 1)}{2}}
$$

Where a pair $(i, j)$ with $i < j$ is a mistake if $a[i] > a[j]$.

* $d = 0.00$ ($0\%$): Fully sorted.
* $d = 1.00$ ($100\%$): Reverse sorted (worst-case disorder).

### 2. Implemented Strategies

#### 🎀 Simple Algorithm — $O(n^2)$ (`algo_simple.c`, `algo_selection.c`)

* **For** $n \le 5$**:** Optimized hardcoded sequences (`sort_three`, `sort_four`, `sort_five`).
* **For** $n > 5$**:** Selection sort adaptation. Successively locates the minimum element in stack `a`, brings it to the top via the shortest rotation path (`ra` or `rra`), and pushes it to `b` with `pb`. Once stack `a` is empty, elements are pushed back to `a` with `pa`.
* **Complexity:** $O(n^2)$ operations in worst/average case. Extra space: $O(1)$.

#### 🔮 Medium Algorithm — $O(n\sqrt{n})$ (`algo_medium.c`)

* **Chunk Partitioning:** Stack `a` is divided into $\approx \sqrt{n}$ value ranges. Elements belonging to the active range are pushed to `b`. If the pushed element is below the median of the chunk, `rb` is executed to place it at the bottom of `b`, forming a rough double-ended structure.
* Once all chunks are pushed to `b`, elements are retrieved in descending order by finding the maximum element in `b` and pushing it back to `a`.
* **Complexity:** $O(n\sqrt{n})$ operations. Extra space: $O(1)$.

#### 👾 Complex Algorithm — $O(n \log n)$ (`algo_complex.c`)

* **LSD Radix Sort:** Operates on normalized element ranks ($0 \dots n-1$). Iterates bit-by-bit from Least Significant Bit (LSB) to Most Significant Bit (MSB).
* For each bit pass, elements with $0$ at the current bit position are pushed to `b` (`pb`), while elements with $1$ are rotated (`ra`). Stack `b` is then pushed back entirely to `a`.
* **Complexity:** Exactly $\lceil \log_2(n) \rceil$ passes over $n$ elements, yielding deterministic $O(n \log n)$ operations regardless of input order. Extra space: $O(1)$.

#### ✨ Adaptive Strategy (`algo_adaptive.c`)

Dynamic regime selector that chooses the strategy based on the initial disorder $d$:

```
                    ┌───────────────────────────┐
                    │ Calculate Disorder Metric │
                    └─────────────┬─────────────┘
                                  │
         ┌────────────────────────┼────────────────────────┐
         ▼                        ▼                        ▼
     d < 0.20             0.20 ≤ d < 0.50             d ≥ 0.50
┌─────────────────┐      ┌─────────────────┐      ┌─────────────────┐
│  Selection Sort │      │   Chunk Sort    │      │   Radix Sort    │
│     O(n²)       │      │    O(n√n)       │      │    O(n log n)   │
└─────────────────┘      └─────────────────┘      └─────────────────┘
```

**Threshold Rationale:**

* **Low Disorder (**$d < 0.20$**):** Array is nearly sorted. Selection sort requires minimal rotations ($O(n)$ operations) and outperforms Radix or Chunk methods.
* **Medium Disorder (**$0.20 \le d < 0.50$**):** Moderately unordered array. Chunk partitioning balances operation counts efficiently.
* **High Disorder (**$d \ge 0.50$**):** Highly scrambled or reverse-sorted input. Deterministic $O(n \log n)$ Radix guarantees minimal operation overhead.

## 🧪 Performance Benchmark

Tested on random inputs (`seq 1 n | shuf`):

| Input Size ($n$) | Subject Threshold (Pass / Good / Excellent) | `--simple` | `--medium` | `--complex` | `--adaptive` |
| ----- | ----- | ----- | ----- | ----- | ----- |
| **100** | $< 2000$ / $< 1500$ / $< 700$ | $1310 - 1571$ | $546 - 585$ | $1084$ | $558 - 1084$ |
| **500** | $< 12000$ / $< 8000$ / $< 5500$ | $31039 - 33510$ | $4932 - 5095$ | $6784$ | $5053 - 6784$ |

*On nearly sorted arrays (*$d \approx 0$*), `--adaptive` automatically switches to simple selection sort, sorting 100 elements in* $\approx 216$ *operations and 500 elements in* $\approx 1038$ *operations.*

## 💜 Contributions

This project was built collaboratively by **Louise** (`kisella`) and **Tom Billet** (`tobillet`). Both team members contributed to architecture design, code reviews, and evaluation defense preparation.

* 🌸 **Louise (`kisella`)**:
  * Implementation of the 11 Push_swap primitive stack operations (`operations.c`, `operations_push.c`, `operations_rotate.c`).
  * Hardcoded small sorts for 3, 4, and 5 elements (`algo_simple.c`).
  * Chunk-based medium strategy algorithm (`algo_medium.c`).
  * LSD Radix sort algorithm (`algo_complex.c`).
  * Value helpers (`get_val.c`), header organization (`push_swap.h`), and `Makefile`.

* ☕ **Tom Billet (`tobillet`)**:
  * Argument parsing, string tokenization, and number validation (`parsing.c`, `parsing_numbers.c`, `parsing_int.c`).
  * Doubly-linked stack data structures, node memory allocation, and array ranking (`stack.c`, `stack_more.c`, `stack_rank.c`).
  * Inversion pair disorder calculation (`disorder.c`).
  * Benchmark output formatter (`bench.c`), adaptive selection logic (`algo_adaptive.c`), and `main.c` entry point.

## 📜 Resources

* 📖 Thomas H. Cormen, Charles E. Leiserson, Ronald L. Rivest, Clifford Stein, *Introduction to Algorithms*, MIT Press.
* 📖 [Big-O Notation — Wikipedia](https://en.wikipedia.org/wiki/Big_O_notation)
* 📖 [Selection Sort — Wikipedia](https://en.wikipedia.org/wiki/Selection_sort)
* 📖 [Radix Sort — Wikipedia](https://en.wikipedia.org/wiki/Radix_sort)
* 🛠️ [GNU Make Manual](https://www.gnu.org/software/make/manual/)
* 🔍 [Valgrind User Manual](https://valgrind.org/docs/manual/manual.html)

### 🔮 AI Usage

AI was used as a learning support and pair-programming assistant for the following tasks:

* **Conceptual Discussions:** Reviewing time/space complexity bounds in the Push_swap operation model.
* **Code Review:** Detecting edge cases in parsing (such as `+0`, `-0`, `2147483648`, empty argument strings) and memory leak spots.
* **Documentation:** Assisting in formatting and proofreading the present `README.md` file.

*All algorithms were designed, coded, tested, and validated by both team members.*

## 💜 Authors

**Louise** 💜  
🎓 42 Student — Login: `kisella`  

**Tom Billet** ☕  
🎓 42 Student — Login: `tobillet`  

---

*Made with ☕, C and cozy lofi vibes.* 🌙
