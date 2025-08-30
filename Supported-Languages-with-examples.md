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

## javascript<a name="javascript"></a>

## lua<a name="lua"></a>

## scss<a name="scss"></a>

## twig<a name="twig"></a>

## typescript<a name="typescript"></a>

## vue<a name="vue"></a>
