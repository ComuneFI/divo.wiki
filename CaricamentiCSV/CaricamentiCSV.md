![](.//media/image1.png){width="2.1770833333333335in"
height="1.0833333333333333in"}

**DIVO**

**Data Integration VOtes**

**Titolo documento:** Caricamento CSV

**Applicazione:** DIVO

**Data:** 2020/07/07

**Versione:** 1.0

**Team**: DSI - Direzione Sistemi Informativi, PO Sviluppo Progetti
Aziendali

Per caricare i dati all'interno di DIVO, utilizzando i tracciati CSV
estratti dai software sorgenti, accedere alla sezione dedicata cliccando
sulla voce Carica Dati, presente nel menu "Dati applicativo sorgente"

![](.//media/image2.png){width="6.84375in" height="2.48125in"}

Comparirà l'elenco degli eventi attivi per il comune, selezionare
l'evento di interesse cliccando sulla voce CARICA DATI.

Dalla schermata è possibile inserire le informazioni riguardanti il
candidato principale le liste e i candidati che appoggiano le liste, da
associare all'ente. Essendo le anagrafiche dei candidati e delle liste,
associate all'Ente e non ai singoli eventi, il file da caricare è unico
per tutti gli eventi.

![](.//media/image3.png){width="6.21875in"
height="2.7597222222222224in"}

**Per il caricamento dei file, assicurarsi che i tracciati abbiano i
nomi delle colonne uguali a quelli definiti nel documento e che i dati
siano separati da apposito carattere separatore ";"**

**Ove prevista la colonna Timestamp inserire la data e ora del dato, il
valore del Timestamp viene utilizzato per discriminare i dati variati
rispetto all'ultimo invio. Se il dato non viene specificato il sistema
assegna in automatico la data e ora di caricamento dei dati.**

**Carica Candidato Presidente**

Il sistema mostra i dati relativi i candidati principali:

![](.//media/image4.png){width="6.142361111111111in"
height="3.2111111111111112in"}

Per caricare il file e necessario selezionarlo tramite la funzionalità
Scegli File e successivamente cliccare sul pulsante "Upload CSV e Salva"

Per ogni candidato vengono esplicitati i seguenti dati:

-   Nome: Nome del candidato;

-   Cognome: Cognome del candidato;

-   IdSource: Id del candidato all'interno del software sorgente

Al fine del corretto inserimento sul DB, il tracciato delle sezioni
**DEVE**:

-   Avere i campi Nome, Cognome, IdSource separati dal carattere ";"

-   L'idSource NON deve ripetersi più di una volta all'interno del file
    essendo il dato utilizzato per riferire in modo univoco il candidato
    presidente nei successivi caricamenti

**Carica Liste**

Il sistema mostra i dati relativi alle liste:

![](.//media/image5.png){width="6.227777777777778in"
height="3.2930555555555556in"}

Per caricare il file e necessario selezionarlo tramite la funzionalità
Scegli File e successivamente cliccare sul pulsante "Upload CSV e Salva"

Per ogni lista vengono esplicitati i seguenti dati:

-   ListaDesc: Descrizione della lista (es. POPOLO TOSCANO);

-   NomeCand: Cognome del candidato presidente della lista;

-   IdSource: Id della lista all'interno del software sorgente

Al fine del corretto inserimento sul DB, il tracciato delle sezioni
**DEVE**:

-   Avere i campi ListaDesc, NomeCand, IdSource separati dal carattere
    ";"

-   L'idSource NON deve ripetersi più di una volta all'interno del file
    essendo il dato utilizzato per riferire in modo univoco la lista nei
    successivi caricamenti

**Carica Candidati Liste**

Il sistema mostra i dati relativi ai candidati che appoggiano le liste:

![](.//media/image6.png){width="6.3284722222222225in"
height="3.0861111111111112in"}

Per caricare il file e necessario selezionarlo tramite la funzionalità
Scegli File e successivamente cliccare sul pulsante "Upload CSV e Salva"

Per ogni candidato vengono esplicitati i seguenti dati:

-   Nome: Nome del candidato;

-   Cognome: Cognome del candidato;

-   IdSource: Id del candidato all'interno del software sorgente

-   IdSourceLista: Id della lista all'interno del software sorgente

Al fine del corretto inserimento sul DB, il tracciato delle sezioni
**DEVE**:

-   Avere i campi Nome, Cognome, IdSource, IdSourceLista separati dal
    carattere ";"

-   L'idSource NON deve ripetersi più di una volta all'interno del file
    essendo il dato utilizzato per riferire in modo univoco il candidato
    nei successivi caricamenti

**Carica Sezioni**

Prima di poter inserire i dati relativi alle affluenze e agli scrutini è
necessario inserire le sezioni coinvolte.

![](.//media/image7.png){width="6.34375in"
height="1.4805555555555556in"}

Per caricare il file e necessario selezionarlo tramite la funzionalità
Scegli File e successivamente cliccare sul pulsante "Upload CSV e Salva"

![](.//media/image8.png){width="4.78125in"
height="2.1770833333333335in"}

Dopo il caricamento viene mostrato l'elenco delle sezioni presenti sul
sistema.

![](.//media/image9.png){width="5.911111111111111in" height="2.60625in"}

Per ogni sezione vengono esplicitati i seguenti dati:

-   Evento\_id: Identificativo DIVO dell'Evento scelto per il
    caricamento;

-   Evento: Breve descrizione dell'Evento;

-   Circo\_id: Identificativo DIVO della circoscrizione di cui fa parte
    il Comune;

-   Circ\_desc: Breve descrizione della Circoscrizione

-   Rxsezione\_id: Identificativo DIVO della sezione

-   Numero: Numero della sezione (es. 1,2,\...) - DATO PRESENTE SU FILE
    CSV

-   Descrizione: Breve descrizione della sezione (es. Sezione 1, Sezione
    2,\....) - DATO PRESENTE SU FILE CSV

> Al fine del corretto inserimento sul DB, il tracciato delle sezioni
> **DEVE**:

-   Avere i campi Numero e Descrizione separati dal carattere ";"

-   Il Numero di una sezione NON deve ripetersi più di una volta
    all'interno del file essendo il dato utilizzato per riferire in modo
    univoco la sezione nei successivi caricamenti

> Ogni nuovo caricamento comporta **la cancellazione delle precedenti
> sezioni** associate all'evento, risulta quindi impossibile effettuare
> dei nuovi caricamenti se almeno una sezione è associata ad una
> comunicazione (Affluenze, Scrutini o altro). Si consiglia quindi di
> controllare accuratamente che l'inserimento sia corretto, prima di
> procedere con le fasi successive.
>
> **Tutte le sezioni DEVONO essere caricate un'unica volta prima di
> procedere con altri inserimenti.**
>
> **Nel caso in cui si rendesse necessario caricare nuovamente le
> sezioni perché in fase successiva ci si è accorti di un errore, sarà
> necessario settare nuovamente l'Evento elettorale ripartendo dal
> RECUPERA INFORMAZIONI DA REGIONE TOSCANA ed eseguire nuovamente TUTTE
> le successive operazioni di configurazione ed invio.**

**Carica Affluenze: REGIONALI -- Affluenza \***

Dalla pagina di caricamento è possibile vedere i dati presenti,
scaricare il tracciato e caricare il file compilato.

![](.//media/image10.png){width="6.002777777777778in"
height="1.6666666666666667in"}

Per distinguere le diverse affluenze è necessario inserire nel file da
caricare, l'informazione dell'id in DIVO di tale comunicazione (il dato
Confxcandidato\_id).

Il tracciato delle affluenze prevede i seguenti dati:

-   Sezione: numero sezione

-   Confxvotanti\_id: ID Divo della comunicazione;

-   Voti Maschi: numero votanti maschi (DA INSERIRE IN CASO DI
    COMUNICAZIONE FINALE)

-   Voti Femmine: numero votanti femmine (DA INSERIRE IN CASO DI
    COMUNICAZIONE FINALE)

-   Voti Totali: numero votanti totali (DA INSERIRE IN CASO DI
    COMUNICAZIONE PARZIALE)

-   Timestamp: timestamp di rilevazione del dato (UTILIZZATO PER
    DISTINGUERE I DATI MODIFICATI)

Nel caso in cui il timestamp non fosse presente, il sistema assegna in
automatico il timestamp dell'istante di caricamento.

Una volta caricati i dati vengono mostrati a video corredati delle
informazioni attinenti:

-   Evento\_id: Identificativo DIVO dell'Evento scelto per il
    caricamento;

-   Evento: Breve descrizione dell'Evento;

-   Circo\_id: Identificativo DIVO della circoscrizione di cui fa parte
    il Comune;

-   Circ\_desc: Breve descrizione della Circoscrizione

-   Rxsezione\_id: Identificativo DIVO della sezione

-   Numero: Numero della sezione

-   Descrizione: Breve descrizione della sezione

-   comunicazione\_desc: Descrizione della comunicazione

Il caricamento di un nuovo file di affluenze prevede venga invalidato il
pregresso (off = true) il quale verrà più considerato dato non valido.

Oltre al caricamento massivo le affluenze possono essere modificate per
la singola sezione, selezionando la sezione di interesse dalla tendina e
cliccando sulla voce MODIFICA DATI

![](.//media/image11.png){width="3.7840277777777778in"
height="1.6270833333333334in"}

A quel punto viene mostrata una maschera per l'inserimento dei dati e il
consolidamento degli stessi.

![](.//media/image12.png){width="4.822916666666667in"
height="1.3645833333333333in"}

Il caricamento della singola sezione comporta che venga invalidato il
pregresso associato alla sezione coinvolta.

**Carica Scrutini**

Prima di poter procedere con il caricamento dei relativi scrutini, è
necessario aver configurato i dati.

Infatti se tale operazione non è stata eseguita correttamente, le
sezioni di caricamento scrutini risultano disabilitate e viene mostrato
un messaggio di avviso.

![](.//media/image13.png){width="6.09375in"
height="3.3152777777777778in"}

**Carica Scrutinio Candidato Principale**

Dalla pagina di caricamento dello scrutinio del candidato principale è
possibile effettuare operazioni di Download e di Upload di file CSV.

-   Download File

    -   Report: File CSV che mostra i dati presenti sul DB

    -   Template: File CSV da utilizzare per successivi caricamenti

-   Upload File

    -   Template: File CSV compilato per il caricamento

![](.//media/image14.png){width="6.46875in"
height="2.9298611111111112in"}

Il report è costituito dai seguenti dati:

-   Evento: Descrizione evento elettorale

-   Circoscrizione: Descrizione circoscrizione

-   Sezione: Numero della sezione

-   Id Candidato: Id del candidato all'interno del software sorgente

-   Nome: Nome del candidato

-   Cognome: Cognome del candidato

-   Posizione: Posizione del candidato

-   Voti: Voti ricevuti dal candidato

-   Timestamp: Data e ora del dato

Al fine del corretto inserimento sul DB, il tracciato dello scrutinio
del candidato **DEVE**:

Essere costituito dalle seguenti colonne separate da ";"

-   Sezione: Numero della sezione

-   Id Candidato: Id del candidato all'interno del software sorgente

-   Nome: Nome del candidato (Opzionale)

-   Cognome: Cognome del candidato

-   Voti: Voti ricevuti dal candidato

-   Timestamp: Data e ora del dato

Nel caso di informazioni riguardanti i voti nulli il Cognome deve avere
i seguenti valori:

-   \_\_BIANCHE\_\_ (schede bianche)

-   \_\_CONTESTATE\_\_ (schede contestate)

-   \_\_NULLE\_\_ (schede nulle)

> E l'Id Candidato deve avere valore 0

Nel caso in cui il timestamp non fosse presente, il sistema assegna in
automatico il timestamp dell'istante di caricamento.

**Carica Scrutinio Liste**

Dalla pagina di caricamento dello scrutinio delle liste è possibile
effettuare operazioni di Download e di Upload di file CSV.

-   Download File

    -   Report: File CSV che mostra i dati presenti sul DB

    -   Template: File CSV da utilizzare per successivi caricamenti

-   Upload File

    -   Template: File CSV compilato per il caricamento

![](.//media/image15.png){width="4.791666666666667in"
height="2.09375in"}

Il report è costituito dai seguenti dati:

-   Evento: Descrizione evento elettorale

-   Circoscrizione: Descrizione circoscrizione

-   Sezione: Numero della sezione

-   Id Lista: Id della lista all'interno del software sorgente

-   Lista Preferenze: Descrizione della lista

-   Voti: Voti ricevuti dalla lista

-   Timestamp: Data e ora del dato

Al fine del corretto inserimento sul DB, il tracciato dello scrutinio
delle liste **DEVE**:

Essere costituito dalle seguenti colonne separate da ";"

-   Sezione: Numero della sezione

-   Id Lista: Id della lista all'interno del software sorgente

-   Lista Preferenze: Descrizione della lista

-   Voti: Voti ricevuti dalla lista

-   Timestamp: Data e ora del dato

Nel caso in cui il timestamp non fosse presente, il sistema assegna in
automatico il timestamp dell'istante di caricamento.

**Carica Scrutinio Preferenze di Lista**

Dalla pagina di caricamento dello scrutinio dei candidati che appoggiano
le liste è possibile effettuare operazioni di Download e di Upload di
file CSV.

-   Download File

    -   Report: File CSV che mostra i dati presenti sul DB

    -   Template: File CSV da utilizzare per successivi caricamenti

-   Upload File

    -   Template: File CSV compilato per il caricamento

> ![](.//media/image16.png){width="4.760416666666667in"
> height="2.0729166666666665in"}

Il report è costituito dai seguenti dati:

-   Evento: Descrizione evento elettorale

-   Circoscrizione: Descrizione circoscrizione

-   Sezione: Numero della sezione

-   Lista Preferenze: Descrizione della lista

-   Id Candidato: Id del candidato all'interno del software sorgente

-   Nome: Nome del candidato all'interno del software sorgente

-   Cognome: Cognome del candidato all'interno del software sorgente

-   Voti: Voti ricevuti dal candidato

-   Timestamp: Data e ora del dato

Al fine del corretto inserimento sul DB, il tracciato dello scrutinio
delle liste **DEVE**:

Essere costituito dalle seguenti colonne separate da ";"

-   Sezione: Numero della sezione

-   Id Lista Preferenze: Id della lista all'interno del software
    sorgente

-   Id Candidato: Id del candidato all'interno del software sorgente

-   Voti: Voti ricevuti dal candidato

-   Timestamp: Data e ora del dato

Nel caso in cui il timestamp non fosse presente, il sistema assegna in
automatico il timestamp dell'istante di caricamento.

**Modifica singola sezione**

Nel caso in cui si rendesse necessario inserire un dato tra affluenze e
scrutini per una singola sezione è sufficiente, all'interno della
relativa sezione di caricamento, selezionare la sezione di interesse e
cliccare sulla voce MODIFICA DATI.

![](.//media/image17.png){width="2.936111111111111in"
height="1.71875in"}

Inserire i dati da inserire e/o aggiornare e cliccare su Salva. I dati
deselezionati o vuoti non vengono salvati.

In questo caso la data e ora associata all'acquisizione del dato risulta
essere quella di salvataggio della stessa.

**Versioni del Documento**

  **Versione**   **Autore**          **Contenuto**
  -------------- ------------------- ------------------------------
  1.0            Comune di Firenze   Prima versione del documento
                                     
                                     
                                     
                                     
