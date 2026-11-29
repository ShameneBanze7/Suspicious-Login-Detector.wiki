<img width="736" height="414" alt="Database Design" src="https://github.com/user-attachments/assets/7e7baf6c-f079-4bb5-9138-df556c940f25" />

# Database Design

A security monitoring tool is only as good as the data it stores. If the database structure is messy, the detection logic will fail.

I chose MySQL for this project because it gave me a structured way to store login records, query them using SQL, and connect the database to my Java application through JDBC.

## The Schema (Table Structure)

The entire application relies on a single, central table called `login_attempts`. Every login attempt, whether it succeeds or fails, is recorded here.

Here is the exact SQL used to create the table:

```sql
CREATE TABLE login_attempts (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) NOT NULL,
    success BOOLEAN NOT NULL,
    ip_address VARCHAR(45) NOT NULL,
    attempt_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    risk_level VARCHAR(20) DEFAULT 'Pending',
    reason VARCHAR(255) DEFAULT NULL
);
```

## Why I Chose These Data Types

Every column was chosen for a specific reason to ensure data integrity and make the detection logic easier to write.

- **`id` (INT AUTO_INCREMENT PRIMARY KEY):** Every record needs a unique identifier. This is especially important because the `checkNewIp()` rule relies on the `id` to check whether an IP address appeared in a previous login attempt.
- **`username` (VARCHAR(50)):** A reasonable limit for a username. I used `NOT NULL` because a login attempt without a username is not useful for security analysis.
- **`success` (BOOLEAN):** MySQL represents Boolean values internally using `TINYINT(1)`, where 1 represents true and 0 represents false. Using the `BOOLEAN` keyword makes the Java code more readable (for example, `rs.getBoolean("success")`).
- **`ip_address` (VARCHAR(45)):** I chose 45 characters to accommodate the longest conventional textual representation of an IPv6 address. IPv4 addresses are shorter, so this allows the database to store both formats.
- **`attempt_time` (TIMESTAMP):** I used `DEFAULT CURRENT_TIMESTAMP` so the database server automatically records the date and time when a row is inserted. This means I do not need to write Java code just to pass the current timestamp.
- **`risk_level` (VARCHAR(20)):** This column defaults to `'Pending'`. When the `LoginDetector` class runs, it queries rows where `risk_level = 'Pending'`. Once analyzed, the detector updates this column to `'Normal'`, `'Suspicious'`, or `'High Risk'`.
- **`reason` (VARCHAR(255)):** Stores a human-readable explanation of why a login was flagged (for example, "Suspicious: 5+ failures within 10 minutes"). This information is used in the final report.

## How Java Talks to MySQL

The application uses **JDBC (Java Database Connectivity)** to communicate with MySQL.

### 1. The Driver

To allow Java to communicate with MySQL, I added the `mysql-connector-j` dependency to my `pom.xml` file. Maven downloads this driver automatically. Without the appropriate JDBC driver, Java would not be able to establish a connection to MySQL.

### 2. The Connection String

In my Java classes, I use the following connection string:

```java
private static final String URL = "jdbc:mysql://localhost:3306/login_security";
```

- `jdbc:mysql://` tells Java to use the MySQL JDBC driver.
- `localhost:3306` refers to the local MySQL server and its default port.
- `login_security` is the database schema I created in MySQL Workbench.

### 3. Prepared Statements vs. Raw SQL

My Java classes contain SQL statements. However, instead of directly concatenating user input into SQL strings, I use `PreparedStatement` with `?` placeholders:

```java
String query = "SELECT COUNT(*) FROM login_attempts WHERE username = ? AND success = false";
PreparedStatement pstmt = conn.prepareStatement(query);
pstmt.setString(1, username);
```

This separates the SQL structure from the values supplied to the query. For example, if someone entered a username such as `"admin' OR 1=1"`, the database would treat it as a literal value rather than executable SQL code.

This helps protect the application against **SQL Injection**, provided user-supplied values are consistently passed through parameters rather than concatenated into SQL statements.

## The Test Data Strategy

To test the database and detection logic together, the `DatabaseManager` class inserts specific sample records:

- **6 rapid failed attempts** for `testuser` to test the rapid-failure detection rule.
- **1 successful login** for `normal_user` to provide a normal login scenario.
- **1 historical successful login** for `alice` from `10.0.0.99` to provide an earlier IP address for comparison when testing the New IP rule.

These records give the application a predictable set of sample data to work with before the `LoginDetector` runs.

The goal is to test both suspicious activity and ordinary login behaviour, rather than assuming every login attempt is a threat.