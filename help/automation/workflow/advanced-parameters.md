---
product: campaign
title: Parametri avanzati
description: Parametri avanzati
feature: Workflows, Data Management
role: User, Admin
version: Campaign v8, Campaign Classic v7
exl-id: aafd977e-c8af-426b-904c-8388c9d8e595
TQID: 'https://experienceleague.adobe.com/ayYWipGQV7JpZMC1751hJD9Vj47UYT89zplV1pl-3Uo'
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
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '566'
ht-degree: 4%
---
# Parametri avanzati{#advanced-parameters}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come utilizzare la scheda Avanzate per controllare l&#39;esecuzione, impostare un avviso per i casi in cui l&#39;attività richiede troppo tempo senza influire sull&#39;operazione del flusso di lavoro e definire l&#39;azione da eseguire quando l&#39;attività presenta errori.

>[!ENDSHADEBOX]

La schermata delle proprietà di un&#39;attività include una scheda **[!UICONTROL Advanced]** che consente di definire un comportamento in caso di errori, il periodo di esecuzione dell&#39;attività e di immettere uno script di inizializzazione. Questa scheda è disponibile in due versioni:

* una versione semplificata (per **[!UICONTROL Start]** e **[!UICONTROL End]** attività, ad esempio)

  ![Scheda Avanzate semplificate di un&#39;attività Inizio con campi Nome, Immagine, Script di inizializzazione e Commento.](assets/wf-advanced-basic.png)

* una versione più dettagliata (per l&#39;attività **[!UICONTROL Query]**, ad esempio)

  ![Scheda Avanzata dettagliata di un&#39;attività Query con campi di gestione di esecuzione, affinità, comportamento, fuso orario ed errori.](assets/wf-advanced-full.png)

I campi da immettere nella scheda **[!UICONTROL Advanced]** sono descritti nelle sezioni seguenti.

## Nome {#name}

Questo campo contiene il nome interno dell’attività.

## Immagine {#image}

Questo campo consente di modificare l’immagine collegata a un’attività. Per ulteriori informazioni, consulta [Modificare le immagini dell&#39;attività](change-activity-images.md).

## Execution {#execution}

Questo campo ti consente di definire l’azione da eseguire quando l’attività viene attivata. Sono disponibili tre opzioni:

Queste opzioni vengono generalmente selezionate nel carrello facendo clic con il pulsante destro del mouse sull’attività.

* **[!UICONTROL Normal]**: l&#39;attività viene eseguita come di consueto.
* **[!UICONTROL Do not activate]**: questa attività e tutte le seguenti attività (nello stesso ramo) non vengono eseguite.
* **[!UICONTROL Activate but do not execute]**: questa attività e tutte le seguenti attività (nello stesso ramo) vengono arrestate automaticamente. Questa opzione può essere utile se si desidera essere presenti all&#39;avvio dell&#39;attività. Per eseguire l&#39;attività manualmente, fare clic con il pulsante destro del mouse sull&#39;attività e selezionare **[!UICONTROL Normal execution]**.

## Affinità {#affinity}

Puoi scegliere di forzare l’esecuzione di un flusso di lavoro o di un’attività del flusso di lavoro su un computer specifico. A questo scopo, devi definire una o più propensione a livello del flusso di lavoro o dell’attività interessata.


## Max periodo di esecuzione {#max--execution-period}

Questo campo consente di impostare un avviso per i casi in cui l&#39;attività richiede troppo tempo. Non influirà sul funzionamento del flusso di lavoro. Se l&#39;attività non viene completata al termine del **[!UICONTROL Max. execution period]**, nella pagina **[!UICONTROL Instance monitoring]** verrà visualizzato un avviso per questo flusso di lavoro. Questa pagina è accessibile tramite la scheda **[!UICONTROL Monitoring]** della home page.

## Comportamento {#behavior}

Questo campo consente di definire il comportamento da applicare per l’utilizzo di attività asincrone. Sono disponibili due opzioni possibili:

* **[!UICONTROL Several tasks authorized]**: è possibile eseguire più attività contemporaneamente, anche se la prima non è stata completata.
* **[!UICONTROL The current task has priority]**: le attività in corso hanno la priorità. Finché un’attività è in corso, non verrà eseguita nessun’altra attività.

## Fuso orario {#time-zone}

Questo campo ti consente di selezionare il fuso orario dell’attività. Per ulteriori informazioni: [Gestire i fusi orari](managing-time-zones.md).

## In caso di errori {#in-case-of-errors}

Questo campo ti consente di definire l’azione da eseguire in caso di errori dell’attività. Sono disponibili due opzioni possibili:

* **[!UICONTROL Suspend the process]**: il flusso di lavoro viene arrestato automaticamente. Lo stato cambia in **[!UICONTROL Failed]**. Una volta risolto il problema, riavvia il flusso di lavoro.
* **[!UICONTROL Ignore]**: questa attività e tutte le seguenti attività (nello stesso ramo) non vengono eseguite. Questa funzione può essere utile per le attività ricorrenti. Se il ramo ha un modulo di pianificazione posizionato a monte, questo inizierà come di consueto nella data di esecuzione successiva.
* **[!UICONTROL Abort on error]**: il flusso di lavoro viene interrotto automaticamente e non può essere riavviato. Lo stato cambia in **[!UICONTROL Failed]**.

## Script di inizializzazione {#initialization-script}

Questo campo consente di inizializzare le variabili o modificare le proprietà dell’attività. Per ulteriori informazioni, consulta: [Script e modelli di JavaScript](javascript-scripts-and-templates.md).

## Commento {#comment}

Il campo **[!UICONTROL Comment]** è un campo libero che consente di aggiungere una descrizione.
