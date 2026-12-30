# Site Operations Dashboard (Encrypted GitHub Pages)

- **Security**: All dashboard content and data under `data/site_ops.enc.json` are encrypted client-side with **PBKDF2-HMAC-SHA256 (200,000 iterations) + AES-256-GCM**. No plaintext metrics, SKUs, profit margins, or credentials are stored in this repository.
- **Self-Hosted**: Zero external CDN dependencies after unlock.
- **Access**: Open the GitHub Pages HTTPS URL and enter the viewer passcode.
