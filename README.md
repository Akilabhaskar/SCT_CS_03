#  Password Strength Checker in Python

A simple Python script to evaluate the *strength of a password* based on common security rules.  
This tool helps users understand whether their password is *Weak, Moderate, or Strong*, and provides actionable suggestions to improve it.

---

## Features
- Checks password length (minimum 8 characters)
- Validates presence of:
  - Uppercase letters
  - Lowercase letters
  - Numbers
  - Special characters
- Returns a *strength rating*: Weak, Moderate, or Strong
- Provides *feedback and suggestions* for improvement

---

## How It Works
The script assigns points for each security criterion:
- ✅ Length ≥ 8 characters
- ✅ At least one uppercase letter
- ✅ At least one lowercase letter
- ✅ At least one digit
- ✅ At least one special character

The total score determines the password strength:
- *5 points → Strong*
- *3–4 points → Moderate*
- *0–2 points → Weak*

---
