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

Il Transmission Control Protocol (**TCP**) è un protocollo di rete a pacchetto di livello di trasporto, appartenente alla suite di protocolli Internet, che si occupa di controllo della trasmissione ovvero rendere affidabile la comunicazione dati in rete tra mittente e destinatario. ![](https://github.com/Ayoub-Bettaieb-Peano-5C/ChatTCP/blob/master/ProtocolloTCP.png)


_**InetAddress**_: Rappresenta un indirizzo IP e/o un nome di dominio che risolve in modo trasparente utilizzando un servizio DNS;

_**close()**_: Chiude il socket;

È possibile leggere da file una _linea_ per volta, invece di un _carattere_ per volta. Questo permette anche la lettura di interi, reali, ecc.<br>
Per poter leggere una linea per volta, è necessario creare un oggetto **BufferedReader** (verrà approfondito con la descrizione delle classi).

In entrambi i lati, Client e Server, si dichiara un Socket:
* Nel **Client** si specifica sia l'indirizzo sia la porta;
* Nel **Server** si specifica solo la porta;

Viene utilizzato un Thread.<br>

**Cos'è un Thread?**<br>
Un thread è una suddivisione di un processo in due o più filoni o sottoprocessi che vengono eseguiti concorrentemente da un sistema di elaborazione monoprocessore o multiprocessore o multicore.







