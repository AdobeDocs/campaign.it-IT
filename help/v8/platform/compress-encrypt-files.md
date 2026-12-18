---
product: campaign
title: Comprimere e crittografare i file
description: Scopri come comprimere e crittografare i file esportati, nonché decomprimere e decrittografare i file importati nei flussi di lavoro di Campaign
feature: Data Management, Encryption
version: Campaign v8, Campaign Classic v7
audience: platform
content-type: reference
topic-tags: importing-and-exporting-data
exl-id: 4596638c-d75a-4e07-a2d8-5befcaad3430
TQID: 'https://experienceleague.adobe.com/mnkVYu3ibG6yFi1Zd5q1b1-CnzdheG8xvmM8q92-8vQ'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
  - id: a7760dfc-5c44-4d77-bb68-c50b1e265c93
    internal-label: Security and privacy
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
  - id: f5293531-9312-4099-bfa3-9e67df6a8750
    internal-label: Query Editor
  - id: efa38731-2723-4334-8d8b-a778af834835
    internal-label: Access management
  - id: d0dbac2b-cbd2-42b3-956e-60af02966728
    internal-label: Encryption
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1281'
ht-degree: 7%
---

# Comprimere e crittografare i file {#compress-and-encrypt-files}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come comprimere o crittografare i file prima dell&#39;esportazione e decomprimerli o decrittografarli prima dell&#39;importazione, in modo da poter esportare i dati in un server SFTP in un file crittografato e importare i dati crittografati in un sistema esterno.

>[!ENDSHADEBOX]

Adobe Campaign consente di esportare file compressi o crittografati e di importare file compressi o crittografati. Al file viene applicata una post-elaborazione al momento dell’esportazione oppure una pre-elaborazione prima del caricamento.

## Prerequisiti {#prerequisites}

Per comprimere, decomprimere, crittografare o decrittografare i file:

1. Utilizza il [Pannello di controllo Campaign](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/gpg-keys-management.html?lang=it){target="_blank"} per gestire le chiavi GPG:

   * Per **crittografare** i dati esportati, installa una coppia di chiavi GPG per l&#39;istanza. [Ulteriori informazioni](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/gpg-keys-management.html?lang=it#encrypting-data){target="_blank"}
   * Per **decrittografare** dati importati, generare una coppia di chiavi pubblica/privata. [Ulteriori informazioni](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/gpg-keys-management.html?lang=it#decrypting-data){target="_blank"}

   >[!NOTE]
   >
   >Il Pannello di controllo Campaign è accessibile solo agli utenti amministratori. I passaggi per concedere a un utente l’accesso come amministratore sono descritti in[questa pagina](https://experienceleague.adobe.com/docs/control-panel/using/discover-control-panel/managing-permissions.html?lang=it#discover-control-panel){target="_blank"}. [Ulteriori informazioni sul Pannello di controllo Campaign](https://experienceleague.adobe.com/docs/control-panel/using/discover-control-panel/key-features.html?lang=it){target="_blank"}.

1. Contatta l&#39;[Assistenza clienti Adobe](https://helpx.adobe.com/it/enterprise/admin-guide.html/enterprise/using/support-for-experience-cloud.ug.html){target="_blank"} per installare le utilità necessarie (ad esempio GPG o GZIP) sul server.

## Comprimere o crittografare un file prima dell’esportazione {#zipping-or-encrypting-a-file}

Adobe Campaign consente di esportare file compressi o crittografati. Quando definisci un&#39;esportazione tramite un&#39;attività **[!UICONTROL Data extraction (file)]**, puoi definire una post-elaborazione da comprimere o crittografare il file.

È quindi possibile utilizzare comandi o codice nella scheda **[!UICONTROL Script]** dell&#39;attività o in un&#39;attività **[!UICONTROL JavaScript code]**. Un esempio è presentato nel caso d’uso seguente.

**Argomenti correlati:**

* [Decomprimere o decrittografare un file prima dell’importazione](#unzipping-or-decrypting-a-file-before-processing)
* [Attività di estrazione dati (file)](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/action-activities/extraction-file.html?lang=it){target="_blank"}

### Caso d’uso: crittografare ed esportare dati utilizzando una chiave installata sul Pannello di controllo Campaign {#use-case-gpg-encrypt}

In questo caso d’uso, creeremo un flusso di lavoro per crittografare ed esportare i dati utilizzando una chiave installata sul Pannello di controllo Campaign.

![](assets/how-to-video.png) [Guarda un video su questa funzione](#video-encrypt)

I passaggi per eseguire questo caso d’uso sono i seguenti:

1. Genera una coppia di chiavi GPG (pubblica/privata) utilizzando un’utility GPG, quindi installa la chiave pubblica sul Pannello di controllo Campaign. I passaggi dettagliati sono disponibili nella [documentazione del Pannello di controllo Campaign](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/gpg-keys-management.html?lang=it#encrypting-data).

1. In Campaign, crea un flusso di lavoro per esportare i dati e crittografarli utilizzando la chiave privata installata tramite il Pannello di controllo Campaign. A tal fine, verrà creato un flusso di lavoro come segue:

   ![](assets/gpg-workflow-encrypt.png)

   * Attività **[!UICONTROL Query]**: in questo esempio, si desidera eseguire una query per eseguire il targeting dei dati del database che si desidera esportare.
   * Attività **[!UICONTROL Data extraction (file)]**: estrae i dati in un file.
   * Attività **[!UICONTROL JavaScript code]**: crittografa i dati da estrarre.
   * Attività **[!UICONTROL File transfer]**: invia i dati a un&#39;origine esterna (in questo esempio, un server SFTP).

1. Configurare l&#39;attività **[!UICONTROL Query]** in modo che esegua il targeting dei dati desiderati dal database. Consulta la [documentazione di Campaign v8](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/targeting-activities/query.html?lang=it){target="_blank"}.

1. Apri l&#39;attività **[!UICONTROL Data extraction (file)]** e configurala in base alle tue esigenze. I concetti globali su come configurare l&#39;attività sono disponibili nella [documentazione di Campaign v8](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/action-activities/extraction-file.html?lang=it){target="_blank"}.

   ![](assets/gpg-data-extraction.png)

1. Apri l&#39;attività **[!UICONTROL JavaScript code]**, quindi copia e incolla il comando seguente per crittografare i dati da estrarre.

   >[!IMPORTANT]
   >
   >Assicurarsi di sostituire il valore **impronta digitale** dal comando con l&#39;impronta digitale della chiave pubblica installata nel Pannello di controllo Campaign.

   ```
   var cmd='gpg ';
   cmd += ' --trust-model always';
   cmd += ' --batch --yes';
   cmd += ' --recipient fingerprint';
   cmd += ' --encrypt --output ' + vars.filename + '.gpg ' + vars.filename;
   execCommand(cmd,true);
   vars.filename=vars.filename + '.gpg'
   ```

   ![](assets/gpg-script.png)

1. Apri l&#39;attività **[!UICONTROL File transfer]**, quindi specifica il server SFTP a cui inviare il file. I concetti globali su come configurare l&#39;attività sono disponibili nella [documentazione di Campaign v8](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/event-activities/file-transfer.html?lang=it){target="_blank"}.

   ![](assets/gpg-file-transfer.png)

1. Ora puoi eseguire il flusso di lavoro. Una volta eseguita, la destinazione dati dalla query verrà esportata sul server SFTP in un file .gpg crittografato.

### Video tutorial {#video-encrypt}

Questo video mostra come utilizzare una chiave GPG per crittografare i dati.

>[!VIDEO](https://video.tv.adobe.com/v/41162?captions=ita&quality=12)

## Decomprimere o decrittografare un file prima dell’importazione {#unzipping-or-decrypting-a-file-before-processing}

Adobe Campaign consente di importare file compressi o crittografati. Prima di poter essere letti in un&#39;attività [Caricamento dati (file)](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/action-activities/data-loading-file.html?lang=it){target="_blank"}), puoi definire una pre-elaborazione per decomprimere o decrittografare il file.

>[!IMPORTANT]
>
>Non è possibile decomprimere file compressi di dimensioni superiori a 4 Gb.

Puoi quindi utilizzare i comandi di pre-elaborazione desiderati nei flussi di lavoro:

1. Aggiungi e configura un&#39;attività **[!UICONTROL File transfer]** nel flusso di lavoro.
1. Aggiungi un&#39;attività **[!UICONTROL Data loading (file)]** e definisci il formato del file.
1. Seleziona l’opzione **[!UICONTROL Pre-process the file]**.
1. Select il comando di pre-elaborazione che desideri applicare.
1. Aggiungi altre attività per gestire i dati provenienti dal file.
1. Salva ed esegui il flusso di lavoro.

Un esempio è presentato nel caso d’uso seguente.

**Argomenti correlati:**

* [Attività caricamento dati (file)](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/action-activities/data-loading-file.html?lang=it){target="_blank"}.
* [Comprimere o crittografare un file prima dell’esportazione](#zipping-or-encrypting-a-file)

### Caso d’uso: importare dati crittografati utilizzando una chiave generata dal Pannello di controllo Campaign {#use-case-gpg-decrypt}

In questo caso d’uso, creeremo un flusso di lavoro per importare dati che sono stati crittografati in un sistema esterno, utilizzando una chiave generata nel Pannello di controllo Campaign.

![](assets/how-to-video.png) [Guarda un video su questa funzione](#video-decrypt)

I passaggi per eseguire questo caso d’uso sono i seguenti:

1. Utilizza il Pannello di controllo Campaign per generare una coppia di chiavi (pubblica/privata). I passaggi dettagliati sono disponibili nella [documentazione del Pannello di controllo Campaign](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/gpg-keys-management.html?lang=it#decrypting-data).

   * La chiave pubblica verrà condivisa con il sistema esterno, che la utilizzerà per crittografare i dati da inviare a Campaign.
   * Campaign utilizzerà la chiave privata per decrittografare i dati crittografati in arrivo.

   ![](assets/gpg_generate.png)

1. Nel Pannello di controllo Campaign esterno, utilizza la chiave pubblica scaricata dal sistema per crittografare i dati da importare in Campaign.

1. In Campaign, crea un flusso di lavoro per importare i dati crittografati e decrittografarli utilizzando la chiave privata installata tramite il Pannello di controllo Campaign. A tal fine, verrà creato un flusso di lavoro come segue:

   ![](assets/gpg_import_workflow.png)

   * Attività **[!UICONTROL File transfer]**: trasferisce il file da un&#39;origine esterna a Campaign. In questo esempio, vogliamo trasferire il file da un server SFTP.
   * Attività **[!UICONTROL Data loading (file)]**: carica i dati dal file nel database e li decrittografa utilizzando la chiave privata generata nel Pannello di controllo Campaign.

1. Aprire l&#39;attività **[!UICONTROL File transfer]**, quindi specificare l&#39;account esterno da cui si desidera importare il file .gpg crittografato.

   ![](assets/gpg_key_transfer.png)

   I concetti globali su come configurare l&#39;attività sono disponibili nella [documentazione di Campaign v8](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/event-activities/file-transfer.html?lang=it){target="_blank"}.


1. Apri l&#39;attività **[!UICONTROL Data loading (file)]**, quindi configurala in base alle tue esigenze. I concetti globali su come configurare l&#39;attività sono disponibili nella [documentazione di Campaign v8](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/action-activities/data-loading-file.html?lang=it){target="_blank"}.

   Aggiungi una fase di pre-elaborazione all’attività per decrittografare i dati in arrivo. A tale scopo, selezionare l&#39;opzione **[!UICONTROL Pre-process the file]**, quindi selezionare **[!UICONTROL Decrypt]** dall&#39;elenco a discesa **[!UICONTROL Command]**:

   ![](assets/gpg_load.png)

   >[!NOTE]
   >
   >Se sono necessarie modifiche ai comandi disponibili, puoi contattare l&#39;[Assistenza clienti Adobe](https://helpx.adobe.com/it/enterprise/admin-guide.html/enterprise/using/support-for-experience-cloud.ug.html) per modificare le impostazioni di preProcessCommand.

1. Fare clic su **[!UICONTROL OK]** per confermare la configurazione dell&#39;attività.

1. Ora puoi eseguire il flusso di lavoro. Una volta eseguita, puoi verificare nei registri del flusso di lavoro che la decrittografia è stata eseguita e che i dati del file sono stati importati.

   ![](assets/gpg_run.png)

### Video tutorial {#video-decrypt}

Questo video mostra come utilizzare una chiave GPG per decrittografare i dati.

>[!VIDEO](https://video.tv.adobe.com/v/41166?captions=ita&quality=12)
