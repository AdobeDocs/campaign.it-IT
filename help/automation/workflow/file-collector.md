---
product: campaign
title: Raccolta file
description: Ulteriori informazioni sull'attività del flusso di lavoro dell'agente di raccolta file
feature: Workflows, Data Management
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 614becf7-4cbf-40f9-a1b1-06efa054bfd9
TQID: 'https://experienceleague.adobe.com/7fxaGcRPnb0Q3FqBkIA4da9ksKnGDDZ4ALVTGdGsKq0'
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
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '599'
ht-degree: 0%
---
# Raccolta file{#file-collector}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come configurare l&#39;attività dell&#39;agente di raccolta file, gestire gli errori ed elaborare i file in sequenza in un loop in modo da poter monitorare l&#39;arrivo dei file in una directory e attivare una transizione per ogni file ricevuto.

>[!ENDSHADEBOX]

L&#39;**Agente di raccolta file** controlla l&#39;arrivo di uno o più file in una directory e attiva la relativa transizione per ogni file ricevuto. Per ogni evento, una variabile **[!UICONTROL filename]** contiene il nome completo del file ricevuto. I file raccolti vengono spostati in un’altra directory a scopo di archiviazione e per assicurarsi che vengano conteggiati una sola volta.

Per impostazione predefinita, l&#39;agente di raccolta file è un&#39;attività persistente che verifica la presenza di file nei momenti specificati dalla pianificazione.

I file devono trovarsi nel server in cui viene eseguito il modulo wfserver responsabile del flusso di lavoro. Se in una singola istanza vengono distribuiti più moduli wfserver, è necessario specificare l&#39;affinità delle attività che utilizzano questi file o l&#39;affinità complessiva del flusso di lavoro.

## Proprietà {#properties}

La prima scheda dell&#39;attività **[!UICONTROL File collector]** consente di selezionare la directory di origine e, se necessario, di filtrare i file raccolti. Le altre schede sono dettagliate in [E-mail in entrata](inbound-emails.md) (**[!UICONTROL Schedule]** e **[!UICONTROL Expiry]** schede).

![Scheda Directory dell&#39;agente di raccolta file con Directory, Filtro e Interrompi non appena un file è stato elaborato, opzioni](assets/file_collect_edit.png)

1. **Download dei file** in corso

   * **[!UICONTROL Directory]**

     Directory contenente i file da scaricare. Questa directory deve essere creata in precedenza sul server: se non esiste, verrà generato un errore.

   * **[!UICONTROL Filter]**

     Vengono considerati solo i file che corrispondono a questo filtro. Gli altri file nella directory vengono ignorati. Se il filtro è vuoto, vengono presi in considerazione tutti i file nella directory. Esempi di filtro: **&#42;.zip**, **import-&#42;.txt**.

   * **[!UICONTROL Stop as soon as a file has been processed]**

     Se questa opzione è abilitata, l’attività termina dopo la ricezione del primo file. Se nella directory sono presenti più file corrispondenti al filtro, ne verrà preso in considerazione solo uno. Questa opzione garantisce che venga inviato un solo evento. Il file preso in considerazione è il primo dell’elenco in ordine alfabetico.

     Per un&#39;attività non pianificata, se nella directory specificata non viene trovato alcun file corrispondente al filtro e se l&#39;opzione **[!UICONTROL Process file nonexistence]** non è abilitata, verrà generato un errore.

   * **[!UICONTROL Execution schedule]**

     Determina la frequenza del controllo della presenza di file tramite i parametri della scheda **[!UICONTROL Schedule]**.

1. **Gestione errori**

   Sono disponibili le due opzioni seguenti:

   * **[!UICONTROL Process file nonexistence]**

     Questa opzione avvia una transizione speciale ogni volta che nella directory specificata non viene trovato alcun file corrispondente al filtro.

     Se l’attività non è pianificata, questa transizione verrà attivata una sola volta.

   * **[!UICONTROL Processing errors]**

     Questa opzione consente di visualizzare una transizione speciale da attivare in caso di errore. In questo caso, il flusso di lavoro non passa allo stato di errore e continua l’esecuzione

     Gli errori presi in considerazione sono errori del file system (file non spostabile, directory non accessibile, ecc.).

     Questa opzione non elabora gli errori relativi alla configurazione dell’attività, ovvero valori non validi.

1. **Cronologia**

   Fai riferimento al passaggio **[!UICONTROL File historization]** qui: [Download web](web-download.md).

Impossibile determinare l&#39;ordine di elaborazione dei file. Per elaborare un set di file in sequenza, utilizzare l&#39;opzione **[!UICONTROL Stop as soon as a file has been processed]** e creare un ciclo continuo. In questo caso, i file verranno elaborati in ordine alfabetico. L&#39;opzione **[!UICONTROL Process file nonexistence]** consente di completare l&#39;iterazione.

![Ciclo continuo del flusso di lavoro dall&#39;importazione all&#39;agente di raccolta file, con un&#39;attività di avviso nella transizione Nessun file](assets/file_collect_loop.png)

## Parametri di output {#output-parameters}

* nomefile: nome file completo. Questo è il nome del file dopo che è stato spostato nella directory di storicizzazione. Il percorso è quindi diverso, ma il nome è diverso anche se nella directory esiste già un altro file con lo stesso nome. L’estensione viene mantenuta.
