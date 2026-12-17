
# PYTHON PRACTICAL EXERCISES – GST

**Module:** Python Programming Fundamentals    
**Objective:** Apply Python programming to practical business taxation, invoicing and financial reporting scenarios.

> Note: All GST rates and figures are fictional and intended for programming practice. Actual GST rules and rates vary by jurisdiction.

---

## Exercise 1 – GST Calculator


A retail business needs a simple program to calculate GST on individual products.

**Tasks:**

1. Ask the user to enter a product name.
2. Enter the product price excluding GST.
3. Enter the applicable GST rate.
4. Calculate the GST amount.
5. Calculate the final price including GST.
6. Display a formatted price breakdown.

**Formula:**

- GST Amount = Price × GST Rate / 100
- Final Price = Price + GST Amount

**Concepts:** Variables, input/output, arithmetic operators and functions.

**Expected Output:** A product price breakdown showing the original price, GST and final price.

---

## Exercise 2 – GST Invoice Generator


A company wants to generate invoices for customers purchasing multiple products.

**Tasks:**

1. Collect the customer name and invoice number.
2. Allow the user to add multiple products.
3. Record product name, quantity and unit price.
4. Calculate the total for each product.
5. Calculate the invoice subtotal.
6. Calculate GST on the subtotal using a specified rate.
7. Display the final invoice.

**Concepts:** Lists, dictionaries, loops, functions and calculations.

**Expected Output:** A formatted invoice containing customer details, product descriptions, quantities, prices, GST and the final amount.

---

## Exercise 3 – GST-Inclusive Price Calculator



A business receives product prices that already include GST but needs to identify the original selling price and tax component.

**Tasks:**

1. Ask the user to enter the GST-inclusive price.
2. Ask for the applicable GST rate.
3. Calculate the original price excluding GST.
4. Calculate the GST component.
5. Display the complete breakdown.

**Formula:**

- Original Price = Inclusive Price / (1 + GST Rate / 100)
- GST Component = Inclusive Price − Original Price

**Concepts:** Arithmetic operators, functions, input validation and formatting.

**Expected Output:** A breakdown showing the GST-inclusive price, original price and GST component.

---

## Exercise 4 – GST Transaction Reconciliation



An accounting department wants to compare GST collected from sales against GST paid on eligible business purchases.

**Tasks:**

1. Create a list of business sales transactions.
2. Create a separate list of eligible purchase transactions.
3. Store the transaction description and GST amount.
4. Calculate total GST collected on sales.
5. Calculate total eligible GST paid on purchases.
6. Calculate the difference between the two amounts.
7. Display a reconciliation summary.

**Formula:**

Net GST Payable = Output GST − Eligible Input GST

**Concepts:** Lists, dictionaries, loops, functions and arithmetic calculations.

**Expected Output:** A reconciliation report showing:
- Total output GST.
- Total eligible input GST.
- Net GST payable or excess input GST.

*Note: Actual input tax credit eligibility depends on applicable tax legislation and supporting documentation.*

---

## Exercise 5 – Automated GST Financial Report



A company processes multiple transactions and wants to automatically generate a monthly GST summary.

**Tasks:**

1. Read transaction records from a JSON file.
2. Extract transaction dates, descriptions, amounts and GST rates.
3. Calculate GST for each transaction.
4. Group transactions by GST rate.
5. Calculate total sales excluding GST.
6. Calculate total GST collected.
7. Generate a monthly summary report.
8. Save the report to a text file.

**Concepts:** File handling, JSON, dictionaries, loops, functions and data processing.

**Expected Output:** An automatically generated GST report showing transaction summaries and GST totals by rate.

---

# Submission Requirements

For each exercise, submit:

1. Python source code.
2. Screenshots of the program running.
3. Sample inputs and outputs.
4. A short explanation of the implementation.
5. Challenges encountered and lessons learned.

## Technical Guidelines

- Use meaningful variable and function names.
- Break programs into reusable functions.
- Use `decimal.Decimal` for financial calculations.
- Apply appropriate input validation.
- Handle errors using exception handling.
- Store and manage data using appropriate Python data structures.
- Upload completed exercises to GitHub.
- Can create your own sample dataset for the exercise.
