# Symbol Tables

The **Symbol Tables** are essential data structures used in the Argonaut compiler to store information about identifiers, such as variables, functions, and types, encountered during the compilation process. These tables facilitate efficient lookup, insertion, and management of symbols, ensuring correct scoping and type checking in the compiler. 

## Lexeme Table

The **Lexeme Table** is a fundamental data structure used in the lexical analysis phase of the Argonaut compiler. It is responsible for storing all the lexemes (identifiers, strings, etc.) that are found in the source code. The structure of the lexeme table ensures efficient lexeme insertion, retrieval, and collision handling.

### Structure and Functionality

The **Lexeme Table** is implemented as an array of `Lexeme` structures. Each structure contains the following fields:

| **Index** | **Lexeme** | **Length** | **Next** |
|-----------|------------|------------|----------|
| The index         | The actual string representing the lexeme.      | The number of characters in the lexeme string.          |  An index pointing to the next lexeme in the chain, used to handle hash collisions.      |

The table operates with a **linked list** approach. When two lexemes hash to the same index, they are linked through the `next` pointer. This linked structure allows the table to efficiently manage multiple lexemes that share the same hash value.

### Hash Table

The **Hash Table** supports efficient lookups of lexemes by storing the hash values of lexemes and associating each hash with a lexicographic index in the **Lexeme Table**. The **Hash Table** is an array where each index stores the position of a lexeme within the **Lexeme Table**.

| **Hash** | **Lexicographic Index** |
|----------|-------------------------|
| The hash value of the lexeme         | The index of the last lexeme with this hash in the lexeme table.      |

Each lexeme's hash value is computed using a simple hash function that sums the ASCII values of the characters in the lexeme and then takes the modulo of the result with the hash table size.

### Lexeme Table and Hash Table Interaction

The **Lexeme Table** and the **Hash Table** work in tandem to efficiently store and access lexemes during the lexical analysis phase:

1. **Hash Calculation**: When a new lexeme is encountered, a hash value is calculated for it using a hash function. This hash value is used to find a corresponding index in the **Hash Table**.
2. **Insertion**: 
   - If the hash index is empty, the lexeme is inserted into the **Lexeme Table** at that index.
   - If the hash index is already occupied (i.e., a collision occurs), the **Lexeme Table** uses the `next` pointer to link the new lexeme to the existing one, forming a chain of lexemes with the same hash value.
3. **Retrieval**: When searching for a lexeme:
   - The hash value is computed and used to look up the appropriate index in the **Hash Table**.
   - If the lexeme at that index matches the searched lexeme, it is returned.
   - If a collision exists (i.e., multiple lexemes share the same hash), the `next` pointer in the **Lexeme Table** is followed to check subsequent entries until the lexeme is found or the end of the chain is reached.

This dual-table approach, with a **Lexeme Table** for storing lexemes and a **Hash Table** for quick lookups, optimizes both memory usage and access time, ensuring that lexemes are efficiently handled even in the presence of hash collisions.

Here is a simple example of how the **Lexeme Table** and **Hash Table** work together:

Suppose we have the Argonaut source code snippet:

```js
PROG

var ab : int;
var ba : float;
```

We will have the following entries in the **Lexeme Table** and **Hash Table**:

![LexemeTable](https://github.com/user-attachments/assets/b0aa6408-0521-4a90-8a28-0b82f9508be8)


### Link between Lexeme and Hash Table:

- **Hash Table Index 3**: Points to `Lexeme Table Index 5` ("ba").
- **Hash Table Index 11**: Points to `Lexeme Table Index 0` ("int").
- **Hash Table Index 12**: Points to `Lexeme Table Index 2` ("bool").
- **Hash Table Index 22**: Points to `Lexeme Table Index 1` ("float").
- **Hash Table Index 30**: Points to `Lexeme Table Index 3` ("char").

In the case of a hash collision (such as `"ab"` and `"ba"`), the `next` pointer in the `lexeme_table` entry links colliding lexemes together. 

For example, the lexeme `"ab"` is inserted at index 4 in the `lexeme_table`, and its `next` pointer refers to index 5, where `"ba"` is stored. The `hash_table` uses the lexeme's hash value to efficiently map it to the corresponding index, improving look-up speed for lexemes during the compilation process.