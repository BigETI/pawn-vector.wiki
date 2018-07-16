# Description
Set an array at the specified index inside the vector
# Syntax
```PAWN
VECTOR_set_arr(Vector:vector, index, const value[], value_len = sizeof value)
```
# Example
```PAWN
new Vector:vector, arr_1[10] = {10, ...}, , arr_2[20] = {20, ...}, , arr_3[30] = {30, ...};
VECTOR_resize(vector, 3);
VECTOR_set_arr(vector, 0, arr_1);
VECTOR_set_arr(vector, 1, arr_2);
VECTOR_set_arr(vector, 2, arr_3);
```
