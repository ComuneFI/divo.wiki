![](media/logo.png)




**DIVO**
***Data Integration VOtes***









**Titolo documento:** Metodi di integrazione
**Applicazione: **DIVO
**Data: **2020/06/19
**Versione: **1.0
**Team**: DSI - Direzione Sistemi Informativi, PO Sviluppo Progetti Aziendali

  Il sistema mette a disposizione metodi di integrazione con l’applicativo locale di gestione dei seggi, che possono riguardare:
    1. L’intervento diretto di inserimento sul DB, tramite client di accessi al DB
    2. Creazione di workflow ETL
    3. Interfacce per il caricamento con specifici form
    4. Sistemi di upload di file CSV
****
  ******
    1.     ***Accesso diretto al DB****** –****** ******Il caricamento tramite DB avviene utilizzando dei software di accesso allo stesso (disponibili anche con licenza Open Source) che permettono di interfacciarsi con la base dati e mettono a disposizione funzionalità di caricamento massivo come file sql o csv. ***
  ***Tale operazione richiede una conoscenza approfondita dello schema dati e una dimestichezza dello stesso da parte di tutte le persone che si occuperanno di eseguire tale operazione. ***
  ***Si fa riferimento alla documentazione specifica di dettaglio delle tabelle di input di Divo.***
  ***Profili utente:****** tecnico informatico***
  ******
    2.     ***ETL****** – ******Il caricamento tramite ETL avviene utilizzando dei software di data integration che permettono di creare dei workflow che estraggono i dati dalla base dati sorgente, li trasformano adattandoli alla base dati di destinazione (ovvero DIVO) e infine li inseriscono nelle tabelle destinazione.***
  ***Questa è la soluzione adottata dal Comune di Firenze e portata a termine tramite lo strumento di data integration Penthao, utilizzabile con licenza Open Source. Pertanto sarebbe possibile riutilizzare i workflow creati per il comune adattandoli alla realtà del comune che acquisisce il software in riuso. Questa soluzione permette di automatizzare il ribaltamento dati dalle base dati sorgenti, richiedendo un piccolo sforzo iniziale per la configurazione dei workflow. Per tale soluzione è necessario conoscere la struttura dati in ingresso del workflow, la quale può essere gestita creando delle viste sulla base dati del sistema sorgente. ***************
  ***Profilo utente:****** tecnico informatico (configurazione), standard (a regime)***
  ******
    3.     ***GUI per inserimento****** - ******Divo mette a disposizione delle interfacce grafiche che permettono l’inserimento dei dati, tramite delle form di inserimento. Queste interfacce possono essere utilizzate da una molteplicità di utenti anche non esperti informatici e richiedono l’inserimento dei dati raggruppati per seggio di riferimento.***
  ***Si faccia riferimento alla documentazione funzionale per approfondire i servizi disponibili mediante questa modalità.***
  ***Profilo utente:****** standard***
  ******
    4.     ***Caricamento da file CSV****** - ******D******ivo mette a disposizione delle interfacce grafiche che permettono l’inserimento dei dati tramite upload di file CSV. Queste interfacce possono essere utilizzate da una molteplicità di utenti anche non esperti informatici e richiedono l’inserimento dei dati raggruppati per seggio di riferimento. Nel caricamento da CSV è necessario utilizzare il format presente sul sistema, scaricarlo, compilarlo e infine ricaricarlo sul sistema. Si presta di fare attenzione al formato del file CSV che viene estratto e non modificare le colonne o il carattere separatore.***
  ***Profilo utente:****** standard (con conoscenza di CSV)***





**Versioni del Documento**
|            |                 |                            |
|------------|-----------------|----------------------------|
|**Versione**|**Autore**       |**Contenuto**               |
|1.0         |Comune di Firenze|Prima versione del documento|
|            |                 |                            |
|            |                 |                            |
|            |                 |                            |
|            |                 |                            |

  ******
  ******

  ****
  ****
