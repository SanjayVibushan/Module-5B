# NumPy Program: Column-wise Sorting of a 2D Array

## 🎯 Aim
To write a **NumPy** program that sorts the elements in each column of a given 2D array in ascending order.

## 🧠 Algorithm

1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Accept a 2D NumPy array from the user.
3. **Sort Column-wise**: Use the `np.sort()` function with `axis=0` to sort each column in ascending order.
4. **Store Result**: Store the sorted result in a new array.
5. **Display Output**: Print the original array and the column-wise sorted array.

## 🧾 Program
```
import numpy as np

a = np.array([[3, 2, 1],
              [6, 5, 4],
              [9, 8, 7]])

print("Original Array:")
print(a)

b = np.sort(a, axis=0)

print("Column-wise Sorted Array:")
print(b)
```
## Output
<img width="1311" height="717" alt="image" src="https://github.com/user-attachments/assets/47887cc9-c44a-4f6b-b63d-3de429f1c698" />

## Result
Thus, the Python program to sort the elements of a 2D NumPy array column-wise in ascending order using np.sort() with axis=0 was executed successfully.
