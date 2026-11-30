<img width="736" height="414" alt="Limitations   Future Improvements" src="https://github.com/user-attachments/assets/0c7ca3bc-df78-4c39-a2f6-53101c5d5a2d" />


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