# NumPy Program: Column-wise Sorting of a 2D Array

## 🎯 Aim
To write a **NumPy** program that sorts the elements in each column of a given 2D array in ascending order.

## 🧠 Algorithm

1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Accept a 2D NumPy array from the user.
3. **Sort Column-wise**: Use the `np.sort()` function with `axis=0` to sort each column in ascending order.
4. **Store Result**: Store the sorted result in a new array.
5. **Display Output**: Print the original array and the column-wise sorted array.

## 💻 Program

```python
import numpy as np

# Input 2D array
rows = int(input("Enter number of rows: "))
cols = int(input("Enter number of columns: "))

elements = list(map(int, input(f"Enter {rows * cols} elements separated by space: ").split()))
arr = np.array(elements).reshape(rows, cols)

# Sort each column in ascending order (axis=0)
sorted_arr = np.sort(arr, axis=0)

# Display the original and sorted arrays
print("\nOriginal 2D Array:")
print(arr)

print("\nColumn-wise Sorted Array (Ascending):")
print(sorted_arr)

```

## 📤 Output

```text
Enter number of rows: 3
Enter number of columns: 3
Enter 9 elements separated by space: 9 2 7 4 8 1 6 3 5

Original 2D Array:
[[9 2 7]
 [4 8 1]
 [6 3 5]]

Column-wise Sorted Array (Ascending):
[[4 2 1]
 [6 3 5]
 [9 8 7]]

```

## ✅ Result

Thus, the NumPy program to sort the elements in each column of a given 2D array in ascending order was executed successfully and the output was verified.
