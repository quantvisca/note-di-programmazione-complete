[[python]], nel libro [[Pyton crash course]]

### Perché `return` in una funzione ?
Perché potremmo aver bisogno di portare un valore fuori dalla funzione, **di solito, le variabili e gli argomenti formati, inizializzati, calcolati o stampati rimangono interni ad una funzione**, questo è il motivo per cui possiamo utilizzare una variabile con lo stesso esatto nome e datatype di un argomento, senza ricevere alcun errore.

```
prova_output(variabile = variabile)
```

Usando un keyword argument ([[argomenti posizionali e funzioni complesse python]]), ho utilizzato però anche la stessa parola `variabile`, questo perché la funzione isola le sue variabili e i suoi argomenti.

Per questo scopo si scrive semplicemente la variabile che **DEVE ESSERE PRESENTE NELLA FUNZIONE**, preceduta da return.

#### Esempio utile


*Chiediamo all'utente un nome ed un cognome, poi lo formattiamo correttamnte, questo è un esempio di un blocco (funzione) che potrebbe essere usato per rimediare a mancate maiuscole, o spazi inseriti erroneamente*.

```python
def get_formatted(nome, cognome, secondo_nome=''):
    '''Chiediamo i dati dell'utente, se non inserisce il secondo nome, esso non verra preso in causa'''

    nome_completo = f"{nome.title()} {secondo_nome.title()} {cognome.title()}"
    return nome_completo

nome_in = input("Inserisci il tuo nome")
secondo_nome_in = input("Inserisci il tuo secondo nome...")
cognome_in = input("Inserisci il tuo cognome...")

nome_completo =get_formatted(nome = nome_in, cognome = cognome_in, secondo_nome=secondo_nome_in)

print(nome_completo)
```

**Importante**: quando utilizziamo `return` e vogliamo ottenere quella variabile, dobbiamo **assegnare una variabile al richiamo della funzione**, oppure nessun valore verrà assegnato.

Nell'esempio, assegnamo l'output di `retur` `get_formatted()` alla variabile `nome_completo`, siccome il return della funzione ha lo stesso nome, ma all'interno di essa le variabili sono isolate, possiamo denominare l'output allo stesso modo senza avere conflitti nel codice.

