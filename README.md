# Online-banking-system-2025556146:

Assumptions
- Unique account numbers: Each account number entered during registration is assumed to be unique. The program does not check for duplicates.
- Correct input format: Users are expected to enter valid integers for account numbers and amounts, and strings for names/passwords. No input validation beyond basic scanf is implemented.
- Password security: Passwords are stored as plain text in the file. It assumes users will not attempt to bypass security.
- Single-user access at a time: The program assumes only one person is using the system at a time (no concurrency or multi-threading).

 Limitations
- No encryption/security: Passwords are stored in plain text, making the system insecure for real-world banking.
- No duplicate account check: If a user registers with an already existing account number, it will overwrite or cause inconsistencies.
- Basic error handling: Input errors (like entering letters instead of numbers) may crash or behave unexpectedly.
- No transaction history: The program only updates balances; it does not keep logs of deposits, withdrawals, or transfers.
- Single currency only: The system assumes all balances are in one currency (no multi-currency support).
- No interest or fees: It does not calculate interest, service charges, or penalties.

