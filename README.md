# Huffman Encoder

A command-line file compression and decompression tool implemented in C++ using Huffman coding.

## Overview

This project builds a Huffman tree from the character frequencies in a text file and uses it to generate variable-length binary codes for each unique byte. Characters that occur more frequently are assigned shorter codes, and characters that occur less frequently are assigned longer codes, producing a compressed representation of the original file. The tool can also reverse the process, decompressing a previously compressed file back to its original contents.

## Features

- Compresses `.txt` files into a custom compressed format (`.huf`)
- Decompresses `.huf` files back into their original `.txt` form
- Builds a Huffman tree based on byte frequency in the input file
- Stores the encoding information needed for decompression directly in the compressed file

## Project Structure

```
Huffman-Encoder/
├── src/
│   ├── main.cpp       # Entry point; decides whether to compress or decompress
│   ├── encoder.h       # Encoder class declaration
│   ├── encoder.cpp     # Encoder class implementation (compression/decompression logic)
│   ├── constants.h     # Shared constants (file extensions, byte/bit sizes)
│   └── Makefile        # Build configuration
└── examples/            # Sample text files and their compressed .huf counterparts
```

## Requirements

- A C++11-compatible compiler (e.g. `g++`)
- `make`

## Building

From the `src` directory:

```bash
cd src
make
```

This produces an executable named `huffman_encoder`.

To clean up build artifacts:

```bash
make clean
```

## Usage

The program takes a single file path as its only argument. It automatically determines whether to compress or decompress based on the file extension.

**Compress a text file:**

```bash
./huffman_encoder path/to/file.txt
```

This generates a `file.huf` compressed file in the same location.

**Decompress a `.huf` file:**

```bash
./huffman_encoder path/to/file.huf
```

This regenerates the original `.txt` file.

## Examples

The `examples/` directory contains sample text files (e.g. `alice29.txt`, `asyoulik.txt`, `lcet10.txt`, `plrabn12.txt`, `Sam.txt`) along with their compressed `.huf` versions, which can be used to test compression and decompression.

## How It Works

1. The input file is scanned to determine the frequency of each byte.
2. A priority queue (min-heap) is used to repeatedly merge the two lowest-frequency nodes into a new parent node, building a binary Huffman tree.
3. Traversing the tree assigns a unique binary code to each byte, based on its path from the root (e.g. left = `0`, right = `1`).
4. The file is re-encoded using these variable-length codes and written out as a compressed `.huf` file, along with the information needed to reconstruct the tree during decompression.
5. During decompression, the stored tree/encoding data is used to map bit sequences back to the original bytes.

## License

No license specified. Add one if you intend to make this project open for reuse.