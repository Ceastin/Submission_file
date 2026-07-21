````markdown
# Longest Valid Parentheses

## Problem Statement

Given a string containing only the characters `'('` and `')'`, return the length of the longest valid (well-formed) parentheses substring.

### Examples

**Example 1**
```
Input:
(() 

Output:
2
```

**Example 2**
```
Input:
)()())

Output:
4
```

**Example 3**
```
Input:

Output:
0
```

## Approach

The solution uses a **stack** to keep track of indices.

- Push `-1` initially as a base index.
- For every `'('`, push its index onto the stack.
- For every `')'`:
  - Pop the top element.
  - If the stack becomes empty, push the current index as the new base.
  - Otherwise, calculate the current valid substring length using:
    ```
    currentLength = currentIndex - stack.top()
    ```
  - Update the maximum length.

## Algorithm

1. Initialize a stack and push `-1`.
2. Traverse the string from left to right.
3. If the current character is `'('`, push its index.
4. Otherwise:
   - Pop the top element.
   - If the stack is empty, push the current index.
   - Else update the answer with `i - stack.top()`.
5. Return the maximum length found.

## Complexity Analysis

- **Time Complexity:** `O(n)`
- **Space Complexity:** `O(n)`

where `n` is the length of the input string.

## Compilation

```bash
g++ main.cpp -o main
```

## Execution

```bash
./main
```

## Sample Run

```
Input:
)()())

Output:
4
```
````

