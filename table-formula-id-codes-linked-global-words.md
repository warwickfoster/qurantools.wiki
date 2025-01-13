## **Table name is `formula-id-codes-linked-global-words`**
This table maps formulaic phrases to their unique identifiers, linking them to globally occurring words within the Qur'an. It serves as a bridge between formulaic data and individual lexical items, aiding in understanding the compositional use of words across formulaic expressions.

### **Analysis of the `formula-id-codes-linked-global-words` Table**

Below is the detailed analysis and description of each field in the `formula-id-codes-linked-global-words` table, including the table name as a left-hand column.

---

| **Table Name**                                 | **Field Name**          | **Description**                                                                                                                                       |
|------------------------------------------------|--------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| `formula-id-codes-linked-global-words`         | `GLOBAL WORD NUMBER`     | A unique sequential identifier for a word across the entire Quran. This field links each word to its position globally within the Quranic text.       |
| `formula-id-codes-linked-global-words`         | `FCODES`                 | A list of formula codes (e.g., `FC:8614`) associated with the corresponding global word. These codes represent formulas or patterns in which the word participates. |

---

### **Key Insights**
1. **Field Relationships**:
   - `GLOBAL WORD NUMBER` provides a unique identifier for precise referencing, linking to other tables or datasets that use this identifier for Quranic analysis.
   - `FCODES` lists formula codes, each denoting a unique formula or pattern in the Quranic text where the word occurs.

2. **Data Structure**:
   - The `FCODES` field can contain multiple values separated by commas, indicating that a word may participate in several formulas or linguistic patterns.
   - Empty `FCODES` (e.g., row 9) imply no formulas or patterns are linked to that particular global word.

3. **Applications**:
   - This table helps identify which formulas are associated with specific words, enabling detailed analysis of Quranic patterns, their prevalence, and their linguistic significance.
   - It supports cross-referencing with other tables, such as `formula-list`, to analyze the distribution of formulas in the Quran.

---

### Example Interpretation of Data:
- **Row 1**: The word with `GLOBAL WORD NUMBER` 1 is linked to formulas `FC:1`, `FC:8614`, `FC:8435`, and `FC:6352`.
- **Row 9**: No formulas are linked to the word with `GLOBAL WORD NUMBER` 9, indicating it does not participate in any identified patterns.

---

### First 10 Rows Example (2025-01-14)
| GLOBAL WORD NUMBER | FCODES                            |
|---|---|
| 1 | FC:1,FC:8614,FC:8435,FC:6352                       |
| 2 | FC:1,FC:8614,FC:8615,FC:8435,FC:6352,FC:7067       |
| 3 | FC:1,FC:8614,FC:8615,FC:8435,FC:6352,FC:7067       |
| 4 | FC:1,FC:8615,FC:8435,FC:7067                       |
| 5 | FC:2,FC:8616,FC:27081,FC:6280                      |
| 6 | FC:2,FC:8616,FC:8617,FC:27081,FC:6280,FC:6259      |
| 7 | FC:2,FC:8616,FC:8617,FC:27081,FC:6280,FC:6259      |
| 8 | FC:2,FC:8617,FC:27081,FC:6259                      |
| 9 |                                                    |
| 10 |                                                   |

---
