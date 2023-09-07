# Welcome to the string-c wiki!

This is a simple documentation on how to use a string-c library.

## How to include?

Use the file `str.h` in the include directory.

## How to link?

Either compile it from source or use distributed libraries for your architecture.

## How to use?

To create a string, use `str_new()` method. It returns a string struct pointer that you will use.

To create a string with some value (const char*) use `from_c_str(const char*)` method. It also returns a string struct pointer
that you will use but with predefined values.

To append another string to our string (concatenate) use `append_string(String*, String*)` method. It appends a second string
into the first string. It means that it modifies the first string pointer. It doesn't return anything

Use the `free_str(String*)` method to free your string. It cleans up a used string and its internal pointer.
That way you won't have memory leaks after using a string.

To see more technical info, refer to the References page