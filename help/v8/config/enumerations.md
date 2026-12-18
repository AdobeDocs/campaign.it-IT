---
title: Gestire le enumerazioni
description: Scopri come utilizzare le enumerazioni
feature: Configuration, Application Settings
role: Developer
version: Campaign v8, Campaign Classic v7
level: Intermediate, Experienced
exl-id: 799978e7-025d-4ab0-b198-0e568e4f8ea9
TQID: 'https://experienceleague.adobe.com/xXZIcDJ92-bWCjCvM0LuPPTxFWEwjG9eD6VS8wqv4Ms'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: a14877cc-63b1-41d9-bf0b-5f97cadd0417
    internal-label: Configuration guidelines
  - id: ca3c1dd6-bdd2-41a9-bc5a-e35f5cca9e63
    internal-label: Application settings
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '854'
ht-degree: 1%
---
# Utilizzare le enumerazioni {#enumerations}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come utilizzare i tipi di enumerazioni e impostare la pulizia degli alias in modo da standardizzare i valori dei campi, rendere più coerente l&#39;immissione dei dati e semplificare le query.

>[!ENDSHADEBOX]

Un’enumerazione (detta anche elenco dettagliato) è un elenco predefinito di valori che è possibile utilizzare per compilare determinati campi. Le enumerazioni consentono di standardizzare i valori dei campi, rendendo più coerente l&#39;immissione dei dati e semplificando le query.

Una volta definiti, i valori vengono visualizzati in un elenco a discesa. Un valore può essere selezionato direttamente o immesso utilizzando l’input predittivo, che suggerisce e completa le voci corrispondenti. Alcuni campi includono enumerazioni predefinite; se necessario, è possibile creare enumerazioni aggiuntive.

![Modulo destinatario con elenco a discesa Lingua aperto, in cui sono elencati i valori di enumerazione Inglese, Francese, Italiano, Russo e Spagnolo](assets/enum_values.png)


## Tipi di enumerazioni {#types-of-enum}

Le enumerazioni sono archiviate nella cartella **[!UICONTROL Administration > Platform > Enumerations]** dell&#39;elenco delle cartelle.

![Enumerazioni di accesso](../config/assets/enumerations-menu.png)


Un&#39;enumerazione può essere: **Open**, **System**, **Emoticon** o **Closed**.

* Un&#39;enumerazione **Open** consente agli utenti di aggiungere nuovi valori direttamente nei campi basati su questa enumerazione.
* Un&#39;enumerazione **Closed** ha un elenco fisso di valori che possono essere modificati solo dalla cartella **[!UICONTROL Administration > Platform > Enumerations]** dell&#39;Explorer.
* Enumerazione **Emoticon** utilizzata per aggiornare l&#39;elenco delle emoticon. Ulteriori informazioni
* Un&#39;enumerazione **System** è associata ai campi di sistema e viene fornita con un nome interno.

Per le enumerazioni **Open** e **Closed** sono disponibili opzioni specifiche:

* **Enumerazione semplice** è il tipo standard predefinito.
* L&#39;enumerazione **Alias cleansing** viene utilizzata per armonizzare i valori di enumerazione archiviati nel database. [Ulteriori informazioni](#alias-cleansing)
* **Riservato per il binning** è un&#39;opzione che consente di collegare i valori del cubo a questa enumerazione. [Ulteriori informazioni](../reporting/gs-cubes.md)


## Pulizia alias {#alias-cleansing}

Nei campi di enumerazione è possibile selezionare un valore dall&#39;elenco a discesa o immetterlo manualmente se non disponibile nell&#39;elenco. È possibile aggiungere valori personalizzati all&#39;enumerazione quando l&#39;opzione **[!UICONTROL Open]** è abilitata. Questi valori possono essere standardizzati in seguito tramite la pulizia degli alias, che sostituisce automaticamente le varianti con il termine corretto (ad esempio, convertendo `Adob` in `Adobe`).


>[!CAUTION]
>
>La pulizia dei dati è un&#39;operazione critica che influisce sui valori del database. Adobe Campaign esegue aggiornamenti di massa dei dati, che possono comportare l’eliminazione di determinati valori. Questa operazione è destinata solo agli utenti esperti.

Abilitare l&#39;opzione **[!UICONTROL Alias cleansing]** per utilizzare le funzionalità di pulizia dati per un&#39;enumerazione. Quando questa opzione è selezionata, nella parte inferiore della finestra viene visualizzata la scheda **[!UICONTROL Alias]**.

Quando un utente immette un valore che non esiste in un&#39;enumerazione di pulizia Alias, questo viene aggiunto all&#39;elenco **Valori**. È possibile [creare alias da questi valori](#convert-to-alias) o [creare nuovi alias da zero](#create-alias).

### Creare un alias{#create-alias}

Per creare un alias, eseguire la procedura seguente:

1. Fare clic sul pulsante **[!UICONTROL Add]** della scheda **[!UICONTROL Alias]**.
1. Immettere l&#39;alias da convertire e selezionare il valore da applicare nell&#39;elenco a discesa.

   ![Crea un nuovo alias](assets/new-alias.png)

1. Fai clic su **[!UICONTROL Ok]** e conferma.

1. Salva le modifiche. La sostituzione dei valori viene eseguita dal flusso di lavoro **Pulizia alias** che viene eseguito ogni notte. Consulta [Eseguire la pulizia dei dati](#running-data-cleansing).

Per tutti i campi basati su questa enumerazione, quando un utente immette il valore **Adobe** in un campo &quot;company&quot; (nella console client di Adobe Campaign, in un modulo web), verrà automaticamente sostituito dal valore **Adobe**.

### Convertire un valore errato in un alias{#convert-to-alias}

È inoltre possibile convertire un valore di enumerazione esistente in un alias. Per eseguire questa operazione:

1. Nell&#39;elenco dei valori di un&#39;enumerazione, fare clic con il pulsante destro del mouse e selezionare **[!UICONTROL Actions... > Convert values into aliases...]**.

   ![Convertire un valore in un alias](assets/convert-into-aliases.png)

1. Select i valori da convertire in alias e fare clic su **[!UICONTROL Next]**.
1. Fare clic su **[!UICONTROL Start]** per eseguire la conversione.

   Al termine dell&#39;esecuzione, gli alias vengono aggiunti all&#39;elenco nella scheda **Alias**. È possibile associare un valore corretto per sostituire le voci errate. Per eseguire questa operazione:

1. Select un valore da pulire.
1. Fare clic sul pulsante **Dettagli...**.
1. Select il nuovo valore nell’elenco a discesa.

   ![Crea un nuovo alias](assets/define-new-alias.png)


>[!NOTE]
>
>È possibile tenere traccia delle occorrenze di un alias nella colonna **[!UICONTROL Hits]** nella scheda secondaria **[!UICONTROL Alias]**. Può visualizzare il numero di volte in cui il valore è stato immesso.  [Ulteriori informazioni](#calculate-entry-occurrences).

### Esegui pulizia dati {#running-data-cleansing}

La pulizia dei dati viene eseguita dal flusso di lavoro tecnico **[!UICONTROL Alias cleansing]**. Per impostazione predefinita, viene eseguito su base giornaliera.

La pulizia può essere attivata anche tramite il collegamento **[!UICONTROL Cleanse values...]**.

Il collegamento **[!UICONTROL Advanced parameters...]** consente di impostare la data a partire dalla quale i valori raccolti vengono presi in considerazione.

Fare clic sul pulsante **[!UICONTROL Start]** per eseguire la pulizia dei dati.

### Monitorare le occorrenze {#calculate-entry-occurrences}

Nella scheda secondaria **[!UICONTROL Alias]** di un&#39;enumerazione è possibile visualizzare il numero di occorrenze di un alias tra tutti i valori immessi. Queste informazioni sono una stima e verranno visualizzate nella colonna **[!UICONTROL Hits]**.

>[!CAUTION]
>
>Il calcolo delle occorrenze della voce alias può richiedere molto tempo.
>

Puoi eseguire il calcolo degli hit manualmente tramite il collegamento **[!UICONTROL Cleanse values...]**. A questo scopo, fai clic sul collegamento **[!UICONTROL Advanced parameters...]** e seleziona le opzioni.

* **[!UICONTROL Update the number of alias hits]**: consente di aggiornare gli hit già calcolati in base alla data immessa.
* **[!UICONTROL Recalculate the number of alias hits from the start]**: consente di eseguire calcoli sull&#39;intera piattaforma Adobe Campaign.

Puoi anche creare un flusso di lavoro dedicato per consentire l’esecuzione automatica del calcolo per un determinato periodo, ad esempio una volta alla settimana.

Per eseguire questa operazione, creare una copia del flusso di lavoro **[!UICONTROL Alias cleansing]**, modificare la pianificazione e utilizzare le impostazioni seguenti nell&#39;attività **[!UICONTROL Enumeration value cleansing]**:

* **-updateHits** per aggiornare il numero di hit alias,
* **-updateHits:full** per ricalcolare tutti gli hit alias.
