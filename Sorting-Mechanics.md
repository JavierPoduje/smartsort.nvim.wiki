## How Code Blocks Are Identified

Smartsort uses Treesitter to parse your code and identify different types of nodes. Sortable blocks are calculated dynamically based on the queries defined for each language (like functions, classes, interfaces). These queries determine what constitutes a sortable block and what can be "linked" to other blocks (like comments).

## Handling Non-Sortable Blocks

**Standalone blocks** (like comments, blank lines, or other code that doesn't have a clear identifier) are handled in two ways:

1. **Ignored blocks**: If a block is not matched by any query and is not defined as `linkable` in the language definition, it will be ignored during sorting and maintain its original position while other blocks are sorted around it.

2. **Linked blocks**: If a block is defined as `linkable`, its behavior depends on its relationship to nearby code:
   - **Attached**: If there's no blank line between the block and the next sortable node, it "attaches" to that node and moves with it during sorting
   - **Standalone**: If there's a blank line separating it from the next node, it remains in place (like ignored blocks)

## Examples: 

### Multiple lines
- Multiple lines don't require a separator.
- Blocks of code are sorted based on their "identifier", which is the "name" or "label" that a block of code has.
- For example, a function like `const foo = () => {}` in JavaScript will be sorted based on the name `foo`, because that's their identifier.

**Sorting Functions and Classes**

When you have multiple functions or classes in a file, Smartsort can organize them alphabetically:

```typescript
// ===== Before sorting =====
const foo = () => {
  console.log("foo");
};

function bar() {
  console.log("bar");
}

// ===== After sorting =====
function bar() {
  console.log("bar");
}

const foo = () => {
  console.log("foo");
};
```

**Sorting Classes**

```typescript
// ===== Before sorting =====
class BClass {
  b: number;
  constructor(b: number) {
    this.b = b;
  }
}

class AClass {
  a: number;
  constructor(x: number, y: number) {
    this.a = x;
  }
}

// ===== After sorting =====
class AClass {
  a: number;
  constructor(x: number, y: number) {
    this.a = x;
  }
}

class BClass {
  b: number;
  constructor(b: number) {
    this.b = b;
  }
}
```

**Sorting Interfaces**

```typescript
// ===== Before sorting =====
export interface B {
  b: number;
}

export interface C {
  c: boolean;
}

interface A {
  a: string;
}

// ===== After sorting =====
interface A {
  a: string;
}

export interface B {
  b: number;
}

export interface C {
  c: boolean;
}
```

**Handling Comments with Different Behaviors**

Smartsort can handle comments in different ways based on the `non_sortable_behavior` setting:

```typescript
// ===== Before sorting =====
/**
 * This is a comment
 */
const foo = () => {
  console.log("foo");
};

// this is a comment

// this comment "belongs" to the function
function bar() {
  console.log("bar");
}
```

With `non_sortable_behavior = "above"` (comments stay at the top):
```typescript
// ===== After sorting =====
// this is a comment

// this comment "belongs" to the function
function bar() {
  console.log("bar");
}

/**
 * This is a comment
 */
const foo = () => {
  console.log("foo");
};

```

With `non_sortable_behavior = "below"` (comments stay at the bottom):
```typescript
// ===== After sorting =====
// this comment "belongs" to the function
function bar() {
  console.log("bar");
}

/**
 * This is a comment
 */
const foo = () => {
  console.log("foo");
};

// this is a comment
```

With `non_sortable_behavior = "preserve"` (comments keep their relative positions):
```typescript
// ===== After sorting =====
// this comment "belongs" to the function
function bar() {
  console.log("bar");
}

// this is a comment

/**
 * This is a comment
 */
const foo = () => {
  console.log("foo");
};
```

**Custom Queries for Specific Patterns**

You can also sort specific patterns using custom Treesitter queries. For example, sorting console.log statements:

```typescript
// ===== Before sorting =====
console.log('ddd');
console.log('fff');
console.log('aaa');
console.log('eee');
console.log('bbb');
console.log('ccc');

// ===== After sorting =====
console.log('aaa');
console.log('bbb');
console.log('ccc');
console.log('ddd');
console.log('eee');
console.log('fff');
```

Sorting `console.log` by their first string parameter is not a default mechanism, but a "custom" one. To enable this functionality, you need to configure a custom Treesitter query in your setup:

```lua
require('smartsort').setup({
    ...
    treesitter = {
        javascript = {
            expression_statement = [[
                (expression_statement
                  (call_expression
                    function: (member_expression
                      object: (identifier) @object (#eq? @object "console")
                      property: (property_identifier) @property (#eq? @property "log")
                    )
                    (arguments
                      (string (string_fragment) @identifier)
                    )
                  )
                ) @block
            ]]
        },
    }
})
```

This query specifically targets `console.log()` statements and sorts them based on the string content within the parentheses.

### Single Line
You can visually select a single line and sort items within it using a separator. By default, the `single_line_separator` from your configuration is used, but you can override it by passing a different separator to the command.

**Using the default separator (comma):**

```typescript
// ===== Before sorting =====
import { bb, dd, aa, cc, hola } from "foobar";

// ===== After sorting =====
import { aa, bb, cc, dd, hola } from "foobar";
```

**Overriding the separator with a custom one:**

You can override the default separator by passing it to the `:Smartsort` command:

```typescript
// ===== Before sorting =====
type greetings = "hi |" | "bye" | "| goodbye";

// ===== After sorting =====
type greetings = "bye" | "hi |" | "| goodbye";
```

To sort this, you would use:
```sh
:Smartsort |
```

> Notice that the plugin is smart enough to ignore separators that appear inside strings, so you don't need to worry about commas or other characters within quoted text.

