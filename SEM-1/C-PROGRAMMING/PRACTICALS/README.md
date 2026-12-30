<div align="center">

<img src="../../../assets/sem-1/c-programming/readme-practical.svg" alt="C Programming Practicals animated 3D banner" width="100%" />

**🏠 [BCA-NOTES](../../../README.md) / 📂 [SEM-1](../../README.md) / 💻 [C-PROGRAMMING](../README.md) / 🧪 PRACTICALS**

# 🧪 C Programming — Lab Practicals & Manual

**Fourteen standalone laboratory programs plus the complete [`C Practical.pdf`](./C%20Practical.pdf) manual.**

[![Programs](https://img.shields.io/badge/Lab%20Programs-14%20.c%20Files-14B8A6?style=for-the-badge&logo=c&logoColor=white)](#programs)
[![Manual](https://img.shields.io/badge/Lab%20Manual-C%20Practical.pdf-38BDF8?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](./C%20Practical.pdf)
[![IDE](https://img.shields.io/badge/IDE-Code%3A%3ABlocks%20%2F%20GCC-8B5CF6?style=for-the-badge)](#codeblocks-setup-and-first-project)

</div>

---

## 📄 Lab Manual

- **[`C Practical.pdf`](./C%20Practical.pdf)** *(~17.5 MB)* — Full practical record / reference PDF matching the exercises below.

---

## 🧪 Programs

Each numbered `.c` file is standalone — compile and run **one file at a time**.

| # | File | Practical Focus |
| :---: | :--- | :--- |
| 01 | [`01_ide_setup_demo.c`](./01_ide_setup_demo.c) | First C program to build and run in Code::Blocks |
| 02 | [`02_algorithm_flowchart_sum.c`](./02_algorithm_flowchart_sum.c) | Sum two integers (algorithm & flowchart demo) |
| 03 | [`03_io_operators.c`](./03_io_operators.c) | Formatted/unformatted I/O and operators |
| 04 | [`04_decisions_bill_greatest.c`](./04_decisions_bill_greatest.c) | Slab-based electricity bill and greatest of three |
| 05 | [`05_looping_table_factorial_fibonacci.c`](./05_looping_table_factorial_fibonacci.c) | Table, factorial, and Fibonacci with different loops |
| 06 | [`06_menu_calculator.c`](./06_menu_calculator.c) | Repeating menu-driven calculator using `switch` |
| 07 | [`07_functions_and_parameters.c`](./07_functions_and_parameters.c) | User/library functions and pass-by-value / pass-by-address |
| 08 | [`08_recursive_factorial_fibonacci.c`](./08_recursive_factorial_fibonacci.c) | Factorial and Fibonacci using recursion |
| 09 | [`09_array_search_sort.c`](./09_array_search_sort.c) | Linear search and bubble sort |
| 10 | [`10_matrix_operations.c`](./10_matrix_operations.c) | Matrix addition, subtraction, and multiplication |
| 11 | [`11_manual_string_operations.c`](./11_manual_string_operations.c) | String operations without `<string.h>` library functions |
| 12 | [`12_pointer_operations.c`](./12_pointer_operations.c) | Pointer-based swap and array traversal |
| 13 | [`13_structures_and_unions.c`](./13_structures_and_unions.c) | Student structure and union |
| 14 | [`14_text_file_records.c`](./14_text_file_records.c) | Create, read, update, and append text records |

---

## 🛠️ Code::Blocks Setup and First Project

1. Download Code::Blocks from [codeblocks.org](https://www.codeblocks.org/downloads/). On Windows, pick the package that includes MinGW. On macOS/Linux, ensure GCC or Clang is installed.
2. Open Code::Blocks → **File → New → Project → Console application**, choose **C**, and set the project title/folder.
3. Open a `.c` file such as [`01_ide_setup_demo.c`](./01_ide_setup_demo.c) and save it.
4. Click **Build and Run** (or press **F9**).

Or compile from a terminal:

```bash
cc -std=c99 -Wall -Wextra -pedantic 01_ide_setup_demo.c -o practical
./practical
```

---

## 🔀 Algorithm & Flowchart (Program 02)

```mermaid
flowchart TD
    A(["Start"]) --> B[/"Read integers a and b"/]
    B --> C["sum = a + b"]
    C --> D[/"Display sum"/]
    D --> E(["Stop"])
```

---

## 📝 Notes & Assumptions

<details>
<summary><b>Click to expand practical notes</b></summary>

- The electricity bill example uses sample slabs: first 50 units at Rs. 0.50/unit, next 100 at Rs. 0.75/unit, next 100 at Rs. 1.20/unit, remaining units at Rs. 1.50/unit, plus a 20% surcharge (for demonstration only).
- Matrix dimensions and array sizes are capped to keep interactive runs easy to test.
- [`14_text_file_records.c`](./14_text_file_records.c) stores one-word student names in `students.txt` in the working directory. Its create option refuses to overwrite an existing file; use append to add records.
- On Windows, run `practical.exe` instead of `./practical`.

</details>

---

<div align="center">

⬅️ [Back to C-PROGRAMMING](../README.md) &nbsp;·&nbsp; [← Questions](../QUESTIONS/) &nbsp;·&nbsp; [Theory →](../THEORY/)

</div>
