<div align="center">

<img src="../../../assets/sem-1/c-programming/readme-questions.svg" alt="C Programming Questions animated 3D banner" width="100%" />

**🏠 [BCA-NOTES](../../../README.md) / 📂 [SEM-1](../../README.md) / 💻 [C-PROGRAMMING](../README.md) / ❓ QUESTIONS**

# ❓ C Programming — 50 Practice Questions

**Fifty standalone C programs numbered in suggested study order, ready to compile and run one at a time.**

[![Programs](https://img.shields.io/badge/Programs-50%20.c%20Files-F59E0B?style=for-the-badge&logo=c&logoColor=white)](#basics-and-arithmetic)
[![Sections](https://img.shields.io/badge/Topics-4%20Sections-38BDF8?style=for-the-badge)](#basics-and-arithmetic)
[![Standard](https://img.shields.io/badge/Compiler-C99%20%2F%20C17-10B981?style=for-the-badge)](#compile--run)

</div>

---

## ⚙️ Compile & Run

```bash
cc -std=c99 -Wall -Wextra -pedantic 01_hello_world.c -o question
./question
```

```mermaid
flowchart LR
    S1["🟢 01–11\nBasics & Arithmetic"] --> S2["🔵 12–25\nDecision Making"]
    S2 --> S3["🟣 26–40\nLoops & Numbers"]
    S3 --> S4["🟠 41–50\nBitwise & Apps"]
```

---

## 🟢 Basics and Arithmetic (01–11)

| # | File | Topic |
| :---: | :--- | :--- |
| 01 | [`01_hello_world.c`](./01_hello_world.c) | Display Hello World |
| 02 | [`02_display_details.c`](./02_display_details.c) | Display name, roll number, and course |
| 03 | [`03_sum_of_two_numbers.c`](./03_sum_of_two_numbers.c) | Sum two integers |
| 04 | [`04_arithmetic_operations.c`](./04_arithmetic_operations.c) | Addition, subtraction, multiplication, division, and remainder |
| 05 | [`05_area_of_rectangle.c`](./05_area_of_rectangle.c) | Area of a rectangle |
| 06 | [`06_circle_area_circumference.c`](./06_circle_area_circumference.c) | Circle area and circumference |
| 07 | [`07_celsius_to_fahrenheit.c`](./07_celsius_to_fahrenheit.c) | Celsius-to-Fahrenheit conversion |
| 08 | [`08_putchar_character.c`](./08_putchar_character.c) | Character input and output with `putchar` |
| 09 | [`09_ascii_value.c`](./09_ascii_value.c) | ASCII value of a character |
| 10 | [`10_swap_using_third_var.c`](./10_swap_using_third_var.c) | Swap with a temporary variable |
| 11 | [`11_swap_without_third_var.c`](./11_swap_without_third_var.c) | Swap without a temporary variable |

## 🔵 Decision Making (12–25)

| # | File | Topic |
| :---: | :--- | :--- |
| 12 | [`12_even_or_odd.c`](./12_even_or_odd.c) | Even or odd test |
| 13 | [`13_positive_negative_zero.c`](./13_positive_negative_zero.c) | Positive, negative, or zero |
| 14 | [`14_largest_of_two.c`](./14_largest_of_two.c) | Largest of two numbers |
| 15 | [`15_simple_interest.c`](./15_simple_interest.c) | Simple interest |
| 16 | [`16_compound_interest.c`](./16_compound_interest.c) | Compound interest |
| 17 | [`17_largest_of_three_nested_if.c`](./17_largest_of_three_nested_if.c) | Largest of three numbers with nested `if` |
| 18 | [`18_leap_year.c`](./18_leap_year.c) | Leap-year test |
| 19 | [`19_vowel_or_consonant.c`](./19_vowel_or_consonant.c) | Vowel or consonant |
| 20 | [`20_grade_marks.c`](./20_grade_marks.c) | Grade from marks |
| 21 | [`21_calculator_switch.c`](./21_calculator_switch.c) | Menu calculator with `switch` |
| 22 | [`22_day_of_week.c`](./22_day_of_week.c) | Day of the week |
| 23 | [`23_month_name.c`](./23_month_name.c) | Month name |
| 24 | [`24_divisible_by_5_and_11.c`](./24_divisible_by_5_and_11.c) | Divisibility by 5 and 11 |
| 25 | [`25_char_type_check.c`](./25_char_type_check.c) | Character type: uppercase, lowercase, digit, or other |

## 🟣 Loops and Numbers (26–40)

| # | File | Topic |
| :---: | :--- | :--- |
| 26 | [`26_print_1_to_n.c`](./26_print_1_to_n.c) | Print 1 through N with `for` |
| 27 | [`27_even_numbers_1_to_n.c`](./27_even_numbers_1_to_n.c) | Even numbers from 1 through N |
| 28 | [`28_odd_numbers_1_to_n.c`](./28_odd_numbers_1_to_n.c) | Odd numbers from 1 through N |
| 29 | [`29_sum_of_natural_numbers.c`](./29_sum_of_natural_numbers.c) | Sum of the first N natural numbers |
| 30 | [`30_factorial.c`](./30_factorial.c) | Factorial with a loop |
| 31 | [`31_multiplication_table.c`](./31_multiplication_table.c) | Multiplication table |
| 32 | [`32_count_digits.c`](./32_count_digits.c) | Count integer digits |
| 33 | [`33_reverse_number.c`](./33_reverse_number.c) | Reverse an integer |
| 34 | [`34_palindrome_number.c`](./34_palindrome_number.c) | Palindrome-number test |
| 35 | [`35_check_prime.c`](./35_check_prime.c) | Prime-number test |
| 36 | [`36_primes_1_to_n.c`](./36_primes_1_to_n.c) | Prime numbers from 1 through N |
| 37 | [`37_sum_even_1_to_n.c`](./37_sum_even_1_to_n.c) | Sum of even numbers from 1 through N |
| 38 | [`38_sum_odd_1_to_n.c`](./38_sum_odd_1_to_n.c) | Sum of odd numbers from 1 through N |
| 39 | [`39_break_demo.c`](./39_break_demo.c) | `break` statement |
| 40 | [`40_continue_demo.c`](./40_continue_demo.c) | `continue` statement |

## 🟠 Operators and Practical Applications (41–50)

| # | File | Topic |
| :---: | :--- | :--- |
| 41 | [`41_bitwise_and_or_xor.c`](./41_bitwise_and_or_xor.c) | Bitwise AND, OR, and XOR |
| 42 | [`42_shift_operators.c`](./42_shift_operators.c) | Left and right shift |
| 43 | [`43_power_of_two.c`](./43_power_of_two.c) | Power-of-two test |
| 44 | [`44_even_odd_bitwise.c`](./44_even_odd_bitwise.c) | Even-or-odd test using bitwise operators |
| 45 | [`45_greater_ternary.c`](./45_greater_ternary.c) | Greater of two numbers with `?:` |
| 46 | [`46_student_marks_grade.c`](./46_student_marks_grade.c) | Student total, percentage, grade, and division |
| 47 | [`47_gross_salary.c`](./47_gross_salary.c) | Gross salary from basic salary, HRA, and DA |
| 48 | [`48_electricity_bill.c`](./48_electricity_bill.c) | Electricity-bill calculation |
| 49 | [`49_atm_switch.c`](./49_atm_switch.c) | ATM menu with `switch` |
| 50 | [`50_traffic_signal_switch.c`](./50_traffic_signal_switch.c) | Traffic-signal actions with `switch` |

---

<div align="center">

⬅️ [Back to C-PROGRAMMING](../README.md) &nbsp;·&nbsp; [← Theory](../THEORY/) &nbsp;·&nbsp; [Practicals →](../PRACTICALS/)

</div>
