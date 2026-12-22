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

rows = int(input("Enter number of rows: "))
cols = int(input("Enter number of columns: "))

print("Enter each row with values separated by spaces:")
data = []
for i in range(rows):
    data.append(list(map(int, input().split())))

arr = np.array(data)
sorted_arr = np.sort(arr, axis=0)

print("Original Array:")
print(arr)
print("Column-wise Sorted Array:")
print(sorted_arr)
```

## Output
<img width="535" height="397" alt="image" src="https://github.com/user-attachments/assets/a608dc67-f515-4f89-ada4-8ae104e92e9d" />

## Result
Thus, the NumPy program to sort each column of a 2D array in ascending order was executed successfully and the output was verified.
