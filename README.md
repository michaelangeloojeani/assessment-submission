
#  Assessment Submission for Computational Theory

## Overview

This repository contains my implementation of the SHA-256 (Secure Hash Algorithm 256-bit) hashing algorithm using Python and NumPy.

The assessment is divided into six problems, covering the different stages of SHA-256, from binary representation to the complete hashing algorithm.

The implementation follows the NIST Secure Hash Standard (FIPS 180-4).

## Technologies Used

- Python
- NumPy
- Jupyter Notebook
- Git and GitHub
- Python hashlib (for testing)

## How to Run

Install the required packages:

```bash
pip install numpy jupyter
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open the assessment notebook and run all cells in order.

## Assessment Problems

### Problem 1: Data Representation

This problem explores how data is represented in SHA-256, including:

- 32-bit unsigned integers.
- NumPy arrays.
- Byte objects.
- 512-bit message blocks.
- 256-bit hash values.
- Big-endian byte ordering.

#### References

- Lecturer's `binary-representations.ipynb` - Binary representations, integer sizes, hexadecimal and byte ordering.
- Lecturer's `sha512.ipynb` - Fixed-width unsigned integers and hash representations, adapted from 64-bit to 32-bit words.
- [NumPy Data Types](https://numpy.org/doc/stable/user/basics.types.html) - Representation of unsigned 32-bit integers.
- [Python Built-in Types](https://docs.python.org/3/library/stdtypes.html) - Bytes and integer representations.
- [Python struct](https://docs.python.org/3/library/struct.html) - Binary data and byte ordering.
- [NIST Secure Hash Standard, Section 2](https://doi.org/10.6028/NIST.FIPS.180-4) - SHA terminology and word representations.

### Problem 2: SHA-256 Bitwise Operations

This problem implements the Boolean and bitwise functions required by SHA-256.

Functions implemented:

- `shr()`
- `rotr()`
- `Ch()`
- `Maj()`
- `Sigma0()`
- `Sigma1()`
- `sigma0()`
- `sigma1()`

Assertion tests verify the behaviour and data types of these functions.

#### References

- Lecturer's `binary-representations.ipynb` - Bitwise AND, OR, XOR, NOT and shift operations.
- Lecturer's `sha512.ipynb` - Choose, Majority, shift, rotation and Sigma function implementations.
- [NIST Secure Hash Standard, Section 3.2](https://doi.org/10.6028/NIST.FIPS.180-4) - Operations on words.
- [NIST Secure Hash Standard, Section 4.1.2](https://doi.org/10.6028/NIST.FIPS.180-4) - SHA-256 function definitions.
- [Python Bitwise Operations](https://docs.python.org/3/library/stdtypes.html#bitwise-operations-on-integer-types) - Python bitwise operators.

### Problem 3: Generating the SHA-256 Constants

This problem generates the 64 SHA-256 round constants using the fractional parts of the cube roots of the first 64 prime numbers.

Functions and operations include:

- `isprime()`
- `primes()`
- Cube root calculations.
- Fractional part extraction.
- Conversion to unsigned 32-bit integers.
- Hexadecimal formatting.

The generated constants are compared against the values specified in the Secure Hash Standard.

#### References

- Lecturer's `prime-numbers.ipynb` - Prime number generation, including the `isprime_sqrt()` and `find_primes()` examples.
- Lecturer's `roots.ipynb` - Root calculations and numerical methods.
- Lecturer's `sha512.ipynb` - The mathematical origins and representation of SHA round constants.
- [NumPy cbrt](https://numpy.org/doc/stable/reference/generated/numpy.cbrt.html) - Cube root calculations.
- [NumPy floor](https://numpy.org/doc/stable/reference/generated/numpy.floor.html) - Extracting fractional parts.
- [NumPy array_equal](https://numpy.org/doc/stable/reference/generated/numpy.array_equal.html) - Comparing generated and expected constants.
- [NIST Secure Hash Standard, Section 4.2.2](https://doi.org/10.6028/NIST.FIPS.180-4) - SHA-256 round constants.

### Problem 4: Padding and Parsing Messages

This problem implements the `block_parse()` generator, which pads messages and produces 512-bit blocks.

Each block contains sixteen unsigned 32-bit integers.

The implementation handles:

- Appending the padding bit.
- Appending zero bits.
- Appending the original message length.
- Big-endian byte ordering.
- Messages requiring one or two final blocks.

Boundary tests verify the correctness of the padding and parsing process.

#### References

- Lecturer's `padding.ipynb` - Python generators, reading bytes, NumPy arrays and the SHA-512 `blocks()` generator.
- Lecturer's `binary-representations.ipynb` - Big-endian byte ordering.
- Lecturer's `sha512.ipynb` - Message padding principles.
- [NIST Secure Hash Standard, Sections 5.1.1 and 5.2.1](https://doi.org/10.6028/NIST.FIPS.180-4) - SHA-256 padding and parsing requirements.
- [NumPy frombuffer](https://numpy.org/doc/stable/reference/generated/numpy.frombuffer.html) - Converting byte sequences into numerical arrays.
- [Python int.to_bytes](https://docs.python.org/3/library/stdtypes.html#int.to_bytes) - Encoding the original message length.
- [Python Generators](https://docs.python.org/3/tutorial/classes.html#generators) - Generator functions and the yield keyword.

### Problem 5: The SHA-256 Compression Function

This problem implements the SHA-256 compression algorithm.

Functions and operations include:

- Generating the eight initial hash values.
- `add32()` for modular addition.
- `message_schedule()` for constructing the 64-word message schedule.
- `compress()` for performing the 64 compression rounds.
- Updating the eight working variables.
- Combining the compressed state with the previous hash state.

The compression function combines the functions and constants developed in the previous problems.

#### References

- Lecturer's `sha512.ipynb` - Overflow, message scheduling, compression rounds and hash state updates. These concepts were adapted from SHA-512 to SHA-256.
- Lecturer's `roots.ipynb` - Square root calculations for generating the initial hash values.
- Lecturer's `prime-numbers.ipynb` - Generating the first eight prime numbers.
- [NumPy sqrt](https://numpy.org/doc/stable/reference/generated/numpy.sqrt.html) - Square root calculations.
- [NumPy zeros](https://numpy.org/doc/stable/reference/generated/numpy.zeros.html) - Initialising the message schedule.
- [NIST Secure Hash Standard, Section 5.3.3](https://doi.org/10.6028/NIST.FIPS.180-4) - SHA-256 initial hash values.
- [NIST Secure Hash Standard, Section 6.2.2](https://doi.org/10.6028/NIST.FIPS.180-4) - SHA-256 compression algorithm.

### Problem 6: Complete SHA-256

This problem combines the previous implementations into a complete `sha256(msg)` function.

The function accepts a bytes object and returns a 64-character lowercase hexadecimal digest.

The implementation was tested against Python's hashlib using:

- Empty messages.
- Short ASCII strings.
- Non-ASCII UTF-8 strings.
- Messages close to padding boundaries.
- Longer messages.
- Binary data.

The tests passed when executed in the assessment notebook.

#### References

- Lecturer's `hash-functions.ipynb` - Hash functions, hashlib and hexadecimal digests.
- Lecturer's `sha512.ipynb` - Comparing a custom hash implementation against hashlib.
- Lecturer's `python.ipynb` - Python functions, loops, lists and formatted strings.
- [Python hashlib](https://docs.python.org/3/library/hashlib.html) - Reference implementation used for testing.
- [Python str.encode](https://docs.python.org/3/library/stdtypes.html#str.encode) - UTF-8 encoding of non-ASCII messages.
- [Python Format Specification](https://docs.python.org/3/library/string.html#format-specification-mini-language) - Lowercase hexadecimal formatting.
- [NIST Secure Hash Standard, Section 6.2](https://doi.org/10.6028/NIST.FIPS.180-4) - Complete SHA-256 algorithm.

## Testing

Assertion tests were included throughout the assessment to verify individual functions before combining them into the complete implementation.

Python's hashlib library was used as a reference to verify the final SHA-256 digests. It was not used to perform the hashing operations within the custom implementation.

## Learning Outcomes

Through this assessment, I explored:

- Binary and hexadecimal data representations.
- Bitwise operations and modular arithmetic.
- Prime number generation.
- Message padding and parsing.
- Python generator functions.
- Cryptographic hash algorithms.
- Software testing and verification.
- Version control using Git and GitHub.

## Use of Generative AI

ChatGPT was used as a learning and programming aid throughout this assessment.

AI assistance included:

- Explaining unfamiliar concepts and mathematical operations.
- Suggesting approaches to individual problems.
- Providing code examples and implementations.
- Explaining how SHA-256 differs from SHA-512.
- Suggesting assertion tests and boundary cases.
- Assisting with documentation and Git commit messages.

The lecturer's notebooks and the NIST Secure Hash Standard provided the technical references for the assessment.

I worked through the problems incrementally and executed the notebook to verify the results against the expected values and Python's hashlib implementation.

Some AI assistance included substantial implementation code. This is acknowledged for transparency, as the assessment guidelines emphasise independent development and understanding.

I recognise that I am responsible for understanding, reviewing and verifying the code included in my submission.

### AI and Assessment Guidance References

- [OpenAI ChatGPT](https://chatgpt.com/)
- Lecturer's `assessment-guidance.ipynb` - Referencing, explaining code and the use of generative AI.
- Lecturer's `AGENTS.md` - Guidelines for AI-assisted learning and independent development.


## Author

Michaelangelo Ojeani

Atlantic Technological University
