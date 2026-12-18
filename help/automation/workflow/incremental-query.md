---
product: campaign
title: Query incrementale
description: Ulteriori informazioni sull’attività del flusso di lavoro Incremental query
feature: Workflows, Targeting Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 3e9f92c3-080f-441b-a15a-2ec9d056d1f9
TQID: 'https://experienceleague.adobe.com/tUbJMqAfHEEm-PBuyCiu4dclE-AsEUxY0nXMTJA1BBE'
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
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '443'
ht-degree: 2%
---
# Query incrementale{#incremental-query}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come pianificare una query incrementale e impostarne la cronologia in giorni in modo da poter selezionare periodicamente una destinazione in base a un criterio, escludendo le persone già sottoposte a targeting.

>[!ENDSHADEBOX]

Una query incrementale consente di selezionare periodicamente un target in base a un criterio, escludendo le persone già interessate da questo criterio.

La popolazione già sottoposta a targeting viene memorizzata per istanza di flusso di lavoro e per attività, ovvero due flussi di lavoro avviati dallo stesso modello non condividono lo stesso registro. D’altra parte, due attività basate sulla stessa query incrementale per la stessa istanza di flusso di lavoro utilizzeranno lo stesso registro.

La query viene definita nello stesso modo delle query standard, ma la sua esecuzione è pianificata.

**Argomenti correlati:**

* [Caso d’uso: aggiornamento dell’elenco trimestrale tramite una query incrementale](quarterly-list-update.md)
* [Creazione di una query](query.md#creating-a-query)

>[!CAUTION]
>
>Se il risultato di una query incrementale è uguale a **0** durante una delle esecuzioni, il flusso di lavoro viene sospeso fino alla successiva esecuzione programmata della query. Le transizioni e le attività che seguono la query incrementale non vengono quindi elaborate prima dell’esecuzione successiva.

Per eseguire questa operazione:

1. Nella scheda **[!UICONTROL Scheduling & History]**, selezionare l&#39;opzione **[!UICONTROL Schedule execution]**. L&#39;attività rimane attiva dopo la creazione e verrà attivata solo nei momenti specificati dalla pianificazione per l&#39;esecuzione della query. Tuttavia, se l&#39;opzione è disabilitata, la query viene eseguita immediatamente **e in un unico tentativo**.
1. Fai clic sul pulsante **[!UICONTROL Change]**.

   Nella finestra **[!UICONTROL Schedule editing wizard]** è possibile configurare il tipo di frequenza, la ricorrenza degli eventi e il periodo di validità degli eventi.

   ![Procedura guidata di modifica della pianificazione: Frequenza settimanale, Giovedì selezionato e un periodo di validità con una data di inizio e di fine validità.](assets/s_user_segmentation_wizard_11.png)

1. Fare clic su **[!UICONTROL Finish]** per salvare la pianificazione.

   ![Pagina di riepilogo della procedura guidata di modifica della pianificazione con la descrizione della pianificazione, l&#39;elenco dei tempi di avvio e il pulsante Fine.](assets/s_user_segmentation_wizard_valid.png)

1. La sezione inferiore della scheda **[!UICONTROL Scheduling & History]** consente di selezionare il numero di giorni da considerare nella cronologia.

   ![Scheda Pianificazione e cronologia query incrementale con l&#39;opzione Esecuzione del piano selezionata e il campo Cronologia in giorni impostato su 10.](assets/edit_request_inc.png)

   * **[!UICONTROL History in days]**

     I destinatari già oggetto di targeting possono essere registrati per un numero massimo di giorni dal giorno in cui sono stati oggetto di targeting. Se questo valore è zero, i destinatari non vengono mai eliminati dal registro.

   * **[!UICONTROL Keep history when starting]**

     Questa opzione consente di non eliminare il registro quando l’attività è abilitata.

   * **[!UICONTROL SQL table name]**

     Questo parametro consente di sovraccaricare la tabella SQL predefinita contenente i dati della cronologia.

## Parametri di output {#output-parameters}

* tableName
* schema
* recCount

Questo set di tre valori identifica la popolazione target della query. **[!UICONTROL tableName]** è il nome della tabella che registra gli identificatori di destinazione, **[!UICONTROL schema]** è lo schema della popolazione (in genere nms:recipient) e **[!UICONTROL recCount]** è il numero di elementi nella tabella.
