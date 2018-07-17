# Description
Method to traverse through a vector
# Syntax
```PAWN
VECTOR_foreach(Pointer:value : Vector:vector)
```
# Example
```PAWN
new Vector:vector;
VECTOR_push_back_val(vector, 1);
VECTOR_push_back_val(vector, 2);
VECTOR_push_back_val(vector, 3);
VECTOR_foreach(v : vector)
{
	printf("0x%x, %d, \"%d\"", _:v, MEM_get_size(v), MEM_get_val(v));
}
```
or
```PAWN
new Vector:vector, arr1[10] = { 100, ... }, arr2[20] = { 200, ... }, arr3[30] = { 300, ... }, value[60], m_v_sz, v_sz;
VECTOR_push_back_arr(vector, arr1);
VECTOR_push_back_arr(vector, arr2);
VECTOR_push_back_arr(vector, arr3);
VECTOR_foreach(v : vector)
{
	v_sz = MEM_get_size(v);
	m_v_sz = ((v_sz < sizeof value) ? v_sz : sizeof value);
	MEM_UM_zero(UnmanagedPointer:MEM_UM_get_addr(value[0]), sizeof value);
	MEM_get_arr(v, _, value, m_v_sz);
	printf("0x%x, %d", _:v, v_sz);
	print("\tValue:");
	for (new i = 0; i < m_v_sz; i++)
	{
		printf("\t\t0x%x", value[i]);
	}
}
```
or
```PAWN
new Vector:vector, value[16], m_v_sz, v_sz;
VECTOR_push_back_str(vector, "This is a test.");
VECTOR_push_back_str(vector, "foo");
VECTOR_push_back_str(vector, "bar");
VECTOR_foreach(v : vector)
{
	v_sz = MEM_get_size(v);
	m_v_sz = ((v_sz < sizeof value) ? v_sz : sizeof value);
	MEM_UM_zero(UnmanagedPointer:MEM_UM_get_addr(value[0]), sizeof value);
	MEM_get_arr(v, _, value, m_v_sz);
	printf("0x%x, %d, \"%s\"", _:v, v_sz, value);
}
```
