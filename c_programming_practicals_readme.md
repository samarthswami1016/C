# C Programming Practical Examination Solutions

A complete collection of C programming lab experiments with clean, ready-to-run source code and sample outputs for quick reference and revision.

## Table of Contents
- [Experiment 1: Print Right-Angled Star Pyramid Pattern](#experiment-1-print-right-angled-star-pyramid-pattern)
- [Experiment 2: Calculate Roots of a Quadratic Equation](#experiment-2-calculate-roots-of-a-quadratic-equation)
- [Experiment 3: Check Armstrong Number](#experiment-3-check-armstrong-number)
- [Experiment 4: Simple Calculator using Switch Case](#experiment-4-simple-calculator-using-switch-case)
- [Experiment 5: Check Prime Number](#experiment-5-check-prime-number)
- [Experiment 6: Swap Two Numbers (Call by Value)](#experiment-6-swap-two-numbers-call-by-value)
- [Experiment 7: Reverse a Number using Functions](#experiment-7-reverse-a-number-using-functions)
- [Experiment 8: Factorial of a Number (Iterative Method)](#experiment-8-factorial-of-a-number-iterative-method)
- [Experiment 9: Fibonacci Series (Recursive Method)](#experiment-9-fibonacci-series-recursive-method)
- [Experiment 10: Sort an Array in Ascending Order (Bubble Sort)](#experiment-10-sort-an-array-in-ascending-order-bubble-sort)

---

## Experiment 1: Print Right-Angled Star Pyramid Pattern
**Aim:** Write a program to print a right-angled star pyramid pattern.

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
**Aim:** Write a program to calculate the roots of a quadratic equation ($ax^2 + bx + c = 0$). *(Note: Compile with `-lm` in GCC, e.g., `gcc exp2.c -lm`)*

### Code
```c
#include <stdio.h>
#include <math.h>

int main() {
    double a, b, c, discriminant, root1, root2, realPart, imagPart;
    printf("Enter coefficients a, b and c: ");
    scanf("%lf %lf %lf", &a, &b, &c);

    discriminant = b * b - 4 * a * c;

    if (discriminant > 0) {
        root1 = (-b + sqrt(discriminant)) / (2 * a);
        root2 = (-b - sqrt(discriminant)) / (2 * a);
        printf("Roots are real and distinct: %.2lf and %.2lf\n", root1, root2);
    } else if (discriminant == 0) {
        root1 = root2 = -b / (2 * a);
        printf("Roots are real and equal: %.2lf and %.2lf\n", root1, root2);
    } else {
        realPart = -b / (2 * a);
        imagPart = sqrt(-discriminant) / (2 * a);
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
**Aim:** Write a program to check whether a given integer is an Armstrong number or not. *(Note: Compile with `-lm` in GCC)*

### Code
```c
#include <stdio.h>
#include <math.h>

int main() {
    int num, originalNum, remainder, digits = 0;
    int result = 0;

    printf("Enter an integer: ");
    scanf("%d", &num);

    originalNum = num;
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

---

## Experiment 4: Simple Calculator using Switch Case
**Aim:** Write a program to create a calculator that performs Addition, Subtraction, Multiplication, and Division using `switch`.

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
            printf("%.2lf + %.2lf = %.2lf\n", num1, num2, num1 + num2);
            break;
        case '-':
            printf("%.2lf - %.2lf = %.2lf\n", num1, num2, num1 - num2);
            break;
        case '*':
            printf("%.2lf * %.2lf = %.2lf\n", num1, num2, num1 * num2);
            break;
        case '/':
            if (num2 != 0)
                printf("%.2lf / %.2lf = %.2lf\n", num1, num2, num1 / num2);
            else
                printf("Error! Division by zero is not allowed.\n");
            break;
        default:
            printf("Invalid operator entered.\n");
    }

    return 0;
}
```

### Sample Output
```text
Enter an operator (+, -, *, /): *
Enter two numbers: 12 4
12.00 * 4.00 = 48.00
```

---

## Experiment 5: Check Prime Number
**Aim:** Write a program to check whether an entered positive integer is a prime number or not.

### Code
```c
#include <stdio.h>

int main() {
    int n, i, isPrime = 1;

    printf("Enter a positive integer: ");
    scanf("%d", &n);

    if (n <= 1) {
        isPrime = 0;
    } else {
        for (i = 2; i <= n / 2; i++) {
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
**Aim:** Write a program to swap two numbers using functions by passing arguments via Call by Value.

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

    printf("Before swapping (in main): x = %d, y = %d\n", x, y);
    swap(x, y);
    printf("After swapping (in main): x = %d, y = %d\n", x, y);

    return 0;
}
```

### Sample Output
```text
Enter two numbers: 10 25
Before swapping (in main): x = 10, y = 25
Inside swap function: a = 25, b = 10
After swapping (in main): x = 10, y = 25
```

---

## Experiment 7: Reverse a Number using Functions
**Aim:** Write a program to reverse a given integer using functions.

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
**Aim:** Write a program to calculate the factorial of a non-negative integer using an iterative approach.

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
    } else {
        for (i = 1; i <= n; i++) {
            fact *= i;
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
**Aim:** Write a program to print the Fibonacci series up to $n$ terms using recursion.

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
**Aim:** Write a program to sort a given integer array in ascending order using Bubble Sort.

### Code
```c
#include <stdio.h>

int main() {
    int arr[100], n, i, j, temp;

    printf("Enter number of elements: ");
    scanf("%d", &n);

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