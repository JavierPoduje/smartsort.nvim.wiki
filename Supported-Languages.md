## Languages
- [css](#css)
- [go](#go)
- [javascript](#javascript)
- [lua](#lua)
- [scss](#scss)
- [twig](#twig)
- [typescript](#typescript)
- [vue](#vue)

## css<a name="css"></a>
### declaration
- query:
    ```schema
    (declaration (property_name) @identifier) @block
    ```
- example:
    ```css
    /*
     * ===== Before sorting =====
     */
    .my-class {
      color: red;
      font-size: 16px;
      border:
        1px
        solid
        black;
    }

    /*
     * ===== After sorting =====
     */
    .my-class {
      border:
        1px
        solid
        black;
      color: red;
      font-size: 16px;
    }
    ```

### rule_set
- query:
    ```schema
    (rule_set (selectors) @identifier) @block
    ```
- example:
    ```css
    /*
     * ===== Before sorting =====
     */
    .bbb {
      background-color: blue;
    }

    .aaa {
      background-color: red;
    }

    /*
     * ===== After sorting =====
     */
    .aaa {
      background-color: red;
    }

    .bbb {
      background-color: blue;
    }
    ```


## go<a name="go"></a>
### function_declaration
- query:
    ```schema
    (function_declaration (identifier) @identifier) @block
    ```
- example:
    ```go
    /*
     * ===== Before sorting =====
     */
    func processData() {
        // implementation
    }

    func calculateSum() {
        // implementation
    }

    func validateInput() {
        // implementation
    }

    /*
     * ===== After sorting =====
     */
    func calculateSum() {
        // implementation
    }

    func processData() {
        // implementation
    }

    func validateInput() {
        // implementation
    }
    ```

### keyed_element
- query:
    ```schema
    (keyed_element (literal_element) @identifier) @block
    ```
- example:
    ```go
    /*
     * ===== Before sorting =====
     */
    data := map[string]int{
        "zebra": 3,
        "apple": 1,
        "banana": 2,
    }

    /*
     * ===== After sorting =====
     */
    data := map[string]int{
        "apple": 1,
        "banana": 2,
        "zebra": 3,
    }
    ```

### method_declaration
- query:
    ```schema
    (method_declaration (field_identifier) @identifier) @block
    ```
- example:
    ```go
    /*
     * ===== Before sorting =====
     */
    func (r *Receiver) ProcessData() {
        // implementation
    }

    func (r *Receiver) CalculateSum() {
        // implementation
    }

    func (r *Receiver) ValidateInput() {
        // implementation
    }

    /*
     * ===== After sorting =====
     */
    func (r *Receiver) CalculateSum() {
        // implementation
    }

    func (r *Receiver) ProcessData() {
        // implementation
    }

    func (r *Receiver) ValidateInput() {
        // implementation
    }
    ```

### short_var_declaration
- query:
    ```schema
    (short_var_declaration (expression_list) @identifier) @block
    ```
- example:
    ```go
    /*
     * ===== Before sorting =====
     */
    banana := "banana"
    date := "date"
    apple := "apple"

    /*
     * ===== After sorting =====
     */
    apple := "apple"
    banana := "banana"
    date := "date"
    ```

### type_case
- query:
    ```schema
    (type_case
        [
            (qualified_type) @identifier
            (type_identifier) @identifier
        ]
    ) @block
    ```
- example:
    ```go
    /*
     * ===== Before sorting =====
     */
    switch v := value.(type) {
    case string:
        fmt.Println("string")
    case int:
        fmt.Println("int")
    case bool:
        fmt.Println("bool")
    }

    /*
     * ===== After sorting =====
     */
    switch v := value.(type) {
    case bool:
        fmt.Println("bool")
    case int:
        fmt.Println("int")
    case string:
        fmt.Println("string")
    }
    ```
## javascript<a name="javascript"></a>

## lua<a name="lua"></a>

## scss<a name="scss"></a>

## twig<a name="twig"></a>

## typescript<a name="typescript"></a>

## vue<a name="vue"></a>
