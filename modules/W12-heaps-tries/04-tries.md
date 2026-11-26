# Tries: Prefix Tree Architecture and Operations

---

## Learning Objectives

By the end of this topic, you will be able to:

- Define a **Trie (Prefix Tree)** and contrast its capabilities with Hash Tables and Binary Search Trees for string storage and prefix retrieval.
- Design the `TrieNode` data structure using both **dictionary-based child mappings** and **fixed-size array mappings (`[None] * 26`)**.
- Implement core Trie operations: **`insert(word)`**, **`search(word)`**, and **`starts_with(prefix)`** in optimal $O(L)$ time where $L$ is the string length.
- Explain the critical role of the **`is_end_of_word` boolean flag** in distinguishing complete words from intermediate prefix substrings.
- Implement recursive **Trie Deletion with Pruning**, safely reclaiming memory from orphaned nodes.
- Analyze the asymptotic time ($O(L)$) and auxiliary space ($O(N \times L \times \Sigma)$) complexity of Trie structures.

---

## Overview

In [Week 10 (Hashing)](file:///c:/Users/ShubhamGaikwad/Desktop/AI%20Academy/Content%20Creation/KVCET_DSA/modules/W10-hashing/), we used Hash Tables to achieve expected $O(1)$ lookups for string keys. However, Hash Tables exhibit a critical weakness: **they have no concept of character prefixes or structural ordering**.

Consider the following common string queries:
- *Autocomplete:* What are all the words in the dictionary that begin with `"inter"`?
- *Spell Checker:* Does the user's input match the prefix of any valid dictionary word?
- *IP Routing:* Given an incoming packet's IP address, what is the longest matching subnet prefix?

In a Hash Table, answering these prefix queries requires an exhaustive linear scan across all $N$ keys ($O(N \times L)$ time). Furthermore, calculating the hash of a string of length $L$ requires reading every character, which takes $O(L)$ time anyway!

A **Trie** (derived from re**trie**val, pronounced "try") is a multi-way search tree designed specifically for strings. Instead of storing entire strings at each node, strings are represented as **directed paths along characters**. Words that share common prefixes share the exact same branch in the tree, enabling $O(L)$ search and prefix verification that is **completely independent of the total number of words in the dictionary**.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Trie (Prefix Tree)** | A tree data structure where each node represents a character along a path from the root, sharing common prefixes among strings. |
| **Root Node** | The distinguished entry node of a Trie, representing the empty string `""`. |
| **`is_end_of_word` Flag** | A boolean flag marking whether a node terminates a valid, complete word. |
| **Common Prefix Sharing** | Multiple words with identical leading substrings sharing the exact same sequence of ancestors in the tree. |
| **Alphabet Size ($\Sigma$)** | The total number of possible distinct characters at each node (e.g., $\Sigma = 26$ for lowercase English). |
| **Prefix Matching (`starts_with`)** | An operation that checks whether any word in the Trie begins with a specified substring. |
| **Node Pruning** | Removing unshared intermediate nodes during deletion to prevent memory leaks. |

---

## 1. Why Tries? Comparing Data Structures for Strings

Suppose we store $N$ words, where the maximum word length is $L$. How do different data structures perform?

| Operation | Sorted Array / BST | Hash Table (Week 10) | Trie (Prefix Tree) |
|---|---|---|---|
| **Exact Word Search** | $O(L \log N)$ | Expected $O(L)$ (hash computation) | **Strictly $O(L)$** |
| **Prefix Match (`starts_with`)** | $O(L \log N)$ via Binary Search | $O(N \times L)$ (scans all keys!) | **Strictly $O(L)$** |
| **Autocomplete / All with Prefix** | $O(L \log N + K)$ | $O(N \times L)$ | **$O(L + K)$ where $K$ is matches** |
| **Alphabetical Ordering** | Built-in ($O(N)$ traversal) | No order (random hash buckets) | **Built-in (lexicographical DFS)** |
| **Memory Efficiency** | $O(N \times L)$ | $O(N \times L)$ + collision tables | Shared prefixes compress space |

The defining advantage of a Trie is that its runtime depends **only on the length of the query string $L$**, not on the size of the dictionary $N$. A search in a Trie containing 10,000,000 words takes the exact same number of steps as a search in a Trie containing 10 words!

---

## 2. Anatomy of a Trie

Consider a Trie storing the words: `["cat", "car", "cart", "do", "dog"]`:

```text
                             [ Root: "" ]
                            /            \
                        'c'                'd'
                        /                    \
                     [ 'a' ]               [ 'o' ]* ("do")
                    /       \                  \
                 'r'         't'               'g'
                 /             \                 \
             [ 'r' ]* ("car")  [ 't' ]* ("cat") [ 'g' ]* ("dog")
              /
            't'
            /
        [ 't' ]* ("cart")

Legend: Asterisk [*] indicates is_end_of_word = True
```

### Core Architectural Rules:
1. **The Root Node is Empty:** The root contains no character payload; it represents the empty string `""`.
2. **Edges (or Keys) Store Characters:** A node's identity is defined by the edge leading into it.
3. **Prefix Sharing:** The words `"car"` and `"cart"` share the path `Root -> 'c' -> 'a' -> 'r'`. Only the final `'t'` requires a newly allocated node.
4. **The `is_end_of_word` Boolean Flag:**
   - Notice that `"car"` is a complete word, but it is also a prefix of `"cart"`.
   - Node `r` has children, yet it must be recognized as a valid terminal word.
   - Setting `is_end_of_word = True` at node `r` allows the Trie to distinguish `"car"` as a valid word, while treating intermediate paths (like `Root -> 'c' -> 'a'`) as non-word prefixes unless explicitly inserted.

---

## 3. Designing `TrieNode`: Arrays vs. Dictionaries

A `TrieNode` must store references to its child nodes. In Python, there are two common implementations:

### Approach A: Fixed Array (`children = [None] * 26`)
For strictly lowercase English letters (`'a'` to `'z'`), we can map characters to indices via ASCII offset: `idx = ord(ch) - ord('a')`:

```python
class ArrayTrieNode:
    def __init__(self):
        self.children = [None] * 26  # Slots for 'a' through 'z'
        self.is_end_of_word = False
```
- **Advantages:** Instant index arithmetic in low-level languages (C/C++).
- **Disadvantages:** In Python, allocating a 26-slot list for every node wastes substantial memory when nodes only have 1 or 2 children; cannot easily handle digits, uppercase letters, or unicode.

---

### Approach B: Dynamic Hash Map (`children = {}`) (Recommended)
In Python, using a standard dictionary maps characters directly to child nodes dynamically:

```python
class TrieNode:
    def __init__(self):
        self.children = {}  # Maps character -> TrieNode
        self.is_end_of_word = False
```
- **Advantages:**
  - **Memory Efficiency:** Nodes only allocate slots for characters that actually exist.
  - **Universal Character Support:** Automatically supports uppercase, numbers, punctuation, spaces, and Unicode emojis without offset math.
  - **Optimal in Python:** Leverages Python's highly optimized internal dictionary lookups ($O(1)$).

---

## 4. Core Trie Operations

Below is the step-by-step logic for the primary Trie algorithms:

### 1. `insert(word)`
To insert a word:
1. Start at the `root`.
2. For each character `ch` in `word`:
   - If `ch` does not exist in `current.children`, create a new `TrieNode`.
   - Advance `current = current.children[ch]`.
3. After processing all characters, set `current.is_end_of_word = True`.

---

### 2. `search(word)`
To search for an exact complete word:
1. Start at the `root`.
2. For each character `ch` in `word`:
   - If `ch` is not in `current.children`, the word does not exist: return `False`.
   - Advance `current = current.children[ch]`.
3. After consuming all characters, return `current.is_end_of_word`.
   - If `is_end_of_word` is `False`, the string exists only as a prefix to another word (e.g., searching for `"car"` when only `"cart"` was inserted).

---

### 3. `starts_with(prefix)`
To check if any word in the Trie begins with a given prefix:
1. Start at the `root`.
2. For each character `ch` in `prefix`:
   - If `ch` is not in `current.children`, return `False`.
   - Advance `current = current.children[ch]`.
3. If all characters in `prefix` are successfully traced, return `True` (regardless of `is_end_of_word`).

---

### 4. `delete(word)` (With Node Pruning)
Deleting a word from a Trie requires more than flipping `is_end_of_word = False`. If the deleted word has letters that are not shared by any other word, those orphaned nodes should be pruned from memory:

```text
Deleting "cart" from ["car", "cart"]:
1. Node 't' has no children and is_end_of_word is False -> Delete 't'!
2. Node 'r' has is_end_of_word = True (word "car") -> DO NOT delete 'r'! Stop pruning.
```

```python
def delete(root, word):
    """
    Deletes word from the Trie and prunes unused child nodes.
    Time Complexity: O(L)
    Auxiliary Space: O(L) recursion stack
    """
    def _delete_helper(node, word, depth):
        if node is None:
            return False

        # Base case: reached the end of the word
        if depth == len(word):
            if not node.is_end_of_word:
                return False  # Word was not present
            node.is_end_of_word = False  # Unmark word
            # If node has no other children, it can be pruned
            return len(node.children) == 0

        ch = word[depth]
        if ch not in node.children:
            return False

        should_prune_child = _delete_helper(node.children[ch], word, depth + 1)

        # If child can be pruned, remove it from parent dictionary
        if should_prune_child:
            del node.children[ch]
            # Current node can also be pruned if it has no other children and is not an end of another word
            return len(node.children) == 0 and not node.is_end_of_word

        return False

    return _delete_helper(root, word, 0)
```

---

## 5. Complete Python Implementation: `Trie`

Below is a complete, self-contained implementation of the `Trie` class:

```python
class TrieNode:
    """Represents a single node in a Trie."""

    def __init__(self):
        self.children = {}
        self.is_end_of_word = False


class Trie:
    """
    A Prefix Tree (Trie) supporting O(L) insertion, search, prefix matching, and deletion.
    """

    def __init__(self):
        self.root = TrieNode()

    def insert(self, word: str) -> None:
        """
        Inserts word into the trie.
        Time Complexity: O(L) where L is length of word.
        Auxiliary Space: O(L) worst-case if all nodes are new.
        """
        current = self.root
        for ch in word:
            if ch not in current.children:
                current.children[ch] = TrieNode()
            current = current.children[ch]
        current.is_end_of_word = True

    def search(self, word: str) -> bool:
        """
        Returns True if the exact word is in the trie.
        Time Complexity: O(L).
        Auxiliary Space: O(1).
        """
        current = self.root
        for ch in word:
            if ch not in current.children:
                return False
            current = current.children[ch]
        return current.is_end_of_word

    def starts_with(self, prefix: str) -> bool:
        """
        Returns True if there is any word in the trie that starts with the given prefix.
        Time Complexity: O(P) where P is length of prefix.
        Auxiliary Space: O(1).
        """
        current = self.root
        for ch in prefix:
            if ch not in current.children:
                return False
            current = current.children[ch]
        return True

    def delete(self, word: str) -> bool:
        """
        Deletes word from the trie with node pruning.
        Returns True if word was found and deleted, False otherwise.
        """
        def _delete(node, word, depth):
            if depth == len(word):
                if not node.is_end_of_word:
                    return False
                node.is_end_of_word = False
                return len(node.children) == 0

            ch = word[depth]
            if ch not in node.children:
                return False

            should_prune = _delete(node.children[ch], word, depth + 1)
            if should_prune:
                del node.children[ch]
                return len(node.children) == 0 and not node.is_end_of_word

            return False

        return _delete(self.root, word, 0)
```

---

## 6. Comprehensive Unit Assertions

```python
# -------------------------------------------------------------
# Test 1: Basic Insert, Search, and StartsWith
# -------------------------------------------------------------
trie = Trie()
trie.insert("apple")
assert trie.search("apple") is True
assert trie.search("app") is False          # "app" is only a prefix, not inserted yet!
assert trie.starts_with("app") is True

trie.insert("app")
assert trie.search("app") is True           # Now "app" is an explicit word

assert trie.search("appl") is False
assert trie.starts_with("appl") is True
assert trie.starts_with("b") is False
assert trie.search("banana") is False


# -------------------------------------------------------------
# Test 2: Multiple Overlapping Words
# -------------------------------------------------------------
dictionary = ["cat", "car", "cart", "dog", "dot"]
dict_trie = Trie()
for word in dictionary:
    dict_trie.insert(word)

for word in dictionary:
    assert dict_trie.search(word) is True

assert dict_trie.starts_with("ca") is True
assert dict_trie.starts_with("car") is True
assert dict_trie.starts_with("cart") is True
assert dict_trie.starts_with("do") is True
assert dict_trie.starts_with("du") is False
assert dict_trie.search("ca") is False


# -------------------------------------------------------------
# Test 3: Deletion and Node Pruning
# -------------------------------------------------------------
# Current words in dict_trie: "cat", "car", "cart", "dog", "dot"
# Delete "cart":
assert dict_trie.delete("cart") is True
assert dict_trie.search("cart") is False
assert dict_trie.search("car") is True      # "car" must remain intact!
assert dict_trie.starts_with("car") is True

# Verify 't' child was pruned from 'car' node:
r_node = dict_trie.root.children['c'].children['a'].children['r']
assert 't' not in r_node.children           # Pruned!

# Delete "car":
assert dict_trie.delete("car") is True
assert dict_trie.search("car") is False
assert dict_trie.search("cat") is True      # "cat" must remain intact!

# Delete non-existent word:
assert dict_trie.delete("zebra") is False


# -------------------------------------------------------------
# Test 4: Edge Cases (Empty String, Single Character)
# -------------------------------------------------------------
empty_trie = Trie()
empty_trie.insert("")
assert empty_trie.search("") is True
assert empty_trie.starts_with("") is True

empty_trie.insert("z")
assert empty_trie.search("z") is True
assert empty_trie.starts_with("z") is True
assert empty_trie.search("a") is False

print("All Trie architecture and operation tests passed successfully!")
```

---

## 7. Common Pitfalls and Clarifications

### 1. Conflating `search` with `starts_with`
- `starts_with(prefix)` only verifies that the sequence of characters exists along a valid path from the root.
- `search(word)` requires **both** that the path exists **AND** that the terminating node has `is_end_of_word == True`.

### 2. Forgetting that Edges Represent Characters
Beginners often attempt to store `node.char = 'a'` inside each node. This is redundant: the character is already the dictionary key in `parent.children['a']`. The root node has no character, and storing characters inside nodes introduces unnecessary synchronization logic.

### 3. Memory Consumption with Sparse Alphabets
While Tries eliminate duplicate prefixes, each Python `TrieNode` is an independent object with its own dictionary. For a dictionary containing millions of random strings with very little prefix overlap, a Trie can consume more memory than a compact flat Hash Set. Tries excel when strings share dense prefixes (natural language dictionaries, URL paths, IP subnets).

---

## Key Takeaways

- A **Trie (Prefix Tree)** is an M-way tree where each path from the root represents a string.
- Nodes share common prefixes, enabling fast prefix verification.
- **`insert`**, **`search`**, and **`starts_with`** run in strictly **$O(L)$ time**, independent of the total number of words $N$ in the dictionary.
- The **`is_end_of_word` flag** distinguishes full words from intermediate prefixes.
- In [05-trie-applications.md](file:///c:/Users/ShubhamGaikwad/Desktop/AI%20Academy/Content%20Creation/KVCET_DSA/modules/W12-heaps-tries/05-trie-applications.md), we build on this architecture to implement **Autocomplete**, **Longest Common Prefix**, and **Wildcard Pattern Matching**.
