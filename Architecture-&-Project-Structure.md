
<img width="735" height="280" alt="code-header" src="https://github.com/user-attachments/assets/ddbeb00b-fce5-4e05-9731-26d84a136cd4" />

# Architecture & Project Structure

When building this project, I didn't want to cram all the logic into a single `Main` class. That approach becomes a nightmare to maintain. Instead, I split the application into a **modular structure**, where each class has a single, clearly defined responsibility.

This follows the **Separation of Concerns** principle. If I need to change how the database connects, I only change the `DatabaseManager`. The detection logic and reporting remain untouched.

## Application Architecture

Here is a conceptual diagram of how the classes and the MySQL database interact. Notice that the database sits at the centre of the architecture, and all communication flows through it.

```text
             [DatabaseManager]
                     |
                     | Creates table and inserts sample data
                     v
[EdgeCaseTester] --> [MySQL Database] <-- [LoginDetector]
 Inserts test data      login_attempts      Reads Pending records
                        table               Updates classifications
                              |
                              | Reads flagged records
                              v
                      [ReportGenerator]
```

## Execution Flow

Although all four classes belong to the same Maven project, they are executed separately rather than through a single master launcher.

The `DatabaseManager` class is configured as the `exec.mainClass` in the `pom.xml` file for convenience. However, this does not automatically execute the entire application.

To run the complete demonstration, I manually execute the classes in the following order:

1. **`DatabaseManager`**: Initialises the database table and inserts the sample login records.
2. **`EdgeCaseTester`**: Inserts additional test scenarios to check specific detection thresholds and boundary conditions.
3. **`LoginDetector`**: Analyses the pending login attempts, calculates their risk scores, and updates their classifications in MySQL.
4. **`ReportGenerator`**: Retrieves records classified as `Suspicious` or `High Risk` and displays them in the console.

This approach allows me to run and examine each part of the application separately while using the same database to store and retrieve information.

---

## 1. `DatabaseManager` (The Setup Crew)

**Responsibility:** Database initialization and data insertion.

This class handles the connection to the MySQL database. When I run the application, this class is responsible for creating the `login_attempts` table and populating it with fake data so the detector has something to analyze.

**Key Methods:**

- `createTable()`: Executes the SQL `CREATE TABLE IF NOT EXISTS` query to set up the schema.
- `insertFakeData()`: Uses a `PreparedStatement` to insert test scenarios, including a simulated brute-force attack for "testuser" and a normal login for "normal_user".

---

## 2. `LoginDetector` (The Detective)

**Responsibility:** The core security logic and risk scoring.

This is where the detection logic lives. It queries the database for any login attempts that are marked as `Pending`, runs them through the detection rules, calculates the risk score, and updates the database with the final classification.

**Key Methods:**

- `analyzeLogins()`: The main engine. It loops through pending records, calculates the score by calling the rule methods, and determines the final risk level.
- `checkFailedAttempts()`: This method handles the rapid-failure rule. It runs a SQL `COUNT` query to check if the user has 5 or more failures within a 10-minute window. If true, it returns `true`, and the main loop adds +5 points. (Note: The +1 point for a single failed attempt is handled separately in the main loop).
- `checkNewIp()`: Checks if a successful login is coming from an unknown IP. The SQL query specifically filters for the same username, the same IP address, and successful logins (`success = true`). The `id < ?` condition limits the comparison to earlier database records, helping the detector determine whether the IP address has appeared in a previous successful login for that user.
- `checkOddTime()`: Checks if the login happened between midnight and 5 AM.
- `updateRiskLevel()`: Writes the final verdict and reasons back to the database.

---

## 3. `ReportGenerator` (The Dashboard)

**Responsibility:** Displaying the final results.

This class is purely for presentation. It does not analyze any data. It queries the MySQL database for any records that have already been classified as `Suspicious` or `High Risk`, and prints a clean summary to the console.

**Key Methods:**

- `main()`: This is the entry point for the reporting class. It contains the SQL `SELECT` query (filtering for flagged records) and the `while (rs.next())` loop that prints the formatted output to the console.

---

## 4. `EdgeCaseTester` (Quality Assurance)

**Responsibility:** Proving the logic is robust.

This is a utility class I built for testing. It injects very specific data into the database to test the boundaries of the rules.

**Key Methods:**

- `insertAttempts()`: Inserts a specific number of failures in rapid succession to test the 5-failure threshold.
- `insertAttemptsWithDelay()`: Uses MySQL date-math (`DATE_SUB`) to insert failures spaced 30 minutes apart. This demonstrates that a slow sequence of failed login attempts will not trigger the rapid-failure rule because the attempts fall outside the defined 10-minute window.

---

## How They Communicate

Rather than calling each other directly, the classes use the **MySQL database as a shared source of truth**.

`DatabaseManager` and `EdgeCaseTester` write raw data to the database. `LoginDetector` reads that data, processes it, and writes the results back. Finally, `ReportGenerator` reads the processed results for display.

Separating these responsibilities makes it easier to test and troubleshoot each part without mixing their logic. 