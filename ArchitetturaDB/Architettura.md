![](.//media/image1.png){width="2.1770833333333335in"
height="1.0833333333333333in"}

**DIVO**

**Data Integration Votes**

**Titolo documento:** Architettura DB

**Applicazione:** DIVO

**Data:** 2020/06/19

**Versione:** 1.0

**Team**: DSI - Direzione Sistemi Informativi, PO Sviluppo Progetti
Aziendali

Il seguente documento ha lo scopo di illustrare le tabelle di maggiore
interesse per il RIUSO del software.

**[Tabelle configurazione eventi elettorali relativi alla fase
pre-elettorale]{.underline}**

**Tabelle di configurazione Eventi**

Gli Eventi elettorali vengono caricati sul sistema DIVO recuperandoli
dai servizi di integrazione messi a disposizione da Regione Toscana per
la fase pre-elettorale.

Gli Eventi sono registrati sul sistema nelle seguenti tabelle:

![](.//media/image2.png){width="5.0777777777777775in"
height="3.8958333333333335in"}

  **Tabella**       **Descrizione**
  ----------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  **Ente**          Raccoglie i dati relativi all'Ente, quali il codice ISTAT e la descrizione dello stesso, i dati vengono utilizzati nella formazione dei payload di invio delle comunicazioni
  **Entexevento**   Gestisce l'associazione tra l'Ente e gli Eventi caricati
  **Evento**        Raccoglie al suo interno le informazioni relative agli Eventi, in particolare i dati di interesse per le successive comunicazioni sono: codice, descrizione e data dello stesso.

**Dettagli Tabella: Ente**

+-----------------------+-----------------------+-----------------------+
| **Nome campo**        | **Tipo Campo**        | **Contenuto Campo**   |
+=======================+=======================+=======================+
| id                    | Int NOT NULL          | Identificativo        |
|                       |                       | univoco dell'Ente     |
|                       |                       | (progressivo di Divo  |
|                       |                       | - da popolare con     |
|                       |                       | sequence)             |
+-----------------------+-----------------------+-----------------------+
| cod\_provincia        | Int NOT NULL          | Codice Istat          |
|                       |                       | Provincia             |
|                       |                       | ([[https://www.istat. |
|                       |                       | it/it/archivio/6789]{ |
|                       |                       | .underline}](https:// |
|                       |                       | www.istat.it/it/archi |
|                       |                       | vio/6789):            |
|                       |                       | [[Elenco codici       |
|                       |                       | statistici e          |
|                       |                       | denominazioni delle   |
|                       |                       | unità                 |
|                       |                       | territoriali]{.underl |
|                       |                       | ine}](https://www.ist |
|                       |                       | at.it/storage/codici- |
|                       |                       | unita-amministrative/ |
|                       |                       | Elenco-codici-statist |
|                       |                       | ici-e-denominazioni-d |
|                       |                       | elle-unita-territoria |
|                       |                       | li.zip)               |
|                       |                       | (csv e xls) Codice    |
|                       |                       | Provincia             |
|                       |                       | (Storico)(1)) [solo   |
|                       |                       | numero senza padding  |
|                       |                       | a sx di               |
|                       |                       | zero]{.underline}     |
+-----------------------+-----------------------+-----------------------+
| cod\_comune           | Int NOT NULL          | Codice Istat Comune   |
|                       |                       | ([[https://www.istat. |
|                       |                       | it/it/archivio/6789]{ |
|                       |                       | .underline}](https:// |
|                       |                       | www.istat.it/it/archi |
|                       |                       | vio/6789):            |
|                       |                       | [[Elenco codici       |
|                       |                       | statistici e          |
|                       |                       | denominazioni delle   |
|                       |                       | unità                 |
|                       |                       | territoriali]{.underl |
|                       |                       | ine}](https://www.ist |
|                       |                       | at.it/storage/codici- |
|                       |                       | unita-amministrative/ |
|                       |                       | Elenco-codici-statist |
|                       |                       | ici-e-denominazioni-d |
|                       |                       | elle-unita-territoria |
|                       |                       | li.zip)               |
|                       |                       | (csv e xls)           |
|                       |                       | Progressivo del       |
|                       |                       | Comune (2))           |
|                       |                       |                       |
|                       |                       | [solo numero senza    |
|                       |                       | padding a sx di       |
|                       |                       | zero]{.underline}     |
+-----------------------+-----------------------+-----------------------+
| descrizione           | String                | Descrizione dell'ente |
+-----------------------+-----------------------+-----------------------+

**Dettagli Tabella: Entexevento**

  **Nome campo**   **Tipo Campo**   **Contenuto Campo**
  ---------------- ---------------- ----------------------------------------------------------------------------------------------------------------------
  id               Int NOT NULL     Identificativo univoco dell\'associazione tra Ente ed Eventi (progressivo di Divo - da popolare con sequence)
  ente\_id         Int NOT NULL     Chiave esterna dell'Ente
  evento\_id       Int NOT NULL     Chiave esterna dell'Evento
  off              Boolean          Booleano che identifica se il record è valido (off è false) o è stato sostituito con un dato aggiornato (off è true)

**Dettagli Tabella: Evento**

  **Nome campo**        **Tipo Campo**   **Contenuto Campo**
  --------------------- ---------------- ----------------------------------------------------------------------------------------------------------------------
  id                    Int NOT NULL     Identificativo univoco dell'Evento (progressivo di Divo - da popolare con sequence)
  codice\_evento        String           Codice dell'evento
  data\_evento          Datetime         Data dell'evento
  evento                String           Descrizione breve dell'evento
  descrizione\_evento   String           Descrizione dell'evento
  configurazioni        String           Set di configurazione dell'evento (formato JSON)
  off                   Boolean          Booleano che identifica se il record è valido (off è false) o è stato sostituito con un dato aggiornato (off è true)
  stato\_wf             String           Stato dell'evento, indica in che stato si trova l'evento all'interno del workflow.

**Tabelle anagrafiche candidati e liste**

Le tabelle anagrafiche contengono al loro interno le informazioni
anagrafiche presenti sul sistema sorgente.

Tali tabelle vengono utilizzate per la configurazione dei dati tramite
l'apposita funzionalità presente sul sistema al fine di indicare
l'associazione tra i dati della sorgente (id\_source) ed i dati del
sistema di destinazione (id\_target).

![](.//media/image3.png){width="4.879166666666666in"
height="4.053472222222222in"}

  **Tabella**                **Descrizione**
  -------------------------- ----------------------------------------------------------------
  **Rxcandidati**            Raccoglie i dati relativi ai candidati presidente
  **Rxliste**                Raccoglie i dati relativi alle liste
  **Rxcandidatisecondari**   Raccoglie i dati relativi ai candidati che appoggiano le liste

**Dettagli Tabella: Candidati principali \[Nome tabella: rxcandidati\]**

  **Nome campo**   **Tipo Campo**   **Contenuto Campo**
  ---------------- ---------------- ----------------------------------------------------------------------------------------------------------------------
  id               Int NOT NULL     Identificativo univoco dell\'associazione (progressivo di Divo - da popolare con sequence)
  ente\_id         Int NOT NULL     Chiave esterna dell'Ente
  nome             String           Nome del candidato presidente
  cognome          String           Cognome del candidato presidente
  Id\_source       Int              Identificativo univoco che riferisce il dato all'interno del sistema sorgente
  off              Boolean          Booleano che identifica se il record è valido (off è false) o è stato sostituito con un dato aggiornato (off è true)
  timestamp        Timestamp        Timestamp di inserimento del record

**Dettagli Tabella: Liste di preferenza \[Nome tabella: rxliste\]**

  **Nome campo**   **Tipo Campo**   **Contenuto Campo**
  ---------------- ---------------- ----------------------------------------------------------------------------------------------------------------------
  id               Int NOT NULL     Identificativo univoco dell\'associazione (progressivo di Divo - da popolare con sequence)
  ente\_id         Int NOT NULL     Chiave esterna dell'Ente
  lista\_desc      String           Descrizione lista
  nome\_cand       String           Riferimento al candidato presidente della lista
  Id\_source       Int              Identificativo univoco che riferisce il dato all'interno del sistema sorgente
  off              Boolean          Booleano che identifica se il record è valido (off è false) o è stato sostituito con un dato aggiornato (off è true)
  timestamp        Timestamp        Timestamp di inserimento del record

**Dettagli Tabella: Candidati di preferenza \[Nome Tabella:
rxcandidatisecondari\]**

  **Nome campo**   **Tipo Campo**   **Contenuto Campo**
  ---------------- ---------------- ----------------------------------------------------------------------------------------------------------------------
  id               Int NOT NULL     Identificativo univoco dell\'associazione (progressivo di Divo - da popolare con sequence)
  ente\_id         Int NOT NULL     Chiave esterna dell'Ente
  nome             String           Nome del candidato presidente
  cognome          String           Cognome del candidato presidente
  Id\_source       Int              Identificativo univoco che riferisce il dato all'interno del sistema sorgente
  off              Boolean          Booleano che identifica se il record è valido (off è false) o è stato sostituito con un dato aggiornato (off è true)
  timestamp        Timestamp        Timestamp di inserimento del record
  rxlista\_id      Int              Chiave esterna della lista appoggiata dal candidato

**[Tabelle anagrafiche Circoscrizioni e Sezioni proprie di ogni
Amministrazione Locale]{.underline}**

Agli Eventi elettorali sono associate le circoscrizioni coinvolte le
quali a loro volta sono costituite da molteplici sezioni.

![](.//media/image4.png){width="5.211805555555555in"
height="4.253472222222222in"}

  **Tabella**          **Descrizione**
  -------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  **Cicroscrizioni**   Raccoglie i dati relativi alle circoscrizioni coinvolte nell'evento elettorale
  **Rxsezioni**        Raccoglie i dati relativi alle sezioni associate alla circoscrizione, coinvolte nell'evento elettorale. Tale informazione deve coincidere con l'informazione presente sul sistema sorgente al fine della successiva raccolta dati dallo stesso

**Dettagli Tabella: Circoscrizioni \[Nome tabella: Circoscrizioni\]**

  **Nome campo**   **Tipo Campo**   **Contenuto Campo**
  ---------------- ---------------- ----------------------------------------------------------------------------------------------------------------------
  id               Int NOT NULL     Identificativo univoco dell\'associazione (progressivo di Divo - da popolare con sequence)
  evento\_id       Int NOT NULL     Chiave esterna Ente
  circ\_desc       String           Descrizione lista
  off              Boolean          Booleano che identifica se il record è valido (off è false) o è stato sostituito con un dato aggiornato (off è true)
  Id\_source       String           Identificativo univoco che riferisce il dato all'interno del sistema sorgente
  id\_target       String           Identificativo univoco che riferisce il dato all'interno del servizio di RT

**Dettagli Tabella: Sezioni \[Nome tabella: Rxsezioni\]**

  **Nome campo**   **Tipo Campo**   **Contenuto Campo**
  ---------------- ---------------- --------------------------------------------------------------------------------------------
  id               Int NOT NULL     Identificativo univoco dell\'associazione (progressivo di Divo - da popolare con sequence)
  circo\_id        Int NOT NULL     Chiave esterna Circoscrizione
  numero           Int              Numero della sezione
  descrizione      String           Descrizione della sezione
  stato\_wf        String           Indica lo stato di avanzamento della sezione

**Tabelle gestione affluenze**

![](.//media/image5.png){width="5.634027777777778in"
height="4.770833333333333in"}

  **Tabella**        **Descrizione**
  ------------------ ------------------------------------------------------------------
  **Confxvotanti**   Associa alla tabella Rxvotanti la Comunicazione
  **Rxvotanti**      Raccoglie al suo interno le informazioni relative alle affluenze

**Dettagli Tabella: Configurazione comunicazioni votanti \[Nome tabella:
confxvotanti\]**

+-----------------------+-----------------------+-----------------------+
| **Nome campo**        | **Tipo Campo**        | **Contenuto Campo**   |
+=======================+=======================+=======================+
| id                    | Int NOT NULL          | Identificativo        |
|                       |                       | univoco               |
|                       |                       | dell\'associazione    |
|                       |                       | (progressivo di Divo  |
|                       |                       | - da popolare con     |
|                       |                       | sequence)             |
+-----------------------+-----------------------+-----------------------+
| evento\_id            | Int NOT NULL          | Chiave esterna Evento |
+-----------------------+-----------------------+-----------------------+
| comunicazione\_desc   | String                | Descrizione           |
|                       |                       | comunicazione         |
+-----------------------+-----------------------+-----------------------+
| comunicazione\_codice | Int                   | Codice della          |
|                       |                       | comunicazione         |
+-----------------------+-----------------------+-----------------------+
| comunicazione\_final  | Boolean               | \[0\|1\]              |
|                       |                       |                       |
|                       |                       | 0 nel caso in cui     |
|                       |                       | l'affluenza sia       |
|                       |                       | parziale              |
|                       |                       |                       |
|                       |                       | 1 nel caso in cui si  |
|                       |                       | tratti di affluenza   |
|                       |                       | finale                |
+-----------------------+-----------------------+-----------------------+
| configurazioni        | String                | Estratto del JSON     |
|                       |                       | ricevuto dalla RT con |
|                       |                       | le indicazioni dei    |
|                       |                       | dati della            |
|                       |                       | comunicazione         |
+-----------------------+-----------------------+-----------------------+
| off                   | Boolean               | Booleano che          |
|                       |                       | identifica se il      |
|                       |                       | record è valido (off  |
|                       |                       | è false) o è stato    |
|                       |                       | sostituito con un     |
|                       |                       | dato aggiornato (off  |
|                       |                       | è true)               |
+-----------------------+-----------------------+-----------------------+

**Dettagli Tabella: Affluenza \[Nome tabella: rxvotanti\]**

+-----------------------+-----------------------+-----------------------+
| **Nome campo**        | **Tipo Campo**        | **Contenuto Campo**   |
+=======================+=======================+=======================+
| id                    | Int NOT NULL          | Identificativo        |
|                       |                       | univoco               |
|                       |                       | dell\'associazione    |
|                       |                       | (progressivo di Divo  |
|                       |                       | - da popolare con     |
|                       |                       | sequence)             |
+-----------------------+-----------------------+-----------------------+
| rxsezione\_id         | Int NOT NULL          | Chiave esterna        |
|                       |                       | Sezione di            |
|                       |                       | riferimento           |
+-----------------------+-----------------------+-----------------------+
| confxvotanti\_id      | Int NOT NULL          | Chiave esterna        |
|                       |                       | Comunicazione di      |
|                       |                       | riferimento           |
+-----------------------+-----------------------+-----------------------+
| num\_votanti\_maschi  | Int                   | Numero votanti maschi |
+-----------------------+-----------------------+-----------------------+
| num\_votanti\_femmine | Int                   | Numero votanti        |
|                       |                       | femmine               |
+-----------------------+-----------------------+-----------------------+
| num\_votanti\_totali  | Int                   | Numero votanti totale |
+-----------------------+-----------------------+-----------------------+
| off                   | Boolean               | Booleano che          |
|                       |                       | identifica se il      |
|                       |                       | record è valido (off  |
|                       |                       | è false) o è stato    |
|                       |                       | sostituito con un     |
|                       |                       | dato aggiornato (off  |
|                       |                       | è true)               |
+-----------------------+-----------------------+-----------------------+
| timestamp             | Timestamp             | Timestamp di ultimo   |
|                       |                       | aggiornamento dei     |
|                       |                       | dati                  |
+-----------------------+-----------------------+-----------------------+
| sent                  | Int                   | \[0\|1\]              |
|                       |                       |                       |
|                       |                       | 0 nel caso di dato    |
|                       |                       | che non è ancora      |
|                       |                       | stato inviato al      |
|                       |                       | servizio target       |
|                       |                       |                       |
|                       |                       | 1 nel caso di dato    |
|                       |                       | già inviato al        |
|                       |                       | servizio target       |
+-----------------------+-----------------------+-----------------------+
| actionlogs\_id        | Int                   | Chiave esterna ai     |
|                       |                       | Logs.                 |
|                       |                       |                       |
|                       |                       | In sede di nuovo      |
|                       |                       | record sarà NULL,     |
|                       |                       | popolato poi in       |
|                       |                       | automatico quando il  |
|                       |                       | record passa da sent  |
|                       |                       | = 0 a sent = 1        |
+-----------------------+-----------------------+-----------------------+
| ins\_date             | Timestamp             | Contiene la data di   |
|                       |                       | inserimento del       |
|                       |                       | record su Divo        |
+-----------------------+-----------------------+-----------------------+

**Tabella gestione scrutinio**

![](.//media/image6.png){width="5.2756944444444445in"
height="4.741666666666666in"}

  **Tabella**               **Descrizione**
  ------------------------- --------------------------------------------------------------------------------
  **Rxscrutinicandidati**   Raccoglie i dati relativi allo scrutinio dei candidati presidente
  **Rxscrutiniliste**       Raccoglie i dati relativi allo scrutinio delle liste
  **Rxpreferenze**          Raccoglie i dati relativi allo scrutinio dei candidati che appoggiano le liste
  **Rxvotinonvalidi**       Raccoglie i dati relativi ai voti non validi

**Dettagli Tabella: Scrutini Candidati principali \[Nome Tabella:
rxscrutinicandidati\]**

+-----------------------+-----------------------+-----------------------+
| **Nome campo**        | **Tipo Campo**        | **Contenuto Campo**   |
+=======================+=======================+=======================+
| id                    | Int NOT NULL          | Identificativo        |
|                       |                       | univoco               |
|                       |                       | dell\'associazione    |
|                       |                       | (progressivo di Divo  |
|                       |                       | - da popolare con     |
|                       |                       | sequence)             |
+-----------------------+-----------------------+-----------------------+
| rxsezione\_id         | Int NOT NULL          | Chiave esterna        |
|                       |                       | Sezioni               |
+-----------------------+-----------------------+-----------------------+
| candidato\_principale | Int NOT NULL          | Chiave esterna al     |
| \_id                  |                       | Candidato Principale  |
+-----------------------+-----------------------+-----------------------+
| voti\_totale\_candida | Int                   | Numero di voti        |
| to                    |                       | raccolti              |
+-----------------------+-----------------------+-----------------------+
| voti\_dicui\_solo\_ca | Int                   | Numero di voti        |
| ndidato               |                       | raccolti per il solo  |
|                       |                       | candidato             |
+-----------------------+-----------------------+-----------------------+
| actionlogs\_id        | Int                   | Chiave esterna ai     |
|                       |                       | Logs.                 |
|                       |                       |                       |
|                       |                       | In sede di nuovo      |
|                       |                       | record sarà NULL,     |
|                       |                       | popolato poi in       |
|                       |                       | automatico quando il  |
|                       |                       | record passa da sent  |
|                       |                       | = 0 a sent = 1        |
+-----------------------+-----------------------+-----------------------+
| off                   | Boolean               | Booleano che          |
|                       |                       | identifica se il      |
|                       |                       | record è valido (off  |
|                       |                       | è false) o è stato    |
|                       |                       | sostituito con un     |
|                       |                       | dato aggiornato (off  |
|                       |                       | è true)               |
+-----------------------+-----------------------+-----------------------+
| timestamp             | Timestamp             | Timestamp di ultimo   |
|                       |                       | aggiornamento dei     |
|                       |                       | dati                  |
+-----------------------+-----------------------+-----------------------+
| ins\_date             | Timestamp             | Contiene la data di   |
|                       |                       | inserimento del       |
|                       |                       | record su Divo        |
+-----------------------+-----------------------+-----------------------+
| sent                  | Int                   | \[0\|1\]              |
|                       |                       |                       |
|                       |                       | 0 nel caso di dato    |
|                       |                       | che non è ancora      |
|                       |                       | stato inviato al      |
|                       |                       | servizio target       |
|                       |                       |                       |
|                       |                       | 1 nel caso di dato    |
|                       |                       | già inviato al        |
|                       |                       | servizio target       |
+-----------------------+-----------------------+-----------------------+

**Dettagli Tabella: Scrutini Liste \[Nome Tabella: rxscrutiniliste\]**

+-----------------------+-----------------------+-----------------------+
| **Nome campo**        | **Tipo Campo**        | **Contenuto Campo**   |
+=======================+=======================+=======================+
| id                    | Int NOT NULL          | Identificativo        |
|                       |                       | univoco               |
|                       |                       | dell\'associazione    |
|                       |                       | (progressivo di Divo  |
|                       |                       | - da popolare con     |
|                       |                       | sequence)             |
+-----------------------+-----------------------+-----------------------+
| rxsezione\_id         | Int NOT NULL          | Chiave esterna        |
|                       |                       | Sezioni               |
+-----------------------+-----------------------+-----------------------+
| lista\_preferenze\_id | Int NOT NULL          | Chiave esterna alla   |
|                       |                       | Lista                 |
+-----------------------+-----------------------+-----------------------+
| voti\_tot\_lista      | Int                   | Numero di voti        |
|                       |                       | raccolti per la lista |
+-----------------------+-----------------------+-----------------------+
| actionlogs\_id        | Int                   | Chiave esterna ai     |
|                       |                       | Logs.                 |
|                       |                       |                       |
|                       |                       | In sede di nuovo      |
|                       |                       | record sarà NULL,     |
|                       |                       | popolato poi in       |
|                       |                       | automatico quando il  |
|                       |                       | record passa da sent  |
|                       |                       | = 0 a sent = 1        |
+-----------------------+-----------------------+-----------------------+
| off                   | Boolean               | Booleano che          |
|                       |                       | identifica se il      |
|                       |                       | record è valido (off  |
|                       |                       | è false) o è stato    |
|                       |                       | sostituito con un     |
|                       |                       | dato aggiornato (off  |
|                       |                       | è true)               |
+-----------------------+-----------------------+-----------------------+
| timestamp             | Timestamp             | Timestamp di ultimo   |
|                       |                       | aggiornamento dei     |
|                       |                       | dati                  |
+-----------------------+-----------------------+-----------------------+
| ins\_date             | Timestamp             | Contiene la data di   |
|                       |                       | inserimento del       |
|                       |                       | record su Divo        |
+-----------------------+-----------------------+-----------------------+
| sent                  | Int                   | \[0\|1\]              |
|                       |                       |                       |
|                       |                       | 0 nel caso di dato    |
|                       |                       | che non è ancora      |
|                       |                       | stato inviato al      |
|                       |                       | servizio target       |
|                       |                       |                       |
|                       |                       | 1 nel caso di dato    |
|                       |                       | già inviato al        |
|                       |                       | servizio target       |
+-----------------------+-----------------------+-----------------------+

**Dettagli Tabella: Preferenze raccolte \[Nome Tabella: rxpreferenze\]**

+-----------------------+-----------------------+-----------------------+
| **Nome campo**        | **Tipo Campo**        | **Contenuto Campo**   |
+=======================+=======================+=======================+
| id                    | Int NOT NULL          | Identificativo        |
|                       |                       | univoco               |
|                       |                       | dell\'associazione    |
|                       |                       | (progressivo di Divo  |
|                       |                       | - da popolare con     |
|                       |                       | sequence)             |
+-----------------------+-----------------------+-----------------------+
| rxsezione\_id         | Int NOT NULL          | Chiave esterna delle  |
|                       |                       | Sezioni               |
+-----------------------+-----------------------+-----------------------+
| listapreferenze\_id   | Int NOT NULL          | Chiave esterna delle  |
|                       |                       | Lista di Preferenza   |
+-----------------------+-----------------------+-----------------------+
| candidato\_secondario | Int NOT NULL          | Chiave esterna al     |
| \_id                  |                       | candidato che         |
|                       |                       | appoggia la lista     |
+-----------------------+-----------------------+-----------------------+
| sent                  | Int                   | \[0\|1\]              |
|                       |                       |                       |
|                       |                       | 0 nel caso di dato    |
|                       |                       | che non è ancora      |
|                       |                       | stato inviato al      |
|                       |                       | servizio target       |
|                       |                       |                       |
|                       |                       | 1 nel caso di dato    |
|                       |                       | già inviato al        |
|                       |                       | servizio target       |
+-----------------------+-----------------------+-----------------------+
| numero\_voti          | Int NOT NULL          | Numero di preferenze  |
|                       |                       | raccolte              |
+-----------------------+-----------------------+-----------------------+
| actionlogs\_id        | Int                   | Chiave esterna ai     |
|                       |                       | Logs.                 |
|                       |                       |                       |
|                       |                       | In sede di nuovo      |
|                       |                       | record sarà NULL,     |
|                       |                       | popolato poi in       |
|                       |                       | automatico quando il  |
|                       |                       | record passa da sent  |
|                       |                       | = 0 a sent = 1        |
+-----------------------+-----------------------+-----------------------+
| off                   | Boolean               | Booleano che          |
|                       |                       | identifica se il      |
|                       |                       | record è valido (off  |
|                       |                       | è false) o è stato    |
|                       |                       | sostituito con un     |
|                       |                       | dato aggiornato (off  |
|                       |                       | è true)               |
+-----------------------+-----------------------+-----------------------+
| timestamp             | Timestamp             | Timestamp di ultimo   |
|                       |                       | aggiornamento dei     |
|                       |                       | dati                  |
+-----------------------+-----------------------+-----------------------+
| ins\_date             | Timestamp             | Contiene la data di   |
|                       |                       | inserimento del       |
|                       |                       | record su Divo        |
+-----------------------+-----------------------+-----------------------+

**Dettagli Tabella: Voti non validi \[Nome Tabella: rxvotinonvalidi\]**

+-----------------------+-----------------------+-----------------------+
| **Nome campo**        | **Tipo Campo**        | **Contenuto Campo**   |
+=======================+=======================+=======================+
| id                    | Int NOT NULL          | Identificativo        |
|                       |                       | univoco               |
|                       |                       | dell\'associazione    |
|                       |                       | (progressivo di Divo  |
|                       |                       | - da popolare con     |
|                       |                       | sequence)             |
+-----------------------+-----------------------+-----------------------+
| rxsezione\_id         | Int NOT NULL          | Chiave esterna delle  |
|                       |                       | Sezioni               |
+-----------------------+-----------------------+-----------------------+
| numero\_schede\_bianc | Int                   | Numero schede bianche |
| he                    |                       |                       |
+-----------------------+-----------------------+-----------------------+
| numero\_schede\_nulle | Int                   | Numero schede nulle   |
+-----------------------+-----------------------+-----------------------+
| numero\_schede\_conte | Int                   | Numero schede         |
| state                 |                       | contestate            |
+-----------------------+-----------------------+-----------------------+
| tot\_voti\_dicui\_sol | Int                   | Numero voti al solo   |
| o\_candidato          |                       | candidato presidente  |
+-----------------------+-----------------------+-----------------------+
| voti\_nulli\_liste    | Int                   | Numero voti nulli     |
|                       |                       | delle liste           |
+-----------------------+-----------------------+-----------------------+
| voti\_nulli\_coalizio | Int                   | Numero voti nulli     |
| ni                    |                       | colazioni             |
+-----------------------+-----------------------+-----------------------+
| voti\_contestati\_lis | Int                   | Numero voti           |
| te                    |                       | contestati liste      |
+-----------------------+-----------------------+-----------------------+
| off                   | Boolean               | Booleano che          |
|                       |                       | identifica se il      |
|                       |                       | record è valido (off  |
|                       |                       | è false) o è stato    |
|                       |                       | sostituito con un     |
|                       |                       | dato aggiornato (off  |
|                       |                       | è true)               |
+-----------------------+-----------------------+-----------------------+
| timestamp             | Timestamp             | Timestamp di ultimo   |
|                       |                       | aggiornamento dei     |
|                       |                       | dati                  |
+-----------------------+-----------------------+-----------------------+
| sent                  | Int                   | \[0\|1\]              |
|                       |                       |                       |
|                       |                       | 0 nel caso di dato    |
|                       |                       | che non è ancora      |
|                       |                       | stato inviato al      |
|                       |                       | servizio target       |
|                       |                       |                       |
|                       |                       | 1 nel caso di dato    |
|                       |                       | già inviato al        |
|                       |                       | servizio target       |
+-----------------------+-----------------------+-----------------------+
| actionlogs\_id        | Int                   | Chiave esterna ai     |
|                       |                       | Logs.                 |
|                       |                       |                       |
|                       |                       | In sede di nuovo      |
|                       |                       | record sarà NULL,     |
|                       |                       | popolato poi in       |
|                       |                       | automatico quando il  |
|                       |                       | record passa da sent  |
|                       |                       | = 0 a sent = 1        |
+-----------------------+-----------------------+-----------------------+
| ins\_date             | Timestamp             | Contiene la data di   |
|                       |                       | inserimento del       |
|                       |                       | record su Divo        |
+-----------------------+-----------------------+-----------------------+

**Nozioni finali**

In ogni tabella è presente un campo aggiuntivo denominato discr, che
attende un valore fisso che sarà sempre 'extended'.

**Versioni del Documento**

  **Versione**   **Autore**          **Contenuto**
  -------------- ------------------- ------------------------------
  1.0            Comune di Firenze   Prima versione del documento
                                     
                                     
                                     
                                     
