# Abstract Syntax Tree (AST) in the Argonaut Compiler

The Abstract Syntax Tree (AST) is a pivotal data structure in the Argonaut Compiler, representing the syntactic and semantic structure of a source program. It is constructed during the parsing phase and is subsequently used for semantic analysis and code generation. Below, we provide a comprehensive guide on how the AST is constructed and managed in the Argonaut Compiler.

## Overview

The AST is a hierarchical tree structure where each node represents a construct occurring in the source code, such as a variable declaration, a function call, or an operator. It provides a higher-level abstraction than the raw token stream produced by the lexical analysis.

### Components of the AST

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
    struct Node* child;            // Pointer to the leftmost child
    struct Node* sibling;          // Pointer to the right sibling
    
    NodeType type;                 // Node type (operator, variable, literal, etc.)
    int index_lexicographic;       // Index in the lexicographic table
    int index_declaration;         // Index in the declaration table
} Node;
```

### Node Types

Node types are enumerated to represent different syntactic constructs. Examples include:

```c
typedef enum {
    A_INTEGER_LITERAL,
    A_VARIABLE_DECLARATION,
    A_FUNCTION_CALL,
    // ... Other node types
} NodeType;
```

The `NodeTypeStrings` array provides string representations of these types for debugging and visualization.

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

### Example: Program Construction

```c
program: declaration_list statement_list {
            $$ = construct_node_default(A_PROGRAM);

            add_child($$, $1);
            add_sibling($1, $2);

            update_region_ast(peek_region(), $$);
        }
;
```

This rule creates an `A_PROGRAM` node, adds the declaration list as its child, and the statement list as its sibling.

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

---

## AST Traversal and Visualization

### Traversal

Traversal functions allow you to explore or modify the AST:

```c
void traverse_ast(Node* root, void (*visit)(Node*)) {
    if (!root) return;
    visit(root);
    traverse_ast(root->child, visit);
    traverse_ast(root->sibling, visit);
}
```

### Visualization

The `format_ast` function generates a human-readable string:

```c
char* format_ast(Node* node);
```

To print the AST:

```c
void fprintf_ast(FILE* out, AST ast);
```

---

## Memory Management

The AST must be freed after use to prevent memory leaks:

```c
void free_ast(AST ast);
```

This function recursively frees all nodes.

---

## Conclusion

The AST is a core component of the Argonaut Compiler, enabling semantic analysis and code generation. By providing flexible node construction, efficient memory management, and integration with parsing, it serves as the backbone for transforming source code into executable forms.

