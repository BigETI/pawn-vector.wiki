# Description
Remove all occurences of a string of the vector
# Syntax
```PAWN
VECTOR_remove_str(&Vector:vector, const value[])
```
# Example
```PAWN
new Vector:vector;
VECTOR_push_back_str(vector, "abc");
VECTOR_push_back_str(vector, "def");
VECTOR_push_back_str(vector, "ghi");
VECTOR_remove_str(vector, "def");
```
