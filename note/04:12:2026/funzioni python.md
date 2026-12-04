

Le funzioni di python servono per semplificare un programa, riassumendo le funzioni più importanti, o quelle che vengono ripetute più spesso, per poi richiamarle a necessità.

```python
def helloWord(): #keyword def
	"""Salutiamo l'utente""" #docstring
	print("Ciao, utente, benvenuto nel codice.")

helloWord()
```
*Una semplice funzione*

# Struttura della funzione

# 1
Nella prima riga si crea la funzione con `def`

```python
def helloWord():
```

Con `def`, python comprende il keyword e capisce che stiamo effettivamente definendo una funzione.

Dopo la definizione della funzione dobbiamo utilizzare per forza un indentazione primaria per tutto il resto del nostro codice.
# 2
Aggiungiamo una *docstring*.

Dopo una function definition, python cerca subito delle **docstring**, letteralmente "stringhe di documentazione", delimitate da `""" """` oppure `''' '''`.

È importante metterle dopo la prima indentazione, sotto una definizione di una funzione:

```python
"""Salutiamo l'utente"""
```

*Questa è la prima cosa che python leggerà dopo la definizione della funzione*

# 3
Scriviamo il resto del codice sotto indentazione della funzione.

```python
print("Ciao, utente, benvenuto nel codice.")
```

### Descrizione della funzione

Questa funzione ha semplicemente il compito di stampare un saluto all'utentente.


# Passare argomenti ad una funzione

Le parentesi della funzione  `def nome_funzione():` servono a specificare un argomento della funzione

```python
def saluta_utente(utente):
	"""Salutiamo l'utente in base al nome inserito in input"""
	print(f"Ciao, {utente}, benvenuto nel programma.")

nome = input("Inserisci il tuo nome...").title().strip()

saluta_utente(nome)
```

Il programma chiederà l'input del nostro nome, poi procederà a richiamare la funziona salvata precedentemente, nella funzione, il `print()` per il saluto è con la variabile `utente`,  quindi, richiamando la nostra funzione, andiamo a creare una variabile, poi da assegnare alla posizione `utente` all'interno della funzione.

Chiediamo un nome, e lo salviamo nella stringa variabile `nome`, poi con la funzione `.title()` rendiamo la prima lettera maiuscola, e con `.strip()` eliminiamo ogni spazio inutile, **cosi il nostro input è virtualmente perfetto**.



[[argomenti posizionali e funzioni complesse python]]



Dal libro [[Pyton crash course]]

