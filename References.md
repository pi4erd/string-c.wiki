# References

## `String`

String struct. Contains all the information necessary for string operations.

### Properties

- `size` - the size of a string (excluding zero at the end)
- `internal_pointer` - pointer to internal c_str. Usually on heap. It is recommended to not use this directly and use standard methods instead. (TBH, you can use it if you need to pass a c_str into some function)
- `allocated_size` - the size of an allocated pointer.

### Methods

#### Constructors

- `str_new()` - allocates a new empty string.
- `from_c_str(const char*)` - allocates a new string with a predefined value.
- `create_string(String*)` - creates a new string in a pointer
- `create_string_from_str(String*, const char*)` - creates a new string in a pointer and puts a string into it

#### Destructors

- `free_str(String**)` - frees a string and its internal pointer and sets the pointer to NULL. Used for heap-allocated strings
- `destroy_str(String*)` - destroys a string's internal pointer. Used for stack-allocated strings

#### String operations

- `copy_str(String*)` - creates a copy of a string and returns a pointer to a new instance
- `copy_into(String*, String*)` - copies a string from second pointer to first

- `append_char(String*, char)` - appends a char to the end of a string.
- `s_append_string(String*, const char*)` - appends a c_str to the end of a string
- `s_append_until(String*, const char*, size_t)` - appends a string until limit. If limit is higher than string size, appends an entire string.
- `append_string(String*, String*)` - appends a second string struct value to the end of the first string

- `insert_char(String*, size_t, char)` - inserts a char in position
- `s_insert_string(String*, size_t, const char*)` - inserts a c_str in position
- `insert_string(String*, size_t, String*)` - inserts a string in position

- `find_char(String*, char, size_t*)` - finds a char in a string. If returns == 0, then failure. Result goes in size_t pointer.

- `replace_char(String*, char, char)` - replaces a first found char with a new one
- `replace_char_at(String*, size_t, char)` - changes a char at position to a specific char
- `s_replace_char_with_string(String*, char, const char*)` - replaces a first found char with a string
- `replace_first_found_str(String*, const char*, const char*)` - replaces a first found string with another string
- `replace_all_found_str(String*, const char*, const char*)` - replaces all found strings with another string

- `trim_end_strign(String*)` - trims an end of a string if there are whitespace characters (`' '`, `'\t'`, `'\r'`, `'\n'`)

#### Utilities
- `print_string(String*)` - prints a string using `printf` function. May change in the future!
- `recalculate_size(String*)` - recalculates the size of a string based on its internal pointer string
- `reallocate_string(String*, size_t)` - allocates a new internal pointer with a specific size and copies the previous value in it
- `reallocate_string_by_size(String*)` - reallocates a string's internal pointer based on a size of a `size` property of a string