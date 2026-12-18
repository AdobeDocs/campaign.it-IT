---
title: Utilizzare Campaign e Adobe Analytics
description: Scopri come integrare Campaign e Analytics
feature: Analytics Integration, Reporting
role: Admin, User
level: Beginner
exl-id: 11370fb6-e192-4626-944e-b80a7496e50d
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/AdMAot4jNWYNIbQVxEYvvodsffQ-kc405Dk8D5FwHFk'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
subfeature_v2:
  - id: cbcf4d90-26be-46e2-b16a-aebc529dc41e
    internal-label: Analytics integration
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1873'
ht-degree: 43%
---
# Utilizzare Campaign e Adobe Analytics {#ac-aa}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come creare una suite di rapporti, variabili di conversione, eventi di successo e una classificazione impostata in Adobe Analytics, quindi configura l&#39;account esterno di Campaign in modo da poter inviare gli indicatori e gli attributi della campagna e-mail ad Adobe Analytics.

>[!ENDSHADEBOX]

Puoi configurare Adobe Analytics per integrare Campaign e Analytics.

Questa integrazione consente ad Adobe Campaign e Adobe Analytics di interagire tramite il componente aggiuntivo **Connettori di analisi web**. Questa integrazione invia ad Adobe Analytics indicatori e attributi delle campagne e-mail consegnate da Adobe Campaign.

>[!NOTE]
>
>In qualità di utente di Managed Cloud Services, [contatta Adobe](../start/campaign-faq-comprehensive.md#support) per collegare Campaign con [!DNL Adobe CX Enterprise] servizi e soluzioni. Il componente aggiuntivo Connettore Web Analytics deve essere installato nell’ambiente tramite il pacchetto dedicato.

Utilizzando il connettore Adobe Analytics, Adobe Campaign ha un modo di misurare il pubblico Internet (analisi web). Gli strumenti di analisi web consentono ad Adobe Campaign di inoltrare indicatori e attributi della campagna ad Analytics.

Il perimetro di azione di ciascun utensile è il seguente:

* **Adobe Analytics** contrassegna le campagne e-mail avviate con Adobe Campaign

* **Adobe Campaign** invia gli indicatori e gli attributi della campagna al connettore, che a sua volta li inoltra allo strumento di analisi web


>[!CAUTION]
>
>Il connettore Adobe Analytics non è compatibile con la messaggistica transazionale (Centro messaggi).

Per impostare la connessione Campaign-Analytics, è necessario eseguire le operazioni seguenti:

1. [Creare la suite di rapporti in Adobe Analytics](#report-suite-analytics)
1. [Configurare le variabili di conversione e gli eventi di successo](#configure-conversion-success)
1. [Creare un set di classificazione](#create-classification-set)
1. [Configurare l’account esterno in Adobe Campaign](#external-account-ac)

## Creare la suite di rapporti di Analytics {#report-suite-analytics}

Per creare **[!UICONTROL Report suite]** in [!DNL Adobe Analytics], eseguire la procedura seguente:

1. Da [!DNL Adobe Analytics], seleziona la **[!UICONTROL Admin tab]** e fai clic su **[!UICONTROL All admin]**.

   ![Menu di amministrazione di Adobe Analytics con tutti gli amministratori evidenziati](assets/analytics_connnector_1.png)

1. Fai clic su **[!UICONTROL Report suites]**.

   ![Pagina di amministrazione in Adobe Analytics con il collegamento Suite di rapporti evidenziato](assets/analytics_connnector_2.png)

1. Dalla pagina **[!UICONTROL Report suite manager]**, fai clic su **[!UICONTROL Create new]** e quindi su **[!UICONTROL Report suite]**.

   Per la procedura dettagliata sulla creazione di **[!UICONTROL Report suite]**, consulta [Documentazione di Adobe Analytics](https://experienceleague.adobe.com/it/docs/analytics/admin/admin-tools/manage-report-suites/c-new-report-suite/t-create-a-report-suite#prerequisites){target="_blank"}.

   ![Report Suite Manager con il menu Crea nuovo aperto e l&#39;opzione Report Suite](assets/analytics_connnector_3.png)

1. Seleziona un modello.

1. Configura la nuova suite di rapporti con le seguenti informazioni:

   * **[!UICONTROL Report Suite ID]**
   * **[!UICONTROL Site Title]**
   * **[!UICONTROL Time Zone]**
   * **[!UICONTROL Go Live Date]**
   * **[!UICONTROL Estimated Page Views Per Day]**

   ![Configura il modulo della nuova suite di rapporti con ID, titolo del sito, fuso orario, data di pubblicazione e visualizzazioni di pagina](assets/analytics_connnector_4.png)

1. Una volta configurata, fai clic su **[!UICONTROL Create report suite]**.

## Configurare le variabili di conversione e gli eventi di successo {#configure-conversion-success}

Dopo aver creato la **[!UICONTROL Report suite]**, è necessario configurare **[!UICONTROL Conversion variables]** e **[!UICONTROL Success events]** come segue:

1. Seleziona la **[!UICONTROL Report suite]** configurata in precedenza.

1. Dal pulsante **[!UICONTROL Edit settings]**, seleziona **[!UICONTROL Conversion]** > **[!UICONTROL Conversion variables]**.

   ![Menu Modifica impostazioni con Conversione > Variabili di conversione evidenziato](assets/analytics_connnector_5.png)

1. Fai clic su **[!UICONTROL Add new]** per creare gli identificatori necessari per misurare l’impatto della campagna e-mail, ovvero il nome della campagna interna (cid) e l’ID della tabella iNmsBroadlog (bid).

   Per informazioni su come modificare **[!UICONTROL Conversion variables]**, consulta questa [documentazione di Adobe Analytics](https://experienceleague.adobe.com/docs/analytics/admin/admin-tools/conversion-variables/t-conversion-variables-admin.html?lang=it#admin-tools){target="_blank"}.

   ![Elenco delle variabili di conversione con eVar 5 denominato ID campagna e eVar 6 denominato ID Broadlog](assets/analytics_connnector_6.png)

1. Al termine della configurazione, fai clic su **[!UICONTROL Save]**.

1. Quindi, per creare **[!UICONTROL Success events]**, seleziona **[!UICONTROL Conversion]** > **[!UICONTROL Success events]** dal pulsante **[!UICONTROL Edit settings]**.

   ![Menu Modifica impostazioni con Conversione > Eventi di successo evidenziato](assets/analytics_connnector_7.png)

1. Fai clic su **[!UICONTROL Add new]** per configurare i seguenti **[!UICONTROL Success events]**:

   * **[!UICONTROL Clicked]**
   * **[!UICONTROL Opened]**
   * **[!UICONTROL Person clicks]**
   * **[!UICONTROL Processed]**
   * **[!UICONTROL Scheduled]**
   * **[!UICONTROL Sent]**
   * **[!UICONTROL Total bounces]**
   * **[!UICONTROL Unique Clicks]**
   * **[!UICONTROL Unique Opens]**
   * **[!UICONTROL Unsubscribed]**

   Per informazioni su come configurare **[!UICONTROL Success events]**, consulta questa [documentazione di Adobe Analytics](https://experienceleague.adobe.com/docs/analytics/admin/admin-tools/manage-report-suites/edit-report-suite/conversion-variables/success-event.html?lang=it)

   ![Elenco eventi di successo personalizzati con eventi da 7 a 16 abilitati: clic, aperti, inviati, annullati](assets/analytics_connnector_8.png)

1. Al termine della configurazione, fai clic su **[!UICONTROL Save]**.

## Creare un set di classificazione {#create-classification-set}

A partire dalla migrazione all&#39;API di Adobe Analytics 2.0, prima di configurare l&#39;account esterno in Campaign è necessario creare anche **[!UICONTROL Classification set]** in Adobe Analytics. Questo set di classificazione collega la variabile di conversione appena creata (il nome della campagna interna) alla suite di rapporti, in modo che Campaign possa individuarla e utilizzarla automaticamente al momento di configurare l’account esterno nel passaggio successivo.

Per creare il set di classificazione:

1. Dalla barra dei menu superiore di [!DNL Adobe Analytics], seleziona **[!UICONTROL Components]** > **[!UICONTROL Classification sets]**, quindi fai clic su **[!UICONTROL New]**.

   ![Menu Componenti Adobe Analytics con i set di classificazione evidenziati](assets/analytics_connnector_16.png)

1. Nella finestra di dialogo **[!UICONTROL Add New Classification Set]**:

   ![Finestra di dialogo Aggiungi nuovo set di classificazione con nome, tipo primario, notifiche e sottoscrizione suite di rapporti](assets/analytics_connnector_17.png)

   * Immetti **[!UICONTROL Name]** per il set di classificazione.
   * Imposta **[!UICONTROL Type]** su **[!UICONTROL Primary]**.
   * In **[!UICONTROL Job notifications]**, scegli gli utenti a cui inviare la notifica relativa al completamento o al fallimento dei processi del set di classificazione e fornisci gli indirizzi e-mail corrispondenti.
   * In **[!UICONTROL Subscriptions]**, seleziona la suite di rapporti e la variabile di conversione create per il nome della campagna interna nel passaggio precedente.

1. Fai clic su **[!UICONTROL Save]**.

Per ulteriori informazioni sui set di classificazione, consulta la [documentazione di Adobe Analytics](https://experienceleague.adobe.com/it/docs/analytics/components/classifications/sets/create-set){target="_blank"}.

Quando la suite di rapporti, le variabili di conversione, gli eventi di successo e il set di classificazione sono configurati, sarà necessario configurare **[!UICONTROL External accounts]** in Adobe Campaign.

## Configurare l’account esterno di Campaign {#external-account-ac}

Ora devi configurare l’account esterno **[!UICONTROL Web Analytics]** in Adobe Campaign per abilitare la sincronizzazione tra le due soluzioni.

Nota che se uno dei **[!UICONTROL Report suite]**, **[!UICONTROL Conversion variables]** o **[!UICONTROL Success events]** non è visibile durante la configurazione dell’account esterno, significa che manca un’autorizzazione per questo componente appena creato nel **[!UICONTROL Product profile]** associato all’utente.

Per ulteriori informazioni, consulta la pagina [Profili di prodotto per Adobe Analytics](https://experienceleague.adobe.com/docs/analytics/admin/admin-console/permissions/product-profile.html?lang=it#product-profile-admins){target="_blank"}.

1. Selezionare la cartella **[!UICONTROL Administration]** > **[!UICONTROL Platform]** > **[!UICONTROL External accounts]** della struttura Adobe Campaign Explorer e fare clic su **[!UICONTROL New]**.

   ![Elenco account esterni in Esplora campagne con il pulsante Nuovo indicato](assets/analytics_connnector_9.png)

1. Utilizza l’elenco a discesa per selezionare il tipo **[!UICONTROL Web Analytics]** e **[!UICONTROL Adobe Analytics]** dal menu a discesa **[!UICONTROL Integration]**.

   ![Nuovo account esterno con tipo Web Analytics e integrazione Adobe Analytics, collegamento Configura](assets/analytics_connnector_10.png)

1. Fai clic su **[!UICONTROL Configure]** accanto al menu a discesa **[!UICONTROL Integration]**.

1. Dalla finestra **[!UICONTROL Configure Analytics integration]**, mappa il tuo account esterno con la suite di rapporti creata in precedenza, fornendo le seguenti informazioni:

   * **[!UICONTROL E-Mail]**
   * **[!UICONTROL IMS Org]**
   * **[!UICONTROL Analytics Company]**
   * **[!UICONTROL Report Suite]**


1. Dalla categoria **[!UICONTROL eVars]**, mappa le due **[!UICONTROL Conversion variables]** configurate in [!DNL Adobe Analytics].

   >[!NOTE]
   >
   >I campi ID campagna e ID Broadlog vengono raccolti tramite JavaScript nella pagina di destinazione o tramite le regole di elaborazione. [Ulteriori informazioni sulle regole di elaborazione](https://experienceleague.adobe.com/it/docs/analytics/admin/admin-tools/manage-report-suites/edit-report-suite/report-suite-general/c-processing-rules/processing-rules)

   ![Configurare l&#39;integrazione con la suite di rapporti di mappatura della scheda Adobe Analytics, eVar ed eventi di successo](assets/analytics_connnector_11.png)

1. Dalla categoria **[!UICONTROL Events]**, mappa i dieci **[!UICONTROL Success events]** configurati in [!DNL Adobe Analytics].

1. Al termine della configurazione, fai clic su **[!UICONTROL Submit]**. Adobe Campaign creerà una **[!UICONTROL Data source]**, **[!UICONTROL Calculated metrics]**, **[!UICONTROL Remarketing segments]** e **[!UICONTROL Classifications]** nella **[!UICONTROL Report Suite]** mappata di Analytics.

   Al termine della sincronizzazione tra [!DNL Adobe Analytics] e Adobe Campaign, puoi chiudere la finestra.

1. Le impostazioni possono essere visualizzate dalla scheda **[!UICONTROL Data Settings]** della finestra **[!UICONTROL Configure Analytics integration]**.

   Utilizzando il pulsante **[!UICONTROL Sync]**, [!DNL Adobe Campaign] sincronizzerà le modifiche al nome effettuate in [!DNL Adobe Analytics]. Se il componente viene eliminato in [!DNL Adobe Analytics], il componente verrà barrato in [!DNL Adobe Campaign] o visualizzato con un messaggio **non trovato**.

   ![Scheda Impostazioni dati in cui sono elencati eVar di integrazione, eventi e classificazioni con pulsante Sincronizza](assets/analytics_connnector_12.png)

   >[!NOTE]
   >
   > Non è possibile aggiungere o rimuovere segmenti in questa versione di Campaign v8.

1. Dall’**[!UICONTROL External account]**, fai clic sul collegamento **[!UICONTROL Enrich the formula...]** per modificare la formula di calcolo dell’URL per specificare le informazioni sull’integrazione dello strumento di analisi web (ID campagna) e i domini dei siti di cui è necessario tenere traccia dell’attività.

   ![Account esterno con il collegamento Arricchisci formula evidenziato](assets/analytics_connnector_13.png)

1. Specifica i nomi di dominio dei siti.

   ![Arricchimento della formula di calcolo per la finestra di dialogo degli URL tracciati con il campo Dominio](assets/analytics_connnector_14.png)

1. Fai clic su **[!UICONTROL Next]** e assicurati che i nomi di dominio siano stati salvati.

   ![Editor formula di calcolo con l&#39;opzione Overload the formula e lo script di tracciamento](assets/analytics_connnector_15.png)

1. Se necessario, è possibile sovraccaricare la formula di calcolo. A questo scopo, seleziona la casella e modifica la formula direttamente nella finestra.

   >[!IMPORTANT]
   >
   >Questa modalità di configurazione è riservata agli utenti esperti: eventuali errori in questa formula possono causare consegne e-mail interrotte.

1. La scheda **[!UICONTROL Advanced]** ti consente di configurare o modificare le impostazioni tecniche.

   * **[!UICONTROL Lifespan]**: consente di specificare il ritardo (in giorni) dopo il quale gli eventi web vengono recuperati in Adobe Campaign dai flussi di lavoro tecnici. Predefinito: 180 giorni.
   * **[!UICONTROL Persistence]**: consente di specificare il periodo durante il quale tutti gli eventi web (ad esempio, un acquisto) possono essere attribuiti a una campagna di remarketing. Impostazione predefinita: 7 giorni.

>[!NOTE]
>
>Se utilizzi diversi strumenti di misurazione del pubblico, puoi selezionare **[!UICONTROL Other]** nell’elenco a discesa **[!UICONTROL Partners]** durante la creazione dell’account esterno. Puoi fare riferimento a un solo account esterno nelle proprietà di consegna: sarà quindi necessario adattare la formula degli URL tracciati aggiungendo i parametri previsti dallo strumento di misurazione Adobe e da tutti gli altri strumenti di misurazione utilizzati.

## Flusso di lavoro tecnico dei processi di analisi web {#technical-workflows-of-web-analytics-processes}

Lo scambio di dati tra Adobe Campaign e Adobe Analytics viene gestito da un flusso di lavoro tecnico in esecuzione come attività in background.

Questo flusso di lavoro è disponibile nella struttura di Esplora campagne, nella cartella **[!UICONTROL Administration]** > **[!UICONTROL Production]** > **[!UICONTROL Technical workflows]** > **[!UICONTROL Web analytics process]**.

![Flusso di lavoro tecnico per il processo di Web Analytics con passaggi di invio di segnali, calcoli delta e indicatori](assets/webanalytics_workflows.png)

Il flusso di lavoro **[!UICONTROL Sending of indicators and campaign attributes]** consente di inviare gli indicatori della campagna e-mail tramite Adobe Campaign a [!DNL CX Enterprise] utilizzando il connettore Adobe Analytics. Questo flusso di lavoro viene attivato alle 4 del mattino ogni giorno e possono essere necessarie 24 ore per l’invio dei dati ad Analytics.

Tieni presente che questo flusso di lavoro non deve essere riavviato altrimenti invierà nuovamente tutti i dati precedenti che possono distorcere i risultati di Analytics.

Gli indicatori interessati sono i seguenti:

* **[!UICONTROL Messages to deliver]** (@toDeliver)
* **[!UICONTROL Processed]** (@processed)
* **[!UICONTROL Success]** (@success)
* **[!UICONTROL Total count of opens]** (@totalRecipientOpen)
* **[!UICONTROL Recipients who have opened]** (@recipientOpen)
* **[!UICONTROL Total number of recipients who clicked]** (@totalRecipientClick)
* **[!UICONTROL People who clicked]** (@personClick)
* **[!UICONTROL Number of distinct clicks]** (@recipientClick)
* **[!UICONTROL Opt-Out]** (@optOut)
* **[!UICONTROL Errors]** (@error)

>[!NOTE]
>
>I dati inviati sono il delta basato sull’ultima istantanea che può portare a valori negativi nei dati della metrica.

Gli attributi inviati sono i seguenti:

* **[!UICONTROL Internal name]** (@internalName)
* **[!UICONTROL Label]** (@label)
* **[!UICONTROL Label]** (operation/@label): solo se il pacchetto **Campaign** è installato
* **[!UICONTROL Nature]** (operation/@nature): solo se il pacchetto **Campaign** è installato
* **[!UICONTROL Tag 1]** (webAnalytics/@tag1)
* **[!UICONTROL Tag 2]** (webAnalytics/@tag2)
* **[!UICONTROL Tag 3]** (webAnalytics/@tag3)
* **[!UICONTROL Contact date]** (scheduling/@contactDate)

## Tracciare le consegne {#tracking-deliveries-in-adobe-campaign}

Affinché [!DNL CX Enterprise] possa monitorare l&#39;attività sui siti una volta inviata la consegna da Adobe Campaign, è necessario fare riferimento al connettore corrispondente nelle proprietà di consegna. A questo scopo, esegui i seguenti passaggi:

1. Apri la consegna della campagna da tracciare.

   ![Recapito e-mail in un flusso di lavoro della campagna con una freccia al pulsante Proprietà consegna](assets/webanalytics_delivery_properties_003.png)

1. Apri le proprietà di consegna.
1. Vai alla scheda **[!UICONTROL Web Analytics]** e seleziona l’account esterno creato in precedenza. Consulta [Configurare l&#39;account esterno in Adobe Campaign](#external-account-ac).

   ![Scheda Web Analytics delle proprietà di consegna con l&#39;elenco degli account Web Analytics che mostra l&#39;integrazione di Adobe Analytics](assets/webanalytics_delivery_properties_002.png)

1. Ora puoi inviare la consegna e accedere al relativo rapporto in Adobe Analytics.


## Creare una campagna di remarketing {#create-a-re-marketing-campaign}

Per preparare la campagna di remarketing, è sufficiente creare modelli di consegna da utilizzare per campagne di tipo remarketing. Quindi configura la tua campagna di remarketing e collegala a un segmento. Ogni segmento deve avere una campagna di remarketing diversa.

Le campagne di remarketing vengono avviate automaticamente una volta che Adobe Campaign ha completato il recupero dei segmenti analizzando il comportamento delle persone target della campagna iniziale. In caso di abbandono del carrello o di visualizzazione del prodotto senza un acquisto, viene inviata una consegna ai destinatari interessati affinché la loro navigazione sul sito finalizzi il loro acquisto.

Adobe Campaign fornisce modelli di consegna personalizzati su cui puoi utilizzare o basarti per preparare le campagne.

1. Dalla cartella **[!UICONTROL Explorer]**, vai alla cartella **[!UICONTROL Resources]** > **[!UICONTROL Templates]** > **[!UICONTROL Delivery templates]** della struttura Adobe Campaign.
1. Duplica il modello **[!UICONTROL Email delivery (re-marketing)]** o gli esempi di modelli di remarketing offerti da Adobe Campaign.
1. Personalizza il modello in base alle tue esigenze e salvalo.
1. Crea una nuova campagna e seleziona il modello **[!UICONTROL Re-marketing campaign]** dall’elenco a discesa.
1. Fai clic sul collegamento **[!UICONTROL Configure...]** per specificare il segmento e il modello di consegna collegati alla campagna.
1. Select l&#39;account Analytics e[esterno](#external-account-ac) e il segmento interessato.
1. Seleziona il modello di consegna da utilizzare per la campagna di remarketing, quindi fai clic su **[!UICONTROL Finish]** per chiudere la finestra.
1. Fai clic su **[!UICONTROL OK]** per chiudere la finestra della campagna.

Il rapporto **[!UICONTROL Re-marketing efficiency]** è accessibile tramite la pagina dei report globali. Ti consente di visualizzare il numero di contatti convertiti (ovvero che hanno acquistato qualcosa) in relazione al numero di abbandoni del carrello a seguito della campagna di remarketing Adobe Campaign. Il tasso di conversione viene calcolato per settimana, mese o dall’inizio della sincronizzazione tra Adobe Campaign e Adobe Analytics.

**Argomenti correlati**

* [Campaign - Integrazione con Experience Cloud Triggers](ac-triggers.md)
