"""
=====================================================
Smart Business Accounting & Management System
=====================================================
"""

import os
import datetime

USERNAME = "Arjun"
PASSWORD = "1234"

CGST = 9
SGST = 9


# ---------------------------------------------
# Login
# ---------------------------------------------

def login():
    count = 0
    while count < 3:
        usern = input("Enter Username: ")
        passn = input("Enter Password: ")
        if usern == USERNAME and passn == PASSWORD:
            print("Login Successful! Welcome", usern)
            return True
        else:
            print("Wrong Username or Password")
            count += 1
    print("Too many failed attempts. Exiting...")
    return False


# ---------------------------------------------
# Product Functions
# ---------------------------------------------

def add_product():
    print("\n--- Add Product ---")
    code = input("Enter Code: ")
    name = input("Enter Product Name: ")
    price = float(input("Enter Product Price: "))
    quantity = int(input("Enter Product Quantity: "))

    with open("products.txt", "a") as f:
        f.write(f"{code},{name},{price},{quantity}\n")
    print("Product Added Successfully!")


def view_product():
    print("\n--- View Products ---")
    if not os.path.exists("products.txt"):
        print("No Products Available.")
        return

    with open("products.txt", "r") as f:
        lines = f.readlines()

    if len(lines) == 0:
        print("No Products Available.")
    else:
        print(f"{'Code':<10} {'Name':<20} {'Price':>10} {'Stock':>8}")
        print("-" * 50)
        for line in lines:
            parts = line.strip().split(",")
            if len(parts) == 4:
                print(f"{parts[0]:<10} {parts[1]:<20} {parts[2]:>10} {parts[3]:>8}")


def get_products():
    products = []
    if os.path.exists("products.txt"):
        with open("products.txt", "r") as f:
            for line in f:
                parts = line.strip().split(",")
                if len(parts) == 4:
                    products.append(parts)
    return products


def update_products(code, sold_qty):
    products = get_products()
    with open("products.txt", "w") as f:
        for p in products:
            if p[0] == code:
                new_stock = int(p[3]) - int(sold_qty)
                f.write(f"{p[0]},{p[1]},{p[2]},{new_stock}\n")
            else:
                f.write(f"{p[0]},{p[1]},{p[2]},{p[3]}\n")


# ---------------------------------------------
# Invoice / Billing Functions
# ---------------------------------------------

def generate_invoices():
    print("\n--- Generate Invoice ---")

    products = get_products()
    if len(products) == 0:
        print("No Products Available. Please add products first.")
        return

    customer_name = input("Enter Customer Name: ")
    customer_contact = input("Enter Customer Contact: ")

    date = datetime.date.today()
    invoice_number = "BILL" + datetime.datetime.now().strftime("%d%m%Y%H%M%S")

    items = []
    total_amount = 0.0

    while True:
        products = get_products()
        code = input("Enter Product Code (or 'done' to finish): ").strip()
        if code.lower() == "done":
            break

        found = False
        for p in products:
            if p[0] == code:
                found = True
                print(f"Product: {p[1]}  |  Price: Rs.{p[2]}  |  Stock: {p[3]}")
                qty = int(input("Enter Quantity: "))

                if qty > int(p[3]):
                    print(f"Insufficient Stock. Available: {p[3]}")
                    break

                subtotal = qty * float(p[2])
                total_amount += subtotal
                items.append([p[0], p[1], qty, p[2], subtotal])
                update_products(code, qty)
                print(f"Item added. Subtotal: Rs.{subtotal:.2f}")
                break

        if not found:
            print("Product Code Not Found. Please try again.")

    if len(items) == 0:
        print("No items added. Invoice Generation Cancelled.")
        input("Press Enter to continue...")
        return

    cgst_amount = round(total_amount * CGST / 100, 2)
    sgst_amount = round(total_amount * SGST / 100, 2)
    grand_total = round(total_amount + cgst_amount + sgst_amount, 2)

    print("\n" + "=" * 50)
    print("         Smart Business - Invoice")
    print("=" * 50)
    print(f"Invoice No : {invoice_number}")
    print(f"Date       : {date}")
    print(f"Customer   : {customer_name}")
    print(f"Contact    : {customer_contact}")
    print("-" * 50)
    print(f"{'Code':<8} {'Item':<18} {'Qty':>5} {'Price':>8} {'Subtotal':>10}")
    print("-" * 50)
    for item in items:
        print(f"{item[0]:<8} {item[1][:18]:<18} {item[2]:>5} {item[3]:>8} {item[4]:>10.2f}")
    print("-" * 50)
    print(f"{'Taxable Amount':>38} : Rs. {total_amount:.2f}")
    print(f"{'CGST @ ' + str(CGST) + '%':>38} : Rs. {cgst_amount:.2f}")
    print(f"{'SGST @ ' + str(SGST) + '%':>38} : Rs. {sgst_amount:.2f}")
    print("-" * 50)
    print(f"{'GRAND TOTAL':>38} : Rs. {grand_total:.2f}")
    print("=" * 50)

    with open("invoices.txt", "a") as f:
        f.write(f"{invoice_number},{date},{customer_name},{customer_contact},"
                f"{total_amount},{cgst_amount},{sgst_amount},{grand_total}\n")

    add_to_ledger("Credit", f"Bill {invoice_number} - {customer_name}", grand_total, str(date))
    print("Invoice Generated Successfully!")
    input("Press Enter to continue...")


def view_invoices():
    print("\n--- View Invoices ---")
    if not os.path.exists("invoices.txt"):
        print("No Invoices Found.")
        input("Press Enter to continue...")
        return

    with open("invoices.txt", "r") as f:
        lines = f.readlines()

    if len(lines) == 0:
        print("No Invoices Found.")
    else:
        print(f"{'Bill No':<22} {'Date':<12} {'Customer':<20} {'Total':>10}")
        print("-" * 68)
        for line in lines:
            data = line.strip().split(",")
            if len(data) >= 8:
                print(f"{data[0]:<22} {data[1]:<12} {data[2]:<20} Rs.{data[7]:>8}")

    input("Press Enter to continue...")


# ---------------------------------------------
# Ledger Functions
# ---------------------------------------------

def add_to_ledger(entry_type, description, amount, date=None):
    if date is None:
        date = str(datetime.date.today())

    balance = calculate_balance()

    if entry_type == "Credit":
        balance = round(balance + float(amount), 2)
    else:
        balance = round(balance - float(amount), 2)

    with open("ledger.txt", "a") as f:
        f.write(f"{date},{entry_type},{description},{amount},{balance}\n")


def calculate_balance():
    balance = 0.0
    if os.path.exists("ledger.txt"):
        with open("ledger.txt", "r") as f:
            lines = f.readlines()
        for line in lines:
            parts = line.strip().split(",")
            if len(parts) >= 5:
                try:
                    amt = float(parts[3])
                    if parts[1].strip() == "Credit":
                        balance += amt
                    elif parts[1].strip() == "Debit":
                        balance -= amt
                except ValueError:
                    pass
    return round(balance, 2)


def add_ledger_entry():
    print("\n--- Add Ledger Entry ---")
    print("1. Debit")
    print("2. Credit")
    ch = input("Choose (1 or 2): ").strip()

    if ch == "1":
        etype = "Debit"
    elif ch == "2":
        etype = "Credit"
    else:
        print("Invalid choice.")
        return

    desc = input("Enter Description: ")
    amt = float(input("Enter Amount: "))
    date = input("Enter Date (YYYY-MM-DD) or press Enter for today: ").strip()
    if date == "":
        date = str(datetime.date.today())

    add_to_ledger(etype, desc, amt, date)
    print("Entry added successfully!")
    input("Press Enter to continue...")


def view_ledger():
    print("\n--- View Ledger ---")
    if not os.path.exists("ledger.txt"):
        print("No Ledger Found.")
        input("Press Enter to continue...")
        return

    with open("ledger.txt", "r") as f:
        lines = f.readlines()

    print(f"{'Date':<12} {'Type':<8} {'Description':<30} {'Amount':>10} {'Balance':>10}")
    print("-" * 75)
    for line in lines:
        parts = line.strip().split(",")
        if len(parts) >= 5:
            print(f"{parts[0]:<12} {parts[1]:<8} {parts[2]:<30} {parts[3]:>10} {parts[4]:>10}")

    bal = calculate_balance()
    print("-" * 75)
    print(f"Current Balance: Rs. {bal:.2f}")
    input("\nPress Enter to continue...")


# ---------------------------------------------
# Financial Report Functions
# ---------------------------------------------

def view_financial_summary():
    print("\n--- Financial Summary Report ---")

    if not os.path.exists("ledger.txt"):
        print("No data found.")
        input("Press Enter to continue...")
        return

    total_income = 0.0
    total_expense = 0.0

    with open("ledger.txt", "r") as f:
        lines = f.readlines()

    for line in lines:
        parts = line.strip().split(",")
        if len(parts) >= 4:
            try:
                amt = float(parts[3])
                if parts[1].strip() == "Credit":
                    total_income += amt
                elif parts[1].strip() == "Debit":
                    total_expense += amt
            except ValueError:
                pass

    profit_loss = total_income - total_expense

    print(f"\nTotal Income  (Credits) : Rs. {round(total_income, 2):.2f}")
    print(f"Total Expense (Debits)  : Rs. {round(total_expense, 2):.2f}")
    print("-" * 45)
    if profit_loss >= 0:
        print(f"Net Profit              : Rs. {round(profit_loss, 2):.2f}")
    else:
        print(f"Net Loss                : Rs. {round(abs(profit_loss), 2):.2f}")

    if os.path.exists("invoices.txt"):
        with open("invoices.txt", "r") as f2:
            bills = f2.readlines()

        total_bills = len(bills)
        total_sales = total_cgst = total_sgst = 0.0

        for b in bills:
            bdata = b.strip().split(",")
            if len(bdata) >= 8:
                try:
                    total_sales += float(bdata[7])
                    total_cgst  += float(bdata[5])
                    total_sgst  += float(bdata[6])
                except ValueError:
                    pass

        print("\n--- Sales Summary ---")
        print(f"Total Bills Generated : {total_bills}")
        print(f"Total Sales           : Rs. {round(total_sales, 2):.2f}")
        print(f"Total CGST Collected  : Rs. {round(total_cgst, 2):.2f}")
        print(f"Total SGST Collected  : Rs. {round(total_sgst, 2):.2f}")

    input("\nPress Enter to continue...")


def balance_sheet():
    print("\n--- Balance Sheet ---")
    today = str(datetime.date.today())
    filename = "balance_sheet_" + today + ".txt"

    total_income = 0.0
    total_expense = 0.0
    ledger_lines = []

    if os.path.exists("ledger.txt"):
        with open("ledger.txt", "r") as f:
            ledger_lines = f.readlines()

        for line in ledger_lines:
            parts = line.strip().split(",")
            if len(parts) >= 4:
                try:
                    amt = float(parts[3])
                    if parts[1].strip() == "Credit":
                        total_income += amt
                    elif parts[1].strip() == "Debit":
                        total_expense += amt
                except ValueError:
                    pass

    profit_loss = total_income - total_expense

    with open(filename, "w") as rfile:
        rfile.write("=" * 45 + "\n")
        rfile.write("   Smart Business Accounting - Balance Sheet\n")
        rfile.write(f"   Generated on: {today}\n")
        rfile.write("=" * 45 + "\n\n")
        rfile.write(f"Total Income   : Rs. {round(total_income, 2):.2f}\n")
        rfile.write(f"Total Expenses : Rs. {round(total_expense, 2):.2f}\n")
        rfile.write("-" * 45 + "\n")
        if profit_loss >= 0:
            rfile.write(f"Net Profit     : Rs. {round(profit_loss, 2):.2f}\n")
        else:
            rfile.write(f"Net Loss       : Rs. {round(abs(profit_loss), 2):.2f}\n")

        rfile.write("\n\nLedger Entries:\n")
        rfile.write("-" * 45 + "\n")
        for line in ledger_lines:
            parts = line.strip().split(",")
            if len(parts) >= 5:
                rfile.write(f"{parts[0]}  {parts[1]}  {parts[2]}  Rs.{parts[3]}  Balance: Rs.{parts[4]}\n")

    print(f"Balance Sheet saved as: {filename}")
    input("Press Enter to continue...")


# ---------------------------------------------
# Menu Functions
# ---------------------------------------------

def billing_menu():
    while True:
        print("\n========== Billing & GST Management ==========")
        print("1. Add Product")
        print("2. View Products")
        print("3. Generate Invoice")
        print("4. View Invoices")
        print("5. Back to Main Menu")
        print("-" * 45)
        choice = input("Enter your choice: ").strip()
        if choice == "1":
            add_product()
        elif choice == "2":
            view_product()
        elif choice == "3":
            generate_invoices()
        elif choice == "4":
            view_invoices()
        elif choice == "5":
            return          
        else:
            print("Invalid Choice. Please try again.")


def ledger_menu():
    while True:
        print("\n========== Ledger Management ==========")
        print("1. Add Ledger Entry")
        print("2. View Ledger")
        print("3. Back to Main Menu")
        print("-" * 45)
        choice = input("Enter your choice: ").strip()
        if choice == "1":
            add_ledger_entry()
        elif choice == "2":
            view_ledger()
        elif choice == "3":
            return          
        else:
            print("Invalid Choice. Please try again.")


def financial_reports_menu():
    while True:
        print("\n========== Financial Reports ==========")
        print("1. View Financial Summary")
        print("2. Balance Sheet")
        print("3. Back to Main Menu")
        print("-" * 45)
        choice = input("Enter your choice: ").strip()
        if choice == "1":
            view_financial_summary()
        elif choice == "2":
            balance_sheet()
        elif choice == "3":
            return          
            print("Invalid Choice. Please try again.")


def main_menu():
    while True:
        print("\n=============================================")
        print("  Smart Business Accounting & Management")
        print("=============================================")
        print("1. Billing and GST Management")
        print("2. Ledger Management")
        print("3. Financial Reports")
        print("4. Exit")
        print("-" * 45)
        choice = input("Enter your choice: ").strip()
        if choice == "1":
            billing_menu()
        elif choice == "2":
            ledger_menu()
        elif choice == "3":
            financial_reports_menu()
        elif choice == "4":
            print("Exiting... Thank you for using the system!")
            break           
        else:
            print("Invalid Choice. Please try again.")




if login():
    main_menu()
