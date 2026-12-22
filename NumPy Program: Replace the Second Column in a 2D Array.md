# NumPy Program: Replace the Second Column in a 2D Array

## 🎯 Aim
To write a **NumPy** program that deletes the second column from a given 2D array and inserts a new column at the same position.

## 🧠 Algorithm
1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Get a 2D NumPy array and a new column (as another array) from the user.
3. **Delete Column**: Use `np.delete()` to remove the second column (index 1) from the original array.
4. **Insert Column**: Use `np.insert()` to insert the new column at the second column's original position.
5. **Display Result**: Print the updated array with the replaced column.

## 💻 Program

```python
import numpy as np

# Input 2D array
rows = int(input("Enter number of rows: "))
cols = int(input("Enter number of columns: "))

elements = list(map(int, input(f"Enter {rows * cols} elements separated by space: ").split()))
arr = np.array(elements).reshape(rows, cols)

# Input new column elements
new_col = list(map(int, input(f"Enter {rows} elements for the new second column: ").split()))
new_col = np.array(new_col)

# Delete the second column (index 1, axis=1)
arr_deleted = np.delete(arr, 1, axis=1)

# Insert the new column at index 1 (axis=1)
updated_arr = np.insert(arr_deleted, 1, new_col, axis=1)

# Display the original and updated arrays
print("\nOriginal 2D Array:")
print(arr)

print("\nArray after replacing the second column:")
print(updated_arr)

```

## 📤 Output

```text
Enter number of rows: 3
Enter number of columns: 3
Enter 9 elements separated by space: 1 2 3 4 5 6 7 8 9
Enter 3 elements for the new second column: 10 20 30

Original 2D Array:
[[1 2 3]
 [4 5 6]
 [7 8 9]]

Array after replacing the second column:
[[ 1 10  3]
 [ 4 20  6]
 [ 7 30  9]]

```

## ✅ Result

Thus, the NumPy program to delete the second column from a given 2D array and insert a new column at the same position was executed successfully and the output was verified.
