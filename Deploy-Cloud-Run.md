# Deploy su Google Cloud Run

## Prerequisiti

```bash
# Installa gcloud CLI
winget install Google.CloudSDK

# Login
gcloud auth login

# Set project
gcloud config set project qr-menu-20241217
```
## Deploy

```bash
gcloud run deploy qr-menu \
  --source . \
  --platform managed \
  --region us-central1 \
  --port 8080 \
  --allow-unauthenticated
```

## Variabili d'Ambiente

Configura su Cloud Console o via CLI:
- MONGODB_URI
- MONGODB_CERT_CONTENT
- MONGODB_DB_NAME