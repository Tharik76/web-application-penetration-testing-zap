# 🛡️ Web Application Penetration Testing Project

## 📌 Overview
This project demonstrates web application penetration testing performed on a demo banking website to identify security vulnerabilities.

## 🌐 Target Application
http://zero.webappsecurity.com/

## 🧰 Tool Used
- OWASP ZAP

## 🔍 Testing Approach
- Automated vulnerability scanning
- Manual testing for common attacks
- Analysis based on OWASP Top 10

## 🚨 Vulnerabilities Identified

### 1. Absence of Anti-CSRF Tokens
- **Risk Level:** Medium  
- **Description:** The application does not include anti-CSRF tokens in forms, making it vulnerable to Cross-Site Request Forgery attacks.

---

### 2. Content Security Policy (CSP) Not Set
- **Risk Level:** Medium  
- **Description:** Missing CSP header allows execution of malicious scripts.

---

### 3. Missing Anti-Clickjacking Header
- **Risk Level:** Medium  
- **Description:** Application is vulnerable to clickjacking attacks.

---

### 4. Cookie Without SameSite Attribute
- **Risk Level:** Low  
- **Description:** Cookies are not protected against cross-site request attacks.

---

### 5. Information Disclosure
- **Risk Level:** Low  
- **Description:** Server version and sensitive information exposed.

---

## 💥 Manual Testing

### 🔴 SQL Injection Test
Payload used:

' OR '1'='1

- Tested on login/search fields
- Observed abnormal responses

---

### 🔵 Cross-Site Scripting (XSS)
Payload used:
```html
<script>alert('XSS')</script>
Tested on input fields
Checked for script execution
🛠️ Mitigation Techniques
Use Anti-CSRF Tokens
Implement Content Security Policy (CSP)
Add X-Frame-Options header
Secure cookies with SameSite attribute
Hide server information
📊 Outcome

Successfully identified multiple vulnerabilities and understood how attackers exploit web applications.

📸 Screenshots

Included in /screenshots folder:

Scan results
Alerts
Manual testing
🎯 Conclusion

This project helped in understanding real-world web vulnerabilities and practical usage of OWASP ZAP.

🔗 Author

Tharik
