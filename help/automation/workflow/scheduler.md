---
product: campaign
title: Modulo di pianificazione
description: Ulteriori informazioni sull’attività del flusso di lavoro Scheduler
feature: Workflows
role: User
version: Campaign v8, Campaign Classic v7
exl-id: ed70d2d3-251e-4ee8-84d4-73ad03e8dd35
TQID: 'https://experienceleague.adobe.com/QFp1owJ-ko4nfjjyAyc0pBWsWpMzSmjULhLziXQzWR0'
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
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '509'
ht-degree: 6%
---
# Modulo di pianificazione {#scheduler}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come applicare le best practice per la pianificazione, ad esempio limitare la frequenza per evitare un peggioramento delle prestazioni del sistema e una congestione del database, e configurare la frequenza di attivazione e il periodo di validità dell&#39;attività di pianificazione.

>[!ENDSHADEBOX]

L&#39;**Utilità di pianificazione** è un&#39;attività persistente che attiva la relativa transizione nei momenti specificati dalla pianificazione.

Dovresti considerare l’attività **[!UICONTROL Scheduler]** come un inizio pianificato. Le regole di posizionamento dell’attività all’interno del grafico sono le stesse dell’attività **[!UICONTROL Start]**. Questa attività non deve avere una transizione in entrata.

## Best practice {#best-practices}

**Riavvia il flusso di lavoro dopo aver modificato la tempistica del modulo di pianificazione**. Quando si modifica l&#39;ora pianificata dell&#39;attività **[!UICONTROL Scheduler]**, è importante riavviare il flusso di lavoro. In questo modo il flusso di lavoro viene eseguito agli orari aggiornati. Senza il riavvio, il flusso di lavoro continuerà a essere eseguito in base alla pianificazione precedente.

**Limita la frequenza dell&#39;utilità di pianificazione** - Evitare di pianificare l&#39;esecuzione dei flussi di lavoro con una frequenza maggiore di ogni 15 minuti. Eseguirli più spesso può compromettere le prestazioni del sistema e causare una congestione del database.

**Utilizza un modulo di pianificazione per ramo** - Ogni ramo del flusso di lavoro deve avere una sola attività **[!UICONTROL Scheduler]**. Per ulteriori informazioni sulle best practice per l&#39;utilizzo delle attività nei flussi di lavoro, fare riferimento alla [pagina sulle best practice per i flussi di lavoro](workflow-best-practices.md#using-activities).

**Impedisci esecuzioni simultanee del flusso di lavoro** - Se un flusso di lavoro viene attivato da un modulo di pianificazione, tenere presente che è possibile eseguire più istanze del flusso di lavoro contemporaneamente. Ad esempio, se una pianificazione attiva il flusso di lavoro ogni ora, ma l’esecuzione del flusso di lavoro richiede più di un’ora, potresti ritrovarti con esecuzioni sovrapposte.Per evitare questo problema, puoi impostare dei controlli per evitare più esecuzioni simultanee. [Scopri come impedire l&#39;esecuzione simultanea di più flussi di lavoro](monitor-workflow-execution.md#preventing-simultaneous-multiple-executions).

**Account per transizioni ritardate** - Le transizioni attivate dal modulo di pianificazione potrebbero essere ritardate se il flusso di lavoro esegue attività con tempi di esecuzione lunghi (come le importazioni) o se il modulo wfserver è stato temporaneamente interrotto. Per ovviare a questo problema, limitare i tempi di attivazione del modulo di pianificazione in modo che i task vengano eseguiti entro un intervallo di tempo definito.

## Configurazione dell’attività Scheduler {#configuring-scheduler-activity}

Il modulo di pianificazione definisce la pianificazione di attivazione della transizione. Per configurarlo, fare doppio clic sull&#39;oggetto grafico, quindi fare clic su **[!UICONTROL Change...]**

![Finestra di dialogo dell&#39;attività di pianificazione con il pulsante Cambia utilizzato per definire la frequenza di esecuzione](assets/s_user_segmentation_scheduler.png)

Una procedura guidata consente di definire la frequenza e il periodo di validità dell’attività. I passaggi di configurazione sono i seguenti:

1. Selezionare la frequenza di attivazione e fare clic su **[!UICONTROL Next]**.

   ![Pianificazione modifica guidata, Seleziona tipo di frequenza: Più volte al giorno, Giornaliero, Settimanale, Mensile, Una volta](assets/s_user_segmentation_scheduler2.png)

1. Assegna ore e giorni di attivazione. I parametri per questo passaggio dipendono dalla frequenza selezionata nel passaggio precedente. Se scegli di avviare l’attività più volte al giorno, le opzioni di configurazione saranno le seguenti:

   ![Procedura guidata di modifica pianificata, molte volte al giorno: selezione ore nelle ore selezionate e selezione giorno nei giorni feriali](assets/s_user_segmentation_scheduler3.png)

1. Definisci il periodo di validità della pianificazione o specifica quante volte verrà eseguita.

   ![Pianificazione modifica guidata, periodo di validità: validità permanente, date di inizio e fine validità o numero massimo di iterazioni](assets/s_user_segmentation_scheduler4.png)

1. Controllare la configurazione e fare clic su **[!UICONTROL Finish]** per salvare.

   ![Procedura guidata di modifica della pianificazione, Riepilogo: descrizione della pianificazione ed elenco degli orari di avvio successivi, con pulsante Fine](assets/s_user_segmentation_scheduler5.png)
