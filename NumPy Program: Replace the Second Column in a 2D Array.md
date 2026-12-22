# NumPy Program: Replace the Second Column in a 2D Array

## 🎯 Aim
To write a **NumPy** program that deletes the second column from a given 2D array and inserts a new column at the same position.

## 🧠 Algorithm
1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Get a 2D NumPy array and a new column (as another array) from the user.
3. **Delete Column**: Use `np.delete()` to remove the second column (index 1) from the original array.
4. **Insert Column**: Use `np.insert()` to insert the new column at the second column's original position.
5. **Display Result**: Print the updated array with the replaced column.

## 🧾 Program

```import numpy as np

rows = int(input("Enter number of rows: "))

print("Enter each row with values separated by spaces:")
data = []
for i in range(rows):
    data.append(list(map(int, input().split())))

arr = np.array(data)
new_col = np.array(list(map(int, input("Enter new column: ").split())))

temp = np.delete(arr, 1, axis=1)
result = np.insert(temp, 1, new_col, axis=1)

print("Original Array:")
print(arr)
print("Updated Array:")
print(result)
```

## Output
# NumPy Program: Replace the Second Column in a 2D Array

## 🎯 Aim
To write a **NumPy** program that deletes the second column from a given 2D array and inserts a new column at the same position.

## 🧠 Algorithm
1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Get a 2D NumPy array and a new column (as another array) from the user.
3. **Delete Column**: Use `np.delete()` to remove the second column (index 1) from the original array.
4. **Insert Column**: Use `np.insert()` to insert the new column at the second column's original position.
5. **Display Result**: Print the updated array with the replaced column.

## 🧾 Program

```import numpy as np

rows = int(input("Enter number of rows: "))

print("Enter each row with values separated by spaces:")
data = []
for i in range(rows):
    data.append(list(map(int, input().split())))

arr = np.array(data)
new_col = np.array(list(map(int, input("Enter new column: ").split())))

temp = np.delete(arr, 1, axis=1)
result = np.insert(temp, 1, new_col, axis=1)

print("Original Array:")
print(arr)
print("Updated Array:")
print(result)
```

## Output
# NumPy Program: Replace the Second Column in a 2D Array

## 🎯 Aim
To write a **NumPy** program that deletes the second column from a given 2D array and inserts a new column at the same position.

## 🧠 Algorithm
1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Get a 2D NumPy array and a new column (as another array) from the user.
3. **Delete Column**: Use `np.delete()` to remove the second column (index 1) from the original array.
4. **Insert Column**: Use `np.insert()` to insert the new column at the second column's original position.
5. **Display Result**: Print the updated array with the replaced column.

## 🧾 Program

```
import numpy as np

rows = int(input("Enter number of rows: "))

print("Enter each row with values separated by spaces:")
data = []
for i in range(rows):
    data.append(list(map(int, input().split())))

arr = np.array(data)
new_col = np.array(list(map(int, input("Enter new column: ").split())))

temp = np.delete(arr, 1, axis=1)
result = np.insert(temp, 1, new_col, axis=1)

print("Original Array:")
print(arr)
print("Updated Array:")
print(result)
```

## Output
<img width="595" height="416" alt="image" src="https://github.com/user-attachments/assets/a6c758f2-1182-404e-bf86-bf5cd1853a79" />


## Result
Thus, the NumPy program to delete the second column of a 2D array and insert a new column at the same position was executed successfully and the output was verified.
