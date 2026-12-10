/*
 * File: day3_all_25_problems.c
 * Topic: C Programming - 25 Logical Thinking Problems on Loops and Jump Statements
 * Rules followed: scanf/printf, loops, nested loops, break/continue;
 *                 No arrays, strings, or user-defined functions.
 */

#include <stdio.h>

int main() {
    int choice;

    do {
        printf("\n====================================================\n");
        printf("   DAY 3 - 25 LOGICAL THINKING PROBLEMS (C MENU)\n");
        printf("====================================================\n");
        printf(" 1. Sum of Natural Numbers (1 to N)\n");
        printf(" 2. Multiplication Table (1 to 10)\n");
        printf(" 3. Factorial of a Number (while loop)\n");
        printf(" 4. Display Negative Numbers in Reverse (N to -1)\n");
        printf(" 5. Sum of Even and Odd Numbers (1 to N)\n");
        printf(" 6. Count the Number of Digits\n");
        printf(" 7. Sum of Digits\n");
        printf(" 8. Reverse a Number\n");
        printf(" 9. Check Palindrome Number\n");
        printf("10. Fibonacci Series\n");
        printf("11. Armstrong Number Checker (3-digit)\n");
        printf("12. Perfect Number Checker\n");
        printf("13. Right-Angled Star Pattern\n");
        printf("14. Number Triangle Pattern\n");
        printf("15. Inverted Star Pattern\n");
        printf("16. Pyramid Pattern\n");
        printf("17. Multiplication Table Grid\n");
        printf("18. Four-Week and Five-Working-Day Salary Computation\n");
        printf("19. Student Marks - Multiple Subjects and Students\n");
        printf("20. Weekly Employee Attendance and Salary\n");
        printf("21. Prime Number Checker Using break\n");
        printf("22. Display Prime Numbers Between 1 and N\n");
        printf("23. Find GCD Using Euclidean Algorithm\n");
        printf("24. Print Numbers Skipping Multiples of 3 (continue)\n");
        printf("25. Sum of Numbers Until Zero Is Entered (break)\n");
        printf(" 0. Exit\n");
        printf("====================================================\n");
        printf("Enter problem number (1-25) or 0 to exit: ");
        scanf("%d", &choice);

        switch (choice) {
            /* ---------------- LEVEL 1 ---------------- */
            case 1: {
                /* 1. Sum of Natural Numbers */
                int n, i = 1, sum = 0;
                printf("Enter N: ");
                scanf("%d", &n);
                while (i <= n) {
                    sum += i;
                    i++;
                }
                printf("Sum = %d\n", sum);
                break;
            }

            case 2: {
                /* 2. Multiplication Table */
                int num, i;
                printf("Enter number: ");
                scanf("%d", &num);
                for (i = 1; i <= 10; i++) {
                    printf("%d x %d = %d\n", num, i, num * i);
                }
                break;
            }

            case 3: {
                /* 3. Factorial of a Number (while loop) */
                int num, i = 1;
                long long fact = 1;
                printf("Enter number: ");
                scanf("%d", &num);
                if (num < 0) {
                    printf("Factorial is not defined for negative numbers.\n");
                } else {
                    while (i <= num) {
                        fact *= i;
                        i++;
                    }
                    printf("Factorial = %lld\n", fact);
                }
                break;
            }

            case 4: {
                /* 4. Display Numbers in Reverse Order (N down to -1) */
                int n;
                printf("Enter N (negative number): ");
                scanf("%d", &n);
                if (n >= 0) {
                    printf("Please enter a negative number.\n");
                } else {
                    while (n <= -1) {
                        printf("%d ", n);
                        n++;
                    }
                    printf("\n");
                }
                break;
            }

            case 5: {
                /* 5. Sum of Even and Odd Numbers (1 to N) */
                int n, i, evenSum = 0, oddSum = 0;
                printf("Enter N: ");
                scanf("%d", &n);
                for (i = 1; i <= n; i++) {
                    if (i % 2 == 0) {
                        evenSum += i;
                    } else {
                        oddSum += i;
                    }
                }
                printf("Sum of Even Numbers = %d\n", evenSum);
                printf("Sum of Odd Numbers = %d\n", oddSum);
                break;
            }

            /* ---------------- LEVEL 2 ---------------- */
            case 6: {
                /* 6. Count the Number of Digits */
                long long num, temp;
                int count = 0;
                printf("Enter number: ");
                scanf("%lld", &num);
                temp = num;
                if (temp < 0) {
                    temp = -temp;
                }
                if (temp == 0) {
                    count = 1;
                } else {
                    while (temp > 0) {
                        count++;
                        temp /= 10;
                    }
                }
                printf("Number of digits = %d\n", count);
                break;
            }

            case 7: {
                /* 7. Sum of Digits */
                long long num, temp;
                int digit, sum = 0;
                printf("Enter number: ");
                scanf("%lld", &num);
                temp = num;
                if (temp < 0) {
                    temp = -temp;
                }
                while (temp > 0) {
                    digit = temp % 10;
                    sum += digit;
                    temp /= 10;
                }
                printf("Sum of digits = %d\n", sum);
                break;
            }

            case 8: {
                /* 8. Reverse a Number */
                long long num, temp, rev = 0;
                int digit, isNegative = 0;
                printf("Enter number: ");
                scanf("%lld", &num);
                temp = num;
                if (temp < 0) {
                    isNegative = 1;
                    temp = -temp;
                }
                while (temp > 0) {
                    digit = temp % 10;
                    rev = rev * 10 + digit;
                    temp /= 10;
                }
                if (isNegative) {
                    rev = -rev;
                }
                printf("Reverse = %lld\n", rev);
                break;
            }

            case 9: {
                /* 9. Check Palindrome Number */
                long long num, temp, rev = 0;
                int digit;
                printf("Enter number: ");
                scanf("%lld", &num);
                if (num < 0) {
                    printf("Not a Palindrome Number\n");
                } else {
                    temp = num;
                    while (temp > 0) {
                        digit = temp % 10;
                        rev = rev * 10 + digit;
                        temp /= 10;
                    }
                    if (rev == num) {
                        printf("Palindrome Number\n");
                    } else {
                        printf("Not a Palindrome Number\n");
                    }
                }
                break;
            }

            case 10: {
                /* 10. Fibonacci Series */
                int terms, i;
                long long first = 0, second = 1, next;
                printf("Enter number of terms: ");
                scanf("%d", &terms);
                for (i = 1; i <= terms; i++) {
                    if (i == 1) {
                        printf("%lld ", first);
                    } else if (i == 2) {
                        printf("%lld ", second);
                    } else {
                        next = first + second;
                        printf("%lld ", next);
                        first = second;
                        second = next;
                    }
                }
                printf("\n");
                break;
            }

            case 11: {
                /* 11. Armstrong Number Checker (3-digit) */
                int num, temp, d1, d2, d3, sum;
                printf("Enter number: ");
                scanf("%d", &num);
                temp = num;
                if (temp < 0) {
                    temp = -temp;
                }
                d3 = temp % 10;
                d2 = (temp / 10) % 10;
                d1 = (temp / 100) % 10;
                sum = (d1 * d1 * d1) + (d2 * d2 * d2) + (d3 * d3 * d3);
                printf("%d*%d*%d + %d*%d*%d + %d*%d*%d = %d\n",
                       d1, d1, d1, d2, d2, d2, d3, d3, d3, sum);
                if (sum == num && num >= 100 && num <= 999) {
                    printf("Armstrong Number\n");
                } else if (sum == num) {
                    printf("Armstrong Number\n");
                } else {
                    printf("Not an Armstrong Number\n");
                }
                break;
            }

            case 12: {
                /* 12. Perfect Number Checker */
                int num, i, sum = 0, firstPrinted = 1;
                printf("Enter number: ");
                scanf("%d", &num);
                if (num <= 1) {
                    printf("Not a Perfect Number\n");
                } else {
                    printf("Factors: ");
                    for (i = 1; i < num; i++) {
                        if (num % i == 0) {
                            if (!firstPrinted) {
                                printf(", ");
                            }
                            printf("%d", i);
                            firstPrinted = 0;
                            sum += i;
                        }
                    }
                    printf("\nSum = %d\n", sum);
                    if (sum == num) {
                        printf("Perfect Number\n");
                    } else {
                        printf("Not a Perfect Number\n");
                    }
                }
                break;
            }

            /* ---------------- LEVEL 3 ---------------- */
            case 13: {
                /* 13. Right-Angled Star Pattern */
                int rows, i, j;
                printf("Enter rows: ");
                scanf("%d", &rows);
                for (i = 1; i <= rows; i++) {
                    for (j = 1; j <= i; j++) {
                        printf("*");
                    }
                    printf("\n");
                }
                break;
            }

            case 14: {
                /* 14. Number Triangle Pattern */
                int rows, i, j;
                printf("Enter rows: ");
                scanf("%d", &rows);
                for (i = 1; i <= rows; i++) {
                    for (j = 1; j <= i; j++) {
                        printf("%d", j);
                    }
                    printf("\n");
                }
                break;
            }

            case 15: {
                /* 15. Inverted Star Pattern */
                int rows, i, j;
                printf("Enter rows: ");
                scanf("%d", &rows);
                for (i = rows; i >= 1; i--) {
                    for (j = 1; j <= i; j++) {
                        printf("*");
                    }
                    printf("\n");
                }
                break;
            }

            case 16: {
                /* 16. Pyramid Pattern */
                int rows, i, j, space;
                printf("Enter rows: ");
                scanf("%d", &rows);
                for (i = 1; i <= rows; i++) {
                    for (space = 1; space <= rows - i; space++) {
                        printf(" ");
                    }
                    for (j = 1; j <= (2 * i - 1); j++) {
                        printf("*");
                    }
                    printf("\n");
                }
                break;
            }

            case 17: {
                /* 17. Multiplication Table Grid */
                int rows, cols, i, j;
                printf("Enter rows: ");
                scanf("%d", &rows);
                printf("Enter columns: ");
                scanf("%d", &cols);
                for (i = 1; i <= rows; i++) {
                    for (j = 1; j <= cols; j++) {
                        printf("%d ", i * j);
                    }
                    printf("\n");
                }
                break;
            }

            /* ---------------- LEVEL 4 ---------------- */
            case 18: {
                /* 18. Four-Week and Five-Working-Day Salary Computation */
                int mode;
                long long dailyWage, dayWage, weekSalary, totalSalary = 0;
                int week, day;

                printf("1. Constant Daily Wage\n");
                printf("2. Challenge - Daily Wage Separately for Each Day\n");
                printf("Choose option (1 or 2): ");
                scanf("%d", &mode);

                if (mode == 2) {
                    for (week = 1; week <= 4; week++) {
                        weekSalary = 0;
                        printf("Week %d:\n", week);
                        for (day = 1; day <= 5; day++) {
                            printf("  Enter day %d wage: ", day);
                            scanf("%lld", &dayWage);
                            weekSalary += dayWage;
                        }
                        printf("Week %d Salary = %lld\n", week, weekSalary);
                        totalSalary += weekSalary;
                    }
                } else {
                    printf("Enter daily wage: ");
                    scanf("%lld", &dailyWage);
                    for (week = 1; week <= 4; week++) {
                        weekSalary = 0;
                        for (day = 1; day <= 5; day++) {
                            weekSalary += dailyWage;
                        }
                        printf("Week %d Salary = %lld\n", week, weekSalary);
                        totalSalary += weekSalary;
                    }
                }
                printf("Total Salary = %lld\n", totalSalary);
                break;
            }

            case 19: {
                /* 19. Student Marks - Multiple Subjects and Students */
                int students, subjects, s, sub;
                double mark, studentTotal, grandTotal = 0.0, avg;

                printf("Number of students: ");
                scanf("%d", &students);
                printf("Number of subjects: ");
                scanf("%d", &subjects);

                for (s = 1; s <= students; s++) {
                    studentTotal = 0.0;
                    printf("Student %d:\n", s);
                    for (sub = 1; sub <= subjects; sub++) {
                        scanf("%lf", &mark);
                        studentTotal += mark;
                    }
                    avg = (subjects > 0) ? (studentTotal / subjects) : 0.0;
                    printf("Total = %.0f\n", studentTotal);
                    printf("Average = %.2f\n", avg);
                    grandTotal += studentTotal;
                }
                printf("Grand Total = %.0f\n", grandTotal);
                break;
            }

            case 20: {
                /* 20. Weekly Employee Attendance and Salary */
                long long dailyWage, weekSalary, totalSalary = 0;
                int week, day, status, presentDays;

                printf("Daily wage: ");
                scanf("%lld", &dailyWage);

                for (week = 1; week <= 4; week++) {
                    presentDays = 0;
                    printf("Week %d: ", week);
                    for (day = 1; day <= 5; day++) {
                        scanf("%d", &status);
                        if (status == 1) {
                            presentDays++;
                        }
                    }
                    weekSalary = presentDays * dailyWage;
                    totalSalary += weekSalary;
                    printf("Week %d Present Days = %d\n", week, presentDays);
                    printf("Week %d Salary = %lld\n", week, weekSalary);
                }
                printf("Total Salary = %lld\n", totalSalary);
                break;
            }

            /* ---------------- LEVEL 5 ---------------- */
            case 21: {
                /* 21. Prime Number Checker Using break */
                int num, i, isPrime = 1;
                printf("Enter number: ");
                scanf("%d", &num);

                if (num <= 1) {
                    isPrime = 0;
                } else {
                    for (i = 2; i < num; i++) {
                        if (num % i == 0) {
                            isPrime = 0;
                            break;
                        }
                    }
                }

                if (isPrime) {
                    printf("Prime Number\n");
                } else {
                    printf("Not a Prime Number\n");
                }
                break;
            }

            case 22: {
                /* 22. Display Prime Numbers Between 1 and N */
                int n, num, i, isPrime;
                printf("Enter N: ");
                scanf("%d", &n);

                for (num = 2; num <= n; num++) {
                    isPrime = 1;
                    for (i = 2; i < num; i++) {
                        if (num % i == 0) {
                            isPrime = 0;
                            break;
                        }
                    }
                    if (isPrime) {
                        printf("%d ", num);
                    }
                }
                printf("\n");
                break;
            }

            case 23: {
                /* 23. Find GCD Using Division / Remainder Method */
                int a, b, rem;
                printf("Enter two numbers: ");
                scanf("%d %d", &a, &b);

                if (a < 0) a = -a;
                if (b < 0) b = -b;

                while (b != 0) {
                    rem = a % b;
                    a = b;
                    b = rem;
                }
                printf("GCD = %d\n", a);
                break;
            }

            case 24: {
                /* 24. Print Numbers While Skipping Multiples of 3 */
                int n, i;
                printf("Enter N: ");
                scanf("%d", &n);

                for (i = 1; i <= n; i++) {
                    if (i % 3 == 0) {
                        continue;
                    }
                    printf("%d ", i);
                }
                printf("\n");
                break;
            }

            case 25: {
                /* 25. Find the Sum of Numbers Until Zero Is Entered */
                int num, sum = 0;
                while (1) {
                    printf("Enter number: ");
                    scanf("%d", &num);
                    if (num == 0) {
                        break;
                    }
                    sum += num;
                }
                printf("Sum = %d\n", sum);
                break;
            }

            case 0:
                printf("Exiting program. Good luck with your practice!\n");
                break;

            default:
                printf("Invalid choice! Please enter a number between 0 and 25.\n");
        }
    } while (choice != 0);

    return 0;
}
