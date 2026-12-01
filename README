# C Programming Practical Examination Solutions

A collection of 10 C programming lab experiments with clean, well-commented, ready-to-run source code and sample outputs. Useful for practical examinations, lab submissions, and quick revision.

## Table of Contents

1. [Print Right-Angled Star Pattern](#experiment-1-print-right-angled-star-pattern)
2. [Calculate Roots of a Quadratic Equation](#experiment-2-calculate-roots-of-a-quadratic-equation)
3. [Check Armstrong Number](#experiment-3-check-armstrong-number)
4. [Simple Calculator Using Switch Case](#experiment-4-simple-calculator-using-switch-case)
5. [Check Prime Number](#experiment-5-check-prime-number)
6. [Swap Two Numbers (Call by Value)](#experiment-6-swap-two-numbers-call-by-value)
7. [Reverse a Number Using Functions](#experiment-7-reverse-a-number-using-functions)
8. [Factorial of a Number (Iterative Method)](#experiment-8-factorial-of-a-number-iterative-method)
9. [Fibonacci Series (Recursive Method)](#experiment-9-fibonacci-series-recursive-method)
10. [Sort an Array Using Bubble Sort](#experiment-10-sort-an-array-using-bubble-sort)

---

## Experiment 1: Print Right-Angled Star Pattern

**Aim:** Write a C program to print a right-angled star pattern.

### Code

```c
#include <stdio.h>

int main() {
    int i, j, rows;

    printf("Enter number of rows: ");
    scanf("%d", &rows);

    for (i = 1; i <= rows; i++) {
        for (j = 1; j <= i; j++) {
            printf("* ");
        }
        printf("\n");
    }

    return 0;
}
```

### Sample Output

```text
Enter number of rows: 5
*
* *
* * *
* * * *
* * * * *
```

---

## Experiment 2: Calculate Roots of a Quadratic Equation

**Aim:** Write a C program to calculate the roots of a quadratic equation using the discriminant.

Equation: `ax² + bx + c = 0`

**Note:** Compile using `gcc exp2.c -lm`.

### Code

```c
#include <stdio.h>
#include <math.h>

int main() {
    double a, b, c, d, root1, root2;
    double realPart, imagPart;

    printf("Enter coefficients a, b and c: ");
    scanf("%lf %lf %lf", &a, &b, &c);

    if (a == 0) {
        printf("Not a quadratic equation.\n");
        return 0;
    }

    d = b * b - 4 * a * c;

    if (d > 0) {
        root1 = (-b + sqrt(d)) / (2 * a);
        root2 = (-b - sqrt(d)) / (2 * a);

        printf("Roots are real and distinct: %.2lf and %.2lf\n",
               root1, root2);
    }
    else if (d == 0) {
        root1 = root2 = -b / (2 * a);

        printf("Roots are real and equal: %.2lf and %.2lf\n",
               root1, root2);
    }
    else {
        realPart = -b / (2 * a);
        imagPart = sqrt(-d) / (2 * fabs(a));

        printf("Roots are complex: %.2lf + %.2lfi and %.2lf - %.2lfi\n",
               realPart, imagPart, realPart, imagPart);
    }

    return 0;
}
```

### Sample Output

```text
Enter coefficients a, b and c: 1 -5 6
Roots are real and distinct: 3.00 and 2.00
```

---

## Experiment 3: Check Armstrong Number

**Aim:** Write a C program to check whether a given number is an Armstrong number or not.

### Code

```c
#include <stdio.h>
#include <math.h>

int main() {
    int num, originalNum, remainder;
    int digits = 0;
    int result = 0;

    printf("Enter an integer: ");
    scanf("%d", &num);

    if (num < 0) {
        printf("%d is not an Armstrong number.\n", num);
        return 0;
    }

    originalNum = num;

    if (num == 0) {
        digits = 1;
    }

    while (originalNum != 0) {
        originalNum /= 10;
        digits++;
    }

    originalNum = num;

    while (originalNum != 0) {
        remainder = originalNum % 10;
        result += (int)round(pow(remainder, digits));
        originalNum /= 10;
    }

    if (result == num)
        printf("%d is an Armstrong number.\n", num);
    else
        printf("%d is not an Armstrong number.\n", num);

    return 0;
}
```

### Sample Output

```text
Enter an integer: 153
153 is an Armstrong number.
```

**Note:** Compile using `gcc exp3.c -lm`.

---

## Experiment 4: Simple Calculator Using Switch Case

**Aim:** Write a C program to perform addition, subtraction, multiplication, and division using switch case.

### Code

```c
#include <stdio.h>

int main() {
    char op;
    double num1, num2;

    printf("Enter an operator (+, -, *, /): ");
    scanf(" %c", &op);

    printf("Enter two numbers: ");
    scanf("%lf %lf", &num1, &num2);

    switch (op) {
        case '+':
            printf("Result = %.2lf\n", num1 + num2);
            break;

        case '-':
            printf("Result = %.2lf\n", num1 - num2);
            break;

        case '*':
            printf("Result = %.2lf\n", num1 * num2);
            break;

        case '/':
            if (num2 != 0)
                printf("Result = %.2lf\n", num1 / num2);
            else
                printf("Division by zero is not allowed.\n");
            break;

        default:
            printf("Invalid operator.\n");
    }

    return 0;
}
```

### Sample Output

```text
Enter an operator (+, -, *, /): *
Enter two numbers: 12 4
Result = 48.00
```

---

## Experiment 5: Check Prime Number

**Aim:** Write a C program to check whether a given positive integer is prime or not.

### Code

```c
#include <stdio.h>

int main() {
    int n, i, isPrime = 1;

    printf("Enter a positive integer: ");
    scanf("%d", &n);

    if (n <= 1) {
        isPrime = 0;
    }
    else {
        for (i = 2; i <= n / i; i++) {
            if (n % i == 0) {
                isPrime = 0;
                break;
            }
        }
    }

    if (isPrime)
        printf("%d is a prime number.\n", n);
    else
        printf("%d is not a prime number.\n", n);

    return 0;
}
```

### Sample Output

```text
Enter a positive integer: 29
29 is a prime number.
```

---

## Experiment 6: Swap Two Numbers (Call by Value)

**Aim:** Write a C program to swap two numbers using a function with call by value.

### Code

```c
#include <stdio.h>

void swap(int a, int b) {
    int temp;

    temp = a;
    a = b;
    b = temp;

    printf("Inside swap function: a = %d, b = %d\n", a, b);
}

int main() {
    int x, y;

    printf("Enter two numbers: ");
    scanf("%d %d", &x, &y);

    printf("Before swapping: x = %d, y = %d\n", x, y);

    swap(x, y);

    printf("After swapping: x = %d, y = %d\n", x, y);

    return 0;
}
```

### Sample Output

```text
Enter two numbers: 10 25
Before swapping: x = 10, y = 25
Inside swap function: a = 25, b = 10
After swapping: x = 10, y = 25
```

**Note:** In call by value, copies of variables are passed. Therefore, the original variables remain unchanged.

---

## Experiment 7: Reverse a Number Using Functions

**Aim:** Write a C program to reverse a given integer using a user-defined function.

### Code

```c
#include <stdio.h>

int reverseNumber(int num) {
    int rev = 0, rem;

    while (num != 0) {
        rem = num % 10;
        rev = rev * 10 + rem;
        num /= 10;
    }

    return rev;
}

int main() {
    int n, reversed;

    printf("Enter an integer: ");
    scanf("%d", &n);

    reversed = reverseNumber(n);

    printf("Reversed number = %d\n", reversed);

    return 0;
}
```

### Sample Output

```text
Enter an integer: 4729
Reversed number = 9274
```

---

## Experiment 8: Factorial of a Number (Iterative Method)

**Aim:** Write a C program to calculate the factorial of a non-negative integer using a loop.

### Code

```c
#include <stdio.h>

int main() {
    int n, i;
    unsigned long long fact = 1;

    printf("Enter a non-negative integer: ");
    scanf("%d", &n);

    if (n < 0) {
        printf("Factorial of a negative number does not exist.\n");
    }
    else if (n > 20) {
        printf("Number is too large to calculate factorial.\n");
    }
    else {
        for (i = 1; i <= n; i++) {
            fact = fact * i;
        }

        printf("Factorial of %d = %llu\n", n, fact);
    }

    return 0;
}
```

### Sample Output

```text
Enter a non-negative integer: 6
Factorial of 6 = 720
```

---

## Experiment 9: Fibonacci Series (Recursive Method)

**Aim:** Write a C program to print the Fibonacci series up to n terms using recursion.

### Code

```c
#include <stdio.h>

int fibonacci(int n) {
    if (n == 0)
        return 0;
    else if (n == 1)
        return 1;
    else
        return fibonacci(n - 1) + fibonacci(n - 2);
}

int main() {
    int terms, i;

    printf("Enter number of terms: ");
    scanf("%d", &terms);

    printf("Fibonacci Series: ");

    for (i = 0; i < terms; i++) {
        printf("%d ", fibonacci(i));
    }

    printf("\n");

    return 0;
}
```

### Sample Output

```text
Enter number of terms: 7
Fibonacci Series: 0 1 1 2 3 5 8
```

---

## Experiment 10: Sort an Array in Ascending Order (Bubble Sort)

**Aim:** Write a C program to sort an array of integers in ascending order using Bubble Sort.

### Code

```c
#include <stdio.h>

int main() {
    int arr[100], n, i, j, temp;

    printf("Enter number of elements: ");
    scanf("%d", &n);

    if (n < 1 || n > 100) {
        printf("Invalid array size.\n");
        return 0;
    }

    printf("Enter %d integers:\n", n);

    for (i = 0; i < n; i++) {
        scanf("%d", &arr[i]);
    }

    for (i = 0; i < n - 1; i++) {
        for (j = 0; j < n - i - 1; j++) {
            if (arr[j] > arr[j + 1]) {
                temp = arr[j];
                arr[j] = arr[j + 1];
                arr[j + 1] = temp;
            }
        }
    }

    printf("Sorted array in ascending order:\n");

    for (i = 0; i < n; i++) {
        printf("%d ", arr[i]);
    }

    printf("\n");

    return 0;
}
```

### Sample Output

```text
Enter number of elements: 5
Enter 5 integers:
34 12 89 5 21
Sorted array in ascending order:
5 12 21 34 89
```

---

## How to Compile and Run

If you are using GCC, follow these commands:

**For normal C programs:**

```bash
gcc exp1.c -o exp1
./exp1
```

**For programs using math.h (Experiments 2 and 3):**

```bash
gcc exp2.c -o exp2 -lm
./exp2
```

Replace `exp2.c` with `exp3.c` when compiling Experiment 3.

---

## Important Concepts Covered

| Concept | Experiments |
|---|---|
| Loops (for, while) | 1, 3, 5, 7, 8, 10 |
| Conditional Statements | 2, 3, 5, 8 |
| Switch Case | 4 |
| Functions | 6, 7 |
| Recursion | 9 |
| Arrays | 10 |
| Sorting | 10 |
| Mathematical Functions | 2, 3 |

---

**End of C Programming Practical Solutions**

*Created for practical examination preparation and quick reference.*
