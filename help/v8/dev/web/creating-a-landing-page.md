---
product: campaign
title: Creare una pagina di destinazione
description: Creare una pagina di destinazione
feature: Landing Pages
version: Campaign v8, Campaign Classic v7
exl-id: 71c737c2-b0d6-4ae8-a5df-28a08dff82d7
TQID: 'https://experienceleague.adobe.com/-IwRJsJKykm7pbLwdlXjLa1YP3TuJX2zvbrJGd2zLto'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: f391046b-0cf3-4e76-bd3b-97fe06654506
    internal-label: Web Apps
  - id: ed29abcd-b6a8-4d4b-ab8b-b7e746973281
    internal-label: Web Forms
  - id: d7be2b01-dc9c-40f7-aace-a151707504ed
    internal-label: Landing pages
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1082'
ht-degree: 1%
---
# Creare una pagina di destinazione{#creating-a-landing-page}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come creare un&#39;applicazione Web per la pagina di destinazione nella console di Adobe Campaign, caricare modelli di HTML, collegare campi modulo ai campi del database e pubblicare il contenuto in modo da poter salvare le informazioni fornite.

>[!ENDSHADEBOX]

>[!NOTE]
>
>Per i casi d’uso più comuni, crea le pagine di destinazione nell’interfaccia utente di Campaign Web, dove puoi facilmente progettarle e pubblicarle. Le pagine di destinazione create nella console client, come descritto in questa sezione, offrono più impostazioni e coprono casi di utilizzo più avanzati.
>
>[Ulteriori informazioni sulle pagine di destinazione nell&#39;interfaccia utente di Campaign Web](https://experienceleague.adobe.com/en/docs/campaign-web/v8/landing-pages/get-started-lp){target="_blank"}



## Informazioni sulla creazione di pagine di destinazione {#about-landing-pages-creation}

Questo caso d’uso illustra l’utilizzo dell’editor digitale per creare una pagina di destinazione dalla console Adobe Campaign.

Prima di iniziare a configurare la pagina di destinazione in Adobe Campaign, assicurati di disporre di **uno o più modelli** per rappresentare le pagine HTML.

Lo scopo principale di questo caso d’uso è fare in modo che i campi del modulo Pagina di destinazione corrispondano ai campi interni di Adobe Campaign utilizzando le funzioni di DCE.

## Creazione della pagina di destinazione {#creating-the-landing-page}

Per creare una nuova applicazione Web di tipo Pagina di destinazione, attenersi alla procedura descritta di seguito.

1. Passa alla scheda **[!UICONTROL Campaigns]** e fai clic sul collegamento **[!UICONTROL Web application]**, quindi sul pulsante **[!UICONTROL Create]**.
1. Select il modello **[!UICONTROL New landing page]** e immettere un&#39;etichetta, quindi fare clic su **[!UICONTROL Save]**.

   ![Finestra di dialogo Nuova applicazione Web con il modello Nuova pagina di destinazione, un&#39;etichetta e la cartella delle applicazioni Web](assets/dce_uc1_newlandingpage.png)

1. Fare clic sulla scheda **[!UICONTROL Edit]**.
1. Elimina l&#39;attività **End**.
1. Aggiungi un&#39;attività **[!UICONTROL Page]** dopo l&#39;attività **[!UICONTROL Storage]**.
1. Modifica l&#39;attività **Pagina 2**, quindi deseleziona l&#39;opzione **[!UICONTROL Activate outbound transitions]** nella scheda **[!UICONTROL Properties]**.

   ![Scheda Proprietà attività pagina denominata Pagina 2 con Attiva transizioni in uscita cancellata](assets/dce_uc1_transition.png)

1. Salva le modifiche.

Viene quindi creata la seguente sequenza:

![Flusso dell&#39;applicazione Web: precaricamento, pagine, archiviazione e attività pagina 2 connesse in sequenza](assets/dce_uc1_edition_activity.png)

>[!NOTE]
>
>Per ulteriori informazioni sulla creazione di un&#39;applicazione Web, vedere [Creare una nuova applicazione Web](creating-a-new-web-application.md).

## Passaggio 1: selezione e caricamento dei modelli {#step-1---selecting-and-loading-templates}

In questa sezione verrà illustrato come **importare contenuto HTML** per ogni pagina dell&#39;applicazione Web.

Un modello deve contenere:

* un file **HTML** (obbligatorio)
* uno o più file **CSS** (facoltativo)
* una o più **immagini** (facoltativo)

Per caricare il modello sulla prima pagina, effettua le seguenti operazioni:

1. Aprire la prima attività **[!UICONTROL Page]** dell&#39;applicazione Web.
1. Select **[!UICONTROL From a file]** per recuperare il modello di contenuto.

   ![Scegliere una finestra di dialogo per contenuto in cui sono elencati i modelli: da un file, Contatto, Clickthrough dettagliato, Clickthrough e Acquisizione](assets/dce_uc1_selectmodel.png)

1. Select il file HTML da utilizzare.
1. Fai clic su **Apri** per avviare l&#39;importazione.

   Durante il caricamento, viene visualizzato l’elenco dei file condivisi. Il sistema di importazione controlla che siano presenti tutti i file collegati al HTML selezionato (CSS, immagini, ecc.).

   Al termine dell&#39;importazione, fare clic sul pulsante **[!UICONTROL Close]**.

   ![Registro delle risorse di pubblicazione di file CSS, immagine e script caricati, che termina con un messaggio di operazione completata al 100%](assets/dce_uc1_import.png)

   >[!CAUTION]
   >
   >È necessario attendere che venga visualizzato il seguente messaggio prima di chiudere: **[!UICONTROL The external resources have been successfully published]** .

1. Fare clic sulla scheda **[!UICONTROL Properties]**.
1. Immetti una **etichetta** per ogni pagina (ad esempio: Pagina 1= Raccogli, Pagina 2=Grazie).

   ![Scheda Proprietà attività pagina con l&#39;etichetta Raccolta e Abilita transizioni in uscita selezionate](assets/dce_uc1_pagelabel.png)

Applicare questi passaggi a ogni pagina inserita nell&#39;applicazione Web.

>[!CAUTION]
>
>**Il DCE esegue il codice JavaScript per la pagina HTML caricata.** Errori JavaScript nel modello HTML che possono comparire nell’interfaccia di Adobe Campaign. Questi errori non sono correlati all’editor. Per verificare che non vi siano errori nei file importati, si consiglia di testarli in un browser web prima di importare i file nel DCE.

## Passaggio 2: configurazione del contenuto {#step-2---configuring-the-content}

In questa sezione regoleremo il contenuto importato e collegheremo i campi del database al modulo della pagina web. L&#39;applicazione Web creata in precedenza è:

![Flusso dell&#39;applicazione Web con le attività di precaricamento, raccolta, archiviazione e ringraziamento connesse in sequenza](assets/dce_uc1_lp_enchainement.png)

### Modifica del contenuto {#modifying-content}

Iniziamo cambiando i colori della pagina. Per eseguire questa operazione:

1. Aprire la pagina **[!UICONTROL Collection]**.
1. Fare clic sullo sfondo.
1. Fare clic su **Colore di sfondo** sul lato destro.
1. Select: nuovo colore di sfondo.
1. Fai clic su **OK** per confermare la modifica.

   ![Editor pagina con una finestra di dialogo di selezione dei colori che modifica il colore di sfondo del pulsante di collegamento ipertestuale selezionato](assets/dce_uc1_changecolor.png)

1. Applica questi stessi processi per modificare il colore del pulsante

   ![Pagina modulo di registrazione risultante con campi Nome, E-mail, Telefono e Indirizzo e un pulsante INVIA IT ricolorato](assets/dce_uc1_finalcolor.png)

### Collegamento di campi modulo {#linking-form-fields}

Stiamo per collegare i campi nella pagina a quelli nel database, per salvare le informazioni fornite.

1. Select un campo modulo.
1. Modifica la sezione **[!UICONTROL Field]** sul lato destro dell&#39;editor.
1. Select il campo del database che si desidera collegare al campo selezionato.

   ![Campo della finestra di dialogo Destinatario con nome selezionato per mappare la zona di input a un campo del database](assets/dce_uc1_mapping.png)

1. Ripeti questo processo per ogni campo della pagina.

Puoi rendere obbligatorio un campo: ad esempio, fai clic sul campo **[!UICONTROL Email]** e abilita l&#39;opzione **Obbligatorio**.

![Impostazioni area di input dell&#39;editor pagina con l&#39;opzione Obbligatorio impostata su Sì nella sezione Dati modulo](assets/dce_uc1_fieldmandatory.png)

### Creazione di un collegamento alla pagina successiva {#creating-a-link-to-the-next-page}

Questo passaggio è obbligatorio perché consente all&#39;applicazione Web di determinare la sequenza dei passaggi successivi: salvataggio dei dati raccolti nel database e visualizzazione della pagina successiva (**Grazie**).

1. Select il pulsante **[!UICONTROL Send it!]** della pagina **[!UICONTROL Collection]**.
1. Fare clic sul menu a discesa **[!UICONTROL Action]**.
1. Select l&#39;azione **[!UICONTROL Next page]**.

   ![Impostazioni collegamento ipertestuale con il menu a discesa Azione aperto e la pagina successiva selezionata](assets/dce_uc1_actionbouton.png)

### Inserimento di un campo di personalizzazione {#inserting-a-personalization-field}

Questo passaggio ti consente di personalizzare la pagina di ringraziamento. Per eseguire questa operazione:

1. Aprire la pagina **[!UICONTROL Thank you]**.
1. Posizionare il cursore in un&#39;area di testo in cui inserire il nome del destinatario.
1. Select **[!UICONTROL Personalization field]** nel menu **[!UICONTROL Insert]** della barra degli strumenti.
1. Select il nome.

   ![Menu Inserisci con campo Personalization selezionato e campo Nome scelto nella finestra di dialogo Inserisci un elemento](assets/dce_uc1_persochamp.png)

Il campo di personalizzazione ha uno sfondo giallo nell’editor.

![Intestazione della pagina di ringraziamento con il campo Personalizzazione nome evidenziato in giallo](assets/dce_uc1_edit_champperso.png)

## Passaggio 3: pubblicazione dei contenuti {#step-3---publishing-content}

Il contenuto viene pubblicato dal dashboard dell’applicazione web. Fare clic sul pulsante **[!UICONTROL Publish]** per eseguirlo.

![Dashboard dell&#39;applicazione Web con il pulsante Pubblica e un messaggio di pubblicazione dell&#39;applicazione](assets/dce_uc1_pub_dashboard.png)

Durante la pubblicazione, viene visualizzato un registro. Il sistema di pubblicazione analizza tutti i contenuti presenti nell&#39;applicazione Web

![Registro di pubblicazione dell&#39;applicazione Web che termina con Elabora completato (con avvisi) e pulsante Chiudi](assets/dce_uc1_pub_dashboard_journal.png)

>[!NOTE]
>
>Nel registro della pubblicazione, gli avvisi e gli errori sono ordinati per attività.

Il modulo è ora disponibile: il relativo URL è accessibile nel dashboard dell’applicazione e può essere inviato ai destinatari.
