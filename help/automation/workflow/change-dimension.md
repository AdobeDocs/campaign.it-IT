---
product: campaign
title: Modificare la dimensione in un flusso di lavoro
description: Scopri come utilizzare l’attività Modifica dimensione
feature: Workflows, Targeting Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 71f36413-377a-4be6-921c-9e794fe882fd
TQID: 'https://experienceleague.adobe.com/BkGTNKy7N35h3jO5-Ao2x2-nClcv96wqT2AqIsAXlSA'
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
source-wordcount: '627'
ht-degree: 0%
---
# Cambiare dimensione{#change-dimension}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come selezionare una nuova dimensione di targeting, configurare la modalità di gestione dei duplicati e aggiungere dati nella scheda Risultato in modo da poter spostare l&#39;asse della destinazione durante la creazione di un pubblico.

>[!ENDSHADEBOX]

Utilizza l&#39;attività **[!UICONTROL Change dimension]** per modificare la dimensione di targeting durante la creazione di un pubblico. Questa attività sposta l’asse a seconda del modello di dati e della dimensione di input. Ad esempio, puoi passare dalla dimensione &quot;contratti&quot; alla dimensione &quot;clienti&quot;.

Puoi inoltre utilizzare questa attività per definire le colonne aggiuntive della nuova destinazione e i criteri di deduplicazione dei dati.

>[!IMPORTANT]
>
>Le attività **[!UICONTROL Change Dimension]** e **[!UICONTROL Change Data source]** non devono essere aggiunte in una riga. Se è necessario utilizzare entrambe le attività in sequenza, assicurarsi di includere un&#39;attività **[!UICONTROL Enrichement]** tra di esse. In questo modo si garantisce la corretta esecuzione e si evitano potenziali conflitti o errori.

Per configurare l&#39;attività **[!UICONTROL Change dimension]**, attenersi alla seguente procedura:

1. Selezionare la nuova dimensione di targeting tramite il campo **[!UICONTROL Change dimension]**.

   ![Modifica il campo dimensione dell&#39;attività con il selettore di campi aperto e le sottoscrizioni selezionate come nuova dimensione](assets/s_user_change_dimension_param1.png)

1. Durante la modifica della quota, potete mantenere tutti gli elementi o selezionarli da mantenere nell&#39;output. Nell&#39;esempio seguente, il valore massimo. numero di duplicati impostato su 2.

   ![Opzione Limita il numero di elementi nel nuovo documento di destinazione selezionato con il campo Limite impostato su 2](assets/s_user_change_dimension_limit.png)

   Quando si sceglie di mantenere un solo record, nello schema di lavoro viene visualizzata una raccolta: questa raccolta rappresenta tutti i record che non verranno inclusi nel risultato finale (poiché viene mantenuto un solo record). Come tutte le altre raccolte, questo consente di calcolare aggregati o recuperare informazioni nelle colonne.

   Ad esempio, se modifichi la dimensione **[!UICONTROL Customers]** in **[!UICONTROL Recipients]**, sarà possibile eseguire il targeting dei clienti di uno specifico store, aggiungendo il numero di acquisti effettuati.

1. Se scegli di non conservare tutte queste informazioni, puoi configurare la modalità di gestione dei duplicati.

   ![Finestra di dialogo di deduplicazione in cui sono elencati i campi e-mail e numero account con le frecce che ne impostano la priorità](assets/s_user_change_dimension_param2.png)

   Le frecce blu ti consentono di definire la priorità di elaborazione dei duplicati.

   Nell’esempio precedente, i destinatari verranno deduplicati prima sul loro indirizzo e-mail e, se necessario, poi sul loro numero di account.

1. La scheda **[!UICONTROL Result]** consente di aggiungere ulteriori informazioni.

   Ad esempio, puoi ripristinare la provincia in base al codice postale utilizzando una funzione di tipo **Substring**. Per eseguire questa operazione:

   * Fare clic sul collegamento **[!UICONTROL Add data...]** e selezionare **[!UICONTROL Data linked to the filtering dimension]**.

     ![Scheda Risultati Aggiunta di un collegamento dati apertura della procedura guidata Dati aggiuntivi con dati collegati alla dimensione filtro selezionata](assets/wf_change-dimension_sample_01.png)

     >[!NOTE]
     >
     >Per informazioni sulla creazione e la gestione di colonne aggiuntive, consultare [Aggiungi dati](query.md#adding-data).

   * Selezionare la dimensione di targeting precedente (prima del cambio asse) e selezionare **[!UICONTROL Zip Code]** nella sottostruttura **[!UICONTROL Location]** del destinatario, quindi fare clic su **[!UICONTROL Edit expression]**.

     ![Creazione guidata dati aggiuntivi con CAP/codice postale dalla sottostruttura Posizione aggiunta come colonna di output ed espressione di modifica](assets/wf_change-dimension_sample_02.png)

   * Fare clic su **[!UICONTROL Advanced selection]** e scegliere **[!UICONTROL Edit the formula using an expression]**.

     ![Pulsante di selezione avanzato per aprire il tipo di formula con Modifica formula utilizzando un&#39;espressione selezionata](assets/wf_change-dimension_sample_03.png)

   * Utilizzare le funzioni offerte nell&#39;elenco e specificare il calcolo da eseguire.

     ![Editor espressioni con la formula Sottostringa del codice postale dal carattere 1 con lunghezza 2 e elenco di funzioni](assets/wf_change-dimension_sample_04.png)

   * Infine, immetti l’etichetta della colonna appena creata.

     ![Colonne di output con l&#39;etichetta Contea e l&#39;espressione Substring(zip/Postcode, 1, 2)](assets/wf_change-dimension_sample_05.png)

1. Esegui il flusso di lavoro per visualizzare il risultato di questa configurazione. Confronta i dati nelle tabelle prima e dopo l’attività di modifica della dimensione e confronta la struttura delle tabelle del flusso di lavoro, come illustrato negli esempi seguenti:

   ![Visualizza l&#39;opzione di destinazione nella dimensione Transizione prima di Cambia, con i relativi dati e schema in Visualizza popolazione](assets/wf_change-dimension_sample_06.png)

   ![Visualizza l&#39;opzione di destinazione dopo la dimensione Modifica, mostrando i dati con la colonna Contea e il nuovo schema](assets/wf_change-dimension_sample_07.png)
