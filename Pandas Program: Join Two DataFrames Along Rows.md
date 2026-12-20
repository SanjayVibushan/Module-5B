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

student_data1 = {
    'student_id': ['S1', 'S2', 'S3', 'S4'],
    'name': ['David', 'James', 'Paul', 'John'],
    'marks': [85, 90, 78, 92]
}

student_data2 = {
    'student_id': ['S5', 'S6', 'S7', 'S8'],
    'name': ['Peter', 'Harry', 'Sam', 'Mike'],
    'marks': [88, 76, 95, 80]
}

df1 = pd.DataFrame(student_data1)
df2 = pd.DataFrame(student_data2)

result = pd.concat([df1, df2], axis=0)

print(result)
```
## Output
<img width="1322" height="302" alt="image" src="https://github.com/user-attachments/assets/7b160c09-858a-4082-a4e4-2ecbcc2cf571" />

## Result
Thus, the Python program to join two Pandas DataFrames row-wise using pd.concat() with axis=0 was executed successfully.
