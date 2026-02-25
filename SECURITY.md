# Security Policy

## Versioni Supportate

| Versione | Supportata |
|---|---|
| 0.1.x-beta | ✅ |
| < 0.1.0 | ❌ |

## Reporting una Vulnerabilità

**Non aprire una Issue pubblica per vulnerabilità di sicurezza.**

1. Invia una email a: security@internet-village.dev
2. Includi: descrizione, passi per riprodurre, impatto potenziale
3. Risponderemo entro **48 ore**
4. Riceverai aggiornamenti ogni **7 giorni**

## Considerazioni di Sicurezza

### Password
- La password è gestita **solo lato client** in questa versione beta
- NON viene inviata a nessun server
- NON viene salvata in localStorage nella versione corrente
- ⚠️ Non usare password personali importanti in questa versione beta

### Chat Privata
- La chat P2P nella versione corrente è **solo UI demo**
- Nessun messaggio viene trasmesso su rete
- La versione 0.2.0 implementerà WebRTC con crittografia end-to-end

### Dati Utente
- Nessun dato viene inviato a server esterni
- Nessun tracking o analytics
- Nessun cookie di terze parti