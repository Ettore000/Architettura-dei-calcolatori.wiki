# 📄 Formato dei file `.asm` – Standard che utilizzo

Ogni esercitazione in Assembly RISC-V segue una struttura precisa, progettata per massimizzare la chiarezza, la leggibilità e la modularità. Questa convenzione è nata e validata all’interno del progetto RoccaMint e rispetta lo stile richiesto nei laboratori universitari di Architettura dei Calcolatori (ADC).

---

## 🔖 Intestazione file (header)

All’inizio di ogni file `.asm`, si utilizza un blocco di commenti strutturato come segue:

```assembly
# Title:        Descrizione sintetica del programma
# Filename:     Nome del file .asm
# Author:       Nome e (facoltativo) numero di matricola
# Date:         Data dell’esercitazione o della consegna
# Description:  Spiegazione estesa di cosa fa il programma
# Input:        Cosa l’utente deve fornire (tastiera, ecc.)
# Output:       Cosa viene stampato o restituito
```

> Questo blocco serve a identificare chiaramente il contenuto del file e garantisce tracciabilità nelle simulazioni d’esame o nei compiti svolti.

---

## 📦 Segmenti principali del codice

### `############ Data segment ############`

Contiene:

* Prompt e messaggi testuali per l’utente
* Eventuali messaggi di errore o debug
* Allocazione dell’array (`.space`) o altre variabili in memoria
* Costanti (opzionali) con `.word`
* Allineamento della memoria con `.align 2` per evitare eccezioni

### `############ Code segment ############`

Contiene:

* Punto di ingresso `main`
* Chiamate a funzione (`call`, `ret`)
* Uso dei registri secondo convenzione RISC-V (es: `a0` per parametri, `a2` per valori di ritorno)
* Funzioni separate per ciascun compito (input, elaborazione, output)

Ogni blocco funzionale ha il proprio header, es:

```assembly
############ nome_funzione ############
```

---

## ✅ Convenzioni e buone pratiche

* Niente magic numbers: usare `.word` per definire costanti.
* Ogni accesso a memoria va fatto con calcolo dell’indirizzo via `slli` e `add`.
* Controlli e filtri (es. numeri pari) devono essere fatti tramite `andi`, `bnez`, ecc.
* Tutti i messaggi devono essere definiti in `.data`, mai hardcoded.
* Ogni ciclo o sezione deve avere label univoci (`.loop`, `.check`, ecc.) senza conflitti.

---

## 🧪 Esempio di output atteso (standard)

```
Inserisci un numero per arr[0]: 3
Non valido. Riprova.
Inserisci un numero per arr[0]: 8
...
La somma è: 42

-- program is finished running --
```

---

## 🧠 Note finali

> Questo formato è stato pensato per essere robusto, leggibile e adatto sia all’esame con il prof. Villano, sia a uno sviluppo strutturato in ambiente didattico o simulativo.
> Può essere usato anche per versioning, condivisione online e verifica tramite GitHub Actions o validatori personalizzati.

Per esempi concreti, vedi i file presenti nella cartella `/esercitazioni/` o la sezione **Simulazioni d’Esame**.
