# Description
Find the index of the specified string inside the vector
# Returns
The index of the found string after or at the specified index if successful, otherwise `INVALID_VECTOR_INDEX`
# Syntax
```PAWN
VECTOR_find_str(Vector:vector, const value[], from_index = 0)
```
# Example
```PAWN
new Vector:vector;
VECTOR_push_back_str(vector, "abc");
VECTOR_push_back_str(vector, "def");
VECTOR_push_back_str(vector, "ghi");
printf("\"def\" found at vector index %d", VECTOR_find_str(vector, "def"));
```
