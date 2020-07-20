![](media/logo.png)



****
**DIVO**
Data Integration VOtes





****



**Titolo documento:**** Struttura tracciati CSV**
**Applicazione: **DIVO
**Data: **2020/07/07
**Versione: **1.0
**Team**: DSI - Direzione Sistemi Informativi, PO Sviluppo Progetti Aziendali

****
****
**Tracciati CSV per caricamenti riguardanti ****TUTTE LE SEZIONI**
Di seguito viene esplicitata la sintassi dei tracciati CSV che è possibile caricare all’interno del sistema.
Tutti i template sono disponibili nelle rispettive sezioni della funzionalità *“Carica Dati”.*
*I tracciati riguardano un singolo Evento elettorale, il quale deve essere selezionato prima del caricamento.*
*Il Timestamp non è un dato obbligatorio, se non presente verrà automaticamente settato il timestamp dell’istante di caricamento.*
***Il file CSV deve avere il carattere ; come separatore dei campi***
******
|                                      |                                                                     |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |                                                                                                                                                                               |
|--------------------------------------|---------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**CATEGORIA**                         |**CAMPI**                                                            |**REGOLE**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |**INVALIDA**                                                                                                                                                                   |
|**Candidati presidente**              |Nome;Cognome;IdSource                                                |    * Nome: Nome del candidato    * Cognome: Cognome del candidato    * IdSource: Id del candidato nel software sorgente                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |Invalida tutti candidati associati all’ente                                                                                                                                    |
|**Liste**                             |ListaDesc;NomeCand;IdSource                                          |    * ListaDesc: Nome della lista    * NomeCand: Cognome del candidato preseidente della lista    * IdSource: Id della lista all’interno del software locale                                                                                                                                                                                                                                                                                                                                                                                                                                                          |Invalida tutte le liste associate all’ente                                                                                                                                     |
|**Candidati appoggiano le liste**     |Nome;Cognome;IdSource;IdSourceLista                                  |    * Nome: Nome del candidato    * Cognome: Cognome del candidato    * IdSource: Id del candidato nel software sorgente    * IdSourceLista: Id della lista all’interno del software locale                                                                                                                                                                                                                                                                                                                                                                                                                           |Invalida tutti candidati preferenza associati all’ente                                                                                                                         |
|**Sezioni********                     |Numero;Descrizione;******                                            |    * Numero: Numero della sezione    * Descrizione: Descrizione della sezione                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |Cancella Tutte le sezioni presenti per la circoscrizione                                                                                                                       |
|**Affluenze******                     |Sezione;Confxvotanti_idVoti Maschi;Voti Femmine;Voti Totali;Timestamp|    * ***Sezione: numero della sezione***    * ***Confxvotanti_id: id della comunicazione ***(identificativo DIVO)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |***Invalida tutte le affluenze relative alla comunicazione ***confxvotanti_id******                                                                                            |
|**Scrutinio Candidato Principale******|Sezione;Id Candidato;Nome;Cognome;Voti;Timestamp                     |    * ***Sezione: numero della sezione***    * ***Id Candidato: identificativo del candidato all’interno del software sorgente***    * ***Nome: nome del candidato (non obbligatorio valorizzare questa colonna)***    * ***Cognome: cognome del candidato (non obbligatorio valorizzare questa colonna per i voti associati ai candidati)*********  ***Nel caso di informazioni riguardanti i voti nulli il Cognome deve avere i seguenti valori: ***    * __BIANCHE__  (schede bianche)    *  __CONTESTATE__ (schede contestate)    *  __NULLE__  (schede nulle)  E l’Id Candidato deve avere valore 0  ************|***Invalida tutti voti associati ai candidati presidente e tutti i voti non validi (schede bianche, contestate e nulle) associati alle sezioni dell’evento selezionato*********|
|**Scrutinio Liste******               |Sezione;Id Lista;Voti;Timestamp******                                |    * ***Sezione: numero della sezione ***    * ***Id Lista: identificativo della lista all’interno del software sorgente***  ******                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |***Invalida tutti voti associati alle liste per la lista di sezioni presenti nel file*********                                                                                 |
|**Scrutinio Preferenze di lista****** |Sezione;Id Lista Preferenze;Id Candidato;Voti;Timestamp              |    * ***Sezione: numero della sezione ***    * ***Id Lista Preferenze: identificativo della lista all’interno del software sorgente***    * ***Id Candidato: ***identificativo del candidato all’interno del software sorgente                                                                                                                                                                                                                                                                                                                                                                                       |***Invalida tutti voti associati ai candidati che appoggiano le liste dell’evento selezionato*********                                                                         |

****
****
****
****
****

****
****
****
**Versioni del Documento**
|            |                     |                                |
|------------|---------------------|--------------------------------|
|**Versione**|**Autore**           |**Contenuto**                   |
|**1.0**     |**Comune di Firenze**|**Prima versione del documento**|
|****        |****                 |****                            |
|****        |****                 |****                            |
|****        |****                 |****                            |
|****        |****                 |****                            |

****
****
****
