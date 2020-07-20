




**DIVO**
**Data Integration ****VOtes**









**Titolo documento:** Manuale di utilizzo
**Applicazione: **DIVO
**Data: **2020/06/19
**Versione: **1.0
**Team**: DSI - Direzione Sistemi Informativi, PO Sviluppo Progetti Aziendali

**A****ccesso al sistema **
![](media/DocumentazioneDIVO1.png)
Una volta effettuato l’accesso al sistema, la pagina iniziale permette l’accesso agli step necessari per la corretta gestione del flusso di lavoro
![](media/DocumentazioneDIVO2.png)
Step1. **Recupero dati da Regione Toscana**
![](media/DocumentazioneDIVO3.png)
Il primo step consiste nel caricamento delle informazioni fornite da Regione Toscana mediante cooperazione applicativa attinenti all’elezione.
Per poter recuperare i dati è sufficiente accedere ai due servizi di recupero tramite l’apposito bottone e successivamente cliccare su Scarica dati.
Una volta scaricati i dati, questi restano disponibili per consultazione.
In dettaglio i dati riguardano:
    * SERVICE 2.1 - RECUPERA COMUNICAZIONI ELETTORALI
Il servizio restituisce l'elenco delle comunicazioni elettorali attivate sul sistema AWE per l'utente specificato e relativo all'ente (comune) passato in input. Ogni comunicazione è legata ad un evento elettorale di cui viene restituito il tipo.

  ![](media/DocumentazioneDIVO4.png)
  ![](media/DocumentazioneDIVO5.png)
    * SERVICE 2.2 - RECUPERA LISTE E CANDIDATI
  Il servizio restituisce l’elenco dei candidati presidente (di seguito chiamati candidati principali) che si sono presentati per ogni circoscrizione, le liste di appartenenza e i candidati che fanno parte delle liste (di seguito chiamati candidati secondari)
  ![](media/DocumentazioneDIVO6.png)
  ![](media/DocumentazioneDIVO7.png)

  Una volta recuperati i dati di configurazione, è possibile scaricarli in formato CSV per caricarli per proprio sistema di gestione delle fasi elettorali.
  Per procedere con il download è sufficiente Cliccare sulla voce del menu “Dati applicativo sorgente” e cliccare sulla sezione scarica dati
  ![](media/DocumentazioneDIVO8.png)
  A quel punto viene mostrata una schermata attraverso la quale è possibile scaricare il CSV contenente i candidati principali e/o il CSV contenente le liste e i relativi candidati secondari.
  ![](media/DocumentazioneDIVO9.png)

  Nel dettaglio:
    * CSV Candidato principale
  ![](media/DocumentazioneDIVO10.png)
    * CSV Liste e Candidati secondari
  ![](media/DocumentazioneDIVO11.png)
Dopo aver caricato le informazioni dal sistema regionale è necessario caricare le informazioni attinenti i candidati e le liste, dal sistema utilizzato dall’ente presso le sezioni per la registrazione dei dati dell’elezione. Queste informazioni possono essere caricate sia tramite strumenti che automatizzino il riversamento sulle tabelle di DIVO sia tramite le interfacce create per soddisfare tale esigenza.
**Proseguiamo con illustrate le i****nterfacce caricamento dati**** indicate a fine del precedente paragrafo.**
Cliccando sulla voce del menu “Dati applicativo sorgente” è possibile caricare da interfaccia i dati presenti nel sw dell’Ente.
![](media/DocumentazioneDIVO8.png)
I dati riguardano i candidati principali, le liste e i candidati secondari che poi verranno adoperati nella fase di configurazione e mapping degli id.
Dalle schermate è possibile: inserire i dati, visualizzarli, modificarli e cancellarli.
Caricamento Candidati principali
![](media/DocumentazioneDIVO12.png)
Caricamento Liste
![](media/DocumentazioneDIVO13.png)
 Caricamento candidati secondari
![](media/DocumentazioneDIVO14.png)

**Configura informazioni**
Una volta caricate le informazioni dal sistema dell’Ente queste devono essere configurate tramite mapping, al fine di poterle associare gli identificativi del sistema locale con gli identificativi richiesti dal servizio di interoperabilità.
Una volta fatto l’accesso alla sezione di configurazione di seguito riportata si potrà procedere alla configurazione dei vari dati: candidato principale, liste, candidato secondario.
  ![](media/DocumentazioneDIVO15.png)
  Le pagine di configurazione riportano nella barra sinistra i dati ricevuti dal SERVICE 2.2 e a destra le opzioni per la scelta del corrispettivo recuperato dal sw locale.
  ![](media/DocumentazioneDIVO16.png)
  La configurazione può avvenire selezionando i dati corretti dalla tendina ed in tal caso il sistema suggerisce il dato da associare evidenziandolo
  ![](media/DocumentazioneDIVO17.png)
  la configurazione può essere automatica (cliccando sull’apposito bottone)
  ![](media/DocumentazioneDIVO18.png)

  La configurazione può avvenire tramite caricamento di file CSV
  In tutti i casi l’utente deve convalidare la selezione cliccando sul pulsante Salva presente in fondo alla pagina

  ![](media/DocumentazioneDIVO19.png)

  L’operazione di configurazione si deve ripetere per le Liste
  ![](media/DocumentazioneDIVO20.png)
  E per candidati secondari
  ![](media/DocumentazioneDIVO21.png)

  In fase di salvataggio il sistema implementa dei meccanismi di alert che avvisano l’utilizzatore riguardo alla presenza di configurazioni doppie
  ![](media/DocumentazioneDIVO22.png)
  Dando indicazione delle configurazioni errate
  ![](media/DocumentazioneDIVO23.png)
  Inoltre in fase di invio dei dati, viene verificata la corretta e **completa **configurazione dei dati, senza la quale non sarebbe possibile procedere all’invio degli scrutini.
  ![](media/DocumentazioneDIVO24.png)

**Invio delle informazioni alla REGIONE TOSCANA**
  Una volta insediati i seggi e acquisite le informazioni dagli stessi è possibile trasmettere i dati alla Regione Toscana.
  Una volta effettuato l’accesso, tramite home page, alla sezione di invio si possono inviare i seguenti dati:
    1. AFFLUENZE
    2. SCRUTINI
    3. PREFERENZE
  I dati inviati riguardano la comunicazione elettorale attiva.
Gli invii dovrebbero riguardare i soli dati modificati, pertanto per ogni funzionalità è presente il relativo pulsante di invio selettivo. Nonostante questo viene messa a disposizione dell’utente anche la possibilità di effettuare un invio complessivo o di inviare una singola sezione di interesse.
Per modificare dati già trasmessi si prevede l'invio tramite nuova richiesta al servizio che procede quindi aggiornando i dati precedentemente ricevuti.
Alla sezione di invio si accede dalla home page cliccando sulla voce** I****NVIA DATI **presente sotto il rettangolo riguardante “**Invio delle informazioni alla REGIONE TOSCANA”**

La pagina di invio si presenta nel seguente modo:

Cliccando sulle singole voci è possibile accedere alle aree di interesse.
  **Affluenze**
Il SERVICE 3.1 - INVIA MODIFICA VOTANTI dà la possibilità di comunicare i dati di più sezioni

Il sistema mette a disposizione due funzionalità: Invia dati solo modificati per inviare le sole affluenze variate e invia tutto per l’invio di tutte le affluenze, si consiglia di usare la seconda funzionalità solamente se è effettivamente necessario.
  **Scrutini**
Il SERVICE 3.2 - INVIO MODIFICA SCRUTINI permette l’invio relativo alla comunicazione delle preferenze attinenti i candidato presidente e delle liste se presenti, in alternativa il voto delle liste è impostato a 0. L’invio avviene **una sezione alla volta****.**



  **Preferenze**
Il SERVICE 3.3 - INVIO MODIFICA PREFERENZE permette l’invio relativo ai voti ricevuti dai candidati secondari. L’invio avviene **una sezione alla volta.**





**Stati**
In qualsiasi momento è possibile avere indicazione sull'avanzamento del percorso, ed è messa a disposizione una visualizzazione grafica che ne semplifica la visualizzazione in forma di timeline.
    * Stato dell’Evento: mostra tutti i possibili stati in cui si può trovare l’elezione e la sequenza corretta di gestione della stessa. Lo stato sul quale siamo posizionati viene evidenziato in blu scuro
![](media/DocumentazioneDIVO25.png)
Nell’esempio in figura l’evento si trova nello stato ***Config******. Candidati di Preferenza*** vuol dire che sono terminate le operazioni di configurazione e il sistema è pronto per gestire lo stato successivo **POST_AFFLUENCE** che riguarda l’invio e modifica delle affluenze


![](media/DocumentazioneDIVO26.png)
Stato sezioni: Lo stesso layout è adoperato per la visualizzazione dello stato delle singole sezioni.
![](media/DocumentazioneDIVO27.png)
Lo stato delle singole sezioni mostra in dettaglio lo stato di avanzamento delle elezioni all’interno dei singoli seggi.

**Archivio logs Divo**

Tutte le operazioni di interoperabilità vengono registrate dal sistema e mostrate in una apposita sezione a cui si accede dalla homepage cliccando sulla voce **Archivio logs Divo**
La sezione permette di scendere nel dettaglio degli esiti delle chiamate effettuate da Divo verso le API esposte da REGIONE TOSCANA
![](media/DocumentazioneDIVO28.png)
L’elenco dei log è organizzato in pagine e mette a disposizione dei filtri per poter vedere solo i log di interesse (es. Invii falliti)
Cliccando sul bottone di dettaglio records è possibile avere una indicazione dei dati coinvolti nell’invio ed eventualmente filtrarli per sezione, tramite apposita tendina.

![](media/DocumentazioneDIVO29.png)

Cliccando invece direttamente sull’esito della operazione, è possibile accedere ad una pagina di verifica tecnica dove vengono riportati i dettagli di indirizzo del servizio utilizzato, payload utilizzato e risposta ricevuta.
![](media/DocumentazioneDIVO30.png)





**Versioni del Documento**
|            |                 |                            |
|------------|-----------------|----------------------------|
|**Versione**|**Autore**       |**Contenuto**               |
|1.0         |Comune di Firenze|Prima versione del documento|
|            |                 |                            |
|            |                 |                            |
|            |                 |                            |
|            |                 |                            |
