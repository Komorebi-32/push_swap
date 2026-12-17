*This project has been created as part of the 42 curriculum by bkaras-g.*

# push_swap

## Description

`push_swap` sorts a list of integers with two stacks, `a` and `b`, and a small set of operations. The goal is to use as few operations as possible.

| Operation | Effect |
|---|---|
| `sa`, `sb`, `ss` | Swap the first two numbers of `a`, of `b` or of both |
| `pa`, `pb` | Push the first number of one stack to `a` or to `b` |
| `ra`, `rb`, `rr` | Rotate up: the first number becomes the last |
| `rra`, `rrb`, `rrr` | Rotate down: the last number becomes the first |

The bonus program, `checker`, reads a list of operations and says whether they sort the numbers.

### How it sorts

1. Numbers are pushed to `b` until three remain in `a`.
2. These three are sorted directly.
3. For every number of `b`, the program computes the cost of putting it back in its place in `a`, then moves the cheapest one. It repeats this until `b` is empty.

| Numbers | Average | Worst case | Limit for full marks |
|---|---|---|---|
| 100 | 583 | 630 | 700 |
| 500 | 5,160 | 5,269 | 5,500 |

These figures come from 10 random lists of each size.

## Instructions

You need Linux, a C compiler and `make`.

```bash
git clone https://github.com/Komorebi-32/push_swap.git
cd push_swap
make
make bonus    # builds the checker
```

```console
$ ./push_swap 2 1 3
sa
$ ./push_swap 5 2 9 1 | ./checker 5 2 9 1
OK
$ ./push_swap 1 two 3
Error
```

## Resources

- [Sorting algorithm](https://en.wikipedia.org/wiki/Sorting_algorithm)
- [Analysis of algorithms](https://en.wikipedia.org/wiki/Analysis_of_algorithms)
- [Subject](fr.subject.push_swap.pdf) (PDF, in French)

### How AI was used

- AI was used as a teaching assistant. Apart from some rare boilerplate, the code was not generated with AI.
- This README was drafted with Claude (Anthropic) from the source code and the subject.

## License

My code is under the [GPL-3.0](LICENSE) license. The tester in `push_swap_tester` was written by another student, and `checker_linux` is provided by 42.
