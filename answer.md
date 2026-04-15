# Healthcare Data Ethics & PII Assignment

## Task 1 — Classify and Handle PII Fields

| Field | Classification | Action | Justification |
| :--- | :--- | :--- | :--- |
| **full_name** | Direct PII | **Drop** | Personal names are not needed for research and risk patient privacy. |
| **email** | Direct PII | **Drop** | Contact info is unnecessary and must be removed to prevent tracking. |
| **date_of_birth** | Indirect PII | **Generalize** | Convert exact dates to "Age Groups" or "Birth Year" to keep data useful but private. |
| **zip_code** | Indirect PII | **Mask** | Show only the first 3 digits (e.g., 400xxx) to provide regional data without pinpointing homes. |
| **job_title** | Indirect PII | **Pseudonymize** | Use broad categories (e.g., "Medical Staff") to prevent identifying people with unique jobs. |
| **diagnosis_notes** | Indirect PII | **Redact** | Must be scanned to remove any names or dates accidentally written by doctors. |

## Task 2 — Audit the API Script for Ethical Compliance

### Violation 1: Hardcoded API Key
**Problem:** The `API_KEY` is written directly in the code. If this code is public, anyone can steal the key and use the company's resources.
**Corrected Code:**
```python
import os
# Load the key from an environment variable for security
API_KEY = os.getenv("HEALTH_API_KEY")