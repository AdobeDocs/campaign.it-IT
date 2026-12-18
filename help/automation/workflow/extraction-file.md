---
product: campaign
title: Estrazione dati (file)
description: Ulteriori informazioni sull’attività del flusso di lavoro Estrazione dati (file)
feature: Workflows, Data Management Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 8510e879-2862-491f-bc52-ca8f56105932
TQID: 'https://experienceleague.adobe.com/ZTuore2mgh5eLsp9YNJJ2Gzh2Np3KAPz57E-LEMGZU4'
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
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '450'
ht-degree: 1%
---
# Estrazione dati (file){#extraction-file}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come assegnare un nome al file di output, selezionare i dati e aggiungere colonne con funzioni di aggregazione e aggiungere un processo di post-elaborazione per comprimere o crittografare i file in modo da poter estrarre i dati da una tabella del flusso di lavoro in un file esterno.

>[!ENDSHADEBOX]

È possibile estrarre dati da una tabella del flusso di lavoro in un file esterno utilizzando l&#39;attività **[!UICONTROL Data extraction (file)]**.

>[!CAUTION]
>
>Questa attività deve sempre avere una transizione in entrata che contiene i dati da estrarre.

Per configurare l’estrazione dei dati, effettua le seguenti operazioni:

1. Specifica il nome del file di output: questo nome può contenere variabili, inserite tramite il pulsante di personalizzazione a destra del campo.
1. Fare clic su **[!UICONTROL Edit the file format...]** per selezionare i dati da estrarre.

   ![Attività di estrazione dati (file) con la finestra Formato file di estrazione aperta dal collegamento Modifica formato file.](assets/s_advuser_extract_file_param.png)

   L&#39;opzione **[!UICONTROL Handle groupings (GROUP BY + HAVING)]** aggiunge un ulteriore passaggio per filtrare il risultato finale dell&#39;aggregato, ad esempio per un determinato tipo di ordine di acquisto, clienti che hanno ordinato più di 10 volte e così via.

1. Se necessario, è possibile aggiungere nuove colonne al file di output, ad esempio il calcolo o l&#39;elaborazione dei risultati. A tale scopo, fare clic sull&#39;icona **[!UICONTROL Add]**.

   ![Finestra Formato file di estrazione con l&#39;icona Aggiungi evidenziata a destra dell&#39;elenco Colonne di output.](assets/s_advuser_extract_file_add_col.png)

   Nella riga aggiuntiva fare clic sull&#39;icona **[!UICONTROL Edit expression]** per definire il contenuto della nuova colonna.

   ![Elenco colonne di output con l&#39;icona Modifica espressione nella colonna Data di creazione.](assets/s_advuser_extract_file_add_exp.png)

   Sarà quindi possibile accedere alla finestra di selezione. Fare clic su **[!UICONTROL Advanced selection]** per scegliere il processo da applicare ai dati.

   ![Campo per selezionare la finestra in cui sono elencati i campi dei destinatari, con il pulsante di selezione Avanzate evidenziato.](assets/s_advuser_extract_file_advanced_selection.png)

   Scegliere la formula desiderata dall&#39;elenco.

   ![Finestra di tipo Formula con l&#39;opzione Elabora su una funzione di aggregazione selezionata e l&#39;opzione Valore massimo selezionata.](assets/s_advuser_extract_file_agregate_values.png)

Puoi definire un post-processo da eseguire durante l’estrazione dei dati, per comprimere o crittografare i file. A questo scopo, è necessario aggiungere il comando desiderato nella scheda **[!UICONTROL Script]** dell&#39;attività.

![Attività di estrazione dati (file) con la scheda Script evidenziata per l&#39;aggiunta di un comando di post-elaborazione.](assets/postprocessing_dataextraction.png)

## Elenco delle funzioni di aggregazione {#list-of-aggregate-functions}

Di seguito è riportato un elenco delle funzioni di aggregazione disponibili:

* **[!UICONTROL Count]** per contare tutti i valori non nulli del campo da aggregare, inclusi i valori duplicati (del campo aggregato),

  **[!UICONTROL Distinct]** per contare il numero totale di valori diversi e non nulli del campo da aggregare (i valori duplicati vengono esclusi prima del calcolo),

* **[!UICONTROL Sum]** per calcolare la somma dei valori di un campo numerico,
* **[!UICONTROL Minimum value]** per calcolare i valori minimi di un campo (numerico o meno),
* **[!UICONTROL Maximum value]** per calcolare i valori massimi di un campo (numerico o meno),
* **[!UICONTROL Average]** per calcolare la media dei valori di un campo numerico.
