# 🏢 Configurazione Progetto Non Commerciale

## 📋 Panoramica

Questa guida spiega come configurare e gestire **QR Menu** come **progetto personale non commerciale**, senza necessità di Partita IVA o ragione sociale.

---

## ✅ Vantaggi Approccio Non Commerciale

### Per Individui Senza P.IVA

- ✅ **Nessuna apertura P.IVA richiesta**
- ✅ **Nessun costo di gestione contabile**
- ✅ **Nessuna dichiarazione IVA**
- ✅ **Nessuna iscrizione Camera di Commercio**
- ✅ **Progetto a costo zero** (hosting gratuito/low-cost)

### Caso d'Uso Ideale

- 🎓 **Progetti educativi/portfolio**
- 🧪 **Sperimentazione tecnologica**
- 🤝 **Servizio gratuito per comunità locale**
- 📊 **Beta testing pubblico**
- 💼 **Sviluppo competenze per CV**

---

## ⚠️ Limitazioni

### Cosa NON Puoi Fare

❌ **Vendere servizi** - Nessun abbonamento a pagamento  
❌ **Pubblicità a pagamento** - No revenue da ads  
❌ **Transazioni commerciali** - No e-commerce  
❌ **Fatturazione** - Non puoi emettere fatture  

### Cosa Puoi Fare

✅ **Offrire gratuitamente** - Servizio completamente free  
✅ **Accettare donazioni volontarie** - Fino a ~€5.000/anno senza P.IVA  
✅ **Inserire link sponsor** - Senza costi/revenue diretti  
✅ **Testare in beta** - Con disclaimer appropriati  

---

## 📜 Obblighi Legali (Anche Senza P.IVA)

### ✅ GDPR - Privacy Europea

**Obbligatorio anche per progetti non commerciali che trattano dati personali.**

#### Dati Raccolti da QR Menu:
- Email (registrazione admin/utenti)
- Indirizzo IP (log accessi)
- Cookie di sessione (autenticazione)

#### Documenti Necessari:
- ✅ **Privacy Policy** - Implementata in `/privacy`
- ✅ **Cookie Policy** - Implementata in `/cookie-policy`
- ✅ **Informativa consenso** - Nei form di registrazione

#### Diritti Utente da Garantire:
- Accesso ai dati
- Rettifica
- Cancellazione ("diritto all'oblio")
- Portabilità
- Revoca consenso

### ⚖️ Normativa Italiana

#### Cookie Law (Garante Privacy 229/2021)
- ✅ Informativa cookie chiara
- ✅ Consenso esplicito per cookie non tecnici
- ✅ Possibilità di rifiuto

#### Trasparenza Servizio (D.lgs. 70/2003 Art. 7)
- ✅ Nome titolare
- ✅ Email contatto
- ✅ Dichiarazione "Non commerciale"

---

## 🛡️ Limitazione Responsabilità

### Disclaimer Obbligatori

Nel nostro caso abbiamo aggiunto ai **Terms of Service** (`/terms`):

```markdown
## 6. Servizio Gratuito - Non Commerciale

6.1 Il Servizio è offerto gratuitamente come progetto personale/educativo.

6.2 NON È GARANTITA:
- Disponibilità continuativa
- Service Level Agreement (SLA)
- Supporto tecnico dedicato
- Manutenzione regolare

6.3 Il titolare si riserva il diritto di:
- Terminare il servizio senza preavviso
- Modificare funzionalità in qualsiasi momento
- Interrompere temporaneamente per manutenzione

6.4 L'utente accetta di utilizzare il Servizio "così com'è" (AS IS),
senza garanzie di alcun tipo.
```

### Perché È Importante

✅ **Protegge da richieste di risarcimento**  
✅ **Chiarisce la natura sperimentale**  
✅ **Gestisce aspettative utenti**  
✅ **Copre interruzioni tecniche**  

---

## 💰 Donazioni e Sostenibilità

### Donazioni Volontarie (Consentite)

**Senza P.IVA puoi accettare donazioni fino a ~€5.000/anno** (redditi occasionali).

#### Piattaforme Consigliate:
- ☕ **Buy Me a Coffee** - https://buymeacoffee.com
- 💙 **Ko-fi** - https://ko-fi.com
- 💸 **PayPal.me** - Donazioni dirette
- 🎁 **GitHub Sponsors** - Se progetto open source

#### Dichiarazione Fiscale:
- < €5.000/anno: Nessuna dichiarazione necessaria (redditi occasionali)
- \> €5.000/anno: Dichiarazione redditi, possibile necessità P.IVA

#### Esempio Footer:
```html
<p>Questo progetto è gratuito. Se lo trovi utile, puoi offrirmi un caffè! ☕</p>
<a href="https://buymeacoffee.com/tuonome">Supporta il progetto</a>
```

### Sponsorizzazioni (Zona Grigia)

❓ **Link sponsor gratuiti** - OK (senza compenso)  
❌ **Sponsorizzazioni pagate** - Richiede P.IVA  
❓ **Affiliate marketing** - Dipende da volume, consulta commercialista  

---

## 🏗️ Configurazione QR Menu

### 1. Personalizza Legal Pages

#### File da Modificare:
- `templates/privacy_policy.html`
- `templates/cookie_policy.html`
- `templates/terms_of_service.html`
- `templates/legal_notes.html`

#### Dati da Inserire:
```html
Titolare: [TUO NOME E COGNOME]
Email: [TUA EMAIL PERSONALE]
Tipo: Persona fisica - Progetto personale non commerciale
```

#### Dati da RIMUOVERE:
- ❌ P.IVA / Codice Fiscale
- ❌ REA (Registro Economico Amministrativo)
- ❌ PEC (Posta Elettronica Certificata)
- ❌ Sede legale formale
- ❌ Capitale sociale

### 2. Aggiungi Disclaimer Prominenti

**In tutte le pagine legali:**

```html
<div class="warning-box">
  <strong>🚧 PROGETTO IN SVILUPPO - NON COMMERCIALE</strong>
  <p>
    Questo è un progetto personale/educativo offerto gratuitamente.
    Non ci sono garanzie di servizio. Utilizzo a proprio rischio.
  </p>
</div>
```

### 3. Configura Footer

**In tutti i template pubblici (`admin.html`, `login.html`, `public_menu.html`, ecc.):**

```html
<footer>
  <p>© 2026 QR Menu - Progetto Non Commerciale</p>
  <p>
    <a href="/privacy">Privacy Policy</a> •
    <a href="/cookie-policy">Cookie Policy</a> •
    <a href="/terms">Termini e Condizioni</a> •
    <a href="/legal">Note Legali</a>
  </p>
</footer>
```

---

## 🔄 Quando Passare a Commerciale

### Quando Serve P.IVA

Considera l'apertura P.IVA se:

1. **Revenue > €5.000/anno** (anche da donazioni)
2. **Attività continuativa** (non occasionale)
3. **Vendita servizi a pagamento**
4. **Abbonamenti/piani premium**
5. **Fatturazione necessaria**
6. **Sponsorizzazioni pagate regolari**

### Tipologie P.IVA per SaaS

- **Regime Forfettario** (< €85.000/anno)
  - Tassazione agevolata 5-15%
  - Contabilità semplificata
  - No IVA in fattura
  
- **Regime Ordinario** (> €85.000/anno o scelta)
  - IVA 22% in fattura
  - Detrazioni complete
  - Contabilità complessa

### Costi Annui Stimati

- Commercialista: €800-1.500/anno
- INPS (contributi): ~€3.800/anno (minimo)
- Camera di Commercio: ~€100/anno
- Software gestione: €200-500/anno

**Totale: ~€5.000-6.000/anno**

---

## 📋 Checklist Compliance Non Commerciale

### Setup Iniziale
- [x] Privacy Policy creata e personalizzata
- [x] Cookie Policy creata
- [x] Terms of Service con disclaimer
- [x] Legal Notes con dati personali
- [x] Footer con link legali
- [x] Disclaimer "Non Commerciale" prominente
- [x] Email di contatto funzionante

### Gestione Dati
- [ ] Database con password sicure
- [ ] Backup regolari
- [ ] Certificati SSL/TLS attivi
- [ ] Log accessi protetti
- [ ] Procedura cancellazione dati utente

### Comunicazione
- [ ] Chiarire natura beta/sperimentale
- [ ] Gestire aspettative disponibilità
- [ ] Rispondere entro 72h a richieste privacy
- [ ] Informare in caso di data breach

### Opzionale (Ma Consigliato)
- [ ] GitHub repository pubblico (trasparenza)
- [ ] Changelog pubblico
- [ ] Status page per downtime
- [ ] Email backup/amministratore

---

## 🔗 Risorse Utili

### Normative
- [GDPR - Testo completo](https://eur-lex.europa.eu/eli/reg/2016/679/oj)
- [Garante Privacy Italia](https://www.garanteprivacy.it/)
- [Provvedimento Cookie 229/2021](https://www.garanteprivacy.it/web/guest/home/docweb/-/docweb-display/docweb/9677876)

### Hosting Gratuito/Low-Cost
- Railway.app (€5/mese con $5 gratuiti)
- Vercel (free tier generoso)
- Google Cloud Run (pay-per-use, ~€0 per progetti piccoli)
- Fly.io (3 VM gratuite)

### Tool Privacy
- [Privacy Policy Generator](https://www.iubenda.com/en)
- [Cookie Consent](https://www.cookiebot.com/en/)

---

## ❓ FAQ

### 1. Posso davvero offrire il servizio gratis senza P.IVA?
**Sì**, purché:
- Non ci sia scambio di denaro
- Sia chiaramente dichiarato "Non Commerciale"
- Tu rispetti GDPR per i dati raccolti

### 2. E se ricevo donazioni?
Fino a ~€5.000/anno sono considerate redditi occasionali, non serve P.IVA.  
Oltre, consulta un commercialista.

### 3. GDPR si applica anche a me?
**Sì**, se raccogli dati personali (email, IP, cookie), GDPR si applica indipendentemente da P.IVA.

### 4. Posso inserire pubblicità Google Ads?
**Zona grigia**. Se è per coprire costi hosting (pochi €/mese), probabilmente OK.  
Se diventa reddito significativo, consulta commercialista.

### 5. Cosa succede se supero €5.000 di donazioni?
Devi:
1. Aprire P.IVA
2. Dichiarare redditi
3. Aggiornare documenti legali (da "persona fisica" a "professionista")
4. Emettere fatture/ricevute

### 6. Posso avere utenti business che usano il servizio gratuitamente?
**Sì**, finché:
- Non pagano
- Accettano i termini "AS IS" senza SLA
- Sanno che è un progetto beta

### 7. Serve PEC?
**No** per individui. PEC è obbligatoria solo per:
- Società (S.r.l., S.p.A.)
- Ditte individuali con dipendenti
- Professionisti iscritti ad albi

### 8. Posso collaborare con altri sviluppatori?
**Sì**, finché:
- Anche loro non ricevono compensi (o rientrano in occasionale)
- Sono chiari ruoli e responsabilità
- Tutti firmano consenso GDPR se accedono a dati

---

## ✉️ Contatti

**Titolare Progetto**  
Francesco Giglio  
📧 Email: giglio.francesco@outlook.com  
🌐 GitHub: https://github.com/gigliofr/qr-menu

---

**Ultimo aggiornamento:** Marzo 2026  
**Versione:** 1.0  
**Licenza documentazione:** CC BY 4.0
