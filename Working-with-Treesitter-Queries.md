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

## Query Configuration

Queries are defined in the `query_by_node` table within the `LanguageConfig` for each supported language (e.g., `lua`, `typescript`). You can find them in the [`treesitter` folder](https://github.com/JavierPoduje/smartsort.nvim/tree/main/lua/treesitter). The table is structured as follows:
- Key: The Treesitter node type (e.g., `function_declaration`, `table_constructor`) that the query targets. This node type corresponds to the Treesitter parse tree node under the cursor when sorting is triggered.
- Value: The Treesitter query string that defines how to match the node and capture the `@identifier` and `@block`.

## Configuration Example

Here’s how the `query_by_node` table is defined for Lua in the plugin’s configuration:

```lua
{
    ...
    query_by_node = {
        assignment_statement = [[
            (assignment_statement
              (variable_list
                (dot_index_expression
                  field: (identifier) @identifier))
            ) @block
        ]],
        field = [[ (field (identifier) @identifier) @block ]],
        function_call = [[ (function_call name: (identifier) @identifier) @block ]],
        function_declaration = [[
            ([
                (function_declaration (identifier) @identifier)
                (function_declaration
                    (method_index_expression
                        method: (identifier) @identifier))
            ]) @block
        ]],
        variable_declaration = [[
            (variable_declaration
                (assignment_statement
                    (variable_list (identifier) @identifier)
                )
            ) @block
        ]],
    },
}
```

## Writing Custom Queries

Maybe you have a super-specific use case where you'd like to be able to sort, but its only for you and nobody else. These kinds of queries don't belong to the `smartsort.nvim` repo because is not "general" enough, so to speak, but you can define your own custom queries in the configuration of the plugin.

To customize or add queries for smartsort.nvim, you need to:
1. Identify the Treesitter node type for the code structure you want to sort.
2. Write a query that captures the `@identifier` (sorting key) and `@block` (sortable unit).
3. Add the `{ node_type: query }` table in the language definition in your `smartsort.nvim` setup. 

### Example

Let's say you want to be able to sort `console.log`s in `JavaScript` by the string parameter they're printing (so yeah, we can consider this a very specific use case).

```js
// the strings 'ddd', 'fff', etc. are the @identifier

console.log('ddd');
console.log('fff');
console.log('aaa');
console.log('eee');
console.log('bbb');
console.log('ccc');
```

To capture each console log as the `@block` and the string parameter as the `@identifier`, we need this query:
```scheme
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
```

After having the query defined, the `smartsort.nvim` plugin setup looks like this:

```lua
return {
    "smartsort.nvim",
    config = function()
        require('smartsort').setup({
            non_sortable_behavior = "preserve",
            single_line_separator = ",",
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
    end
}
```