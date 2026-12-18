# Computational-theory
This repository contains my Computational Theory assessment. The assessment focuses on understanding and implementing the SHA-256 hashing algorithm using Python.

The main work is completed in a Jupyter Notebook called `problems.ipynb`. It contains explanations, Python code and examples for assessment problems.

# Requirements
To run this project, you will need:

- [Python 3](https://www.python.org/)
- [Jupyter Notebook](https://jupyter.org/)
- [NumPy](https://numpy.org/)

The required Python packages are listed in `requirements.txt`.

# How to Run

1. Clone or download this repository.
2. Open a terminal in the project folder.
3. Install the required packages:

   ```bash
   pip install -r requirements.txt
   ```

4. Start Jupyter Notebook:

   ```bash
   jupyter notebook problems.ipynb
   ```

5. Run the notebook cells in order.

# References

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