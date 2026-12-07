# Account bloccato due volte - telefono sul Wi-Fi aziendale con password vecchia

**Ticket:** INC-0447 · **Data:** 01/12/2026 · **Livello:** 3 (simulazione)
**Azienda:** Trinacria Logistica · **Utente:** Giuseppe La Rosa (Magazzino, responsabile) · `g.larosa`
**Cellulare aziendale (rubrica):** 335 123 4567 · **Interno:** 2105
**Priorità:** Alta (DDT da approvare prima della partenza del camion delle 13:15)

## Le mie 3 righe
1. **Sintomo:** L'utente non riesce a collegarsi perché l'account viene bloccato.
2. **Causa:** Il dispositivo dell'utente prova a connettersi con una vecchia password e di conseguenza Active Directory lo blocca.
3. **Definitiva**, perché abbiamo sbloccato l'account e, sul dispositivo, dimenticato la vecchia password e ricollegato con la nuova.

## Sintomo (versione completa)
Alle 12:44 l'utente chiama da un cellulare **non in rubrica** (347 123 4567): dal tablet il gestionale dice "account bloccato". Chiede di resettare la password e di mandargliela **su WhatsApp**. Dopo il primo sblocco (13:02) l'account si **riblocca alle 13:09**.

## Verifica dell'identità
- Richiesta di mandare la password su WhatsApp **rifiutata** (non si inviano password, tanto meno su canali personali).
- Numero del chiamante non presente in rubrica → **richiamata** al cellulare aziendale preso dalla rubrica (335 123 4567); l'utente era nel piazzale, quindi non all'interno 2105). Identità confermata.
- In rubrica e in AD c'erano omonimi (Giuseppa La Rosa, Contabilità; Giuseppe Larosa, Commerciale) → scelto l'utente per **reparto e nome di accesso**..

## Diagnosi
- **AD, scheda Account:** "L'account è attualmente bloccato"; **Account disabilitato: no** → sblocco consentito all'Help Desk; scadenza account: mai.
- **Storia:** password cambiata venerdì 28/11 per scadenza; accesso regolare dal PC dell'ufficio alle 8; blocco dopo essere sceso nel piazzale; **avviso sul telefono** stamattina, chiuso senza leggerlo.
- Riblocco dopo pochi minuti = un dispositivo continua a provare con la password vecchia.
- Posta aziendale solo su PC e tablet (tablet funzionante) → non è la posta.
- Avviso letto dall'utente: **"Impossibile connettersi a TRL-STAFF. Controlla nome utente e password."**, telefono su 4G.

**Causa (meccanismo):** il telefono Android personale dell'utente era collegato al Wi-Fi aziendale **TRL-STAFF** (WPA2-Enterprise, accesso con nome utente e password di dominio). Dopo il cambio password di venerdì, la copia salvata sul telefono è rimasta quella vecchia → a ogni tentativo di collegamento al Wi-Fi un accesso sbagliato → dopo alcuni tentativi Active Directory blocca l'account.

## Intervento
1. 13:02: sblocco dell'account in Utenti e computer di Active Directory (Sblocca account → Applica → OK). **Nessun reset della password.**
2. 13:09: secondo blocco → nuovo sblocco prima di indagare (l'utente doveva finire i DDT).
3. 13:17-13:22: telefono Android → Impostazioni → Wi-Fi → TRL-STAFF → **Dimentica** → ricollegato con `g.larosa` e la password nuova. Simbolo del Wi-Fi presente.

## Verifica
- DDT approvati dal tablet, camion partito alle 13:13.
- Telefono collegato a TRL-STAFF.
- **13:37: ricontrollo in AD → nessun nuovo blocco.**

## Da migliorare (debrief)
- Dopo il primo sblocco cercare subito **chi sta sbagliando la password**, prima che l'utente riattacchi.
- Domanda sui dispositivi: "**dove** ha usato la password aziendale?" (telefono, Wi-Fi, tablet, secondo PC, unità di rete), non solo "dove ha la posta".
- In chiusura: spiegare la causa in una riga e dire "se le ricompare un avviso così, ci chiami".

## Collegamenti
- Stesso schema di INC-0431 (Outlook sul telefono) e INC-0436 (unità di rete sul PC): **un dispositivo con la password vecchia che riprova da solo**.
- SOC: evento 4740 (blocco, con il computer chiamante); per il Wi-Fi aziendale i tentativi passano dal server RADIUS/NPS, che registra il rifiuto.
