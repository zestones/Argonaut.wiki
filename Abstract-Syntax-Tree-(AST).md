# Abstract Syntax Tree (AST) in the Argonaut Compiler

The Abstract Syntax Tree (AST) is a pivotal data structure in the Argonaut Compiler, representing the syntactic and semantic structure of a source program. It is constructed during the parsing phase and is subsequently used for semantic analysis and code generation. Below, we provide a comprehensive guide on how the AST is constructed and managed in the Argonaut Compiler.

## Overview

The AST is a hierarchical tree structure where each node represents a construct occurring in the source code, such as a variable declaration, a function call, or an operator. It provides a higher-level abstraction than the raw token stream produced by the lexical analysis.

### Core Components

1. **Nodes:** Each node in the AST corresponds to a syntactic construct.
2. **Node Types:** Each node has a specific type (e.g., `A_VARIABLE_DECLARATION`, `A_FUNCTION_CALL`) indicating its role.
3. **Child-Sibling Representation:** The AST uses the Left-Child Right-Sibling (LCRS) representation to allow arbitrary branching while maintaining efficient traversal.
4. **Symbol Tables:** Nodes may reference entries in the symbol tables (e.g., declaration table, lexeme table) for semantic information.

---

## Key Data Structures

### Node Structure

Each node in the AST is defined as follows:

```c
typedef struct Node {
    struct Node* child;            // Pointer to the left child
    struct Node* sibling;          // Pointer to the right sibling
    
    NodeType type;                 // Node type (operator, variable, literal, etc.)
    int index_lexicographic;       // Index in the lexicographic table
    int index_declaration;         // Index in the declaration table
} Node;
```

### Node Types

We defined a **flexible mechanism** for managing and enumerating **node types** in a syntax tree, commonly used in compilers or interpreters. Here's a breakdown of its functionality:

---

### **1. Defining Node Types with Macros**

The `FOREACH_NODE_TYPE` macro lists all node types. Each node type represents a specific construct in a programming language (e.g., literals, operations, control flow, declarations).

Example:

```c
NODE(A_INTEGER_LITERAL) 
NODE(A_ADD_OP)
NODE(A_IF)
```

This single macro acts as a central repository for all node types, avoiding repetitive definitions and making it easy to add or modify types.

---

### **2. Generating Enum Values**

The `FOREACH_NODE_TYPE` macro is used to generate the values of the `NodeType` enum:

```c
#define GENERATE_ENUM(ENUM) ENUM,
typedef enum {
    FOREACH_NODE_TYPE(GENERATE_ENUM)
} NodeType;
```

This translates to:

```c
typedef enum {
    A_INTEGER_LITERAL,
    A_FLOAT_LITERAL,
    A_BOOLEAN_LITERAL,
    ...
} NodeType;
```

The benefit:

- Adding or removing a node type requires editing only the `FOREACH_NODE_TYPE` macro.
- No need to manually update the `NodeType` enum.

---

### **3. Generating String Representations**

The `NodeTypeStrings` array is generated using another macro:

```c
#define GENERATE_STRING(STRING) #STRING,
static const char *NodeTypeStrings[] = {
    FOREACH_NODE_TYPE(GENERATE_STRING)
};
```

This converts node types like `A_INTEGER_LITERAL` into readable strings (`"A_INTEGER_LITERAL"`) for debugging or visualization.

Example:
```c
NodeTypeStrings[A_INTEGER_LITERAL] == "A_INTEGER_LITERAL"
```

---

### **4. Utility Functions for Operators**

#### **4.1. Converting `NodeType` to Operator Characters**

The `node_type_to_operator_char` function maps arithmetic operator node types to their corresponding characters:

```c
switch (type) {
    case A_ADD_OP: return '+';
    case A_SUB_OP: return '-';
    case A_MUL_OP: return '*';
    ...
}
```

Example Usage:

- For `A_ADD_OP`, it returns `'+'`.

#### **4.2. Converting `NodeType` to Comparison Operators**

The `node_type_to_comparison_operator` function maps comparison operators to their string representations:

```c
switch (type) {
    case A_EQUAL_OP: return "==";
    case A_NOT_EQUAL_OP: return "!=";
    ...
}
```

Example Usage:

- For `A_LESS_THAN_OP`, it returns `"<"`.

---

### **5. Benefits of this Design**

1. **Centralized Definition**:
   - All node types are defined in one place (`FOREACH_NODE_TYPE`).
   - Simplifies addition or modification of node types.

2. **Avoids Redundancy**:
   - Enum values and string representations are generated automatically.
   - Reduces boilerplate code and potential errors.

3. **Debugging and Visualization**:
   - `NodeTypeStrings` provides human-readable representations of nodes.

4. **Extensibility**:
   - Adding new node types requires only updating the `FOREACH_NODE_TYPE` macro.
   - Other parts (e.g., enums, strings) adapt automatically.

---

## AST Construction

### Initialization

The AST is initialized as an empty tree:

```c
AST construct_ast() {
    return NULL;
}
```

### Node Creation

Nodes are created using the `construct_node` or `construct_node_default` functions:

```c
Node* construct_node(NodeType type, int index_lexicographic, int index_declaration) {
    Node* new_node = (Node*) malloc(sizeof(Node));
    if (!new_node) {
        perror("Failed to allocate memory for AST node");
        exit(EXIT_FAILURE);
    }

    new_node->type = type;
    new_node->index_lexicographic = index_lexicographic;
    new_node->index_declaration = index_declaration;
    
    new_node->child = NULL;
    new_node->sibling = NULL;

    return new_node;
}
```

Default nodes can be created without specific indices:

```c
Node* construct_node_default(NodeType type) {
    return construct_node(type, NULL_VALUE, NULL_VALUE);
}
```

### Adding Children and Siblings

The AST uses child-sibling links to represent tree structures. Functions are provided to add children and siblings:

- **Add a Child:**

```c
void add_child(Node* parent, Node* child) {
    if (!parent || !child) return;
    child->sibling = parent->child;
    parent->child = child;
}
```

- **Add a Sibling:**

```c
void add_sibling(Node* node, Node* sibling) {
    if (!node || !sibling) return;
    while (node->sibling) {
        node = node->sibling;
    }
    node->sibling = sibling;
}
```

- **Append a Child or Sibling:**

For scenarios requiring sequential additions:

```c
void append_child(Node* parent, Node* child);
void append_sibling(Node* node, Node* sibling);
```

### Constructing Subtrees

Subtrees can be constructed by chaining nodes using `add_chain`. For example:

```c
void add_chain(Node* parent, Node* nodes[], int count) {
    Node* current = NULL;
    for (int i = 0; i < count; i++) {
        if (!is_node_null(nodes[i])) {
            if (current == NULL) {
                add_child(parent, nodes[i]);
                current = nodes[i];
            } else {
                add_sibling(current, nodes[i]);
                current = nodes[i];
            }
        }
    }
}
```

---

## Integration in Grammar

The AST is built during parsing using the rules defined in the `grammar.y` file. For example:

### Example: Variable Declaration

```c
variable_declaration: VARIABLE IDENTIFIER TWO_POINTS type SEMICOLON {
                        declaration_variable_start($2, $4);
                        $$ = construct_node(A_VARIABLE_DECLARATION, $2, find_declaration_index($4));
                    }
;
```

This rule:

1. Starts the variable declaration process.
2. Creates an `A_VARIABLE_DECLARATION` node with the identifier and type indices.
3. Links the node appropriately in the AST.
