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

## 🧾 Program
```
import numpy as np

x = np.array([5, 10, 15, 20, 25])
y = np.array([3, 12, 15, 18, 30])

result = np.where(x >= y)

print("Array x:", x)
print("Array y:", y)
print("Indices:", result[0])

```

## Output
```
Array x: [ 5 10 15 20 25]
Array y: [ 3 12 15 18 30]
Indices: [0 2 3]
```
## Result
The NumPy program was successfully written to find the indices where elements of array x are greater than or equal to the corresponding elements of array y.

The resulting indices are [0, 2, 3].
