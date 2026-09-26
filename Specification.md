# chick Language Specification

## 1. Overview & General Principles

chick is a programming language designed with the following core principles:

- **Entry Point**: The `main` function is **not required**. Code executes sequentially from top to bottom at the root scope.
- **Semicolons**: Mandatory in early implementations, with plans to make them optional in future syntax updates.

## 2. Functions

Functions utilize the `function` keyword for both standard declarations and inline/anonymous functional expressions.

### Named Functions
```chick
function add(a, b) {
    return a + b;
}
```

### Inline / Anonymous Functions
```chick
add = function(a, b) {
    return a + b;
};
```

## 3. Data Types

### Primitive Types

- Signed Integers: `i8`, `i16`, `i32`, `i64`, `i128`
- Unsigned Integers: `u8`, `u16`, `u32`, `u64`, `u128`
- Floating-point: `f16`, `f32`, `f64`, `f128`
- Characters:
- `char`: Multi-byte/Unicode support (e.g., Japanese text).
- `short_char`: Single-byte / UTF-8 optimized character.
- *Note*: Differs from `u8` mainly in string conversion (`to_string`) behavior.

## 4. Blocks & Control Flow
### Blocks as Statements
In chick, a block enclosed in curly braces `{ ... }` is evaluated as a single statement. Control flow constructs like `if` require a block statement for their bodies.
### Conditional Statements
The `else` clause accepts any statement following it. Since `if ...` is itself treated as a statement, `else if` constructs can be chained naturally.

```chick
if (1 == 1) {
    print("yes!");
} else if (2 == 2) {
    print("no!");
} else {
    print("default");
}
```
### Range-based Loop
```chick
for i in 1..100 {
    print(A * i);
    println("{}", A * B * i);
}
```
## 5. Variables & Arrays
### Variable Declarations
```chick
let A = 100;
let B: int;
B = 10;
```
### Array Declarations (Fixed-size)
Right-hand side array initialization uses square brackets `[]`.
```chick
// Explicit type & sizing via let
let a[3] = [3, 1, 4];
let a[3]; // Zero-initialized by default

// Inferred size
let a = [3, 1, 4];
```
*Note: Dynamic arrays are handled by the Standard Library (STD).*
## 6. Operators
- Arithmetic: `+`, `-`, `*`, `/`, `%`, `**` (Exponentiation)
- Increment/Decrement: `++`, `--`
- Comparison: `==`, `!=`, `>`, `<`, `>=`, `<=`
- Logical: `||`, `&&`
