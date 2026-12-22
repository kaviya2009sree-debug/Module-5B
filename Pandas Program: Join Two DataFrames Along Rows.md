# 🧪 Pandas Program: Join Two DataFrames Along Rows

## 🎯 AIM

To write a Python program using Pandas to **join two DataFrames along rows** (row-wise concatenation) and assign all data to a new DataFrame.

---

## 🧠 ALGORITHM

1. **Import Libraries**: Import the `pandas` library.
2. **Create First DataFrame**: Use a dictionary to create `student_data1`.
3. **Create Second DataFrame**: Use another dictionary to create `student_data2`.
4. **Concatenate DataFrames**: Use `pd.concat()` with `axis=0` to concatenate both DataFrames row-wise.
5. **Display Result**: Print the new combined DataFrame.

---

## 💻 Program

```
import pandas as pd

student_data1 = pd.DataFrame({
    'student_id': ['S1', 'S2', 'S3'],
    'name': ['Anu', 'Bala', 'Charu'],
    'marks': [85, 78, 92]
})

student_data2 = pd.DataFrame({
    'student_id': ['S4', 'S5', 'S6'],
    'name': ['Divya', 'Eshan', 'Farah'],
    'marks': [88, 69, 95]
})

new_df = pd.concat([student_data1, student_data2], axis=0)

print("Combined DataFrame:")
print(new_df)
```
## Output
<img width="392" height="262" alt="image" src="https://github.com/user-attachments/assets/42005fb3-5bb5-4d73-bdb5-a80a8a6cc34f" />

## Result
Thus, the Pandas program to join two DataFrames along rows was executed successfully and the output was verified.
