---
product: campaign
title: Utilizzare i modelli di consegna
description: Scopri come creare e utilizzare i modelli di consegna in Campaign
feature: Email, Push, SMS, Direct Mail, Cross Channel Orchestration
role: User
level: Beginner
exl-id: 3a4de36e-ba24-49ec-8113-f32f12c8ecdd
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/bgnDExQAdWAsulXRjLGA46VthqPYWfNZRJ66C4ppF9M'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
  - id: 237333ba-90fa-554c-bc8d-2047e6173477
    internal-label: Cross Channel Orchestration
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: a4657621-810c-498b-8a27-7ced9c176dda
    internal-label: Push notifications
  - id: b1bd1421-1927-4c59-9bc6-ce292360e43b
    internal-label: SMS Messaging
  - id: ede6e1ec-9279-415e-b828-a09735018d48
    internal-label: Direct mail
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1188'
ht-degree: 15%
---
# Utilizzare i modelli di consegna {#work-with-delivery-template}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come duplicare un modello incorporato, convertire una consegna, creare un modello da zero e utilizzare i modelli in modo da poter riutilizzare una configurazione per facilitare e standardizzare l&#39;implementazione.

>[!ENDSHADEBOX]

## Introduzione ai modelli di consegna

Ogni consegna viene creata in base a un modello. Un modello è una configurazione che può essere riutilizzata per facilitare e standardizzare l’implementazione. Puoi utilizzare un modello predefinito o personalizzato.

Un modello può includere impostazioni di configurazione parziali o complete, ad esempio:

* [Regole di tipologia](../../automation/campaign-opt/campaign-typologies.md)
* Indirizzi di invio e risposta
* [blocchi di personalizzazione](../send/personalization-blocks.md) di base
* Collegamenti a [pagine mirror](../send/mirror-page.md) e collegamenti per annullare l&#39;abbonamento
* Contenuto, logo dell’azienda o firma
* Altre proprietà di consegna, ad esempio validità della risorsa, parametri dei nuovi tentativi o impostazioni della quarantena.

![Icona Riproduci per il collegamento video](assets/do-not-localize/how-to-video.png) [Scopri questa funzione nel video](#delivery-template-video)

I modelli di consegna sono archiviati nella cartella **[!UICONTROL Resources > Templates > Delivery templates]** di Explorer. In Adobe Campaign puoi utilizzare due tipi di modelli:

1. Modelli di consegna Adobe Campaign **incorporati**: i modelli incorporati sono disponibili per ogni canale. NON DEVONO essere né modificati né eliminati. Includono una configurazione di base per ogni canale di consegna. In qualità di amministratore, puoi impostare valori predefiniti o limitare alcune funzioni agli utenti finali, ad esempio la modifica dei parametri di tracciamento, degli indirizzi e-mail del mittente e altro ancora. I modelli incorporati vengono visualizzati in grassetto nell’elenco dei modelli.

1. **Modelli di consegna personalizzati** - In qualità di amministratore di Adobe Campaign, puoi creare nuovi modelli di consegna. Si consiglia di duplicare e aggiornare un modello incorporato anziché creare un modello da zero. Ad esempio, puoi configurare un modello di consegna e-mail e, quando gli utenti creano una consegna da questo modello, devono solo inserire il testo o il contenuto HTML. Tutte le altre impostazioni sono già definite.

>[!NOTE]
>
>I modelli disponibili dipendono dai diritti di accesso, dalla configurazione dell’istanza e dal contesto. Ad esempio, quando crei un servizio di informazioni, puoi collegare un modello di consegna per i messaggi di conferma: puoi quindi accedere solo ai modelli il cui mapping di destinazione è il mapping di abbonamento. Altri modelli non sono visibili in questo contesto. Per ulteriori informazioni, consulta [Utilizzare i mapping di destinazione](../audiences/target-mappings.md) e [Gestire sottoscrizioni e annullamenti di sottoscrizioni](../start/subscriptions.md).


## Creare un modello {#create-a-delivery-template}

Per creare un modello di consegna, puoi duplicare un modello incorporato o convertire una consegna esistente in un modello. Puoi anche creare un modello di consegna da zero, ma non è consigliabile. Questi metodi sono descritti di seguito.

### Duplicare un modello esistente{#copy-an-existing-template}

Campaign è dotato di un set di modelli incorporati per ogni canale: e-mail, push, SMS, direct mail e altro ancora.

Il modo più semplice per creare un modello di consegna è consiste nel duplicare e personalizzare un modello incorporato.

Per duplicare un modello di consegna, segui la procedura seguente:

1. Passa a **[!UICONTROL Resources > Templates > Delivery templates]** in Adobe Campaign Explorer.
1. Select è un modello di consegna integrato. I modelli incorporati sono visualizzati in grassetto nell’elenco.
1. Fare clic con il pulsante destro del mouse e selezionare **[!UICONTROL Duplicate]**.

   ![Elenco dei modelli di consegna con menu di scelta rapida aperto e duplicato selezionato in un modello incorporato](assets/duplicate-built-in-template.png)

1. Definisci le impostazioni del modello e salva il nuovo modello.

   ![Proprietà di un modello e-mail duplicato con la relativa etichetta, indirizzo mittente, oggetto e contenuto HTML](assets/delivery-template-new.png)

Il modello viene aggiunto all’elenco dei modelli di consegna. Ora puoi selezionarlo durante la creazione di una nuova consegna.

![Elenco a discesa dei modelli predefiniti del modello di consegna e nuovo modello personalizzato Annuncio e-mail di consegna](assets/select-the-new-template.png)

### Convertire una consegna esistente in un modello {#convert-an-existing-delivery}

Una consegna può essere convertita in un modello per nuove azioni di consegna ripetute.

Per convertire una consegna in un modello, segui la procedura seguente:

1. Select la consegna dall’elenco di consegna, accessibile tramite il nodo **[!UICONTROL Campaign management]** di Campaign explorer.

1. Fare clic con il pulsante destro del mouse e selezionare **[!UICONTROL Actions > Save as template...]**.

   ![Menu di scelta rapida Elenco consegne con Azioni e Salva come modello selezionati](assets/save-as-template.png)

1. Modificare le proprietà di consegna e selezionare la cartella in cui salvare il nuovo modello (nel campo **[!UICONTROL Folder]**) e la cartella in cui creare le consegne basate su questo modello (nel campo **[!UICONTROL Execution folder]**).

   ![Proprietà di consegna con i campi Cartella di esecuzione, Cartella e Instradamento per il nuovo modello](assets/template-select-folders.png)

### Creare un nuovo modello {#create-a-new-template}

>[!NOTE]
>
>Per evitare errori di configurazione, Adobe consiglia di [duplicare un modello incorporato](#copy-an-existing-template) e personalizzarne le proprietà anziché creare un nuovo modello.

Per configurare un modello di consegna da zero, segui la procedura seguente:

1. Individua la cartella **Resources** in Esplora campagne e seleziona **Templates** e quindi **Delivery templates**.
1. Fai clic su **Nuovo** nella barra degli strumenti per creare un nuovo modello di consegna.
1. Imposta l&#39;**etichetta** e il **nome interno** della cartella.
1. Salva il modello e riaprilo.
1. Dal pulsante **Proprietà**, adatta le impostazioni.
1. Nella scheda **Generale**, confermare o modificare i percorsi selezionati nei menu a discesa **Cartella di esecuzione**, **Cartella** e **Indirizzamento**.
1. Completa la categoria **Parametri e-mail** con l&#39;oggetto dell&#39;e-mail e la popolazione di destinazione.
1. Aggiungi il tuo **contenuto HTML** per personalizzare il modello. Puoi visualizzare un [collegamento a una pagina speculare](../send/mirror-page.md) e un collegamento per annullare l&#39;abbonamento.
1. Select la scheda **Anteprima**. Nel menu a discesa **Prova personalizzazione**, seleziona **Destinatario** per visualizzare in anteprima il modello come profilo scelto.
1. Fai clic su **Salva**. Il modello è ora pronto per essere utilizzato in una consegna.


## Utilizzare i modelli {#use-a-delivery-template}

### Creare una consegna da un modello {#create-a-delivery-from-a-template}

Per creare una consegna basata su un modello esistente, seleziona il modello dall’elenco dei modelli di consegna disponibili.

![Elenco a discesa dei modelli predefiniti del modello di consegna e nuovo modello personalizzato Annuncio e-mail di consegna](assets/select-the-new-template.png)

Se non riesci a visualizzare il modello, fai clic sulla cartella **[!UICONTROL Select link]** a destra del campo per sfogliare le cartelle di Campaign.

![Finestra di dialogo per la selezione delle cartelle con i modelli di consegna, aperta dal campo Modello di consegna](assets/browse-templates.png)

Select la directory desiderata dal campo **[!UICONTROL Folder]** oppure fare clic sull&#39;icona **[!UICONTROL Display sub-levels]** per visualizzare il contenuto delle directory nelle sottostrutture della directory corrente.

Select il modello di consegna da utilizzare e fare clic su **[!UICONTROL Ok]**.

### Eseguire un modello {#execute-a-template}

Puoi avviare l’esecuzione di un modello direttamente dall’elenco dei modelli senza prima creare una consegna. Il modello di consegna può essere eseguito manualmente, come descritto di seguito, o attivato da un evento (eseguito in un determinato momento, quando un file è disponibile nel server, ecc.), come spiegato in [questa sezione](https://experienceleague.adobe.com/it/docs/campaign/automation/workflows/wf-activities/action-activities/delivery).

Per eseguire manualmente un modello, effettua le seguenti operazioni:

1. Select il modello da eseguire e fai clic con il pulsante destro del mouse. Seleziona **[!UICONTROL Actions>Execute the delivery template...]**.

   È inoltre possibile utilizzare **[!UICONTROL File>Actions>Execute the delivery template...]**.

   ![Elenco dei modelli di consegna con l&#39;opzione di menu Esegui modello di consegna selezionata](assets/execute-delivery-template.png)

1. Immettere i parametri di consegna e fare clic su **[!UICONTROL Send]**.

Questa azione genera una consegna nella cartella associata al modello. Il nome di questa consegna è il nome del modello di consegna da cui è stata creata.

## Video tutorial {#delivery-template-video}

### Come configurare un modello di consegna

Il video seguente illustra come configurare un modello per una consegna ad hoc.

>[!VIDEO](https://video.tv.adobe.com/v/3409246?captions=ita&quality=12)

### Impostare le proprietà dei modelli di consegna

Il video seguente mostra come impostare le proprietà del modello di consegna e spiega in dettaglio ciascuna proprietà.

>[!VIDEO](https://video.tv.adobe.com/v/3443409?captions=ita&quality=12)

### Come distribuire un modello di consegna ad hoc

Questo video spiega come distribuire un modello di consegna e-mail ad hoc e la differenza tra una consegna e-mail e un flusso di lavoro di consegna.

>[!VIDEO](https://video.tv.adobe.com/v/3444965?captions=ita&quality=12)

Ulteriori video dimostrativi di Campaign sono disponibili [qui](https://experienceleague.adobe.com/docs/campaign-learn/tutorials/getting-started/introduction-to-adobe-campaign.html?lang=it){target="_blank"}.
