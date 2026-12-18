---
product: campaign
title: Allegare file
description: Allegare file
feature: Email
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 27d13642-2971-466b-818d-39328c198b14
TQID: 'https://experienceleague.adobe.com/4GMBlA0-rTnn8kBciPmJLozcPU1qmwM9-5sTFhxkua4'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1321'
ht-degree: 3%
---
# Allegare file a un’e-mail{#attaching-files}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come seguire i guardrail degli allegati, allegare un file locale e creare allegati calcolati in modo da poter personalizzare il contenuto dell&#39;allegato per ogni destinatario.

>[!ENDSHADEBOX]

## Informazioni sugli allegati e-mail {#about-email-attachments}

Puoi allegare uno o più file a una consegna e-mail.

>[!NOTE]
>
>Per evitare problemi di prestazioni, si consiglia di non includere più di un allegato per e-mail. La soglia consigliata può essere configurata dall’elenco delle opzioni di Campaign. Consulta la [documentazione di Campaign Classic](https://experienceleague.adobe.com/docs/campaign-classic/using/installing-campaign-classic/appendices/configuring-campaign-options.html?lang=it#delivery).

Esistono due casi possibili:

* Select un file e allegalo alla consegna così com’è.
* Personalizza il contenuto dell’allegato per ciascun destinatario. In questo caso, è necessario creare un **allegato calcolato**: il nome dell&#39;allegato viene calcolato al momento della consegna per ogni messaggio in base al destinatario. Il contenuto può anche essere personalizzato e convertito in formato PDF al momento della consegna, se disponi dell&#39;opzione **Stampa digitale variabile**.

>[!NOTE]
>
>Questo tipo di configurazione viene generalmente eseguito nei modelli di consegna. Per ulteriori informazioni, consulta questa [pagina](../send/create-templates.md).

## Guardrail {#attachments-guardrails}

Per evitare problemi di prestazioni, le immagini incluse nelle e-mail non possono superare i 100 KB. Questo limite, impostato per impostazione predefinita, può essere modificato dall&#39;opzione `NmsDelivery_MaxDownloadedImageSize`. Tuttavia, Adobe consiglia vivamente di evitare le immagini di grandi dimensioni nelle consegne e-mail.

Adobe consiglia inoltre di limitare le dimensioni e il numero di file allegati. Per impostazione predefinita, è possibile aggiungere un solo file come allegato a un messaggio e-mail. Questa soglia può essere configurata dall&#39;opzione `NmsDelivery_MaxRecommendedAttachments`.

Ulteriori informazioni sono disponibili nell&#39;elenco delle opzioni di Campaign nella [documentazione di Campaign Classic](https://experienceleague.adobe.com/docs/campaign-classic/using/installing-campaign-classic/appendices/configuring-campaign-options.html?lang=it#delivery).

## Allega un file locale {#attaching-a-local-file}

Per allegare un file locale a una consegna, segui i passaggi seguenti.

>[!NOTE]
>
>Puoi allegare diversi file a una consegna. Gli allegati possono essere in qualsiasi formato, incluso il formato compresso.

1. Fai clic sul collegamento **[!UICONTROL Attachments]**.
1. Fai clic sul pulsante **[!UICONTROL Add]**.
1. Fare clic su **[!UICONTROL File...]** per selezionare il file da allegare alla consegna.

   ![Finestra di dialogo Modifica file allegati con il menu Aggiungi aperto e File... selezionato per allegare un file a una consegna e-mail](assets/s_ncs_user_wizard_email_attachement.png)

Puoi anche trascinare e rilasciare direttamente il file nel campo **[!UICONTROL Attachments]** della consegna oppure utilizzare l&#39;icona **[!UICONTROL Attach]** dalla barra degli strumenti dell&#39;assistente alla consegna,

![Icona Allega nella barra degli strumenti dell&#39;assistente alla consegna, accanto alla sezione Parametri e-mail](assets/s_ncs_user_wizard_add_file_ico.png)

Una volta selezionato, il file viene immediatamente caricato sul server per essere disponibile al momento della consegna. È elencato nel campo **[!UICONTROL Attachments]**.

![Parametri e-mail con il file caricato elencato nel campo Allegati](assets/s_ncs_user_wizard_email_attachement_e.png)

## Creazione di un allegato calcolato {#creating-a-calculated-attachment}

Quando si crea un allegato calcolato, il nome dell&#39;allegato può essere calcolato durante l&#39;analisi o la consegna di ogni messaggio e può dipendere dal destinatario. Può anche essere personalizzato e convertito in PDF.

![Finestra di dialogo Modifica file allegati con il menu Aggiungi aperto e Allegato calcolato... selezionato](assets/s_ncs_user_wizard_attachment.png)

Per creare un allegato personalizzato, effettua le seguenti operazioni:

1. Fai clic sul collegamento **[!UICONTROL Attachments]**.
1. Fare clic sul pulsante **[!UICONTROL Add]**, quindi selezionare **[!UICONTROL Calculated attachment]**.
1. Select il tipo di calcolo dall&#39;elenco a discesa **[!UICONTROL Type]**:

![Finestra di dialogo per la definizione dell&#39;allegato con l&#39;elenco a discesa Tipo che mostra le quattro opzioni calcolate per l&#39;allegato](assets/s_ncs_user_wizard_email01_136.png)

Sono disponibili le seguenti opzioni:

* **Nome file specificato durante la creazione del modello di consegna**
* **Il contenuto del file è personalizzato e convertito in PDF durante il recapito di ogni messaggio**
* **Il nome del file viene calcolato durante l&#39;analisi della consegna (non può dipendere dal profilo del destinatario)**
* **Il nome del file viene calcolato al momento della consegna per ogni destinatario (può dipendere dal destinatario)**

### Come allegare un file locale {#attach-a-local-file}

Se l&#39;allegato è un file locale, selezionare l&#39;opzione: **[!UICONTROL File name is specified when creating the delivery template]**. Il file viene selezionato localmente e caricato sul server. Segui i passaggi seguenti:

1. Select il file da caricare nel campo **[!UICONTROL Local file]**.
1. Se necessario, specifica l’etichetta. L’etichetta sostituisce il nome del file quando viene visualizzato nei sistemi di messaggistica. Se non viene specificato nulla, per impostazione predefinita viene utilizzato il nome del file.

   ![Scheda Generale della definizione dell&#39;allegato con i campi Tipo, Etichetta e File locale e l&#39;opzione Carica file sul server](assets/s_ncs_user_wizard_email_calc_attachement_02.png)

1. Se necessario, selezionare **[!UICONTROL Upload file on the server]**, quindi fare clic su **[!UICONTROL Update on server]** per avviare il trasferimento.

   ![Finestra Avanzamento caricamento in cui sono elencati i messaggi di log e viene visualizzato il trasferimento di file al server al 100%](assets/s_ncs_user_wizard_email_calc_attachement_01.png)

Il file è quindi disponibile sul server da allegare alle diverse consegne create da questo modello.

### Allegare un messaggio personalizzato {#attach-a-personalized-message}

L&#39;opzione **[!UICONTROL The file content is personalized and converted into PDF format at the time of delivery for each message]** consente di selezionare un file con campi di personalizzazione, ad esempio il cognome e il nome del destinatario.

![Documento del processore di Word contenente i campi di personalizzazione nome e cognome del destinatario per un allegato PDF](assets/s_ncs_user_wizard_email_calc_attachement_06.png)

Per questo tipo di allegato, attenersi ai seguenti passaggi di configurazione:

1. Select il file da caricare.
1. Se necessario, specifica l’etichetta.
1. Select **[!UICONTROL Upload file on the server]**, quindi fare clic su **[!UICONTROL Update on server]** per avviare il trasferimento.
1. Puoi visualizzare un’anteprima. A questo scopo, seleziona un destinatario.

   ![Finestra di dialogo di definizione dell&#39;allegato che visualizza l&#39;anteprima del PDF personalizzato per un destinatario selezionato dall&#39;elenco di anteprima](assets/s_ncs_user_wizard_email_calc_attachement_07.png)

1. Analizza la consegna e avviala.

   Ogni destinatario riceve un PDF personalizzato associato alla consegna.

   ![E-mail ricevuta con un allegato PDF personalizzato, aperto per mostrare il nome del destinatario nel saluto](assets/s_ncs_user_wizard_email_calc_attachement_08.png)



### Allegare un file calcolato {#attach-a-calculated-file}

Puoi calcolare il nome dell’allegato durante la preparazione della consegna. A tale scopo, selezionare l&#39;opzione **[!UICONTROL The file name is calculated during delivery analysis (it cannot depend on the recipient)]**.

>[!NOTE]
>
>Questa opzione viene utilizzata solo quando la consegna viene inviata da un processo esterno o da un flusso di lavoro.

1. Specificare l&#39;etichetta da applicare all&#39;allegato.
1. Specificare il percorso di accesso del file e il nome esatto nella finestra di definizione.

   >[!IMPORTANT]
   >
   >Il file deve essere presente sul server.

   ![Definizione dell&#39;allegato con uno script che calcola il percorso e il nome del file, inclusa la data, durante l&#39;analisi della consegna](assets/s_ncs_user_wizard_email_calc_attachement_04.png)

1. Analizza e avvia la consegna.

   Il calcolo del nome file può essere visualizzato nel registro di analisi.

   ![Registro di analisi della consegna con la riga che mostra il risultato del nome file allegato calcolato evidenziato](assets/s_ncs_user_wizard_email_calc_attachement_05.png)

### Allegare un file personalizzato {#attach-a-personalized-file}

Quando si seleziona l&#39;allegato, è possibile scegliere l&#39;opzione **[!UICONTROL The file name is calculated during delivery for each recipient (it can depend on the recipient)]**. Puoi quindi mappare i dati di personalizzazione del destinatario con il nome del file da inviare.

>[!NOTE]
>
>Questa opzione viene utilizzata solo quando la consegna viene inviata da un processo esterno o da un flusso di lavoro.

1. Specificare l&#39;etichetta da applicare all&#39;allegato.
1. Specificare il percorso di accesso del file e il nome esatto nella finestra di definizione. Se il nome del file è personalizzato, puoi utilizzare i campi di personalizzazione per i valori pertinenti.

   ![Definizione dell&#39;allegato che utilizza il cognome del destinatario nel percorso del file per scegliere un file diverso per ciascun destinatario](assets/s_ncs_user_wizard_email_calc_attachement_010.png)

   >[!IMPORTANT]
   >
   >Il file deve essere presente sul server.

1. Analizza e avvia la consegna.

   Nell’esempio seguente, il file allegato è stato scelto in base al suo nome definito utilizzando i campi di unione.

   ![Ricevuto messaggio di posta elettronica con un file allegato il cui nome è stato creato dal cognome del destinatario](assets/s_ncs_user_wizard_email_calc_attachement_011.png)

### Impostazioni degli allegati {#attachment-settings}

Per le prime due opzioni, è possibile scegliere **[!UICONTROL Upload file on the server]** selezionando l&#39;opzione appropriata. Il collegamento **[!UICONTROL Update the file on the server]** ti consente di iniziare a caricare.

![Scheda Generale della definizione dell&#39;allegato con il file di caricamento sul server selezionato e il collegamento Aggiorna sul server](assets/s_ncs_user_wizard_email01_137.png)

Un messaggio indica che il file è stato caricato sul server:

![La definizione dell&#39;allegato che mostra il file esiste già nel messaggio del server](assets/s_ncs_user_wizard_email01_1371.png)

Per la modifica del file, viene visualizzato un messaggio di avvertenza:

![La definizione dell&#39;allegato mostra l&#39;avviso che il file locale non è uguale a quello sul server](assets/s_ncs_user_wizard_email01_1372.png)

La scheda **[!UICONTROL Advanced]** consente di definire opzioni avanzate per i file allegati:

* Puoi definire le opzioni di filtro per evitare di inviare il file allegato a tutti i destinatari. L&#39;opzione **[!UICONTROL Enable filtering of recipients who will receive the attachment]** attiva un campo di input utilizzato per definire uno script di selezione dei destinatari, che deve essere immesso in JavaScript.
* Puoi scrivere nello script il nome del file per personalizzarlo.

  Inserisci il testo nella finestra e utilizza i campi di personalizzazione disponibili nell’elenco a discesa. Nell’esempio seguente, il nome del file viene personalizzato in modo da contenere la data odierna e il nome del destinatario.

  ![Scheda Avanzate con uno script che personalizza il nome del file allegato e l&#39;indirizzo e-mail con il nome risultante](assets/s_ncs_user_wizard_email_calc_attachement_09.png)
