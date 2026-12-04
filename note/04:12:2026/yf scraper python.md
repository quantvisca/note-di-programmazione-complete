Yahoo finance è uno scraper di dati finanziari per ottenere tabelle di dati finanziari.

Un suo output tipico si compone in 5 colonne:
- Open 
- Close
- High 
- Low 
- Total market trading volume

# Funzioni base e Use Cases

Prima, yf va scaricato, con pip o pip3 (MacOS), poi va importato ed abbreviato, uso Yf, per comodità, e nella maggior parte dei codici è abbreviato YF

```python

import yfinance as yf

data = yf.download('AAPL', period='1y', interval='1d')

print(data)

```

Un output di yf non stampa tutti i dati che il download fornisce, bensì le prime e le ultime 5 righe.

Questo è un **tipico output** dello **stock di Apple**:

*La formattazione potrebbe non risultare coumunque corretta, sul terminale viene mostrata diversamente*.
```

[*********************100%***********************] 1 of 1 completed Price Close High Low Open Volume Ticker AAPL AAPL AAPL AAPL AAPL Date 2025-12-01 282.117126 282.436023 275.181299 277.044802 46587700 2025-12-02 285.196411 286.402202 281.648773 282.017484 53669500 2025-12-03 283.163513 287.617996 282.316458 285.206414 43538700 2025-12-04 279.725494 283.741502 277.622804 283.113684 43989100 2025-12-05 277.812164 280.163987 277.084688 279.566064 47265800 ... ... ... ... ... ... 2026-11-23 349.079987 352.600006 345.440002 347.869995 58588700 2026-11-24 354.070007 354.399994 345.880005 348.059998 41270400 2026-11-25 355.579987 356.750000 345.130005 353.480011 54285300 2026-11-27 358.540009 359.500000 355.640015 358.209991 22683900 2026-11-30 354.000000 359.440002 352.109985 359.049988 62154800 [251 rows x 5 columns]

```

### Ottenere singole colonne di dati

Molto spesso, soprattutto per il plotting grafico, che si può svolgere con [[matplotlib python]],[[librerie python]],  non ci interessa includere l'intera tabella di dati, bensì una singola colonna.


**Per selezionare una singola colonna** basta usare delle parentesi  quadre ```[]``` dopo aver richiamato una variabile

```python 

print(data["Open"]) #stampiamo la singola colonna d'interesse

```

L'output che viene restituito è il seguente: 

*non formattato correttamente*
```
Ticker AAPL Date
2025-12-01 277.044802 2025-12-02 282.017484 2025-12-03 285.206414 2025-12-04 283.113684 2025-12-05 279.566064 ... ... 2026-11-23 347.869995 2026-11-24 348.059998 2026-11-25 353.480011 2026-11-27 358.209991 2026-11-30 359.049988 [251 rows x 1 columns]
```

**Se non selezioniamo la giusta colonna ?**

Semplicemente, volendo rappresentare il grafico senza selezionare la giusta colonna, [[matplotlib python]] prenderà in considerazione l'ultimo argomento, cioè il total trading volume.

### Download di ticker multipli Yf

Si possono scaricare Ticker multipli (una lista di Ticker multipli all'interno di "" o ''), possiamo quindi  inserire una lista di ticker o lasciarla già importata:

```python

import yfinance as yf #abbreviamo

data = yf.download(['PLTR', 'NVDA'], interval="1d", period="1mo")

print(data)

```

Questo output ignora alcune colonne nel terminale di obsidian in quanto non è abbastanza grande, ma comunque segue sempre le stesse regole precedenti.

### **Struttura dei dati con più ticker:**

Quando selezioniamo più ticker con un codice tipo:

```
data = yf.download(['PLTR', 'NVDA'], interval="1d", period="1mo")
```

**Questo è il tipo di messaggio che appare nel terminale:**

*Dati abbreviati a 4 colonne di numeri*
```
Price            Close                    High                     Low  \
Ticker            NVDA        PLTR        NVDA        PLTR        NVDA   
Date                                                                     
2026-11-02  202.059998  178.339996  209.979996  187.550003  201.660004   
2026-11-03  206.690002  175.399994  209.139999  176.539993  205.929993   
2026-11-04  200.130005  171.699997  206.789993  177.429993  199.679993   
2026-11-05  181.600006  154.990005  196.250000  167.250000  181.460007    

Price                         Open                 Volume            
Ticker            PLTR        NVDA        PLTR       NVDA      PLTR  
Date                                                                 
2026-11-02  178.130005  207.529999  186.520004  119272200  37183900  
2026-11-03  165.250000  207.960007  168.179993   91943400  53062500  
2026-11-04  164.600006  203.500000  164.949997  149033300  35044600  
2026-11-30  168.289993  147.320007  173.380005  281439000  29984700  
2026-12-01  170.762497  157.100006  170.764999  160659274  15035551
```

### Osservazione sulla struttura di download di una lista multi ticker

Creiamo una tabella a più livelli, **il primo livello dell'asse** dell'asse x comprende i dati indice, quindi il tipo dei valori (high, low, open, ... ), **il secondo valore** comprende i nomi dei ticker scaricati, dopo la terza ci sono effettivamente i valori che abbiamo effettivamente scaricato.

Il programma stampa nello stesso ordine CLOSE, HIGH, LOW.

L'output non ha delle "Indentazioni di colonne" vere e proprie, ma si gestisce aumentando i parametri su x, oppure stampando serie differenziate una sotto l'altra.

### **Selezionare un dato da un download multi ticker:**

Per selezionare un dato da un valore con più un download di ticker, basta selezionare l'indice corretto

Dobbiamo utilizzare l'ordine corretto per i livelli :

*stampiamo dati differenti*
```python
import yfinance as yf #abbreviamo

data = yf.download(["PLTR", "NVDA"]) #scarichiamo i dati finanziari da yf

print("High, Apple")
print(data["High"],["AAPL"]) #

print("High, Palantir")
print(data["High"], ["PLTR"])

```

L'output è composto da due liste differenti

# Comprendere gli Argomenti di Yf

Ci sono regole che seguono gli argomenti di yf, quelli all'interno delle parentesi, **il debug risulta difficile per questi errori, di conseguenza è meglio prestare piu attenzione durante la scrittura che restare bloccati in debug**.

### Possibilità di tempo e time-frames di download

*Period:*
`"1d", "5d", "1mo", "3mo", "6mo", "1y", "2y", "5y", "10y", "ytd", "max"`

*interval:
`"1m", "2m", "5m", "15m", "30m", "60m", "90m", "1h", "1d", "5d", "1wk", "1mo", "3mo"`

gli errori di Yf sono facilmente comprensibili, il debug  è semplice e in caso di timeframe o tempi di download sbagliato viene scritto esplicitamente nel terminale.

