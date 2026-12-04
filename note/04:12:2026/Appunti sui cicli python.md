Un ciclo serve per iterare un calcolo. 

Ci sono moltissimi modi per svolgere un ciclo, tradizionale, [[list comprehension python]],...

# For

Il ciclo for è uno dei più utilizzati, ci sono 3 modi principali per svolgerlo

### 1
- [[list comprehension python]] per integrare un intero ciclo in una singola riga di codice (andare alla nota per spiegazione completa)

### 2 
- Ciclo for con stringhe (stampa lista di stringhe), partendo da una lista

```python

stringhe = ['Anna', 'Marta', 'Luca', 'Gio', 'Marco']

for nome in stringhe:
	print(f"Ciao, {nome}")

print("Arrivederci")

```
Viene utilizzato così per stampare liste di nomi, numeri in liste e per la maggior parte di casi di utilizzo del ciclo for.

**Ciclo for per numeri tradizionale:**

```python

#creiamo una variabile con indice a contatore

numeri = [0,1,2,3,4,5,6,7,8,9,10] #lista di 11 numeri da 0 a 11
n = len(numeri) #calcoliamo in anticipo la lunghezza della lista, per il range di iterazioni del sito

for i in range(n):
	
	i += 1
	print(i)

```

L'output è una colonna di valori, da 0 a 11.

### **Abbelliamo il concetto con un ciclo e una f-string.**

Sostanzialmente utilizziamo lo stesso codice per poi aggiungere sotto al ciclo un:

```python
print(f"Questo è il valore numero {i}")
```


**Codice finale:**

```python

#creiamo una variabile con indice a contatore

numeri = [0,1,2,3,4,5,6,7,8,9,10] #lista di 11 numeri da 0 a 11

n = len(numeri) #calcoliamo in anticipo la lunghezza della lista, per il range di iterazioni del sito

for i in range(n):
	
	i += 1 #qui, prima di continuare somma 1 cosi al prossimo l'indice cambia
	
	print(f"Questo è il valore numero {i}.") #rendiamo ovvio il fatto che questo sia un indice
	
```

Otterremo un output del genere:

*Questo è il valore numero 1, 2, ...11* in righe differenti

# 3 
- Range per lista di numeri

Qui non è puramente un ciclo, ma crea una lista di numeri in modo semplice, evitando codice inutile, *nonostante ciò, possiamo comunque creare una lista di numeri con un ciclo for*.

Il procedimento contiene solamente **due linee di codice, compreso il .print()**

```python

lista = list(range(1,11)) #inizializza e aggiunge gli elementi desiderati alla lista

print(lista) # stampa la lista creata 

```

Ovviamente possiamo utilizzare tutto ciò che vogliamo con questa lista, perché **è una lista regolare, a tutti gli effetti.**

**Step con liste di numeri.**

Ovviamente del .range() possiamo utilizzare anche un terzo argomento, come *step*.

**Ci sono due versioni di codice**, siccome lo step non controlla che logicamente i numeri siano pari, dispari o in generale corretti.



**VERSIONE CORRETTA** ✅

```python

n_pari = list(range(0,10, 2)) #creiamo la lista con range e step == 2

print(n_pari) # stampiamo la lista

```

L'output sarà:

```
[2, 4, 6, 8]
```

**VERSIONE ERRATA ❌**

```python

n_pari = list(range(1,11, 2))

print(n_pari)

```

Quando lo step farà il suo lavoro, partirà a contare da 1, quindi con step di 2, il risultato sarà:

```
[3, 5, 7, 9]
```
