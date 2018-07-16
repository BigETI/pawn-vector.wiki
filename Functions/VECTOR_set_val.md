# Description
Set a value at the specified index inside the vector
# Syntax
```PAWN
VECTOR_set_val(Vector:vector, index, value)
```
# Example
```PAWN
new Vector:vector;
VECTOR_resize(vector, 3);
VECTOR_set_val(vector, 0, 10);
VECTOR_set_val(vector, 1, 20);
VECTOR_set_val(vector, 2, 30);
```
