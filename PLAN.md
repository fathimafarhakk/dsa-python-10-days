# ⚡ DSA Study Jam: 10-Day Python Foundation Challenge

**Mission:** develop computational thinking, understand how Python works behind the scenes, and build a strong foundation for interview-oriented problem-solving.

**Learning method:** Problem → Think → Explore Internals → Learn Concepts → Implement → Analyse → Challenge

This is a self-paced journey. Focus on understanding, not on finishing topics in a fixed time.

> **Revised version.** Changes from the first draft are marked *(revised)*. Topics that appear twice on purpose are marked *(revisit)*: the second time goes deeper.

---

## Day 01: Behind the Code: Data, Memory & Operators

**Explore**
- How does a computer understand Python code? How does the interpreter work?
- How are numbers, characters and strings represented in binary?
- How are Python objects stored in memory?
- Why doesn't Python need explicit type declarations? Dynamic typing and object references.
- Mutable and immutable objects.
- Integer representation and arbitrary precision.
- Why do floating-point precision errors occur?
- Arithmetic, comparison, assignment and bitwise operators; operator precedence.
- How modulo and floor division help solve maths problems.

**DSA applications:** memory management, digit manipulation, numerical algorithms, bit manipulation, avoiding precision errors.

**Challenges**
1. Convert a character into its binary representation.
2. Investigate the memory used by different Python objects.
3. Swap two numbers using different approaches.
4. Reverse a three-digit number without strings or loops.
5. Check whether a number is odd or even using bitwise operators.
6. Investigate why 0.1 + 0.2 is not exactly 0.3.
7. Predict the output of programs involving object references.

---

## Day 02: Decision Making & Logical Thinking

**Explore**
- How does a computer make decisions? Boolean values and truth tables.
- Logical operators and short-circuit evaluation.
- Conditional statements and execution flow.
- Nested conditions versus simplified conditions.
- Truthy and falsy values; chained comparisons; conditional expressions.
- Identifying constraints and edge cases.
- Turning real-world rules into computational logic.

**DSA applications:** input validation, decision-based algorithms, boundary conditions, reducing unnecessary comparisons.

**Challenges**
1. Find the second largest of three distinct numbers using minimal comparisons.
2. Check whether three sides form a valid triangle and identify its type.
3. Design an ATM withdrawal validation system.
4. Simplify a deeply nested conditional program.
5. Predict outputs involving short-circuit evaluation.
6. Check whether two numeric intervals overlap.
7. Design test cases for a leap-year algorithm.

---

## Day 03: Iteration, Patterns & Mathematical Thinking

**Explore**
- How does a computer repeat instructions? How do `for` and `while` work internally?
- Iterables, iterators and `range()`.
- Counters, accumulators and loop invariants.
- Nested loops and their execution cost.
- Infinite loops and termination conditions; `break` and `continue`.
- Dry-running algorithms.
- Spotting mathematical patterns and replacing loops with formulas.
- **Counting steps: a first look at Big O** (O(1), O(n), O(n²)) *(revised: so Days 03–08 can compare approaches; full treatment on Day 09)*

**DSA applications:** data traversal, brute force, mathematical optimisation, spotting repeated work.

**Challenges**
1. Reverse an integer without converting it to a string. *(revisit of Day 01, now with a loop and any number of digits)*
2. Check whether a number is a palindrome.
3. Check for primes two ways and compare how many iterations each takes.
4. Find the GCD with the Euclidean algorithm.
5. Generate the Fibonacci sequence.
6. Sum the first N natural numbers with a loop and with a formula.
7. Predict how many times different nested loops run.

---

## Day 04: Functions, Execution & Problem Decomposition

**Explore**
- Why split problems into smaller functions?
- How a function call works internally: parameters, arguments, return values.
- Local and global scope; stack frames and the call stack.
- Python's object-sharing argument passing; mutable arguments and side effects.
- Default arguments and the mutable default argument trap.
- Pure functions; lambda functions.
- Breaking complex problems into reusable parts.

**DSA applications:** modular algorithms, recursion, backtracking, debugging, clean interview solutions.

**Challenges**
1. Break a complex maths problem into reusable functions.
2. Trace the execution of nested function calls.
3. Investigate what happens when a function changes a list argument.
4. Find and fix a mutable default argument bug.
5. Write reusable functions for prime checking and factor generation.
6. Build a calculator from independent functions.
7. Predict outputs involving local and global variables.

---

## Day 05: Strings, Encoding & Text Processing

**Explore**
- How strings are stored in memory; ASCII, Unicode and UTF-8. *(revisit of Day 01)*
- Why Python strings are immutable.
- Indexing, negative indexing and slicing; string traversal.
- String comparison and lexicographic order.
- Character frequency.
- The cost of repeated concatenation; building strings efficiently with `join()`.
- Useful string methods.
- Introduction to two-pointer thinking.

**DSA applications:** palindromes, anagrams, pattern matching, character manipulation, text processing.

**Challenges**
1. Reverse a string without slicing.
2. Check for a palindrome using two pointers.
3. Check whether two strings are anagrams.
4. Find the first non-repeating character.
5. Implement basic string compression.
6. Find the longest word in a sentence.
7. Compare repeated concatenation with `join()`.

---

## Day 06: Lists, Dynamic Arrays & Memory Management

**Explore**
- What is an array? How Python lists differ from traditional arrays.
- Lists store object references; dynamic allocation and resizing.
- Why index access is fast and insertion/deletion can be expensive.
- Traversal, indexing and list comprehensions.
- **`enumerate()`, `zip()`, `map()` and `filter()`** *(revised: moved from Day 08)*
- Aliasing, shallow copy and deep copy. *(revisit of Day 01)*
- In-place operations versus new lists.
- Multidimensional lists and reference bugs.
- Introduction to two pointers and prefix sums.

**DSA applications:** array manipulation, matrices, memory-efficient algorithms, searching, in-place optimisation.

**Challenges**
1. Find the largest and second-largest distinct elements in one pass.
2. Reverse a list in place.
3. Move all zeros to the end, keeping the order of the other elements.
4. Rotate an array by K positions.
5. Build a prefix sum array.
6. Investigate how list memory changes as elements are appended.
7. Find and fix a shared-reference bug in a 2D list.

---

## Day 07: Hashing, Dictionaries, Sets & Tuples

**Explore**
- Why different data structures exist.
- How hashing works; hash functions and collisions.
- How dicts and sets work internally, and why lookups are usually fast.
- Hashability and immutability; why lists can't be dict keys.
- Tuples and where to use them.
- Frequency mapping, including **`Counter` and `defaultdict`** *(revised: moved from Day 08)*
- Membership checks: list versus set.
- Average-case and worst-case lookup cost.
- Choosing the right data structure.

**DSA applications:** fast search, duplicate detection, frequency counting, caching, speeding up brute force.

**Challenges**
1. Count the frequency of every element in an array.
2. Find common elements between two arrays.
3. Solve Two Sum with brute force and with hashing.
4. Find the most frequent element.
5. Remove duplicates while keeping the original order.
6. Group words that are anagrams.
7. Compare membership-check speed in lists and sets.

---

## Day 08: Searching, Sorting, Stacks & Queues *(revised: lighter day)*

**Explore**
- How a computer searches: linear search versus binary search.
- Why binary search needs a sorted search space.
- Bubble, selection and insertion sort; how comparisons and swaps affect speed.
- Python's built-in sort and an introduction to Timsort.
- Stable versus unstable sorting; custom sorting with `key`.
- Stack and queue basics; `deque`.
- When to use built-ins versus writing your own.

**DSA applications:** efficient searching, ordering data, custom comparisons, stack and queue problems.

**Challenges**
1. Implement linear search and binary search.
2. Compare how many comparisons each makes.
3. Implement bubble, selection and insertion sort.
4. Sort students by multiple criteria.
5. Implement a stack using a list.
6. Implement a queue using `deque`.
7. Solve Valid Parentheses.

---

## Day 09: Recursion, Complexity & Algorithmic Efficiency

**Explore**
- How recursion works internally; base and recursive cases.
- Stack growth and unwinding.
- **Recursion depth and `RecursionError`** (Python's default limit is about 1000 calls) *(revised wording)*
- Recursion versus iteration; introduction to recurrence relations.
- What makes an algorithm efficient: time and space complexity.
- **Big O in depth** (constant, logarithmic, linear, linearithmic, quadratic, exponential). *Big Omega and Big Theta: mention only (optional).* *(revised)*
- Best, average and worst case; auxiliary space; time-space trade-offs.
- Introduction to memoisation.

**DSA applications:** optimisation, recursive structures, backtracking, divide and conquer, dynamic programming foundations.

**Challenges**
1. Factorial with iteration and with recursion.
2. Trace the call stack of a recursive Fibonacci program.
3. Compare naive and memoised recursive Fibonacci.
4. Recursive binary search.
5. Analyse the time and space complexity of code snippets.
6. Speed up a quadratic duplicate check using a set.
7. Pick the most efficient of several solutions to one problem.

---

## Day 10: Think Like an Interview Candidate

**Explore**
- Understanding a problem: inputs, outputs and constraints.
- Asking clarifying questions; finding edge cases.
- Recognising common patterns.
- Brute force first, then find the bottleneck.
- Choosing a data structure and optimising.
- Dry-running and debugging.
- Explaining time and space complexity.
- Talking through your thinking in an interview.

**Final challenges**
1. Two Sum
2. Contains Duplicate
3. Missing Number
4. Valid Anagram
5. Valid Palindrome
6. Best Time to Buy and Sell Stock
7. Valid Parentheses
8. Maximum Subarray (stretch)

**For every problem:** understand it, list constraints and edge cases, solve it yourself first, look for a faster approach, analyse time and space, test with several inputs, and explain why it works.

---

## Study Jam principles

- Understand **why** before learning **how**.
- Predict the output before running code.
- Explore what happens behind the scenes.
- Connect every concept to a practical use.
- Don't memorise solutions; try problems yourself before asking for help.
- Use AI as a learning assistant, not a solution generator.
- Compare multiple approaches.
- Keep a GitHub repo of daily learning and solutions; note mistakes and discoveries.
- Share and discuss alternative solutions with each other.

## Expected outcome

By the end of 10 days you should have:
- A strong understanding of Python beyond syntax.
- Awareness of memory, execution and data representation.
- Logical and computational thinking.
- The ability to choose suitable data structures.
- Foundational knowledge of algorithmic complexity.
- Confidence in debugging and optimising.
- The ability to explain your approach.

These 10 days are not about mastering DSA. They build the foundation for serious DSA and interview preparation.

**Don't just write code. Understand it. Question it. Analyse it. Optimise it.**

⚡ **THINK. CODE. ANALYSE. OPTIMISE.**
