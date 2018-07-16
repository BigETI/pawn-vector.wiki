# Description
Find the index of the specified array inside the vector
# Returns
The index of the found array after or at the specified index if successful, otherwise `INVALID_VECTOR_INDEX`
# Syntax
```PAWN
VECTOR_find_arr(Vector:vector, const value[], value_len = sizeof value, from_index = 0)
```
# Example
```PAWN
new Vector:vector, arr_1[10] = {10, ...}, , arr_2[20] = {20, ...}, , arr_3[30] = {30, ...};
VECTOR_push_back_arr(vector, arr_1);
VECTOR_push_back_arr(vector, arr_2);
VECTOR_push_back_arr(vector, arr_3);
printf("\"arr_2\" found at vector index %d", VECTOR_find_arr(vector, arr_2));
```
