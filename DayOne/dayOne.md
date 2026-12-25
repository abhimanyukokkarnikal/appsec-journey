# 🛡️ AppSec 90-Day Journey: Day 1

## Topic: HTTP Foundations & Method Misuse

### 🧠 Key Takeaways

Today I learned that HTTP methods have specific purposes, and misusing them (like using GET for state-changing actions) can lead to severe vulnerabilities like CSRF. I also learned the critical difference between 401 (Unauthenticated) and 403 (Unauthorized) status codes. Understanding raw HTTP requests is the foundation of all web application security testing.

### 🛠️ Hands-On Practice: Burp Suite
I configured Burp Suite Proxy and intercepted a request to `httpbin.org/post`. I successfully modified the HTTP method from `POST` to `PUT` and injected a custom header (`X-Test-Header: AppSec-Day-1`) to observe how the server processes altered requests.

### 📸 Proof of Work
![Burp Suite Intercept](https://github.com/abhimanyukokkarnikal/appsec-journey/blob/main/DayOne/DayOne.png)

### 🔗 Resources
- [MDN HTTP Messages](https://developer.mozilla.org/en-US/docs/Web/HTTP/Messages)
- [MDN HTTP Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)
