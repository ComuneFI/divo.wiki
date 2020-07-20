![](.//media/image1.png){width="2.1840277777777777in"
height="1.0923611111111111in"}

**DIVO**

**[Data Integration VOtes]{.smallcaps}**

**Titolo documento:** Struttura tracciati CSV

**Applicazione:** DIVO

**Data:** 2020/07/07

**Versione:** 1.0

**Team**: DSI - Direzione Sistemi Informativi, PO Sviluppo Progetti
Aziendali

**Tracciati CSV per caricamenti riguardanti [TUTTE LE
SEZIONI]{.underline}**

Di seguito viene esplicitata la sintassi dei tracciati CSV che è
possibile caricare all'interno del sistema.

Tutti i template sono disponibili nelle rispettive sezioni della
funzionalità *"Carica Dati".*

I tracciati riguardano un singolo Evento elettorale, il quale deve
essere selezionato prima del caricamento.

Il Timestamp non è un dato obbligatorio, se non presente verrà
automaticamente settato il timestamp dell'istante di caricamento.

**Il file CSV deve avere il carattere ; come separatore dei campi**

+-----------------+-----------------+-----------------+-----------------+
| CATEGORIA       | CAMPI           | REGOLE          | INVALIDA        |
+=================+=================+=================+=================+
| **Candidati     | Nome;           | -   Nome: Nome  | Invalida tutti  |
| presidente**    |                 |     del         | candidati       |
|                 | Cognome;        |     candidato   | associati       |
|                 |                 |                 | all'ente        |
|                 | IdSource        | -   Cognome:    |                 |
|                 |                 |     Cognome del |                 |
|                 |                 |     candidato   |                 |
|                 |                 |                 |                 |
|                 |                 | -   IdSource:   |                 |
|                 |                 |     Id del      |                 |
|                 |                 |     candidato   |                 |
|                 |                 |     nel         |                 |
|                 |                 |     software    |                 |
|                 |                 |     sorgente    |                 |
+-----------------+-----------------+-----------------+-----------------+
| **Liste**       | ListaDesc;      | -   ListaDesc:  | Invalida tutte  |
|                 |                 |     Nome della  | le liste        |
|                 | NomeCand;       |     lista       | associate       |
|                 |                 |                 | all'ente        |
|                 | IdSource        | -   NomeCand:   |                 |
|                 |                 |     Cognome del |                 |
|                 |                 |     candidato   |                 |
|                 |                 |     preseidente |                 |
|                 |                 |     della lista |                 |
|                 |                 |                 |                 |
|                 |                 | -   IdSource:   |                 |
|                 |                 |     Id della    |                 |
|                 |                 |     lista       |                 |
|                 |                 |     all'interno |                 |
|                 |                 |     del         |                 |
|                 |                 |     software    |                 |
|                 |                 |     locale      |                 |
+-----------------+-----------------+-----------------+-----------------+
| **Candidati     | Nome;           | -   Nome: Nome  | Invalida tutti  |
| appoggiano le   |                 |     del         | candidati       |
| liste**         | Cognome;        |     candidato   | preferenza      |
|                 |                 |                 | associati       |
|                 | IdSource;       | -   Cognome:    | all'ente        |
|                 |                 |     Cognome del |                 |
|                 | IdSourceLista   |     candidato   |                 |
|                 |                 |                 |                 |
|                 |                 | -   IdSource:   |                 |
|                 |                 |     Id del      |                 |
|                 |                 |     candidato   |                 |
|                 |                 |     nel         |                 |
|                 |                 |     software    |                 |
|                 |                 |     sorgente    |                 |
|                 |                 |                 |                 |
|                 |                 | -   IdSourceLis |                 |
|                 |                 | ta:             |                 |
|                 |                 |     Id della    |                 |
|                 |                 |     lista       |                 |
|                 |                 |     all'interno |                 |
|                 |                 |     del         |                 |
|                 |                 |     software    |                 |
|                 |                 |     locale      |                 |
+-----------------+-----------------+-----------------+-----------------+
| **Sezioni**     | Numero;         | -   Numero:     | Cancella Tutte  |
|                 |                 |     Numero      | le sezioni      |
|                 | Descrizione;    |     della       | presenti per la |
|                 |                 |     sezione     | circoscrizione  |
|                 |                 |                 |                 |
|                 |                 | -   Descrizione |                 |
|                 |                 | :               |                 |
|                 |                 |     Descrizione |                 |
|                 |                 |     della       |                 |
|                 |                 |     sezione     |                 |
+-----------------+-----------------+-----------------+-----------------+
| **Affluenze**   | Sezione;        | -   Sezione:    | Invalida tutte  |
|                 |                 |     numero      | le affluenze    |
|                 | Confxvotanti\_i |     della       | relative alla   |
|                 | d               |     sezione     | comunicazione   |
|                 |                 |                 | confxvotanti\_i |
|                 | Voti Maschi;    | -   Confxvotant | d               |
|                 |                 | i\_id:          |                 |
|                 | Voti Femmine;   |     id della    |                 |
|                 |                 |     comunicazio |                 |
|                 | Voti Totali;    | ne              |                 |
|                 |                 |     (identifica |                 |
|                 | Timestamp       | tivo            |                 |
|                 |                 |     DIVO)       |                 |
+-----------------+-----------------+-----------------+-----------------+
| **Scrutinio     | Sezione;        | -   Sezione:    | Invalida tutti  |
| Candidato       |                 |     numero      | voti associati  |
| Principale**    | Id Candidato;   |     della       | ai candidati    |
|                 |                 |     sezione     | presidente e    |
|                 | Nome;           |                 | tutti i voti    |
|                 |                 | -   Id          | non validi      |
|                 | Cognome;        |     Candidato:  | (schede         |
|                 |                 |     identificat | bianche,        |
|                 | Voti;           | ivo             | contestate e    |
|                 |                 |     del         | nulle)          |
|                 | Timestamp       |     candidato   | associati alle  |
|                 |                 |     all'interno | sezioni         |
|                 |                 |     del         | dell'evento     |
|                 |                 |     software    | selezionato     |
|                 |                 |     sorgente    |                 |
|                 |                 |                 |                 |
|                 |                 | -   Nome: nome  |                 |
|                 |                 |     del         |                 |
|                 |                 |     candidato   |                 |
|                 |                 |     (non        |                 |
|                 |                 |     obbligatori |                 |
|                 |                 | o               |                 |
|                 |                 |     valorizzare |                 |
|                 |                 |     questa      |                 |
|                 |                 |     colonna)    |                 |
|                 |                 |                 |                 |
|                 |                 | -   Cognome:    |                 |
|                 |                 |     cognome del |                 |
|                 |                 |     candidato   |                 |
|                 |                 |     (non        |                 |
|                 |                 |     obbligatori |                 |
|                 |                 | o               |                 |
|                 |                 |     valorizzare |                 |
|                 |                 |     questa      |                 |
|                 |                 |     colonna per |                 |
|                 |                 |     i voti      |                 |
|                 |                 |     associati   |                 |
|                 |                 |     ai          |                 |
|                 |                 |     candidati)  |                 |
|                 |                 |                 |                 |
|                 |                 | > Nel caso di   |                 |
|                 |                 | > informazioni  |                 |
|                 |                 | > riguardanti i |                 |
|                 |                 | > voti nulli il |                 |
|                 |                 | > Cognome deve  |                 |
|                 |                 | > avere i       |                 |
|                 |                 | > seguenti      |                 |
|                 |                 | > valori:       |                 |
|                 |                 |                 |                 |
|                 |                 | -   \_\_BIANCHE |                 |
|                 |                 | \_\_            |                 |
|                 |                 |     (schede     |                 |
|                 |                 |     bianche)    |                 |
|                 |                 |                 |                 |
|                 |                 | -   \_\_CONTEST |                 |
|                 |                 | ATE\_\_         |                 |
|                 |                 |     (schede     |                 |
|                 |                 |     contestate) |                 |
|                 |                 |                 |                 |
|                 |                 | -   \_\_NULLE\_ |                 |
|                 |                 | \_              |                 |
|                 |                 |     (schede     |                 |
|                 |                 |     nulle)      |                 |
|                 |                 |                 |                 |
|                 |                 | > E l'Id        |                 |
|                 |                 | > Candidato     |                 |
|                 |                 | > deve avere    |                 |
|                 |                 | > valore 0      |                 |
+-----------------+-----------------+-----------------+-----------------+
| **Scrutinio     | Sezione;        | -   Sezione:    | Invalida tutti  |
| Liste**         |                 |     numero      | voti associati  |
|                 | Id Lista;       |     della       | alle liste per  |
|                 |                 |     sezione     | la lista di     |
|                 | Voti;           |                 | sezioni         |
|                 |                 | -   Id Lista:   | presenti nel    |
|                 | Timestamp       |     identificat | file            |
|                 |                 | ivo             |                 |
|                 |                 |     della lista |                 |
|                 |                 |     all'interno |                 |
|                 |                 |     del         |                 |
|                 |                 |     software    |                 |
|                 |                 |     sorgente    |                 |
+-----------------+-----------------+-----------------+-----------------+
| **Scrutinio     | Sezione;        | -   Sezione:    | Invalida tutti  |
| Preferenze di   |                 |     numero      | voti associati  |
| lista**         | Id Lista        |     della       | ai candidati    |
|                 | Preferenze;     |     sezione     | che appoggiano  |
|                 |                 |                 | le liste        |
|                 | Id Candidato;   | -   Id Lista    | dell'evento     |
|                 |                 |     Preferenze: | selezionato     |
|                 | Voti;           |     identificat |                 |
|                 |                 | ivo             |                 |
|                 | Timestamp       |     della lista |                 |
|                 |                 |     all'interno |                 |
|                 |                 |     del         |                 |
|                 |                 |     software    |                 |
|                 |                 |     sorgente    |                 |
|                 |                 |                 |                 |
|                 |                 | -   Id          |                 |
|                 |                 |     Candidato:  |                 |
|                 |                 |     identificat |                 |
|                 |                 | ivo             |                 |
|                 |                 |     del         |                 |
|                 |                 |     candidato   |                 |
|                 |                 |     all'interno |                 |
|                 |                 |     del         |                 |
|                 |                 |     software    |                 |
|                 |                 |     sorgente    |                 |
+-----------------+-----------------+-----------------+-----------------+

**Versioni del Documento**

  **Versione**   **Autore**          **Contenuto**
  -------------- ------------------- ------------------------------
  1.0            Comune di Firenze   Prima versione del documento
                                     
                                     
                                     
                                     
