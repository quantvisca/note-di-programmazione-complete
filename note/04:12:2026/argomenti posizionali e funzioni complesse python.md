Dopo aver trattato le [[funzioni python]] in [[python]], questa è uno sguardo più dettagliato alle funzioni più complesse, argomenti posizionali, Multiple Function Calls

# Argomenti posizionali  (*Positional arguments*)

La posizione degli argomenti nella funzione deve avere un match di posizione con il richiamo della funzione.

Se invertiamo gli argomenti di una funzione, potremmo avere dei problemi d interpretare l'output, errori del programma o altri vari errori. 

### Codice corretto:
```python
def descrivi_persona(nome, stato):

	'''Funzione che descrive una persona, dal suo nome al rapporto'''
	
	print(f"Ho un {stato}, il suo nome è {nome}")

nome = input("Inserisci il nome della persona...").title().strip()
stato = input(f"Inserisci lo stato di {nome}...").title().strip()

descrivi_persona(nome, stato)

```
### Codice non corretto:

```python
def descrivi_persona(nome, stato):

	'''Funzione che descrive una persona, dal suo nome al rapporto'''
	
	print(f"Ho un {stato}, il suo nome è {nome}")

nome = input("Inserisci il nome della persona...").title().strip()
stato = input(f"Inserisci lo stato di {nome} ...").title().strip()

descrivi_persona(stato, nome) #Qui abbiamo invertito la posizione delle 2 variabili
```

Come descritto nella nota, abbiamo semplicemente invertito lo stato ed il nome.

La funzione è stata creata per l'ordine `(nome, stato)` e non `(stato, nome)`, in questo caso non viene restituito nessun errore, **il programma fa quello per cui è stato scritto**, quindi attenzione agli argomenti posizionali.

# Keyword arguments
#### Evitiamo gli argomenti posizionali esplicitando al programma una variabile.

Per evitare il tipo precedente di argomenti posizionali, nel richiamare la funzione si puo specificare il nome della variabile

```python 
def descrivi_persona(nome, stato):

	'''Funzione che descrive una persona, dal suo nome al rapporto'''
	
	print(f"Ho un {stato}, il suo nome è {nome}")
	
descrivi_persona(nome = 'Marco', stato = 'amico')
```

# Valori di default in una funzione

Possiamo **preimpostare dei valori nel `def` di una funzione per tenerli di default**. Nonostante ciò, nel richiamare la funzione possiamo anche cambiare un valore di default preimpostato.

### Prova Funzione con tutti i valori di default

#### valori invariati:
```python

def descrivi_persona(nome = 'Marco', stato = 'amico'):

	'''Funzione che descrive una persona, dal suo nome al rapporto'''
	
	print(f"Ho un {stato}, il suo nome è {nome}")
	
descrivi_persona() #non c'è bisogno di spedificare niente

```

Nello scrivere la funzione, non serve specificare nessun argomento, la funzione ha già i suoi **valori di default**, scritti nel `def`.

#### cambiare i valori di default:
```python
def descrivi_persona(nome = 'Marco', stato = 'amico'):

	'''Funzione che descrive una persona, dal suo nome al rapporto'''
	
	print(f"Ho un {stato}, il suo nome è {nome}")
	
descrivi_persona(nome = 'Gioele', stato = 'compagno di classe') #non c'è bisogno di spedificare niente
```

Anche se abbiamo scritto dei valori di default, possiamo comunque modificarli con il metodo dei **Positional Argumens** oppure con i **Keyword Arguments** (consigliato).

Possiamo anche lasciare invariati alcuni valori di default, mentre ne modifichiamo altri.

# Nota importante riguardo i valori posizionali e i rispettivi valori di default.

### Il valore di default va sempre lasciato ultimo nelle parentesi `def()`

In quanto potremmo lasciarlo invariato, la sua posizione (o le posizioni di argomenti di default multipli) deve essere sempre messo per ultimo, soprattutto nel caso in cui abbiamo **un argomento da inserire e uno di default**.

✅**Giusto**:

```python
def classificazione(nome, lavoro = 'programmatore'):
```
*Il codice è corretto e non restituirà alcun errore*

❌**Sbagliato**:

```python
def classificazione(lavoro = 'programmatore', nome):
```
*valori invertiti !*



### **Definizioni varie**:

- **Argomento posizionale**: un argomento posizionale è un tipo di inizializzazione che viene dato ad un argomento, nel creare (*o definire*) una funzione, è uno dei più facili all'inizio ma con tanti argomenti ci si potrebbe cominciare a confondere all'interno del codice, infatti esistono alcune alternative 

- **Keyword arguments**: hanno lo stesso compito degli argomenti posizionali e sostanzialmente svolgono lo stesso scopo, l'uso dei *keyword arguments* avviene solamente nel richiamare la funzione nel codice, dopo averla creata, basta utilizzare nelle `()` degli argomenti un semplice `=` per assegnare una variabile in input (stringa, intero o float, bool, ...) ad un argomento della funzione. 

Prossima nota come portare dei valori all'esterno di una funzione, fino al nostro programma:

[[Return function values python ]]


