## Coding Standards: (Python)
## File Structure and Imports

Group imports in this order: standard library, third-party packages, local modules.

Separate each group with a blank line.

Use one import per line and avoid wildcard imports.

Example:
```python
import os
import sys


import pandas as pd
import numpy as np


from myproject.utils import clean_text

```

## Naming Convention
## Variables and functions
Use snake_case for variables and functions.
Example:
```python
user_name = "Promi"

def calculate_bmi(weight, height):
    return weight / (height ** 2)
```

## Class
Use PascalCase for class names.
Example:
```python
class PatientRecord:
    pass
```

## Constants
Use UPPER_CASE for constants.
Example:
```python
MAX_RETRIES = 3
```

## Modules / Packages
Use lowercase letters. Multiple words connected with underscores.
Example:
```python
file_utils
data_loader
network_manager
```

## Indentation and Spacing
Use 4 spaces per indentation level.
Add spaces around operators and after commas.
Do not add spaces inside parentheses or before commas.
Example:
```python
#Correct
total = price * quantity
print("Total:", total)

#Incorrect
total=price*quantity
print ( "Total:" , total )
```

## Wrapping
Limit lines to 79 characters.
Use parentheses for line continuation instead of backslashes.
Example:
```python
message = (
    "This is a long message that spans multiple lines "
    "but stays readable."
)
```

## Comments and Documentation
Inline Comments:
Use # for short explanations about logic or purpose.
Focus on why, not what.

Example:
```python
# Calculate final score after bonus
final_score = base_score + bonus
```

Docstrings:
Use triple quotes (""") for functions, classes, or modules.
Example:
```python
def multiply(a, b):
    """
    Multiply two numbers and return the result.
    """
    return a * b
```
## Error Handling
Use try/except blocks for expected errors.
Catch specific exceptions:
Example:
```python
try:
    result = 10 / x
except ZeroDivisionError:
    result = 0
```
## URL Formatting

Use lowercase and hyphens (-) in URLs.
Follow RESTful style: use nouns for resources, verbs for actions.
Example:
```python
 /users/12/profile, /auth/login
```

## Code Readability

Use clear and meaningful names.
Keep functions short and focused.
Maintain consistent spacing and indentation.
Add comments only where needed 
Example:
```python
# Good
def calculate_salary(hours_worked, rate_per_hour):
    """Calculate total salary for given hours and rate."""
    total = hours_worked * rate_per_hour
    return total

# Bad
def cs(h,r):
    return h*r
```

## Code Reusability
Avoid repeating the same logic.
Use functions, classes, and modules to reuse code.
Keep common utilities in separate files
Example:
```python
# utils.py
def calculate_discount(price, discount_rate):
    return price - (price * discount_rate)

# main.py
from utils import calculate_discount

final_price = calculate_discount(500, 0.1)
print(final_price)
```

## Testing
Always test code using pytest or unittest.
Write unit tests for small parts and integration tests for full flow.
Test both normal and edge cases.
Example:
```python
# function to test
def add(a, b):
    return a + b

# pytest test case
def test_add():
    assert add(2, 3) == 5
    assert add(-1, 1) == 0
```
## References
1. Real Python – How to Write Beautiful Python Code With PEP 8 https://realpython.com/python-pep8/
2. PEP 8 – Style Guide for Python Code https://peps.python.org/pep-0008/
3. PEP 257 – Docstring Conventions https://peps.python.org/pep-0257/



## Coding Standards: (Javascript)
## Naming Conventions
## Variable Names
Use camelCase for variables and function names.
Use descriptive names that reflect the purpose.
Example:
```javascript
let userName = "Promi";
let totalPrice = 150;
```
## Constants
Use UPPER_CASE_WITH_UNDERSCORES for constants.
Example:
```javascript
const MAX_RETRIES = 5;
const API_URL = "https://example.com/api";
```
## Function Names
Use camelCase.
Use verbs to indicate actions.
Example:
```javascript
function calculateTotal(price, tax) {
  return price + tax;
}
```
## Class Names
Use PascalCase.
Example:
```javascript
class UserProfile {
  constructor(name) {
    this.name = name;
  }
}
```
## File and Module Structure
Use lowercase filenames with hyphens (-) or camelCase.
One class or component per file.
Export only what’s needed.
Example:
```javascript
// In user-profile.js
export class UserProfile {
  // ...
}
```
## Import Formatting
Use ES6 import/export syntax.
Group imports: external libraries → internal modules.
Use one import per line.
Example:
```javascript
import fs from "fs";
import express from "express";

import { getUser } from "./utils/user";
import config from "./config";
```
## Functions
Use arrow functions for short or anonymous functions.
Use default parameters and destructuring when helpful.
Keep functions small and focused.
Example:
```javascript
const greet = (name = "Guest") => {
  console.log(`Hello, ${name}!`);
};

function sum({ a, b }) {
  return a + b;
}
```
## Indentation and Spacing
Use 2 spaces per indentation level.
Add spaces around operators and after commas.
No space before function parentheses.
Example:
```javascript
// Correct
if (isValid) {
  console.log("Valid input");
}

// Incorrect
if(isValid){
console.log("Valid input");
}
```
## Comments and Documentation
Inline Comments
Use // for short comments.
Place above the line they describe.
Example:
```javascript
// Check if user is logged in
if (user.isLoggedIn) {
  showDashboard();
}
```
Block Comments
Use /* ... */ for longer explanations.
Example:
```javascript
/*
  This function handles user authentication.
  It checks credentials and returns a token.
*/
function authenticateUser(credentials) {
  // ...
}
```
## Best Practices
Use const by default; use let only when reassignment is needed.
Avoid using var.
Use strict equality (===) instead of ==.
Avoid deeply nested code.
Prefer template literals over string concatenation.
Example:
```javascript
const message = `Welcome, ${userName}!`;
```
## References
1. Airbnb JavaScript Style Guide https://github.com/airbnb/javascript
2. Google JavaScript Style Guide https://google.github.io/styleguide/jsguide.html
3. MDN Web Docs – JavaScript Guide https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide
4. JavaScript Standard Style https://standardjs.com/
5. ESLint – JavaScript Linting Rules https://eslint.org/docs/latest/rules/

## Coding Standards: (HTML)
## File Naming
Use lowercase letters and hyphens (-) to separate words.
Describe the file clearly.
Example:
```html
index.html
about-us.html
contact.html
```
## Document Structure
Always include the full HTML structure with <!DOCTYPE html> and lang.
Example:
```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <title>Home</title>
  </head>
  <body>
    <h1>Welcome</h1>
  </body>
</html>
```

## Indentation and Spacing
Use 2 spaces for indentation.
Do not mix tabs and spaces.
Example:
```html
<ul>
  <li>Home</li>
  <li>About</li>
</ul>
```
## HTML Tag Rules
Use lowercase for tag names.
Always close tags.
Use semantic tags like <header>, <main>, <footer>.
Example:
```html
<header></header>
<main></main>
<footer></footer>
```

## Attribute Conventions
Use lowercase for attribute names.
Use double quotes for values.
Example:
```html
<img src="logo.png" alt="Site logo">
```

## Class and ID Naming
Use hyphens (-) between words.
IDs must be unique.
Example:
```html
<div id="main-content" class="page-box"></div>
```
## Comments
Add comments to mark main sections.
Example:
```html
<!-- NAVBAR START -->
<nav></nav>
<!-- NAVBAR END -->
```
## White Space
Keep one blank line between big sections.
Example:
```html
<header></header>

<main></main>
```

## Images
Always use descriptive alt text.
Example:
```html
<img src="team.jpg" alt="Our team photo">
```

## Links and Accessibility
Use meaningful text and title when needed.
Example:
```html
<a href="about.html" title="Learn more about us">About Us</a>
```

## Inline Styles and Scripts
Avoid inline CSS or JS. Link them externally.
Example:
```html
<link rel="stylesheet" href="style.css">
<script src="app.js"></script>
```
## References

1. W3C HTML5 Guidelines – https://www.w3.org/TR/html52/
2. Mozilla Developer Network (MDN) – HTML Guide – https://developer.mozilla.org/en-US/docs/Web/HTML
3. Google HTML/CSS Style Guide – https://google.github.io/styleguide/htmlcssguide.html
4. HTML Living Standard – https://html.spec.whatwg.org/multipage/
5. HTML Best Practices – https://www.w3schools.com/html/html5_best_practices.asp

## Coding Standards: (CSS)
## File Naming
Use lowercase letters.
Separate words with hyphens (-).
File names should reflect the content clearly.
Example:
```css
style.css
main-layout.css
buttons.css
```

## Structure and Organization
Start with a reset or normalize section (optional).
Group related styles together (e.g., typography, layout, components).
Use comments to separate sections.
Example:
```css
/* ===== Reset Styles ===== */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

/* ===== Typography ===== */
body {
  font-family: Arial, sans-serif;
  line-height: 1.6;
}

/* ===== Layout ===== */
.container {
  max-width: 1200px;
  margin: 0 auto;
}
```
## Indentation and Spacing
Use 2 spaces per indentation level.
Add spaces around properties and values for readability.
Include a blank line between sections or blocks.
Example:
```css
.button {
  background-color: blue;
  color: white;
  padding: 10px 20px;
}
```
## Naming Conventions
Use kebab-case (hyphens) for class names.
IDs should be unique and used sparingly.
Example:
```css
/* Correct */
.nav-bar { }
.main-content { }

/* Avoid */
.navBar { }
.mainContent { }
```
## Selectors
Prefer class selectors over IDs.
Keep selectors simple and specific.
Avoid deeply nested selectors.
Example:
```css
/* Good */
.card { }
.card-title { }

/* Bad */
body div.main div.card { }
```
## Properties Ordering (Optional Best Practice)
Common ordering:

Positioning (position, top, left, etc.)

Box model (width, height, padding, margin, border)

Typography (font, text-align, line-height)

Visual styles (background, color)

Misc (z-index, overflow)

Example:
```css
.card {
  position: relative;
  width: 300px;
  padding: 20px;
  margin: 10px auto;
  font-size: 16px;
  color: #333;
  background-color: #f4f4f4;
  z-index: 1;
}
``
## Comments
Use comments to explain sections or complex rules.
Example:
```css
/* BUTTON STYLES */
.button {
  background-color: green;
  color: white;
}
```
## Units
Use rem or em for font sizes and spacing for scalability.

Use px only for very precise fixed measurements.

Example:
```css
body {
  font-size: 1rem;
}

h1 {
  margin-bottom: 1.5rem;
}
```css
## Colors

Use hex codes or CSS variables.

Define a color palette for consistency.

Example:
```css
:root {
  --primary-color: #3498db;
  --secondary-color: #2ecc71;
}

.button {
  background-color: var(--primary-color);
  color: #fff;
}
```
## References

1. CSS Guidelines – https://cssguidelin.es/
2. W3C CSS Standards – https://www.w3.org/Style/CSS/
3. MDN CSS Guide – https://developer.mozilla.org/en-US/docs/Web/CSS
4. Google CSS Style Guide – https://google.github.io/styleguide/htmlcssguide.html
5. CSS Tricks – https://css-tricks.com/guides/