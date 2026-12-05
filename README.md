# AlgoML examples

The official example programs of [AlgoML](https://algoml.scmchost.com), the algorithmic language for learning and teaching programming.
Write an algorithm once, generate it in C, Java or Python.

There are 74 programs, sorted by topic, from the first `write` to sorting algorithms, collections, linked lists and trees.
Every one of them is checked automatically: it is generated in each language, compiled, run,
and its output is compared with the expected one.

## Files

Each example comes with up to three files:

| File | Content |
| --- | --- |
| `name.aml` | the AlgoML program |
| `name.in` | what to type when the program reads values, one value per line (only for programs that read) |
| `name.expected` | the exact output of the program |

## Get started

1. Install the [VS Code extension](https://algoml.scmchost.com/en/download/) (Java 17 or later is needed).
2. Clone this repository and open the folder in VS Code:

   ```
   git clone https://github.com/scmc24/algoml-examples.git
   ```

3. Open an `.aml` file and run the AlgoML generate command.
   Change the `language` line to `C`, `JAVA` or `PYTHON` to get another version.

From a terminal, with the command-line generator:

```
algoml-generate 04-functions/gcd.aml .
gcc Gcd.c -o gcd
./gcd < 04-functions/gcd.in
```

The output must match `04-functions/gcd.expected`.

## The examples

### Basics

| File | What it does | Reads input |
| --- | --- | --- |
| [`average.aml`](01-basics/average.aml) | Average of three marks. | yes |
| [`circle.aml`](01-basics/circle.aml) | Area of a circle with a constant PI. |  |
| [`duration.aml`](01-basics/duration.aml) | Split seconds into hours, minutes and seconds. | yes |
| [`greeting.aml`](01-basics/greeting.aml) | Read a name and an age, then answer. | yes |
| [`hello.aml`](01-basics/hello.aml) | The smallest program: display a message. |  |
| [`minutes.aml`](01-basics/minutes.aml) | Convert minutes into hours and minutes. | yes |
| [`swap.aml`](01-basics/swap.aml) | Swap two variables with a third one. |  |
| [`temperature.aml`](01-basics/temperature.aml) | Convert Celsius to Fahrenheit. | yes |

### Conditions

| File | What it does | Reads input |
| --- | --- | --- |
| [`calculator.aml`](02-conditions/calculator.aml) | Four operations chosen from a menu. | yes |
| [`even_or_odd.aml`](02-conditions/even_or_odd.aml) | Is a number even or odd? | yes |
| [`grade.aml`](02-conditions/grade.aml) | Turn a mark into a grade with elseif. | yes |
| [`leap_year.aml`](02-conditions/leap_year.aml) | Is a year a leap year? | yes |
| [`max_of_three.aml`](02-conditions/max_of_three.aml) | Largest of three numbers. | yes |
| [`operators.aml`](02-conditions/operators.aml) | div, mod, AND, NOT and compound assignment. |  |
| [`sign.aml`](02-conditions/sign.aml) | Positive, negative or zero. | yes |
| [`triangle.aml`](02-conditions/triangle.aml) | Type of a triangle from its three sides. | yes |
| [`weekday.aml`](02-conditions/weekday.aml) | Name of the day with switch. | yes |

### Loops

| File | What it does | Reads input |
| --- | --- | --- |
| [`collatz.aml`](03-loops/collatz.aml) | Steps of the Collatz sequence down to 1. | yes |
| [`countdown.aml`](03-loops/countdown.aml) | Count down with while. |  |
| [`digit_sum.aml`](03-loops/digit_sum.aml) | Sum of the digits of a number. | yes |
| [`even_numbers.aml`](03-loops/even_numbers.aml) | Even numbers from 2 to 20. |  |
| [`loops.aml`](03-loops/loops.aml) | for loops, with and without step. |  |
| [`password.aml`](03-loops/password.aml) | Ask for a password until it is right. | yes |
| [`positive.aml`](03-loops/positive.aml) | Ask again until the value is valid. | yes |
| [`power.aml`](03-loops/power.aml) | Power of a number with a loop. | yes |
| [`reverse_number.aml`](03-loops/reverse_number.aml) | Write a number backwards. | yes |
| [`stars.aml`](03-loops/stars.aml) | A triangle of stars with nested loops. |  |
| [`sum_to_n.aml`](03-loops/sum_to_n.aml) | Sum of the numbers from 1 to n. | yes |

### Functions and procedures

| File | What it does | Reads input |
| --- | --- | --- |
| [`absolute.aml`](04-functions/absolute.aml) | Absolute value of a REAL. |  |
| [`factorial.aml`](04-functions/factorial.aml) | Factorial with a recursive function. | yes |
| [`fibonacci.aml`](04-functions/fibonacci.aml) | The first ten Fibonacci numbers. |  |
| [`gcd.aml`](04-functions/gcd.aml) | Greatest common divisor, Euclid's method. | yes |
| [`hanoi.aml`](04-functions/hanoi.aml) | Towers of Hanoi with a recursive procedure. |  |
| [`is_prime.aml`](04-functions/is_prime.aml) | Prime numbers up to 20 with a BOOLEAN function. |  |
| [`lcm.aml`](04-functions/lcm.aml) | Least common multiple, using gcd. |  |
| [`mention.aml`](04-functions/mention.aml) | Functions that return a STRING. |  |
| [`min_max.aml`](04-functions/min_max.aml) | Two small functions: minimum and maximum. |  |
| [`power_recursive.aml`](04-functions/power_recursive.aml) | Power of a number, recursive version. |  |
| [`table.aml`](04-functions/table.aml) | Multiplication table in a procedure. |  |

### Arrays

| File | What it does | Reads input |
| --- | --- | --- |
| [`count_occurrences.aml`](05-arrays/count_occurrences.aml) | How many times a value appears. | yes |
| [`max_in_array.aml`](05-arrays/max_in_array.aml) | Largest value of an array. |  |
| [`read_array.aml`](05-arrays/read_array.aml) | Fill an array from the keyboard. | yes |
| [`reverse_array.aml`](05-arrays/reverse_array.aml) | Reverse an array in place. |  |
| [`second_largest.aml`](05-arrays/second_largest.aml) | Largest and second largest value. |  |
| [`shift_left.aml`](05-arrays/shift_left.aml) | Rotate an array one cell to the left. |  |
| [`sum_and_mean.aml`](05-arrays/sum_and_mean.aml) | Sum and mean of the values of an array. |  |

### Structures

| File | What it does | Reads input |
| --- | --- | --- |
| [`bank_account.aml`](06-structures/bank_account.aml) | A bank account with a REAL balance. |  |
| [`date.aml`](06-structures/date.aml) | Which of two dates comes first. |  |
| [`point.aml`](06-structures/point.aml) | Squared distance between two points. |  |
| [`rectangle.aml`](06-structures/rectangle.aml) | A structure passed to a function. |  |
| [`student.aml`](06-structures/student.aml) | A structure with a name and a mark. |  |

### Sorting and searching

| File | What it does | Reads input |
| --- | --- | --- |
| [`binary_search.aml`](07-sorting-searching/binary_search.aml) | Binary search in a sorted array. | yes |
| [`bubble_sort.aml`](07-sorting-searching/bubble_sort.aml) | Bubble sort. |  |
| [`insertion_sort.aml`](07-sorting-searching/insertion_sort.aml) | Insertion sort. |  |
| [`linear_search.aml`](07-sorting-searching/linear_search.aml) | Find a value by going through the array. | yes |
| [`selection_sort.aml`](07-sorting-searching/selection_sort.aml) | Selection sort. |  |

### Number problems

| File | What it does | Reads input |
| --- | --- | --- |
| [`armstrong.aml`](08-numbers/armstrong.aml) | Three-digit Armstrong numbers. |  |
| [`divisors.aml`](08-numbers/divisors.aml) | All the divisors of a number. | yes |
| [`pascal.aml`](08-numbers/pascal.aml) | Pascal's triangle, one array updated row by row. |  |
| [`perfect_numbers.aml`](08-numbers/perfect_numbers.aml) | Perfect numbers below 1000. |  |
| [`prime_factors.aml`](08-numbers/prime_factors.aml) | Prime factorisation. | yes |
| [`sieve.aml`](08-numbers/sieve.aml) | Sieve of Eratosthenes up to 50. |  |

### Collections

Needs AlgoML 1.2.0 or later. Collections are generated in Java and Python, not in C yet.

| File | What it does | Reads input |
| --- | --- | --- |
| [`binary_with_stack.aml`](09-collections/binary_with_stack.aml) | Write a number in binary with a stack. | yes |
| [`distinct_values.aml`](09-collections/distinct_values.aml) | Count distinct values with a set. |  |
| [`grade_book.aml`](09-collections/grade_book.aml) | A map from names to marks. |  |
| [`list_average.aml`](09-collections/list_average.aml) | Read marks into a list and compute the average. | yes |
| [`list_basics.aml`](09-collections/list_basics.aml) | Add, insert, read and remove in a list. |  |
| [`students_list.aml`](09-collections/students_list.aml) | A list of pointers to structures. |  |
| [`votes.aml`](09-collections/votes.aml) | Count votes with a map. | yes |
| [`waiting_line.aml`](09-collections/waiting_line.aml) | A waiting line with a queue. |  |

### Pointers

Needs AlgoML 1.2.0 or later. Generated in C, Java and Python.

| File | What it does | Reads input |
| --- | --- | --- |
| [`append_list.aml`](10-pointers/append_list.aml) | Add at the end of a linked list. | yes |
| [`binary_tree.aml`](10-pointers/binary_tree.aml) | Binary search tree: insert, sorted walk, height. |  |
| [`linked_list.aml`](10-pointers/linked_list.aml) | Build, walk and free a linked list. |  |
| [`linked_stack.aml`](10-pointers/linked_stack.aml) | A stack made of linked cells. |  |

## Learn more

- [Documentation](https://algoml.scmchost.com/en/docs/): every example above is explained in a chapter of the course.
- [All examples with the generated code](https://algoml.scmchost.com/en/examples/), side by side in C, Java and Python.

## Share your own project

Add the topic `algoml-lang` to your public GitHub repository: it will appear on the
[Projects page](https://algoml.scmchost.com/en/projects/) after the next nightly update. Add a second topic for the
category: `teaching`, `exercises`, `algorithms` or `tools`.

To be featured, open a [Feature my project](https://github.com/scmc24/algoml-examples/issues/new?template=feature-my-project.yml) issue.

## Report a problem

An example does not generate, does not compile or prints something unexpected?
[Open an issue](https://github.com/scmc24/algoml-examples/issues) with the file name and the language.
