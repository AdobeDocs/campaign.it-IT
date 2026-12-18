---
product: campaign
title: Impostare un’importazione ricorrente
description: Scopri come configurare un modello di flusso di lavoro per le importazioni ricorrenti.
feature: Workflows, Data Management
role: User, Developer
version: Campaign v8, Campaign Classic v7
exl-id: 13f0091b-b62c-47df-9658-6631ba1cf03a
TQID: 'https://experienceleague.adobe.com/vIpmjGcrExOXwjT5E81kTdPKSzs79XZumZDKU-hWqSI'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1219'
ht-degree: 0%
---
# Impostare un flusso di lavoro di importazione ricorrente {#setting-up-a-recurring-import}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come impostare un modello di flusso di lavoro con attività di caricamento, arricchimento, suddivisione, deduplicazione e aggiornamento dei dati in modo da poter importare regolarmente file con la stessa struttura.

>[!ENDSHADEBOX]

L’utilizzo di un modello di flusso di lavoro è una best practice se devi importare regolarmente file con la stessa struttura.

Questo esempio mostra come preimpostare un flusso di lavoro che può essere riutilizzato per importare nel database Adobe Campaign i profili provenienti da un sistema di gestione delle relazioni con i clienti. Per ulteriori informazioni su tutte le possibili impostazioni per ogni attività, consulta questa [sezione](activities.md).

1. Crea un nuovo modello di workflow da **[!UICONTROL Resources > Templates > Workflow templates]**.
1. Aggiungi le seguenti attività:

   * **[!UICONTROL Data loading (file)]**: definire la struttura prevista del file contenente i dati da importare.
   * **[!UICONTROL Enrichment]**: riconciliare i dati importati con i dati del database.
   * **[!UICONTROL Split]**: creare filtri per elaborare i record in modo diverso a seconda che siano stati riconciliati o meno.
   * **[!UICONTROL Deduplication]**: deduplicare i dati dal file in ingresso prima che vengano inseriti nel database.
   * **[!UICONTROL Update data]**: aggiornare il database con i profili importati.

   ![Flusso di lavoro del modello di importazione: caricamento dati (file), arricchimento, suddivisione, deduplicazione, due attività di aggiornamento dati e fine.](assets/import_template_example0.png)

1. Configurare l&#39;attività **[!UICONTROL Data Loading (file)]**:

   * Definisci la struttura prevista caricando un file di esempio. Il file di esempio deve contenere solo poche righe, ma tutte le colonne necessarie per l’importazione. Controlla e modifica il formato del file per assicurarti che il tipo di ciascuna colonna sia impostato correttamente: testo, data, numero intero, ecc. Ad esempio:

     ```
     lastname;firstname;birthdate;email;crmID
     Smith;Hayden;23/05/1989;hayden.smith@mailtest.com;123456
     ```

   * Nella sezione **[!UICONTROL Name of the file to load]**, selezionare **[!UICONTROL Upload a file from the local machine]** e lasciare vuoto il campo. Ogni volta che viene creato un nuovo flusso di lavoro da questo modello, è possibile specificare il file desiderato, purché corrisponda alla struttura definita.

     Puoi utilizzare una qualsiasi delle opzioni, ma devi modificare il modello di conseguenza. Ad esempio, se selezioni **[!UICONTROL Specified in the transition]**, puoi aggiungere un&#39;attività **[!UICONTROL File Transfer]** prima di recuperare il file da importare da un server FTP/SFTP. Con la connessione S3 o SFTP, puoi anche importare i dati dei segmenti in Adobe Campaign con Adobe Real-time Customer Data Platform. Per ulteriori informazioni, consulta [Documentazione di Adobe Experience Platform](https://experienceleague.adobe.com/docs/experience-platform/destinations/catalog/email-marketing/adobe-campaign.html?lang=it){target="_blank"}.

     ![Attività di caricamento dati (file) con un&#39;anteprima del file di esempio e caricamento di un file dal computer locale selezionato.](assets/import_template_example1.png)

1. Configurare l&#39;attività **[!UICONTROL Enrichment]**. Lo scopo di questa attività in questo contesto è identificare i dati in arrivo.

   * Nella scheda **[!UICONTROL Enrichment]**, seleziona **[!UICONTROL Add data]** e definisci un collegamento tra i dati importati e la dimensione di targeting dei destinatari. In questo esempio, per creare la condizione di unione viene utilizzato il campo personalizzato **ID CRM**. Utilizzare il campo o la combinazione di campi necessari per identificare record univoci.
   * Nella scheda **[!UICONTROL Reconciliation]**, lasciare deselezionata l&#39;opzione **[!UICONTROL Identify the document from the working data]**.

   ![Attività di arricchimento con la schermata di definizione del collegamento: collegamento la cui destinazione potrebbe non esistere, schema Destinatari (nms).](assets/import_template_example2.png)

1. Configurare l&#39;attività **[!UICONTROL Split]** per recuperare i destinatari riconciliati in una transizione e i destinatari che non è stato possibile riconciliare ma che dispongono di un numero sufficiente di dati in una seconda transizione.

   La transizione con i destinatari riconciliati può quindi essere utilizzata per aggiornare il database. La transizione con destinatari sconosciuti può quindi essere utilizzata per creare nuove voci di destinatari nel database, se nel file è disponibile un set minimo di informazioni.

   I destinatari che non possono essere riconciliati e che non dispongono di un numero sufficiente di dati vengono selezionati in una transizione in uscita complementare e possono essere esportati in un file separato o semplicemente ignorati.

   * Nella scheda **[!UICONTROL General]** dell&#39;attività, selezionare **[!UICONTROL Use the additional data only]** come impostazione di filtro e assicurarsi che **[!UICONTROL Targeting dimension]** sia impostato automaticamente su **[!UICONTROL Enrichment]**.

     Selezionare l&#39;opzione **[!UICONTROL Generate complement]** per verificare se non è possibile inserire un record nel database. Se necessario, puoi applicare ulteriori elaborazioni ai dati complementari: esportazione di file, aggiornamento di elenchi, ecc.

   * Nel primo sottoinsieme della scheda **[!UICONTROL Subsets]**, aggiungere una condizione di filtro al gruppo in ingresso per selezionare solo i record per i quali la chiave primaria del destinatario non è uguale a 0. In questo modo, i dati del file riconciliati con i destinatari del database vengono selezionati in tale sottoinsieme.

     ![Dividere la chiave primaria del sottoinsieme non uguale a 0 con il filtro Query: chiave primaria dei destinatari non uguale a 0.](assets/import_template_example3.png)

   * Aggiungere un secondo sottoinsieme per selezionare record non riconciliati con un numero di dati sufficiente per essere inseriti nel database. Ad esempio: indirizzo e-mail, nome e cognome.

     I sottoinsiemi vengono elaborati in base al relativo ordine di creazione, il che significa che quando viene elaborato questo secondo sottoinsieme, tutti i record già presenti nel database vengono già selezionati nel primo sottoinsieme.

     ![Suddividere il subset con un numero di dati sufficiente per inserire un filtro per e-mail, nome e cognome non vuoti.](assets/import_template_example3_2.png)

   * Tutti i record non selezionati nei primi due sottoinsiemi vengono selezionati in **[!UICONTROL Complement]**.

1. Configurare l&#39;attività **[!UICONTROL Update data]** che si trova dopo la prima transizione in uscita dell&#39;attività **[!UICONTROL Split]** configurata in precedenza.

   * Selezionare **[!UICONTROL Update]** come **[!UICONTROL Operation type]** poiché la transizione in entrata contiene solo i destinatari già presenti nel database.
   * Nella sezione **[!UICONTROL Record identification]** selezionare **[!UICONTROL Using reconciliation keys]** e definire una chiave tra la dimensione di targeting e il collegamento creato in **[!UICONTROL Enrichment]**. In questo esempio viene utilizzato il campo personalizzato **ID CRM**.
   * Nella sezione **[!UICONTROL Fields to update]**, indica i campi della dimensione destinatari da aggiornare con il valore della colonna corrispondente del file. Se i nomi delle colonne dei file sono identici o quasi identici ai nomi dei campi dimensione dei destinatari, puoi utilizzare il pulsante bacchetta magica per far corrispondere automaticamente i diversi campi.

     ![Aggiorna i dati con l&#39;operazione di aggiornamento, la chiave di riconciliazione @crmid sui destinatari e le colonne di file mappate ai campi.](assets/import_template_example6.png)

1. Configura l&#39;attività **[!UICONTROL Deduplication]** che si trova dopo la transizione contenente i destinatari non riconciliati:

   * Selezionare **[!UICONTROL Edit configuration]** e impostare la dimensione di targeting sullo schema temporaneo generato dall&#39;attività **[!UICONTROL Enrichment]** del flusso di lavoro.

     ![Schermata della dimensione di destinazione della deduplicazione con lo schema temporaneo selezionato e lo schema di arricchimento scelto.](assets/import_template_example4.png)

   * In questo esempio, il campo e-mail viene utilizzato per trovare profili univoci. Puoi utilizzare qualsiasi campo che sei sicuro di avere compilato e che fa parte di una combinazione univoca.
   * Nella schermata **[!UICONTROL Deduplication method]**, selezionare **[!UICONTROL Advanced parameters]** e selezionare l&#39;opzione **[!UICONTROL Disable automatic filtering of 0 ID records]** per assicurarsi che i record con una chiave primaria uguale a 0 (che dovrebbe essere tutti i record di questa transizione) non siano esclusi.

   ![Attività di deduplicazione configurata per la deduplicazione nel campo e-mail con il metodo Scegli per me.](assets/import_template_example7.png)

1. Configurare l&#39;attività **[!UICONTROL Update data]** che si trova dopo l&#39;attività **[!UICONTROL Deduplication]** configurata in precedenza.

   * Selezionare **[!UICONTROL Insert]** come **[!UICONTROL Operation type]** poiché la transizione in entrata contiene solo destinatari non presenti nel database.
   * Nella sezione **[!UICONTROL Record identification]**, selezionare **[!UICONTROL Directly using the targeting dimension]** e scegliere la dimensione **[!UICONTROL Recipients]**.
   * Nella sezione **[!UICONTROL Fields to update]**, indica i campi della dimensione destinatari da aggiornare con il valore della colonna corrispondente del file. Se i nomi delle colonne dei file sono identici o quasi identici ai nomi dei campi dimensione dei destinatari, puoi utilizzare il pulsante bacchetta magica per far corrispondere automaticamente i diversi campi.

     ![Aggiorna i dati 2 con l&#39;operazione di inserimento, con la dimensione di targeting Destinatari e colonne di file mappate ai campi dei destinatari.](assets/import_template_example8.png)

1. Dopo la terza transizione dell&#39;attività **[!UICONTROL Split]**, aggiungere un&#39;attività **[!UICONTROL Data extraction (file)]** e un&#39;attività **[!UICONTROL File transfer]** per tenere traccia dei dati non inseriti nel database. Configura queste attività per esportare la colonna necessaria e trasferire il file su un server FTP o SFTP dove puoi recuperarlo.
1. Aggiungi un&#39;attività **[!UICONTROL End]** e salva il modello di flusso di lavoro.

Ora è possibile utilizzare il modello, disponibile per ogni nuovo flusso di lavoro. È sufficiente quindi specificare il file contenente i dati da importare nell&#39;attività **[!UICONTROL Data loading (file)]**.

![Flusso di lavoro di importazione eseguito che mostra i conteggi dei record per ogni transizione, inclusa la transizione del complemento alla fine.](assets/import_template_example9.png)
