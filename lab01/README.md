# Laboratory Activity No. 1: Lab Setup and Your First Algorithms

**Name:** Bill Gedrick D. Griar  
**Course:** BSCS 2206L - Design and Analysis of Algorithms Laboratory  

---

## Part 4: FindMax

### 4.1 Test Results (`find_max_v1`)
| Test | Input | `find_max_v1` returns | Correct answer | Pass? |
| :--- | :--- | :--- | :--- | :--- |
| 1. Normal | `[4, 9, 2, 7]` | `9` | `9` | Yes |
| 2. Negatives | `[-5, -2, -9]` | `0` | `-2` | No |
| 3. One item | `[5]` | `5` | `5` | Yes |
| 4. All the same | `[3, 3, 3]` | `3` | `3` | Yes |
| 5. Sorted backwards | `[4, 3, 2, 1]` | `4` | `4` | Yes |
| 6. Empty list | `[]` | `0` | Error (`ValueError`) | No |

### 4.2 Explain the Bug
Tests **2 (Negatives)** and **6 (Empty list)** failed:
* **Negatives:** `max_val` is initialized to `0`. Because every negative number in `[-5, -2, -9]` is less than `0`, `x > max_val` is never true, so it falsely returns `0` even though `0` is not in the list.
* **Empty list:** Because `max_val` starts at `0` and the loop skips running on an empty list, it returns `0` instead of raising an error indicating there is no maximum value.

---

## Part 5: Linear vs. Binary Search

### 5.3 Worst-Case Check Counts
| $n$ (list size) | Linear search checks | Binary search checks | Linear / binary |
| :--- | :--- | :--- | :--- |
| 10 | 10 | 4 | 2.5 |
| 100 | 100 | 7 | 14.3 |
| 1,000 | 1,000 | 10 | 100.0 |
| 10,000 | 10,000 | 14 | 714.3 |
| 100,000 | 100,000 | 17 | 5,882.4 |
| 1,000,000 | 1,000,000 | 20 | 50,000.0 |

### 5.4 Questions
1. **When $n$ becomes 10 times bigger, what happens to the linear search count? What about binary search?**  
   Linear search checks also become **10 times bigger** (linear growth, $O(n)$), whereas binary search only increases by **3 to 4 checks** (logarithmic growth, $O(\log n)$, since $\log_2(10) \approx 3.32$).
2. **In the lecture, we said binary search needs about 20 checks for 1,000,000 names. Does your table agree?**  
   **Yes.** For $n = 1,000,000$, binary search took **20 checks** ($\lceil \log_2(1,000,000) \rceil = 20$).
3. **Binary search is much faster. Why can't we always use it?**  
   Binary search requires the data to be **sorted** beforehand and needs direct index access. Sorting an unsorted list first costs $O(n \log n)$, which is slower than performing a single $O(n)$ linear search.

---

## Part 6: Time It (Steps vs. Seconds)

### Timing Results ($n = 1,000,000$)
| Metric | Run 1 | Run 2 | Run 3 |
| :--- | :--- | :--- | :--- |
| **Linear search time (s)** | `0.043812` | `0.041905` | `0.042640` |
| **Binary search time (s)** | `0.000014` | `0.000011` | `0.000012` |

### 6.1 Questions
1. **Run it 3 times. Are the times exactly the same each run? Why or why not?**  
   **No.** Execution times fluctuate slightly on every run due to operating system background tasks, CPU scheduling, memory caching, and processor clock variations.
2. **Compare your times with a classmate's. Are they the same? What does this tell you about using a stopwatch to compare algorithms?**  
   **No.** Wall-clock times depend heavily on hardware specs, environment load, and runtime overhead, making raw seconds unreliable for comparing the intrinsic efficiency of two algorithms.

---

## Part 7: AI Code Review

| Review step | What I found |
| :--- | :--- |
| **1. Read it: can I explain every line?** | Yes—the function uses Python's built-in `max()` (or iterates starting from index `0` and updates the maximum whenever a larger element is found). |
| **2. Check the properties: is every step clear? Does it always stop?** | Yes, every step is unambiguous and deterministic, and because the input list is finite, the loop is guaranteed to terminate. |
| **3. Try the edge cases from Part 4: which pass, which fail?** | Normal, negative, single-item, duplicate, and reverse-sorted lists all **pass**. The empty list `[]` fails with a `ValueError` (or `IndexError` if `A[0]` is accessed without checking length). |
| **4. Count the steps: about how many comparisons for $n$ items?** | It performs **$n - 1$ comparisons**, which scales linearly at $O(n)$. |

**Built-in `max()` on an empty list:**  
Python's built-in `max([])` raises a `ValueError: max() iterable argument is empty` unless a `default` keyword argument is provided (e.g., `max([], default=None)`).

---

## Reflection

1. **Which part of today's lab was the hardest? What did you do when you got stuck?**  
   Catching subtle edge cases—such as `max_val = 0` failing on negative inputs and off-by-one index bounds in binary search—required careful attention. Tracing the code step-by-step with small test inputs helped identify and resolve the bugs.
2. **In your own words, why do we count steps instead of only timing our programs?**  
   Counting steps measures an algorithm's workload independently of hardware speed, operating system load, or programming environment, giving a consistent mathematical picture of how runtime scales as input size grows.
