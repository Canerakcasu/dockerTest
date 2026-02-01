# DVWA Command Injection Lab

This repository documents the setup and evaluation of the **Command Injection** vulnerability using **Damn Vulnerable Web Application (DVWA)** in a Docker environment.

## 📦 Setup and Run

Start the Docker container:

```powershell
docker run -d -p 8080:80 vulnerables/web-dvwa
```

Access the application:

- http://localhost:8080

Initialize the database:

- Click the **Reset Database** button in the UI.

Default login credentials:

- Username: admin
- Password: password

## 🔍 Vulnerability Evaluation

The Command Injection module was tested by entering `google.com` in the input field.

### Findings

- **Current behavior:** The application executes a `ping` command on the host OS and returns the output in the UI.
- **Security risk:** Because input is not sanitized, command chaining is possible using operators like `;`, `&&`, or `|`.

### Example Payloads

> Note: This repository is for education/analysis only.

- `127.0.0.1; cat /etc/passwd`
- `127.0.0.1; whoami`

## ✅ Summary

DVWA’s Command Injection module can introduce critical risks when input validation is missing. This write-up shows how the issue manifests and why it matters.