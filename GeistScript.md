# Features

GeistScript provides core programming features that allow you to write structured and readable code.

> [!NOTE]
> This documentation uses Callouts and Blockquotes to improve readability without removing technical detail.

## Table of Contents

| Feature | Description |
|:--------|:------------|
| [`If`, `Else If`, `Else`](#if-else-if-else-statements) | Conditional execution |
| [`print()`](#print-function) | Output values |
| [`Let` and `Const`](#let-and-const-variables) | Variable declarations |
| [`Functions`](#functions) | Reusable code blocks |
| [`Functions with return`](#functions-with-return) | Return values from functions |
| [`Single line comments`](#single-line-comments) | `//` comments |
| [`Multi line comments`](#multi-line-comments) | `/* */` comments |
| [`Arithmetic operations`](#arithmetic-operations) | Mathematical operators |
| [`Increment`](#increment-) | `++` operator |
| [`Decrement`](#decrement--) | `--` operator |
| [`Short form arithmetic assignments`](#short-form-arithmetic-assignments) | `+=`, `-=`, `*=`, `/=`, `%=` |
| [`Classes`](#class-statement) | `Class` Statement | 
| [`Windows`](#windows) | `Window` Objects |
| [`Other Objects`](#other-objects) | `Label`, `Textbox`, `Button` Objects |

---

# Example use cases

## `If`, `Else If`, `Else` statements

Use conditional statements to control which block of code runs based on conditions.

### Overview

- `if` starts the first condition check
- `else if` adds additional conditions
- `else` runs when no condition matches
- Conditions are placed inside `()`
- Code blocks use `{}`

> [!TIP]
> Split complex conditions into multiple readable checks.

### Basic Example

```javascript
if (condition) {
    // runs when condition is true
} else if (anotherCondition) {
    // runs when first condition is false and this one is true
} else {
    // runs when no condition matches
}
```

### Combined Conditions

```javascript
if (10 < 20 && 5 > 1) {
    print("Condition met");
}
```

> [!NOTE]
> You can combine multiple conditions using `&&` (and) or `||` (or).

---

## `print` function

Use `print()` to output values such as text, numbers, variables, or expressions.

### Overview

- Accepts strings, numbers, variables, expressions
- Useful for debugging and output checks
- Can print function results

### Examples

```javascript
print("Hello");
print(100);
print(5 + 5);
```

```javascript
print(myFunc(10, 20));
```

> [!TIP]
> Use `print()` frequently while testing logic to track values.

---

## `Let` and `Const` variables

Variables store values that can be used later in code execution.

### Overview

- `let` allows reassignment
- `const` prevents reassignment
- Each variable holds one value at a time

### Example

```javascript
let score = 10;
score = 20;

const name = "Alex";
```

> [!IMPORTANT]
> Use `const` by default. Use `let` only when the value must change.

---

## Functions

Functions group reusable logic into a single block.

### Overview

- Defined with `function`
- Can include parameters
- Must be called to execute

### Example

```javascript
function greet() {
    print("Hello");
}

greet();
```

### With parameters

```javascript
function add(a, b) {
    print(a + b);
}

add(5, 10);
```

> [!TIP]
> Keep functions focused on one clear task.

---

## Functions with `return`

### Overview

- Returns a value from a function
- Stops execution immediately
- Returned value can be stored or reused

### Example

```javascript
function multiply(a, b) {
    return a * b;
}

let result = multiply(4, 5);
print(result);
```

> [!IMPORTANT]
> Code after `return` will not execute.

---

## Single line comments

### Overview

- Start with `//`
- Only affect one line
- Ignored during execution

### Example

```javascript
// This is a comment
print(10); // inline comment
```

> [!NOTE]
> Comments help explain code without affecting execution.

---

## Multi line comments

### Overview

- Start with `/*`
- End with `*/`
- Can span multiple lines

### Example

```javascript
/*
This is a comment block.
It explains a larger section of code.
*/
print("Done");
```

---

## Arithmetic operations

### Overview

Supported operators:

| Operator | Meaning |
|:--------:|:--------|
| `+` | Addition |
| `-` | Subtraction |
| `*` | Multiplication |
| `/` | Division |
| `%` | Modulo |

### Examples

```javascript
print(10 + 2);
print(10 - 2);
print(10 * 2);
print(10 / 2);
print(10 % 2);
```

```javascript
print((10 + 5) * 2);
```

> [!WARNING]
> Division by zero may produce undefined or runtime-specific behavior.

---

## Increment `++`

### Overview

- Increases value by 1
- Common in loops and counters

### Example

```javascript
let x = 1;
x++;
print(x);
```

> [!NOTE]
> Often used in iteration logic.

---

## Decrement `--`

### Overview

- Decreases value by 1
- Common in loops

### Example

```javascript
let x = 10;
x--;
print(x);
```

> [!NOTE]
> Useful for countdown logic.

---

## Short form arithmetic assignments

### Overview

Shorthand operators combine operation and assignment.

| Operator | Meaning |
|:--------:|:--------|
| `+=` | add and assign |
| `-=` | subtract and assign |
| `*=` | multiply and assign |
| `/=` | divide and assign |
| `%=` | modulo and assign |

### Example

```javascript
let value = 10;

value += 5;     // value = 15
value -= 3;     // value = 12
value *= 2;     // value = 24
value /= 6;     // value = 4
value %= 3;     // value = 1

print(value);
```

> [!TIP]
> Shorthand operators reduce repetition and improve readability.

---

## Class Statement
### Overview

- Used to group your functions
- Helpful for keeping your code structure clean and simple
- Functions of the Class can be defined and used as if they were normal global functions

### Example
```javascript
class testClass {
     testClass() {
          //This is the Constructor
     }

     function doSmth() {
          // Do something
     }
}
const classVar = new testClass();  // Runs Constructor
classVar.doSmth();                 // Runs the doSmth() Function
```

> [!TIP]
> Keep the Class names simple, in order to understand it's use. <br>
> Use multiple Classes in order to keep your code clean and easy to understand.

## Windows 
### Overview
Supported Attributes: <br>

| Attribute | Description                                              | Default Value                        |
|:---------:|:--------------------------------------------------------:|:------------------------------------:|
| `width`   | Set `Width` of the Window                                | 800px                                |
| `height`  | Set `Height` of the Window                               | 500px                                |
| `x`       | Set `X` Position of the Window                           | Center of the Screen on the x Achsis |
| `y`       | Set `Y` Position of the Window                           | Center of the Screen on the y Achsis |
| `show`    | Display the Window                                       | false                                |
| `add`     | Add Elements to this Window                              | None                                 |
| `name`    | Change the Name of the Window shown in the Taskbar       | Name of the Objects variable         |
| `text`    | Change the text of the window shown in the Menu bar      | The Objects Name                     |
| `onClick` | Add a function to be executed when clicked on the Window | None                                 |

### Example
```javascript
let win = new Window("WindowTitle");
win.name = "TestWin";
win.text = "App Window";
win.width = 500;
win.height = 300;
win.x = 200;
win.y = 300;
win.add = testBtn; // let testBtn = new Button();
win.onClick = testFunc(); // needs to be defined first
win.show = "true";
```

> [!NOTE]
> Width, Height, X and Y can only be Numbers <br>
> Show can only be a Boolean in a String Format (`"true"`) <br>
> Panels behave the same way as windows, but you don't need to manually show them

## Other Objects
### Overview 

Supported Attributes: <br>
| Attribute | Description                                              | Default Value                        |
|:---------:|:--------------------------------------------------------:|:------------------------------------:|
| `width`   | Set `Width` of the Object                                | Length of the Text                   |
| `height`  | Set `Height` of the Object                               | Font Height                          |
| `x`       | Set `X` Position of the Object                           | Center of the Window on the x Achsis |
| `y`       | Set `Y` Position of the Object                           | Center of the Window on the y Achsis |
| `show`    | Display the Object                                       | false                                |
| `add`     | Add Elements to this Object                              | None                                 |
| `name`    | Change the Name of the Object                            | Name of the Objects variable         |
| `text`    | Change the text of the Object                            | The Objects Name                     |
| `onClick` | Add a function to be executed when clicked on the Object | None                                 |
| `padding` | Set the Objects padding                                  | 10                                   | 

<br>
Supported Geist Objects: <br> 

| Object  | Description                | 
|:-------:|:--------------------------:|
| Label   | Simple Text                |
| Button  | Button with Default styles |
| Textbox | Textbox with simple styles |
| Panel   | Empty Box that can have content |

### Example 
```javascript
const testLabel = new Label("Simple Label");
testLabel.text = "Hello World";
testLabel.x = 100;
testLabel.y = 200;
win.add = testLabel;

let numClicks = 0;
function testFunc(btn) {
     numClicks++;
     btn.text = "Clicks: " + numClicks;
}

const testButton = new Button("Test Button");
testButton.text = "Click Me";
testButton.padding = 50;
testButton.onClick = testFunc(testButton);
win.add = testButton;

const testTextBox = new TextBox("TextBox");
testTextBox.text = "Preset Text";
testTextBox.x = 100;
testTextBox.height = 100;
win.add = testTextBox;
```