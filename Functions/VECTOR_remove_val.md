# Description
Remove all occurences of a value of the vector
# Syntax
```PAWN
VECTOR_remove_val(&Vector:vector, value)
```
# Example
```PAWN
new Vector:vector;
VECTOR_push_back_val(vector, 10);
VECTOR_push_back_val(vector, 20);
VECTOR_push_back_val(vector, 30);
VECTOR_remove_val(vector, 20);
```
