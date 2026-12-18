---
product: campaign
title: Caricamento dati (file)
description: Ulteriori informazioni sull’attività del flusso di lavoro Caricamento dati (file)
feature: Workflows, Data Management Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 10351620-115c-4bd8-b216-e5ad6f205ef3
TQID: 'https://experienceleague.adobe.com/XM-wH6gqH3EvqBp0qMShsy76VheGg1w6kul8Ui4f-pc'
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
  - id: 97f7b899-98c8-5133-9446-bfaf99a51b9f
    internal-label: Data Management Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1325'
ht-degree: 11%
---
# Caricamento dati (file){#data-loading-file}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come pre-elaborare i file, definire il formato del file e aggiornare il database da un file raccolto in modo da poter accedere direttamente a un&#39;origine di dati esterni e utilizzarla in Adobe Campaign.

>[!ENDSHADEBOX]

## Utilizzo {#use}

L&#39;attività **[!UICONTROL Data loading (File)]** ti consente di accedere direttamente a un&#39;origine di dati esterni e di utilizzarla in Adobe Campaign. Infatti, tutti i dati necessari per le operazioni di targeting non sempre si trovano nel database di Adobe Campaign: possono essere resi disponibili in file esterni.

Il file da caricare può essere specificato dalla transizione o calcolato durante l’esecuzione di questa attività. Ad esempio, può essere l’elenco dei 10 prodotti preferiti di un cliente i cui acquisti vengono gestiti in un database esterno.

La sezione superiore della finestra di configurazione per questa attività ti consente di definire il formato del file. A questo scopo, utilizza un file di esempio con lo stesso formato di quello da importare. Questo file può essere archiviato localmente o sul server.

>[!CAUTION]
>
>Sono supportati solo i file con struttura &quot;flat&quot; (ad esempio CSV, TXT, ecc.). Non è consigliabile utilizzare il formato XML. Con la console client, puoi caricare file fino a una dimensione massima di 150 MB. Nell’interfaccia utente web, l’attività Load file ha un limite di 50 MB. [Ulteriori informazioni](https://experienceleague.adobe.com/docs/campaign-web/v8/wf/design-workflows/load-file.html?lang=it){target="_blank"}

![Attività di caricamento dati (file) con un file di esempio, anteprima delle colonne, opzioni dei nomi dei file e gestione dei rifiuti.](assets/s_advuser_wf_etl_file.png)

È possibile definire un pre-processo da eseguire durante l&#39;importazione dei file, ad esempio per non dover decomprimere il file sul server (e quindi risparmiare spazio per il file decompresso) ma per includere la decompressione nell&#39;elaborazione dei file. Selezionare l&#39;opzione **[!UICONTROL Pre-process the file]** e scegliere una delle tre opzioni seguenti: **[!UICONTROL None]**, **[!UICONTROL Decompression]** (zcat) o **[!UICONTROL Decrypt]** (gpg).

![Caricamento dei dati (file) con il file di pre-elaborazione selezionato e l&#39;elenco dei comandi: Nessuno, Decompressione, Decrittografia.](assets/preprocessing-dataloading.png)

>[!IMPORTANT]
>
>Non è possibile decomprimere file compressi di dimensioni superiori a 4 Gb.

## Definizione del formato del file {#defining-the-file-format}

Quando si carica un file, il formato colonna viene rilevato automaticamente con i parametri predefiniti per ogni tipo di dati. È possibile modificare questi parametri predefiniti al fine di specificare i processi specifici da applicare ai dati, in particolare in caso di errore o di valore vuoto.

A tale scopo, selezionare **[!UICONTROL Click here to change the file format...]** nella finestra principale dell&#39;attività **[!UICONTROL Data loading (file)]**. Viene visualizzata la finestra dei dettagli del formato.

![Finestra di formato file con impostazioni generali e una tabella Columns con tipo di dati, valori NULL e lunghezza consentiti.](assets/file_loading_columns_format.png)

È quindi possibile modificare la formattazione generale del file e la formattazione di ogni colonna.

La formattazione generale del file consente di definire il modo in cui le colonne verranno riconosciute (codifica file, separatori utilizzati, ecc.).

La formattazione della colonna ti consente di definire il valore di elaborazione di ciascuna colonna:

>[!NOTE]
>
>Puoi aggiungere tutte le colonne che desideri. La lunghezza massima dei valori in ogni colonna è determinata dal tipo di dati scelto.

* **[!UICONTROL Ignore column]**: non elabora questa colonna durante il caricamento dei dati.
* **[!UICONTROL Data type]**: specifica il tipo di dati previsto per ogni colonna.
* **[!UICONTROL Allow NULLs]**: specifica come gestire i valori vuoti.

  * **[!UICONTROL Adobe Campaign default]**: genera un errore solo per i campi numerici, altrimenti inserisce un valore NULL.
  * **[!UICONTROL Empty value allowed]**: autorizza valori vuoti. Pertanto, viene inserito il valore NULL.
  * **[!UICONTROL Always populated]**: se un valore è vuoto, genera un errore.

* **[!UICONTROL Length]**: specifica il numero massimo di caratteri per il tipo di dati **string**.
* **[!UICONTROL Format]**: definisce il formato di data e ora.
* **[!UICONTROL Data transformation]**: definisce se è necessario applicare un processo relativo alle maiuscole/minuscole dei caratteri a una **stringa**.

  * **[!UICONTROL None]**: la stringa importata non è modificata.
  * **[!UICONTROL First letter in upper case]**: la prima lettera di ogni parola della stringa inizia con una maiuscola.
  * **[!UICONTROL Upper case]**: tutti i caratteri nella stringa sono in maiuscolo.
  * **[!UICONTROL Lower case]**: tutti i caratteri nella stringa sono in minuscolo.

* **[!UICONTROL White space management]**: specifica se alcuni spazi devono essere ignorati in una stringa. Il valore **[!UICONTROL Ignore spaces]** consente di ignorare solo gli spazi all&#39;inizio e alla fine di una stringa.
* **[!UICONTROL Error processings]**: definisce il comportamento in caso di errore.

  * **[!UICONTROL Ignore the value]**: il valore viene ignorato. Nel registro di esecuzione del flusso di lavoro viene generato un avviso.
  * **[!UICONTROL Reject line]**: l’intera linea non viene elaborata.
  * **[!UICONTROL Use a default value in case of error]**: sostituisce il valore che causava l’errore con uno predefinito, definito nel campo **[!UICONTROL Default value]**.
  * **[!UICONTROL Reject the line when there is no remapping value]**: l&#39;intera riga viene elaborata solo se è stata definita una mappatura per il valore errato (vedere l&#39;opzione **[!UICONTROL Mapping]** di seguito).
  * **[!UICONTROL Use a default value in case the value is not remapped]**: sostituisce il valore che causava l&#39;errore con un valore predefinito, definito nel campo **[!UICONTROL Default value]**, a meno che non sia stata definita una mappatura per il valore errato (vedere l&#39;opzione **[!UICONTROL Mapping]** di seguito).

* **[!UICONTROL Default value]**: specifica il valore predefinito in base all’elaborazione dell’errore selezionata.
* **[!UICONTROL Mapping]**: questo campo è disponibile solo nella configurazione dei dettagli delle colonne (accessibile tramite un doppio clic o tramite le opzioni a destra dell&#39;elenco delle colonne). Questo trasforma alcuni valori quando vengono importati. Ad esempio, puoi trasformare &quot;tre&quot; in &quot;3&quot;.

## Esempio: raccolta dei dati e caricamento nel database {#example--collecting-data-and-loading-it-in-the-database}

L&#39;esempio seguente consente di raccogliere un file sul server ogni giorno, caricarne il contenuto e aggiornare i dati nel database in base alle informazioni in esso contenute. Il fascicolo da raccogliere contiene informazioni sui clienti che possono aver effettuato acquisti (per un valore superiore o inferiore a 3,000 euro), chiesto un rimborso su un acquisto o visitato il negozio senza acquistare nulla. A seconda di queste informazioni, vari processi verranno applicati al loro profilo nel database.

![Flusso di lavoro con l&#39;agente di raccolta file, caricamento dati (file) e suddivisione, che porta a quattro attività Aggiorna dati per tipo di acquisto.](assets/s_advuser_load_file_sample_0.png)

1. Il raccoglitore di file consente di recuperare i file memorizzati in una directory, a seconda della frequenza specificata.

   La scheda **[!UICONTROL Directory]** contiene informazioni sui file da recuperare. Nel nostro esempio, verranno recuperati tutti i file in formato testo i cui nomi contengono la parola &quot;clienti&quot; e che sono memorizzati nella directory tmp/Adobe/Data/files del server.

   L&#39;utilizzo di **[!UICONTROL File collector]** è descritto nella sezione [Raccoglitore file](file-collector.md).

   ![Scheda Directory dell&#39;agente di raccolta file con una directory del server e il filtro per i file di testo dei clienti.](assets/s_advuser_load_file_sample_1.png)

   La scheda **[!UICONTROL Schedule]** consente di pianificare l&#39;esecuzione dell&#39;agente di raccolta, ovvero di specificare la frequenza con cui verrà verificata la presenza di questi file.

   In questo caso, vogliamo attivare il raccoglitore ogni giorno alle 21.

   ![Scheda Pianificazione dell&#39;agente di raccolta file con l&#39;esecuzione del piano selezionata e il trigger giornaliero delle 21:00, più il pulsante Cambia.](assets/s_advuser_load_file_sample_2.png)

   A tale scopo, fare clic sul pulsante **[!UICONTROL Change...]** situato nella sezione inferiore destra dello strumento di modifica e configurare la pianificazione.

   Per ulteriori informazioni, consulta [Scheduler](scheduler.md).

1. Quindi configura l’attività di caricamento dei dati (file) per indicare come devono essere letti i file raccolti. A questo scopo, seleziona un file di esempio con la stessa struttura dei file da caricare.

   ![Attività di caricamento dati (file) con un file di esempio e un&#39;anteprima dell&#39;evento, cognome, nome e altre colonne.](assets/s_advuser_load_file_sample_3.png)

   In questo caso, il file contiene cinque colonne:

   * la prima colonna contiene un codice che coincide con l’evento: acquisto (più o meno di 3.000 euro), nessun acquisto o rimborso per uno o più acquisti.
   * le quattro colonne seguenti contengono il nome, il cognome, l’e-mail e il numero di account del cliente.

   La configurazione del formato del file da caricare coincide con quella definita durante un’importazione di dati in Adobe Campaign.

1. Nell&#39;attività divisa, specificare i sottoinsiemi da creare, in base al valore della colonna **Event**.

   L’attività Dividi è descritta nella sezione.

   ![Dividi sottoinsieme per Nessun acquisto, con il collegamento Modifica che apre una query in cui il campo Evento è selezionato come espressione.](assets/s_advuser_load_file_sample_4.png)

   Per ogni sottoinsieme, specifica uno dei valori nella colonna **Evento**.

   ![Query della condizione del filtro con l&#39;espressione Evento (Event) uguale a 0 per il sottoinsieme.](assets/s_advuser_load_file_sample_5.png)

   L&#39;attività **[!UICONTROL Split]** conterrà pertanto le seguenti informazioni:

   ![Dividi attività con schede di subset per meno di 3000 acquisti, Nessun acquisto, Restituzione e oltre 3000 acquisti; Nessun acquisto mostrato.](assets/s_advuser_load_file_sample_6.png)

1. Specificare quindi i processi da eseguire per ciascun tipo di popolazione. Nel nostro esempio, andremo a **[!UICONTROL Update the data]** nel database. A questo scopo, inserisci un&#39;attività **[!UICONTROL Update data]** alla fine di ogni transizione in uscita dall&#39;attività divisa.

   L&#39;attività **[!UICONTROL Update data]** è descritta nella sezione [Update data](update-data.md).
