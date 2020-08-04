In questa sezione vengono riportate le configurazioni avanzate che è possibile impostare su Divo.

## Stati delle Sezioni - Configurazione numero di Affluenze
Di default con le configurazioni di environment (.env.local file) e database (tabelle states e statesxgrant), Divo supporta 3 avanzamenti di stato per le affluenze.
E' possibile modificare tale numero, agendo con i seguenti passi.
1. RT_AFF_STATES: contiene la lista degli stati che può assumere una comunicazione o un evento in seguito all’invio delle affluenze di una certa comunicazione (da modificare solamente se cambiano le configurazioni); nel nostro caso possiamo modificarne il contenuto aggiungendo allo stato READY (che è lo stato di partenza delle sezioni) tutti gli stati seguenti che le sezioni assumeranno durante l'invio delle affluenze (deve essere inserito il codice dello stato, come ad esempio POST_AFFLUENZE_N; **attenzione, assicurarsi che il codice attribuito sia univoco a livello di tabella states**)
2. Aggiornare la tabella STATES, togliendo gli stati non più necessari (POST_AFFLUENZE_1, ..., POST_AFFLUENZE_3) ed aggiungendo i nuovi stati di interesse (ad esempio POST_AFFLUENZE_N)

![](media/states.png) 

3. Aggiornare la tabella STATESXGRANT andando ad inserire i legami stato-stato ed abilitarli in modo che dallo stato READY si vada sul primo dei nuovi stati delle affluenze, e così anche per i nuovi stati, fino a collegare l'ultimo stato con il primo stato successivo (POST_POLL). I legami sono validi quando il campo `enabled` è impostato a TRUE.

![](media/statesxgrant1.png) 
![](media/statesxgrant2.png) 

## Altre configurazioni di Environment (.env.local)
* DATABASE_URL: da popolare con stringa di connessione pgsql 
* BICORE_SCHEMA: da modificare se lo schema del database è diverso dal default 
* RT_HOST: end-point del servizio Regione Toscana 
* RT_GET*: paths dei servizi di recupero dati all’interno dell’end-point del servizio Regione Toscana (da modificare solo se i servizi cambiano path) 
* RT_PUT*: paths dei servizi di invio dati all’interno dell’end-point del servizio Regione Toscana (da modificare solo se i servizi cambiano path) 
* RT_EVENT_CONFIG_LIST: contiene la lista delle possibili configurazioni restituite dai servizi Regione Toscana (da modificare solo se cambiano configurazioni) 
* PROXY*: contengono le informazioni relative ad un proxy nel caso che l’applicativo venga distribuito dietro al proxy stesso 
* SYSTEM_DEST=Nominativo del sistema/ente destinazione (è una label che viene utilizzata all’interno del sw, ad esempio ‘REGIONE TOSCANA’) 
* SYSTEM_SOURCE= Nominativo del sistema/fonte dati sorgente (è una label che viene utilizzata all’interno del sw) 

#### Versioni della Pagina
|            |                     |                                |
|------------|---------------------|--------------------------------|
|**Versione**|**Autore**           |**Contenuto**                   |
|1.0     |Comune di Firenze|2020/08/04, Prima versione del documento|