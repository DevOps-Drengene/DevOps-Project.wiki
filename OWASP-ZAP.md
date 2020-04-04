### Pen testing with OWASP ZAP
OWASP ZAP is an open-source web application security scanner. It is very simple to use - just copy-paste the URL and run the crawler. 
The program lists all the issues/alerts it found. All alerts are marked with a risk-level and a small description. 

We use a tool called [helmet](https://helmetjs.github.io/) which prevents some of `Express`'s security issues.
OWASP ZAP said our backed had issues with e.g. `X-Frame-Options`, `X-Powered-By`, `Content-Type-Options` - we fixed these issues implementing helmet in express server. 