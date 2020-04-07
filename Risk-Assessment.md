## Assets
**Production VM:**  
Causes outages if brought down, which results in financial loses.  
Financial loses:  
- We, as a company, pay for a VM that we cannot use.
- A service that our users pay for becomes unavailable.

**User data:**  
Email and password of users are sensitive information.

**Various credentials for systems:**  
SSH keys, logins to services (GitHub and DigitalOcean), etc.

**Source code:**  
The source code for our application.

**Internal knowledge about application and systems within the team:**  
Each employee holds valuable information about the application.

## Opportunities
**Bringing down production VM:**  
* By gaining SSH access to VM (compromise security) by getting hold of authorized SSH key or root password.
* Getting infected by malicious third-party software (npm packages, etc.)
* Suffer from denial of service attacks, which are a massive amount of requests on an endpoint.

**Data leaking:**  
A leak of data in the database by either:
* Injections.
* Unauthorized DB access by accessing production VM as an example.

**Unauthorized access to user accounts:**  
Hacking into user accounts by scanning for users using a common password.

**Pushing source code:**  
Examples:
* Attackers
* Internal employees 

Look at: https://owasp.org/www-project-top-ten/

## To discuss
* Is logging data an asset for us?