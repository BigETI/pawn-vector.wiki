# Description
Set a string at the specified index inside the vector
# Syntax
```PAWN
VECTOR_set_str(Vector:vector, index, const value[])
```
# Example
```PAWN
new Vector:vector;
VECTOR_resize(vector, 3);
VECTOR_set_str(vector, 0, "abc");
VECTOR_set_str(vector, 1, "def");
VECTOR_set_str(vector, 2, "ghi");
```
