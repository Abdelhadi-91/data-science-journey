# Mobile App Account Registration System

## Overview
This project implements a user registration validation system designed for a mobile application start-up. The system ensures that all user inputs on the sign-up form are validated and securely structured before an account is officially created. 

---

## Features & Validation Rules

The core system utilizes a set of helper functions to inspect and validate user credentials:

*   **Name Validation (`validate_name`)**: Verifies that the input is a string data type and contains more than two characters.
*   **Email Validation (`validate_email`)**: Confirms the email follows a valid format, has a username longer than one character, includes an `@` symbol, and uses an approved top-level domain[cite: 1].
*   **Allowed Domains**: `.org`, `.net`, `.edu`, `.ac`, `.uk`, and `.com`[cite: 1].
*   **Password Validation (`validate_password`)**: Ensures the password meets security strength requirements by checking that it contains at least one capital letter, at least one number (0-9), and has a total length greater than 8 characters[cite: 1].

---

## Code Architecture

The implementation includes logic to validate users collectively and safely handle input errors using custom exceptions[cite: 1].

### Core Logic

```python
from python_functions import validate_name, validate_email, validate_password, top_level_domains

def validate_user(name, email, password):
    """
    Validates name, email, and password together.
    Raises a ValueError if any validation check fails.
    """
    if not (validate_name(name) and validate_password(password) and validate_email(email)):
        raise ValueError('Invalid credentials')
    return True

def register_user(name, email, password):
    """
    Attempts to validate and register the user.
    Returns a dictionary of user data if successful, or False if validation fails.
    """
    try:
        valid = validate_user(name, email, password)
        return {"name": name, "email": email, "password": password}
    except ValueError:
        return False