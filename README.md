import random
import json
import os
from datetime import datetime, timedelta

class User:
    def __init__(self, name):
        self.name = name
        self.coins = 0
        self.last_earn_time = None
        self.withdrawals = []

    def earn_coins(self):
        now = datetime.now()

        if self.last_earn_time and now - self.last_earn_time < timedelta(seconds=10):
            print("⏳ Wait before earning again!")
            return

        reward = random.randint(10, 100)
        self.coins += reward
        self.last_earn_time = now

        print(f"🎉 You earned {reward} coins!")

    def withdraw(self):
        if self.coins >= 500:
            self.coins -= 500
            record = f"Withdrawn 500 coins on {datetime.now()}"
            self.withdrawals.append(record)
            print("✅ Withdrawal successful!")
        else:
            print("❌ Not enough coins.")

    def show_balance(self):
        print(f"💰 Balance: {self.coins} coins")

    def show_withdrawals(self):
        print("📜 Withdrawal History:")
        for w in self.withdrawals:
            print("-", w)

    def save(self):
        data = {
            "name": self.name,
            "coins": self.coins,
            "last_earn_time": str(self.last_earn_time),
            "withdrawals": self.withdrawals
        }
        with open(f"{self.name}.json", "w") as f:
            json.dump(data, f)

    @staticmethod
    def load(name):
        if os.path.exists(f"{name}.json"):
            with open(f"{name}.json", "r") as f:
                data = json.load(f)
                user = User(data["name"])
                user.coins = data["coins"]
                user.withdrawals = data["withdrawals"]
                return user
        return User(name)


name = input("Enter your name: ")
user = User.load(name)

while True:
    print("\n1. Earn Coins\n2. Withdraw\n3. Balance\n4. History\n5. Exit")
    choice = input("Choose: ")

    if choice == "1":
        user.earn_coins()
    elif choice == "2":
        user.withdraw()
    elif choice == "3":
        user.show_balance()
    elif choice == "4":
        user.show_withdrawals()
    elif choice == "5":
        user.save()
        print("💾 Data saved. Goodbye!")
        break
    else:
        print("⚠️ Invalid choice")import random

class User:
    def __init__(self, name):
        self.name = name
        self.coins = 0

    def earn_coins(self):
        reward = random.randint(10, 100)
        self.coins += reward
        print(f"You earned {reward} coins!")

    def withdraw(self):
        if self.coins >= 500:
            print("Withdrawal successful!")
            self.coins -= 500
        else:
            print("Not enough coins to withdraw.")

    def show_balance(self):
        print(f"Balance: {self.coins} coins")


user = User(input("Enter your name: "))

while True:
    print("\n1. Earn Coins\n2. Withdraw\n3. Balance\n4. Exit")
    choice = input("Choose: ")

    if choice == "1":
        user.earn_coins()
    elif choice == "2":
        user.withdraw()
    elif choice == "3":
        user.show_balance()
    elif choice == "4":
        break
    else:
        print("Invalid choice")
