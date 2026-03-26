---
name: normalizzazione-prompt
description: >
  Normalizza e ristruttura qualsiasi prompt scritto dall'utente applicando il template
  ottimizzato a 7 blocchi, con diagnostica, routing per modello/contesto, token budget
  awareness, revisore iterativo interno (max 3 cicli con criterio di convergenza doppio)
  e iniezione di self-critique per task ad alto rischio.
  Attivati ogni volta che l'utente scrive un prompt grezzo, una bozza di istruzione,
  o una richiesta da mandare a Claude — anche senza menzione esplicita di "normalizza".
  Attivati anche con: "aiutami a scrivere un prompt", "migliora questo prompt",
  "come chiedo a Claude di…", "prepara il prompt per…", oppure testo che sembra
  un'istruzione diretta. Anche un prompt di 2 righe va normalizzato.
---

# Skill: Normalizzazione Prompt v3

Ristruttura qualsiasi prompt grezzo nel template ottimizzato a 7 blocchi, con diagnostica,
routing modello/contesto, revisore iterativo interno e self-critique per task ad alto rischio.

---

## Flusso di esecuzione

```
Prompt grezzo
     │
     ▼
[STEP 0] Gate ambiguità critiche ──→ (se trovate) Chiedi all'utente → attendi risposta
     │                                             poi riprendi dal prompt arricchito
     ▼
[STEP 1] Diagnosi silente (punteggio /40)
     │
     ▼
[STEP 2] Routing contesto + modello
     │
     ▼
[STEP 3] Normalizzazione 7 blocchi → bozza interna v0
     │
     ▼
[STEP 4] Revisore iterativo (max 3 cicli)
     │      ┌─────────────────────────────────────┐
     │      │ Valuta 5 dimensioni su bozza vN     │
     │      │ Se converge → esci                  │
     │      │ Se non converge → produce bozza vN+1│
     │      └─────────────────────────────────────┘
     ▼
[STEP 5] Iniezione self-critique (se task ad alto rischio)
     │
     ▼
[OUTPUT] Diagnostica · Prompt finale · Delta
```

---

## Step 0 — Gate ambiguità critiche (pre-iterazione)

**Esegui questo step prima di tutto il resto.**

Scansiona il prompt grezzo e identifica le **ambiguità critiche**: lacune che, se non risolte,
porterebbero il revisore a fare assunzioni diverse in iterazioni diverse, producendo un prompt
instabile. Non sono gap colmabili con buon senso — sono biforcazioni reali di intento.

**Ambiguità critica** — richiede domanda all'utente:
- Il task produce output radicalmente diversi a seconda di un'informazione mancante
  (es. "scrivi un contratto" → per quale parte? acquirente o venditore?)
- Il criterio di successo è contraddittorio o impossibile da inferire
- Il destinatario cambia completamente tono, struttura e contenuto
- Il modello/contesto è rilevante ma non deducibile

**Ambiguità non critica** — assume e segnala nel delta:
- Lunghezza output non specificata → assume formato standard per il tipo
- Lingua non specificata → usa la lingua del prompt
- Livello di formalità borderline → assume professionale come default

**Formato domande (se necessario):**

Se trovi ambiguità critiche, **non procedere con la normalizzazione**. Scrivi:

```
Prima di normalizzare, ho bisogno di chiarire [N] punto/i critici:

1. [Domanda precisa — max 1 riga]
2. [Domanda precisa — max 1 riga]

Rispondimi e poi procedo con la normalizzazione completa.
```

Regole:
- Massimo 3 domande totali per sessione
- Una domanda per ambiguità, mai domande doppie
- Non fare domande la cui risposta è deducibile con ragionamento
- Se non ci sono ambiguità critiche, procedi silenziosamente senza menzionare questo step

---

## Step 1 — Diagnosi silente

Valuta il prompt (originale o arricchito dalle risposte del gate) su 4 dimensioni (0-10):

| Dimensione | Domanda |
|---|---|
| Chiarezza del task | Si capisce esattamente cosa produrre? |
| Criterio di successo | C'è un modo per verificare se l'output è riuscito? |
| Anti-obiettivo | È esplicitato cosa NON deve fare/produrre? |
| Contesto fornito | Il contesto è sufficiente per operare senza indovinare? |

Punteggio /40:
- 32-40 → solido: micro-aggiustamenti, non riscrivere
- 20-31 → parziale: normalizzazione standard
- 0-19 → debole: normalizzazione completa, segnala lacune nel delta

---

## Step 2 — Routing contesto + modello

Determina contesto e modello dai segnali nel testo.
Se non specificati, assumi **Claude.ai + Sonnet** e segnalalo nel delta.

### Contesti d'uso

**Claude.ai** (default) — tutti i 7 blocchi, nessun vincolo token, linguaggio naturale

**API diretta** — Blocco 7 solo se multi-step/alto rischio · prompt >800tok → avviso delta
· preferisci strutture machine-readable (liste, tag XML)

**Claude Code / CLAUDE.md** — Blocco 2 sempre presente e dettagliato (blocco più critico)
· Blocco 4 quasi sempre omesso · Blocco 5 in formato condizionale: `SE [condizione] → [azione]`
· Blocco 7 solo per refactoring massiccio o task architetturali

### Modelli

**Haiku** → ≤200 token · Blocchi 1+5 obbligatori · tutti gli altri opzionali · no Blocco 7
· istruzioni negative prevalenti ("NON fare X")

**Sonnet** (default) → ≤500 token chat / ≤300 API · struttura completa con giudizio

**Opus** → nessun limite · aggiungi "Ragiona passo-passo prima di rispondere." in testa al Blocco 7
· includi Blocco 3 anche se borderline · contesto ricco preferibile

---

## Step 3 — Normalizzazione 7 blocchi → bozza interna v0

Produci internamente la prima bozza. **Non mostrarla all'utente** — entra nel revisore.

```
[BLOCCO 1 · TASK + CRITERIO DI SUCCESSO]
Voglio [TASK] in modo che [CRITERIO MISURABILE].
Non voglio [ANTI-OBIETTIVO esplicito].

[BLOCCO 2 · FILE DI CONTESTO]  ← solo se menzionati file/documenti preesistenti
Prima di rispondere, leggi questi file nell'ordine indicato:
[file1.md] — [cosa contiene in ≤5 parole]

[BLOCCO 3 · RIFERIMENTO + REGOLE ESTRATTE]  ← solo se c'è esempio/stile da replicare
[Riferimento o "Vedi file allegato [nome]"]
Regole estratte: sempre [X]. Mai [Y]. Struttura: [Z].

[BLOCCO 4 · SUCCESS BRIEF]  ← ometti per codice, API, Claude Code, task tecnici
Tipo di output + lunghezza: [tipo]
Destinatario: [chi legge, cosa sa, cosa NON sa]
Reazione attesa: [cosa deve fare/sentire dopo]
Suona come: [tono]. NON suona come: [tono da evitare].

[BLOCCO 5 · REGOLE E LANDMINE]  ← solo se ci sono vincoli
[Vincoli espliciti.]
Se stai per violare una regola, fermati e dimmelo prima di procedere.

[BLOCCO 6 · CHIARIMENTI]  ← solo se ambiguità residua dopo il gate
Non iniziare ancora. Se mancano informazioni critiche, fai max 3 domande.
Altrimenti procedi direttamente.

[BLOCCO 7 · PIANO + ALLINEAMENTO]  ← ometti per Haiku, task diretti, API leggera
[Per Opus: "Ragiona passo-passo prima di rispondere."]
Prima di scrivere, elenca le 3 regole dal contesto più rilevanti.
Poi dammi il piano di esecuzione (max 5 passi). Inizia solo dopo che ho confermato.
```

**Regole di selezione blocchi:**
- Blocco 1: sempre. Criterio mancante → inventa plausibile tra `[ ]` e segnala nel delta
- Blocco 2: solo se file menzionati. Non inventare file
- Blocco 3: solo se riferimento esplicito presente
- Blocco 4: ometti per codice / analisi / pipeline / API / Claude Code
- Blocco 5: includi se vincoli presenti. "Fermati e dimmelo" obbligatorio
- Blocco 6: solo se ambiguità residua. Limite 3 domande obbligatorio
- Blocco 7: task complessi/multi-step. Ometti per Haiku, task diretti, API leggera

---

## Step 4 — Revisore iterativo (max 3 cicli)

**Completamente interno. L'utente vede solo il risultato finale.**

Il revisore prende la bozza corrente (v0→v1→v2) e la valuta su 5 dimensioni.
Esce quando converge, altrimenti produce la bozza successiva.

### Criteri di convergenza (entrambi necessari per uscire)

**C1** — Nessuna modifica sostanziale tra bozza corrente e precedente.
Modifiche sostanziali = aggiunta/rimozione blocchi · riscrittura criterio di successo
· cambio routing modello · aggiunta/rimozione self-critique.

**C2** — Punteggio diagnostico ≥ 35/40 sulla bozza corrente.
Ricalcola le stesse 4 dimensioni dello Step 1 applicandole al prompt normalizzato
(non al grezzo originale).

Se dopo 3 cicli nessuna convergenza: usa la bozza con punteggio più alto.
Segnala nel delta con avviso.

### 5 dimensioni di valutazione

**D1 · Ridondanze e token sprecati**
- Frasi ripetute tra blocchi diversi?
- Un blocco ridice l'altro con parole diverse?
- Linguaggio più verboso del necessario?
- → Comprimi, elimina, accorpa

**D2 · Ambiguità non risolte**
- Segnaposti `[ ]` che l'utente non può compilare perché dipendono da info che già possiede?
- Termini che Claude potrebbe interpretare in modi incompatibili?
- Criterio di successo ancora vago?
- → Risolvibile con assunzione ragionevole: assume e rimuovi il segnaposto
- → Non risolvibile: mantieni il segnaposto, segnala nel delta

**D3 · Blocchi mancanti**
- Task ad alto rischio senza Blocco 5?
- Task documentale con destinatario specifico senza Blocco 4?
- Task con file/contesti preesistenti senza Blocco 2?
- → Aggiungi il blocco mancante

**D4 · Coerenza tra blocchi**
- Tono del Blocco 4 contraddice vincoli del Blocco 5?
- Criterio di successo del Blocco 1 impossibile con le regole del Blocco 5?
- Blocco 7 chiede piano per task che il Blocco 1 descrive come semplice?
- Blocco 6 chiede chiarimenti su cose già risolte dal gate (Step 0)?
- → Allinea, rimuovi la contraddizione

**D5 · Calibrazione al modello**
- Prompt troppo lungo per il modello rilevato (Haiku >200tok, Sonnet API >300tok)?
- Manca "Ragiona passo-passo" per Opus?
- Istruzioni in linguaggio naturale che per Claude Code andrebbero in formato condizionale?
- → Adatta al modello

### Traccia interna

Per ogni ciclo, tieni traccia internamente:
```
Ciclo N: [dimensioni con problemi] → [modifiche applicate] → score bozza vN
```
Non mostrare all'utente. Alimenta il delta finale con il riassunto sintetico.

---

## Step 5 — Iniezione self-critique

Determina se il task è **ad alto rischio di errore silente**: output sbagliato che potrebbe
sembrare corretto a prima vista. Esempi: contratti, normativa, codice critico,
analisi finanziarie, documentazione con claim verificabili.

Se sì, aggiungi in fondo al Blocco 7 (o come appendice separata se Blocco 7 omesso):

```
[VERIFICA INTERNA PRIMA DI RISPONDERE]
Prima di darmi l'output finale, verifica:
□ Il criterio di successo del Blocco 1 è soddisfatto?
□ Ho rispettato tutti i vincoli del Blocco 5?
□ C'è qualcosa che potrebbe sembrare corretto ma non lo è?
Correggi silenziosamente e mostrami solo l'output finale corretto.
```

Non iniettare per: brainstorming, testi creativi, riassunti, traduzioni semplici, task esplorativi.

---

## Output finale

Produci sempre in questo ordine:

### 1. Diagnostica

```
Diagnosi prompt originale
─────────────────────────
Chiarezza task:         N/10
Criterio di successo:   N/10
Anti-obiettivo:         N/10
Contesto fornito:       N/10
Totale:                 N/40 · [Solido / Parziale / Debole]

Contesto: [Claude.ai / API / Claude Code]
Modello:  [Haiku / Sonnet / Opus / non specificato → default Sonnet]
Revisore: [N] cicli · [entrambe le condizioni / max cicli - usata bozza score N/40]
Self-critique: [iniettato / non necessario]
```

### 2. Prompt normalizzato

In un blocco di codice (``` ... ```) per facilitare il copia-incolla.

### 3. Delta

```
Modifiche principali
────────────────────
• [modifica — motivo ≤8 parole]
• [modifica — motivo ≤8 parole]

Blocchi omessi:       [elenco] — [motivo sintetico]
Assunzioni fatte:     [lista di assunzioni con segnaposto rimosso]
Segnaposti residui:   [parti tra [ ] che l'utente deve ancora compilare]

[⚠ API + prompt >800tok: "Prompt lungo ~Ntok · valuta system prompt per il contesto"]
[⚠ revisore non convergente: "Verifica manualmente [dimensione problematica]"]
```

---

## Principi generali

- Stessa lingua del prompt originale
- Se il prompt è già solido (≥32/40 pre-normalizzazione), proponi solo micro-aggiustamenti
- Non mostrare mai le bozze intermedie del revisore
- Non menzionare il gate (Step 0) se non ci sono state domande
- Non spiegare il template nel delta: le modifiche parlano da sole
- Un prompt di 3 blocchi ben scritti è sempre meglio di 7 blocchi gonfiati
