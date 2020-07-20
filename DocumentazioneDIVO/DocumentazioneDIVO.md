**DIVO**

**Data Integration VOtes**

**Titolo documento:** Manuale di utilizzo

**Applicazione:** DIVO

**Data:** 2020/06/19

**Versione:** 1.0

**Team**: DSI - Direzione Sistemi Informativi, PO Sviluppo Progetti
Aziendali

**Accesso al sistema **

![](.//media/image1.png){width="2.7122047244094487in"
height="2.369015748031496in"}

Una volta effettuato l'accesso al sistema, la pagina iniziale permette
l'accesso agli step necessari per la corretta gestione del flusso di
lavoro

![](.//media/image2.png){width="4.802099737532808in"
height="1.6771216097987751in"}

Step1. **Recupero dati da Regione Toscana**

![](.//media/image3.png){width="4.833350831146107in"
height="1.85419728783902in"}

Il primo step consiste nel caricamento delle informazioni fornite da
Regione Toscana mediante cooperazione applicativa attinenti
all'elezione.

Per poter recuperare i dati è sufficiente accedere ai due servizi di
recupero tramite l'apposito bottone e successivamente cliccare su
Scarica dati.

Una volta scaricati i dati, questi restano disponibili per
consultazione.

In dettaglio i dati riguardano:

-   SERVICE 2.1 - RECUPERA COMUNICAZIONI ELETTORALI

Il servizio restituisce l\'elenco delle comunicazioni elettorali
attivate sul sistema AWE per l\'utente specificato e relativo all\'ente
(comune) passato in input. Ogni comunicazione è legata ad un evento
elettorale di cui viene restituito il tipo.

> ![](.//media/image4.png){width="4.7916994750656166in"
> height="0.9999562554680665in"}
>
> ![](.//media/image5.png){width="4.78125in"
> height="2.5625251531058617in"}

-   SERVICE 2.2 - RECUPERA LISTE E CANDIDATI

> Il servizio restituisce l'elenco dei candidati presidente (di seguito
> chiamati candidati principali) che si sono presentati per ogni
> circoscrizione, le liste di appartenenza e i candidati che fanno parte
> delle liste (di seguito chiamati candidati secondari)
>
> ![](.//media/image6.png){width="4.7916994750656166in"
> height="1.1770877077865267in"}
>
> ![](.//media/image7.png){width="4.802099737532808in"
> height="2.5625251531058617in"}
>
> Una volta recuperati i dati di configurazione, è possibile scaricarli
> in formato CSV per caricarli per proprio sistema di gestione delle
> fasi elettorali.
>
> Per procedere con il download è sufficiente Cliccare sulla voce del
> menu "Dati applicativo sorgente" e cliccare sulla sezione scarica dati
>
> ![](.//media/image8.png){width="4.7916994750656166in"
> height="0.9583595800524934in"}
>
> A quel punto viene mostrata una schermata attraverso la quale è
> possibile scaricare il CSV contenente i candidati principali e/o il
> CSV contenente le liste e i relativi candidati secondari.
>
> ![](.//media/image9.png){width="4.78125in"
> height="1.7916754155730534in"}
>
> Nel dettaglio:

-   CSV Candidato principale

> ![](.//media/image10.png){width="4.78125in"
> height="2.3229560367454067in"}

-   CSV Liste e Candidati secondari

> ![](.//media/image11.png){width="4.760450568678915in"
> height="2.5833377077865265in"}

Dopo aver caricato le informazioni dal sistema regionale è necessario
caricare le informazioni attinenti i candidati e le liste, dal sistema
utilizzato dall'ente presso le sezioni per la registrazione dei dati
dell'elezione. Queste informazioni possono essere caricate sia tramite
strumenti che automatizzino il riversamento sulle tabelle di DIVO sia
tramite le interfacce create per soddisfare tale esigenza.

##### Proseguiamo con illustrate le interfacce caricamento dati indicate a fine del precedente paragrafo.

Cliccando sulla voce del menu "Dati applicativo sorgente" è possibile
caricare da interfaccia i dati presenti nel sw dell'Ente.

![](.//media/image8.png){width="4.7916994750656166in"
height="0.9583595800524934in"}

I dati riguardano i candidati principali, le liste e i candidati
secondari che poi verranno adoperati nella fase di configurazione e
mapping degli id.

Dalle schermate è possibile: inserire i dati, visualizzarli, modificarli
e cancellarli.

Caricamento Candidati principali

![](.//media/image12.png){width="4.8125in" height="1.85419728783902in"}

Caricamento Liste

![](.//media/image13.png){width="4.802099737532808in"
height="2.010459317585302in"}

Caricamento candidati secondari

![](.//media/image14.png){width="4.833350831146107in"
height="2.4271030183727036in"}

##### **Configura informazioni**

Una volta caricate le informazioni dal sistema dell'Ente queste devono
essere configurate tramite mapping, al fine di poterle associare gli
identificativi del sistema locale con gli identificativi richiesti dal
servizio di interoperabilità.

Una volta fatto l'accesso alla sezione di configurazione di seguito
riportata si potrà procedere alla configurazione dei vari dati:
candidato principale, liste, candidato secondario.

> ![](.//media/image15.png){width="4.739599737532808in"
> height="2.5833377077865265in"}
>
> Le pagine di configurazione riportano nella barra sinistra i dati
> ricevuti dal SERVICE 2.2 e a destra le opzioni per la scelta del
> corrispettivo recuperato dal sw locale.
>
> ![](.//media/image16.png){width="4.78125in"
> height="2.2916819772528436in"}
>
> La configurazione può avvenire selezionando i dati corretti dalla
> tendina ed in tal caso il sistema suggerisce il dato da associare
> evidenziandolo
>
> ![](.//media/image17.png){width="4.697950568678915in"
> height="2.270839895013123in"}
>
> la configurazione può essere automatica (cliccando sull'apposito
> bottone)
>
> ![](.//media/image18.png){width="4.822950568678915in"
> height="2.572930883639545in"}
>
> La configurazione può avvenire tramite caricamento di file CSV
>
> In tutti i casi l'utente deve convalidare la selezione cliccando sul
> pulsante Salva presente in fondo alla pagina
>
> ![](.//media/image19.png){width="4.7916994750656166in"
> height="2.552090988626422in"}
>
> L'operazione di configurazione si deve ripetere per le Liste
>
> ![](.//media/image20.png){width="4.78125in" height="2.53125in"}
>
> E per candidati secondari
>
> ![](.//media/image21.png){width="5.035847550306212in"
> height="2.653303805774278in"}
>
> In fase di salvataggio il sistema implementa dei meccanismi di alert
> che avvisano l'utilizzatore riguardo alla presenza di configurazioni
> doppie
>
> ![](.//media/image22.png){width="4.833350831146107in"
> height="2.54168416447944in"}
>
> Dando indicazione delle configurazioni errate
>
> ![](.//media/image23.png){width="6.000024059492564in"
> height="0.5981474190726159in"}
>
> Inoltre in fase di invio dei dati, viene verificata la corretta e
> **completa** configurazione dei dati, senza la quale non sarebbe
> possibile procedere all'invio degli scrutini.
>
> ![](.//media/image24.png){width="4.739599737532808in"
> height="2.354202755905512in"}

##### 

##### **Invio delle informazioni alla REGIONE TOSCANA**

> Una volta insediati i seggi e acquisite le informazioni dagli stessi è
> possibile trasmettere i dati alla Regione Toscana.
>
> Una volta effettuato l'accesso, tramite home page, alla sezione di
> invio si possono inviare i seguenti dati:

1.  AFFLUENZE

2.  SCRUTINI

3.  PREFERENZE

##### I dati inviati riguardano la comunicazione elettorale attiva.

Gli invii dovrebbero riguardare i soli dati modificati, pertanto per
ogni funzionalità è presente il relativo pulsante di invio selettivo.
Nonostante questo viene messa a disposizione dell'utente anche la
possibilità di effettuare un invio complessivo o di inviare una singola
sezione di interesse.

##### Per modificare dati già trasmessi si prevede l\'invio tramite nuova richiesta al servizio che procede quindi aggiornando i dati precedentemente ricevuti.

##### Alla sezione di invio si accede dalla home page cliccando sulla voce **INVIA DATI** presente sotto il rettangolo riguardante "**Invio delle informazioni alla REGIONE TOSCANA"**

La pagina di invio si presenta nel seguente modo:

Cliccando sulle singole voci è possibile accedere alle aree di
interesse.

> **Affluenze**

##### Il SERVICE 3.1 - INVIA MODIFICA VOTANTI dà la possibilità di comunicare i dati di più sezioni

Il sistema mette a disposizione due funzionalità: Invia dati solo
modificati per inviare le sole affluenze variate e invia tutto per
l'invio di tutte le affluenze, si consiglia di usare la seconda
funzionalità solamente se è effettivamente necessario.

> **Scrutini**

##### Il SERVICE 3.2 - INVIO MODIFICA SCRUTINI permette l'invio relativo alla comunicazione delle preferenze attinenti i candidato presidente e delle liste se presenti, in alternativa il voto delle liste è impostato a 0. L'invio avviene **una sezione alla volta.**

> **Preferenze**

Il SERVICE 3.3 - INVIO MODIFICA PREFERENZE permette l'invio relativo ai
voti ricevuti dai candidati secondari. L'invio avviene **una sezione
alla volta.**

##### **Stati**

In qualsiasi momento è possibile avere indicazione sull\'avanzamento del
percorso, ed è messa a disposizione una visualizzazione grafica che ne
semplifica la visualizzazione in forma di timeline.

-   Stato dell'Evento: mostra tutti i possibili stati in cui si può
    trovare l'elezione e la sequenza corretta di gestione della stessa.
    Lo stato sul quale siamo posizionati viene evidenziato in blu scuro

![](.//media/image25.png){width="1.59211832895888in"
height="3.645840988626422in"}

##### Nell'esempio in figura l'evento si trova nello stato **Config. Candidati di Preferenza** vuol dire che sono terminate le operazioni di configurazione e il sistema è pronto per gestire lo stato successivo **POST\_AFFLUENCE** che riguarda l'invio e modifica delle affluenze

![](.//media/image26.png){width="2.072949475065617in"
height="2.4895964566929134in"}

Stato sezioni: Lo stesso layout è adoperato per la visualizzazione dello
stato delle singole sezioni.

![](.//media/image27.png){width="1.520900043744532in"
height="2.2083464566929134in"}

Lo stato delle singole sezioni mostra in dettaglio lo stato di
avanzamento delle elezioni all'interno dei singoli seggi.

##### **Archivio logs Divo**

##### Tutte le operazioni di interoperabilità vengono registrate dal sistema e mostrate in una apposita sezione a cui si accede dalla homepage cliccando sulla voce **Archivio logs Divo**

La sezione permette di scendere nel dettaglio degli esiti delle chiamate
effettuate da Divo verso le API esposte da REGIONE TOSCANA

![](.//media/image28.png){width="4.7916994750656166in"
height="2.572930883639545in"}

L'elenco dei log è organizzato in pagine e mette a disposizione dei
filtri per poter vedere solo i log di interesse (es. Invii falliti)

Cliccando sul bottone di dettaglio records è possibile avere una
indicazione dei dati coinvolti nell'invio ed eventualmente filtrarli per
sezione, tramite apposita tendina.

![](.//media/image29.png){width="4.375049212598425in"
height="2.156258748906387in"}

Cliccando invece direttamente sull'esito della operazione, è possibile
accedere ad una pagina di verifica tecnica dove vengono riportati i
dettagli di indirizzo del servizio utilizzato, payload utilizzato e
risposta ricevuta.

![](.//media/image30.png){width="5.166881014873141in"
height="2.2255304024496936in"}

**Versioni del Documento**

  **Versione**   **Autore**          **Contenuto**
  -------------- ------------------- ------------------------------
  1.0            Comune di Firenze   Prima versione del documento
                                     
                                     
                                     
                                     
