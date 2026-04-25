# Python Lists, Tuples & Operations — Core Exercises

A set of Python programs demonstrating practical list and tuple operations, including sorting, aggregation, deduplication, indexing, tuple unpacking, and a basic interactive calculator — implemented in Jupyter Notebook.

---


## Overview

This project explores how Python handles lists and tuples through a series of focused, practical exercises. Topics include built-in list methods, iteration, set-based deduplication, tuple unpacking, and interactive user input — all run directly inside Jupyter Notebook with no external dependencies.

---

## Features

### 1. List Sorting
Sorts a list of names alphabetically in place using Python's built-in `.sort()` method and prints the result.
 Finding the Largest Number
Uses the built-in `max()` function to find and display the largest value in a list of integers.

### 3.  List Summation
Iterates through a list of numbers using a `for` loop, accumulates the total, and prints the sum.

### 4.  Removing Duplicates
Converts a list containing duplicate values into a `set` and back into a `list` to produce a collection of unique elements.

### 5.  Element Index Finder
Loops through a list of numbers and prints each element alongside its index position using `.index()`.

### 6.  Tuple Unpacking
Defines a tuple holding a student's name, age, and grade, then unpacks it into individual variables and displays the values.

### 7.  Interactive Calculator
Accepts two integers and an arithmetic operator (`+`, `-`, `*`, `/`) from the user via `input()`, performs the operation, and displays the result. Handles invalid operator input with a descriptive error message.

---

## Prerequisites

Make sure the following are installed on your system:

- Python 3.8 or higher
- `pip` (Python package manager)
- `git`

---

## Getting Started

### 1. Clone the Repository

```bash
git clone <repo_url>
cd your-repo-name
```

### 2. Create a Virtual Environment

**On macOS/Linux:**
```bash
python3 -m venv env
source venv/bin/activate
```

**On Windows:**
```bash
python -m venv env
venv\Scripts\activate
```

You should see `(env)` prefixed in your terminal once the environment is active.

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

> All exercises use Python's standard built-ins only. The `requirements.txt` covers Jupyter Notebook itself.


Navigate to the `.ipynb` file and open it to begin.


---

## Usage

Open the notebook in Jupyter and run each cell using **Shift + Enter**. Sections 1 through 6 produce output immediately with no input required. Section 7 is interactive — you will be prompted to enter two numbers and an operator in the output area below the cell.

To reset all outputs and re-run from scratch, go to **Kernel → Restart & Run All**.




> Built with Python 3 · Standard Library · Jupyter Notebook
