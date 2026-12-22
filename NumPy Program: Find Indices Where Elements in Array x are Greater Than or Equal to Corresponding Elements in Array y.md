# # NumPy Program: Find Indices Where Elements in Array x are Greater Than or Equal to Corresponding Elements in Array y

## 🎯 Aim
To write a Python program using **NumPy** that finds the indices where elements in array `x` are greater than or equal to their corresponding elements in array `y`.

## 🧠 Algorithm
1. **Import NumPy**: Import the NumPy library.
2. **Define Arrays**: Define two NumPy arrays, `x` and `y`, with the same shape (i.e., same number of elements).
3. **Use Boolean Indexing**: 
   - `x > y` gives a boolean array where elements of `x` are greater than `y`.
   - `x == y` gives a boolean array where elements of `x` are equal to `y`.
4. **Find Indices**: Use `np.where()` to get the indices where the conditions `x >= y` are satisfied.
5. **Print Indices**: Print the indices where the condition holds true.

## 💻 Program

```python
import numpy as np

# Define two NumPy arrays of the same shape
x = np.array([10, 25, 30, 40, 50])
y = np.array([15, 25, 20, 45, 50])

# Find indices where elements in x are greater than or equal to y
indices = np.where(x >= y)

# Display the arrays and the resulting indices
print("Array x:", x)
print("Array y:", y)
print("Indices where x >= y:", indices[0])

```

## 📤 Output

```text
Array x: [10 25 30 40 50]
Array y: [15 25 20 45 50]
Indices where x >= y: [1 2 4]

```

## ✅ Result

Thus, the Python program using NumPy to find the indices where elements in array `x` are greater than or equal to their corresponding elements in array `y` was executed successfully and the output was verified.
