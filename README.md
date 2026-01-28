# ft_printf

A custom implementation of the printf function.

## Description

`ft_printf` reproduces the behavior of the standard `printf` function. It handles the following conversions: `c`, `s`, `p`, `d`, `i`, `u`, `x`, `X`, `%`.

## Prototype

```c
int ft_printf(const char *format, ...);
```

## Supported Conversions

| Format | Description |
|--------|-------------|
| `%c` | Single character |
| `%s` | String |
| `%p` | Pointer address |
| `%d` | Signed decimal |
| `%i` | Signed integer |
| `%u` | Unsigned decimal |
| `%x` | Hexadecimal (lowercase) |
| `%X` | Hexadecimal (uppercase) |
| `%%` | Percent sign |

## Return Value

Number of characters printed.

## Usage

```c
#include "ft_printf.h"

int main(void)
{
    ft_printf("Hello %s!\n", "World");
    ft_printf("Number: %d\n", 42);
    ft_printf("Hex: %x\n", 255);
    ft_printf("Pointer: %p\n", &main);
    return 0;
}
```

## Compilation

```bash
make        # Creates libftprintf.a
make clean  # Removes object files
make fclean # Removes all generated files
make re     # Recompiles everything
```

Then link with your project:
```bash
cc main.c -L. -lftprintf
```

## Files

| File | Description |
|------|-------------|
| `ft_printf.c` | Main function and formatters |
| `ft_printf_utils.c` | Pointer printing |
| `ft_printf.h` | Header file |
| `Makefile` | Build rules |

## Author

nbrai - 42 Student
