---
title: Creare flussi di lavoro di targeting
description: Scopri come creare tipi di pubblico target in un flusso di lavoro
feature: Query Editor, Data Management
version: Campaign v8, Campaign Classic v7
exl-id: 27be9d5a-168c-470e-a480-f3c71858fc75
TQID: 'https://experienceleague.adobe.com/njUqAgkAYMjYMBQvnwt9HOO0aBNX8BRmKJZeccYejhc'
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
  - id: f5293531-9312-4099-bfa3-9e67df6a8750
    internal-label: Query Editor
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '2681'
ht-degree: 3%
---
# Creare un flusso di lavoro di targeting{#target-data}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come impostare le dimensioni di targeting e filtro, creare query con dati aggiuntivi, segmentare i dati con Union, Intersection, Exclusion e Split e gestire i dati in modo da poter creare diversi target di consegna.

>[!ENDSHADEBOX]

Il flusso di lavoro può essere utilizzato per eseguire query sul database e segmentare i dati. Il modulo del flusso di lavoro di Campaign è uno strumento potente per eseguire attività di gestione dei dati, estrarre, arricchire e trasformare i dati, gestire i tipi di pubblico e perfezionare le popolazioni.

I flussi di lavoro di targeting consentono di creare diversi target di consegna. Grazie alle attività del flusso di lavoro, puoi creare query, definire unioni o esclusioni in base a criteri specifici, aggiungere pianificazioni. Il risultato di questo targeting può essere trasferito automaticamente a un elenco che può fungere da target delle azioni di consegna

Oltre a queste attività, le opzioni di Gestione dati consentono di manipolare i dati e di accedere a funzioni avanzate per soddisfare problemi di targeting complessi. Per ulteriori informazioni, consulta [Gestione dati](targeting-workflows.md#data-management).

Tutte queste attività si trovano nella prima scheda del flusso di lavoro.

>[!NOTE]
>
>Le attività di targeting sono descritte in dettaglio in [Informazioni sulle attività del flusso di lavoro](activities.md).

I flussi di lavoro di targeting possono essere creati e modificati tramite il nodo **[!UICONTROL Profiles and Targets > Jobs > Targeting workflows]** della struttura Adobe Campaign o tramite il menu **[!UICONTROL Profiles and Targets > Targeting workflows]** della home page.

![Elenco dei flussi di lavoro di targeting nella console client in Profili e destinazioni, con flussi di lavoro esistenti e un pulsante Crea.](assets/target_wf.png)

I flussi di lavoro di targeting all’interno del framework di una campagna sono memorizzati con tutti i flussi di lavoro della campagna.

## Passaggi chiave per creare un flusso di lavoro di targeting {#implementation-steps-}

I passaggi per creare un flusso di lavoro di targeting sono descritti in queste sezioni:

1. **Identificare** dati nel database - Vedere [Creare query](#create-queries)
1. **Prepara** dati per soddisfare le esigenze di consegna. Vedere [Arricchisci e modifica dati](#enrich-and-modify-data)
1. **Utilizza** dati per eseguire aggiornamenti o all&#39;interno di una consegna - Vedi [Aggiornare il database](use-workflow-data.md#update-the-database)

I risultati di tutti gli arricchimenti e di tutte le operazioni eseguite durante il targeting sono memorizzati e accessibili nei campi di personalizzazione, in particolare per l’utilizzo durante la creazione di messaggi personalizzati. Per ulteriori informazioni, consulta [Dati di destinazione](use-workflow-data.md#target-data).

## Dimensioni di targeting e filtro {#targeting-and-filtering-dimensions}

Durante le operazioni di segmentazione dei dati, la chiave di targeting è mappata su una dimensione filtro. La dimensione di targeting ti consente di definire la popolazione target dell’operazione: destinatari, beneficiari del contratto, operatore, abbonati, ecc. La dimensione di filtro consente di selezionare la popolazione in base a determinati criteri: titolari di contratti, abbonati a newsletter, ecc.

Ad esempio, per selezionare i clienti che hanno una polizza di assicurazione sulla vita da più di 5 anni, selezionare la seguente dimensione di targeting: **Clienti** e la seguente dimensione di filtro: **Titolare del contratto**. Puoi quindi definire le condizioni di filtro all’interno dell’attività di query

Durante la fase di selezione delle dimensioni di targeting, nell’interfaccia vengono offerte solo dimensioni di filtro compatibili.

Queste due dimensioni devono essere correlate. Pertanto, il contenuto dell&#39;elenco **[!UICONTROL Filtering dimension]** dipende dalla dimensione di targeting specificata nel primo campo.

Ad esempio, per i destinatari (**destinatario**), saranno disponibili le seguenti dimensioni filtro:

![Finestra di dialogo per query con la dimensione di targeting Destinatari e l&#39;elenco delle dimensioni filtro aperto, con il registro di consegna Destinatari.](assets/query-filter-dimensions.png)

Mentre per **Visitatori**, l&#39;elenco conterrà le seguenti dimensioni filtro:

![Finestra di dialogo per query con la dimensione di targeting Visitatori e l&#39;elenco delle dimensioni di filtro aperto, con sottoscrizione visitatore.](assets/query-filter-dimension-2.png)

## Creare query {#create-queries}

### Utilizzare dati aggiuntivi {#select-data}

Un&#39;attività **[!UICONTROL Query]** consente di selezionare i dati di base per generare la popolazione target. Per ulteriori informazioni, consulta [Creare una query](query.md#creating-a-query).

È inoltre possibile utilizzare le attività seguenti per eseguire query e perfezionare i dati dal database: [Incremental query](incremental-query.md), [Read list](read-list.md).

È possibile raccogliere dati aggiuntivi da inoltrare ed elaborare durante l’intero ciclo di vita del flusso di lavoro. Per ulteriori informazioni, consulta [Aggiungi dati](query.md#adding-data) e [Modifica dati aggiuntivi](#edit-additional-data).

### Modifica dati aggiuntivi {#edit-additional-data}

Una volta aggiunti i dati aggiuntivi, puoi modificarli o utilizzarli per perfezionare il target definito nell’attività di query.

Il collegamento **[!UICONTROL Edit additional data...]** consente di visualizzare i dati aggiunti e di modificarli o aggiungerli.

![Attività Query con il collegamento Modifica dati aggiuntivi evidenziato in Informazioni complementari.](assets/edit-additional-data.png)

Per aggiungere dati alle colonne di output definite in precedenza, selezionarli nell&#39;elenco dei campi disponibili. Per creare una nuova colonna di output, fare clic sull&#39;icona **[!UICONTROL Add]**, quindi selezionare il campo e fare clic su **[!UICONTROL Edit expression]**.

![Finestra colonne aggiuntive con campi disponibili, colonne di output e l&#39;icona Aggiungi evidenziata per creare una colonna di output.](assets/query_add_an_output_column.png)

Fare clic sul pulsante **Selezione avanzata**.

![Select è una finestra di espressione in cui sono elencati i campi dei destinatari, con il pulsante di selezione Avanzate nella parte inferiore.](assets/query_add_an_output_column_formula.png)

Definisci una modalità di calcolo per il campo da aggiungere, ad esempio un aggregato.

![Passaggio di tipo Formula con Elabora su una funzione di aggregazione selezionata e l&#39;opzione Somma selezionata.](assets/query_add_aggregate.png)

L&#39;opzione **[!UICONTROL Add a sub-item]** consente di allegare i dati calcolati alla raccolta. Questo consente di selezionare i dati aggiuntivi dalla raccolta o di definire calcoli di aggregazione sugli elementi della raccolta.

I sottoelementi verranno rappresentati nella sottostruttura della raccolta a cui sono mappati.

Le raccolte sono visualizzate nella scheda secondaria **[!UICONTROL Collections]**. È possibile filtrare gli elementi raccolti facendo clic sull&#39;icona **[!UICONTROL Detail]** della raccolta selezionata. La procedura guidata di filtro consente di selezionare i dati raccolti e specificare le condizioni di filtro da applicare ai dati della raccolta.

### Ottimizzare una destinazione utilizzando dati aggiuntivi {#refine-the-target-using-additional-data}

I dati aggiuntivi raccolti possono consentire di perfezionare il filtro dei dati nel database. A questo scopo, fai clic sul collegamento **[!UICONTROL Refine the target using additional data...]**: ti consente di filtrare in modo eccessivo i dati aggiunti.

![Attività Query con perfeziona la destinazione utilizzando il collegamento dati aggiuntivo evidenziato.](assets/wf_add_data_use_additional_data.png)

### Omogeneizzare i dati {#homogenize-data}

Nelle attività di tipo **[!UICONTROL Union]** o **[!UICONTROL Intersection]**, puoi scegliere di mantenere solo i dati aggiuntivi condivisi per mantenere la coerenza dei dati. In questo caso, la tabella di lavoro di output temporanea di questa attività conterrà solo i dati aggiuntivi trovati in tutti i set in entrata.

![Attività di intersezione con l&#39;opzione Usa solo dati aggiuntivi comuni evidenziata e selezionata.](assets/use-common-add-data-only.png)

### Riconciliare con dati aggiuntivi {#reconciliation-with-additional-data}

Durante le fasi di riconciliazione dei dati (**[!UICONTROL Union]**, **[!UICONTROL Intersection]**, ecc. attività), è possibile selezionare le colonne da utilizzare per la riconciliazione dei dati dalle colonne aggiuntive. A questo scopo, configura una riconciliazione su una selezione di colonne e specifica il set principale. Selezionare quindi le colonne nella colonna inferiore della finestra, come illustrato nell&#39;esempio seguente:

![Attività di intersezione con una selezione di colonne selezionate, un set principale e le colonne utilizzate per l&#39;elenco di join.](assets/select-column-and-join.png)

Seleziona un’espressione e conferma.

![Selezionare una finestra di espressione per un&#39;intersezione, elencando i campi nella dimensione Targeting con il numero di conto selezionato.](assets/select-column-and-join-2.png)


### Creare sottoinsiemi {#create-subsets}

L&#39;attività **[!UICONTROL Split]** consente di creare sottoinsiemi in base ai criteri definiti tramite query di estrazione. Per ogni sottoinsieme, quando modifichi una condizione di filtro sulla popolazione, accedi all’attività di query standard che consente di definire le condizioni di segmentazione di destinazione.

È possibile suddividere una destinazione in diversi sottoinsiemi utilizzando solo dati aggiuntivi come condizioni di filtro o in aggiunta ai dati di destinazione. Puoi anche utilizzare dati esterni se hai acquistato l&#39;opzione **Federated Data Access**.

Per ulteriori informazioni, consulta [Creare sottoinsiemi utilizzando l&#39;attività Dividi](#create-subsets-using-the-split-activity).

## Dati del segmento {#segment-data}

### Combinare più target (Unione) {#combine-several-targets--union-}

L’attività di unione ti consente di combinare il risultato di più attività in una sola transizione. Gli insiemi non devono necessariamente essere omogenei.

![Unisci l&#39;attività solo con le opzioni di riconciliazione Chiavi, Tutte le colonne condivise e Selezione di colonne.](assets/union-keys-only.png)

Sono disponibili le seguenti opzioni di riconciliazione dei dati:

* **[!UICONTROL Keys only]**

  Questa opzione può essere utilizzata se le popolazioni di input sono omogenee.

* **[!UICONTROL All columns in common]**

  Questa opzione consente di riconciliare i dati in base a tutte le colonne comuni alle varie popolazioni del target.

  Adobe Campaign identifica le colonne in base al loro nome. È accettata una soglia di tolleranza: ad esempio, una colonna &quot;E-mail&quot; può essere riconosciuta come identica a una colonna &quot;@email&quot;.

* **[!UICONTROL A selection of columns]**

  Seleziona questa opzione per definire l’elenco di colonne alle quali verrà applicata la riconciliazione dei dati.

  Inizia selezionando il set principale (quello contenente i dati di origine), quindi le colonne da utilizzare per il join.

  ![Attività di unione con una selezione di colonne, un set principale e l&#39;account e l&#39;origine delle colonne di join selezionati.](assets/join-reconciliation-options.png)

  >[!CAUTION]
  >
  >Durante la riconciliazione dei dati, le popolazioni non vengono deduplicate.

  È possibile limitare la dimensione della popolazione a un determinato numero di record. A questo scopo, fai clic sull’opzione appropriata e specifica il numero di record da conservare.

  Inoltre, specifica la priorità delle popolazioni in entrata: la sezione inferiore della finestra elenca le transizioni in entrata dell’attività unione e ti consente di ordinarle utilizzando le frecce blu a destra della finestra.

  I record verranno ricavati prima dalla popolazione della prima transizione in entrata nell’elenco, quindi, se non è stato raggiunto il massimo, verranno ricavati dalla popolazione della seconda transizione in entrata e così via.

  ![Attività di unione con limite della dimensione della popolazione generata selezionata e priorità delle popolazioni in entrata.](assets/join_limit_nb_priority.png)

### Estrai dati articolari (intersezione) {#extract-joint-data--intersection-}

![Popolazioni A, B e C con contorni che indicano le aree coperte da unione, intersezione ed esclusione.](assets/traitements.png)

L’intersezione ti consente di recuperare solo le linee condivise dalle popolazioni delle transizioni in entrata. Questa attività deve essere configurata come l’attività di unione.

Inoltre, è possibile mantenere solo una selezione di colonne o solo le colonne condivise dal gruppo in entrata.

L&#39;attività di intersezione è descritta nella sezione [Intersection](intersection.md).

### Escludere una popolazione (esclusione) {#exclude-a-population--exclusion-}

L’attività di esclusione ti consente di escludere gli elementi di un target da una popolazione target diversa. La dimensione di targeting di output di questa attività sarà quella del set principale.

Se necessario, è possibile manipolare le tabelle in entrata. In effetti, per escludere un target da un’altra dimensione, tale target deve essere restituito nella stessa dimensione targeting del target principale. A tale scopo, fare clic sul pulsante **[!UICONTROL Add]** e specificare le condizioni per la modifica della dimensione.

La riconciliazione dei dati viene eseguita tramite un identificatore, la modifica dell’asse o un join.

![Attività di esclusione con la finestra di dialogo Definizione eccezione aperta, con il set di esclusione e le opzioni della dimensione Modifica.](assets/exclusion-add-rule.png)

### Creare sottoinsiemi utilizzando l’attività Dividi {#create-subsets-using-the-split-activity}

L&#39;attività **[!UICONTROL Split]** è un&#39;attività standard che consente di creare tutti i set necessari tramite una o più dimensioni di filtro e di generare una transizione di output per sottoinsieme o una transizione univoca.

I dati aggiuntivi trasmessi dalla transizione in entrata possono essere utilizzati nei criteri di filtro.

Per configurarlo, devi innanzitutto selezionare i criteri:

1. Nel flusso di lavoro, trascinare e rilasciare un&#39;attività **[!UICONTROL Split]**.
1. Nella scheda **[!UICONTROL General]**, selezionare l&#39;opzione desiderata: **[!UICONTROL Use data from the target and additional data]**, **[!UICONTROL Use the additional data only]** o **[!UICONTROL Use external data]**.
1. Se è selezionata l&#39;opzione **[!UICONTROL Use data from the target and additional data]**, la dimensione di targeting consente di utilizzare tutti i dati trasmessi dalla transizione in entrata.

   ![Scheda Generale dell&#39;attività di suddivisione con l&#39;opzione Usa dati dalla destinazione e dati aggiuntivi e l&#39;elenco delle dimensioni di filtro.](assets/split-general-tab-options.png)

   Quando si creano sottoinsiemi, vengono utilizzati i parametri di filtro sopra indicati.

   Per definire le condizioni di filtro, scegliere l&#39;opzione **[!UICONTROL Add a filtering condition on the inbound population]** e fare clic sul collegamento **[!UICONTROL Edit...]**. Quindi specifica le condizioni di filtro per la creazione di questo sottoinsieme.

   ![Scheda Dividi sottoinsiemi attività con Aggiungi una condizione di filtro per il gruppo in entrata selezionato e il collegamento Modifica.](assets/split-subset-config-all-data.png)

   Un esempio che mostra come utilizzare le condizioni di filtro nell&#39;attività **[!UICONTROL Split]** per segmentare la destinazione in popolazioni diverse è descritto in [Flusso di lavoro di consegna cross-channel](cross-channel-delivery-workflow.md).

   Il campo **[!UICONTROL Label]** consente di assegnare un nome al sottoinsieme appena creato, che corrisponderà alla transizione in uscita.

   Puoi anche assegnare un codice di segmento al sottoinsieme per identificarlo e utilizzarlo per eseguire il targeting della sua popolazione.

   Se necessario, puoi modificare le dimensioni di targeting e filtro singolarmente per ogni sottoinsieme che desideri creare. A tale scopo, modificare la condizione di filtro del sottoinsieme e selezionare l&#39;opzione **[!UICONTROL Use a specific filtering dimension]**.

   ![Finestra di dialogo per query con l&#39;opzione Utilizza una dimensione di filtro specifica selezionata, sopra le dimensioni di targeting e filtro.](assets/split-subset-config-specific-filtering.png)

1. Se è selezionata l&#39;opzione **[!UICONTROL Use the additional data only]**, vengono offerti solo dati aggiuntivi per il filtro del sottoinsieme.

1. Se l&#39;opzione **Federated Data Access** è abilitata, **[!UICONTROL Use external data]** consente di elaborare i dati in un database esterno già configurato oppure di creare una nuova connessione a un database.

Quindi, è necessario aggiungere nuovi sottoinsiemi:

1. Fare clic sul pulsante **[!UICONTROL Add]** e definire le condizioni di filtro.

   ![Dividi scheda Sottoinsiemi attività con il pulsante Aggiungi evidenziato per creare una nuova scheda di sottoinsieme accanto a Sottoinsieme.](assets/wf_split_add_a_tab.png)

1. Definisci la dimensione di filtro nella scheda **[!UICONTROL General]** dell&#39;attività (vedi sopra). Si applica a tutti i sottoinsiemi per impostazione predefinita.

   ![Scheda Dividi sottoinsiemi attività che mostra le schede dei sottoinsiemi A, B e C e le opzioni delle condizioni di filtro per il sottoinsieme B.](assets/wf_split_edit_filtering.png)

1. Se necessario, puoi modificare la dimensione di filtro per ogni sottoinsieme singolarmente. Questo ti consente di creare un set per tutti i titolari di carte Gold, uno per tutti i destinatari che hanno fatto clic nell’ultima newsletter e un terzo per le persone di età compresa tra i 18 e i 25 anni che hanno effettuato un acquisto in-store negli ultimi 30 giorni, tutti utilizzando la stessa attività di suddivisione. A tale scopo, selezionare l&#39;opzione **[!UICONTROL Use a specific filtering dimension]** e il contesto di filtro dei dati.

Una volta creati i sottoinsiemi, per impostazione predefinita l’attività divisa mostra tante transizioni di output quanti sono i sottoinsiemi:

![Flusso di lavoro in cui un&#39;attività Split ha tre transizioni in uscita, Subset 1, Subset 2 e Subset 3, per attività separate.](assets/wf_split_multi_outputs.png)

Potete raggruppare tutti questi sottoinsiemi in un&#39;unica transizione di output. In questo caso, ad esempio, il collegamento ai rispettivi sottoinsiemi sarà visibile nel codice del segmento. A tale scopo, selezionare l&#39;opzione **[!UICONTROL Generate all subsets in the same table]**.

![Scheda Generale dell&#39;attività di suddivisione con l&#39;opzione Genera tutti i sottoinsiemi nella stessa tabella selezionata ed evidenziata.](assets/wf_split_single_output.png)

Ad esempio, puoi inserire una singola attività di consegna e personalizzare il contenuto della consegna in base al codice del segmento di ciascun set di destinatari.


È inoltre possibile creare sottoinsiemi utilizzando l&#39;attività **[!UICONTROL Cells]**. Per ulteriori informazioni, consulta la sezione [Celle](cells.md).

### Utilizzare dati di destinazione {#using-targeted-data}

Una volta identificati e preparati i dati, è possibile utilizzarli nei seguenti contesti:

* Puoi aggiornare i dati nel database seguendo la manipolazione dei dati nelle varie fasi del flusso di lavoro.

  Per ulteriori informazioni, [Aggiorna dati](update-data.md).

* È inoltre possibile aggiornare il contenuto degli elenchi esistenti.

  Per ulteriori informazioni, consulta [Aggiornamento elenco](list-update.md).

* Puoi preparare o avviare le consegne direttamente nel flusso di lavoro.

  Per ulteriori informazioni, consulta [Consegna](delivery.md), [Controllo della consegna](delivery-control.md) e [Consegna continua](continuous-delivery.md).

## Gestione dati {#data-management}

In Adobe Campaign, Data Management combina una serie di attività per risolvere problemi di targeting complessi offrendo strumenti più efficienti e flessibili. Questo consente di implementare una gestione coerente di tutte le comunicazioni con un contatto utilizzando informazioni relative ai contratti, agli abbonamenti, alla reattività alle consegne, ecc. La gestione dei dati consente di monitorare il ciclo di vita dei dati durante le operazioni di segmentazione, in particolare:

* Semplificazione e ottimizzazione dei processi di targeting, includendo dati non modellati nel data mart (creazione di nuove tabelle: estensione locale per ogni flusso di lavoro di targeting, a seconda della configurazione).
* Mantenimento e trasmissione dei calcoli di buffer, soprattutto durante le fasi di costruzione del target o per l’amministrazione del database.
* Accesso a basi esterne (facoltativo): database eterogenei presi in considerazione durante il processo di targeting.

Per implementare queste operazioni, Adobe Campaign offre:

* Attività di raccolta dati: [Trasferimento file](file-transfer.md), [Caricamento dati (file)](data-loading-file.md), [Caricamento dati (RDBMS)](data-loading-rdbms.md), [Aggiornamento dati](update-data.md). Questo primo passaggio di raccolta dei dati prepara i dati per consentirne l’elaborazione in altre attività. È necessario monitorare diversi parametri per garantire che il flusso di lavoro venga eseguito correttamente e dia i risultati previsti. Ad esempio, quando si importano dati, la chiave primaria (Pkey) per questi dati deve essere univoca per ciascun record.
* Le attività di targeting sono state arricchite con le opzioni di gestione dati: [Query](query.md), [Unione](union.md), [Intersezione](intersection.md), [Dividi](split.md). Questo consente di configurare un’unione o un’intersezione tra dati provenienti da diverse dimensioni di targeting diverse, purché sia possibile la riconciliazione dei dati.
* Attività di trasformazione dati: [Arricchimento](enrichment.md), [Modifica dimensione](change-dimension.md).

>[!CAUTION]
>
>Quando due flussi di lavoro sono collegati, l’eliminazione di un elemento della tabella di origine non comporta l’eliminazione di tutti i dati ad esso collegati.
>  
>Ad esempio, l’eliminazione di un destinatario tramite un flusso di lavoro non determinerà l’eliminazione di tutta la cronologia delle consegne del destinatario. Tuttavia, l’eliminazione diretta di un destinatario nella cartella &quot;Destinatari&quot; determinerà l’eliminazione di tutti i dati collegati a questo destinatario.

### Arricchire e modificare i dati {#enrich-and-modify-data}

Oltre alla dimensione di targeting, la dimensione di filtro consente di specificare la natura dei dati raccolti. Consulta [Dimensioni di targeting e filtro](targeting-workflows.md#targeting-and-filtering-dimensions).

I dati identificati e raccolti possono essere arricchiti, aggregati e manipolati per ottimizzare la costruzione del target. A questo scopo, oltre alle attività di manipolazione dei dati descritte in [questa sezione](#segmen-data), utilizza quanto segue:

* L&#39;attività **[!UICONTROL Enrichment]** consente di aggiungere momentaneamente colonne a uno schema, nonché informazioni ad alcuni elementi. È descritto nella sezione [Enrichment](enrichment.md) dell&#39;archivio delle attività.
* L&#39;attività **[!UICONTROL Edit schema]** consente di modificare la struttura di uno schema. È descritto nella sezione [Modifica schema](edit-schema.md) dell&#39;archivio delle attività.
* L&#39;attività **[!UICONTROL Change dimension]** consente di modificare la dimensione di targeting durante il ciclo di costruzione di destinazione. È descritto nella sezione [Modifica dimensione](change-dimension.md).
