# Computational Theory

An implementation of the SHA-256 hash algorithm in Python and NumPy, built step by step from the [Secure Hash Standard (FIPS 180-4)](https://doi.org/10.6028/NIST.FIPS.180-4).

This repository is my submission for the Computational Theory module at ATU Galway


## Contents

| File | Purpose |
| --- | --- |
| `problems.ipynb` | The notebook containing all problems and their solutions. |
| `requirements.txt` | The Python packages needed to run the notebook. |
| `AGENTS.md` | Style instructions for AI coding assistants, supplied by the module lecturer. |

## Setup

These steps assume [Python 3](https://www.python.org/downloads/) and [git](https://git-scm.com/downloads) are installed.

1. Clone the repository:

   ```bash
   git clone https://github.com/Nusrath2345/computational-theory.git
   cd computational-theory
   ```

2. Install the required packages with [pip](https://pip.pypa.io/en/stable/user_guide/#requirements-files):

   ```bash
   pip install -r requirements.txt
   ```

3. Open the notebook with [Jupyter Notebook](https://jupyter-notebook.readthedocs.io/en/stable/):

   ```bash
   jupyter notebook problems.ipynb
   ```

4. In Jupyter, select **Kernel → Restart & Run All** to run every cell in order.

### Running in GitHub Codespaces

As an alternative to a local setup, open this repository on GitHub, select **Code → Codespaces → Create codespace on main**, then run step 2 in the Codespace terminal and open `problems.ipynb`. See the [GitHub Codespaces documentation](https://docs.github.com/en/codespaces/overview) for more detail.

## Tools and References

- [FIPS 180-4: Secure Hash Standard](https://doi.org/10.6028/NIST.FIPS.180-4): the official definition of SHA-256, which every problem is based on.
- [NIST example values](https://csrc.nist.gov/projects/cryptographic-standards-and-guidelines/example-values): worked SHA-256 examples with intermediate values, used to check results.
- [NumPy](https://numpy.org/doc/stable/): provides the fixed-width `uint32` integers used to represent 32-bit words.
- [NumPy data types](https://numpy.org/doc/stable/user/basics.types.html): explains `uint32` and how fixed-width integers overflow.
- [NumPy bit-wise operations](https://numpy.org/doc/stable/reference/routines.bitwise.html): how `&`, `^`, `~`, `>>` and `<<` work on `uint32` values.
- [NumPy byte order](https://numpy.org/doc/stable/user/basics.byteswapping.html): explains the `>` and `<` dtype prefixes used to read big-endian words.
- [`numpy.frombuffer`](https://numpy.org/doc/stable/reference/generated/numpy.frombuffer.html): turns raw bytes into an array of words.
- [`numpy.reshape`](https://numpy.org/doc/stable/reference/generated/numpy.reshape.html): used to split a long message into rows of 16 words, one per block.
- [`numpy.cbrt`](https://numpy.org/doc/stable/reference/generated/numpy.cbrt.html): calculates the cube roots used to generate the round constants.
- [`numpy.errstate`](https://numpy.org/doc/stable/reference/generated/numpy.errstate.html): turns off overflow warnings during the 32-bit additions in the compression function.
- [Python `hashlib`](https://docs.python.org/3/library/hashlib.html): Python's built-in SHA-256, used to test this implementation.
- [Python `bytes`](https://docs.python.org/3/library/stdtypes.html#bytes-objects): the type used for input messages.
- [Python `int.to_bytes` / `int.from_bytes`](https://docs.python.org/3/library/stdtypes.html#int.to_bytes): convert between integers and big-endian bytes.
- [Jupyter Notebook](https://jupyter.org/): the environment used to run `problems.ipynb`.
- [PEP 8](https://peps.python.org/pep-0008/): the Python style guide followed in the notebook.
- [numpydoc Style Guide](https://numpydoc.readthedocs.io/en/latest/format.html): the docstring format used for the functions.
- [Danny Cohen, *On Holy Wars and a Plea for Peace* (1980)](https://www.rfc-editor.org/ien/ien137.txt): the paper that introduced the terms big-endian and little-endian.


## Author

Nusrath