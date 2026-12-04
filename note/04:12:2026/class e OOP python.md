
Una classe fa parte della logica di **Object-Orientend Programming**

Creando un `object` in una `class` diamo origine ad un `instantation`, all'interno di esso lavoreremo con instanze -> `instances`, (all'interno di una classe)

Si possono scrivere classi all'interno di altre classi per estendere le funzionalità

*esempio del libro*

```python
class Dog:

	"""A single attempt to model a dog"""

  

	def __init__(self, name, age): 

		"""initialize name and age attribute"""

		self.name = name

		self.age = age

  

def sit(self):

		"""simulate a dog sitting in response to a command"""

		print(f"{self.name} is now sitting.")

  

def roll_over(self):

		"""Simulate rolling over in response to a command"""

		print(f"{self.name} rolled over!")

```
