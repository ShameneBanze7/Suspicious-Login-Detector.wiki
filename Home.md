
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

# Limitations & Future Improvements

Building this project taught me quite a bit about login monitoring and how different patterns can be used to identify suspicious activity. However, working on it also made me realise that getting something to work is only one part of development. There's always room to improve how a system performs, how secure it is and how easy it is for someone else to use.

The Suspicious Login Detector currently does what I intended it to do, but there are a few limitations I'd address if I were to develop it further.

## Current Limitations

- **Static Detection Rules:** The application currently relies on predefined rules and thresholds to identify suspicious activity. This makes the detection process straightforward, but it also means that activity outside those specific conditions could go unnoticed. For example, repeated failed login attempts spread over a longer period might not trigger the rapid-failure rule. I'd eventually like to explore more flexible detection methods that can identify a wider range of suspicious patterns.

- **Console-Based Interface:** At the moment, the application runs through the console. This works well for testing the detection logic and viewing reports, but it isn't the most practical way for someone to monitor login activity regularly. A visual interface would make it easier to review flagged accounts, understand risk classifications and see what's happening across the system.

- **Hardcoded Database Credentials:** During development, I stored the MySQL database credentials directly in the Java files to make connecting to the database easier. This was convenient while building and testing the application, but it's not a good security practice for a real-world system. Credentials should be kept separate from the source code to reduce the risk of exposing sensitive information.

## Future Improvements

If I were to continue developing this project, there are a few features I'd like to introduce. Some would improve the overall security of the application, while others would make it more practical and user-friendly.

1. **Environment Variables:** My first improvement would be to move the database credentials out of the Java source files and into environment variables or a securely managed configuration system. This would make the application safer to maintain and reduce the chances of accidentally exposing sensitive credentials when sharing or uploading the project to GitHub.

2. **Web Dashboard:** I'd like to move beyond the console and give the application a proper visual interface. I'm interested in exploring Spring Boot for the backend and React for the frontend. The dashboard could display login attempts, highlight high-risk activity and include charts showing suspicious login trends over time. This would make the results much easier to understand at a glance.

3. **Configurable Detection Rules:** Currently, the detection thresholds are defined in the code. I'd like to make these configurable so that administrators can adjust them without having to modify the Java classes. For example, they could change the number of failed attempts required to trigger the rapid-failure rule depending on their security requirements.

4. **Email Alerts:** Another feature I'd like to introduce is automated email notifications. Instead of having to check the console report manually, the application could notify the relevant security personnel whenever an account is classified as High Risk. This would make it easier to identify and investigate potentially suspicious activity sooner.

## Final Thoughts

This project gave me an opportunity to work with Java, MySQL, database connectivity and rule-based risk scoring in a practical way. It also helped me understand that identifying suspicious activity isn't just about setting rules and assigning points. It's about considering how those rules behave, where they might fall short and how the system could be improved.

There is still plenty I'd like to explore with this project, but these improvements give me a clear direction for where I'd take it next.