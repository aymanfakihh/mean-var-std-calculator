# Mean-Variance-Standard Deviation Calculator

This project is my solution to the **Mean-Variance-Standard Deviation Calculator** challenge from the **freeCodeCamp Data Analysis with Python** certification.

## Project Overview

The goal of this project is to build a Python function that:

* Accepts a list containing exactly **9 numbers**.
* Converts the list into a **3 × 3 NumPy array**.
* Calculates the following statistics:

  * Mean
  * Variance
  * Standard Deviation
  * Maximum
  * Minimum
  * Sum
* Returns the results for:

  * Each column
  * Each row
  * The entire flattened matrix

If the input list does not contain exactly **9 elements**, the function raises a `ValueError`.

## Technologies Used

* Python 3
* NumPy
* pytest

## Project Structure

```text
.
├── mean_var_std.py        # Main solution
├── test_mean_var_std.py   # Unit tests using pytest
├── main.py                # Optional file for local testing
└── README.md
```

## Running the Project

Run the main program:

```bash
python main.py
```

Run the unit tests:

```bash
pytest
```

or

```bash
pytest -v
```

## Learning Objectives

Through this project, I practiced:

* Working with NumPy arrays
* Matrix reshaping
* Statistical operations in NumPy
* Writing reusable Python functions
* Creating automated tests with pytest
* Organizing a small Python project

## About

This project was completed as part of the **freeCodeCamp – Data Analysis with Python** certification.

The purpose of this repository is educational and to document my progress while learning Python for Data Analysis.
