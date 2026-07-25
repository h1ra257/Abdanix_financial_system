# Abdanix_financial_system
"""
Financial Record Management System
Week 2 - Task 2: Data Structures and File Handling in Python

This program lets a user manage financial transactions using a
console menu. Data is stored as a list of dictionaries and saved
to a JSON file so it persists even after the program closes.
"""

import json
import os

DATA_FILE = "transactions.json"

# STEP 1: FILE HANDLING (Load / Save)

def load_data():
    """Load transactions from the JSON file into a list of dictionaries."""
    if not os.path.exists(DATA_FILE):
        return []
    try:
        with open(DATA_FILE, "r") as file:
            content = file.read().strip()
            if not content:
                return []
            return json.loads(content)
    except (json.JSONDecodeError, IOError):
        print("Warning: Data file was unreadable. Starting with an empty list.")
        return []


def save_data(transactions):
    """Save the list of transaction dictionaries back to the JSON file."""
    with open(DATA_FILE, "w") as file:
        json.dump(transactions, file, indent=4)



# STEP 2 & 3: DATA STRUCTURE and ADDING A TRANSACTION


def generate_id(transactions):
    """Generate a unique transaction ID (1, 2, 3, ... even after deletions)."""
    if not transactions:
        return 1
    return max(t["id"] for t in transactions) + 1


def add_transaction(transactions):
    print("\n--- Add New Transaction ---")
    date = input("Enter date (DD-MM-YYYY): ").strip()
    description = input("Enter description: ").strip()

    # Valid amount: must be a positive number
    while True:
        amount_input = input("Enter amount: ").strip()
        try:
            amount = float(amount_input)
            if amount <= 0:
                print("Amount must be positive. Try again.")
                continue
            break
        except ValueError:
            print("Invalid number. Please enter a numeric amount.")

    transaction = {
        "id": generate_id(transactions),
        "date": date,
        "amount": amount,
        "description": description,
    }

    transactions.append(transaction)
    save_data(transactions)
    print(f"Transaction added successfully with ID {transaction['id']}.")

# STEP 4: VIEWING TRANSACTIONS

def view_transactions(transactions):
    print("\n--- All Transactions ---")
    if not transactions:
        print("No transactions found.")
        return

    print(f"{'ID':<5}{'Date':<15}{'Amount':<12}{'Description'}")
    print("-" * 50)
    for t in transactions:
        print(f"{t['id']:<5}{t['date']:<15}{t['amount']:<12.2f}{t['description']}")

# STEP 5: SEARCHING TRANSACTIONS

def search_transaction(transactions):
    print("\n--- Search Transaction ---")
    print("1. Search by Amount")
    print("2. Search by Description")
    print("3. Search by Date")
    choice = input("Choose an option (1-3): ").strip()

    results = []

    if choice == "1":
        try:
            amount = float(input("Enter amount to search: ").strip())
            results = [t for t in transactions if t["amount"] == amount]
        except ValueError:
            print("Invalid amount entered.")
            return

    elif choice == "2":
        keyword = input("Enter description keyword: ").strip().lower()
        results = [t for t in transactions if keyword in t["description"].lower()]

    elif choice == "3":
        date = input("Enter date (DD-MM-YYYY): ").strip()
        results = [t for t in transactions if t["date"] == date]

    else:
        print("Invalid choice.")
        return

    print("\n--- Search Results ---")
    if not results:
        print("No matching transactions found.")
    else:
        print(f"{'ID':<5}{'Date':<15}{'Amount':<12}{'Description'}")
        print("-" * 50)
        for t in results:
            print(f"{t['id']:<5}{t['date']:<15}{t['amount']:<12.2f}{t['description']}")


# STEP 6: UPDATING A TRANSACTION

def find_transaction_by_id(transactions, trans_id):
    for t in transactions:
        if t["id"] == trans_id:
            return t
    return None


def update_transaction(transactions):
    print("\n--- Update Transaction ---")
    try:
        trans_id = int(input("Enter the Transaction ID to update: ").strip())
    except ValueError:
        print("Invalid ID.")
        return

    transaction = find_transaction_by_id(transactions, trans_id)
    if not transaction:
        print("Transaction not found.")
        return

    print("Leave a field blank to keep it unchanged.")
    new_date = input(f"New date [{transaction['date']}]: ").strip()
    new_desc = input(f"New description [{transaction['description']}]: ").strip()
    new_amount = input(f"New amount [{transaction['amount']}]: ").strip()

    if new_date:
        transaction["date"] = new_date
    if new_desc:
        transaction["description"] = new_desc
    if new_amount:
        try:
            amount = float(new_amount)
            if amount <= 0:
                print("Amount must be positive. Update to amount skipped.")
            else:
                transaction["amount"] = amount
        except ValueError:
            print("Invalid amount. Update to amount skipped.")

    save_data(transactions)
    print("Transaction updated successfully.")

# STEP 7: DELETING A TRANSACTION

def delete_transaction(transactions):
    print("\n--- Delete Transaction ---")
    try:
        trans_id = int(input("Enter the Transaction ID to delete: ").strip())
    except ValueError:
        print("Invalid ID.")
        return

    transaction = find_transaction_by_id(transactions, trans_id)
    if not transaction:
        print("Transaction not found.")
        return

    print(f"Transaction found: {transaction}")
    confirm = input("Are you sure you want to delete this? (y/n): ").strip().lower()
    if confirm == "y":
        transactions.remove(transaction)
        save_data(transactions)
        print("Transaction deleted successfully.")
    else:
        print("Deletion cancelled.")

# STEP 8: MENU SYSTEM

def show_menu():
    print("\n===== FINANCIAL RECORD MANAGEMENT SYSTEM =====")
    print("1. Add Transaction")
    print("2. View Transactions")
    print("3. Search Transaction")
    print("4. Update Transaction")
    print("5. Delete Transaction")
    print("6. Exit")


def main():
    transactions = load_data()  # Load existing data when program starts

    while True:
        show_menu()
        choice = input("Enter your choice (1-6): ").strip()

        if choice == "1":
            add_transaction(transactions)
        elif choice == "2":
            view_transactions(transactions)
        elif choice == "3":
            search_transaction(transactions)
        elif choice == "4":
            update_transaction(transactions)
        elif choice == "5":
            delete_transaction(transactions)
        elif choice == "6":
            print("Data saved. Goodbye!")
            break
        else:
            print("Invalid choice. Please select between 1 and 6.")


if __name__ == "__main__":
    main()
