---
product: campaign
title: Caricare i contenuti della consegna
description: Caricamento del contenuto della consegna
feature: Workflows
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 08febcbc-1703-4d36-89e1-32c903618084
TQID: 'https://experienceleague.adobe.com/iTopl-qZwqJdSMV-ZiJ3ymveNdCsAb8IR-SXQmt9VhI'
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
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '414'
ht-degree: 2%
---
# Caricare i contenuti della consegna{#loading-delivery-content}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come definire un account esterno, scaricare un file HTML da un server S3, FTP o SFTP e caricarlo con uno script di attività Delivery in modo da poter caricare facilmente questo contenuto nelle consegne Adobe Campaign.

>[!ENDSHADEBOX]

Se il contenuto della consegna è disponibile in un file HTML che si trova su server Amazon S3, FTP o SFTP, puoi facilmente caricarlo nelle consegne Adobe Campaign.

Per eseguire questa operazione:

1. Se non hai già definito una connessione tra Adobe Campaign e il server (S)FTP che ospita i file di contenuto, crea un nuovo account esterno S3, FTP o SFTP in **[!UICONTROL Administration]** > **[!UICONTROL Platform]** > **[!UICONTROL External Accounts]**. Specifica in questo account esterno l’indirizzo e le credenziali utilizzati per stabilire la connessione al server S3 o (S)FTP.

   Ecco un esempio di account esterno S3:

   ![Modulo di creazione account esterno con i campi Tipo AWS S3, Server, ID chiave di accesso AWS e chiave di accesso segreta compilati](assets/delivery_loadcontent_filetransfertexamples3.png)

1. Crea un nuovo flusso di lavoro, ad esempio da **[!UICONTROL Profiles and Targets]** > **[!UICONTROL Jobs]** > **[!UICONTROL Targeting workflows]**.
1. Aggiungi un&#39;attività **[!UICONTROL File transfer]** al flusso di lavoro e configurala specificando

   * Account esterno da utilizzare per la connessione al server S3 o (S)FTP.
   * Percorso del file sul server S3 o (S)FTP.

   ![Attività di trasferimento file impostata su Download file, utilizzando un account esterno e un percorso della cartella del server in un file HTML](assets/delivery_loadcontent_filetransfertexample.png)

1. Aggiungere un&#39;attività **[!UICONTROL Delivery]** e collegarla alla transizione in uscita dell&#39;attività **[!UICONTROL File transfer]**. Configura come segue:

   * Consegna: in base alle tue esigenze, può essere una consegna specifica già creata nel sistema o una nuova consegna basata su un modello esistente.
   * Destinatari: in questo esempio, si considera che il target sia specificato nella consegna stessa.
   * Contenuto: anche se il contenuto viene importato nell&#39;attività precedente, selezionare **[!UICONTROL Specified in the delivery]**. Poiché il contenuto viene importato direttamente da un file che si trova su un server remoto, non ha un identificatore quando viene elaborato dal flusso di lavoro e non può essere identificato come proveniente dall’evento in entrata.
   * Azione da eseguire: Select **[!UICONTROL Save]** per salvare la consegna e accedervi da **[!UICONTROL Campaign management]** > **[!UICONTROL Deliveries]** dopo l&#39;esecuzione del flusso di lavoro.

   ![Attività di consegna con una nuova consegna da un modello, contenuto specificato nella consegna e azione Salva](assets/delivery_loadcontent_activityexample.png)

1. Nella scheda **[!UICONTROL Script]** dell&#39;attività **[!UICONTROL Delivery]**, aggiungi il seguente comando per caricare il contenuto del file importato nella consegna:

   ```
   delivery.content.html.source=loadFile(vars.filename)
   ```

   ![Scheda Script dell&#39;attività Delivery con il comando delivery.content.html.source=loadFile(vars.filename)](assets/delivery_loadcontent_script.png)

1. Salva ed esegui il flusso di lavoro. Viene creata una nuova consegna con il contenuto caricato in **[!UICONTROL Campaign management]** > **[!UICONTROL Deliveries]**.

