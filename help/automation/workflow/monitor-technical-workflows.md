---
product: campaign
title: Monitorare i flussi di lavoro tecnici
description: Monitorare i flussi di lavoro tecnici
feature: Workflows
role: Admin
version: Campaign v8, Campaign Classic v7
exl-id: 8524d916-8af7-4641-b047-9c348f1017fd
TQID: 'https://experienceleague.adobe.com/xGSqzmm1kxKvSViuqdN0a-AwIuDxnNjWBHwH1bwAXtU'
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
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '546'
ht-degree: 4%
---
# Monitorare i flussi di lavoro tecnici {#monitoring-technical-workflows}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come utilizzare il dashboard di monitoraggio delle istanze, controllare i flussi di lavoro tecnici, impostare la supervisione dei flussi di lavoro e pianificare e automatizzare il monitoraggio in modo da migliorare l&#39;efficienza e ridurre il sovraccarico delle risorse.

>[!ENDSHADEBOX]

I flussi di lavoro tecnici devono essere monitorati e, in caso di errore, è necessario intervenire.

## Dashboard di monitoraggio delle istanze {#instance-monitoring-dashboard}

È possibile accedere al dashboard di monitoraggio delle istanze tramite la scheda **[!UICONTROL Monitoring]**.

![Dashboard di monitoraggio dell&#39;istanza con elenco dei processi, flussi di lavoro e consegne non riusciti e collegamenti agli indicatori di sistema](assets/monitoring_technical_workflows1.png)

In Indicatori di sistema e file di base, verificare che nessun indicatore sia evidenziato in rosso. Se questo è il caso e alcuni sono, dovresti:

* Verificare che i processi necessari siano sempre in esecuzione,
* Verificare che nessuno dei processi sia troppo vecchio,
* Verificare che i file di registro dei diversi processi non contengano errori allarmanti e ricorrenti.

## Flussi di lavoro tecnici {#technical-workflows}

I flussi di lavoro tecnici sono disponibili da **[!UICONTROL Administration]** > **[!UICONTROL Production]** > **[!UICONTROL Technical workflows]**.

A seconda del flusso di lavoro tecnico, segui i passaggi descritti di seguito per assicurarti che tutto funzioni come previsto.

Per comprendere meglio le funzioni di ogni flusso di lavoro tecnico, consulta questa [sezione](technical-workflows.md).

Per **[!UICONTROL Database Cleanup workflow ('cleanup')]**:

Controlla il giornale di registrazione per verificare che il tempo trascorso sia relativamente costante nel tempo e non interferisca con altri flussi di lavoro.

Per **[!UICONTROL Tracking workflow ('tracking')]**:

Verificare che il flusso di lavoro di tracciamento venga eseguito come pianificato (ogni ora per impostazione predefinita) e che il giornale di registrazione non evidenzi gli errori ricorrenti. Per ulteriori informazioni, consulta questa [sezione](delivery.md).

Per **[!UICONTROL Deliverability update ('deliverabilityUpdate')]**:

1. Verificare che il flusso di lavoro **[!UICONTROL Deliverability update]** venga eseguito e completato correttamente ogni giorno.
1. Verifica nel giornale di registrazione che le regole vengano aggiornate regolarmente.

Per **[!UICONTROL Campaign process ('operationMgt', 'deliveryMgt', ...)]**:

1. Esaminare tutti i flussi di lavoro presenti nella cartella **[!UICONTROL Campaign process]**. Per ulteriori informazioni, consulta questa [pagina](technical-workflows.md).
1. Verificare che i flussi di lavoro vengano eseguiti come pianificato e che il giornale di registrazione non evidenzi gli errori ricorrenti.

## Supervisione del flusso di lavoro {#workflow-supervision}

Il gruppo **[!UICONTROL Workflow supervisors]** deve contenere operatori che devono essere tenuti informati degli errori e che possono intervenire in tempo.

![Scheda Generale delle proprietà del flusso di lavoro con i supervisori del flusso di lavoro selezionati nel campo Supervisori](assets/monitoring_technical_workflows3.png)

In caso di problemi, genera un avviso che deve essere inviato al gruppo corretto.

Assicurati che ogni operatore disponga di un indirizzo e-mail valido.

Qualsiasi flusso di lavoro che deve essere in esecuzione per mantenere funzionante la piattaforma, ad esempio le importazioni di dati giornaliere, deve essere dichiarato come &quot;Produzione&quot; (casella di controllo) e visualizzato in grassetto.

## Elenco manutenzione flusso di lavoro {#workflow-maintenance-list}

Tutti i flussi di lavoro tecnici personalizzati devono essere documentati in un foglio di lavoro che contiene:

* Nome e posizione del flusso di lavoro.
* Scopo.
* Pianificazione e dipendenze.
* Operatore incaricato del monitoraggio.
* Istruzioni su cosa fare in caso di errore.

![Foglio di lavoro di manutenzione in cui sono elencate la frequenza, l&#39;inizio, la durata, la cartella, il nome, la criticità e le dipendenze di ogni flusso di lavoro](assets/monitoring_technical_workflows4.png)

## Pianificazione e automazione del monitoraggio {#planning-and-automation-of-monitoring}

La pianificazione del monitoraggio del flusso di lavoro migliora l&#39;efficienza. Alcune attività devono essere eseguite ogni giorno, mentre altre possono essere eseguite ogni settimana o ogni mese.

L’impostazione dei flussi di lavoro nelle cartelle denominate per ricorrenza e ordinate in base alla pianificazione di esecuzione migliora l’efficienza del monitoraggio.

L&#39;automazione del monitoraggio riduce il sovraccarico delle risorse e garantisce che le attività vengano pianificate con la frequenza appropriata.

Puoi creare un flusso di lavoro di monitoraggio per inviare un’e-mail ogni volta che alcune attività non riescono o quando una tabella critica diventa troppo grande.

È possibile creare una vista in modo da poter monitorare tutti i flussi di lavoro in un’area funzionale o a livello di sistema.

Puoi anche utilizzare la funzionalità per job o report di Adobe Campaign per creare la documentazione su richiesta, sempre aggiornata.
