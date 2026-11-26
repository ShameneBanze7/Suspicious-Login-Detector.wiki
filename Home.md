
<img width="735" height="496" alt="suspicious-stamp" src="https://github.com/user-attachments/assets/858fe06c-ad2e-48a3-945b-328b8b95cc54" />

# Suspicious Login Detector

# "I'm watching you..."

*In Dexter, Sergeant Doakes had a habit of trusting his instincts a little too much. As it turns out, sometimes suspicion is worth investigating.*

In cybersecurity, suspicious activity deserves the same attention. Meet the digital equivalent of Sergeant Doakes: a Java-based monitoring application that examines authentication logs, identifies unusual activity, and assigns risk scores to potentially suspicious login attempts.

**Because when it comes to security, it's better to investigate a red flag than ignore it.**

## What caught Doakes' attention?
The detector focuses on identifying patterns that could indicate suspicious authentication activity. Rather than treating every failed login as a security incident, it evaluates multiple indicators and combines them into a risk score. This helps distinguish ordinary login errors from activity that may require further investigation.

## Behind the Investigation (The Architecture)
The application is built using a modular structure to separate concerns. The logic, database operations, and reporting are handled by independent classes, so a change in one does not break the others.

*   **`DatabaseManager`**: Handles the MySQL connection and database operations, including inserting test login records.
*   **`LoginDetector`**: Retrieves pending login attempts, evaluates them against the detection rules, and updates their risk classifications.
*   **`ReportGenerator`**: Retrieves the login attempts that have already been classified as Suspicious or High Risk by the detector and displays them in a console report.
*   **`EdgeCaseTester`**: Tests boundary conditions and specific login scenarios to check that the detection rules behave as expected.

## The Investigation Process
Here is how a login attempt moves through the system:

1.  **Login Records:** Authentication attempts are logged and stored in the MySQL database.
2.  **Detection:** `LoginDetector` queries the database for all attempts marked as "Pending".
3.  **Risk Assessment:** The detection rules apply logic, accumulating a risk score based on the indicators.
4.  **Classification and Reporting:** The attempt is classified as Normal, Suspicious, or High Risk. The results are written back to the database. `ReportGenerator` then retrieves the flagged records and displays them.

## The Suspicion Scorecard (The Rules)
Every login attempt gets a score. A single login can trigger multiple rules. For example, if a user fails 5 times rapidly, they get +5 points for the rapid failures, **plus** +1 point for each individual failed attempt (resulting in a very high score).

| Rule | What it looks for | Points |
| :--- | :--- | :--- |
| **Failed Attempt** | Any failed login. | +1 |
| **Rapid Failures** | 5 or more failures within a 10-minute window. | +5 |
| **New IP** | A successful login from an IP the user hasn't used before. | +2 |
| **Odd Hour** | A login attempt between 12 AM and 5 AM. | +2 |

**The Final Score:**
*   **0 - 2 points:** Normal
*   **3 - 4 points:** Suspicious
*   **5+ points:** High Risk (Requires Investigation)

## Where the Evidence Lives (The Database)
I used **MySQL** to store the login attempts. 

Here is the exact SQL I used to create the table:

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