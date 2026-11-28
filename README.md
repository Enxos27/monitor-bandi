# Monitor bandi

Workflow n8n che controlla una lista di portali ufficiali, riconosce i bandi nuovi o aggiornati, li fa valutare a un'IA in base a criteri configurabili e invia una notifica su Telegram solo per quelli compatibili.

Tutte le impostazioni (fonti, criteri, frequenza, canali) stanno in un foglio Google: si modificano senza toccare il workflow né il codice.

Il documento di progetto completo è in [`docs/documento-progetto.pdf`](docs/documento-progetto.pdf).

## Come funziona

1. Un trigger parte ogni ora e legge le impostazioni dal foglio; procede solo all'ora prevista dalla frequenza (default: ogni 8 ore).
2. Legge le fonti attive e le smista per tipo: **RSS**, **HTML**, **PDF** (più un'uscita di riserva per i tipi non riconosciuti).
3. Ogni ramo legge le sue fonti una alla volta e normalizza i risultati in uno schema comune.
4. Un nodo Merge unisce tutto: le fonti con problemi vanno in un riepilogo su Telegram, i bandi proseguono.
5. Per ogni bando si calcola un'impronta (SHA-256) e la si confronta con il registro `stato_bandi`: passano solo i bandi nuovi o modificati, fino a un tetto per giro.
6. Filtro a regole (parole escluse), poi l'IA valuta i bandi a gruppi di 15 e restituisce uno score in JSON con schema controllato.
7. Regole finali (scadenza minima, importo minimo, soglia dello score) e notifica su Telegram.

Un secondo workflow, `Gestione errori`, notifica su Telegram qualsiasi errore imprevisto del workflow principale.

## Contenuto della repo

```
monitor-bandi/
├── README.md
├── docs/
│   └── documento-progetto.pdf        documento di progetto
├── workflows/
│   ├── monitor-bandi.json            workflow principale
│   └── gestione-errori.json          workflow degli errori
├── config/
│   ├── config_bandi_template.xlsx    foglio di configurazione (Fonti, Criteri, Impostazioni, Canali)
│   └── stato_bandi_template.xlsx     registro dei bandi visti (solo intestazioni)
└── screenshots/                      screenshot del workflow, dei fogli e delle notifiche
```

## Requisiti

- n8n self-hosted (testato in Docker, versione 2.x)
- un account Google con Google Sheets e Google Drive API abilitate (credenziale OAuth2 in n8n)
- un bot Telegram e il chat ID di destinazione
- una chiave API di Google AI Studio (Gemini, free tier)

## Installazione

1. **Fogli Google.** Carica i due file di `config/` su Google Drive e salvali come Fogli Google (File → Salva come Fogli Google). Nella scheda **Canali** di `config_bandi` sostituisci `INSERIRE_CHAT_ID` con il chat ID Telegram.
2. **Credenziali in n8n.** Crea le credenziali *Google Sheets OAuth2 API*, *Telegram API* e *Google Gemini (PaLM) API*.
3. **Importa i workflow.** In n8n: menu → Import from File → `workflows/monitor-bandi.json`, poi `workflows/gestione-errori.json`.
4. **Collega credenziali e fogli.** Apri ogni nodo Google Sheets, Telegram e Gemini evidenziato in rosso, scegli la credenziale e, per i nodi Sheets, il foglio giusto (`config_bandi` o `stato_bandi`).
5. **Workflow degli errori.** In `Monitor bandi` → Settings → Error Workflow → `Gestione errori`.
6. **Primo test.** Nella scheda Impostazioni metti `frequenza_ore_default = 1` e premi *Execute workflow*. Poi riportalo a 8 e attiva il workflow.

## Configurazione

| Scheda | Cosa si cambia |
| --- | --- |
| Fonti | aggiungere o togliere portali (`attiva` = si/no), tipo, selettore CSS per le pagine HTML |
| Criteri | profilo di interesse, beneficiari, parole incluse ed escluse, enti preferiti, importo minimo, giorni minimi alla scadenza, soglia dello score |
| Impostazioni | frequenza, dimensione dei gruppi per l'IA, chiamate massime per giro, parole per i link HTML, PDF per fonte |
| Canali | dove arrivano le notifiche dei bandi e degli errori |

Il profilo di interesse nel template è un **esempio** (settore ICT, Sicilia e bandi nazionali) e va adattato alle esigenze reali.

## Limiti noti

- **Portali non leggibili** con un approccio semplice: ANAC (sito dinamico), MASE (blocca le richieste automatiche), GURS (la home non elenca direttamente i PDF). Il sistema li rileva e li segnala.
- Il ramo PDF rileva i nuovi documenti pubblicati ma non ne legge il contenuto.
- Il registro su Google Sheets va bene per il prototipo; in produzione andrebbe su un database.
- Il bando viene registrato prima della valutazione dell'IA: se l'IA fallisce, quel bando non viene rivalutato.
- La valutazione dell'IA è probabilistica: temperatura a 0 e griglia di punteggio nel prompt la rendono più stabile, ma non identica tra un'esecuzione e l'altra.

## Note di sicurezza

Gli export dei workflow non contengono password né token: le credenziali vanno ricreate in n8n. Contengono però i nomi delle credenziali e gli ID dei fogli Google usati durante lo sviluppo, che vanno ricollegati ai propri fogli. Non inserire mai token o chiavi nel foglio di configurazione.
