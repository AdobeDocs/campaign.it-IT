---
title: Utilizzare la funzionalità di unione dell’attività Deduplicazione
description: Scopri come utilizzare la funzionalità di unione dell’attività Deduplicazione
feature: Workflows, Data Management
role: User
version: Campaign v8, Campaign Classic v7
exl-id: ee201cfd-a351-41d8-a5ad-2f2e538dc643
TQID: 'https://experienceleague.adobe.com/kGX1fF3yFVneX-HV67BJtS-h2v-HNhG9cXHH7wRw2Tw'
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
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '785'
ht-degree: 9%
---
# Utilizzare la funzionalità di unione dell’attività Deduplicazione {#deduplication-merge}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come attivare la funzionalità di unione, configurare le regole per i campi da unire e rivedere il record unito in modo da poter definire un gruppo di campi da unire in un singolo record di dati risultante.

>[!ENDSHADEBOX]

## Informazioni su questo caso d’uso {#about-this-use-case}

Questo caso d&#39;uso descrive come utilizzare la funzionalità **[!UICONTROL Merge]** nell&#39;attività **[!UICONTROL Deduplication]**.

Per ulteriori informazioni su questa funzionalità, vedere [Unione di campi in un singolo record di dati](deduplication.md#merging-fields-into-single-record).

L&#39;attività **[!UICONTROL Deduplication]** viene utilizzata per rimuovere righe duplicate da un set di dati. In questo caso d’uso, i dati mostrati di seguito vengono duplicati in base al campo E-mail.

| Data ultima modifica | Nome | Cognome | E-mail | Telefono cellulare | Telefono |
|-----|------------|-----------|-------|--------------|------|
| 5/19/2020 | Robert | Tisner | bob@mycompany.com | 444-444-444 | 777-777-7777 |
| 7/22/2020 | Bobby | Tisner | bob@mycompany.com | | 777-777-7777 |
| 10/03/2020 | Bob |  | bob@mycompany.com | | 888-888-8888 |

Con la funzionalità **[!UICONTROL Merge]** dell&#39;attività Deduplicazione, è possibile configurare un set di regole per la deduplicazione in modo da definire un gruppo di campi da unire in un singolo record di dati risultante. Ad esempio, con un set di record duplicati, è possibile scegliere di mantenere il numero di telefono meno recente o il nome più recente.

## Attivazione della funzionalità di unione {#activating-merge}


Per abilitare la funzionalità di unione, è innanzitutto necessario configurare l&#39;attività **[!UICONTROL Deduplication]**. Per farlo, segui questi passaggi:

1. Apri l&#39;attività, quindi fai clic sul collegamento **[Modifica configurazione]**.

1. Select il campo di riconciliazione da utilizzare per la deduplicazione, quindi fare clic su **[!UICONTROL Next]**. In questo esempio, vogliamo deduplicare in base al campo e-mail.

   ![Finestra della dimensione di targeting della deduplicazione con i destinatari selezionati e il campo di riconciliazione e-mail scelto.](assets/uc_merge_edit.png)

1. Fare clic sul collegamento **[!UICONTROL Advanced parameters]**, quindi attivare le opzioni **[!UICONTROL Merge records]** e **[!UICONTROL Use several record merging criteria]**.

   ![Finestra di dialogo dei parametri di deduplicazione con Unisci record e verifica dell&#39;utilizzo di diverse opzioni dei criteri di unione dei record.](assets/uc_merge_advanced_parameters.png)

1. La scheda **[!UICONTROL Merge]** è stata aggiunta alla schermata di configurazione **[!UICONTROL Deduplication]**. Questa scheda consente di specificare i dati da unire durante l’esecuzione della deduplicazione.

## Configurazione dei campi da unire {#configuring-rules}

Di seguito sono elencate le regole che desideri utilizzare per unire i dati in un singolo record:

* Mantieni il nome più recente (campi nome e cognome).
* Mantieni il telefono cellulare più recente,
* Mantieni il numero di telefono meno recente,
* Tutti i campi di un gruppo devono essere non nulli per essere idonei per il record finale.

Per configurare queste regole, effettua le seguenti operazioni:

1. Apri la scheda **[!UICONTROL Merge]**, quindi fai clic sul pulsante **[!UICONTROL Add]**.

   ![Scheda Unisci dell&#39;attività Deduplicazione con il pulsante Aggiungi sopra un elenco vuoto di dati uniti.](assets/uc_merge_add.png)

1. Specifica l’identificatore e l’etichetta del gruppo di campi da unire.

   ![Identificatore e fase etichetta della procedura guidata Seleziona dati da unire, con il nome dell&#39;identificatore e il nome dell&#39;etichetta immessi.](assets/uc_merge_identifier.png)

1. Indicare le condizioni per la selezione dei record da prendere in considerazione.

   ![Il passaggio del filtro con le condizioni First Name non è vuoto e Last Name non è vuoto per la selezione dei record da unire.](assets/uc_merge_filter.png)

1. Ordina in base all’ultima data di modifica per selezionare il nome più recente.

   ![Passaggio di ordinamento con data di modifica in ordine decrescente per selezionare il record più recente.](assets/uc_merge_sort.png)

1. Selezionare i campi da unire. In questo esempio, è necessario mantenere i campi Nome e Cognome.

   ![Campi da mantenere, con le colonne Nome e Cognome selezionate come colonne di output.](assets/uc_merge_keep.png)

1. I campi vengono aggiunti al set di dati da unire e un nuovo elemento viene aggiunto allo schema del flusso di lavoro.

   Ripeti questi passaggi per configurare i campi relativi al telefono cellulare e al telefono.

   ![Scheda Unione in cui sono elencati i gruppi uniti Nome, cellulare e telefono con i relativi alias e condizioni enabled-if.](assets/dedup8.png)

   ![Scheda Schema che mostra la struttura dati generata della deduplicazione con i nodi mobile, Name e phone.](assets/dedup9.png)

## Risultati {#results}

Dopo aver configurato queste regole, i seguenti dati vengono ricevuti alla fine dell&#39;attività **[!UICONTROL Deduplication]**.

| Data di modifica | Nome | Cognome | E-mail | Telefono cellulare | Telefono |
|-----|------------|-----------|-------|--------------|------|
| 5/19/2020 | Robert | Tisner | bob@mycompany.com | 444-444-444 | 777-777-7777 |
| 7/22/2020 | Bobby | Tisner | bob@mycompany.com | | 777-777-7777 |
| 10/03/2020 | Bob |  | bob@mycompany.com | | 888-888-8888 |

Il risultato viene unito dai tre record in base alle regole configurate in precedenza. Dopo il confronto, si conclude che vengono utilizzati il nome e il telefono cellulare più recenti, insieme al numero di telefono originale.

| Nome | Cognome | E-mail | Telefono cellulare | Telefono |
|------------|-----------|-------|--------------|------|
| Bobby | Tisner | bob@mycompany.com | 444-444-4444 | 888-888-8888 |

>[!NOTE]
>
> Il nome che è stato unito è &quot;Bobby&quot;, perché abbiamo configurato una regola &quot;Name&quot; composta sia dal nome che dal cognome.
>
>Di conseguenza, &quot;Bob&quot; (il nome più recente) non poteva essere preso in considerazione perché il relativo campo del cognome associato era vuoto. La combinazione più recente di nome e cognome è stata unita nel record finale.
