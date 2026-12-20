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

df1 = pd.DataFrame({
    'Name': ['Arun', 'Bala'],
    'Age': [20, 21]
})

df2 = pd.DataFrame({
    'Name': ['Chitra', 'Divya'],
    'Age': [22, 23]
})

# Join DataFrames row-wise
df3 = pd.concat([df1, df2], axis=0, ignore_index=True)

print("First DataFrame:")
print(df1)

print("Second DataFrame:")
print(df2)

print("Combined DataFrame:")
print(df3)
```

## Output
```
First DataFrame:
   Name  Age
0  Arun   20
1  Bala   21

Second DataFrame:
     Name  Age
0  Chitra   22
1  Divya   23

Combined DataFrame:
     Name  Age
0    Arun   20
1    Bala   21
2  Chitra   22
3   Divya   23
```


## Result
The program was executed successfully, and two DataFrames were joined row-wise using the Pandas concat() function. The combined data was stored in a new DataFrame.




