# 🛡️ Defendrix
 
**A modular desktop scanner for finding web application vulnerabilities, built with Python and PySide6.**
 
> Originally built on my other account, [@Saurav-Astro](https://github.com/Saurav-Astro).
 
Defendrix crawls a target, maps its attack surface, tests inputs for common weaknesses and produces an HTML report. It is an MVP with a deliberately limited scope.
 
> ⚠️ **Authorised use only.** Scan only systems you own or have written permission to test.
 
<!-- Add a screenshot here: ![Defendrix dashboard](docs/dashboard.png) -->
 
## ✨ Features
 
- 🔍 **Discovery:** depth-limited crawling with link, form and query parameter detection, without duplicate endpoints
- 📊 **Attack surface summary:** counts of endpoints, forms, parameters and input vectors
- 🎯 **Testing:** parameter-isolated payload mutation compared against a baseline response
- 🚦 **Scoring:** severity (Critical to Informational) and confidence (High, Medium, Low)
- 🌐 **Threat intelligence:** passive URL reputation checks and risk tagging
- 📄 **Reports:** HTML with findings, affected endpoints, payloads and OWASP mapping
 
## 🧪 What it detects
 
| Vulnerability | OWASP Top 10:2025 |
|---|---|
| SQL Injection | A05: Injection |
| Cross-Site Scripting (XSS) | A05: Injection |
| Server-Side Template Injection (SSTI) | A05: Injection |
| Security Misconfiguration | A02: Security Misconfiguration |
 
## 🚀 Quick start
 
Requires Python 3.11 or later.
 
```bash
git clone https://github.com/cyberhavik/Defendrix.git
cd Defendrix
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python main.py
```
 
Threat intelligence needs API credentials, set as environment variables.
 
<!-- List the exact variable names here. -->
 
## 🖱️ Usage
 
1. Enter the URL of a target you are authorised to test.
2. Start the scan.
3. Review the attack surface summary and findings.
4. Open the HTML report.
 
## ⚙️ How it works
 
```mermaid
flowchart TD
    A[PySide6 GUI] --> B[Scanner engine]
    B --> C[Crawler and surface mapper]
    C --> D[Mutation engine and vulnerability modules]
    D --> E[Response analyser]
    E --> F[Severity and confidence classifier]
    F --> G[Threat intelligence]
    G --> H[HTML report]
```
 
The scanning engine is independent of the user interface.
 
Detection looks at error patterns, payload reflection, response length changes and behaviour. Multiple mutations are used to set the confidence score.
 
**Stack:** Python, PySide6, requests, BeautifulSoup, QThread, PyInstaller
 
## 📦 Build an executable
 
```bash
pip install pyinstaller
pyinstaller --onefile --noconsole --collect-all PySide6 main.py
```
 
The output is in `dist/`.
 
## 🚧 Limitations
 
- No full JavaScript rendering
- No automated BOLA detection
- No out-of-band (OAST) validation
- No distributed scanning
- Partial OWASP Top 10 coverage
 
Always verify findings manually.
 
## 🗺️ Roadmap
 
- JavaScript-aware crawling
- Authenticated scanning
- Access control tests
- Wider OWASP coverage
- CI/CD integration
 
