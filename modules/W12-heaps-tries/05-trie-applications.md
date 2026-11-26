# Trie Applications: Autocomplete, Longest Common Prefix, and Wildcard Matching

---

## Learning Objectives

By the end of this topic, you will be able to:

- Build an **Autocomplete (Type-Ahead)** search suggestion engine using Trie prefix traversal and Depth-First Search.
- Solve the **Longest Common Prefix (LCP)** problem using single-child Trie branch traversal.
- Implement a **Wildcard Word Dictionary** supporting the dot `.` wildcard character using recursive backtracking.
- Implement **Root Word Replacement** to standardize derivative words into their shortest dictionary prefixes.
- Analyze the memory trade-offs of Standard Tries versus **Compressed Tries (Radix Trees / Patricia Tries)**.

---

## Overview

In [04-tries.md](file:///c:/Users/ShubhamGaikwad/Desktop/AI%20Academy/Content%20Creation/KVCET_DSA/modules/W12-heaps-tries/04-tries.md), we established the foundational mechanics of the Trie data structure: $O(L)$ insertion, search, and prefix matching.

In production engineering, Tries are rarely used merely as basic sets. Their true industrial value lies in powering high-throughput string operations that are computationally prohibitive with Hash Tables or Binary Search Trees:
- **Search Engines & Mobile Keyboards:** Predicting word completions in real-time as users type.
- **Bioinformatics:** Locating conserved DNA motifs across genomic databases.
- **Network Routing:** Looking up IP prefixes in forwarding tables (Longest Prefix Match).
- **Text Processing Pipelines:** Stemming derivative words and evaluating regular expressions.

In this module, we examine how to extend the standard Trie into four classic, high-performance applications.

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Autocomplete** | An interactive search feature that displays a list of completed words matching the user's current prefix. |
| **Prefix Subtree** | The subtree rooted at the node corresponding to the final character of a query prefix. |
| **Longest Common Prefix (LCP)** | The longest leading substring shared by all strings in a collection. |
| **Wildcard Search** | Pattern matching where special tokens (e.g., `.`) can match any arbitrary character in the alphabet. |
| **Root Word Replacement** | Replacing inflected or derivative words in a sentence with their shortest matching dictionary prefix. |
| **Radix Tree (Compressed Trie)** | An optimized Trie where intermediate chains of single-child nodes are merged into single multi-character edges. |

---

## 1. Application 1: Autocomplete (Type-Ahead Suggestions)

Given a query prefix string $P$, return all words stored in the dictionary that begin with $P$.

```text
Dictionary: ["apple", "app", "application", "apt", "banana", "bat"]
User types: "app"
Output:     ["app", "apple", "application"]
```

### Algorithmic Strategy
The autocomplete procedure divides cleanly into two phases:
1. **Phase 1: Navigate to the Prefix Subtree ($O(P)$):**
   - Traverse the Trie following the characters of the prefix $P$.
   - If any character in $P$ is missing from the Trie, no matching words exist: return `[]`.
   - If the prefix is found, save a reference to the `prefix_node`.
2. **Phase 2: Depth-First Search (DFS) Traversal ($O(K \times L)$):**
   - Starting from `prefix_node`, perform a recursive DFS across all descendants.
   - Whenever a node has `is_end_of_word == True`, append the accumulated word to the results list.
   - Return all matched words (optionally sorted or limited to top-$K$ recommendations).

```python
class TrieNode:
    def __init__(self):
        self.children = {}
        self.is_end_of_word = False


class AutocompleteSystem:
    def __init__(self):
        self.root = TrieNode()

    def insert(self, word: str) -> None:
        current = self.root
        for ch in word:
            if ch not in current.children:
                current.children[ch] = TrieNode()
            current = current.children[ch]
        current.is_end_of_word = True

    def autocomplete(self, prefix: str) -> list:
        """
        Returns all words in the dictionary that start with the given prefix.
        Time Complexity: O(P + K * L) where P is prefix length, K is number of matches,
                         and L is average word length.
        Auxiliary Space: O(L) recursion stack.
        """
        # Phase 1: Locate the prefix node
        current = self.root
        for ch in prefix:
            if ch not in current.children:
                return []  # Prefix does not exist in trie
            current = current.children[ch]

        # Phase 2: DFS to collect all words in the prefix subtree
        results = []

        def dfs(node, path_chars):
            if node.is_end_of_word:
                results.append("".join(path_chars))

            # Traverse child branches in alphabetical order
            for ch in sorted(node.children.keys()):
                path_chars.append(ch)
                dfs(node.children[ch], path_chars)
                path_chars.pop()  # Backtrack

        dfs(current, list(prefix))
        return results
```

---

## 2. Application 2: Longest Common Prefix (LCP)

Given an array of strings, find the longest common prefix string shared among all of them. If there is no common prefix, return an empty string `""`.

```text
Example 1: ["flower", "flow", "flight"] -> "fl"
Example 2: ["dog", "racecar", "car"]    -> ""
```

### The Trie Approach
1. Insert all strings into a Trie.
2. Traverse downward from the `root`:
   - At each step, inspect `current`:
     - If `len(current.children) == 1` AND `not current.is_end_of_word`:
       - There is only one branching path, meaning **all words share this character**!
       - Append the single character to the common prefix.
       - Advance `current` to that only child.
     - If `len(current.children) > 1`: The words diverge into different branches! Stop.
     - If `current.is_end_of_word == True`: The shortest word in the collection has ended (e.g., `"flow"` ended while evaluating `"flower"`). The common prefix cannot be longer than the shortest word! Stop.

```python
def longest_common_prefix(words: list) -> str:
    """
    Finds the longest common prefix among an array of strings using a Trie.
    Time Complexity: O(S) where S is the sum of characters across all words.
    Auxiliary Space: O(S) to store the Trie.
    """
    if not words or "" in words:
        return ""
    if len(words) == 1:
        return words[0]

    # Build the Trie
    root = TrieNode()
    for word in words:
        current = root
        for ch in word:
            if ch not in current.children:
                current.children[ch] = TrieNode()
            current = current.children[ch]
        current.is_end_of_word = True

    # Traverse downward as long as there is strictly one non-terminal branch
    prefix = []
    current = root

    while len(current.children) == 1 and not current.is_end_of_word:
        # Extract the only character key present
        ch = next(iter(current.children))
        prefix.append(ch)
        current = current.children[ch]

    return "".join(prefix)
```

---

## 3. Application 3: Wildcard Pattern Matching

Design a data structure that supports adding words and searching for words where the dot character `.` can match **any arbitrary single letter**:

```text
add_word("bad")
add_word("dad")
add_word("mad")

search("pad") -> False
search("bad") -> True
search(".ad") -> True  (matches "bad", "dad", or "mad")
search("b..") -> True  (matches "bad")
```

### Why Standard Search Fails
In a standard Trie search, we look up `current.children[ch]` in $O(1)$ time. But when `ch == '.'`, we cannot query a single character: **any of the existing children could lead to a valid match**.

### Recursive Backtracking on Branching Wildcards
When encountering a character `ch`:
1. If `ch != '.'`: Follow the specific branch `current.children[ch]` if it exists; otherwise return `False`.
2. If `ch == '.'`: Iterate through **all available child nodes** in `current.children.values()`. Recurse on each child with the next character. If *any* branch returns `True`, return `True`!
3. If all child branches fail, return `False`.

```python
class WordDictionary:
    """
    Trie-based dictionary supporting wildcard search with '.' matching any single character.
    """

    def __init__(self):
        self.root = TrieNode()

    def add_word(self, word: str) -> None:
        current = self.root
        for ch in word:
            if ch not in current.children:
                current.children[ch] = TrieNode()
            current = current.children[ch]
        current.is_end_of_word = True

    def search(self, word: str) -> bool:
        """
        Searches for word. May contain '.' wildcards.
        Time Complexity: O(L) for words without wildcards;
                         O(26^D * L) worst-case if word consists entirely of wildcards.
        Auxiliary Space: O(L) recursion stack.
        """
        def dfs(node, index):
            # Base Case: consumed all characters in query
            if index == len(word):
                return node.is_end_of_word

            ch = word[index]

            # Case 1: Dot wildcard - explore all existing branches
            if ch == ".":
                for child_node in node.children.values():
                    if dfs(child_node, index + 1):
                        return True
                return False

            # Case 2: Specific character
            if ch in node.children:
                return dfs(node.children[ch], index + 1)

            return False

        return dfs(self.root, 0)
```

---

## 4. Application 4: Replace Words (Prefix Stemming)

Given a dictionary of root words and a sentence of space-separated words, replace each word in the sentence with the **shortest root** that forms its prefix. If no root matches, leave the word unchanged.

```text
Dictionary: ["cat", "bat", "rat"]
Sentence:   "the cattle was rattled by the battery"
Output:     "the cat was rat by the bat"
```

### Algorithmic Strategy
1. Insert all root words into a Trie.
2. For each word in the sentence:
   - Walk down the Trie character by character.
   - If we reach a node with `is_end_of_word == True`, we have found the **shortest valid root**! Return the accumulated prefix immediately.
   - If a character is missing before reaching an end-of-word, no root matches: return the original word.

```python
def replace_words(dictionary: list, sentence: str) -> str:
    """
    Replaces each word in sentence with its shortest matching root prefix.
    Time Complexity: O(D * L_root + W * L_word) where D is dictionary size,
                     and W is word count in sentence.
    Auxiliary Space: O(D * L_root) to store the root Trie.
    """
    root = TrieNode()

    # Build Trie from root words
    for prefix in dictionary:
        current = root
        for ch in prefix:
            if ch not in current.children:
                current.children[ch] = TrieNode()
            current = current.children[ch]
        current.is_end_of_word = True

    def find_shortest_root(word):
        current = root
        matched = []
        for ch in word:
            if ch not in current.children:
                return word  # No root prefix exists; return original word
            current = current.children[ch]
            matched.append(ch)
            if current.is_end_of_word:
                return "".join(matched)  # Shortest root found!
        return word

    words = sentence.split(" ")
    replaced_words = [find_shortest_root(w) for w in words]
    return " ".join(replaced_words)
```

---

## 5. Memory Optimization: Compressed Tries (Radix Trees)

While standard Tries provide unmatched $O(L)$ query speeds, they suffer from **node fragmentation**: words with long unshared suffixes allocate a chain of nodes where each node has only one child:

```text
Standard Trie for ["international", "internet"]:
Root -> 'i' -> 'n' -> 't' -> 'e' -> 'r' -> 'n'
                                           /    \
                                         'a'     'e'
                                          |       |
                                         't'     't'*
                                          |
                                         ... (7 more single-child nodes!)
```

### The Radix Tree Solution
A **Compressed Trie** (or **Radix Tree / Patricia Tree**) compresses non-branching chains of single-child nodes into a **single multi-character edge**:

```text
Radix Tree:
                        [ Root ]
                           |
                      "intern"
                     /        \
              "ational"*       "et"*
```

### Benefits of Radix Trees:
- **Reduces Node Overhead:** Total internal nodes is strictly bounded by $O(N)$ (where $N$ is the number of words), compared to $O(N \times L)$ in a standard Trie.
- **Used In:** IP router forwarding tables (CIDR prefix matching), Linux kernel memory management, Git commit/blob indexing.

---

## 6. Comprehensive Verification and Edge Cases

```python
# -------------------------------------------------------------
# Test 1: Autocomplete Engine
# -------------------------------------------------------------
auto = AutocompleteSystem()
words = ["apple", "app", "application", "apt", "banana", "bat", "batch"]
for w in words:
    auto.insert(w)

# Query "app": should find "app", "apple", "application"
assert auto.autocomplete("app") == ["app", "apple", "application"]

# Query "ba": should find "banana", "bat", "batch"
assert auto.autocomplete("ba") == ["banana", "bat", "batch"]

# Query non-existent prefix:
assert auto.autocomplete("xyz") == []

# Query exact full word:
assert auto.autocomplete("apt") == ["apt"]


# -------------------------------------------------------------
# Test 2: Longest Common Prefix (LCP)
# -------------------------------------------------------------
assert longest_common_prefix(["flower", "flow", "flight"]) == "fl"
assert longest_common_prefix(["dog", "racecar", "car"]) == ""
assert longest_common_prefix(["interspecies", "interstellar", "interstate"]) == "inters"
assert longest_common_prefix(["throne", "throne"]) == "throne"
assert longest_common_prefix(["prefix", ""]) == ""
assert longest_common_prefix([]) == ""
assert longest_common_prefix(["solo"]) == "solo"


# -------------------------------------------------------------
# Test 3: Wildcard WordDictionary
# -------------------------------------------------------------
wd = WordDictionary()
for w in ["bad", "dad", "mad", "pad"]:
    wd.add_word(w)

assert wd.search("bad") is True
assert wd.search("dad") is True
assert wd.search("cad") is False

# Test single wildcard
assert wd.search(".ad") is True
assert wd.search("b.d") is True
assert wd.search("ba.") is True
assert wd.search("..d") is True
assert wd.search("...") is True

# Test non-matching wildcard lengths
assert wd.search("..") is False
assert wd.search("....") is False
assert wd.search(".x.") is False


# -------------------------------------------------------------
# Test 4: Replace Words (Prefix Stemming)
# -------------------------------------------------------------
roots = ["cat", "bat", "rat"]
sent = "the cattle was rattled by the battery"
assert replace_words(roots, sent) == "the cat was rat by the bat"

roots2 = ["a", "b", "c"]
sent2 = "aadsfasf absbs bbab cadsfafs"
assert replace_words(roots2, sent2) == "a a b c"

# Edge case: No roots match
assert replace_words(["dog"], "the quick brown fox") == "the quick brown fox"

print("All Trie Application tests and assertions passed successfully!")
```

---

## 7. Common Pitfalls and Clarifications

### 1. Forgetting to Backtrack in Autocomplete DFS
In `autocomplete`, when doing DFS on the prefix subtree, the `path_chars` accumulator must have its last character popped after exploring each branch:
```python
path_chars.append(ch)
dfs(node.children[ch], path_chars)
path_chars.pop()  # CRITICAL: Backtrack to explore sibling branches correctly!
```

### 2. Failing to Stop at `is_end_of_word` in LCP
When finding the Longest Common Prefix, if a node has `len(current.children) == 1` but `current.is_end_of_word == True`, you must stop!
For example, with `["flow", "flower"]`:
- When reaching `'w'` in `"flow"`, `'w'` has only one child (`'e'`).
- But `"flow"` is an end of word! The common prefix cannot be `"flowe"` because `"flow"` has no `'e'`.

### 3. Exponential Complexity with Multiple Wildcards
While searching for a specific string in a Trie takes $O(L)$ time, a query composed entirely of wildcards (`"....."`) will explore all paths of length 5, leading to $O(26^L)$ worst-case work. For large dictionaries with open wildcards, consider constraining query length or pruning branches early.

---

## Key Takeaways

- **Autocomplete:** Traverses to the prefix node in $O(P)$ time, then collects descendant words via DFS in $O(K \times L)$ time.
- **Longest Common Prefix:** Follows the non-branching chain of single-child nodes until reaching a branch or an `is_end_of_word` terminal node.
- **Wildcard Search:** Resolves `.` by branching into all existing children via recursive backtracking.
- **Root Replacement:** Standardizes text by identifying the earliest `is_end_of_word` along each word's Trie path.
- **Radix Trees:** Compress non-branching single-child paths into multi-character edges, reducing memory footprint to $O(N)$ internal nodes.
- In [06-heaps-tries-practice.md](file:///c:/Users/ShubhamGaikwad/Desktop/AI%20Academy/Content%20Creation/KVCET_DSA/modules/W12-heaps-tries/06-heaps-tries-practice.md), we synthesize both **Heaps** and **Tries** across a curated lab practice set of classic platform challenges.
