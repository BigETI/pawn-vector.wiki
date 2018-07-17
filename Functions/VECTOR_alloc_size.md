# Description
Get the allocated size of the vector.
Use [VECTOR_size](VECTOR_size) to get the size of the vector.
# Returns
Allocated size of the vector
# Syntax
```PAWN
VECTOR_alloc_size(Vector:vector)
```
# Example
```PAWN
new Vector:vector;
VECTOR_push_back_val(vector, 10);
VECTOR_push_back_val(vector, 20);
VECTOR_push_back_val(vector, 30);
printf("Allocated size of vector: %d", VECTOR_alloc_size(vector));
```
