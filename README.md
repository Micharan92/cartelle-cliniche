# Cartelle cliniche su MongoDB

Prototipo di un database documentale per le cartelle cliniche. Ogni paziente è un documento, con i ricoveri annidati dentro. Lo script carica dati fittizi e calcola la durata media di degenza, l'indicatore che si guarda per primi quando si ragiona su posti letto e turnover.

I file sono due copie dello stesso script:

- `cartelle_cliniche.txt` è la consegna
- `cartelle_cliniche.mongodb` è lo stesso codice in formato playground

## Modello

Database `cartelle_cliniche`, collezione `pazienti`.

Un documento ha il `nome` e un array `ricoveri`. Ogni ricovero ha:

| Campo | Tipo | Significato |
| --- | --- | --- |
| `data` | ISODate | data di ricovero |
| `diagnosi` | stringa | |
| `anamnesi` | stringa | |
| `prognosi` | stringa | |
| `data_dimissione` | ISODate | |

I ricoveri stanno nel documento del paziente perché si leggono insieme alla cartella e non sono lo stesso numero per tutti. Le date sono `ISODate`: salvate come testo, la differenza in giorni non si calcola.

## Cosa fa lo script

1. Seleziona il database e ricrea la collezione `pazienti`. Un secondo lancio non duplica i documenti.
2. Inserisce 5 pazienti inventati. Ognuno ha almeno 2 ricoveri, con durate diverse: da 1 giorno a oltre 2 settimane. Sara Greco ne ha 3.
3. Calcola la media di degenza su tutti i ricoveri. `$unwind` estrae un documento per ricovero, `$dateDiff` fa la differenza in giorni tra `data` e `data_dimissione`, `$avg` fa la media.
4. Stampa anche la media per paziente, per controllare il numero generale.

La degenza è la differenza tra le due date, senza aggiungere il giorno di dimissione. Ogni ricovero pesa uno: chi ne ha tre pesa più di chi ne ha due.

## Come si lancia

Serve MongoDB in esecuzione, in locale sulla porta `27017`.

Dalla cartella del progetto:

```powershell
mongosh --file cartelle_cliniche.txt
```

In MongoDB Compass si incolla il contenuto nella shell, oppure si apre `cartelle_cliniche.mongodb`. Nella shell interattiva il database si può anche selezionare con `use cartelle_cliniche`. Nello script da file si usa `getSiblingDB`, perché `use` lì non è accettato.

## Risultato

```text
Pazienti inseriti: 5
Durata media di degenza: 7.91 giorni
Calcolata su 11 ricoveri, 87 giorni in tutto.
Media di degenza per paziente:
- Chiara Lombardi: 5.5 giorni (2 ricoveri)
- Davide Ferrara: 12.5 giorni (2 ricoveri)
- Elena Russo: 12 giorni (2 ricoveri)
- Matteo Conti: 9 giorni (2 ricoveri)
- Sara Greco: 3 giorni (3 ricoveri)
```

Due controlli a mano: Matteo Conti, distorsione di caviglia, dal 22 al 23 luglio 2024 fa 1 giorno. Elena Russo, scompenso, dal 5 al 21 ottobre 2024 fa 16 giorni. 87 diviso 11 fa 7.909, arrotondato a 7.91.

Nomi e testi clinici sono inventati.
