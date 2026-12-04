Nasce come microcontrollore per piccoli progetti elettronici, il progetto originale è italiano ed open source, è popolare perche fin dall'inizio è considerata una piattaforma di apprendimento "on steroids": 

- I progetti vengono condivisi, ed esistono migliaia di guide.
- Il sito stesso di Arduino può essere uno dei maggiori strumenti di apprendimento per la piattaforma.
- Arduino non è "proprietaria", siccome il progetto è completamente open-source, esistono migliaia di cloni, e altri PCB che utilizzano lo stesso chipset.
- Il codice utilizza una struttura simile al c++/c#, si programma nell'[[arduino ide]] ([[Coding]])

Esistono diverse versioni di schde Arduino, recentemente, hanno integrato anche dei chipset ARM, l'Arduino vuole probabilmente cimentarsi nella creazione di SBC (single board computers), come gli RPI (Raspberry Pi)

Per progetti elettronici vengono utilizzati maggiormente le schede Arduino Uno, ci sono diverse versioni, 3,4, preceduti dalla R (UNO R3, UNO R4)

UNO R4 presenta una porta usb-c invece che type B, più pratica per i dispositivi moderni, ha chip SMD di serie (a differenza di R3, che originariamente veniva fornito con SOC, o in versione SMD, più costosa).

Gli arduini hanno pin analogici e digitali (digitale 0/1, analogico range preciso di valori), molti dei sensori utilizzati (anche di temperatura, pioggia,...) sono digitali, e il protocollo di comunicazione è I2C, quindi basta un singolo PIN per ottenere dei valori utilizzabili.

I sensori di temperatura e umidità più utilizzati sono per esempio il DHT11 o il DHT22, le differenze tra i 2 sono: 
- Range di temperatura: 0/50ºC per l'11, -40/80ºC per il 22
- Range di umidità: 20/90% per l'11, 0/100% per il 22
- Prezzo: il 22 costa di più
- Tolleranza sui gradi: ±0.5ºC per il 22, ±2 per l'11
- Tolleranza sull'umidità: peggiore sull'11

