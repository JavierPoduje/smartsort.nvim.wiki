## Introduction

`smartsort.nvim` leverages [nvim-treesitter](https://github.com/nvim-treesitter/nvim-treesitter) to provide intelligent, context-aware sorting of code blocks in Neovim. Treesitter queries are the backbone of this functionality, allowing the plugin to identify and sort code structures (e.g., functions, variables, table fields) based on their identifiers. This page explains how to define and customize queries for `smartsort.nvim`, focusing on the structure of queries, the roles of the `@identifier` and `@block` captures, and how queries are organized in the configuration for each supported language.

## Query Structure

In `smartsort.nvim`, Treesitter queries are used to identify sortable code blocks and extract the identifiers used for sorting. Each query must define two captures:

- `@identifier`: The portion of the code block that serves as the sorting key (e.g., a function name, variable name, or table field key). This is the text used to compare and order blocks during sorting.
- `@block`: The entire code block to be sorted, which contains the @identifier. This represents the full node (e.g., a function declaration, variable assignment) that will be moved during sorting.

## Example Query

For a Lua `function_declaration` node, the query might look like this:

```lua
function_declaration = [[
  ([
    (function_declaration (identifier) @identifier)
    (function_declaration
      (method_index_expression
        method: (identifier) @identifier))
  ]) @block
]]
```
- `identifier`: Captures the function or method name (e.g., foo in function foo() or method in function tbl:method()).
- `block`: Captures the entire function_declaration node, including the function body.

When sorting, `smartsort.nvim` uses the `@identifier` to order the blocks and moves the entire `@block` to its new position.

