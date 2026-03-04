```markdown
# Deploy su Railway

## Setup

1. Crea account su [Railway.app](https://railway.app)
2. Connetti il repository GitHub
3. Configura variabili d'ambiente:

```bash
MONGODB_URI=your_connection_string
MONGODB_CERT_CONTENT=your_certificate_pem
MONGODB_DB_NAME=qr-menu
PORT=8080
```

4. Deploy automatico ad ogni push su `main`

## URL

Production: https://qr-menu-staging.up.railway.app
```