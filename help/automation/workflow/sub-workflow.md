---
product: campaign
title: Flusso di lavoro secondario
description: Ulteriori informazioni sull’attività del flusso di lavoro secondario
feature: Workflows
version: Campaign v8, Campaign Classic v7
exl-id: c530fb4e-d21e-4059-88e1-77a8d33a7832
TQID: 'https://experienceleague.adobe.com/XS5rd13a3naqU6284JA3zTwHzZuNx1Efql-C-Ud-oV8'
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
source-wordcount: '546'
ht-degree: 1%
---
# Flusso di lavoro secondario{#sub-workflow}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come creare un flusso di lavoro secondario con le attività Salta, chiamarlo da un flusso di lavoro principale e rivederne il funzionamento una volta eseguito, in modo da poter utilizzare flussi di lavoro complessi durante l&#39;utilizzo di un&#39;interfaccia semplificata.

>[!ENDSHADEBOX]

L&#39;attività **[!UICONTROL Sub-workflow]** consente di attivare l&#39;esecuzione di un altro flusso di lavoro e di recuperare il risultato. Questa attività ti consente di utilizzare flussi di lavoro complessi utilizzando un’interfaccia semplificata.

È possibile chiamare più flussi di lavoro secondari in un unico flusso di lavoro. I workflow secondari vengono eseguiti in modo sincrono.

Nell’esempio seguente, un flusso di lavoro primario sta chiamando un flusso di lavoro secondario utilizzando i ponticelli. Per ulteriori informazioni sugli oggetti grafici di tipo Salto, vedere [Salto (punto iniziale e punto finale)](jump-start-point-and-end-point.md).

1. Crea un flusso di lavoro da utilizzare come flusso di lavoro secondario in un altro flusso di lavoro.
1. Inserire un&#39;attività **[!UICONTROL Jump (end point)]** con priorità 1 all&#39;inizio del flusso di lavoro. Se disponi di più salti di tipo &quot;end point&quot;, Adobe Campaign utilizzerà il salto &quot;end point&quot; con il numero più basso.
1. Inserire un&#39;attività **[!UICONTROL Jump (start point)]** con priorità 2 alla fine del flusso di lavoro. Se disponi di più salti di tipo &quot;punto iniziale&quot;, Adobe Campaign utilizzerà il salto &quot;punto iniziale&quot; con il numero più alto.

   ![Diagramma del flusso di lavoro secondario che inizia con Salta (punto finale) 1 e termina con Salta (punto iniziale) 2 intorno alle query e a un&#39;unione.](assets/subworkflow_jumps.png)

   >[!NOTE]
   >
   >Se l&#39;attività del flusso di lavoro secondario fa riferimento a un flusso di lavoro con diverse attività **[!UICONTROL Jump]**, il flusso di lavoro secondario viene eseguito tra il salto di tipo &quot;punto finale&quot; con il numero più basso e il salto di tipo &quot;punto iniziale&quot; con il numero più alto.
   >
   >Affinché il flusso di lavoro secondario possa essere eseguito correttamente, è necessario disporre di un solo salto di tipo &quot;punto finale&quot; con il numero più basso e di un solo salto di tipo &quot;punto iniziale&quot; con il numero più alto.

1. Completa e salva questo &quot;flusso di lavoro secondario&quot;.
1. Crea un flusso di lavoro principale.
1. Inserire un&#39;attività **[!UICONTROL Sub-workflow]** e aprirla.
1. Selezionare il flusso di lavoro da utilizzare dall&#39;elenco a discesa **[!UICONTROL Workflow template]**.

   ![Attività flusso di lavoro secondario con elenco a discesa Modello flusso di lavoro, flussi di lavoro disponibili, flusso di lavoro secondario (WKF55) selezionato.](assets/subworkflow_selection.png)

1. Puoi anche aggiungere uno script di configurazione per modificare il flusso di lavoro di riferimento.
1. Fai clic su **[!UICONTROL Ok]**. Verrà automaticamente creata una transizione in uscita con l&#39;etichetta dell&#39;attività **[!UICONTROL Jump (start point)]** dal flusso di lavoro selezionato.

   ![Flusso di lavoro primario con flusso di lavoro secondario di chiamata e transizione in uscita con etichetta Salta (punto iniziale) 2.](assets/subworkflow_outbound.png)

1. Esegui il flusso di lavoro.

Dopo l&#39;esecuzione, il flusso di lavoro chiamato come flusso di lavoro secondario rimane nello stato **[!UICONTROL Being edited]**, ovvero:

* Non è possibile fare clic con il pulsante destro del mouse sulle transizioni per visualizzare la destinazione.
* Impossibile visualizzare il conteggio delle popolazioni intermedie.
* I registri del flusso di lavoro secondario vengono visualizzati nel flusso di lavoro principale.

  ![Scheda Audit del flusso di lavoro principale che mostra i messaggi di registro del flusso di lavoro secondario per la query dei risultati.](assets/subworkflow_logs.png)

>[!NOTE]
>
>Se si verifica un errore nel flusso di lavoro secondario, il flusso di lavoro principale viene sospeso e viene creata una copia del flusso di lavoro secondario.

## Parametri di input (facoltativi) {#input-parameters--optional-}

* tableName
* schema

Ogni evento in entrata deve specificare una destinazione definita da questi parametri.

## Parametri di output {#output-parameters}

* tableName
* schema
* recCount

Questo set di tre valori identifica la popolazione target della query. **[!UICONTROL tableName]** è il nome della tabella che registra gli identificatori di destinazione, **[!UICONTROL schema]** è lo schema della popolazione (in genere nms:recipient) e **[!UICONTROL recCount]** è il numero di elementi nella tabella.

* targetSchema: questo valore è lo schema della tabella di lavoro. Questo parametro è valido per tutte le transizioni con **[!UICONTROL tableName]** e **[!UICONTROL schema]**.
