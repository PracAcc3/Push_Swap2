*This project has been created as part of the 42 curriculum by synoshah.*

## push_swap

### Description

- Sorts a list of integers using two stacks and a limited set of operations.
- Prints the operations to stdout.
- Goal: use as few moves as possible.
- Uses small dedicated sorts for 2–5 numbers, and a greedy “cheapest move” strategy for bigger inputs.

### How to Clone This Repository

To clone this repository, use one of the following methods:

**HTTPS (recommended for most users):**
```bash
git clone https://github.com/PracAcc3/Push_Swap2.git
cd Push_Swap2/Final
```

**SSH (if you have SSH keys configured):**
```bash
git clone git@github.com:PracAcc3/Push_Swap2.git
cd Push_Swap2/Final
```

After cloning, you'll be in the repository root. Navigate to the `Final` directory to access the push_swap project files.

### Instructions

### Compile

- make
- make clean
- make fclean
- make re

### Run

- ./push_swap 2 1 3 6 5 8
- ./push_swap "2 1 3 6 5 8"
- ./push_swap "2 1 3 6 5 8" | wc -l

### Checker (Linux)

- ARG="4 67 3 87 23"; ./push_swap $ARG | ./checker_linux $ARG

### Benchmark

- ./benchmark.sh 100 20
- ./benchmark.sh 500 10

### Input rules

- Accepted: ./push_swap 3 2 1 or ./push_swap "3 2 1"
- Rejected: non-numbers, duplicates, values outside int range
- On error: prints Error to stderr and exits

### Resources

- 42 push_swap subject
- algorithm complexity basics (to understand the benchmarks)
- GNU Coreutils shuf documentation

### Usage of AI

AI assistance was used for:

- Streamlining my code.
- Handling edge cases like empty input, already sorted input, bad tokens, duplicates, or int overflow.
- Refactoring sorting helpers into small files.
- Proof reading the README.

I used GPT‑5.2 for these tasks.