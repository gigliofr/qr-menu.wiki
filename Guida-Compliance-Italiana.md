# ⚖️ Guida Compliance Legale Italiana - QR Menu

## 📋 Sommario Esecutivo

Questa guida fornisce un **framework completo** per la conformità legale del progetto **QR Menu** secondo le normative italiane ed europee.

**Ambito:** Progetto personale non commerciale in beta testing  
**Titolare:** Francesco Giglio (persona fisica)  
**Ultimo aggiornamento:** Marzo 2026

---

## 🇪🇺 Normative Europee

### GDPR - Regolamento (UE) 2016/679

**Quando si applica:**
- ✅ Trattamento dati personali di residenti UE
- ✅ Anche per progetti non commerciali
- ✅ Anche per progetti small-scale

**Dati Personali Trattati da QR Menu:**
| Tipologia | Esempi | Base Giuridica |
|-----------|--------|----------------|
| Dati identificativi | Email, nome utente | Consenso esplicito |
| Dati di navigazione | Indirizzo IP, user agent | Legittimo interesse |
| Cookie tecnici | Session token, CSRF | Necessità tecnica |
| Cookie analytics | Google Analytics (se usato) | Consenso esplicito |

#### Articoli Chiave

**Art. 13-14 - Informativa Privacy**
- ✅ Identità titolare
- ✅ Finalità trattamento
- ✅ Base giuridica
- ✅ Destinatari dati
- ✅ Periodo conservazione
- ✅ Diritti interessato

**Implementato in:** `/privacy` (Privacy Policy)

---

**Art. 15-22 - Diritti Interessato**
- ✅ Accesso ai dati
- ✅ Rettifica
- ✅ Cancellazione ("diritto all'oblio")
- ✅ Portabilità
- ✅ Opposizione
- ✅ Revoca consenso

**Come Gestire:**
```go
// Funzione per cancellazione account utente
func DeleteUserData(userID string) error {
    // Elimina da users collection
    // Elimina sessioni attive
    // Elimina log personali
    // Mantieni solo dati anonimi aggregati
}
```

---

**Art. 32 - Sicurezza Trattamento**
- ✅ Password hashing (bcrypt)
- ✅ HTTPS/TLS
- ✅ MongoDB authentication
- ✅ CSRF protection
- ✅ Session management sicuro

---

**Art. 33-34 - Data Breach Notification**
- ⏱️ Notifica al Garante entro **72 ore**
- 📧 Comunicazione agli utenti se alto rischio
- 📝 Registro violazioni

**Procedura QR Menu:**
1. Rilevamento breach
2. Valutazione impatto
3. Contenimento violazione
4. Notifica Garante: protocollo@gpdp.it
5. Comunicazione utenti coinvolti
6. Documentazione incidente

---

### ePrivacy Directive (Direttiva 2002/58/CE)

**Cookies e Tracking**

Recepita in Italia con [Provvedimento Garante 229/2021](https://www.garanteprivacy.it/web/guest/home/docweb/-/docweb-display/docweb/9677876).

**Cookie Tecnici (NO consenso richiesto):**
- ✅ Session cookie
- ✅ CSRF token
- ✅ Load balancing
- ✅ Carrello e-commerce (se implementato)

**Cookie Analytics/Marketing (SI consenso):**
- ❌ Google Analytics
- ❌ Facebook Pixel
- ❌ AdSense
- ❌ Hotjar/tracking

**Implementato in:** `/cookie-policy`

---

## 🇮🇹 Normative Italiane

### D.lgs. 196/2003 - Codice Privacy Italiano

**Integrazioni al GDPR per contesto italiano.**

**Art. 144-145 - Titolare del Trattamento**
- ✅ Identificazione chiara: Francesco Giglio
- ✅ Email contatto: giglio.francesco@outlook.com
- ✅ No DPO richiesto (< 250 dipendenti, no trattamenti su larga scala)

### D.lgs. 70/2003 - Commercio Elettronico

**Art. 7 - Informazioni da Fornire**

Obbligatorio per qualsiasi servizio online:

✅ **Dati Prestatore:**
- Nome e cognome (società per aziende)
- Domicilio/sede
- Email
- Eventuale P.IVA (se applicabile)

**Implementato in:** `/legal` (Legal Notes)

**Esempio QR Menu:**
```markdown
Nome: Francesco Giglio
Tipo: Persona fisica - Progetto personale
Email: giglio.francesco@outlook.com
Sede: Italia
P.IVA: Non applicabile (progetto non commerciale)
Natura: Beta testing - Servizio gratuito sperimentale
```

### Codice Civile - Contratti

**Art. 1341-1342 - Condizioni Generali di Contratto**

**Clausole vessatorie richiedono doppia sottoscrizione:**
- Limitazioni responsabilità
- Facoltà di recesso unilaterale
- Deroghe competenza territoriale
- Clausole penali

**Per progetto non commerciale:**
- ✅ Disclaimer "AS IS" (servizio gratuito senza garanzie)
- ✅ Possibilità terminazione senza preavviso
- ✅ Nessuna obbligazione economica

**Implementato in:** `/terms` (Terms of Service)

---

## 📄 Documenti Legali Obbligatori

### 1. Privacy Policy (/privacy)

**Contenuto Minimo:**
```markdown
1. Identità e contatti del titolare
   - Nome: Francesco Giglio
   - Email: giglio.francesco@outlook.com

2. Tipologie di dati raccolti
   - Email (registrazione)
   - Indirizzo IP (log)
   - Cookie di sessione

3. Finalità del trattamento
   - Autenticazione utenti
   - Gestione account ristoranti
   - Sicurezza sistema

4. Base giuridica
   - Consenso esplicito (email)
   - Legittimo interesse (sicurezza)
   - Necessità contrattuale (erogazione servizio)

5. Destinatari
   - Nessuna cessione a terzi
   - Hosting: Railway / Google Cloud (DPA-compliant)

6. Periodo di conservazione
   - Account attivi: per durata servizio
   - Log: 12 mesi (sicurezza)
   - Account cancellati: 30 giorni

7. Diritti dell'interessato
   - Accesso, rettifica, cancellazione
   - Portabilità, opposizione
   - Reclamo al Garante

8. Contatto Garante Privacy
   - Piazza Venezia 11, 00187 Roma
   - garante@gpdp.it
```

**Status:** ✅ Implementata

---

### 2. Cookie Policy (/cookie-policy)

**Contenuto Minimo:**
```markdown
1. Cosa sono i cookie
   - Spiegazione tecnica

2. Cookie utilizzati
   [Tabella]
   Nome | Tipo | Durata | Finalità | Consenso
   -----|------|--------|----------|----------
   session_token | Tecnico | 1h | Autenticazione | NO
   csrf_token | Tecnico | 1h | Sicurezza | NO
   _ga | Analytics | 2 anni | Statistiche | SI*

   * Se Google Analytics implementato

3. Come disabilitare cookie
   - Istruzioni browser-specific

4. Aggiornamenti policy
   - Data ultima revisione
```

**Status:** ✅ Implementata

---

### 3. Terms of Service (/terms)

**Contenuto Minimo:**
```markdown
1. Oggetto del servizio
   - QR Menu per ristoranti - gestione menu digitali

2. Accettazione termini
   - Uso del servizio implica accettazione

3. Registrazione e account
   - Requisiti (email valida)
   - Responsabilità credenziali

4. Uso consentito/vietato
   - Consentito: gestione menu ristorante
   - Vietato: spam, hacking, rivendita

5. Proprietà intellettuale
   - Copyright template: QR Menu
   - Contenuti utente: proprietà del ristorante

6. Limitazioni responsabilità (IMPORTANTE per non commerciale)
   - Servizio gratuito "AS IS"
   - Nessuna garanzia SLA
   - Possibili interruzioni senza preavviso
   - No risarcimenti

7. Diritto di recesso/terminazione
   - Utente può cancellare account
   - Titolare può terminare servizio

8. Legge applicabile
   - Legge italiana
   - Foro competente: [Città del titolare]

9. Modifiche ai termini
   - Comunicazione via email
```

**Status:** ✅ Implementata

---

### 4. Legal Notes / Note Legali (/legal)

**Art. 7 D.lgs. 70/2003 - Informazioni Obbligatorie**

```markdown
Informazioni sul Titolare del Servizio

Nome e Cognome: Francesco Giglio
Natura Giuridica: Persona fisica
Tipo Attività: Progetto personale non commerciale

Contatti:
Email: giglio.francesco@outlook.com
Repository: https://github.com/gigliofr/qr-menu

Sede Operativa: Italia

Natura del Progetto:
- Servizio NON COMMERCIALE
- Beta testing pubblico
- Offerto gratuitamente
- Senza garanzie di disponibilità

Note:
Questo progetto è sviluppato e mantenuto a titolo personale/educativo.
Non costituisce attività d'impresa.
Non viene richiesta Partita IVA ai sensi della normativa vigente.
```

**Status:** ✅ Implementata

---

## 🔒 Misure di Sicurezza Tecniche

### Art. 32 GDPR - Security by Design

**Implementazioni QR Menu:**

#### 1. Autenticazione
```go
// Password hashing con bcrypt (costo 10)
hashedPassword, _ := bcrypt.GenerateFromPassword([]byte(password), 10)

// Session management
sessionToken := generateSecureToken()
sessionExpiry := time.Now().Add(1 * time.Hour)
```

#### 2. Protezione CSRF
```go
// Token CSRF per ogni form
csrfToken := generateCSRFToken(sessionID)

// Validazione su submit
if !validateCSRFToken(submittedToken, sessionID) {
    return errors.New("CSRF validation failed")
}
```

#### 3. HTTPS Obbligatorio
```go
// Railway/Cloud Run gestiscono SSL/TLS automaticamente
// Redirect da HTTP a HTTPS
```

#### 4. MongoDB Security
```javascript
// Connessione autenticata
mongodb+srv://user:password@cluster/db?retryWrites=true&w=majority

// X.509 TLS certificate (opzionale per maggior sicurezza)
// Role-Based Access Control (RBAC)
```

#### 5. Input Validation
```go
// Sanitize input per prevenire XSS e SQL injection
import "html"

safeInput := html.EscapeString(userInput)
```

#### 6. Rate Limiting (TODO)
```go
// Limita richieste per prevenire brute force
// Es: 5 tentativi login / 15 minuti
```

---

## 📊 Registro Trattamenti (Art. 30 GDPR)

**Obbligatorio per trattamenti sistematici.**

### Trattamento 1: Gestione Account Utenti

| Campo | Valore |
|-------|--------|
| **Finalità** | Autenticazione e gestione ristoranti |
| **Categorie dati** | Email, password (hash), IP |
| **Categorie interessati** | Amministratori ristoranti |
| **Destinatari** | Nessuno (dati non ceduti) |
| **Trasferimenti extra-UE** | No (server UE) |
| **Conservazione** | Durata account + 30gg cancellazione |
| **Misure sicurezza** | bcrypt, HTTPS, MongoDB auth |

### Trattamento 2: Log di Sistema

| Campo | Valore |
|-------|--------|
| **Finalità** | Sicurezza e debugging |
| **Categorie dati** | IP, timestamp, endpoint, user agent |
| **Categorie interessati** | Tutti gli utenti |
| **Destinatari** | Nessuno |
| **Trasferimenti extra-UE** | No |
| **Conservazione** | 12 mesi (poi eliminazione automatica) |
| **Misure sicurezza** | File log protetti, accesso limitato |

---

## 🚨 Procedura Data Breach

### Step 1: Rilevamento (T+0)
- Monitoraggio security alerts
- Notifica utenti/report
- Analisi log anomalie

### Step 2: Contenimento (T+1h)
- Isolamento sistema compromesso
- Revoca credenziali compromesse
- Blocco accessi sospetti

### Step 3: Valutazione (T+6h)
- Quantificazione dati esposti
- Identificazione utenti coinvolti
- Valutazione rischio privacy

### Step 4: Notifica Garante (T+72h)
**Se rischio alto per diritti/libertà interessati.**

**Email:** protocollo@gpdp.it  
**PEC:** protocollo@pec.gpdp.it (se disponibile)

**Contenuto notifica:**
```
Oggetto: Notifica violazione dati personali - Art. 33 GDPR

1. Natura della violazione
2. Data e ora dell'incidente
3. Categorie e numero di interessati coinvolti
4. Categorie e numero di registrazioni dati
5. Conseguenze probabili della violazione
6. Misure adottate o proposte per rimediare
7. Contatti del titolare/DPO
```

### Step 5: Comunicazione Utenti (T+72h)
**Se rischio alto per diritti/libertà.**

**Email agli utenti:**
```
Oggetto: Notifica di sicurezza - QR Menu

Caro utente,

ti informiamo che in data [DATA] abbiamo rilevato un incidente 
di sicurezza che potrebbe aver coinvolto i tuoi dati personali.

Dati potenzialmente interessati: [ELENCO]
Azione consigliata: [CAMBIO PASSWORD / MONITORAGGIO]

Per maggiori informazioni: giglio.francesco@outlook.com

Scuse per l'inconveniente.

Team QR Menu
```

### Step 6: Documentazione
- Registro violazioni (da conservare)
- Analisi root cause
- Miglioramenti implementati

---

## ✅ Checklist Compliance Completa

### Setup Iniziale
- [x] Privacy Policy pubblicata
- [x] Cookie Policy pubblicata
- [x] Terms of Service pubblicati
- [x] Legal Notes pubblicate
- [x] Footer con link alle policy
- [x] Disclaimer "Non Commerciale"
- [x] Email contatto funzionante

### Gestione Dati
- [x] Password hashing (bcrypt)
- [x] HTTPS/TLS attivo
- [x] MongoDB authentication
- [x] CSRF protection
- [x] Session management
- [ ] Backup automatici schedulati
- [ ] Procedura cancellazione account utente
- [ ] Log rotation (12 mesi)

### Consensi
- [ ] Checkbox consenso Privacy in registrazione
- [ ] Cookie banner (se analytics implementato)
- [ ] Link a policy nei form

### Documentazione
- [ ] Registro trattamenti (Art. 30)
- [ ] Procedura data breach documentata
- [ ] DPA (Data Processing Agreement) con hosting provider

### Diritti Utente
- [ ] Form contatto per richieste GDPR
- [ ] Procedura export dati (portabilità)
- [ ] Procedura cancellazione dati
- [ ] Tempo risposta < 30 giorni

### Monitoraggio
- [ ] Security alerts configurati
- [ ] Backup testati regolarmente
- [ ] Revisione policy annuale
- [ ] Aggiornamento documentazione

---

## 📚 Risorse Utili

### Garante Privacy
- **Website:** https://www.garanteprivacy.it/
- **Email:** garante@gpdp.it
- **Telefono:** +39 06 696771
- **Indirizzo:** Piazza Venezia 11, 00187 Roma

### GDPR - Testo Completo
- 🇪🇺 EUR-Lex: https://eur-lex.europa.eu/eli/reg/2016/679/oj
- 🇮🇹 Traduzione italiana: https://www.garanteprivacy.it/regolamentoue

### Provvedimenti Garante
- **Cookie 229/2021:** https://www.garanteprivacy.it/web/guest/home/docweb/-/docweb-display/docweb/9677876
- **Data Breach:** https://www.garanteprivacy.it/temi/data-breach

### Tool e Generator
- Privacy Policy Generator: https://www.iubenda.com/
- Cookie Scanner: https://www.cookiebot.com/
- GDPR Checklist: https://gdprchecklist.io/

---

## ❓ FAQ Legali

### 1. GDPR si applica anche a me senza P.IVA?
**Sì.** GDPR si applica a chiunque tratti dati personali di residenti UE, indipendentemente da:
- Dimensione organizzazione
- Scopo (commerciale o no)
- Sede (anche extra-UE se offri servizi a UE)

### 2. Serve un DPO (Data Protection Officer)?
**No** per QR Menu, perché:
- < 250 dipendenti
- Nessun trattamento su larga scala di dati sensibili
- Progetto personale

Serve DPO per: autorità pubbliche, trattamento massivo di dati sensibili/giudiziari.

### 3. Serve informare il Garante prima di lanciare?
**No.** Non c'è obbligo di notifica preventiva.  
Notifica solo in caso di:
- Data breach (72h)
- Trasferimenti extra-UE non protetti
- Trattamenti ad alto rischio senza misure mitiganti

### 4. Posso usare Google Analytics?
**Sì, ma:**
- Serve cookie banner con consenso esplicito
- Anonimizzazione IP attiva
- Data Retention < 14 mesi
- Considerate le sentenze "Schrems II" su trasferimenti USA

**Alternativa privacy-friendly:** Matomo self-hosted, Plausible, Fathom.

### 5. Quanto tempo devo conservare i dati?
**Principio:** minimo necessario.

QR Menu:
- Account attivi: durata servizio
- Account cancellati: 30 giorni (per recupero accidentale)
- Log sicurezza: 12 mesi
- Backup: sovrascrivere dopo retention period

### 6. Cosa succede se non sono conforme?
**Sanzioni GDPR (Art. 83):**
- Fino a **€20 milioni** o **4% fatturato mondiale**
- Per infrazioni gravi (violazione diritti interessati, data breach non notificato)

**Nella pratica (piccoli progetti):**
- Prime volte: warning, richiesta compliance
- Recidivi: sanzioni proporzionate (centinaia/migliaia €)
- Casi gravi: sanzioni esemplari

### 7. Serve un avvocato?
**Non obbligatorio**, ma consigliato se:
- Tratti dati sensibili (salute, giudiziari, minori)
- Hai utenti corporate con contratti complessi
- Ricevi revenue > €50k/anno
- Espandi internazionalmente

Per QR Menu beta: questa guida + buon senso dovrebbero bastare.

### 8. Legge applicabile se utenti esteri?
Per QR Menu (progetto italiano):
- Privacy: **GDPR** (vale per tutta UE)
- Contratti: **Legge italiana** (indicato in ToS)
- Foro competente: **Italia** (indicato in ToS)

Eccezioni:
- Utenti extra-UE: leggi locali concorrenti
- Clausole consumer: protezioni paese consumatore

---

## 📞 Assistenza Legale

**Per dubbi specifici su QR Menu:**

📧 **Email progetto:** giglio.francesco@outlook.com

**Per consulenza legale professionale:**

Consiglia consulenza con:
- Avvocato specializzato in Privacy/ICT
- Commercialista (per aspetti fiscali P.IVA)
- Consulente GDPR certificato

**Costo medio:** €150-300/ora

---

**Disclaimer:** Questa guida è informativa, non costituisce consulenza legale.  
Per situazioni specifiche, consulta professionisti qualificati.

---

**Documento redatto:** Marzo 2026  
**Autore:** QR Menu Project  
**Versione:** 1.0  
**Ultima revisione:** 04/03/2026
