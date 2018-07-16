# Description
Remove all occurences of an array of the vector
# Syntax
```PAWN
VECTOR_remove_arr(&Vector:vector, const value[], value_len = sizeof value)
```
# Example
```PAWN
new Vector:vector, arr_1[10] = {10, ...}, , arr_2[20] = {20, ...}, , arr_3[30] = {30, ...};
VECTOR_push_back_arr(vector, arr_1);
VECTOR_push_back_arr(vector, arr_2);
VECTOR_push_back_arr(vector, arr_3);
VECTOR_remove_arr(vector, arr_2);
```
