# Computational-theory
This repository contains my Computational Theory assessment. The assessment focuses on understanding and implementing the SHA-256 hashing algorithm using Python.

The main work is completed in a Jupyter Notebook called `problems.ipynb`. It contains explanations, Python code and examples for assessment problems.

The final implementation combines the work from the previous problems to calculate the SHA-256 digest of a message.

## Contents
- `problems.ipynb` - The main notebook containing the assessment problems, explanations, implementations, testing and references.
- `requirements.txt` - List of Python packages required to run the notebook.
- `.gitignore` - Prevents unnecessary files, such as virtual environment files from being tracked by Git.
- `AGENTS.md` - Instructions and guidelines for AI coding assistants working with this repository.
- `README.md` - An overview of the project and instructions for running the notebook. Also includes references.

## Requirements
To run this project, you will need:

- [Python 3](https://www.python.org/)
- [Jupyter Notebook](https://jupyter.org/) or [Visual Studio Code](https://code.visualstudio.com/) with the Python and Jupyter extensions
- [NumPy](https://numpy.org/)

This project was developed and tested using:

- Python 3.13.0
- NumPy 2.5.4
- Visual Studio Code with the Jupyter extension

The required Python packages are listed in `requirements.txt`.

## How to Run

1. Clone or download this repository.
2. Open a terminal in the project folder.
3. Install the required packages:

   ```bash
   pip install -r requirements.txt
   ```

4. Open `problems.ipynb` using one of the following options:

   **Jupyter Notebook:**

   ```bash
   jupyter notebook problems.ipynb
   ```

   **Visual Studio Code:**

   Open the project folder in VS Code, open `problems.ipynb` and select the appropriate Python kernel.

5. Run the notebook cells from top to bottom to execute implementations and tests.

## Implementation

The SHA-256 algorithm was implemented gradually across six assessment problems, following the NIST FIPS 180-4 Secure Hash Standard.

The problems progressively introduce the individual components of SHA-256, starting with data representation and bitwise operations, followed by constant generation, message padding, parsing and the compression function. These components are then combined to produce the final SHA-256 implementation.

The final implementation was tested against Python's `hashlib.sha256` using empty messages, ASCII and non-ASCII strings, messages near padding boundaries and longer messages.

## References

- [NIST FIPS 180-4: Secure Hash Standard](https://doi.org/10.6028/NIST.FIPS.180-4): the standard that defines SHA-256.
- [NIST: SHA-256 Examples](https://csrc.nist.gov/CSRC/media/Projects/Cryptographic-Standards-and-Guidelines/documents/examples/SHA256.pdf): used to verify single-block and multi-block compression results.
- [Cryptography Stack Exchange: SHA-256 Message Schedule Examples](https://crypto.stackexchange.com/questions/68995/sha256-message-schedule-examples): used to check selected message schedule words for `abc`.
- [Python documentation](https://docs.python.org/3/): used for built-in types such as `bytes`.
- [NumPy documentation](https://numpy.org/doc/stable/): used for `np.uint32` and array operations.
- [NumPy documentation: Data Types](https://numpy.org/doc/stable/user/basics.types.html): used to understand fixed-width unsigned integers such as `np.uint32`.
- [NumPy documentation: numpy.frombuffer](https://numpy.org/doc/stable/reference/generated/numpy.frombuffer.html): used to interpret message blocks as 32-bit unsigned integers in big-endian byte order.
- [NumPy documentation: numpy.zeros](https://numpy.org/doc/stable/reference/generated/numpy.zeros.html): used to initialise the 64-word message schedule array.
- [NumPy documentation: numpy.array_equal](https://numpy.org/doc/stable/reference/generated/numpy.array_equal.html): used to compare calculated values with expected values during testing.
- [Python documentation: hashlib](https://docs.python.org/3/library/hashlib.html): used to verify the results of the completed SHA-256 implementation.
- [Python documentation: Format Specification Mini-Language](https://docs.python.org/3/library/string.html#format-specification-mini-language): explains the hexadecimal formatting used to produce the final 64-character digest.