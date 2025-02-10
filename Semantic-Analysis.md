# Semantic Analysis in the Argonaut Compiler

Semantic analysis is a pivotal phase in the compiler's process, focusing on verifying the meaning of the program and ensuring that it adheres to the language's rules and constraints. This stage follows lexical and syntax analysis and precedes the generation of the intermediate representation. It involves checking for semantic errors that cannot be detected during earlier phases, such as type compatibility, variable scoping, and function signatures.

[toc]

## Overview

Semantic analysis ensures that the program is semantically correct and that all entities (variables, functions, types) are used appropriately. It relies heavily on the Symbol Table and the AST (Abstract Syntax Tree).

<figure>
    <img src="./diagrams/overview-semantic-analysis.png" alt="Semantic Analysis Components" style="width: 100%; height: auto;">
    <figcaption>Figure 1: Overview of the Semantic Analysis in the Argonaut Compiler</figcaption>
</figure>

To ensure type validity for the Argonaut code, we need to introduce another module called ``type inference``, which helps determine the types of various elements during the semantic analysis phase. For example, when checking the assignment of a value to a variable, we need to determine both the type of the value and the type of the variable it is assigned to. This will be facilitated by the ``type inference`` module, which provides functions to retrieve the types of these elements efficiently.

So the main components our semantic analysis relies on is :

- The `symbol_table`: module that store all the information relative to the symbols found in the source file,
- The `data`: module that integrate the region table to store data relative to the scopes of the source code,
- The `ast`: that store the overall structure of the programm,
- The `type_system`: module that contain the ``type_inference`` module that provide helpful functions to resolve the type of a variable, returned type of a function, expression, type of the field of a structure ect...

## Type Inference

The type inference module consists of five submodules: 

<figure>
    <img src="./diagrams/type-inference.jpg" alt="Semantic Analysis Components" style="width: 100%; height: auto;">
    <figcaption>Figure 2: Type Inference Components</figcaption>
</figure>

Additionally, there is a header file, `type_inference.h`, that contains the function declarations.

Here is an example of a function implemented inside the `type_inference` module:

```c
int resolve_func_proc_return_type(Node *function_call) {
    int nature = get_declaration_nature(function_call->index_declaration);

    if (nature == TYPE_FUNC) {
        int index_declaration = function_call->index_declaration;
        int index_representation = get_declaration_description(index_declaration);
        return get_representation_value(index_representation);
    }

    return NULL_VALUE;
}
```

This function returns the type of the value returned by a function call. A procedure does not return anything, so it must be handled separately. By taking a function call node from the AST, we can determine whether the call corresponds to a function or a procedure. If it is a function, we retrieve the type of the returned value stored in the representation table.

Check the `src/type_system/type_inference.h` file for more details on each defined function used for type resolution.

## Semantic Analysis Components

The semantic analysis is performed by the `semantic_analysis` module, which consists of several submodules, each responsible for performing a specific semantic check.

<figure>
    <img src="./diagrams/semantic-analysis.jpg" alt="Semantic Analysis Components" style="width: 100%; height: auto;">
    <figcaption>Figure 3: Semantic Analysis Components</figcaption>
</figure>

These components ensure that the program follows all semantic rules defined by the Argonaut language, guaranteeing that constructs such as type checking, scope validation, and function calls are correctly handled.

### Detailed Semantic Checks

#### Variable Declaration and Usage

The compiler checks that all variables are declared before they are used. This involves looking up the variable in the **Symbol Table** to ensure it exists and is within the correct scope.

```c
void check_variable_definition(int index_lexeme_lexicographic) {
    if (find_declaration_index(index_lexeme_lexicographic) == NULL_VALUE) {
        set_error_type(&error, SEMANTIC_ERROR);
        set_error_message(&error, "Variable '%s' is not defined.", get_lexeme(index_lexeme_lexicographic));
        yerror(error);
    }
}
```

This function checks if a variable is defined by looking it up in the **Symbol Table**. If the variable is not found, an error is raised.

#### Type Compatibility

Type compatibility is a fundamental aspect of semantic analysis. The compiler ensures that the types of expressions and variables match the expected types in operations and assignments.

```c
void check_variable_assignment(int index_lexeme_lexicographic, Node *expression) {
    int variable_type = get_declaration_description(get_var_param_declaration_index(index_lexeme_lexicographic));
    int expression_type = resolve_expression_type(expression);

    if (variable_type != expression_type) {
        set_error_type(&error, TYPE_ERROR);
        set_error_message(&error, "Type mismatch during assignment at %s.", get_formatted_location());
        yerror(error);
    }
}
```

This function checks if the type of the expression being assigned to a variable matches the variable's type. If not, a type error is reported.

#### Function and Procedure Calls

The compiler verifies that functions and procedures are called with the correct number and type of arguments. It also checks that the return type of functions matches the expected type.

```c
void check_func_proc_argument_list(int index_lexeme_lexicographic, Node *argument_list) {
    int index_declaration = get_func_proc_declaration_index(index_lexeme_lexicographic);
    if (index_declaration == NULL_VALUE) return;

    Nature nature = get_declaration_nature(index_declaration);
    int parameter_count = resolve_func_proc_parameter_count(index_lexeme_lexicographic, nature);

    validate_argument_count(argument_list, parameter_count);
    validate_each_argument(argument_list, parameter_count, index_lexeme_lexicographic, nature);
}
```

This function ensures that the arguments passed to a function or procedure match the expected parameters in number and type.

#### Scope and Redefinition

The compiler checks for redefinition errors, ensuring that identifiers are not redefined within the same scope. This prevents conflicts and ensures that each identifier has a unique meaning within its scope.

```c
void check_variable_redefinition(int index_lexeme_lexicographic) {
    int index_lexeme_declaration = find_declaration_index_by_nature(index_lexeme_lexicographic, TYPE_VAR);
    if (index_lexeme_declaration != NULL_VALUE) {
        set_error_type(&error, SEMANTIC_ERROR);
        set_error_message(&error, "Redefinition of variable '%s' at %s.", get_lexeme(index_lexeme_lexicographic), get_formatted_location());
        yerror(error);
    }
}
```

This function checks if a variable is being redefined in the same scope and raises an error if a redefinition is detected.

#### Array and Struct Assignments

The compiler also performs checks for array and struct assignments, ensuring that the types match and that the assignments are valid.

```c
void check_array_assignment(Node *array, Node *expression) {
    int array_type = resolve_array_access_type(array);
    int expression_type = resolve_expression_type(expression);

    if (array_type != expression_type) {
        set_error_type(&error, TYPE_ERROR);
        set_error_message(&error, "Type mismatch during array assignment at %s.", get_formatted_location());
        yerror(error);
    }
}

void check_struct_assignment(Node *structure, Node *expression) {
    int struct_field_type = resolve_struct_field_access_type(structure);
    int expression_type = resolve_expression_type(expression);

    if (struct_field_type != expression_type) {
        set_error_type(&error, TYPE_ERROR);
        set_error_message(&error, "Type mismatch during struct assignment at %s.", get_formatted_location());
        yerror(error);
    }
}
```

These functions ensure that array and struct assignments are type-compatible and valid.

#### Conditional Expressions

The compiler checks that conditional expressions evaluate to a boolean type.

```c
void check_condition(Node *condition) {
    int condition_type = resolve_condition_type(condition);

    if (condition_type != A_BOOLEAN_LITERAL) {
        set_error_type(&error, TYPE_ERROR);
        set_error_message(&error, "Invalid condition at %s. Expected a boolean expression.", get_formatted_location());
        yerror(error);
    }
}
```

This function ensures that conditional expressions are valid boolean expressions.

### Advanced Semantic Checks

#### Function Return Types

The compiler ensures that the return type of a function matches the expected type.

```c
void check_func_prototype(int index_lexeme_lexicographic, Node *return_statement) {
    int base_type = index_lexeme_lexicographic;
    int expression_type = resolve_expression_type(return_statement->child);

    if (base_type != expression_type) {
        set_error_type(&error, TYPE_ERROR);
        set_error_message(&error, "Type mismatch for function return value at %s.", get_formatted_location());
        yerror(error);
    }
}
```

This function checks that the return type of a function matches the type of the returned expression.

#### Type Definitions and Redefinitions

The compiler checks for undefined types and redefinition of types within the same scope.

```c
void check_type_definition(int index_type_lexicographic) {
    if (get_arr_struct_declaration_index(index_type_lexicographic) == NULL_VALUE) {
        set_error_type(&error, TYPE_ERROR);
        set_error_message(&error, "Undefined type at %s.", get_formatted_location());
        yerror(error);
    }
}

void check_type_redefinition(int index_lexeme_lexicographic, Nature nature) {
    int index_lexeme_declaration = get_arr_struct_declaration_index(index_lexeme_lexicographic);

    if (index_lexeme_declaration != NULL_VALUE && peek_region() == get_declaration_region(index_lexeme_declaration)) {
        set_error_type(&error, TYPE_ERROR);
        set_error_message(&error, "Redefinition of the %s at %s.", nature_to_string_short(nature), get_formatted_location());
        yerror(error);
    }
}
```

These functions ensure that types are defined before use and that there are no redefinitions within the same scope.

## Example: Semantic Analysis in Action

Consider the following code snippet:

```js
var x : int;

func my_func(a: int) -> int {
    return 42 + a;
}

x := my_func(5);
```

The assignment `x := my_func();` involves several semantic checks:

1. **Variable Declaration Check**: Ensure that `x` is declared before being used.
2. **Function Declaration Check**: Ensure that `my_func` is declared before being called.
3. **Function Parameter Check**: Ensure that `my_func` is called with the correct number and type of parameters.
4. **Type Compatibility Check**: Ensure that the return type of `my_func` is compatible with the type of `x`.
5. **Variable Assignment Check**: Ensure that `x` is assigned a value of the correct type.
