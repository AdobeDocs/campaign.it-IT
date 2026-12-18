---
product: campaign
title: Esclusione
description: Ulteriori informazioni sull’attività del flusso di lavoro Esclusione
feature: Workflows, Targeting Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 8ea831e2-8e6e-4ef0-ac05-f27ebf89ccb9
TQID: 'https://experienceleague.adobe.com/N3G0NbmUjk9fbgjKW957QneAHZ7Oy12seBK-AfO6puM'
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
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '441'
ht-degree: 0%
---
# Esclusione{#exclusion}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come configurare l&#39;attività di esclusione, selezionare il set di destinatari principale e generare un complemento in modo da poter creare una destinazione da una destinazione principale dopo aver estratto una o più altre destinazioni.

>[!ENDSHADEBOX]

Un&#39;attività di tipo **Exclusion** crea una destinazione basata su una destinazione principale da cui vengono estratte una o più destinazioni.

Per configurare questa attività, immetti la relativa etichetta e seleziona il set di destinatari principale: la popolazione del set principale ti consente di costruire il risultato. Verranno esclusi i profili condivisi dal set principale e almeno una delle attività iniziali.

![Attività di esclusione con il set principale, le regole di esclusione, l&#39;etichetta Risultato e l&#39;opzione Genera complemento.](assets/s_user_segmentation_exclu.png)

>[!NOTE]
>
>Per ulteriori informazioni sulla configurazione e sull&#39;utilizzo dell&#39;attività di esclusione, consulta [Esclusione di una popolazione (esclusione)](targeting-workflows.md#exclude-a-population--exclusion-).

Selezionare l&#39;opzione **[!UICONTROL Generate complement]** se si desidera sfruttare il gruppo rimanente. Il complemento conterrà la popolazione entrante principale meno la popolazione uscente. Verrà quindi aggiunta all’attività una transizione di output aggiuntiva, come segue:

![Attività di esclusione con due transizioni in uscita etichettate Risultato e Complemento.](assets/s_user_segmentation_exclu_compl.png)

## Esempi di esclusione {#exclusion-examples}

L&#39;esempio seguente cerca di compilare un elenco di destinatari di età compresa tra i 18 e i 30 anni, escludendo i residenti di Parigi.

1. Inserire e aprire un&#39;attività di tipo **[!UICONTROL Exclusion]** in seguito a due query. La prima query esegue il targeting dei destinatari che vivono a Parigi. La seconda query esegue il targeting delle persone di età compresa tra i 18 e i 30 anni.
1. Inserisci il set principale. Il set principale è la query **18-30**. Gli elementi relativi al secondo gruppo saranno esclusi dal risultato finale.
1. Se desideri sfruttare i dati che rimangono dopo l&#39;esclusione, seleziona l&#39;opzione **[!UICONTROL Generate complement]**. In questo caso, il complemento è costituito da beneficiari di età compresa tra i 18 e i 30 anni che vivono a Parigi.
1. Approva la configurazione di esclusione, quindi inserisci nel risultato un’attività di aggiornamento elenco. Se necessario, puoi anche inserire un ulteriore aggiornamento dell’elenco del complemento.
1. Esegui il flusso di lavoro. In questo esempio, il risultato è costituito da destinatari di età compresa tra i 18 e i 30 anni, ma quelli che vivono a Parigi sono esclusi e inviati al complemento.

   ![Flusso di lavoro in cui le query 18-30 e live in parigi generano un&#39;esclusione con risultato e completano ciascuna andando a un aggiornamento elenco.](assets/exclusion_example.png)

## Parametri di input {#input-parameters}

* tableName
* schema

Ogni evento in entrata deve specificare una destinazione definita da questi parametri.

## Parametri di output {#output-parameters}

* tableName
* schema
* recCount

Questo insieme di tre valori identifica il target risultante dall’esclusione. **[!UICONTROL tableName]** è il nome della tabella che registra gli identificatori di destinazione, **[!UICONTROL schema]** è lo schema della popolazione (in genere nms:recipient) e **[!UICONTROL recCount]** è il numero di elementi nella tabella.

La transizione associata al complemento ha gli stessi parametri.
