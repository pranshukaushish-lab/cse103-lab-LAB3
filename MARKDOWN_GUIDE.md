# Markdown Syntax Guide

## 1. Headings

# Heading 1
## Heading 2
### Heading 3

## 2. Text Formatting

**Bold text**

*Italic text*

~~Strikethrough text~~

## 3. Unordered List

- Item A
- Item B
  - Nested item B1

## 4. Ordered List

1. First step
2. Second step

## 5. Inline Code

`print("Hello")`

## 6. Fenced Code Block

```python
def greet(name):
    return f"Hello, {name}!"

print(greet("Pranshu"))

### Step 3. Create README.md

```bash
cat > README.md << 'EOF'
# CSE103 Lab — LAB 3: GitHub Collaboration & API Interaction

![Last Commit](https://img.shields.io/github/last-commit/pranshukaushish-lab/cse103-lab-LAB3)
![Language](https://img.shields.io/badge/language-Python-blue)
![Status](https://img.shields.io/badge/status-active-brightgreen)

## Overview

This repository contains lab work for **LAB 3** of the Computer Fundamentals & Career Pathways (CSE103) course at **K.R. Mangalam University**, Gurugram.

The project demonstrates practical knowledge of Git, GitHub, version control, Python programming, and Markdown documentation.

## Repository Structure

```text
my_first_repo/
├── README.md
├── MARKDOWN_GUIDE.md
├── CHANGELOG.md
├── main.py
└── .gitignore
git clone https://github.com/pranshukaushish-lab/cse103-lab-LAB3.git
cd cse103-lab-LAB3

### Step 4. Check the files

```bash
ls -la
cat MARKDOWN_GUIDE.md
