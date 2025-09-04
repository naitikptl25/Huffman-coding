# Huffman Coding in C++

## Project Description
This is a **C++ implementation of Huffman Coding**, a lossless data compression algorithm.  
The program encodes a given text into a compressed binary string using Huffman codes and can also decode it back to the original text. It also displays **compression statistics**.

---

## Features
- Calculate frequency of characters in the input text.
- Build a Huffman Tree using a min-heap (priority queue).
- Generate Huffman codes for each character.
- Encode text into a compressed binary string.
- Decode the compressed string back to the original text.
- Display compression statistics including:
  - Original size in bits
  - Compressed size in bits
  - Compression ratio in percentage

---

## How It Works
1. The program reads an input string from the user.
2. Counts the frequency of each character.
3. Builds a Huffman Tree:
   - The two lowest-frequency nodes are repeatedly merged until a single root node is formed.
4. Generates Huffman codes by traversing the tree:
   - Left traversal = `0`, Right traversal = `1`.
5. Encodes the text using the generated Huffman codes.
6. Decodes the encoded string back to the original text.
7. Calculates and displays compression statistics.

---
