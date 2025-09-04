# CS50x Week 1: Cash (Less Comfortable)

This project is part of **Harvard's CS50x: Introduction to Computer Science** course.  
The **Cash problem** asks us to write a program that determines the minimum number of coins needed to give a user change.  

---

## 🚀 Project Description

The program takes a dollar amount (e.g., `0.41`) as input and returns the minimum number of U.S. coins (quarters, dimes, nickels, and pennies) required to make that change.  

This is the **less comfortable version**, implemented in **C**, using basic loops and conditionals.  

---

## 🛠️ Implementation Details

- Written in **C**.  
- Uses CS50’s `get_float()` to prompt the user for input.  
- Handles user input robustly (reprompting if negative).  
- Calculates the minimum number of coins using a **greedy algorithm**:
  - Prioritize the largest coin values first (quarters → dimes → nickels → pennies).  

---

## 📂 Files in This Repository

- `cash.c` → Main program source code.  
- `README.md` → This file (project documentation).  

---

## ✅ Example Usage

```bash
$ ./cash
Change owed: 0.41
4
