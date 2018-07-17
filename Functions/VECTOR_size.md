# Description
Get the size of the vector
# Returns
Size of the vector
# Syntax
```PAWN
VECTOR_size(Vector:vector)
```
# Example
```PAWN
new Vector:vector;
VECTOR_push_back_val(vector, 10);
VECTOR_push_back_val(vector, 20);
VECTOR_push_back_val(vector, 30);
printf("Size of vector: %d", VECTOR_size(vector));
```
