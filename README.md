Invoice Generator (Python Project)

Project Description

The Invoice Generator is a simple Python program that creates invoices using user input. It collects customer details and item information, calculates the total amount, and displays a formatted invoice in the console.

---

Features

- Takes customer name and date as input
- Accepts multiple items (name, quantity, price)
- Calculates total amount automatically
- Displays a neatly formatted invoice
- Easy to use and beginner-friendly

---

Technologies Used

- Python (Core Concepts)

---

How It Works

1. User enters customer details
2. User specifies number of items
3. For each item:
   - Item name
   - Quantity
   - Price
4. Program calculates:
   - Amount for each item
   - Total bill amount
5. Final invoice is displayed in the console

---

How to Run

1. Make sure Python is installed
2. Save the file as "invoice.py"
3. Run the program:

python invoice.py

---

Sample Input / Output

Input:

- Customer Name: Ravi
- Date: 21-04-2026
- Items:
  - Pen (2 × 10)
  - Book (1 × 50)

Output:

========== INVOICE ==========
Customer: Ravi
Date: 21-04-2026
Item    Qty     Price   Amount
Pen     2       10      20
Book    1       50      50
Total Amount: 70

---

Project Structure

invoice-generator/
│── invoice.py
│── README.md

---

Learning Outcomes

- Understanding user input in Python
- Working with loops and lists
- Performing calculations
- Formatting output
- Basic problem-solving skills

---

Limitations

- No GST or discount calculation
- No file saving feature
- Console-based only (no GUI)

---

Future Enhancements

- Add GST and discount calculation
- Save invoice to file (text/PDF)
- Create GUI using Tkinter
- Add error handling

---

Author

Your Name

---

Conclusion

This project demonstrates a basic real-world application of Python for generating invoices and helps beginners understand core programming concepts effectively.
