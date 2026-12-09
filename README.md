
# Local Microfinance Demo Application

## Project Description

This is a local Flask-based microfinance demo
application created for educational security testing.

It includes:
- User registration
- User login
- Borrower listing
- Borrower profile viewing
- Sample borrower JSON data

## Technology Stack

- Python 3
- Flask
- Virtual Environment
- JSON
- Git

## Environment Setup

Clone or download the project.

Navigate to the project directory:

```bash
cd microfinance-lab
```

Create a virtual environment:

```bash
python3 -m venv venv
```

Activate the environment:

```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Run Application

Start the application:

```bash
python3 app.py
```

Open browser:

http://127.0.0.1:5000

## Application Routes

- / - Home
- /register - Registration
- /login - Login
- /borrowers - Borrower list
- /borrower/1 - Borrower profile example
- /logout - Logout

## Sample Data

The data/borrowers.json file contains
10 fictional borrower records.

## Security Testing Environment

This application is intended for local
educational security testing only.

Testing is restricted to the authorized
local lab environment.

## Disclaimer

This is a demonstration application.
It does not process real financial data
or perform actual financial transactions.

## STRIDE Threat Modeling Assessment

A security threat modeling assessment was performed on the Flask-based Microfinance Demo Application using the STRIDE methodology.

### Assessment Scope

- Application architecture review
- Identification of critical assets
- STRIDE-based threat identification
- Risk severity assessment
- Existing security controls review
- Recommended security mitigations

### Deliverables

| Deliverable | File |
|---|---|
| Threat Model Report | [threat-model.md](threat-model/threat-model.md) |
| Final PDF Report | [threat_model.pdf](threat-model/threat_model.pdf) |
| Threat Model Diagram (PNG) | [threat_model.png](threat-model/diagrams/threat_model.png) |
| Editable Diagram (draw.io) | [threat_model.drawio](threat-model/diagrams/threat_model.drawio) |

### Assessment Limitations

This assessment was based on source-code review and documentation. No live penetration testing, production scanning, or system configuration changes were performed. Identified threats and recommended mitigations require further validation and implementation.
