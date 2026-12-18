---
product: campaign
title: Utilizzare gli aggregati
description: Scopri come utilizzare gli aggregati
feature: Workflows
version: Campaign v8, Campaign Classic v7
exl-id: 7522f449-341e-4aef-8c1e-c49e13809c08
TQID: 'https://experienceleague.adobe.com/9ho0yPBr-YfejB9MfSSLcSFlbbUhw8vOhEKev3-NAxg'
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
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '721'
ht-degree: 2%
---
# Utilizzare gli aggregati{#using-aggregates}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come calcolare l&#39;ultima data di creazione nota con un aggregato, collegarlo a ogni destinatario e filtrare con un&#39;attività divisa in modo da identificare automaticamente gli ultimi destinatari aggiunti al database.

>[!ENDSHADEBOX]

Questo caso d’uso descrive come identificare automaticamente gli ultimi destinatari aggiunti al database.

Utilizzando il processo seguente, la data di creazione dei destinatari nel database viene confrontata con l’ultima data nota in cui un destinatario è stato creato utilizzando un aggregato. Verranno selezionati anche tutti i destinatari creati nello stesso giorno.

Per eseguire un filtro di tipo **Data di creazione = max (Data di creazione)** sui destinatari, è necessario eseguire un flusso di lavoro per eseguire la procedura seguente:

1. Recuperare i destinatari del database utilizzando una query di base. Per ulteriori informazioni su questo passaggio, fare riferimento a [Creazione di una query](query.md#creating-a-query).
1. Calcola l&#39;ultima data nota di creazione di un destinatario utilizzando il risultato generato dalla funzione di aggregazione **max (Data di creazione)**.
1. Il collegamento di ciascun destinatario alla funzione di aggregazione restituisce lo stesso schema.
1. Filtra i destinatari utilizzando l’aggregato tramite lo schema modificato.

![Flusso di lavoro: i destinatari e le query DateMax generano un&#39;attività Modifica schema, quindi un&#39;attività Dividi e Fine.](assets/datamanagement_usecase_1.png)

## Passaggio 1: calcolo del risultato aggregato {#step-1--calculating-the-aggregate-result}

1. Creare una query. In questo caso, l’obiettivo è calcolare l’ultima data di creazione nota di tutti i destinatari nel database. La query non contiene pertanto un filtro.
1. Seleziona **[!UICONTROL Add data]**.
1. Nelle finestre aperte, selezionare **[!UICONTROL Data linked to the filtering dimension]** e quindi **[!UICONTROL Filtering dimension data]**.
1. Nella finestra **[!UICONTROL Data to add]**, aggiungi una colonna che calcola il valore massimo per il campo **Data creazione** nella tabella dei destinatari. Puoi utilizzare l&#39;editor espressioni o immettere **max(@created)** direttamente in un campo della colonna **[!UICONTROL Expression]**. Quindi fare clic sul pulsante **[!UICONTROL Finish]**.

   ![Dati da aggiungere alla finestra con la colonna di output Max(data di creazione) nella colonna Espressione e il pulsante Fine.](assets/datamanagement_usecase_2.png)

1. Fai clic su **[!UICONTROL Edit additional data]**, quindi su **[!UICONTROL Advanced parameters...]**. Seleziona l’opzione **[!UICONTROL Disable automatic adding of the primary keys of the targeting dimension]**.

   Questa opzione garantisce che tutti i destinatari non vengano visualizzati come risultato e che i dati aggiunti esplicitamente non vengano conservati. In questo caso, si riferisce all’ultima data di creazione di un destinatario.

   Lascia selezionata l’opzione **[!UICONTROL Remove duplicate rows (DISTINCT)]**.

## Passaggio 2: collegamento dei destinatari e del risultato della funzione di aggregazione {#step-2--linking-the-recipients-and-the-aggregation-function-result}

Per collegare la query che tratta i destinatari alla query che esegue il calcolo della funzione di aggregazione, è necessario utilizzare un’attività di modifica dello schema.

1. Definisci la query per i destinatari come set principale.
1. Nella scheda **[!UICONTROL Links]**, aggiungere un nuovo collegamento e immettere le informazioni nella finestra che si apre come segue:

   * Seleziona lo schema temporaneo relativo all’aggregato. I dati per questo schema verranno aggiunti ai membri del set principale.
   * Selezionare **[!UICONTROL Use a simple join]** per collegare il risultato aggregato a ogni destinatario del set principale.
   * Infine, specificare che il collegamento è un **[!UICONTROL Type 11 simple link]**.

   ![Definizione collegamento con schema temporaneo DateMax, Usa un join semplice e il collegamento semplice Tipo 11 selezionato.](assets/datamanagement_usecase_3.png)

Il risultato dell&#39;aggregazione è quindi collegato a ciascun destinatario.

## Passaggio 3: filtrare i destinatari utilizzando l’aggregato. {#step-3--filtering-recipients-using-the-aggregate-}

Una volta stabilito il collegamento, il risultato aggregato e i destinatari fanno parte dello stesso schema temporaneo. È quindi possibile creare un filtro sullo schema per confrontare la data di creazione dei destinatari e l’ultima data di creazione nota, rappresentata dalla funzione di aggregazione. Questo filtro viene eseguito utilizzando un’attività divisa.

1. Nella scheda **[!UICONTROL General]**, seleziona **Destinatari** come dimensione di targeting e **Modifica schema** come dimensione di filtro (per filtrare l&#39;attività dello schema di transizione in entrata).
1. Nella scheda **[!UICONTROL subsets]**, seleziona **[!UICONTROL Add a filtering condition on the inbound population]** e fai clic su **[!UICONTROL Edit...]**.
1. Utilizzando l’editor di espressioni, aggiungi un criterio di uguaglianza tra la data di creazione dei destinatari e la data di creazione calcolata dall’aggregato.

   I campi del tipo di data nel database vengono generalmente salvati in millisecondi. Devi quindi estenderli per l’intero giorno per evitare di recuperare i destinatari creati solo nello stesso millisecondo.

   A questo scopo, utilizza la funzione **ToDate**, disponibile nell&#39;editor espressioni, che converte date e ore in date semplici.

   Le espressioni da utilizzare per i criteri sono pertanto le seguenti:

   * **[!UICONTROL Expression]**: `toDate([target/@created])`.
   * **[!UICONTROL Value]**: `toDate([datemax/expr####])`, dove expr#### fa riferimento all&#39;aggregato specificato nella query della funzione di aggregazione.

   ![Filtro elemento di destinazione: destinazione ToDate/@created uguale a DateOnly(Max(data di creazione)).](assets/datamanagement_usecase_4.png)

Il risultato dell’attività divisa si riferisce quindi ai destinatari creati lo stesso giorno dell’ultima data di creazione nota.

Per arricchire il flusso di lavoro, puoi quindi aggiungere altre attività, ad esempio un aggiornamento dell’elenco o una consegna.
