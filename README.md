
-- ==========================================
-- ENTERPRISE BANKING MANAGEMENT SYSTEM
-- Developer: Zakariye Abdi Arale
-- Database: SQLite
-- ==========================================

PRAGMA foreign_keys = ON;

-- 1. CREATE TABLES

CREATE TABLE IF NOT EXISTS customers (
    customer_id INTEGER PRIMARY KEY AUTOINCREMENT,
    full_name TEXT NOT NULL,
    email TEXT UNIQUE NOT NULL,
    phone TEXT,
    created_at TEXT DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS accounts (
    account_id INTEGER PRIMARY KEY AUTOINCREMENT,
    customer_id INTEGER NOT NULL,
    account_number TEXT UNIQUE NOT NULL,
    account_type TEXT NOT NULL,
    balance REAL DEFAULT 0 CHECK(balance >= 0),
    status TEXT DEFAULT 'Active',
    FOREIGN KEY(customer_id)
        REFERENCES customers(customer_id)
);

CREATE TABLE IF NOT EXISTS transactions (
    transaction_id INTEGER PRIMARY KEY AUTOINCREMENT,
    account_id INTEGER NOT NULL,
    transaction_type TEXT NOT NULL
        CHECK(transaction_type IN ('Deposit', 'Withdrawal')),
    amount REAL NOT NULL CHECK(amount > 0),
    transaction_date TEXT DEFAULT CURRENT_TIMESTAMP,
    status TEXT DEFAULT 'Completed',
    FOREIGN KEY(account_id)
        REFERENCES accounts(account_id)
);

CREATE TABLE IF NOT EXISTS audit_logs (
    log_id INTEGER PRIMARY KEY AUTOINCREMENT,
    account_id INTEGER,
    action TEXT,
    details TEXT,
    log_date TEXT DEFAULT CURRENT_TIMESTAMP
);

-- 2. INSERT CUSTOMERS

INSERT INTO customers (full_name, email, phone)
VALUES
('Ahmed Hassan', 'ahmed@email.com', '0611111111'),
('Mohamed Ali', 'mohamed@email.com', '0622222222'),
('Amina Yusuf', 'amina@email.com', '0633333333');

-- 3. CREATE BANK ACCOUNTS

INSERT INTO accounts
(customer_id, account_number, account_type)
VALUES
(1, 'BANK10001', 'Savings'),
(2, 'BANK10002', 'Current'),
(3, 'BANK10003', 'Savings');

-- 4. PREVENT OVERDRAFTS

CREATE TRIGGER IF NOT EXISTS prevent_overdraft
BEFORE INSERT ON transactions
WHEN NEW.transaction_type = 'Withdrawal'
BEGIN
    SELECT CASE
        WHEN NEW.amount > (
            SELECT balance
            FROM accounts
            WHERE account_id = NEW.account_id
        )
        THEN RAISE(ABORT, 'Insufficient account balance')
    END;
END;

-- 5. AUTOMATICALLY UPDATE ACCOUNT BALANCE

CREATE TRIGGER IF NOT EXISTS update_balance
AFTER INSERT ON transactions
BEGIN
    UPDATE accounts
    SET balance =
        CASE
            WHEN NEW.transaction_type = 'Deposit'
                THEN balance + NEW.amount
            ELSE balance - NEW.amount
        END
    WHERE account_id = NEW.account_id;
END;

-- 6. RECORD TRANSACTIONS

INSERT INTO transactions
(account_id, transaction_type, amount)
VALUES
(1, 'Deposit', 10000),
(1, 'Withdrawal', 1500),
(2, 'Deposit', 5000),
(2, 'Withdrawal', 500),
(3, 'Deposit', 15000),
(3, 'Withdrawal', 2000);

-- 7. CUSTOMER ACCOUNT REPORT

SELECT
    c.customer_id,
    c.full_name,
    a.account_number,
    a.account_type,
    a.balance
FROM customers c
JOIN accounts a
ON c.customer_id = a.customer_id;

-- 8. TOTAL BANK BALANCE

SELECT
    SUM(balance) AS total_bank_balance
FROM accounts;

-- 9. TRANSACTION HISTORY

SELECT
    t.transaction_id,
    c.full_name,
    a.account_number,
    t.transaction_type,
    t.amount,
    t.transaction_date
FROM transactions t
JOIN accounts a
ON t.account_id = a.account_id
JOIN customers c
ON a.customer_id = c.customer_id
ORDER BY t.transaction_id;

-- 10. CUSTOMER ACCOUNT STATISTICS

SELECT
    c.full_name,
    COUNT(t.transaction_id) AS total_transactions,
    SUM(
        CASE WHEN t.transaction_type = 'Deposit'
        THEN t.amount ELSE 0 END
    ) AS total_deposits,
    SUM(
        CASE WHEN t.transaction_type = 'Withdrawal'
        THEN t.amount ELSE 0 END
    ) AS total_withdrawals
FROM customers c
JOIN accounts a
ON c.customer_id = a.customer_id
LEFT JOIN transactions t
ON a.account_id = t.account_id
GROUP BY c.customer_id;

-- 11. LOW BALANCE MONITORING

SELECT
    account_number,
    balance
FROM accounts
WHERE balance < 5000;

-- 12. FRAUD MONITORING REPORT

SELECT
    transaction_id,
    account_id,
    amount,
    transaction_type,
    'REVIEW REQUIRED' AS alert
FROM transactions
WHERE amount >= 5000;

-- 13. CREATE BANKING ANALYTICS VIEW

CREATE VIEW IF NOT EXISTS banking_dashboard AS
SELECT
    COUNT(DISTINCT c.customer_id) AS total_customers,
    COUNT(DISTINCT a.account_id) AS total_accounts,
    SUM(a.balance) AS total_bank_balance,
    COUNT(DISTINCT t.transaction_id) AS total_transactions
FROM customers c
JOIN accounts a
ON c.customer_id = a.customer_id
LEFT JOIN transactions t
ON a.account_id = t.account_id;

-- 14. DISPLAY DASHBOARD

SELECT * FROM banking_dashboard;

-- 15. DISPLAY FINAL ACCOUNT BALANCES

SELECT
    account_number,
    account_type,
    balance,
    status
FROM accounts;
