# Doly Table

## What is the Doly Table?

**Doly** is a special **matrix for grouping data at an atomic level** (characters or bytes).  
The main idea is to **place identical data together**, regardless of their original order in strings, while keeping the ability to **restore the original sequence**.

It is useful for:
- **Programmers**: analyzing repetitions, pattern detection, storage optimization, processing chaotic data.  
- **Mathematicians**: analyzing character frequency, combinatorics, information theory, visualizing patterns.  
- **Real-world applications**: text analysis, logs, sensor data, cryptography, steganography.

---

## Mathematical Formula of Doly Table

The full logic of the Doly table can be described in a single formula:

$$
M = \left[ \underbrace{c_1, c_1, \dots, c_1}_{\text{count}(c_1)}, \underbrace{\phantom{c_1}, \dots, \phantom{c_1}}_{\text{max\_count - count}(c_1)}; 
       \underbrace{c_2, c_2, \dots, c_2}_{\text{count}(c_2)}, \underbrace{\phantom{c_2}, \dots, \phantom{c_2}}_{\text{max\_count - count}(c_2)};
       \dots ;
       \underbrace{c_k, c_k, \dots, c_k}_{\text{count}(c_k)}, \underbrace{\phantom{c_k}, \dots, \phantom{c_k}}_{\text{max\_count - count}(c_k)} \right]
$$

- \(c_1, c_2, \dots, c_k\) — all unique characters/bytes in the data.  
- \(\text{count}(c_i)\) — number of occurrences of character \(c_i\).  
- \(\text{max\_count}\) — maximum number of repeats of any character to align the matrix.  
- Each row in \(M\) represents a character, columns represent its repeats.  
- Using stored positions, the **original sequence can be reconstructed**.

---

## Example of a Small Doly Matrix

Input data:

data = ["Hello", "banana", "google"]

### Resulting Doly Matrix

![Doly Atomic Matrix](doly_atomic.png)

> The row for each character contains all occurrences from all strings. Empty cells are added for alignment.  
> Using the positions, you can reconstruct the original words `"Hello"`, `"banana"`, `"google"`.

---

## How to Create a Doly Table in Programming

```python
from collections import defaultdict
import matplotlib.pyplot as plt

data = ["Hello", "banana", "google"]
positions_dict = defaultdict(list)

# Collect characters and positions
for row_idx, item in enumerate(data):
    for col_idx, char in enumerate(item):
        positions_dict[char].append((row_idx, col_idx))

# Build the Doly matrix
all_chars = sorted(positions_dict.keys())
max_len = max(len(v) for v in positions_dict.values())
matrix = [[char]*len(positions_dict[char]) + [""]*(max_len-len(positions_dict[char])) for char in all_chars]

# Visualize the matrix
fig, ax = plt.subplots(figsize=(max_len, len(all_chars)))
ax.axis('off')
table = ax.table(cellText=matrix, rowLabels=all_chars, loc='center', cellLoc='center')
plt.savefig("doly_atomic.png", bbox_inches="tight", dpi=300)
plt.show()
```

---

## Why it is Useful

- Groups **similar characters/bytes** together.  
- Reveals **repetitions and patterns** in strings or bytes.  
- Allows **restoring original sequences**.  
- Useful in **programming, mathematics, cryptography, and text/log processing**.

---

Doly combines **data analysis, programming, and mathematical formalization** into a single, powerful table.

---

## License

This project is licensed under the Apache License 2.0 - see the [LICENSE](LICENSE) file for details.