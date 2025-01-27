### File: [app/library/verse_simplifier.php](https://github.com/andygbannister/qurantools/tree/main/app/library/verse_simplifier.php 
 
**Purpose**

The `verse_list_simplify()` function simplifies a list of verses found by a search or lookup operation. It aims to present the results in a concise and organized manner.

**Algorithm**

1. **Initialize Variables**
   - `verseSimplifiedText`: A string to store the simplified references.
   - `lastSuraNumberPrinted`: Tracks the last sura number printed.

2. **Iterate through Search Results**
   - Loop through each record in the `search_result` object.

3. **Identify Verse Blocks**
   - Track the current sura and verse.
   - Use the `next_verse()` function to determine if the next verse is in sequence.
   - If in sequence, add it to the current block.
   - If not in sequence, finish the current block and start a new one.

4. **Print Simplified References**
   - Format the simplified references based on whether the verses are within the same sura or across different suras.
   - Print the simplified references to `verseSimplifiedText`.

5. **Return Simplified Text**
   - Return the `verseSimplifiedText` variable, which contains the simplified references.

**Key Features**

- Consolidate multiple verses into single references.
- Handle verses across different suras.
- Produce concise and organized references.

**Example Usage**

```
search_result = ...  # Your search or lookup result

simplified_references = verse_list_simplify(search_result)

print(simplified_references)
```

