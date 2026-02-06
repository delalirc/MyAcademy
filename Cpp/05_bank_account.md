# ⚡ Project 5: Bank Account

## Overview
Build a bank account class learning OOP fundamentals.

## Learning Objectives
- Classes and objects
- Constructors/destructors
- Access modifiers
- Encapsulation

## Implementation

```cpp
#include <iostream>
#include <string>
#include <vector>
#include <chrono>
#include <iomanip>

class Transaction {
public:
    enum class Type { Deposit, Withdrawal, Transfer };
    
    Type type;
    double amount;
    std::string description;
    std::chrono::system_clock::time_point timestamp;
    
    Transaction(Type t, double amt, const std::string& desc)
        : type(t), amount(amt), description(desc),
          timestamp(std::chrono::system_clock::now()) {}
};

class BankAccount {
private:
    std::string accountNumber;
    std::string ownerName;
    double balance;
    std::vector<Transaction> transactions;
    
    void recordTransaction(Transaction::Type type, double amount, 
                           const std::string& desc) {
        transactions.emplace_back(type, amount, desc);
    }

public:
    // Constructor
    BankAccount(const std::string& number, const std::string& owner, 
                double initialBalance = 0.0)
        : accountNumber(number), ownerName(owner), balance(initialBalance) {
        if (initialBalance > 0) {
            recordTransaction(Transaction::Type::Deposit, initialBalance, 
                            "Initial deposit");
        }
    }
    
    // Copy constructor (deep copy)
    BankAccount(const BankAccount& other)
        : accountNumber(other.accountNumber + "_copy"),
          ownerName(other.ownerName),
          balance(other.balance),
          transactions(other.transactions) {}
    
    // Destructor
    ~BankAccount() {
        // Called when object is destroyed
    }
    
    // Getters (const methods)
    std::string getAccountNumber() const { return accountNumber; }
    std::string getOwnerName() const { return ownerName; }
    double getBalance() const { return balance; }
    
    // Operations
    bool deposit(double amount) {
        if (amount <= 0) {
            std::cerr << "Invalid deposit amount\n";
            return false;
        }
        
        balance += amount;
        recordTransaction(Transaction::Type::Deposit, amount, "Deposit");
        return true;
    }
    
    bool withdraw(double amount) {
        if (amount <= 0) {
            std::cerr << "Invalid withdrawal amount\n";
            return false;
        }
        
        if (amount > balance) {
            std::cerr << "Insufficient funds\n";
            return false;
        }
        
        balance -= amount;
        recordTransaction(Transaction::Type::Withdrawal, amount, "Withdrawal");
        return true;
    }
    
    bool transfer(BankAccount& recipient, double amount) {
        if (withdraw(amount)) {
            recipient.deposit(amount);
            // Update transaction descriptions
            transactions.back().type = Transaction::Type::Transfer;
            transactions.back().description = "Transfer to " + recipient.accountNumber;
            
            recipient.transactions.back().type = Transaction::Type::Transfer;
            recipient.transactions.back().description = "Transfer from " + accountNumber;
            return true;
        }
        return false;
    }
    
    void printStatement() const {
        std::cout << "\n========================================\n";
        std::cout << "Account: " << accountNumber << "\n";
        std::cout << "Owner: " << ownerName << "\n";
        std::cout << "Balance: $" << std::fixed << std::setprecision(2) 
                  << balance << "\n";
        std::cout << "========================================\n";
        std::cout << "Recent Transactions:\n";
        
        for (const auto& t : transactions) {
            std::string typeStr;
            switch (t.type) {
                case Transaction::Type::Deposit: typeStr = "DEP"; break;
                case Transaction::Type::Withdrawal: typeStr = "WTH"; break;
                case Transaction::Type::Transfer: typeStr = "TRF"; break;
            }
            
            std::cout << "  [" << typeStr << "] $" 
                      << std::setw(10) << t.amount 
                      << " - " << t.description << "\n";
        }
    }
};

int main() {
    // Create accounts
    BankAccount alice("ACC001", "Alice Smith", 1000.0);
    BankAccount bob("ACC002", "Bob Jones", 500.0);
    
    std::cout << "Initial balances:\n";
    std::cout << "Alice: $" << alice.getBalance() << "\n";
    std::cout << "Bob: $" << bob.getBalance() << "\n";
    
    // Operations
    alice.deposit(250.0);
    alice.withdraw(100.0);
    alice.transfer(bob, 200.0);
    
    // Print statements
    alice.printStatement();
    bob.printStatement();
    
    return 0;
}
```

## Key Concepts
- **private/public**: Access control
- **Constructor**: Initialize objects
- **const methods**: Don't modify object state
- **this pointer**: Implicit pointer to current object
