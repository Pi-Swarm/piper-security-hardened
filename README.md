# 🛡️ Piper TTS: Security Hardened Edition (by Pi Swarm)

This is a security-enhanced version of the official Piper Text-to-Speech engine. Pi Swarm has audited and patched the built-in HTTP server to prevent resource exhaustion and unauthorized access.

---

## 🚀 Why use this version?
- **DoS Protection:** Integrated Rate-Limiting for the HTTP server.
- **Input Sanitization:** Hardened voice configuration loading to prevent path traversal.
- **Pi Swarm Audited:** Verified codebase for sovereign deployment.

## 🛠️ How to Run
```bash
# Install the security-hardened package
git clone https://github.com/Pi-Swarm/piper-security-hardened.git
cd piper-security-hardened
pip install .

# Start the server with security layers
python3 -m piper.http_server --port 5000
```

---
*Secured by Pi Swarm | The Voice of Sovereign AI.*
