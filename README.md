# calc-utils

A tiny, dependency-free calculator library written in Python.

It is desinged to be a friendly first project for practicing pull requests.

## Features

- `add(a, b)` — returns the sum of two numbers
- `subtract(a, b)` — returns the difference of two numbers

## Usage

```python
from calculator import add, subtract

add(2, 3)        # => 5
subtract(5, 2)   # => 3
```

## Running the tests

```bash
python3 -m unittest discover -s tests -v
```

## License

MIT
