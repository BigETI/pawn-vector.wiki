# Description
Get a value from the vector at the specified index
# Syntax
```PAWN
VECTOR_get_val(Vector:vector, index)
```
# Example
```PAWN
new Vector:vector;
VECTOR_push_back_val(vector, 10);
VECTOR_push_back_val(vector, 20);
VECTOR_push_back_val(vector, 30);
printf("Value: %d", VECTOR_get_val(vector, 1));
```
