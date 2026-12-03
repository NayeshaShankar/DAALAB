<div align="center">

# MODY UNIVERSITY OF SCIENCE AND TECHNOLOGY

### School of Engineering and Technology

<img src="https://github.com/user-attachments/assets/11e32514-7869-4f2d-afc9-b45171b58488" width="154" alt="Mody University logo">

# DESIGN AND ANALYSIS OF ALGORITHMS LAB

### Laboratory Record

| | |
|:--|:--|
| **Student Name** | Nayesha Shankar |
| **Enrollment Number** | 240069 |
| **Faculty Name** | Dr. P. K. Bishnoi |

**Mody University of Science and Technology**
School of Engineering and Technology, Lakshmangarh, Rajasthan

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Programs](https://img.shields.io/badge/Programs-32-green)
![Course](https://img.shields.io/badge/Course-DAA%20Lab-orange)

</div>

---

# INDEX

| S. No. | Program | Link |
|:--:|:--|:--:|
| 1 | Printing Table | [Program 1](#program-1-printing-table) |
| 2 | Allocation of Grades | [Program 2](#program-2-allocation-of-grades) |
| 3 | Largest of Three Numbers | [Program 3](#program-3-largest-of-three-numbers) |
| 4 | Prime Number Check | [Program 4](#program-4-prime-number-check) |
| 5 | Fibonacci Series without Recursion | [Program 5](#program-5-fibonacci-series-without-recursion) |
| 6 | Fibonacci Series using Recursion | [Program 6](#program-6-fibonacci-series-using-recursion) |
| 7 | Factorial of a Number without Recursion | [Program 7](#program-7-factorial-of-a-number-without-recursion) |
| 8 | Factorial using Recursion | [Program 8](#program-8-factorial-using-recursion) |
| 9 | Testing of Constraints | [Program 9](#program-9-testing-of-constraints) |
| 10 | Graphs using matplotlib and pyplot | [Program 10](#program-10-graphs-using-matplotlib-and-pyplot) |
| 11 | Complexity using math module | [Program 11](#program-11-complexity-using-math-module) |
| 12 | Complexity Analysis | [Program 12](#program-12-complexity-analysis) |
| 13 | Linear Search | [Program 13](#program-13-linear-search) |
| 14 | Binary Search | [Program 14](#program-14-binary-search) |
| 15 | Insertion Sort | [Program 15](#program-15-insertion-sort) |
| 16 | Merge Sort | [Program 16](#program-16-merge-sort) |
| 17 | Quick Sort | [Program 17](#program-17-quick-sort) |
| 18 | Bubble Sort | [Program 18](#program-18-bubble-sort) |
| 19 | Selection Sort | [Program 19](#program-19-selection-sort) |
| 20 | Graphs | [Program 20](#program-20-graphs) |
| 21 | Graphs 2 | [Program 21](#program-21-graphs-2) |
| 22 | BFS | [Program 22](#program-22-bfs) |
| 23 | DFS | [Program 23](#program-23-dfs) |
| 24 | Directed Graph | [Program 24](#program-24-directed-graph) |
| 25 | Weighted Graph | [Program 25](#program-25-weighted-graph) |
| 26 | Undirected Graph | [Program 26](#program-26-undirected-graph) |
| 27 | Weighted Directed Graph | [Program 27](#program-27-weighted-directed-graph) |
| 28 | Weighted Undirected Graph | [Program 28](#program-28-weighted-undirected-graph) |
| 29 | Dijkstra Algorithm | [Program 29](#program-29-dijkstra-algorithm) |
| 30 | Bellman-Ford Algorithm | [Program 30](#program-30-bellman-ford-algorithm) |
| 31 | Execution Time | [Program 31](#program-31-execution-time) |
| 32 | Memory Used | [Program 32](#program-32-memory-used) |

---

# Program 1: Printing Table

## Objective
Write a Python program to print the multiplication table of any number.

## Program
```python
num=int(input("Enter the number to print its table"))
for i in range(1,11):
    print(num,"*",i,"=",num*i)
```

## Output
<p align="center"><img src="https://github.com/user-attachments/assets/5c168962-ea94-4f12-99ce-7be8cf9bc799" width="480" alt="Output of Program 1"></p>

## Flowgorithm
<p align="center"><img src="https://github.com/user-attachments/assets/12508de9-6cfc-4e80-93ca-1bea8ded72b5" width="440" alt="Flowchart of Program 1"></p>

<p align="right"><a href="#index">⬆ Back to Index</a></p>

---

# Program 2: Allocation of Grades

## Objective
Write a Python program to allocate grades on the basis of input marks.

## Program
```python
marks=int(input("Enter the marks "))
if marks>=90:
    print("A+ grade")
elif marks>=80 and marks<90:
    print("A grade")
elif marks>=70 and marks<80:
    print("B+ grade")
elif marks>=60 and marks<70:
    print("B grade")
elif marks>=50 and marks<60:
    print("C+ grade")
elif marks >= 40 and marks<50:
    print("C grade")
elif marks>=30 and marks<40:
    print("D+ grade")
elif marks>=20 and marks<30:
    print("D grade")
else:
    print("Not Pass")
```

## Output
<p align="center"><img src="https://github.com/user-attachments/assets/f84dae5c-3b86-4f84-9859-737bff6634a8" width="450" alt="Output of Program 2"></p>

## Flowgorithm
<p align="center"><img src="https://github.com/user-attachments/assets/e87e19da-a0e1-4276-ba66-d7b05dc28207" width="800" alt="Flowchart of Program 2"></p>

<p align="right"><a href="#index">⬆ Back to Index</a></p>

---

# Program 3: Largest of Three Numbers

## Objective
Write a program to input three numbers and find the largest number using If-Else.

## Program
```python
a = int(input("Enter first number: "))
b = int(input("Enter second number: "))
c = int(input("Enter third number: "))

if a >= b and a >= c:
    largest = a
elif b >= a and b >= c:
    largest = b
else:
    largest = c

print("Largest number =", largest)
```

## Output
<p align="center"><img src="https://github.com/user-attachments/assets/ee9a0f4d-e7a5-4b5c-a115-5c03ac5bb1d6" width="450" alt="Output of Program 3"></p>

## Flowgorithm
<p align="center"><img src="https://github.com/user-attachments/assets/9797624e-7bdd-4da5-8806-7340311420ee" width="700" alt="Flowchart of Program 3"></p>

<p align="right"><a href="#index">⬆ Back to Index</a></p>

---

# Program 4: Prime Number Check

## Objective
To write a Python program to check whether a given number is prime or not.

## Program
```python
n = int(input("Enter a number: "))

prime = True

if n < 2:
    prime = False
else:
    for i in range(2, n):
        if n % i == 0:
            prime = False
            break

if prime:
    print(n, "is a Prime Number")
else:
    print(n, "is not a Prime Number")
```

## Output
<p align="center"><img src="https://github.com/user-attachments/assets/6547e4e5-3e02-44e9-a823-dffb9758a2e2" width="450" alt="Output of Program 4"></p>

## Flowgorithm
<p align="center"><img src="https://github.com/user-attachments/assets/0140851f-1fea-49c1-90ed-14fb478e848a" width="400" alt="Flowchart of Program 4"></p>

<p align="right"><a href="#index">⬆ Back to Index</a></p>

---

# Program 5: Fibonacci Series without Recursion

## Objective
To write a Python program to generate the Fibonacci series without recursion.

## Program
```python
n = int(input("Enter number of terms: "))

a = 0
b = 1

for i in range(n):
    print(a, end=" ")
    a, b = b, a + b
```

## Output
<p align="center"><img src="https://github.com/user-attachments/assets/b85eb4d7-134f-4896-8975-e7d0a9ec9ded" width="450" alt="Output of Program 5"></p>

<p align="right"><a href="#index">⬆ Back to Index</a></p>

---

# Program 6: Fibonacci Series using Recursion

## Objective
Write a Python program to generate the Fibonacci series using recursion.

## Program
```python
def fibonacci(n):
    # Base cases
    if n <= 0:
        return 0
    elif n == 1:
        return 1
    # Recursive case
    else:
        return fibonacci(n - 1) + fibonacci(n - 2)


terms =int(input("Enter the number of terms"))

print("Fibonacci series:")
for i in range(terms):
    print(fibonacci(i), end=" ")
```

## Output
<p align="center"><img src="https://github.com/user-attachments/assets/dcfd2128-1025-4e5a-a453-c38a9b5d80e1" width="450" alt="Output of Program 6"></p>

<p align="right"><a href="#index">⬆ Back to Index</a></p>

---

# Program 7: Factorial of a Number without Recursion

## Objective
To write a Python program to calculate the factorial of a given number without recursion.

## Algorithm
```text
Function Main
    Declare Integer n, z

    Input n
    Assign z = Factorial(n)
End

Function factorial (Integer n)
    Declare Integer fact, i

    Assign fact = 1
    If n==1||n==0
        Output 1
    Else
        For i = 1 to n
            Assign fact = fact*i
        End
        Output fact
    End
    Return Integer fact
End
```

## Program
```python
n = int(input("Enter a number: "))

fact = 1

for i in range(1, n + 1):
    fact = fact * i

print("Factorial =", fact)
```

## Output
<p align="center"><img src="https://github.com/user-attachments/assets/74e975a8-6d42-4194-b21c-fd79a831bf7b" width="450" alt="Output of Program 7"></p>

## Flowgorithm

### Main
<p align="center"><img src="https://github.com/user-attachments/assets/e9137c91-161d-49b9-b249-cc0633653e6b" width="400" alt="Flowchart of Main function"></p>

### Factorial function
<p align="center"><img src="https://github.com/user-attachments/assets/22089f0d-cc19-41a3-8f67-b2ef95eef859" width="300" alt="Flowchart of Factorial function"></p>

<p align="right"><a href="#index">⬆ Back to Index</a></p>

---

# Program 8: Factorial using Recursion

## Objective
Write a Python program to print the factorial of a number using recursion.

## Program
```python
def factorial(n):

    if n == 0 or n == 1:
        return 1
    # Recursive case: n * factorial of (n - 1)
    else:
        return n * factorial(n - 1)


number = int(input("Enter the number"))
result = factorial(number)
print("The factorial of",number," is" ,result)
```

## Output
<p align="center"><img src="https://github.com/user-attachments/assets/3e806384-c3e4-4fbe-b79e-e0df0ebd848e" width="450" alt="Output of Program 8"></p>

<p align="right"><a href="#index">⬆ Back to Index</a></p>

---

# Program 9: Testing of Constraints

## 9.1 Loops

### Objective
Write a Python program to test the constraints of Python (loops).

### Program
```python
# 1. For loop
print("For Loop:")
for i in range(1, 6):
    print(i)

# 2. While loop
print("\nWhile Loop:")
i = 1
while i <= 5:
    print(i)
    i += 1
```

### Output
<p align="center"><img src="https://github.com/user-attachments/assets/5cc849c1-491e-4361-b81f-38fd385c4127" width="350" alt="Output of loops"></p>

## 9.2 Decision Making

### Objective
Write a Python program to test the constraints of Python (decision-making).

### Program
```python
# 1. If-else condition
print("\nIf-Else Condition:")
num = 10

if num > 0:
    print("Number is positive")
else:
    print("Number is negative or zero")

# 2. Break statement
print("\nBreak Statement:")
for i in range(1, 10):
    if i == 5:
        break
    print(i)

# 3. Continue statement
print("\nContinue Statement:")
for i in range(1, 6):
    if i == 3:
        continue
    print(i)
```

### Output
<p align="center"><img src="https://github.com/user-attachments/assets/f48a5e8c-1c9b-42fe-956a-1cd433daf142" width="400" alt="Output of decision making"></p>

## 9.3 Math Module

### Objective
Write a Python program to test the constraints of Python (math module).

### Program
```python
import math
print(math.sqrt(25))
print(math.pow(2,3))
print(math.ceil(4.2))
print(math.floor(4.8))
print(math.factorial(5))
print(math.log(10))
print(math.log10(100))
print(math.sin(math.pi/2))
print(math.cos(0))
print(math.tan(0))
print(math.radians(180))
print(math.degrees(math.pi))
print(math.gcd(12,18))
print(math.fabs(-7))
```

### Output
<p align="center"><img src="https://github.com/user-attachments/assets/4575fb55-7b1c-4fc4-8d9a-9ce4a54e21a7" width="400" alt="Output of math module"></p>

<p align="right"><a href="#index">⬆ Back to Index</a></p>

---

# Program 10: Graphs using matplotlib and pyplot

## Objective
Write a Python program to draw and test the different types of graphs using matplotlib and pyplot.

## 10.1 Line Chart
```python
import matplotlib.pyplot as plt

x = [1, 2, 3, 4, 5]
y = [10, 20, 30, 40, 50]

plt.plot(x, y)

plt.xlabel("X-axis")
plt.ylabel("Y-axis")
plt.title("Simple Line Graph")
plt.show()
```
<p align="center"><img src="https://github.com/user-attachments/assets/e5536535-6d6c-4218-a5d5-81b2c2409f63" width="600" alt="Line chart"></p>

## 10.2 Bar Chart
```python
import matplotlib.pyplot as plt

x = [1, 2, 3, 4, 5]
y = [10, 20, 30, 40, 50]

plt.bar(x,y)

plt.xlabel("X-axis")
plt.ylabel("Y-axis")
plt.title("Bar Graph")
plt.show()
```
<p align="center"><img src="https://github.com/user-attachments/assets/43b8a34f-e3d0-42ab-9619-b9bd8652eadd" width="600" alt="Bar chart"></p>

## 10.3 Scatter Chart
```python
import matplotlib.pyplot as plt

x = [1, 2, 3, 4, 5]
y = [10, 20, 30, 40, 50]

plt.scatter(x,y)

plt.xlabel("X-axis")
plt.ylabel("Y-axis")
plt.title("Scatter Graph")
plt.show()
```
<p align="center"><img src="https://github.com/user-attachments/assets/0e920b96-68be-4452-b744-015bc2ccf157" width="600" alt="Scatter chart"></p>

## 10.4 Histogram
```python
import matplotlib.pyplot as plt

x = [1, 2, 3, 4, 5]

plt.hist(x, bins=5, color='skyblue', edgecolor='black')

plt.xlabel("Values")
plt.ylabel("Frequency")
plt.title("Simple Histogram")

plt.show()
```
<p align="center"><img src="https://github.com/user-attachments/assets/6b11b63b-f474-4360-a445-90a0aa8f6fd7" width="600" alt="Histogram"></p>

## 10.5 Pie Chart
```python
import matplotlib.pyplot as plt

x = [10, 20, 30, 40, 50]
labels = ["A", "B", "C", "D", "E"]

plt.pie(x, labels=labels, autopct='%1.1f%%')

plt.title("Simple Pie Chart")
plt.show()
```
<p align="center"><img src="https://github.com/user-attachments/assets/bfdf3d3c-f8f3-4fba-a17e-ebf16dc5215f" width="600" alt="Pie chart"></p>

<p align="right"><a href="#index">⬆ Back to Index</a></p>

---

# Program 11: Complexity using math module

## Objective
Write a Python program to demonstrate different complexities using the math module.

## Program
```python
import math
import time

n = 10

# O(1) - Constant Complexity
print("O(1) - Constant:", 1)

# O(log n) - Logarithmic Complexity
print("O(log n):", math.log2(n))

# O(n) - Linear Complexity
print("O(n) - Linear:", n)

# O(n log n) - Linearithmic Complexity
print("O(n log n):", n * math.log2(n))

# O(n^2) - Quadratic Complexity
print("O(n^2) - Quadratic:", n ** 2)

# O(2^n) - Exponential Complexity
print("O(2^n) - Exponential:", 2 ** n)

# O(n!) - Factorial Complexity
print("O(n!) - Factorial:", math.factorial(n))
```

## Output
<p align="center"><img src="https://github.com/user-attachments/assets/d65746ad-1eca-45d7-ad1a-49da748976ca" width="450" alt="Output of Program 11"></p>

<p align="right"><a href="#index">⬆ Back to Index</a></p>

---

# Program 12: Complexity Analysis

## Objective
To write a Python program to show multiple graphs of the different complexities.

## Program
```python
import matplotlib.pyplot as plt
import math
x = [1, 2, 3, 4, 5]
y = [10, 15, 13, 17, 20]
y1=[math.log(i) for i in x]
y2=[i for i in x]
y3=[i*math.log(i) for i in x]
y4=[i*i for i in x]
y5=[i*i*i for i in x]
y6=[math.factorial(i) for i in x]
y7=[math.pow(2,i) for i in x]
y8=[math.sqrt(i) for i in x]

plt.plot(x, y1, marker='o')
plt.plot(x, y2, marker='o')
plt.plot(x, y3, marker='o')
plt.plot(x, y4, marker='o')
plt.plot(x, y5, marker='o')
plt.plot(x, y6, marker='o')
plt.plot(x, y7, marker='o')
plt.plot(x, y8, marker='o')
plt.title("Line Graph")
plt.xlabel("X-axis")
plt.ylabel("Y-axis")
plt.grid(True)
plt.show()
```

## Output
<p align="center"><img src="https://github.com/user-attachments/assets/8f2829d8-897d-4070-8a50-126b3389b04a" width="600" alt="Complexity comparison graph"></p>

<p align="right"><a href="#index">⬆ Back to Index</a></p>

---

# Program 13: Linear Search

## Objective
Write a Python program for linear search.

## Algorithm
```text
Function Main
    Declare Integer i, n, num, low, high, mid

    Input n
    Declare Integer Array numbers[n]

    For i = 0 to n-1
        Input numbers[i]
    End
    Input num
    For i = 0 to n-1
        If numbers[i]==num
            Output "Found"
        End
    End
End
```

## Program
```python
def linear_search(arr, target):
    for i in range(len(arr)):
        if arr[i] == target:
            return i
    return -1


numbers = []

total_elements = int(input("How many numbers do you want to enter? "))

for i in range(total_elements):
    num = int(input("Enter number"))
    numbers.append(num)

target_number = int(input("Enter the number to be searched "))
result = linear_search(numbers, target_number)

print("Index position", result)
```

## Output
<p align="center"><img src="https://github.com/user-attachments/assets/920d335f-db81-46ee-8db7-3cb2d519e249" width="520" alt="Output of linear search"></p>

## Flowgorithm
<p align="center"><img src="https://github.com/user-attachments/assets/6f91a33e-4d8b-428b-8d2f-38f75955ba70" width="400" alt="Flowchart of linear search"></p>

<p align="right"><a href="#index">⬆ Back to Index</a></p>

---

# Program 14: Binary Search

## Objective
Write a Python program for binary search.

## Algorithm
```text
Function Main
    Declare Integer i, n, num, low, high, mid

    Input n
    Declare Integer Array numbers[n]

    For i = 0 to n-1
        Input numbers[i]
    End
    Assign low = 0
    Assign high = n-1
    Input num
    While low<=high
        Assign mid = (low+high)/2
        If numbers[mid]==num
        Else
            If numbers[mid]<num
                Assign low = mid+1
            Else
                Assign high = mid-1
            End
        End
    End
    Output mid+1
End
```

## Program
```python
def binary_search(arr, target):
    low = 0
    high = len(arr) - 1

    while low <=high:
        mid = (low + high) // 2

        if arr[mid] == target:
            return mid  # Target found
        elif arr[mid] < target:
            low = mid + 1  # Search right half
        else:
            high = mid - 1  # Search left half

    return -1


numbers = []
total_elements = int(input("How many numbers do you want to enter? "))

for i in range(total_elements):
    num = int(input("Enter number"))
    numbers.append(num)


numbers.sort()
print("Sorted list for Binary Search", numbers)

target_number = int(input("Enter the number to be searched: "))
result = binary_search(numbers, target_number)

print("Index position", result)
```

## Output
<p align="center"><img src="https://github.com/user-attachments/assets/f262f4fd-52f1-4ac3-bea8-f3ea6bfd3e7e" width="560" alt="Output of binary search"></p>

## Flowgorithm
<p align="center"><img src="https://github.com/user-attachments/assets/f10307e7-097a-4847-843e-50d0ee712b49" width="400" alt="Flowchart of binary search"></p>

<p align="right"><a href="#index">⬆ Back to Index</a></p>

---

# Program 15: Insertion Sort

## Objective
Write a Python program for insertion sort.

## Program
```python
def insertion_sort(arr):
    for i in range(1, len(arr)):
        key = arr[i]
        j = i - 1

        # Move elements of arr[0..i-1] that are greater than key
        # to one position ahead of their current position
        while j >= 0 and key < arr[j]:
            arr[j + 1] = arr[j]
            j -= 1
        arr[j + 1] = key


numbers = []
total_elements = int(input("How many numbers do you want to enter? "))

for i in range(total_elements):
    num = int(input(f"Enter number {i+1}: "))
    numbers.append(num)

insertion_sort(numbers)
print("Sorted list (Insertion Sort):", numbers)
```

## Output
<p align="center"><img src="https://github.com/user-attachments/assets/4db55c83-b740-4f4c-8071-54d42a57b244" width="578" alt="Output of insertion sort"></p>

<p align="right"><a href="#index">⬆ Back to Index</a></p>

---

# Program 16: Merge Sort

## Objective
Write a Python program for merge sort.

## Program
```python
def merge_sort(arr):
    if len(arr) > 1:
        mid = len(arr) // 2
        left_half = arr[:mid]
        right_half = arr[mid:]

        merge_sort(left_half)
        merge_sort(right_half)

        i = j = k = 0
        while i < len(left_half) and j < len(right_half):
            if left_half[i] < right_half[j]:
                arr[k] = left_half[i]
                i += 1
            else:
                arr[k] = right_half[j]
                j += 1
            k += 1

        # Check if any element was left in left_half
        while i < len(left_half):
            arr[k] = left_half[i]
            i += 1
            k += 1

        # Check if any element was left in right_half
        while j < len(right_half):
            arr[k] = right_half[j]
            j += 1
            k += 1


numbers = []
total_elements = int(input("How many numbers do you want to enter? "))

for i in range(total_elements):
    num = int(input("Enter number"))
    numbers.append(num)

merge_sort(numbers)
print("Sorted list (Merge Sort):", numbers)
```

## Output
<p align="center"><img src="https://github.com/user-attachments/assets/8c71a8ec-b465-4f65-b51f-ccc3877d5a73" width="587" alt="Output of merge sort"></p>

<p align="right"><a href="#index">⬆ Back to Index</a></p>

---

# Program 17: Quick Sort

## Objective
Write a Python program for quick sort.

## Program
```python
def quick_sort(arr):

    if len(arr) <= 1:
        return arr

    pivot = arr[len(arr) // 2]
    left = [x for x in arr if x < pivot]
    middle = [x for x in arr if x == pivot]
    right = [x for x in arr if x > pivot]

    return quick_sort(left) + middle + quick_sort(right)


numbers = []
total_elements = int(input("How many numbers do you want to enter? "))

for i in range(total_elements):
    num = int(input("Enter number"))
    numbers.append(num)


sorted_numbers = quick_sort(numbers)
print("Sorted list (Quick Sort):", sorted_numbers)
```

## Output
<p align="center"><img src="https://github.com/user-attachments/assets/51c89e30-594d-4c37-8343-46731034a5bd" width="512" alt="Output of quick sort"></p>

<p align="right"><a href="#index">⬆ Back to Index</a></p>

---

# Program 18: Bubble Sort

## Objective
Write a Python program for bubble sort.

## Program
```python
def bubble_sort(arr):
    n = len(arr)
    for i in range(n):
        for j in range(0, n - i - 1):
            if arr[j] > arr[j + 1]:
                # Swap the elements
                arr[j], arr[j + 1] = arr[j + 1], arr[j]


numbers = []
total_elements = int(input("How many numbers do you want to enter? "))

for i in range(total_elements):
    num = int(input("Enter number"))
    numbers.append(num)

bubble_sort(numbers)
print("Sorted list (Bubble Sort):", numbers)
```

## Output
<p align="center"><img src="https://github.com/user-attachments/assets/c490f336-3dae-444e-a9fd-b42014de9b81" width="561" alt="Output of bubble sort"></p>

<p align="right"><a href="#index">⬆ Back to Index</a></p>

---

# Program 19: Selection Sort

## Objective
Write a Python program for selection sort.

## Program
```python
def selection_sort(arr):
    n = len(arr)
    for i in range(n):
        min_idx = i
        for j in range(i + 1, n):
            if arr[j] < arr[min_idx]:
                min_idx = j

        # Swap the found minimum element with the first element
        arr[i], arr[min_idx] = arr[min_idx], arr[i]


numbers = []
total_elements = int(input("How many numbers do you want to enter? "))

for i in range(total_elements):
    num = int(input("Enter number"))
    numbers.append(num)

selection_sort(numbers)
print("Sorted list (Selection Sort):", numbers)
```

## Output
<p align="center"><img src="https://github.com/user-attachments/assets/2a8bc5f1-6f50-4bb6-a86a-301a1c16d94a" width="596" alt="Output of selection sort"></p>

<p align="right"><a href="#index">⬆ Back to Index</a></p>

---

# Program 20: Graphs

## Objective
To write a Python program to depict the graph given below using classes and objects.

<p align="center"><img src="https://github.com/user-attachments/assets/87cf3180-b50e-4d54-ab04-a56bbc398032" width="700" alt="Graph diagram for Program 20"></p>

## Program
```python
class Node:
    def __init__(self,data):
        self.data=data
        self.neighbors=[]
class Graph:
    def __init__(self):
        self.nodes = []
    def add_node(self,data):
        node = Node(data)
        self.nodes.append(node)
        return node
    def add_edge(self,node1,node2):
        node1.neighbors.append(node2)
        node2.neighbors.append(node1)
    def print_graph(self):
        for node in self.nodes:
            print(node.data, "->",end="  ")

            for neighbor in node.neighbors :
                print(neighbor.data, end=" ")
            print()
graph=Graph()
A= graph.add_node("A")
B = graph.add_node("B")
C = graph.add_node("C")
D = graph.add_node("D")
E = graph.add_node("E")
F= graph.add_node("F")
G= graph.add_node("G")

# Add edges
graph.add_edge(A, B)
graph.add_edge(A, D)
graph.add_edge(B, C)
graph.add_edge(C, E)
graph.add_edge(C, G)
graph.add_edge(D, F)
graph.add_edge(B, F)
graph.add_edge(G, E)
graph.add_edge(E, B)
graph.add_edge(E, F)
graph.add_edge(F, A)

# Print graph
graph.print_graph()
```

## Output
<p align="center"><img src="https://github.com/user-attachments/assets/5651fa1a-b668-4086-a880-0e73e08e937f" width="320" alt="Output of Program 20"></p>

<p align="right"><a href="#index">⬆ Back to Index</a></p>

---

# Program 21: Graphs 2

## Objective
To write a Python program to depict the graph given below using classes and objects.

<p align="center"><img src="https://github.com/user-attachments/assets/a2e23372-020a-4a93-abad-f87629cde568" width="700" alt="Graph diagram for Program 21"></p>

## Program
```python
class Node:
    def __init__(self,data):
        self.data=data
        self.neighbors=[]
class Graph:
    def __init__(self):
        self.nodes = []
    def add_node(self,data):
        node = Node(data)
        self.nodes.append(node)
        return node
    def add_edge(self,node1,node2):
        node1.neighbors.append(node2)
        node2.neighbors.append(node1)
    def print_graph(self):
        for node in self.nodes:
            print(node.data, "->",end="  ")

            for neighbor in node.neighbors :
                print(neighbor.data, end="")
            print()
graph=Graph()
A= graph.add_node("A")
B = graph.add_node("B")
C = graph.add_node("C")
D = graph.add_node("D")
E = graph.add_node("E")
F= graph.add_node("F")
G= graph.add_node("G")
H= graph.add_node("H")

# Add edges
graph.add_edge(A, B)
graph.add_edge(A, D)
graph.add_edge(B, C)
graph.add_edge(C, E)
graph.add_edge(C, H)
graph.add_edge(C, G)
graph.add_edge(D, F)
graph.add_edge(B, F)
graph.add_edge(G, E)
graph.add_edge(G, H)
graph.add_edge(E, B)
graph.add_edge(E, F)
graph.add_edge(F, A)
graph.add_edge(H, A)

# Print graph
graph.print_graph()
```

## Output
<p align="center"><img src="https://github.com/user-attachments/assets/0b1bea40-e334-468e-b875-5d9aa36b66f0" width="320" alt="Output of Program 21"></p>

<p align="right"><a href="#index">⬆ Back to Index</a></p>

---

# Program 22: BFS

## Objective
Write a Python program for BFS traversal in a graph using classes and objects.

## Program
```python
from collections import deque

class Node:
    def __init__(self, data):
        self.data = data
        self.neighbors = []


class Graph:
    def __init__(self):
        self.nodes = []

    def add_node(self, data):
        node = Node(data)
        self.nodes.append(node)
        return node

    def add_edge(self, node1, node2):
        node1.neighbors.append(node2)
        node2.neighbors.append(node1)

    def print_graph(self):
        for node in self.nodes:
            print(node.data, "->", end=" ")
            for neighbor in node.neighbors:
                print(neighbor.data, end=" ")
            print()

    def BFS(self, start):
        visited = set()
        queue = deque([start])
        visited.add(start)

        while queue:
            node = queue.popleft()
            print(node.data, end=" ")

            for neighbor in node.neighbors:
                if neighbor not in visited:
                    visited.add(neighbor)
                    queue.append(neighbor)


# Create graph
graph = Graph()

A = graph.add_node("A")
B = graph.add_node("B")
C = graph.add_node("C")
D = graph.add_node("D")
E = graph.add_node("E")

# Add edges
graph.add_edge(A, B)
graph.add_edge(A, C)
graph.add_edge(B, D)
graph.add_edge(C, D)
graph.add_edge(D, E)

# Print graph
print("Graph:")
graph.print_graph()

print("BFS Traversal:")
graph.BFS(A)
print()
```

## Output
<p align="center"><img src="https://github.com/user-attachments/assets/fc469f2c-9d4d-4eb3-bba1-d69ea984dde5" width="320" alt="Output of BFS"></p>

<p align="right"><a href="#index">⬆ Back to Index</a></p>

---

# Program 23: DFS

## Objective
Write a Python program for DFS traversal in a graph using classes and objects.

## Program
```python
class Node:
    def __init__(self, data):
        self.data = data
        self.neighbors = []


class Graph:
    def __init__(self):
        self.nodes = []

    def add_node(self, data):
        node = Node(data)
        self.nodes.append(node)
        return node

    def add_edge(self, node1, node2):
        node1.neighbors.append(node2)
        node2.neighbors.append(node1)

    def print_graph(self):
        for node in self.nodes:
            print(node.data, "->", end=" ")
            for neighbor in node.neighbors:
                print(neighbor.data, end=" ")
            print()

    def DFS(self, start, visited=None):
        if visited is None:
            visited = set()

        visited.add(start)
        print(start.data, end=" ")

        for neighbor in start.neighbors:
            if neighbor not in visited:
                self.DFS(neighbor, visited)


# Create graph
graph = Graph()

A = graph.add_node("A")
B = graph.add_node("B")
C = graph.add_node("C")
D = graph.add_node("D")
E = graph.add_node("E")

# Add edges
graph.add_edge(A, B)
graph.add_edge(A, C)
graph.add_edge(B, D)
graph.add_edge(C, D)
graph.add_edge(D, E)

print("Graph:")
graph.print_graph()

print("DFS Traversal:")
graph.DFS(A)
print()
```

## Output
<p align="center"><img src="https://github.com/user-attachments/assets/c29dac71-aea2-48fb-a075-8a5111ff0b3e" width="320" alt="Output of DFS"></p>

<p align="right"><a href="#index">⬆ Back to Index</a></p>

---

# Program 24: Directed Graph

## Objective
Write a Python program to show a directed graph using classes and objects.

## Program
```python
class Node:
    def __init__(self, data):
        self.data = data
        self.neighbors = []


class Graph:
    def __init__(self):
        self.nodes = []

    def add_node(self, data):
        node = Node(data)
        self.nodes.append(node)
        return node

    def add_edge(self, node1, node2):
        node1.neighbors.append(node2)

    def print_graph(self):
        for node in self.nodes:
            print(node.data, "->", end=" ")
            for neighbor in node.neighbors:
                print(neighbor.data, end=" ")
            print()


graph = Graph()

A = graph.add_node("A")
B = graph.add_node("B")
C = graph.add_node("C")
D = graph.add_node("D")

graph.add_edge(A, B)
graph.add_edge(A, C)
graph.add_edge(B, D)
graph.add_edge(C, D)

graph.print_graph()
```

## Output
<p align="center"><img src="https://github.com/user-attachments/assets/78dbf4f6-c3b2-44d7-9b32-b677a33a74fe" width="300" alt="Output of directed graph"></p>

<p align="right"><a href="#index">⬆ Back to Index</a></p>

---

# Program 25: Weighted Graph

## Objective
To write a Python program to depict a weighted graph.

## Program
```python
class Node:
    def __init__(self, data):
        self.data = data
        self.neighbors = []


class Graph:
    def __init__(self):
        self.nodes = []

    def add_node(self, data):
        node = Node(data)
        self.nodes.append(node)
        return node

    def add_edge(self, node1, node2, weight):
        node1.neighbors.append((node2, weight))
        node2.neighbors.append((node1, weight))

    def print_graph(self):
        for node in self.nodes:
            print(node.data, "->", end=" ")

            for neighbor, weight in node.neighbors:
                print(f"{neighbor.data}({weight})", end=" ")

            print()
graph = Graph()

A = graph.add_node("A")
B = graph.add_node("B")
C = graph.add_node("C")
D = graph.add_node("D")
E = graph.add_node("E")

# Add edges
graph.add_edge(A, B,2)
graph.add_edge(A, C,3)
graph.add_edge(B, D,5)
graph.add_edge(C, D,7)
graph.add_edge(D, E,9)

# Print graph
graph.print_graph()
```

## Output
<p align="center"><img src="https://github.com/user-attachments/assets/44ebfd33-1ef0-40be-9194-458a393bfa56" width="320" alt="Output of weighted graph"></p>

<p align="right"><a href="#index">⬆ Back to Index</a></p>

---

# Program 26: Undirected Graph

## Objective
Write a Python program to show an undirected graph.

## Program
```python
class Node:
    def __init__(self, data):
        self.data = data
        self.neighbors = []


class Graph:
    def __init__(self):
        self.nodes = []

    def add_node(self, data):
        node = Node(data)
        self.nodes.append(node)
        return node

    def add_edge(self, node1, node2):
        node1.neighbors.append(node2)
        node2.neighbors.append(node1)

    def print_graph(self):
        for node in self.nodes:
            print(node.data, "->", end=" ")
            for neighbor in node.neighbors:
                print(neighbor.data, end=" ")
            print()


graph = Graph()

A = graph.add_node("A")
B = graph.add_node("B")
C = graph.add_node("C")
D = graph.add_node("D")

graph.add_edge(A, B)
graph.add_edge(A, C)
graph.add_edge(B, D)

graph.print_graph()
```

## Output
<p align="center"><img src="https://github.com/user-attachments/assets/e49c821f-743c-4807-88f2-2e6856f36d15" width="300" alt="Output of undirected graph"></p>

<p align="right"><a href="#index">⬆ Back to Index</a></p>

---

# Program 27: Weighted Directed Graph

## Objective
Write a Python program to show a weighted directed graph using classes and objects.

## Program
```python
class Node:
    def __init__(self, data):
        self.data = data
        self.neighbors = []


class Graph:
    def __init__(self):
        self.nodes = []

    def add_node(self, data):
        node = Node(data)
        self.nodes.append(node)
        return node

    def add_edge(self, node1, node2, weight):
        node1.neighbors.append((node2, weight))

    def print_graph(self):
        for node in self.nodes:
            print(node.data, "->", end=" ")
            for neighbor, weight in node.neighbors:
                print(f"({neighbor.data}, weight={weight})", end=" ")
            print()


graph = Graph()

A = graph.add_node("A")
B = graph.add_node("B")
C = graph.add_node("C")
D = graph.add_node("D")

graph.add_edge(A, B, 5)
graph.add_edge(A, C, 3)
graph.add_edge(B, D, 7)
graph.add_edge(C, D, 2)

graph.print_graph()
```

## Output
<p align="center"><img src="https://github.com/user-attachments/assets/a79c3647-2b1e-498f-b405-2322549f2698" width="450" alt="Output of weighted directed graph"></p>

<p align="right"><a href="#index">⬆ Back to Index</a></p>

---

# Program 28: Weighted Undirected Graph

## Objective
Write a Python program to show a weighted undirected graph using classes and objects.

## Program
```python
class Node:
    def __init__(self, data):
        self.data = data
        self.neighbors = []


class Graph:
    def __init__(self):
        self.nodes = []

    def add_node(self, data):
        node = Node(data)
        self.nodes.append(node)
        return node

    def add_edge(self, node1, node2, weight):
        node1.neighbors.append((node2, weight))
        node2.neighbors.append((node1, weight))

    def print_graph(self):
        for node in self.nodes:
            print(node.data, "->", end=" ")
            for neighbor, weight in node.neighbors:
                print(f"({neighbor.data}, weight={weight})", end=" ")
            print()


graph = Graph()

A = graph.add_node("A")
B = graph.add_node("B")
C = graph.add_node("C")
D = graph.add_node("D")

graph.add_edge(A, B, 5)
graph.add_edge(A, C, 3)
graph.add_edge(B, D, 7)
graph.add_edge(C, D, 2)

graph.print_graph()
```

## Output
<p align="center"><img src="https://github.com/user-attachments/assets/09660f42-3e0b-4cd5-ab5d-f62f21cea85e" width="450" alt="Output of weighted undirected graph"></p>

<p align="right"><a href="#index">⬆ Back to Index</a></p>

---

# Program 29: Dijkstra Algorithm

## Objective
Write a Python program to show Dijkstra's algorithm.

## Program
```python
class Node:
    def __init__(self, data):
        self.data = data
        self.neighbors = []


class Graph:
    def __init__(self):
        self.nodes = []

    def add_node(self, data):
        node = Node(data)
        self.nodes.append(node)
        return node

    def add_edge(self, node1, node2, weight):
        node1.neighbors.append((node2, weight))
        node2.neighbors.append((node1, weight))

    def print_graph(self):
        for node in self.nodes:
            print(node.data, "->", end=" ")

            for neighbor, weight in node.neighbors:
                print(f"{neighbor.data}({weight})", end=" ")

            print()

    def dijkstra(self, source):
        distance = {}

        # Step 1: Initialize distances
        for node in self.nodes:
            distance[node] = float('inf')

        distance[source] = 0

        visited = set()

        # Step 2: Repeat until all nodes are visited
        while len(visited) < len(self.nodes):

            # Find minimum-distance unvisited node
            current = None
            min_distance = float('inf')

            for node in self.nodes:
                if node not in visited and distance[node] < min_distance:
                    min_distance = distance[node]
                    current = node

            # No reachable node left
            if current is None:
                break

            # Mark current node visited
            visited.add(current)

            # Relax edges
            for neighbor, weight in current.neighbors:
                new_distance = distance[current] + weight

                if new_distance < distance[neighbor]:
                    distance[neighbor] = new_distance

        return distance


# Create graph
g = Graph()

A = g.add_node("A")
B = g.add_node("B")
C = g.add_node("C")
D = g.add_node("D")

# Add weighted edges
g.add_edge(A, B, 4)
g.add_edge(A, C, 2)
g.add_edge(C, B, 1)
g.add_edge(B, D, 3)
g.add_edge(C, D, 5)

# Find shortest distances from A
distance = g.dijkstra(A)

# Print result
for node, dist in distance.items():
    print(node.data, "=", dist)
```

## Output
<p align="center"><img src="https://github.com/user-attachments/assets/2d2d6ffd-458a-4c1e-9a1a-8d491e4248b8" width="300" alt="Output of Dijkstra"></p>

<p align="right"><a href="#index">⬆ Back to Index</a></p>

---

# Program 30: Bellman-Ford Algorithm

## Objective
Write a Python program to demonstrate the Bellman-Ford algorithm.

## Program
```python
class Node:
    def __init__(self, data):
        self.data = data
        self.neighbors = []


class Graph:
    def __init__(self):
        self.nodes = []

    def add_node(self, data):
        node = Node(data)
        self.nodes.append(node)
        return node

    def add_edge(self, node1, node2, weight):
        node1.neighbors.append((node2, weight))
        #node2.neighbors.append((node1, weight))

    def print_graph(self):
        for node in self.nodes:
            print(node.data, "->", end=" ")

            for neighbor, weight in node.neighbors:
                print(f"{neighbor.data}({weight})", end=" ")

            print()

    def bellman_ford(self, source):

        # Step 1: Initialize distances
        distance = {}

        for node in self.nodes:
            distance[node] = float('inf')

        distance[source] = 0

        # Step 2: Relax all edges V-1 times
        for i in range(len(self.nodes) - 1):

            for node in self.nodes:

                for neighbor, weight in node.neighbors:

                    if distance[node] != float('inf'):

                        new_distance = distance[node] + weight

                        if new_distance < distance[neighbor]:
                            distance[neighbor] = new_distance

        # Step 3: Check for negative weight cycle
        for node in self.nodes:

            for neighbor, weight in node.neighbors:

                if distance[node] != float('inf'):

                    if distance[node] + weight < distance[neighbor]:
                        print("Negative weight cycle detected!")
                        return None

        return distance


# Create graph
g = Graph()

A = g.add_node("A")
B = g.add_node("B")
C = g.add_node("C")
D = g.add_node("D")

# Add edges
g.add_edge(A, B, 4)
g.add_edge(A, C, 2)
g.add_edge(B, C, -3)
g.add_edge(C, D, 5)
g.add_edge(B, D, 4)

# Print graph
g.print_graph()

# Bellman-Ford
distance = g.bellman_ford(A)

print("\nShortest distances from A:")

if distance is not None:
    for node, dist in distance.items():
        print(node.data, "=", dist)
```

## Output
<p align="center"><img src="https://github.com/user-attachments/assets/79360a11-f743-4c4c-8c91-35c61bc024eb" width="400" alt="Output of Bellman-Ford"></p>

<p align="right"><a href="#index">⬆ Back to Index</a></p>

---

# Program 31: Execution Time

## Objective
Write a Python program to show the execution time of a program.

## Program
```python
# Finding Execution Time

import time

start = time.time()

# Program
for i in range(1000000):
    pass

end = time.time()

print("Execution Time:", end - start, "seconds")
```

## Output
<p align="center"><img src="https://github.com/user-attachments/assets/ce55bcfd-e39a-4ce6-8360-928c486045fb" width="520" alt="Output of execution time"></p>

<p align="right"><a href="#index">⬆ Back to Index</a></p>

---

# Program 32: Memory Used

## Objective
Write a Python program to show the memory used by a program.

## Program
```python
# Finding Memory Usage

import tracemalloc

tracemalloc.start()

# Program
a = [i for i in range(100000)]

current, peak = tracemalloc.get_traced_memory()

print("Current Memory:", current, "bytes")
print("Peak Memory:", peak, "bytes")

tracemalloc.stop()
```

## Output
<p align="center"><img src="https://github.com/user-attachments/assets/cd34c261-fb6e-4b3a-8cda-5ad363d3366c" width="450" alt="Output of memory usage"></p>

<p align="right"><a href="#index">⬆ Back to Index</a></p>

---

<div align="center">

**Nayesha Shankar** · 240069 · Mody University of Science and Technology

</div>
