# cpp-bank-management-system
A console-based Bank Management System developed in C++ using object-oriented programming and file handling to perform secure banking operations such as account creation, deposits, withdrawals, balance inquiries, and persistent customer record management.
#include <iostream>
#include <fstream>
#include <string>
using namespace std;

class BankAccount {
private:
    int accountNumber;
    string name;
    double balance;

public:
    void createAccount() {
        cout << "\nEnter Account Number: ";
        cin >> accountNumber;
        cin.ignore();

        cout << "Enter Customer Name: ";
        getline(cin, name);

        cout << "Enter Initial Deposit: ";
        cin >> balance;
    }

    void displayAccount() const {
        cout << "\n--------------------------------";
        cout << "\nAccount Number : " << accountNumber;
        cout << "\nCustomer Name  : " << name;
        cout << "\nBalance        : Rs. " << balance;
        cout << "\n--------------------------------";
    }

    int getAccountNumber() const {
        return accountNumber;
    }

    void deposit(double amount) {
        balance += amount;
    }

    bool withdraw(double amount) {
        if (amount > balance) {
            return false;
        }
        balance -= amount;
        return true;
    }

    double getBalance() const {
        return balance;
    }

    void saveToFile(ofstream &outFile) const {
        outFile << accountNumber << endl;
        outFile << name << endl;
        outFile << balance << endl;
    }

    void loadFromFile(ifstream &inFile) {
        inFile >> accountNumber;
        inFile.ignore();
        getline(inFile, name);
        inFile >> balance;
        inFile.ignore();
    }
};

int main() {
    BankAccount accounts[100];
    int totalAccounts = 0;

    // Load accounts from file
    ifstream inFile("bank.txt");
    if (inFile) {
        while (inFile.peek() != EOF && totalAccounts < 100) {
            accounts[totalAccounts].loadFromFile(inFile);
            totalAccounts++;
        }
        inFile.close();
    }

    int choice;

    do {
        cout << "\n========== BANK MANAGEMENT SYSTEM ==========";
        cout << "\n1. Create Account";
        cout << "\n2. Deposit Money";
        cout << "\n3. Withdraw Money";
        cout << "\n4. Check Balance";
        cout << "\n5. Display Customer Details";
        cout << "\n6. Save Records";
        cout << "\n7. Exit";
        cout << "\nEnter your choice: ";
        cin >> choice;

        switch (choice) {

        case 1: {
            if (totalAccounts < 100) {
                accounts[totalAccounts].createAccount();
                totalAccounts++;
                cout << "\nAccount Created Successfully!\n";
            } else {
                cout << "\nBank Database Full!\n";
            }
            break;
        }

        case 2: {
            int accNo;
            double amount;

            cout << "Enter Account Number: ";
            cin >> accNo;

            bool found = false;

            for (int i = 0; i < totalAccounts; i++) {
                if (accounts[i].getAccountNumber() == accNo) {
                    cout << "Enter Deposit Amount: ";
                    cin >> amount;
                    accounts[i].deposit(amount);
                    cout << "Deposit Successful!\n";
                    found = true;
                    break;
                }
            }

            if (!found)
                cout << "Account Not Found!\n";

            break;
        }

        case 3: {
            int accNo;
            double amount;

            cout << "Enter Account Number: ";
            cin >> accNo;

            bool found = false;

            for (int i = 0; i < totalAccounts; i++) {
                if (accounts[i].getAccountNumber() == accNo) {
                    cout << "Enter Withdrawal Amount: ";
                    cin >> amount;

                    if (accounts[i].withdraw(amount))
                        cout << "Withdrawal Successful!\n";
                    else
                        cout << "Insufficient Balance!\n";

                    found = true;
                    break;
                }
            }

            if (!found)
                cout << "Account Not Found!\n";

            break;
        }

        case 4: {
            int accNo;

            cout << "Enter Account Number: ";
            cin >> accNo;

            bool found = false;

            for (int i = 0; i < totalAccounts; i++) {
                if (accounts[i].getAccountNumber() == accNo) {
                    cout << "\nCurrent Balance: Rs. "
                         << accounts[i].getBalance() << endl;
                    found = true;
                    break;
                }
            }

            if (!found)
                cout << "Account Not Found!\n";

            break;
        }

        case 5: {
            int accNo;

            cout << "Enter Account Number: ";
            cin >> accNo;

            bool found = false;

            for (int i = 0; i < totalAccounts; i++) {
                if (accounts[i].getAccountNumber() == accNo) {
                    accounts[i].displayAccount();
                    found = true;
                    break;
                }
            }

            if (!found)
                cout << "Account Not Found!\n";

            break;
        }

        case 6: {
            ofstream outFile("bank.txt");

            for (int i = 0; i < totalAccounts; i++) {
                accounts[i].saveToFile(outFile);
            }

            outFile.close();
            cout << "\nRecords Saved Successfully!\n";
            break;
        }

        case 7: {
            ofstream outFile("bank.txt");

            for (int i = 0; i < totalAccounts; i++) {
                accounts[i].saveToFile(outFile);
            }

            outFile.close();
            cout << "\nThank You for Using Bank Management System!\n";
            break;
        }

        default:
            cout << "\nInvalid Choice!\n";
        }

    } while (choice != 7);

    return 0;
}
