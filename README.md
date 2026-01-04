# Bank Management System

A console-based Bank Management System implemented in C that provides essential banking operations including account management, deposits, withdrawals, and transaction history tracking.

## Features

- **Create Account**: Register new bank accounts with account holder name and account type (Savings/Current)
- **Deposit Money**: Add funds to existing accounts
- **Withdraw Money**: Withdraw funds with balance verification
- **Check Balance**: View account details including balance and account type
- **View Transactions**: Display transaction history for specific accounts
- **Persistent Storage**: Account data is saved to `accounts.dat` file

## Technical Details

- **Language**: C
- **Data Structures**: Arrays of structs for accounts and transactions
- **Storage**: Binary file storage (`accounts.dat`)
- **Maximum Capacity**: 100 accounts and 100 transactions
- **Date Tracking**: Automatic timestamp for all transactions

## Prerequisites

- GCC compiler or any C compiler
- Windows/Linux/macOS operating system

## Compilation

### Using GCC:
```bash
gcc bankmanagement.c -o bankmanagement
```

### Using MinGW (Windows):
```bash
gcc bankmanagement.c -o bankmanagement.exe
```

## Usage

1. Compile the program using the command above
2. Run the executable:
   - Windows: `bankmanagement.exe`
   - Linux/macOS: `./bankmanagement`
3. Follow the menu-driven interface:

```
--- Advanced Bank Management System ---
1. Create Account
2. Deposit Money
3. Withdraw Money
4. Check Balance
5. View Transactions
6. Exit
---------------------------------------
```

## Example Workflow

1. **Create a new account**:
   - Select option 1
   - Enter account holder's name
   - Enter account type (Savings or Current)
   - Account number will be automatically generated

2. **Deposit money**:
   - Select option 2
   - Enter account number
   - Enter deposit amount

3. **Check balance**:
   - Select option 4
   - Enter account number to view details

## File Structure

```
Bank Management System/
├── bankmanagement.c    # Main source code
├── accounts.dat        # Binary data file (auto-generated)
└── README.md          # This file
```

## Data Structures

### Account Structure
```c
typedef struct {
    int accountNumber;
    char name[50];
    float balance;
    char accountType[20];
} Account;
```

### Transaction Structure
```c
typedef struct {
    int accountNumber;
    char type[20];
    float amount;
    char date[11];
} Transaction;
```

## Limitations

- Maximum of 100 accounts
- Maximum of 100 transactions tracked in memory
- Transaction history is not persisted across program restarts
- No authentication or security features
- Single-user system (no concurrent access handling)

## Future Enhancements

- [ ] Add user authentication and password protection
- [ ] Implement transaction persistence
- [ ] Add fund transfer between accounts
- [ ] Generate account statements
- [ ] Implement interest calculation for savings accounts
- [ ] Add search functionality for accounts
- [ ] Implement account closure feature
- [ ] Add input validation and error handling improvements

## Contributing

Feel free to fork this project and submit pull requests for any improvements.

## License

This project is open source and available for educational purposes.

## Author

Created as a demonstration of basic file handling and data structure concepts in C programming.
