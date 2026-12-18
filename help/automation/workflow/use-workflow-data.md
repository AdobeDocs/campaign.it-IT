---
title: Utilizzare i dati del flusso di lavoro
description: Scopri come utilizzare i dati dei flussi di lavoro
feature: Workflows, Data Management
version: Campaign v8, Campaign Classic v7
exl-id: 5014c2ed-2a74-4122-b7b9-d3703db7ab12
TQID: 'https://experienceleague.adobe.com/MeXrY93e-BFOK0OdPAXrnv8baT15WZWwYhXMdFjf1vw'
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
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '919'
ht-degree: 5%
---
# Utilizzare i dati del flusso di lavoro{#how-to-use-workflow-data}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come visualizzare e analizzare la tabella di lavoro temporanea del flusso di lavoro, utilizzare i campi targetData in una consegna e aggiornare gli elenchi e il database in modo da poter personalizzare i messaggi con i dati del flusso di lavoro.

>[!ENDSHADEBOX]

È possibile utilizzare le attività del flusso di lavoro per eseguire più attività. Di seguito sono riportati alcuni esempi di utilizzo per aggiornare il database creando elenchi, gestire gli abbonamenti, inviare messaggi tramite un flusso di lavoro o arricchire le consegne e i relativi tipi di pubblico.

Un set di casi di utilizzo del flusso di lavoro è disponibile in [Casi di utilizzo del flusso di lavoro](workflow-use-cases.md).

## Ciclo di vita dei dati {#data-life-cycle}

### Tabella di lavoro temporanea del flusso di lavoro {#work-table}

Nei flussi di lavoro, i dati trasportati da un’attività all’altra vengono memorizzati in una tabella di lavoro temporanea.

Questi dati possono essere visualizzati e analizzati facendo clic con il pulsante destro del mouse sulla transizione appropriata.

![Flusso di lavoro con menu di scelta rapida in una transizione che mostra le opzioni di visualizzazione della destinazione e di analisi della destinazione.](assets/wf-right-click-analyze.png)

A questo scopo, seleziona il menu pertinente:

* **[!UICONTROL Display the target...]**

  Questo menu visualizza i dati disponibili sulla popolazione target.

  ![Visualizza finestra popolazione, scheda Dati, con l&#39;elenco dei record della destinazione con i relativi campi.](assets/wf-right-click-display.png)

  È possibile accedere alla struttura della tabella di lavoro nella scheda **[!UICONTROL Schema]**.

  ![Visualizza finestra popolazione, scheda Schema, che mostra la struttura della tabella di lavoro temporanea:enrich e i relativi campi.](assets/wf-right-click-schema.png)

  Per ulteriori informazioni, consulta [Tabelle di lavoro e schema del flusso di lavoro](monitor-workflow-execution.md#worktables-and-workflow-schema).

* **[!UICONTROL Analyze target...]**

  Utilizza questo menu per accedere alla procedura guidata di analisi descrittiva che consente di generare statistiche e rapporti sui dati di transizione.

  Scopri come utilizzare la procedura guidata di analisi descrittiva in [questa sezione](../../v8/reporting/about-descriptive-analysis.md).

I dati di destinazione vengono eliminati durante l’esecuzione del flusso di lavoro. È accessibile solo l&#39;ultima tabella di lavoro. È possibile configurare il flusso di lavoro in modo che tutte le tabelle di lavoro rimangano accessibili: selezionare l&#39;opzione **[!UICONTROL Keep the result of interim populations between two executions]** nelle proprietà del flusso di lavoro.

![Proprietà del flusso di lavoro con l&#39;opzione Mantieni il risultato delle popolazioni provvisorie tra due esecuzioni selezionata.](assets/wf-purge-data-option.png)

>[!CAUTION]
>
>Questa opzione non deve **mai** essere selezionata in un flusso di lavoro di **produzione**. Viene utilizzata per analizzare i risultati ed è progettata solo a scopo di test e quindi deve essere utilizzata solo in ambienti di sviluppo o di staging.


### Sfruttare i dati target {#target-data}

I dati memorizzati nella tabella di lavoro temporanea del flusso di lavoro sono disponibili per le attività di personalizzazione. I dati possono essere utilizzati nei [campi di personalizzazione](../../v8/send/personalization-fields.md).

Questo consente di utilizzare i dati raccolti tramite un elenco in una consegna, ad esempio. A tale scopo, utilizza la sintassi seguente:

```
%= targetData.FIELD %
```

Gli elementi di personalizzazione del tipo **[!UICONTROL Target extension]** (targetData) non sono disponibili per i flussi di lavoro di targeting. Il target della consegna deve essere integrato nel flusso di lavoro e specificato nella transizione in entrata della consegna.

Nell’esempio seguente, stai raccogliendo un elenco di informazioni sui clienti, da utilizzare in un’e-mail personalizzata. Applica i seguenti passaggi:

1. Crea un flusso di lavoro per raccogliere informazioni, riconciliarle con i dati già presenti nel database, quindi avvia una consegna.

   ![Flusso di lavoro con attività di caricamento dati (file), arricchimento e consegna connesse in sequenza.](assets/wf-targetdata-sample-1.png)

1. Nel nostro esempio, il contenuto del file è il seguente:

   ```
   Music,First name,Last name,Account,CD/DVD,Card
   Pop,David,BLAIR,4323,CD,0
   Rock,Daniel,ARCARI,3222,DVD,1
   Disco,Uma,ALTON,0488,DVD,0
   Jazz,Paul,BOLES,6475,CD,1
   Jazz,David,BOUKHARI,0841,DVD,1
   [...]
   ```

   Per caricare il file, configurare l&#39;attività **[!UICONTROL Data loading (file)]** come segue:

   ![Attività di caricamento dati (file) con un file CSV di esempio, un&#39;anteprima delle colonne e caricamento di un file dal computer locale.](assets/wf-targetdata-sample-2.png)

1. Configurare l&#39;attività **[!UICONTROL Enrichment]** per riconciliare i dati raccolti con quelli già presenti nel database di Adobe Campaign. In questo caso, la chiave di riconciliazione è il numero di account:

   ![Attività di arricchimento, scheda Riconciliazione, con l&#39;espressione di origine Account corrispondente al @account. di destinazione](assets/wf-targetdata-sample-3.png)

1. Quindi configura **[!UICONTROL Delivery]**: viene creato in base a un modello e i destinatari sono specificati dalla transizione in entrata.

   ![Attività di consegna creata da un modello, con i destinatari specificati dagli eventi in entrata e dall&#39;azione Prepara.](assets/wf-targetdata-sample-4.png)

   >[!CAUTION]
   >
   >Per personalizzare la consegna è possibile utilizzare solo i dati contenuti nella transizione. I campi di personalizzazione di tipo **targetData** sono disponibili solo per il gruppo in entrata dell&#39;attività **[!UICONTROL Delivery]**.

1. Nel modello di consegna, utilizza i campi raccolti nel flusso di lavoro.

   Per eseguire questa operazione, inserire campi di personalizzazione di tipo **[!UICONTROL Target extension]**.

   ![Menu di personalizzazione dell&#39;editor di consegna con estensione Target aperto, con l&#39;elenco di campi quali Musica, Account e Scheda.](assets/wf-targetdata-sample-5.png)

   In questo caso, si desidera inserire il genere musicale e il tipo di file multimediale (CD o DVD) preferiti dal cliente, come indicato nel file raccolto dal flusso di lavoro.

   In più, aggiungeremo un coupon per i titolari di carta fedeltà, ovvero i destinatari per i quali il valore &quot;Carta&quot; è uguale a 1.

   ![Contenuto della consegna con uno script che aggiunge uno sconto del 10% quando targetData.Card è uguale a 1 e personalizzazione targetData.Music.](assets/wf-targetdata-sample-6.png)

   I dati di tipo **[!UICONTROL Target extension]** (targetData) vengono inseriti nelle consegne utilizzando le stesse caratteristiche di tutti i campi di personalizzazione. Possono essere utilizzati anche nell’oggetto, nelle etichette di collegamento o nei collegamenti stessi.


## Aggiornare il database {#update-the-database}

Tutti i dati raccolti possono essere utilizzati per aggiornare il database o nelle consegne. Ad esempio, puoi arricchire le possibilità di personalizzazione del contenuto dei messaggi (includi il numero di contratti nel messaggio, specifica il carrello acquisti medio nell’ultimo anno, ecc.) o specificare il targeting della popolazione (inviare un messaggio ai co-titolari del contratto, indirizzare i 1,000 migliori abbonati ai servizi online, ecc.). Questi dati possono anche essere esportati o archiviati in un elenco.

### Aggiorna elenchi  {#list-updates}

I dati del database di Adobe Campaign e gli elenchi esistenti possono essere aggiornati utilizzando due attività dedicate:

* L&#39;attività **[!UICONTROL List update]** consente di archiviare le tabelle di lavoro in un datalist.

  È possibile selezionare un elenco esistente o crearlo. In questo caso, vengono calcolati il nome e, se possibile, la cartella dei record.

  ![Attività di aggiornamento elenco con un elenco specificato in modo esplicito, salvata nel database delle dimensioni di targeting con la propria tabella.](assets/s_user_create_list.png)

  Consulta [Aggiornamento elenco](list-update.md).

* L&#39;attività **[!UICONTROL Update data]** esegue un aggiornamento di massa dei campi nel database.

  Per ulteriori informazioni, consulta [Aggiorna dati](update-data.md).

### Gestire le iscrizioni {#subscription-management}

Per informazioni sull&#39;abbonamento e l&#39;annullamento dell&#39;abbonamento dei destinatari a un servizio di informazioni tramite un flusso di lavoro, fare riferimento a [Servizi di abbonamento](subscription-services.md).
