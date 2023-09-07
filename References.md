# References

## `String`

String struct. Contains all the information necessary for string operations.

### Properties

- `size` - the size of a string (excluding zero at the end)
- `internal_pointer` - pointer to internal c_str. It is recommended to not use this and use standard methods instead.
(TBH, you can use it if you need to pass a c_str into some function)
- `allocated_size` - the size of an allocated pointer.

### Methods

- `str_new()` - allocates a new empty string.
- `from_c_str(const char*)` - allocates a new string with a predefined value.
- `free_str(String*)` - frees a string and its internal pointer.
- `append_char(String*, char)` - appends a char to the end of a string.
- `s_append_string(String*, const char*)` - appends a c_str to the end of a string
- `append_string(String*, String*)` - appends a second string struct value to the end of the first string
- `recalculate_size(String*)` - recalculates the size of a string based on its internal pointer string
- `reallocate_string(String*, size_t)` - allocates a new internal pointer with a specific size and copies the previous value in it
- `print_string(String*)` - prints a string using `printf` function. May change in the future!