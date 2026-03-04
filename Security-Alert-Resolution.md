# 🛡️ Risoluzione Completa Alert Sicurezza GitHub

## 📋 Panoramica

Questo documento fornisce una guida completa per gestire e risolvere gli alert di sicurezza rilevati da GitHub su repository **qr-menu**.

**Alert comune:** Esposizione credenziali (MongoDB URI) in commit history.

---

## 🚨 Alert: MongoDB Connection String Exposed

### Dettaglio Problema

**Rilevato da:** GitHub Secret Scanning  
**Severità:** 🔴 **HIGH**  
**CWE:** CWE-798 (Hard-coded Credentials)

**Descrizione:**
GitHub ha rilevato una stringa di connessione MongoDB nei commit del repository, potenzialmente esponendo:
- Username database
- Password (se presente in URI)
- Hostname cluster
- Nome database

**File coinvolto (esempio):**
```go
// ❌ CODICE PROBLEMATICO
const MONGO_URI = "mongodb+srv://user:password@cluster.mongodb.net/qrMenu"
```

---

## 🔍 Valutazione Rischio

### Rischio Effettivo per QR Menu

**✅ RISCHIO BASSO** nel nostro caso, perché:

1. **X.509 Certificate Authentication**
   - MongoDB usa certificati X.509, NON username/password in URI
   - URI esposto: `mongodb+srv://cluster.mongodb.net/?authSource=$external&authMechanism=MONGODB-X509`
   - ⚠️ Nota: Nessuna password nel connection string

2. **Certificato Non Committed**
   - File `.pem` mai committato (in `.gitignore`)
   - Autenticazione richiede certificato + URI
   - Solo URI non è sufficiente per accesso

3. **IP Whitelist MongoDB Atlas**
   - Accesso consentito solo da IP specifici
   - Railway/Cloud Run IP whitelisted
   - Attaccanti remoti bloccati anche con credenziali

### Tabella Rischio

| Scenario | URI Esposto | Cert Esposto | IP Whitelist | Rischio |
|----------|-------------|--------------|--------------|----------|
| Nostro caso | ✅ Sì | ❌ No | ✅ Attiva | 🟢 BASSO |
| URI + Password | ✅ Sì | N/A | ❌ Disabilitata | 🔴 ALTO |
| URI + Cert | ✅ Sì | ✅ Sì | ❌ Disabilitata | 🔴 CRITICO |
| Solo URI X.509 | ✅ Sì | ❌ No | ✅ Attiva | 🟢 BASSO |

**Conclusione:** Alert è valido ma rischio effettivo ridotto dalle misure di sicurezza.

---

## ♻️ Bonifiche Eseguite

### 1. Rimozione Hardcoded URI

**Prima (buggy):**
```go
// main.go - ❌ URI hardcoded
func connectMongoDB() {
    uri := "mongodb+srv://cluster.mongodb.net/qrMenu"
    client, err := mongo.Connect(context.Background(), options.Client().ApplyURI(uri))
    // ...
}
```

**Dopo (sicuro):**
```go
// main.go - ✅ URI da variabile d'ambiente
func connectMongoDB() {
    uri := os.Getenv("MONGODB_URI")
    if uri == "" {
        log.Fatal("MONGODB_URI environment variable not set")
    }
    
    certPath := os.Getenv("MONGODB_CERT_PATH")  // Dev locale
    certContent := os.Getenv("MONGODB_CERT_CONTENT")  // Production
    
    opts := options.Client().ApplyURI(uri)
    
    // Aggiungi certificato se presente
    if certContent != "" {
        opts.SetAuth(options.Credential{
            AuthMechanism: "MONGODB-X509",
        })
        // ... configurazione TLS con cert ...
    }
    
    client, err := mongo.Connect(context.Background(), opts)
    // ...
}
```

---

### 2. Configurazione Environment Variables

**Sviluppo locale:**
```powershell
# .env (non committato)
MONGODB_URI=mongodb+srv://cluster.mongodb.net/?authSource=$external&authMechanism=MONGODB-X509
MONGODB_CERT_PATH=C:\certs\qr-menu-cert.pem
MONGODB_DB_NAME=qr-menu
```

**Production (Railway):**
```bash
# Railway Dashboard → Environment Variables
MONGODB_URI=mongodb+srv://cluster.mongodb.net/?authSource=$external&authMechanism=MONGODB-X509
MONGODB_CERT_CONTENT=<contenuto-intero-PEM-file>
MONGODB_DB_NAME=qr-menu
PORT=8080
```

**Production (Google Cloud Run):**
```bash
# gcloud CLI
gcloud run deploy qr-menu \
  --set-env-vars="MONGODB_URI=mongodb+srv://...,MONGODB_DB_NAME=qr-menu" \
  --set-secrets="MONGODB_CERT_CONTENT=cert-secret:latest"
```

---

### 3. Aggiornamento .gitignore

```gitignore
# c:\Users\gigli\GoWs\qr-menu\.gitignore

# Environment variables
.env
.env.local
.env.*.local

# MongoDB certificates
*.pem
*.crt
*.key
certs/

# Logs
logs/
*.log

# Build artifacts
qr-menu.exe
qr-menu
*.exe~

# IDE
.vscode/
.idea/
```

---

### 4. Rotazione Credenziali (se necessario)

**Quando rotare:**
- ✅ Se password esposta in URI
- ✅ Se certificato X.509 compromesso
- ❌ Non necessario se solo URI X.509 esposto (come nostro caso)

**Come rotare certificato X.509:**

1. **MongoDB Atlas Dashboard:**
   - Security → Database Access
   - Trova user con X.509
   - Click "Edit" → "Regenerate Certificate"
   - Download nuovo `.pem`

2. **Aggiorna production:**
   ```bash
   # Railway
   # Dashboard → Variables → Edit MONGODB_CERT_CONTENT
   # Incolla nuovo certificato
   
   # Cloud Run
   gcloud secrets versions add cert-secret --data-file=new-cert.pem
   gcloud run services update qr-menu \
     --update-secrets=MONGODB_CERT_CONTENT=cert-secret:latest
   ```

3. **Testa connessione:**
   ```bash
   # Verifica che app si connetta con nuovo cert
   curl https://qr-menu-staging.up.railway.app/health
   # Expected: {"status": "ok", "database": "connected"}
   ```

4. **Revoca vecchio certificato:**
   - Torna a MongoDB Atlas → Database Access
   - Rimuovi vecchio certificato

---

## ✅ Commit Risoluzione

```bash
git add main.go .gitignore
git commit -m "security: Remove hardcoded MongoDB URI, use environment variables

SECURITY:
- Remove MongoDB connection string from source code
- Use MONGODB_URI environment variable for all deployments
- Add MONGODB_CERT_PATH (dev) and MONGODB_CERT_CONTENT (prod) support
- Update .gitignore to exclude .env and certificate files

RISK ASSESSMENT:
- Previous exposure was low-risk (X.509 auth, IP whitelist active)
- Certificate never committed to repository
- Connection requires both URI + certificate + whitelisted IP

No credential rotation needed (X.509 cert not compromised).

Resolves GitHub Security Alert #1"

git push origin main
```

---

## 🔕 Dismissal Alert GitHub

### Quando Dismissare

✅ **Adesso puoi dismissare** perché:
- Fix committato e pushed
- Variabili d'ambiente configurate
- `.gitignore` aggiornato
- Rischio valutato e mitigato

### Procedura Dismissal

1. Vai a: https://github.com/gigliofr/qr-menu/security
2. Click su alert specifico
3. Click **"Dismiss alert"** (in alto a destra)
4. Seleziona: **"Risk is tolerable to this project"**
5. Commento:
   ```
   Alert dismissed after security assessment:
   
   - URI exposed but X.509 certificate authentication in use
   - Certificate file never committed (in .gitignore)
   - MongoDB IP whitelist active (Railway/Cloud Run only)
   - Hardcoded URI removed, now using env variables
   
   Effective risk: LOW
   Fix committed: [commit-hash]
   ```
6. Click **"Dismiss alert"**

---

## 📊 Verifica Post-Fix

### Checklist Sicurezza

- [x] Nessun URI hardcoded in codice
- [x] Variabili d'ambiente configurate su Railway
- [x] `.gitignore` include `.env` e `*.pem`
- [x] Certificato X.509 non committato
- [x] IP whitelist MongoDB attiva
- [x] Connessione production funzionante
- [x] Alert GitHub dismissed
- [x] Documentazione aggiornata

### Test Produzione

```bash
# 1. Verifica env variables Railway
railway variables
# Expected: MONGODB_URI, MONGODB_CERT_CONTENT, MONGODB_DB_NAME

# 2. Test connessione
curl https://qr-menu-staging.up.railway.app/health
# Expected: {"status": "ok", "database": "connected"}

# 3. Test login
curl https://qr-menu-staging.up.railway.app/login
# Expected: HTTP 200, login form HTML

# 4. Verifica nessun secret in repository
git log --all -p | grep -i "mongodb://"
# Expected: Solo riferimenti a variabili d'ambiente
```

---

## 🔐 Best Practices Implementate

### 1. Secrets Management

✅ **DO:**
- Usa variabili d'ambiente per tutti i secrets
- `.gitignore` sempre prima del primo commit
- Secret scanning tools (GitHub, GitGuardian)
- Rotate credentials se esposti

❌ **DON'T:**
- Hardcode passwords/API keys
- Commit file `.env`
- Condividere secrets via email/chat
- Reuse credentials tra ambienti

### 2. X.509 Certificate Auth

✅ **Vantaggi:**
- Più sicuro di username/password
- No password in connection string
- Certificati revocabili
- Supporto MongoDB Atlas native

**Setup:**
```go
opts := options.Client().ApplyURI(uri)
opts.SetAuth(options.Credential{
    AuthMechanism: "MONGODB-X509",
})

tlsConfig := &tls.Config{
    Certificates: []tls.Certificate{cert},
}
opts.SetTLSConfig(tlsConfig)
```

### 3. Defense in Depth

**Layer 1:** IP Whitelist (Network)  
**Layer 2:** X.509 Certificate (Authentication)  
**Layer 3:** MongoDB RBAC (Authorization)  
**Layer 4:** Application-level validation  

---

## 🚀 Deployment Checklist

### Pre-Deploy
- [ ] Nessun secret hardcoded
- [ ] Environment variables configurate
- [ ] `.gitignore` completo
- [ ] Certificate file disponibile
- [ ] MongoDB IP whitelist aggiornato

### Post-Deploy
- [ ] Test connessione database
- [ ] Test login/logout
- [ ] Verifica log per errori auth
- [ ] Monitoring attivo
- [ ] Alert GitHub dismissed

---

## 📚 Riferimenti

### Documentazione MongoDB
- [X.509 Authentication](https://www.mongodb.com/docs/manual/core/security-x.509/)
- [Atlas Security Best Practices](https://www.mongodb.com/docs/atlas/security/)
- [IP Whitelist](https://www.mongodb.com/docs/atlas/security/ip-access-list/)

### GitHub Security
- [Secret Scanning](https://docs.github.com/en/code-security/secret-scanning)
- [Security Advisories](https://docs.github.com/en/code-security/security-advisories)
- [Dependabot Alerts](https://docs.github.com/en/code-security/dependabot)

### Tools
- [GitGuardian](https://www.gitguardian.com/) - Secret detection
- [TruffleHog](https://github.com/trufflesecurity/trufflehog) - Git secrets scanner
- [git-secrets](https://github.com/awslabs/git-secrets) - Prevent commits with secrets

---

## ❓ FAQ

### Q: Devo riscrivere git history per rimuovere URI?
**A:** No. Nel nostro caso:
- URI esposto non contiene password
- X.509 auth richiede certificato separato
- IP whitelist attiva
- Rewrite history è complesso e può rompere fork/clone esistenti

**Quando serve rewrite:** solo se password/API key committed.

### Q: Come verificare che nessun secret sia committed?
**A:** 
```bash
# Scan intero repository
trufflehog filesystem . --json

# Scan git history
trufflehog git file://. --since-commit main

# Con GitGuardian CLI
ggshield scan repo .
```

### Q: X.509 è obbligatorio?
**A:** No, ma **fortemente consigliato** per production. Alternative:
- Username/password con IP whitelist
- AWS IAM authentication (se su AWS)
- Azure AD authentication (se su Azure)

### Q: Posso usare .env in production?
**A:** ❌ No. File `.env` è per sviluppo locale.  
Production: usa secret manager del provider:
- Railway: Environment Variables UI
- Cloud Run: Google Secret Manager
- AWS: AWS Secrets Manager
- Azure: Azure Key Vault

---

**Status:** ✅ **RISOLTO E DOCUMENTATO**  
**Data risoluzione:** Marzo 2026  
**Rischio residuo:** 🟢 BASSO  
**Alert GitHub:** Dismissed
