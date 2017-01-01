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



    La variabile di sistema PATH può essere impostata utilizzando la utility Sistema nel Pannello di controllo di Windows o nel file di avvio della shell in Linux e Solaris.

Successivamente si deve modificare la variabile di sistema PATH che è la variabile utilizzata dal Sistema Operativo per individuare gli eseguibili richiesti dalla riga di comando o dalla finestra del terminale. Per attuare questa modifica si devono seguire i seguenti passaggi:
- Pannello di controllo di Windows (su Mac OS X non è necessaria questa modifica)
- Sistema
- Impostazioni di sistema avanzate
- Variabili d'ambiente (situata nella tab 'Avanzate')
- nelle variabili di sistema selezionare la variabile PATH e infine 'Modifica'.
Qui ci si ritrova nella finestra Modifica variabile di sistema dove si deve specificare il valore della variabile di ambiente PATH.
Finito questo processo si trasformano i file ".java" in file ".class" eseguibile dal prompt con il comando javac <nome_classe.java>.
Con questi nuovi file si da il via alla connessione Client-Server attraverso i seguenti comandi inseriti sul prompt: 
* per il Server<br>
    - cd Documents\NetBeansProjects\Java-Sockets-Server\src
    - java ServerTestoMultiThreaded 1234
* per il Client<br>
    - cd Documents\NetBeansProjects\Java-Sockets-Client\src
    - java client-Testo localhost 1234 <br>

A questo punto iniziano le modifiche apportate al codice:<br>

```Java
//1. aggiunta della richiesta di inserimento del nickname da parte del Client attraverso il codice seguente inserito nella 
//classe "ClientTesto.java"

   String nickname = null;
        try{
            System.out.println("Inserisci il nickname");
            nickname = (new BufferedReader(new InputStreamReader(System.in))).readLine();
        } catch(IOException e) {
            System.out.println("I/O Error");
            System.exit(-1);
        }
//2. la possibilità di avere la lista dei Client connessi, attraverso l'inserimento del comando "ListaUtenti" sul Client
//inviato al Server e con il codice qui riportato inserito nella classe "socketWorker.java" nel programma del Socket

             String line = "";
             int clientPort = client.getPort(); //il "nome" del mittente (client)
             nickname = in.readLine();
             ServerTestoMultiThreaded.nicks.add(nickname);
             while(line != null){
                 try{
                     line = in.readLine();
                     if(line.equals("ListaUtenti")){
                         for(int i = 0; i < ServerTestoMultiThreaded.nicks.size(); i++){
                             System.out.println((String) ServerTestoMultiThreaded.nicks.get(i));
                         }
                     }
                     else{   
                         //Manda lo stesso messaggio appena ricevuto con in aggiunta il "nome" del client
                         out.println(nickname + ">> " + line);
                         //scrivi messaggio ricevuto su terminale
                         System.out.println(nickname + ">> " + line);
                     }
                 } catch (IOException e) {
                     System.out.println("lettura da socket fallito");
                     System.exit(-1);
                 }
```