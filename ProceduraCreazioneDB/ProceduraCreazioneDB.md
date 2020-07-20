![](.//media/image1.png){width="2.1770833333333335in"
height="1.0833333333333333in"}

**DIVO**

**Data Integration VOtes**

**Titolo documento:** Procedura creazione DB

**Applicazione:** DIVO

**Data:** 2020/07/15

**Versione:** 1.0

**Team**: DSI - Direzione Sistemi Informativi, PO Sviluppo Progetti
Aziendali

Il seguente documento ha lo scopo di illustrare le operazioni da mettere
in atto per la generazione delle tabelle del DB e delle relative view.

**ATTENZIONE: Lo schema del DB non deve avere lo stesso nome del DB, si
consiglia quindi di nominare il DB "divo" e lo schema "divoschema".**

Per poter eseguire l'operazione è necessario:

-   Clonare il progetto da <https://github.com/ComuneFI/divo.git>

-   Configurare le stringhe adi connessione al DB copiando il file .env
    in .env.local avendo cura di modificare i parametri nel file
    .env.local:

    -   DATABASE\_URL - Stringa di connessione al DB locale

    -   BICORE\_SCHEMA - Schema del DB locale

-   Eseguire composer
    ([[https://getcomposer.org/download/]{.underline}](https://getcomposer.org/download/))
    tramite shell:

> *composer install*

-   Sempre nella shell da root del progetto eseguire:

> *bin/console bicorebundle:install useradmin useradminpassword
> <email@admin.it>*
>
> *bin/console App:CreateViews*
>
> Il primo comando procedura creerà il database e creerà un utente
> amministratore della procedura con i seguenti parametri:

-   useradmin

-   useradminpassword

-   [[email\@admin.it]{.underline}](mailto:email@admin.it)

Accedere al sistema con le credenziali dell'utente amministratore,
dopodiché accedere alla sezione Amministrazione-\>Utilità

![](.//media/image2.png){width="4.835416666666666in" height="3.75in"}

Posizionarsi nella sezione DATABASE e cliccare sul pulsante "Aggiorna
schema database"

![](.//media/image3.png){width="5.780555555555556in"
height="2.3854166666666665in"}

Conformare l'operazione di aggiornamento dello schema dati e attendere
la schermata di conferma aggiornamento.

![](.//media/image4.png){width="4.8125in" height="1.5625in"}

**Versioni del Documento**

  **Versione**   **Autore**          **Contenuto**
  -------------- ------------------- ------------------------------
  1.0            Comune di Firenze   Prima versione del documento
                                     
                                     
                                     
                                     
