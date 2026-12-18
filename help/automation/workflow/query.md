---
product: campaign
title: Query
description: Ulteriori informazioni sull’attività del flusso di lavoro Query
feature: Workflows, Targeting Activity, Query Editor
role: User, Developer
exl-id: 717e4f7c-3a8e-4930-9a06-b7412d6e1675
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/52OZPf93IeD62Vo1-G68JRoM9aeIK1Qgbw885s9eHnI'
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
  - id: f5293531-9312-4099-bfa3-9e67df6a8750
    internal-label: Query Editor
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1954'
ht-degree: 1%
---
# Query{#query}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come creare una query per selezionare una destinazione, aggiungervi dati e applicare le best practice per join e indici in modo da limitare il carico di lavoro sul database e migliorare l&#39;esperienza utente.

>[!ENDSHADEBOX]

## Creare una query {#creating-a-query}

Una query consente di selezionare una destinazione in base ai criteri. È possibile associare un codice di segmento al risultato della query e inserirvi dati aggiuntivi.
Scopri come creare query tramite casi d&#39;uso in [Eseguire query sulla tabella dei destinatari](querying-recipient-table.md). Vedere anche la sezione relativa all&#39;[editor query](../../v8/start/query-editor.md).

![Finestra di dialogo Attività query con Modifica query, Aggiungi dati, Modifica dati aggiuntivi e campi Etichetta risultati e Codice segmento.](assets/query-activity.png){width="70%" align="center" zoomable="yes"}

>[!NOTE]
>
>L’interfaccia utente web di Adobe Campaign dispone di un potente modellatore di query che semplifica il processo di filtraggio dei database per selezionare destinazioni specifiche in base a vari criteri, consentendo di creare e gestire più facilmente le query. Per ulteriori informazioni su Query Modeler per l&#39;interfaccia utente Web, consulta la [documentazione dell&#39;interfaccia utente Web di Adobe Campaign](https://experienceleague.adobe.com/it/docs/campaign-web/v8/query-database/query-modeler-overview){target=_blank}.

Il collegamento **[!UICONTROL Edit query...]** consente di definire il tipo di targeting, le restrizioni e i criteri di selezione per la popolazione nel modo seguente:

1. Seleziona la dimensione di targeting e filtro. Per impostazione predefinita, il target viene selezionato dai destinatari. L’elenco dei filtri di restrizione è lo stesso di quelli utilizzati per il targeting della consegna.

   La dimensione di targeting coincide con il tipo di elemento su cui lavoreremo, ad esempio la popolazione target dell’operazione.

   La dimensione di filtro consente di raccogliere questi elementi, ad esempio informazioni relative alla persona target (contratti, liquidazioni complete e finali, ecc.).

   Per ulteriori informazioni, consulta [Dimensioni di targeting e filtro](targeting-workflows.md#targeting-and-filtering-dimensions).

   ![Passaggio della dimensione di targeting e filtro con Destinatari come dimensione di targeting e Destinatario come dimensione filtro.](assets/targeting-filtering-dimensions.png){width="70%" align="center" zoomable="yes"}

   Una query può essere basata sui dati della transizione in entrata, se necessario, selezionando **[!UICONTROL Temporary schema]** durante la scelta delle dimensioni di targeting e filtro.

   ![Passaggio dimensione di targeting e filtro con l&#39;opzione Schema temporaneo selezionata e la query dello schema selezionata.](assets/query_temporary_table.png){width="70%" align="center" zoomable="yes"}

1. Definisci le popolazioni utilizzando la procedura guidata. I campi da immettere possono variare a seconda del tipo di destinazione. È possibile visualizzare in anteprima la popolazione di destinazione con i criteri correnti utilizzando la scheda **[!UICONTROL Preview]**.

   ![Passaggio filtro query con una cartella, una consegna e un servizio informazioni selezionati come criteri, più una scheda Anteprima.](assets/query-sample.png){width="70%" align="center" zoomable="yes"}

1. Se hai selezionato **[!UICONTROL Filtering conditions]** al passaggio 1 o utilizzando l&#39;opzione **[!UICONTROL Filters]** > **[!UICONTROL Advanced filter...]**, in seguito dovrai aggiungere manualmente i criteri di filtro.

   È inoltre possibile aggiungere condizioni di raggruppamento dei dati selezionando la casella corrispondente. A questo scopo, la dimensione di filtro deve essere diversa dalla dimensione di targeting della query. Per ulteriori informazioni sul raggruppamento, consulta questa [sezione](query-grouping-management.md).

   È inoltre possibile aggiungere altri criteri utilizzando [Generatore di espressioni](../../v8/start/filter-conditions.md#using-and--or--except) e combinarlo con le opzioni logiche AND, OR e EXCEPT.

   Salva il filtro se desideri riutilizzarlo in un secondo momento.

## Aggiungi dati {#adding-data}

Le colonne aggiuntive consentono di raccogliere informazioni aggiuntive sulla popolazione target, ad esempio numeri di contratto, abbonamenti a newsletter o origini. Questi dati possono essere memorizzati nel database di Adobe Campaign o in un database esterno.

Il collegamento **[!UICONTROL Add data...]** consente di selezionare i dati aggiuntivi da raccogliere.

![Finestra di dialogo dell&#39;attività Query con il collegamento Aggiungi dati nella sezione Informazioni complementari evidenziata.](assets/wf_add_data_link.png){width="70%" align="center" zoomable="yes"}

Per iniziare, seleziona il tipo di dati da aggiungere:

![Procedura guidata per dati aggiuntivi con le opzioni Dati collegati alla dimensione di filtro, Dati esterni e Proposta di offerta.](assets/wf_add_data_1st_option.png){width="70%" align="center" zoomable="yes"}

* Selezionare **[!UICONTROL Data linked to the filtering dimension]** per selezionare i dati nel database di Adobe Campaign.
* Selezionare **[!UICONTROL External data]** per aggiungere dati da un database esterno. Questa opzione è disponibile solo se hai acquistato l&#39;opzione **Federated Data Access**. Per ulteriori informazioni, vedere [Accedere a un database esterno (FDA)](accessing-an-external-database-fda.md).
* Seleziona l&#39;opzione **[!UICONTROL An offer proposition]** per aggiungere un set di colonne che ti consenta di memorizzare la proposta migliore generata dal motore di offerta. Questa opzione è disponibile solo se hai acquistato il modulo **Interaction**.

Se sulla piattaforma non è installato alcun modulo opzionale, questa fase non viene visualizzata. Si passerà direttamente alla fase successiva.

Per aggiungere dati dal database di Adobe Campaign:

1. Seleziona il tipo di dati da aggiungere. Possono essere dati appartenenti alla dimensione di filtro o dati memorizzati in tabelle collegate.

   ![Selezionare i campi per aggiungere il passaggio con i dati della dimensione di filtro selezionata e i dati collegati alla dimensione di filtro.](assets/query_add_columns.png){width="70%" align="center" zoomable="yes"}

1. Se i dati appartengono alla dimensione di filtro della query, selezionali semplicemente nell’elenco dei campi disponibili per visualizzarli nelle colonne di output.

   ![Dati per aggiungere il passaggio che elenca i campi dei destinatari come campi disponibili e le colonne di output scelte, inclusa la società.](assets/wf_add_data_field_selection.png){width="70%" align="center" zoomable="yes"}

   Puoi aggiungere:

   * Un campo calcolato in base ai dati ottenuti dalla popolazione target o a un aggregato (numero di acquisti in sospeso nell’ultimo mese, importo medio di una ricevuta, ecc.). Ad esempio, vai a [Seleziona dati](targeting-workflows.md).
   * Nuovo campo creato con il pulsante **[!UICONTROL Add]** a destra dell&#39;elenco delle colonne di output.

     Puoi anche aggiungere una raccolta di informazioni, ad esempio un elenco di contratti, le ultime 5 consegne e così via. Le raccolte coincidono con campi che possono avere più valori per lo stesso profilo (relazione 1-N). Per ulteriori informazioni, consulta [Modifica dati aggiuntivi](targeting-workflows.md#edit-additional-data).

Per aggiungere una raccolta di informazioni collegate a una popolazione target:

1. Al primo passaggio della procedura guidata, selezionare l&#39;opzione **[!UICONTROL Data linked to the filtering dimension]**:
1. Selezionare la tabella contenente le informazioni da raccogliere e fare clic su **[!UICONTROL Next]**.

   ![Selezionare i campi per aggiungere il passaggio con i dati collegati alla dimensione filtro selezionata e a una struttura di tabelle collegate.](assets/wf_add_data_linked_table.png){width="70%" align="center" zoomable="yes"}

1. Se necessario, specificare il numero di elementi della raccolta da mantenere selezionando uno dei valori nel campo **[!UICONTROL Data collected]**. Per impostazione predefinita, tutte le righe della raccolta vengono recuperate e quindi filtrate in base alle condizioni specificate al passaggio successivo.

   * Se un singolo elemento della raccolta coincide con le condizioni di filtro per questa raccolta, selezionare **[!UICONTROL Single row]** nel campo **[!UICONTROL Data collected]**.

     >[!IMPORTANT]
     >
     >Questa modalità ottimizza la query SQL generata grazie a una giunzione diretta sugli elementi di raccolta.
     >
     >Se la condizione iniziale non viene rispettata, il risultato potrebbe essere difettoso (linee mancanti o sovrapposte).

   * Se si sceglie di recuperare più righe (**[!UICONTROL Limit the line count]**), è possibile specificare il numero di righe da raccogliere.
   * Se le colonne raccolte contengono aggregati, ad esempio il numero di errori dichiarati, la spesa media in un sito e così via, è possibile utilizzare il valore **[!UICONTROL Aggregates]**.

   ![Passaggio dei parametri generali con l&#39;elenco Dati raccolti aperto: Tutte le righe, Limita il conteggio delle righe, Aggregati, Unisci.](assets/query_add_collection_param.png){width="70%" align="center" zoomable="yes"}

1. Specifica la sottoselezione della raccolta.

   ![Passaggio filtro per la raccolta con le condizioni L&#39;etichetta contiene le offerte e la data di creazione dopo una data specificata.](assets/query_add_columns_collection_filter.png){width="70%" align="center" zoomable="yes"}

1. Se è stata selezionata l&#39;opzione **[!UICONTROL Limit the line count]**, definire l&#39;ordine in cui filtrare i dati raccolti. Quando il numero di righe raccolte è superiore al numero di righe che si è specificato di mantenere, l&#39;ordine di filtraggio consente di specificare quali righe mantenere.

## Esempio: targeting su attributi di destinatari semplici {#example--targeting-on-simple-recipient-attributes}

Nell’esempio che segue, l’interrogazione mira a individuare gli uomini di età compresa tra i 18 e i 30 anni che vivono in Francia. Questa query verrà utilizzata in un flusso di lavoro che, ad esempio, mira a renderle un’offerta esclusiva.

>[!NOTE]
>
>Ulteriori esempi di query sono presentati in [Eseguire una query sulla tabella dei destinatari](querying-recipient-table.md).

1. Assegna un nome alla query, quindi seleziona il collegamento **[!UICONTROL Edit query...]**.
1. Selezionare **[!UICONTROL Filtering conditions]** nell&#39;elenco dei tipi di filtro disponibili.
1. Inserire i diversi criteri per il target proposto. I criteri di seguito vengono combinati utilizzando l’opzione E. Per essere inclusi nella selezione, i destinatari dovranno soddisfare le quattro condizioni seguenti:

   * Destinatari il cui titolo è &quot;Sig.&quot; (è possibile trovare anche utilizzando il campo **Genere** e selezionando **Maschio** come valore).
   * Destinatari di età inferiore a 30 anni.
   * Destinatari di età superiore a 18 anni.
   * Destinatari che vivono in Francia.

   ![Filtro query con genere uguale a maschio, età compresa tra 18 e 30 anni e area Stati Uniti uguale a ovest.](assets/query_example.png){width="70%" align="center" zoomable="yes"}

   È possibile visualizzare il codice SQL corrispondente alla combinazione di criteri:

   ![Query SQL nativa generata dai criteri di filtro in base a genere, età e area geografica.](assets/query_example_sql.png){width="70%" align="center" zoomable="yes"}

1. Per verificare che il criterio sia corretto, visualizza in anteprima i destinatari che corrispondono alla query nella scheda pertinente:

   ![Scheda Anteprima della query che elenca tre destinatari corrispondenti, con un conteggio di 3.](assets/query_example_preview.png){width="70%" align="center" zoomable="yes"}

1. Salvare i filtri per poterli riutilizzare in un secondo momento facendo clic su **[!UICONTROL Finish]** > **[!UICONTROL OK]**.
1. Continua a modificare il flusso di lavoro aggiungendovi altre attività. Una volta avviato e completato il passaggio di query precedente, verrà visualizzato il numero di destinatari trovati. È possibile visualizzare ulteriori dettagli utilizzando il menu a comparsa del mouse (fare clic con il pulsante destro del mouse sulla transizione > **[!UICONTROL Display the target...]**).

   ![Attività query flusso di lavoro con una transizione in uscita etichettata 3 - Risultato che mostra il numero di destinatari trovati.](assets/query_example_result.png){width="70%" align="center" zoomable="yes"}

## Parametri di output {#output-parameters}

* tableName
* schema
* recCount

Questo set di tre valori identifica la popolazione target della query. **[!UICONTROL tableName]** è il nome della tabella che registra gli identificatori di destinazione, **[!UICONTROL schema]** è lo schema della popolazione (in genere nms:recipient) e **[!UICONTROL recCount]** è il numero di elementi nella tabella.

Questo valore è lo schema della tabella di lavoro. Questo parametro è valido per tutte le transizioni con **[!UICONTROL tableName]** e **[!UICONTROL schema]**.

## Ottimizzazione delle query {#optimizing-queries}

La sezione seguente fornisce le best practice per ottimizzare le query in esecuzione su Adobe Campaign al fine di limitare il carico di lavoro sul database e migliorare l’esperienza utente.

### Join e indici {#joins-and-indexes}

* Le query efficienti si basano sugli indici.
* Utilizzare un indice per tutti i join.
* La definizione dei collegamenti nello schema determinerà le condizioni di join. La tabella collegata deve avere un indice univoco sulla chiave primaria e il join deve trovarsi su questo campo.
* Eseguire join definendo chiavi in campi numerici anziché campi stringa.
* Evitare di eseguire outer join. Se possibile, utilizza il record ID zero per ottenere la funzionalità outer join.
* Utilizza il tipo di dati corretto per i join.

  Verificare che la clausola `where` sia dello stesso tipo del campo.

  Errore comune: `iBlacklist='3'` dove `iBlacklist` è un campo numerico e `3` indica un valore di testo.

  Assicurati di sapere quale sarà il piano di esecuzione della query. Evita scansioni complete delle tabelle, in particolare per query in tempo reale o quasi query in tempo reale in esecuzione ogni minuto.

### Funzioni {#functions}

* Attenzione a funzioni come `Lower(...)`. Quando si utilizza la funzione Lower, non viene utilizzato Index.
* Controlla attentamente le query utilizzando l’istruzione &quot;like&quot; o le istruzioni &quot;upper&quot; o &quot;lower&quot;. Applica &quot;Upper&quot; all&#39;input dell&#39;utente, non al campo del database.

### Filtrare le dimensioni {#filtering-dimensions}

Utilizza la dimensione di filtro della query invece di utilizzare l’operatore &quot;esiste come&quot;.

![Esistono condizioni di filtro tramite i registri di consegna dei destinatari (broadLog), ad esempio, con il nome interno uguale a una consegna.](assets/optimize-queries-filtering.png){width="70%" align="center" zoomable="yes"}

Nelle query, le condizioni &quot;esiste come&quot; nei filtri non sono efficienti. Equivale a una sottoquery in SQL:

`select iRecipientId from nmsRecipient where iRecipientId IN (select iRecipientId from nmsBroadLog where (...))`

La best practice prevede invece di utilizzare la dimensione di filtro della query:

![Dimensione di targeting Destinatari con la dimensione di filtro impostata sui registri di consegna dei destinatari.](assets/optimize-queries-filtering2.png){width="70%" align="center" zoomable="yes"}

L&#39;equivalente della dimensione di filtro in SQL è l&#39;inner join:

`select iRecipientId from nmsRecipient INNER JOIN nmsBroadLog ON (...)`

Per ulteriori informazioni sul filtro delle dimensioni, consulta [Creare un flusso di lavoro](build-a-workflow.md).

### Architettura {#architecture}

* Crea una piattaforma di sviluppo con volumi, parametri e architettura simili a quelli della piattaforma di produzione.
* Utilizza gli stessi valori per gli ambienti di sviluppo e produzione. Per quanto possibile, utilizza lo stesso:

  * Sistema operativo,
  * Versione,
  * Dati,
  * Applicazione,
  * Volumi.

  >[!NOTE]
  >
  >Una funzione che funziona in un ambiente di sviluppo potrebbe non funzionare in un ambiente di produzione in cui i dati potrebbero essere diversi. Cercare di individuare le principali differenze per anticipare i rischi e preparare soluzioni.

* Creare configurazioni corrispondenti ai volumi di destinazione. Volumi di grandi dimensioni richiedono configurazioni specifiche. Una configurazione che ha funzionato per 100.000 destinatari potrebbe non funzionare per 10.000.000 di destinatari.

  Considera come il sistema si ridimensionerà quando andrà in diretta. Solo perché qualcosa funziona su piccola scala non significa che sarà adatto con volumi maggiori. Le prove devono essere eseguite con volumi simili al volume in produzione. È inoltre necessario valutare l’effetto delle modifiche nei volumi (numero di chiamate, dimensioni del database) nelle ore di picco, nei giorni di picco e per tutta la durata del progetto.
