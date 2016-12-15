## **Wiki Progetto Java-Socket**
### **Compito**
Questo programma ha la funzione di creare una connessione tra un Server e un Client attraverso l'uso dei socket per comunicare sia da computer diversi sia sullo stesso utilizzando più prompt.

### **Descrizione**
Il linguaggio di programmazione utilizzato è Java attraverso l'uso del programma NetBeans.<br>
Il lavoro ha avuto inizio con la creazione dei progetti "Java-Sockets-Client" e "Java-Sockets-Server" con le relative classi. Successivamente c'è stata l'aggiunta di una nuova destinazione nelle variabili di sistema collegata a NetBeans per poter eseguire la creazione dei "file.class" delle classi precedenti. Con questi nuovi file abbiamo dato il via alla connessione Client-Server attraverso i seguenti comandi inseriti sul prompt: 
* per il Server<br>
    - cd Documents\NetBeansProjects\Java-Sockets-Server\src
    - java ServerTestoMultiThreaded 1234
* per il Client<br>
    - cd Documents\NetBeansProjects\Java-Sockets-Client\src
    - java client-Testo localhost 1234 <br>

A questo punto iniziano le modifiche apportate al codice:<br>
1.  aggiunta della richiesta di inserimento del nickname da parte del Client;<br>
2.  la possibilità di avere la lista dei Client connessi, attraverso l'inserimento del comando "ListaUtenti" sul Client inviato al Server;