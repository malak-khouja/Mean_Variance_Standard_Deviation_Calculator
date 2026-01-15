# Mean-Variance-Standard Deviation Calculator

A small Python project that converts a list of nine numbers into a 3×3 matrix and computes descriptive statistics across columns, rows, and the entire set.

This project is part of the freeCodeCamp Data Analysis with Python curriculum. Official instructions: https://www.freecodecamp.org/learn/data-analysis-with-python/data-analysis-with-python-projects/mean-variance-standard-deviation-calculator

## Overview

- Input: A list of exactly nine numbers (e.g., `[0,1,2,3,4,5,6,7,8]`).
- Operation: Reshape into a 3×3 matrix and compute statistics.
- Output: A dictionary with keys `mean`, `variance`, `standard deviation`, `max`, `min`, and `sum`. Each key maps to a list containing:
	1. Statistics by columns,
	2. Statistics by rows,
	3. Statistics for the flattened array.

## Project Structure

- [mean_var_std.py](mean_var_std.py): Core implementation (`calculate()` function).
- [main.py](main.py): Entrypoint that prints an example and runs tests.
- [test_module.py](test_module.py): Unit tests verifying correctness.
- [requirements.txt](requirements.txt): Project dependencies.

## Prerequisites

- Python 3.8+ (Python 3.10+ recommended)
- `pip` for installing dependencies

## Setup

Install dependencies (Windows PowerShell):

```bash
python -m pip install -r requirements.txt
```

Optional: create and activate a virtual environment first.

## Usage

Run the example and unit tests via the entrypoint:

```bash
python main.py
```

You should see the computed dictionary printed for the sample input `[0,1,2,3,4,5,6,7,8]`, followed by test results.

## API

### `calculate(list_of_nine_numbers)`

- **Parameters**: A list of exactly nine numeric values.
- **Raises**: `ValueError` if the list does not contain nine numbers.
- **Returns**: A dictionary with the following keys:
	- `mean`
	- `variance`
	- `standard deviation`
	- `max`
	- `min`
	- `sum`

Each key maps to a list of three items:
1. A list for the three columns,
2. A list for the three rows,
3. A single value for the flattened array.

Example:

```python
from mean_var_std import calculate

result = calculate([0,1,2,3,4,5,6,7,8])
print(result)
```

## Testing

Run the tests directly:

```bash
python -m unittest test_module.py
```

Or simply run [main.py](main.py), which will execute the tests automatically after the example run.

## Notes

- The project uses NumPy for efficient numerical operations.
- Statistics use NumPy defaults (population variance/std with `ddof=0`).
