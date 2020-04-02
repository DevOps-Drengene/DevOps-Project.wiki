## Assets
**Production VM:**  
Causes outages if brought down, which results in financial loses.

**User data:**  
Email and password of users are sensitive information.

## Opportunities
**Bringing down production VM:**  
* By gaining SSH access to VM (compromise security)
  - Get hold of authorized SSH key or root password.
* By being infected by malicious third-party software (npm packages, etc.)
* Denial of service attacks (massive amount of attacks on endpoint).

**Data leaking:**  
Leak of data in database by either:
* Injections
* Unauthorized DB access by accessing production VM as an example.

**Unauthorized access to user accounts:**  
Hacking into user accounts by scanning for users using a common password.

Look at: https://owasp.org/www-project-top-ten/