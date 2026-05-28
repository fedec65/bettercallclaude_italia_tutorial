# Privacy e Responsabilità

> Obblighi deontologici e professionali nell'uso dell'AI per il lavoro legale.

---

## Quadro Normativo

### Segreto Professionale

| Norma | Contenuto |
|---|---|
| **Art. 622 CP** | Violazione del segreto professionale: rivelazione di informazioni coperte dal segreto |
| **Art. 9 D.Lgs. 96/2001** | Segreto professionale dell'avvocato: tutela della riservatezza delle informazioni apprese nell'esercizio della professione |
| **Art. 9 Codice Deontologico Forense** | Dovere di riservatezza e segreto |

### Protezione Dati

| Norma | Contenuto |
|---|---|
| **Reg. UE 2016/679 (GDPR)** | Protezione dei dati personali |
| **Art. 9 GDPR** | Categorie particolari di dati (dati sanitari, giudiziari, ecc.) |

---

## Livelli di Privacy nel Plugin

| Livello | Dati Trasmessi | Quando Usarlo |
|---|---|---|
| **Standard** | Query anonimizzate, nessun dato personale | Lavoro ordinario, ricerche generiche |
| **Rigorosa** | Solo metadati, nessun testo del fascicolo | Fascicoli con dati sensibili |
| **Offline** | Nessuna connessione, solo skills locali | Dati altamente confidenziali, casi mediatici |

---

## Verifica della Privacy

Digita sempre `/privacy` per controllare:

1. **Livello attivo**: Standard / Rigorosa / Offline
2. **Dati trasmessi**: cosa viene inviato ai server
3. **Stato connessione**: quali MCP server sono attivi

---

## Best Practices

### Prima di Iniziare

- [ ] Verifica `/privacy` e scegli il livello appropriato
- [ ] Non inserire mai nomi, codici fiscali o dati identificativi nei prompt
- [ ] Anonimizza sempre i fatti prima di inserirli nei comandi

### Durante il Lavoro

- [ ] Verifica periodicamente `/privacy`
- [ ] Salva i documenti sensibili solo in locale
- [ ] Non condividere output contenenti dati personali su canali non sicuri

### Prima della Presentazione

- [ ] Rimuovi eventuali riferimenti a conversazioni AI dai documenti finali
- [ ] Verifica che tutte le citazioni siano state controllate autonomamente
- [ ] Assicurati che il documento finale rispetti lo standard professionale

---

## Responsabilità Professionale

### Chi è Responsabile?

- **L'avvocato** è l'unico responsabile del prodotto finale
- **L'AI** è uno strumento, non un co-autore
- **Lo studio** deve definire policy interne per l'uso dell'AI

### Casistica CNF

Il Consiglio Nazionale Forense ha più volte ribadito che:

1. L'uso dell'AI è lecito se finalizzato all'efficienza professionale
2. La verifica delle fonti è un obbligo indeclinabile dell'avvocato
3. Il segreto professionale si applica anche all'uso di strumenti tecnologici
4. L'avvocato deve dichiarare l'uso dell'AI quando richiesto dalla deontologia

### Documentazione dell'Uso

Per fascicoli sensibili o contenziosi complessi, documenta:

- Quali strumenti AI sono stati utilizzati
- Quali verifiche sono state effettuate
- Chi ha avuto accesso ai dati

---

## Controlli Periodici Consigliati

| Frequenza | Azione |
|---|---|
| **Ogni sessione** | `/privacy` per verificare il livello |
| **Ogni settimana** | Verifica aggiornamenti del plugin |
| **Ogni mese** | Revisione delle policy dello studio sull'uso dell'AI |
| **Ogni anno** | Audit della conformità GDPR e deontologica |

---

> ⬆️ [Torna ai Riferimenti](README.md)
