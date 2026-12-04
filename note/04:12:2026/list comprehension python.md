
[[python]] code:

```python
squares = [value**2 for value in range(1, 11)]
print(squares)
```

Questa è una **list comprehrension**, viene scritta per utilizzare operatori logici, cicli, ... in una singola linea di codice, invece che 4, in un caso normale.

Sono considerate **più leggibili** dei tradizionali cili for o operatori logici.

L'espressione del funzionamento di una list comprehension è:

```python
[expression for value in iterable if condition]
```

```python
[calcolo per valore in iterabile se condizione]
```

Ciclo tradizionale vs list comprehension:

**Ciclo tradizionale...**
```python
numeri = []

for n in range(1,11):
	numeri.append(n*2)
	
print(numeri)
```

**List comprehenison...**

```python
numeri = [n*2 for n in range(1,11)]

print(numeri)
```

Seguendo passo passo la formula precedente otteniamo lo stesso risultato di un ciclo for, con la perfetta **metà delle righe di codice**.

### Range()

Il "range" viene utilizzato nei cicli for, ed ha 3 possibili argomenti, 

1️⃣ **Range iniziale**, da dove inizia il contatore del ciclo.
2️⃣ **Range finale**, dove il ciclo finisce di contare.
3️⃣**Step**, come la funziona range "conta avanti"

3️⃣ Sintassi dello step (non corretta se eseguita ma solo esempio)
```
range(start, stop, step) 
```

Con una funzione del genere possiamo creare la maggior parte delle possibili serie di numeri, per esempio una che con una *list comprehension* riesce a stampare numeri da 2 a 10, solo con **lo step della funzione range**.

```python
serie = [i+1 for i in range(1, 21, 2)] #list comprehension
print(serie) 
```
L'output sarà una lista da 2 a 20.

