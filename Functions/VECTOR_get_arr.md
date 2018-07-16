# Description
Get an array from the vector at the specified index
# Syntax
```PAWN
VECTOR_get_arr(Vector:vector, index, value[], value_len = sizeof value)
```
# Example
```PAWN
new Vector:vector, arr_1[10] = {10, ...}, , arr_2[20] = {20, ...}, , arr_3[30] = {30, ...}, arr[20];
VECTOR_push_back_arr(vector, arr_1);
VECTOR_push_back_arr(vector, arr_2);
VECTOR_push_back_arr(vector, arr_3);
VECTOR_get_arr(vector, 1, arr);
```
