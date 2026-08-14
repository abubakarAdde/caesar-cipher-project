# Caesar Cipher Project

A command-line tool that encodes and decodes messages using the Caesar cipher, built in Python.

## What it does

- Encodes or decodes a message based on a shift number you choose
- Wraps around the alphabet, so shifting past `z` loops back to `a`
- Leaves spaces, punctuation, and numbers untouched
- Lets you keep encoding/decoding more messages without restarting the program

## How it works

Each letter is shifted forward or backward through the alphabet by the number of places you choose. For decoding, the shift is simply reversed (multiplied by -1) before the same logic runs.

```python
def caesar(original_text, shift_amount, encode_or_decode):
    if encode_or_decode == "decode":
        shift_amount *= -1
    ...
```

## Running it
​```
python main.py
​```
You'll be asked whether you want to encode or decode...
