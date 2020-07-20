![](media/logo.png)




**DIVO**
**Data Integration Votes**









**Titolo documento:** Architettura DB
**Applicazione: **DIVO
**Data: **2020/06/19
**Versione: **1.0
**Team**: DSI - Direzione Sistemi Informativi, PO Sviluppo Progetti Aziendali


Il seguente documento ha lo scopo di illustrare le tabelle di maggiore interesse per il RIUSO del software.
**Tabelle configurazione eventi elettorali relativi alla fase pre-elettorale**
**Tabelle di configurazione Eventi**
Gli Eventi elettorali vengono caricati sul sistema DIVO recuperandoli dai servizi di integrazione messi a disposizione da Regione Toscana per la fase pre-elettorale.
Gli Eventi sono registrati sul sistema nelle seguenti tabelle:
![](media/ArchitetturaDB2.png)
|               |                                                                                                                                                                                |
|---------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**Tabella**    |**Descrizione**                                                                                                                                                                 |
|**Ente**       |Raccoglie i dati relativi all’Ente, quali il codice ISTAT e la descrizione dello stesso, i dati vengono utilizzati nella formazione dei payload di invio delle comunicazioni    |
|**Entexevento**|Gestisce l’associazione tra l’Ente e gli Eventi caricati                                                                                                                        |
|**Evento**     |Raccoglie al suo interno le informazioni relative agli Eventi, in particolare i dati di interesse per le successive comunicazioni sono: codice, descrizione e data dello stesso.|


****
**Dettagli Tabella: Ente**
|                 |                |                                                                                                                                                                                                                                                                                                                                                                                                                 |
|-----------------|----------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**Nome campo**   |**Tipo Campo**  |**Contenuto Campo**                                                                                                                                                                                                                                                                                                                                                                                              |
|**id**           |**Int NOT NULL**|**Identificativo univoco dell’Ente (progressivo di Divo - da popolare con sequence)**                                                                                                                                                                                                                                                                                                                            |
|**cod_provincia**|**Int NOT NULL**|**Codice Istat Provincia (**[https://www.istat.it/it/archivio/6789](https://www.istat.it/it/archivio/6789)**: **[**Elenco codici statistici e denominazioni delle unità territoriali**](https://www.istat.it/storage/codici-unita-amministrative/Elenco-codici-statistici-e-denominazioni-delle-unita-territoriali.zip) (csv e xls)** Codice Provincia (Storico)(1)) ****solo numero senza padding a sx di zero**|
|**cod_comune**   |**Int NOT NULL**|**Codice Istat Comune (**[https://www.istat.it/it/archivio/6789](https://www.istat.it/it/archivio/6789)**: **[**Elenco codici statistici e denominazioni delle unità territoriali**](https://www.istat.it/storage/codici-unita-amministrative/Elenco-codici-statistici-e-denominazioni-delle-unita-territoriali.zip) (csv e xls)** Progressivo del Comune (2))****solo numero senza padding a sx di zero**       |
|**descrizione**  |**String**      |**Descrizione dell’ente**                                                                                                                                                                                                                                                                                                                                                                                        |

****
**Dettagli Tabella: Entexevento**
|              |                |                                                                                                                        |
|--------------|----------------|------------------------------------------------------------------------------------------------------------------------|
|**Nome campo**|**Tipo Campo**  |**Contenuto Campo**                                                                                                     |
|**id**        |**Int NOT NULL**|**Identificativo univoco dell&apos;associazione tra Ente ed Eventi (progressivo di Divo - da popolare con sequence)**   |
|**ente_id**   |**Int NOT NULL**|**Chiave esterna dell’Ente**                                                                                            |
|**evento_id** |**Int NOT NULL**|**Chiave esterna dell’Evento**                                                                                          |
|**off**       |**Boolean**     |**Booleano che identifica se il record è valido (off è false) o è stato sostituito con un dato aggiornato (off è true)**|

****
**Dettagli Tabella: Evento**
|                      |                |                                                                                                                            |
|----------------------|----------------|----------------------------------------------------------------------------------------------------------------------------|
|**Nome campo**        |**Tipo Campo**  |**Contenuto Campo**                                                                                                         |
|**id**                |**Int NOT NULL**|**Identificativo univoco dell’Evento (progressivo di Divo - da popolare con sequence)**                                     |
|**codice_evento**     |**String**      |**Codice dell’evento **                                                                                                     |
|**data_evento**       |**Datetime**    |**Data dell’evento**                                                                                                        |
|**evento**            |**String**      |**Descrizione breve dell’evento**                                                                                           |
|**descrizione_evento**|**String**      |**Descrizione dell’evento**                                                                                                 |
|**configurazioni**    |**String**      |**Set di configurazione dell’evento (formato JSON)**                                                                        |
|**off**               |**Boolean**     |**Booleano che identifica se il record è valido (off è false) o è stato sostituito con un dato aggiornato (off è true)******|
|**stato_wf**          |**String**      |**Stato dell’evento, indica in che stato si trova l’evento all’interno del workflow.**                                      |

****
**Tabelle anagrafiche candidati e liste**
Le tabelle anagrafiche contengono al loro interno le informazioni anagrafiche presenti sul sistema sorgente.
Tali tabelle vengono utilizzate per la configurazione dei dati tramite l’apposita funzionalità presente sul sistema al fine di indicare l’associazione tra i dati della sorgente (id_source) ed i dati del sistema di destinazione (id_target).
![](media/ArchitetturaDB3.png)
|                        |                                                              |
|------------------------|--------------------------------------------------------------|
|**Tabella**             |**Descrizione**                                               |
|**Rxcandidati**         |Raccoglie i dati relativi ai candidati presidente             |
|**Rxliste**             |Raccoglie i dati relativi alle liste                          |
|**Rxcandidatisecondari**|Raccoglie i dati relativi ai candidati che appoggiano le liste|


**Dettagli Tabella: Candidati principali [Nome tabella: rxcandidati]**
|              |                |                                                                                                                        |
|--------------|----------------|------------------------------------------------------------------------------------------------------------------------|
|**Nome campo**|**Tipo Campo**  |**Contenuto Campo**                                                                                                     |
|**id**        |**Int NOT NULL**|**Identificativo univoco dell&apos;associazione (progressivo di Divo - da popolare con sequence)**                      |
|**ente_id**   |**Int NOT NULL**|**Chiave esterna dell’Ente**                                                                                            |
|**nome**      |**String**      |**Nome del candidato presidente**                                                                                       |
|**cognome**   |**String******  |**Cognome del candidato presidente**                                                                                    |
|**Id_source** |**Int **        |**Identificativo univoco che riferisce il dato all’interno del sistema sorgente**                                       |
|**off**       |**Boolean**     |**Booleano che identifica se il record è valido (off è false) o è stato sostituito con un dato aggiornato (off è true)**|
|**timestamp** |**Timestamp**   |**Timestamp di inserimento del record**                                                                                 |


**Dettagli Tabella: Liste di preferenza [Nome tabella: rxliste]**
|              |                |                                                                                                                        |
|--------------|----------------|------------------------------------------------------------------------------------------------------------------------|
|**Nome campo**|**Tipo Campo**  |**Contenuto Campo**                                                                                                     |
|**id**        |**Int NOT NULL**|**Identificativo univoco dell&apos;associazione (progressivo di Divo - da popolare con sequence)**                      |
|**ente_id**   |**Int NOT NULL**|**Chiave esterna dell’Ente**                                                                                            |
|**lista_desc**|**String**      |**Descrizione lista **                                                                                                  |
|**nome_cand** |**String******  |**Riferimento al candidato presidente della lista**                                                                     |
|**Id_source** |**Int **        |**Identificativo univoco che riferisce il dato all’interno del sistema sorgente**                                       |
|**off**       |**Boolean**     |**Booleano che identifica se il record è valido (off è false) o è stato sostituito con un dato aggiornato (off è true)**|
|**timestamp** |**Timestamp**   |**Timestamp di inserimento del record**                                                                                 |


**Dettagli Tabella: Candidati di preferenza [Nome Tabella: rxcandidatisecondari]**
|              |                |                                                                                                                        |
|--------------|----------------|------------------------------------------------------------------------------------------------------------------------|
|**Nome campo**|**Tipo Campo**  |**Contenuto Campo**                                                                                                     |
|**id**        |**Int NOT NULL**|**Identificativo univoco dell&apos;associazione (progressivo di Divo - da popolare con sequence)**                      |
|**ente_id**   |**Int NOT NULL**|**Chiave esterna dell’Ente**                                                                                            |
|**nome**      |**String**      |**Nome del candidato presidente**                                                                                       |
|**cognome**   |**String******  |**Cognome del candidato presidente**                                                                                    |
|**Id_source** |**Int **        |**Identificativo univoco che riferisce il dato all’interno del sistema sorgente**                                       |
|**off**       |**Boolean**     |**Booleano che identifica se il record è valido (off è false) o è stato sostituito con un dato aggiornato (off è true)**|
|**timestamp** |**Timestamp**   |**Timestamp di inserimento del record**                                                                                 |
|**rxlista_id**|**Int**         |**Chiave esterna della lista appoggiata dal candidato**                                                                 |



**Tabelle anagrafiche Circoscrizioni e Sezioni proprie di ogni Amministrazione Locale**
Agli Eventi elettorali sono associate le circoscrizioni coinvolte le quali a loro volta sono costituite da molteplici sezioni.
****
****
![](media/ArchitetturaDB4.png)

|                  |                                                                                                                                                                                                                                              |
|------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**Tabella**       |**Descrizione**                                                                                                                                                                                                                               |
|**Cicroscrizioni**|Raccoglie i dati relativi alle circoscrizioni coinvolte nell’evento elettorale                                                                                                                                                                |
|**Rxsezioni**     |Raccoglie i dati relativi alle sezioni associate alla circoscrizione, coinvolte nell’evento elettorale. Tale informazione deve coincidere con l’informazione presente sul sistema sorgente al fine della successiva raccolta dati dallo stesso|

****
**Dettagli Tabella: Circoscrizioni [Nome tabella: Circoscrizioni]**

|              |                |                                                                                                                        |
|--------------|----------------|------------------------------------------------------------------------------------------------------------------------|
|**Nome campo**|**Tipo Campo**  |**Contenuto Campo**                                                                                                     |
|**id**        |**Int NOT NULL**|**Identificativo univoco dell&apos;associazione (progressivo di Divo - da popolare con sequence)**                      |
|evento_id     |**Int NOT NULL**|**Chiave esterna Ente**                                                                                                 |
|circ_desc**** |**String**      |**Descrizione lista ******                                                                                              |
|**off**       |**Boolean**     |**Booleano che identifica se il record è valido (off è false) o è stato sostituito con un dato aggiornato (off è true)**|
|**Id_source** |**String**      |**Identificativo univoco che riferisce il dato all’interno del sistema sorgente**                                       |
|id_target**** |**String**      |**Identificativo univoco che riferisce il dato all’interno del servizio di RT**                                         |


****
**Dettagli Tabella: Sezioni [Nome tabella: Rxsezioni]**
|              |                |                                                                                                  |
|--------------|----------------|--------------------------------------------------------------------------------------------------|
|**Nome campo**|**Tipo Campo**  |**Contenuto Campo**                                                                               |
|**id**        |**Int NOT NULL**|**Identificativo univoco dell&apos;associazione (progressivo di Divo - da popolare con sequence)**|
|circo_id      |**Int NOT NULL**|**Chiave esterna Circoscrizione**                                                                 |
|numero        |**Int **        |**Numero della sezione**                                                                          |
|descrizione   |**String******  |**Descrizione della sezione**                                                                     |
|stato_wf****  |**String**      |**Indica lo stato di avanzamento della sezione**                                                  |


****
**Tabelle gestione affluenze**
****
![](media/ArchitetturaDB5.png)

|                |                                                                |
|----------------|----------------------------------------------------------------|
|**Tabella**     |**Descrizione**                                                 |
|**Confxvotanti**|Associa alla tabella Rxvotanti la Comunicazione                 |
|**Rxvotanti**   |Raccoglie al suo interno le informazioni relative alle affluenze|





**Dettagli Tabella: Configurazione comunicazioni votanti [Nome tabella: confxvotanti]**
|                       |                |                                                                                                                        |
|-----------------------|----------------|------------------------------------------------------------------------------------------------------------------------|
|**Nome campo**         |**Tipo Campo**  |**Contenuto Campo**                                                                                                     |
|**id**                 |**Int NOT NULL**|**Identificativo univoco dell&apos;associazione (progressivo di Divo - da popolare con sequence)**                      |
|evento_id              |**Int NOT NULL**|**Chiave esterna Evento**                                                                                               |
|comunicazione_desc     |**String**      |**Descrizione comunicazione**                                                                                           |
|comunicazione_codice   |**Int******     |**Codice della comunicazione**                                                                                          |
|comunicazione_final****|**Boolean**     |**[0\|1] ****0 nel caso in cui l’affluenza sia parziale****1 nel caso in cui si tratti di affluenza finale******         |
|configurazioni         |**String**      |**Estratto del JSON ricevuto dalla RT con le indicazioni dei dati della comunicazione**                                 |
|**off**                |**Boolean**     |**Booleano che identifica se il record è valido (off è false) o è stato sostituito con un dato aggiornato (off è true)**|

**Dettagli Tabella: Affluenza [Nome tabella: rxvotanti]**
|                       |                    |                                                                                                                                          |
|-----------------------|--------------------|------------------------------------------------------------------------------------------------------------------------------------------|
|**Nome campo**         |**Tipo Campo**      |**Contenuto Campo**                                                                                                                       |
|**id**                 |**Int NOT NULL**    |**Identificativo univoco dell&apos;associazione (progressivo di Divo - da popolare con sequence)**                                        |
|rxsezione_id           |**Int NOT NULL**    |**Chiave esterna Sezione di riferimento**                                                                                                 |
|confxvotanti_id        |**Int NOT NULL******|**Chiave esterna Comunicazione di riferimento******                                                                                       |
|num_votanti_maschi     |**Int******         |**Numero votanti maschi**                                                                                                                 |
|num_votanti_femmine****|**Int**             |**Numero votanti femmine**                                                                                                                |
|num_votanti_totali     |**Int**             |**Numero votanti totale**                                                                                                                 |
|**off**                |**Boolean**         |**Booleano che identifica se il record è valido (off è false) o è stato sostituito con un dato aggiornato (off è true)**                  |
|**timestamp**          |**Timestamp**       |**Timestamp di ultimo aggiornamento dei dati**                                                                                            |
|**sent**               |**Int**             |**[0\|1] ****0 nel caso di dato che non è ancora stato inviato al servizio target****1 nel caso di dato già inviato al servizio target**   |
|**actionlogs_id**      |**Int**             |**Chiave esterna ai Logs.****In sede di nuovo record sarà NULL, popolato poi in automatico quando il record passa da sent = 0 a sent = 1**|
|**ins_date**           |**Timestamp**       |**Contiene la data di inserimento del record su Divo**                                                                                    |




**Tabella gestione scrutinio**
****
![](media/ArchitetturaDB6.png)

|                       |                                                                              |
|-----------------------|------------------------------------------------------------------------------|
|**Tabella**            |**Descrizione**                                                               |
|**Rxscrutinicandidati**|Raccoglie i dati relativi allo scrutinio dei candidati presidente             |
|**Rxscrutiniliste**    |Raccoglie i dati relativi allo scrutinio delle liste                          |
|**Rxpreferenze**       |Raccoglie i dati relativi allo scrutinio dei candidati che appoggiano le liste|
|**Rxvotinonvalidi**    |Raccoglie i dati relativi ai voti non validi                                  |




**Dettagli Tabella: Scrutini Candidati principali [Nome Tabella: rxscrutinicandidati]**
|                         |                    |                                                                                                                                          |
|-------------------------|--------------------|------------------------------------------------------------------------------------------------------------------------------------------|
|**Nome campo**           |**Tipo Campo**      |**Contenuto Campo**                                                                                                                       |
|**id**                   |**Int NOT NULL**    |**Identificativo univoco dell&apos;associazione (progressivo di Divo - da popolare con sequence)**                                        |
|rxsezione_id             |**Int NOT NULL**    |**Chiave esterna Sezioni**                                                                                                                |
|candidato_principale_id  |**Int NOT NULL******|**Chiave esterna al Candidato Principale**                                                                                                |
|voti_totale_candidato****|**Int ******        |**Numero di voti raccolti**                                                                                                               |
|voti_dicui_solo_candidato|**Int**             |**Numero di voti raccolti per il solo candidato**                                                                                         |
|**actionlogs_id**        |**Int**             |**Chiave esterna ai Logs.****In sede di nuovo record sarà NULL, popolato poi in automatico quando il record passa da sent = 0 a sent = 1**|
|**off**                  |**Boolean**         |**Booleano che identifica se il record è valido (off è false) o è stato sostituito con un dato aggiornato (off è true)**                  |
|**timestamp**            |**Timestamp**       |**Timestamp di ultimo aggiornamento dei dati**                                                                                            |
|**ins_date**             |**Timestamp**       |**Contiene la data di inserimento del record su Divo**                                                                                    |
|**sent**                 |**Int**             |**[0\|1] ****0 nel caso di dato che non è ancora stato inviato al servizio target****1 nel caso di dato già inviato al servizio target**   |



**Dettagli Tabella: Scrutini Liste [Nome Tabella: rxscrutiniliste]**
|                   |                    |                                                                                                                                          |
|-------------------|--------------------|------------------------------------------------------------------------------------------------------------------------------------------|
|**Nome campo**     |**Tipo Campo**      |**Contenuto Campo**                                                                                                                       |
|**id**             |**Int NOT NULL**    |**Identificativo univoco dell&apos;associazione (progressivo di Divo - da popolare con sequence)**                                        |
|rxsezione_id       |**Int NOT NULL**    |**Chiave esterna Sezioni**                                                                                                                |
|lista_preferenze_id|**Int NOT NULL******|**Chiave esterna alla Lista**                                                                                                             |
|voti_tot_lista**** |**Int******         |**Numero di voti raccolti per la lista**                                                                                                  |
|**actionlogs_id**  |**Int**             |**Chiave esterna ai Logs.****In sede di nuovo record sarà NULL, popolato poi in automatico quando il record passa da sent = 0 a sent = 1**|
|**off**            |**Boolean**         |**Booleano che identifica se il record è valido (off è false) o è stato sostituito con un dato aggiornato (off è true)**                  |
|**timestamp**      |**Timestamp**       |**Timestamp di ultimo aggiornamento dei dati**                                                                                            |
|**ins_date**       |**Timestamp**       |**Contiene la data di inserimento del record su Divo**                                                                                    |
|**sent**           |**Int**             |**[0\|1] ****0 nel caso di dato che non è ancora stato inviato al servizio target****1 nel caso di dato già inviato al servizio target**   |


**Dettagli Tabella: Preferenze raccolte [Nome Tabella: rxpreferenze]**
|                               |                    |                                                                                                                                          |
|-------------------------------|--------------------|------------------------------------------------------------------------------------------------------------------------------------------|
|**Nome campo**                 |**Tipo Campo**      |**Contenuto Campo**                                                                                                                       |
|**id**                         |**Int NOT NULL**    |**Identificativo univoco dell&apos;associazione (progressivo di Divo - da popolare con sequence)**                                        |
|rxsezione_id                   |**Int NOT NULL**    |**Chiave esterna delle Sezioni**                                                                                                          |
|listapreferenze_id             |**Int NOT NULL******|**Chiave esterna delle Lista di Preferenza**                                                                                              |
|**candidato_secondario_id******|**Int NOT NULL******|**Chiave esterna al candidato che appoggia la lista**                                                                                     |
|**sent**                       |**Int**             |**[0\|1] ****0 nel caso di dato che non è ancora stato inviato al servizio target****1 nel caso di dato già inviato al servizio target**   |
|**numero_voti**                |**Int NOT NULL**    |**Numero di preferenze raccolte**                                                                                                         |
|**actionlogs_id**              |**Int**             |**Chiave esterna ai Logs.****In sede di nuovo record sarà NULL, popolato poi in automatico quando il record passa da sent = 0 a sent = 1**|
|**off**                        |**Boolean**         |**Booleano che identifica se il record è valido (off è false) o è stato sostituito con un dato aggiornato (off è true)**                  |
|**timestamp**                  |**Timestamp**       |**Timestamp di ultimo aggiornamento dei dati**                                                                                            |
|**ins_date**                   |**Timestamp**       |**Contiene la data di inserimento del record su Divo**                                                                                    |



**Dettagli Tabella: Voti non validi [Nome Tabella: rxvotinonvalidi]**
|                                 |                |                                                                                                                                          |
|---------------------------------|----------------|------------------------------------------------------------------------------------------------------------------------------------------|
|**Nome campo**                   |**Tipo Campo**  |**Contenuto Campo**                                                                                                                       |
|**id**                           |**Int NOT NULL**|**Identificativo univoco dell&apos;associazione (progressivo di Divo - da popolare con sequence)**                                        |
|rxsezione_id                     |**Int NOT NULL**|**Chiave esterna delle Sezioni**                                                                                                          |
| numero_schede_bianche           |**Int******     |**Numero schede bianche******                                                                                                             |
|numero_schede_nulle********      |**Int**         |**Numero schede nulle******                                                                                                               |
|numero_schede_contestate         |**Int**         |**Numero schede contestate******                                                                                                          |
|tot_voti_dicui_solo_candidato****|**Int**         |**Numero voti al solo candidato presidente**                                                                                              |
|voti_nulli_liste                 |**Int**         |**Numero voti nulli delle liste**                                                                                                         |
|voti_nulli_coalizioni            |**Int**         |**Numero voti nulli colazioni******                                                                                                       |
|voti_contestati_liste            |**Int**         |**Numero voti contestati liste**                                                                                                          |
|**off**                          |**Boolean**     |**Booleano che identifica se il record è valido (off è false) o è stato sostituito con un dato aggiornato (off è true)**                  |
|**timestamp**                    |**Timestamp**   |**Timestamp di ultimo aggiornamento dei dati**                                                                                            |
|**sent**                         |**Int**         |**[0\|1] ****0 nel caso di dato che non è ancora stato inviato al servizio target****1 nel caso di dato già inviato al servizio target**   |
|**actionlogs_id**                |**Int**         |**Chiave esterna ai Logs.****In sede di nuovo record sarà NULL, popolato poi in automatico quando il record passa da sent = 0 a sent = 1**|
|**ins_date**                     |**Timestamp**   |**Contiene la data di inserimento del record su Divo**                                                                                    |




**Nozioni finali**
In ogni tabella è presente un campo aggiuntivo denominato discr, che attende un valore fisso che sarà sempre ‘extended’.





**Versioni del Documento**
|            |                 |                            |
|------------|-----------------|----------------------------|
|**Versione**|**Autore**       |**Contenuto**               |
|1.0         |Comune di Firenze|Prima versione del documento|
|            |                 |                            |
|            |                 |                            |
|            |                 |                            |
|            |                 |                            |




****
