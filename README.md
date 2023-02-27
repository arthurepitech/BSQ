# BSQ

Finds the biggest square that fits in a map without touching any obstacle, in C.

The goal of the project was algorithmic: load a map into memory and search it for the largest
square free of obstacles.

## Features

- Reads a map from a file, or generates one from a size and a pattern.
- Marks the biggest square with `x` and prints the map.
- A bonus version is in `bonus/`.

## Build

Requirements: `gcc`, `make`.

```bash
make            # builds ./bsq
```

## Usage

```bash
./bsq map.txt
./bsq 10 "...ooo..."
```

In a map, `.` is an empty cell and `o` an obstacle.

## About

Epitech project (first year, 2022), written alone.
