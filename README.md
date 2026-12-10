WEB APPLICATION VULNERABILITY ASSESSMENT
OWASP Top 10 – SQL Injection, XSS, Broken Authentication and IDOR

Tools: OWASP Juice Shop, Burp Suite, OWASP ZAP, VS Code

Testing environment: Authorized local sandbox

Objective: Identify web application security weaknesses and recommend appropriate defensive measures.

1. Abstract
Web application vulnerability assessment is the process of identifying security weaknesses in web applications. This project evaluates common vulnerabilities such as SQL Injection, Cross-Site Scripting, Broken Authentication, and Broken Object Level Authorization.

OWASP Juice Shop or DVWA is used as a controlled testing environment. Testing observations are documented, and secure coding techniques are recommended to prevent these vulnerabilities.
2. Objectives
- Identify SQL Injection vulnerabilities.
- Understand reflected and stored XSS.
- Evaluate authentication and session security.
- Identify IDOR and BOLA vulnerabilities.
- Demonstrate defensive coding techniques.
- Prepare a vulnerability assessment report.
3. Tools and Technologies
Tool	Purpose
OWASP Juice Shop	Vulnerable testing application
Burp Suite	HTTP request analysis
OWASP ZAP	Security testing
VS Code	Remediation coding
Browser Developer Tools	Inspect web requests

4. Testing Methodology
1. Set up OWASP Juice Shop or DVWA in a local testing environment.
2. Identify application entry points and user input fields.
3. Perform authorized vulnerability tests.
4. Record observations and collect screenshots.
5. Analyze the security impact of each finding.
6. Implement defensive coding solutions.
7. Prepare the final assessment report.
5. Vulnerability Assessment
A. SQL Injection (SQLi)
Description: SQL Injection occurs when an application includes untrusted user input in database queries without proper validation or parameterization.

Testing procedure:
1. Open the local vulnerable application.
2. Identify the login or search input.
3. Examine how the application processes the input.
4. Use the application's designated SQL injection lab exercise.
5. Record the observed response and security impact.
Example of vulnerable code:
query = "SELECT * FROM users WHERE name = '" + username + "'"



Secure remediation:
cursor.execute(    "SELECT * FROM users WHERE name = ?",    (username,))



Security impact: Unauthorized database access, information disclosure, and possible authentication weaknesses.

Recommendation: Use parameterized queries, validate input, and apply least-privilege database permissions.
B. Cross-Site Scripting (XSS)
Description: XSS occurs when an application displays untrusted input in a browser without appropriate output encoding.

Types:
- Reflected XSS: Malicious input is reflected immediately in a response.
- Stored XSS: Untrusted content is stored and later displayed to users.
Testing procedure:
1. Identify a user input field in the local lab.
2. Examine how submitted content appears in the browser.
3. Use the lab's harmless XSS demonstration.
4. Observe whether the browser executes or safely displays the test content.
5. Capture the browser result.
Secure remediation (JavaScript):
const userInput = "<script>alert('test')</script>";

document.getElementById("output").textContent = userInput;


Security impact: Unauthorized browser-side script execution, information exposure, and compromised user sessions.

Recommendation: Use context-aware output encoding, safe DOM methods, input validation, and Content Security Policy (CSP).
C. Broken Authentication
Description: Broken Authentication occurs when authentication or session-management mechanisms are improperly implemented.

Testing procedure:
1. Inspect login validation.
2. Review password-handling practices.
3. Check session expiration.
4. Review logout behavior.
5. Inspect session cookie security settings.
Secure remediation:
const cookieOptions = {
    httpOnly: true,
    secure: true,
    sameSite: "strict"
};


Security impact: Unauthorized account access and session compromise.

Recommendation: Use strong password hashing, secure session management, multi-factor authentication where appropriate, and login rate limiting.
D. BOLA and IDOR
Description: BOLA occurs when an application does not properly verify whether a user is authorized to access a particular resource.

IDOR is a common form of authorization weakness involving direct references to resources.

Testing procedure:
1. Identify a resource belonging to the authenticated test account.
2. Review the application's authorization checks.
3. Test access using separate accounts you control.
4. Verify whether the server enforces resource ownership.
5. Document any unauthorized access observed.
Secure remediation:
def get_document(document_id, current_user):    document = database.get_document(document_id)    if document is None:        return "Not Found"    if document.owner_id != current_user.id:        return "Access Denied"    return document



Security impact: Unauthorized access to private user information and resources.

Recommendation: Implement server-side authorization checks for every resource request.
6. Vulnerability Summary
Vulnerability	Main security risk	Recommended protection
SQL Injection	Database compromise	Parameterized queries
Reflected XSS	Browser script execution	Output encoding
Stored XSS	Persistent script execution	Safe content rendering
Broken Authentication	Unauthorized access	Secure sessions
BOLA/IDOR	Unauthorized data access	Object-level authorization

7. Evidence Collection
The following screenshots should be added from your actual lab testing.
Screenshot	Evidence
1	OWASP Juice Shop running
2	SQL Injection assessment
3	Reflected XSS assessment
4	Stored XSS assessment
5	Authentication assessment
6	BOLA/IDOR assessment
7	Secure remediation code

8. Risk Analysis
Risk should be assigned based on actual test results and their impact.
- High: Unauthorized access to sensitive information or accounts.
- Medium: Limited security weakness with restricted impact.
- Low: Minor security issue with limited consequences.
Note: These are risk classification guidelines, not confirmed findings from your application.
9. Conclusion
The web application vulnerability assessment provides practical knowledge of common web security weaknesses. SQL Injection, Cross-Site Scripting, Broken Authentication, and BOLA/IDOR can expose applications to serious security risks.

By using OWASP testing tools and secure coding techniques, developers can identify weaknesses and improve application security. Parameterized queries, safe output handling, secure session management, and server-side authorization are important measures for building secure web applications.
