# 🔐 Python Password Generator

A simple password generator written in Python. This is a beginner-friendly project that demonstrates user input, loops, and random character selection.

## ✨ Features
- Choose password length.
- Option to include digits (0-9).
- Option to include symbols (!@#$%^&*).
- Uses `string.ascii_letters` for lowercase and uppercase letters.

## 🚀 How to Run
1. Make sure you have Python installed.
2. Clone this repository:
   ```bash
   git clone https://github.com/TheBullet-cell/python-password-generator.git

   ```
   to run the script:
   python password_generator.py

   
💻 Code
```python
import random
import string

print("=== Simple Password Generator ===\n")

# Get password length
length = int(input("Enter password length: "))

# Ask about digits and symbols
use_digits = input("Include digits? (y/n): ").lower() == 'y'
use_symbols = input("Include symbols? (y/n): ").lower() == 'y'

# Build the character pool
pool = string.ascii_letters

if use_digits:
    pool += string.digits
if use_symbols:
    pool += string.punctuation

# Generate password
password = ""
for i in range(length):
    password += random.choice(pool)

# Show result
print("\nYour password is:", password)
```
🎥 **Watch the full tutorial on YouTube:** 
https://www.youtube.com/@ZeroBulletSecurity


   
