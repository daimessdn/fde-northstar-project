# Northstar Logistics Delivery Exception Assistant

## Purpose

Northstar Logistics needs a reliable way to handle customer shipment exceptions while respecting delivery policy and approval controls. This project brings order records, support-ticket context, and delivery-exception rules together so support agents can make informed decisions, delayed orders with open high-priority tickets receive human review, and sensitive actions remain approved and authorized.

## Directory overview

- `data/` contains order, support-ticket, and delivery-policy data used by the project.
- `docs/` contains project documentation, including the customer brief.
- `northstar/` contains the Python package implementation.
- `tests/` contains automated tests.
- `evidence/` contains supporting evidence or generated review artifacts.
- `ui/` contains user-interface code or assets.
- `ENVIRONMENT.md` records the local Python and Git environment.

## Activate the virtual environment

On Windows, open PowerShell in the project directory and run:

```powershell
.venv\Scripts\Activate.ps1
python --version
```

If PowerShell blocks script execution, activate from Command Prompt instead:

```bat
.venv\Scripts\activate.bat
python --version
```