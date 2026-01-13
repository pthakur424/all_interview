# MySQL Interview Questions for 10+ Years Experience

## 1. Advanced SQL Queries

### Q1: Explain JOIN Types: INNER, LEFT, RIGHT, FULL OUTER, CROSS JOIN

**Answer:**

```sql
-- INNER JOIN - Returns matching records from both tables
SELECT u.name, o.order_id
FROM users u
INNER JOIN orders o ON u.id = o.user_id;

-- LEFT JOIN - Returns all records from left table + matching from right
SELECT u.name, o.order_id
FROM users u
LEFT JOIN orders o ON u.id = o.user_id;
-- Includes users with no orders (NULL for order_id)

-- RIGHT JOIN - Returns all records from right table + matching from left
SELECT u.name, o.order_id
FROM users u
RIGHT JOIN orders o ON u.id = o.user_id;

-- FULL OUTER JOIN - Returns all records when there's a match in either table
-- MySQL doesn't support FULL OUTER JOIN, use UNION
SELECT u.name, o.order_id
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
UNION
SELECT u.name, o.order_id
FROM users u
RIGHT JOIN orders o ON u.id = o.user_id;

-- CROSS JOIN - Cartesian product
SELECT u.name, p.product_name
FROM users u
CROSS JOIN products p;
```

### Q2: Explain Window Functions (MySQL 8.0+)

**Answer:**

```sql
-- ROW_NUMBER() - Sequential numbering
SELECT 
    name,
    salary,
    ROW_NUMBER() OVER (ORDER BY salary DESC) as rank
FROM employees;

-- RANK() - Ranking with gaps
SELECT 
    name,
    salary,
    RANK() OVER (ORDER BY salary DESC) as rank
FROM employees;

-- DENSE_RANK() - Ranking without gaps
SELECT 
    name,
    salary,
    DENSE_RANK() OVER (ORDER BY salary DESC) as rank
FROM employees;

-- PARTITION BY - Window functions with partitions
SELECT 
    department,
    name,
    salary,
    ROW_NUMBER() OVER (PARTITION BY department ORDER BY salary DESC) as dept_rank
FROM employees;

-- LAG/LEAD - Access previous/next row
SELECT 
    date,
    sales,
    LAG(sales, 1) OVER (ORDER BY date) as prev_sales,
    LEAD(sales, 1) OVER (ORDER BY date) as next_sales
FROM sales_data;

-- SUM/AVG as window function
SELECT 
    date,
    sales,
    SUM(sales) OVER (ORDER BY date ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) as running_total
FROM sales_data;
```

### Q3: Explain Subqueries: Correlated vs Non-Correlated

**Answer:**

```sql
-- Non-Correlated Subquery (Independent)
SELECT name, salary
FROM employees
WHERE salary > (
    SELECT AVG(salary) FROM employees
);

-- Correlated Subquery (Depends on outer query)
SELECT e1.name, e1.salary
FROM employees e1
WHERE e1.salary > (
    SELECT AVG(e2.salary) 
    FROM employees e2 
    WHERE e2.department = e1.department
);

-- EXISTS - Check existence
SELECT name
FROM customers c
WHERE EXISTS (
    SELECT 1 FROM orders o 
    WHERE o.customer_id = c.id
);

-- IN vs EXISTS
-- IN - Good for small subquery results
SELECT * FROM users WHERE id IN (1, 2, 3);

-- EXISTS - Better for large datasets (stops at first match)
SELECT * FROM users u
WHERE EXISTS (SELECT 1 FROM orders o WHERE o.user_id = u.id);
```

### Q4: Explain Common Table Expressions (CTEs) - MySQL 8.0+

**Answer:**

```sql
-- Simple CTE
WITH high_salary AS (
    SELECT * FROM employees WHERE salary > 100000
)
SELECT * FROM high_salary;

-- Recursive CTE
WITH RECURSIVE numbers AS (
    SELECT 1 as n
    UNION ALL
    SELECT n + 1 FROM numbers WHERE n < 10
)
SELECT * FROM numbers;

-- Multiple CTEs
WITH 
    high_salary AS (
        SELECT * FROM employees WHERE salary > 100000
    ),
    managers AS (
        SELECT * FROM employees WHERE role = 'manager'
    )
SELECT h.name, m.name as manager_name
FROM high_salary h
JOIN managers m ON h.manager_id = m.id;
```

### Q5: Explain Indexes: Types, When to Use, Performance Impact

**Answer:**

```sql
-- Primary Key Index (Automatically created)
CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    email VARCHAR(255) UNIQUE,
    name VARCHAR(255)
);

-- Single Column Index
CREATE INDEX idx_email ON users(email);

-- Composite Index
CREATE INDEX idx_name_email ON users(name, email);
-- Order matters! Use most selective first

-- Unique Index
CREATE UNIQUE INDEX idx_unique_email ON users(email);

-- Full-Text Index (For text search)
CREATE FULLTEXT INDEX idx_content ON articles(content);
SELECT * FROM articles WHERE MATCH(content) AGAINST('search term');

-- Partial Index (MySQL 8.0+)
CREATE INDEX idx_active_users ON users(email) WHERE active = 1;

-- Index on Expression (MySQL 8.0+)
CREATE INDEX idx_lower_email ON users((LOWER(email)));

-- When to use indexes:
-- 1. Columns used in WHERE clauses
-- 2. Columns used in JOIN conditions
-- 3. Columns used in ORDER BY
-- 4. Columns used in GROUP BY

-- When NOT to use:
-- 1. Small tables (< 1000 rows)
-- 2. Columns with low cardinality (few unique values)
-- 3. Frequently updated columns (overhead)
```

### Q6: Explain Transactions and ACID Properties

**Answer:**

```sql
-- Transaction Example
START TRANSACTION;

INSERT INTO orders (user_id, total) VALUES (1, 100.00);
UPDATE users SET balance = balance - 100.00 WHERE id = 1;

-- If everything is OK
COMMIT;

-- If error occurs
ROLLBACK;

-- ACID Properties:
-- A - Atomicity: All or nothing
-- C - Consistency: Database remains in valid state
-- I - Isolation: Concurrent transactions don't interfere
-- D - Durability: Committed changes are permanent

-- Isolation Levels
SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;  -- Lowest isolation
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;    -- MySQL default
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;       -- Highest isolation
```

### Q7: Explain Stored Procedures, Functions, and Triggers

**Answer:**

```sql
-- Stored Procedure
DELIMITER //
CREATE PROCEDURE GetUserOrders(IN user_id INT)
BEGIN
    SELECT * FROM orders WHERE user_id = user_id;
END //
DELIMITER ;

CALL GetUserOrders(1);

-- Stored Function
DELIMITER //
CREATE FUNCTION CalculateDiscount(price DECIMAL(10,2), discount_percent INT)
RETURNS DECIMAL(10,2)
DETERMINISTIC
BEGIN
    RETURN price * (1 - discount_percent / 100);
END //
DELIMITER ;

SELECT CalculateDiscount(100.00, 10);  -- Returns 90.00

-- Trigger - Before Insert
DELIMITER //
CREATE TRIGGER before_user_insert
BEFORE INSERT ON users
FOR EACH ROW
BEGIN
    SET NEW.created_at = NOW();
    SET NEW.email = LOWER(NEW.email);
END //
DELIMITER ;

-- Trigger - After Update
DELIMITER //
CREATE TRIGGER after_order_update
AFTER UPDATE ON orders
FOR EACH ROW
BEGIN
    IF NEW.status = 'completed' AND OLD.status != 'completed' THEN
        INSERT INTO order_logs (order_id, action, timestamp)
        VALUES (NEW.id, 'completed', NOW());
    END IF;
END //
DELIMITER ;
```

### Q8: Explain Query Optimization Techniques

**Answer:**

```sql
-- 1. Use EXPLAIN to analyze queries
EXPLAIN SELECT * FROM users WHERE email = 'user@example.com';

-- 2. Avoid SELECT *
SELECT id, name, email FROM users;  -- Instead of SELECT *

-- 3. Use LIMIT
SELECT * FROM users LIMIT 10;

-- 4. Use appropriate data types
-- Use INT instead of VARCHAR for IDs
-- Use DATE instead of VARCHAR for dates

-- 5. Avoid functions on indexed columns
-- Bad
SELECT * FROM users WHERE YEAR(created_at) = 2024;

-- Good
SELECT * FROM users WHERE created_at >= '2024-01-01' AND created_at < '2025-01-01';

-- 6. Use UNION instead of OR for different columns
-- Bad
SELECT * FROM users WHERE name = 'John' OR email = 'john@example.com';

-- Good
SELECT * FROM users WHERE name = 'John'
UNION
SELECT * FROM users WHERE email = 'john@example.com';

-- 7. Use EXISTS instead of COUNT for existence checks
-- Bad
SELECT * FROM users WHERE (SELECT COUNT(*) FROM orders WHERE user_id = users.id) > 0;

-- Good
SELECT * FROM users WHERE EXISTS (SELECT 1 FROM orders WHERE user_id = users.id);

-- 8. Avoid N+1 queries (Use JOINs)
-- Bad (N+1)
SELECT * FROM users;
-- Then for each user: SELECT * FROM orders WHERE user_id = ?

-- Good
SELECT u.*, o.*
FROM users u
LEFT JOIN orders o ON u.id = o.user_id;
```

### Q9: Explain Database Normalization (1NF, 2NF, 3NF, BCNF)

**Answer:**

**1NF (First Normal Form):**
- Each column contains atomic values
- No repeating groups
- Each row is unique

**2NF (Second Normal Form):**
- Must be in 1NF
- All non-key attributes fully dependent on primary key
- No partial dependencies

**3NF (Third Normal Form):**
- Must be in 2NF
- No transitive dependencies
- Non-key attributes not dependent on other non-key attributes

**BCNF (Boyce-Codd Normal Form):**
- Must be in 3NF
- Every determinant is a candidate key

**Example:**
```sql
-- Not Normalized
CREATE TABLE orders (
    order_id INT,
    customer_name VARCHAR(255),
    customer_email VARCHAR(255),
    product_name VARCHAR(255),
    product_price DECIMAL(10,2),
    quantity INT
);

-- Normalized (3NF)
CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    name VARCHAR(255),
    email VARCHAR(255)
);

CREATE TABLE products (
    product_id INT PRIMARY KEY,
    name VARCHAR(255),
    price DECIMAL(10,2)
);

CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    customer_id INT,
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);

CREATE TABLE order_items (
    order_id INT,
    product_id INT,
    quantity INT,
    PRIMARY KEY (order_id, product_id),
    FOREIGN KEY (order_id) REFERENCES orders(order_id),
    FOREIGN KEY (product_id) REFERENCES products(product_id)
);
```

### Q10: Explain Partitioning in MySQL

**Answer:**

```sql
-- Range Partitioning
CREATE TABLE sales (
    id INT,
    sale_date DATE,
    amount DECIMAL(10,2)
)
PARTITION BY RANGE (YEAR(sale_date)) (
    PARTITION p2022 VALUES LESS THAN (2023),
    PARTITION p2023 VALUES LESS THAN (2024),
    PARTITION p2024 VALUES LESS THAN (2025),
    PARTITION p_future VALUES LESS THAN MAXVALUE
);

-- Hash Partitioning
CREATE TABLE users (
    id INT,
    name VARCHAR(255)
)
PARTITION BY HASH(id)
PARTITIONS 4;

-- List Partitioning
CREATE TABLE products (
    id INT,
    category VARCHAR(50),
    name VARCHAR(255)
)
PARTITION BY LIST COLUMNS(category) (
    PARTITION p_electronics VALUES IN ('laptop', 'phone'),
    PARTITION p_clothing VALUES IN ('shirt', 'pants'),
    PARTITION p_other VALUES IN (DEFAULT)
);

-- Benefits:
-- 1. Faster queries (only scan relevant partitions)
-- 2. Easier maintenance (can drop/add partitions)
-- 3. Better performance for large tables
```

### Q11: Explain Locking Mechanisms

**Answer:**

```sql
-- Table Locks
LOCK TABLES users READ, orders WRITE;
-- Do operations
UNLOCK TABLES;

-- Row Locks (InnoDB)
START TRANSACTION;
SELECT * FROM users WHERE id = 1 FOR UPDATE;  -- Exclusive lock
-- Other transactions wait
COMMIT;

-- Shared Lock
SELECT * FROM users WHERE id = 1 LOCK IN SHARE MODE;

-- Deadlock Prevention
-- Always lock tables in same order
-- Use timeout
SET innodb_lock_wait_timeout = 50;

-- Check for locks
SHOW ENGINE INNODB STATUS;
```

### Q12: Explain Replication and High Availability

**Answer:**

```sql
-- Master-Slave Replication
-- Master: Write operations
-- Slave: Read operations (read scaling)

-- Master Configuration (my.cnf)
[mysqld]
server-id = 1
log-bin = mysql-bin
binlog-format = ROW

-- Slave Configuration
[mysqld]
server-id = 2
relay-log = mysql-relay-bin
read-only = 1

-- Setup Replication
-- On Master
CREATE USER 'replicator'@'%' IDENTIFIED BY 'password';
GRANT REPLICATION SLAVE ON *.* TO 'replicator'@'%';
FLUSH TABLES WITH READ LOCK;
SHOW MASTER STATUS;  -- Note File and Position

-- On Slave
CHANGE MASTER TO
    MASTER_HOST='master_ip',
    MASTER_USER='replicator',
    MASTER_PASSWORD='password',
    MASTER_LOG_FILE='mysql-bin.000001',
    MASTER_LOG_POS=154;
START SLAVE;
SHOW SLAVE STATUS\G
```

