Gli obiettivi di questa esercitazione erano la completa comprensione del codice fornito dal professore. Una **Chat TCP** che ha la funzione di far comunicare due o piu' **Client** tra di loro attraverso un **Server**.

Due progetti sono stati creati per la realizzazione del codice:
* **ClientTCP** contenente due classi ClientTesto.java e Listener.java;
* **ServerTCP** contenente tre classi Evento.java, ServerTCP.java e socketWorker.java;

Questa è la struttura del protocollo **TCP** :<br>

![](https://github.com/Ayoub-Bettaieb-Peano-5C/ChatTCP/blob/master/Struttura%20TCP.png)

## **Fissiamo prima però qualche concetto generale sul Socket TCP**

Un **Socket** è formato dalla coppia **indirizzo IP** e **numero della porta**; è un punto di accesso/uscita:<br>
un processo che vuole inviare un messaggio lo fa uscire dal socket del client sapendo che un'infrastruttura esterna trasporterà i dati fino al socket del server;

![](https://github.com/Ayoub-Bettaieb-Peano-5C/ChatTCP/blob/master/Socket.jpg)

_**InetAddress**_: Rappresenta un indirizzo IP e/o un nome di dominio che risolve in modo trasparente utilizzando un servizio DNS;


