---
product: campaign
title: Best practice per la modifica dei contenuti
description: Best practice per la modifica dei contenuti
feature: Web Apps, Web Forms, Landing Pages, Email Design
version: Campaign v8, Campaign Classic v7
exl-id: c1eccb48-59bf-412f-9c18-9cda2a022096
TQID: 'https://experienceleague.adobe.com/9ei3-06pNnCbg0airicWrcVLosdZLvuq7RCUrEfHxGc'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
  - id: b631758a-142d-425f-b9aa-f756d85cb979
    internal-label: Campaign Email Designer
subfeature_v2:
  - id: f391046b-0cf3-4e76-bd3b-97fe06654506
    internal-label: Web Apps
  - id: ed29abcd-b6a8-4d4b-ab8b-b7e746973281
    internal-label: Web Forms
  - id: d7be2b01-dc9c-40f7-aace-a151707504ed
    internal-label: Landing pages
  - id: c8da4fdd-eb94-4751-a43c-f82733fb2d6e
    internal-label: Email design
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '634'
ht-degree: 3%
---
# Best practice per la modifica dei contenuti{#content-editing-best-practices}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri le linee guida da seguire per i modelli di HTML, i formati e le tabelle codici supportati da Digital Content Editor e il significato dei messaggi di stato per garantire il funzionamento ottimale dell&#39;editor.

>[!ENDSHADEBOX]

Per garantire il funzionamento ottimale dell’editor, si consiglia di osservare le seguenti linee guida:

* Prima di **importare un modello di pagina HTML** in Adobe Campaign, accertarsi che il modello si apra e venga visualizzato correttamente nei vari browser.
* Se la pagina HTML contiene **script JavaScript**, è necessario eseguirli **senza errori** all&#39;esterno dell&#39;editor.
* Durante la creazione di un modello, è consigliabile aggiungere un attributo &quot;type&quot;**di tipo** ai tag `<input>`. Queste informazioni verranno elaborate dall&#39;editor e consentiranno all&#39;utente di collegare un campo del database al campo del modulo durante la configurazione dell&#39;applicazione Web.

  Esempio di codice HTML nel modello:

  ```xml
  <input id="email" type="email" name="email"/>
  ```

  L&#39;attributo **&#39;type&#39;** è visibile nell&#39;interfaccia nel seguente formato:

  ![Pannello della barra laterale della zona di input (e-mail) con sezione Dati modulo, selettore Campo e interruttore Obbligatorio Sì o No](assets/dce_sidebar_inputtypechanges.png)

  L&#39;elenco ufficiale degli attributi &#39;type&#39; è disponibile [in questo sito Web](https://www.w3schools.com/tags/att_input_type.asp).

* Passaggi per simulare una pagina finale con DCE:

  ![Diagramma modulo con caselle Precaricamento, Pagina, Archiviazione e Pagina 2 in sequenza, che simula una pagina finale](assets/dce_enchainement.png)

* Assicurarsi che nella pagina sia presente un solo `<body> </body>`.
* Quando viene caricato un file CSS o JS, le immagini contenute nel file .zip non vengono caricate. I riferimenti a queste immagini presenti nel CSS non vengono quindi aggiornati.

## Formati supportati dall’editor di contenuti {#content-editor-supported-formats}

Digital Content Editor supporta il formato HTML: è possibile passare alla modalità **sorgente** in qualsiasi momento.

La funzione di importazione dell&#39;Editor di contenuti digitali funziona come segue con i seguenti formati supportati:

* CSS: le immagini presenti nel file .zip non vengono importate. I riferimenti a queste immagini nel CSS non vengono aggiornati.
* JS: le immagini presenti nel file .zip non vengono importate. I riferimenti a queste immagini in JS non vengono aggiornati.
* Iframe: le pagine collegate non vengono importate.
* Pagine di destinazione e app Web: se manca un tag **form**, verrà visualizzato un avviso. Un `<form> </form>` deve essere sempre presente nel corpo del messaggio.

Digital Content Editor funziona anche con le seguenti tabelle codici supportate:

* iso-8859-1
* iso-8859-2
* utf-7
* utf-8 (consigliato quando si utilizza una distinta base)
* iso-8859-15
* us-ascii
* shift jis
* iso-2022-jp
* big-5
* euc-kr
* utf-16

>[!NOTE]
>
>La tabella codici di HTML deve essere definita in un tag meta (HTML 4 o HTML 5) o nella distinta base. Se non è disponibile alcuna tabella codici, aprire il file in latino1.

## Stati dei contenuti HTML {#html-content-statuses}

La sezione superiore dell’editor visualizza i messaggi relativi allo stato del contenuto. I codici colore per i messaggi sono i seguenti:

* **Messaggio grigio**: messaggio informativo, non è necessario eseguire alcuna azione nell&#39;editor.
* **Messaggio blu**: messaggio informativo relativo al contenuto in fase di modifica.
* **Messaggio giallo**: messaggio di avviso o di errore che richiede un&#39;azione da parte dell&#39;utente.

### Elenco dei messaggi durante la modifica di un’applicazione web {#list-of-messages-when-editing-a-web-application}

* Il contenuto HTML funziona.
* L&#39;applicazione Web non è stata pubblicata e non è possibile accedervi online.
* L&#39;applicazione Web è online. Pubblicare di nuovo per applicare le modifiche.
* Il contenuto della pagina non funziona. Deve includere un modulo di HTML (`<form>`)
* Nessuna zona o pulsante di input da configurare.
* Per attivare la transizione alla pagina successiva, è necessario collegare l&#39;azione &#39;Pagina successiva&#39; a un pulsante o a un collegamento nella pagina corrente.

### Elenco dei messaggi durante la modifica di una consegna {#list-of-messages-when-editing-a-delivery}

* Il contenuto della consegna è funzionale
* Non sono presenti campi o blocchi di personalizzazione da configurare.
* Il contenuto della consegna è pronto, esegui nuovamente l’analisi per applicare eventuali modifiche.
* La consegna è pronta per essere inviata.
