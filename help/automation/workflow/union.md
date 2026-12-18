---
product: campaign
title: Unione
description: Ulteriori informazioni sull’attività del flusso di lavoro dell’Unione
feature: Workflows, Targeting Activity
version: Campaign v8, Campaign Classic v7
exl-id: 4109e198-bf9d-4dd2-92a1-16bbadbe30e8
TQID: 'https://experienceleague.adobe.com/-P-pc2ps970pfhgXZfv8atoVKGB-vS0B8vBdrR0DLZQ'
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
  - id: ff84ab2f-a7c2-4ced-a3c8-5113f4348d99
    internal-label: Targeting Activity
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '374'
ht-degree: 1%
---
# Unione{#union}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come combinare i risultati di più query con un&#39;attività Union, scegliere il metodo di riconciliazione Solo chiavi e limitare la dimensione della popolazione finale in modo da poter raggruppare i risultati in un&#39;unica destinazione.

>[!ENDSHADEBOX]

**[!UICONTROL Union]** raggruppa il risultato di diverse attività in entrata in un&#39;unica destinazione. Il target viene creato con tutti i risultati ricevuti: tutte le attività precedenti devono quindi essere completate affinché l&#39;unione possa essere eseguita.

![Attività unione con opzioni di riconciliazione, casella di controllo Limita le dimensioni della popolazione generata ed etichetta risultati](assets/s_user_segmentation_union.png)

>[!NOTE]
>
>Per ulteriori informazioni sulla configurazione e sull&#39;utilizzo dell&#39;attività **[!UICONTROL Union]**, vedere [Combinare più destinazioni (Unione)](targeting-workflows.md#combine-several-targets--union-).

## Esempio di unione {#union-example}

Nell’esempio seguente, i risultati di due query sono stati combinati per aggiornare l’elenco. Le due query eseguono il targeting dei destinatari. I risultati si basano quindi sulla stessa tabella.

1. Inserire un&#39;attività di tipo **[!UICONTROL Union]** subito dopo le due query e prima di un&#39;attività di tipo aggiornamento dell&#39;elenco, quindi aprirla.
1. È possibile immettere un&#39;etichetta.
1. Select il metodo di riconciliazione **[!UICONTROL Keys only]** poiché, in questo esempio, la popolazione risultante dalle query contiene dati coerenti.
1. Se hai aggiunto dati aggiuntivi per le query, puoi decidere di mantenere solo i dati condivisi.
1. Se si desidera limitare la dimensione della popolazione finale, selezionare l&#39;opzione **[!UICONTROL Limit size of generated population]**.

   Specifica questo numero finale immettendo il numero massimo di destinatari e selezionando la query la cui popolazione avrà la priorità.

1. Approva l&#39;attività **[!UICONTROL Union]**, quindi configura l&#39;attività [Aggiornamento elenco](list-update.md).
1. Avvia il flusso di lavoro. Viene visualizzato il numero di risultati e viene creato o aggiornato l’elenco definito nell’attività di aggiornamento elenco. Questo elenco contiene il set di destinatari per entrambe le query o, se applicabile, il numero definito al passaggio precedente.

   ![Flusso di lavoro in cui due query alimentano un&#39;attività di unione, che restituisce 5 risultati in un&#39;attività di aggiornamento elenco](assets/union_example.png)

## Parametri di input {#input-parameters}

* tableName
* schema

Ogni evento in entrata deve specificare una destinazione definita da questi parametri.

## Parametri di output {#output-parameters}

* tableName
* schema
* recCount

Questo insieme di tre valori identifica il target risultante dall&#39;unione. **[!UICONTROL tableName]** è il nome della tabella che registra gli identificatori di destinazione, **[!UICONTROL schema]** è lo schema della popolazione (in genere nms:recipient) e **[!UICONTROL recCount]** è il numero di elementi nella tabella.
