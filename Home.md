Welcome to the Suspicious-Login-Detector wiki!
# Suspicious Login Detector

## So, what does this actually do?
This is a security monitoring tool written in Java. It acts like a digital security guard for a login system. 

Imagine a hacker trying to guess a user's password by trying thousands of combinations in a few seconds. Or imagine a user who normally logs in from New York suddenly logging in from Russia at 3 AM. This tool catches those patterns. It reads through every login attempt, scores the risk, and tells you exactly which accounts look like they're under attack and why.

## How I built it (The Architecture)
I kept things clean by splitting the app into four separate pieces. This way, if I need to change how the database works, I don't break the display logic.

*   **`DatabaseManager`**: This is the setup crew. It connects to MySQL and inserts test data so we have something to analyze.
*   **`LoginDetector`**: This is the brain. It reads the pending logins from the database, applies the scoring rules, and updates the database with the risk level.
*   **`ReportGenerator`**: This is the dashboard. It queries the database for anything flagged as Suspicious or High Risk and prints a clean summary to the console.
*   **`EdgeCaseTester`**: This is my quality assurance. I use it to insert specific scenarios (like exactly 4 failures vs 5 failures) to make sure the detector isn't overreacting or missing real threats.

## The Rules I Built (The Scoring System)
Every login attempt gets a score. If the score hits 5 or more, it gets flagged.

| Rule | What it looks for | Points |
| :--- | :--- | :--- |
| **Failed Attempt** | Any failed login. (Failures add up). | +1 |
| **Rapid Failures** | 5 or more failures within a 10-minute window. (Brute-force attack). | +5 |
| **New IP** | A successful login from an IP address the user has never used before. | +2 |
| **Odd Hour** | A login attempt between 12 AM and 5 AM (when users are usually asleep). | +2 |

**The Final Score:**
*   **0 - 2 points:** Normal. No worries.
*   **3 - 4 points:** Suspicious. Keep an eye on it.
*   **5+ points:** High Risk. Investigate immediately.

## The Database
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
