Detect insecure default configurations in the provided code or configuration files.

Check for:
- Hardcoded secrets, API keys, or default credentials
- Weak cryptographic defaults (e.g. MD5, SHA1, DES, RC4)
- Missing TLS/SSL enforcement
- Permissive CORS or wildcard origins
- Debug mode enabled in production config
- World-readable file permissions
- Insecure default ports or bindings (e.g. 0.0.0.0)
- Missing rate limiting or auth on exposed endpoints

For each finding: show the file/line, explain why it's risky, and provide a hardened replacement.

Source: trailofbits/insecure-defaults skill (VoltAgent/awesome-agent-skills)