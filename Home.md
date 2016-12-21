## **Wiki Progetto Java-Socket**
### **Compito**
Questo programma ha la funzione di creare una connessione tra un Server e un Client attraverso l'uso dei socket per comunicare sia da computer diversi sia sullo stesso utilizzando più prompt.

### **Descrizione**
Il linguaggio di programmazione utilizzato è Java attraverso l'uso del programma NetBeans.<br>
Il lavoro ha avuto inizio con la creazione dei progetti "Java-Sockets-Client" e "Java-Sockets-Server" con le rispettive classi:<br>
- "ClientTesto.java" e' la classe che serve per connettersi ad un Server usando i socket ed inviare il testo ricevuto dalla linea di comando. Utilizza una "Thread" per l'ascolto dei messaggi provenienti dal Server.
- "listener.java" e' una classe "runnable" che serve ad agire quando il Client riceve testo dal Server, e lo scrive su terminale. Nel caso in cui riceva "Bye." chiude il socket e termina il Client.
- "ServerTestoMultiThreaded.java" gestisce il Server che attende richieste di connessioni da Clients e li gestisce in modo contemporaneo generando un socket "worker" per ogni connessione.
- "SocketWorker.java" ha il compito di gestire la connessione al socket da parte di un Client. Elabora il testo ricevuto che in questo caso viene semplicemente mandato indietro con l'aggiunta di un'indicazione (testo che viene dal Server).<br>
Successivamente c'è stato un supplemento di destinazione nelle variabili di sistema collegata a NetBeans per poter eseguire la creazione dei "nomeFile.class" delle classi precedentemente descritte. Con questi nuovi file abbiamo dato il via alla connessione Client-Server attraverso i seguenti comandi inseriti sul prompt: 
* per il Server<br>
    - cd Documents\NetBeansProjects\Java-Sockets-Server\src
    - java ServerTestoMultiThreaded 1234
* per il Client<br>
    - cd Documents\NetBeansProjects\Java-Sockets-Client\src
    - java client-Testo localhost 1234 <br>

A questo punto iniziano le modifiche apportate al codice:<br>
1. aggiunta della richiesta di inserimento del nickname da parte del Client attraverso il codice seguente inserito nella classe "ClientTesto.java"<br>
   String nickname = null;<br>
        try{<br>
            System.out.println("Inserisci il nickname");<br>
            nickname = (new BufferedReader(new InputStreamReader(System.in))).readLine();<br>
        } catch(IOException e) { <br>
            System.out.println("I/O Error");<br>
            System.exit(-1); <br>
        }<br>
2. la possibilità di avere la lista dei Client connessi, attraverso l'inserimento del comando "ListaUtenti" sul Client inviato al Server e con il codice qui riportato inserito nella classe "socketWorker.java" nel programma del Socket<br>
             <p>&nbsp;&nbsp;"String line = "";"</p>
             <p>&nbsp;&nbsp;"String line = "";"</p>
             int clientPort = client.getPort(); //il "nome" del mittente (client)<br>
             nickname = in.readLine();<br>
             ServerTestoMultiThreaded.nicks.add(nickname);<br>
             while(line != null){<br>
                 try{<br>
                     line = in.readLine();<br>
                     if(line.equals("ListaUtenti")){<br>
                         for(int i = 0; i < ServerTestoMultiThreaded.nicks.size(); i++){<br>
                             System.out.println((String) ServerTestoMultiThreaded.nicks.get(i));<br>
                         }<br>
                     }<br>
                     else{   <br>
                         //Manda lo stesso messaggio appena ricevuto con in aggiunta il "nome" del client<br>
                         out.println(nickname + ">> " + line);<br>
                         //scrivi messaggio ricevuto su terminale<br>
                         System.out.println(nickname + ">> " + line);<br>
                     }<br>
                 } catch (IOException e) {<br>
                     System.out.println("lettura da socket fallito");<br>
                     System.exit(-1);<br>
                 }<br>