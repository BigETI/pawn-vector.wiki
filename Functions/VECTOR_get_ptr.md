# Description
Get a pointer from the vector at the specified index
# Returns
Pointer at the specified index if successful, otherwise `MEM_NULLPTR`
# Syntax
```PAWN
Pointer:VECTOR_get_ptr(Vector:vector, index)
```
# Example
```PAWN
new Vector:vector, arr_1[10] = {10, ...}, , arr_2[20] = {20, ...}, , arr_3[30] = {30, ...}, arr[20];
VECTOR_push_back_arr(vector, arr_1);
VECTOR_push_back_arr(vector, arr_2);
VECTOR_push_back_arr(vector, arr_3);
printf("Pointer: 0x%x", _:VECTOR_get_ptr(vector, 1));
```
