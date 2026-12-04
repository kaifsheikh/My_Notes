# What is Loop?

1. Programming language mein **loop** ka matlab hota jo kisi specific code ko (block of code) ko baar baar execute (run) karta hai jab tak aik khaas condition **true** rehti hai.

2. Loop ka basic rule hi yeh hai ke jab tak condition **True** rahegi, loop chalta rahega. Jaise hi woh condition **False** hogi, loop forn ruk jayega. Agar hum condition ko False nahi karenge, toh computer ko pata hi nahi chalega ke kab rukna hai, aur woh chalta hi chala jayega (jise infinite loop kehte hain).

3. ek hi kaam ko baar baar karna. Jab program mein koi kaam kai dafa repeat karna ho, to hum loop likhte hain.

4. **purpose**: loop ka purpose Code **ko baar-baar repeat karna without writing same code again and again**.
   - **Initialization**: Kaam kahan se shuru karna hai (e.g., ginti 1 se shuru karni hai).

   - **Condition**: Kaam kab tak chalana hai (e.g., jab tak ginti 10 tak na pahunch jaye).

   - **Increment/Decrement**: Har chakkar ke baad agay kaise barhna hai (e.g., 1 ke baad 2, phir 3 karna).

## Types of Loops in Python:

1. For loop
2. While loop

## Difference between For vs While loop:

1. `for` loop sequence (jaise list, range, string) ke har aik item par jaata hai.
2. `while` loop shart (condition) ke sahi rehne tak chalta hai.

## Example:

```py
fruits = ["apple", "banana", "cherry"]

for fruit in fruits:
    print(fruit) # appple banana cherry

# ----

for i in range(5):
    print(i) # 0 1 2 3 4

# ----

word = "Python"
for char in word:
    print(char) # P t t h o n

```

```py
matrix = [1,2,3,4,5,6,7,8,9,10] #
even_numbers = []

for num in matrix:
    if num % 2 == 0:
        even_numbers.append(num)

print(even_numbers) # [2, 4, 6, 8, 10]

# ----

matrix = [
    [1,2,3],
    [4,5,6],
    [7,8,9]
] # Nested List

for row in matrix:
    for col in row:
        print(col , end=" ") # end=" " -> means print ke baad new line ki jagah space add karo
    print()

#  1 2 3
#  4 5 6
#  7 8 9
```

---

# While Loop:

```py
count = 0
while count < 5:
    print("Count:", count)
    count += 1
```

## Complete ATM system with Functions loop and file handling:

### file name: `main.py`

```py

import json
import os
from datetime import datetime

ACCOUNT_FILE = "account.txt"
TRANSACTION_FILE = "transactions.txt"


# 1. Account file create/read karna
def load_account():

    if not os.path.exists(ACCOUNT_FILE):

        account = {
            "name": "Ali",
            "pin": "1234",
            "balance": 10000
        }

        save_account(account)

        return account

    with open(ACCOUNT_FILE, "r") as file:
        return json.load(file)


# 2. Account details save karna
def save_account(account):

    with open(ACCOUNT_FILE, "w") as file:
        json.dump(account, file, indent=4)


# 3. Transaction history save karna
def save_transaction(message):

    date = datetime.now().strftime("%Y-%m-%d %H:%M:%S")

    with open(TRANSACTION_FILE, "a") as file:
        file.write(f"{date} - {message}\n")


# 4. Login function
def login(account):

    attempts = 3

    while attempts > 0:

        pin = input("Enter your ATM PIN: ")

        if pin == account["pin"]:

            print("\nLogin Successful!")
            print("Welcome", account["name"])

            return True

        else:

            attempts -= 1

            print("Incorrect PIN!")
            print("Attempts remaining:", attempts)

    print("Your ATM session has ended.")

    return False


# 5. Balance check function
def check_balance(account):

    print("\nYour Current Balance:",
          account["balance"], "PKR")


# 6. Deposit function
def deposit(account):

    amount = int(input("Enter deposit amount: "))

    if amount <= 0:

        print("Please enter a valid amount.")

    else:

        account["balance"] += amount

        save_account(account)

        save_transaction(
            f"Deposited {amount} PKR"
        )

        print("Amount deposited successfully!")


# 7. Withdraw function
def withdraw(account):

    amount = int(input("Enter withdrawal amount: "))

    if amount <= 0:

        print("Please enter a valid amount.")

    elif amount > account["balance"]:

        print("Insufficient Balance!")

    else:

        account["balance"] -= amount

        save_account(account)

        save_transaction(
            f"Withdrawn {amount} PKR"
        )

        print("Please collect your cash.")

        print("Remaining Balance:",
              account["balance"])


# 8. Transaction history function
def show_history():

    print("\n===== TRANSACTION HISTORY =====")

    if not os.path.exists(TRANSACTION_FILE):

        print("No transaction history found.")

        return

    with open(TRANSACTION_FILE, "r") as file:

        transactions = file.readlines()

    if len(transactions) == 0:

        print("No transactions available.")

    else:

        for transaction in transactions:

            print(transaction.strip())


# 9. Main ATM function
def main():

    account = load_account()

    if not login(account):

        return

    # ATM menu loop
    while True:

        print("\n===== ATM BANKING SYSTEM =====")

        print("1. Check Balance")
        print("2. Deposit Money")
        print("3. Withdraw Money")
        print("4. Transaction History")
        print("5. Exit")

        choice = input("\nEnter your choice: ")

        if choice == "1":

            check_balance(account)

        elif choice == "2":

            deposit(account)

        elif choice == "3":

            withdraw(account)

        elif choice == "4":

            show_history()

        elif choice == "5":

            print("Thank you for using our ATM!")

            break

        else:

            print("Invalid choice! Try again.")


# Program execution
main()
```
