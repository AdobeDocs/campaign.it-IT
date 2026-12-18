---
product: campaign
title: Consegna
description: Ulteriori informazioni sull’attività del flusso di lavoro di tipo Consegna
feature: Workflows, Channels Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 58574983-86c7-46f5-b41b-bae90171048d
TQID: 'https://experienceleague.adobe.com/ui9ry7GeEH28K6h0jTg6Eg0JHdMQFak9KogF-h6LkX0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
  - id: bce277d1-7efa-48d8-9a1b-b588bb45ba1c
    internal-label: Channels Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1162'
ht-degree: 1%
---
# Consegna{#delivery}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come configurare l&#39;attività Delivery scegliendo la consegna, i destinatari, il contenuto e l&#39;azione da eseguire in modo da poter creare, preparare, avviare o inviare una bozza di una consegna.

>[!ENDSHADEBOX]

Un&#39;attività di tipo **Consegna** consente di creare un&#39;azione di consegna. Può essere realizzata utilizzando elementi di input.

Per configurarlo, modifica l’attività e immetti le opzioni di consegna.

![Finestra attività di consegna con Consegna, Destinatari, Contenuto e Azione per eseguire sezioni e transizione in uscita](assets/edit_diffusion.png)

1. **Consegna**

   Puoi eseguire le seguenti azioni:

   * Agisci sulla consegna specificata nella transizione in entrata. A tale scopo, selezionare la prima opzione della sezione **[!UICONTROL Delivery]** della finestra.

     Questa opzione può essere utilizzata quando una precedente attività del flusso di lavoro ha già creato o specificato la consegna. Ciò può essere stato fatto, come nell’esempio seguente, da un’attività dello stesso tipo che ha generato una transizione in uscita.

     Nell’esempio seguente, la consegna viene creata per la prima volta. La popolazione e il contenuto vengono definiti in un secondo momento. Successivamente, le informazioni per questi tre elementi vengono reinserite in una nuova attività di consegna utilizzando la transizione in entrata in modo che possa essere inviata.

     ![Flusso di lavoro in cui un&#39;attività Create the delivery genera una seconda attività Delivery impostata su Specified in the transition](assets/specified_transition_option_exemple.png)

   * Seleziona direttamente la consegna interessata. A tale scopo, selezionare l&#39;opzione **[!UICONTROL Explicit]** e selezionare la consegna dall&#39;elenco a discesa del campo **[!UICONTROL Delivery]**.

     L&#39;elenco mostra le consegne non completate contenute nella cartella **Consegne** per impostazione predefinita. Per accedere ad altre campagne, fare clic sull&#39;icona **[!UICONTROL Select link]**.

     ![Sezione Consegna con esplicito selezionato e l&#39;icona del collegamento Select accanto al campo Consegna](assets/diffusion_edit_1.png)

     Select la campagna dall&#39;elenco a discesa del campo **[!UICONTROL Folder]** oppure fare clic su **[!UICONTROL Display sub-levels]** per visualizzare tutte le consegne contenute nelle sottocartelle:

     ![Finestra di selezione della consegna con il campo Cartella impostato su Consegne e l&#39;icona Visualizza livelli secondari](assets/diffusion_edit_2.png)

     Dopo aver selezionato l&#39;azione di consegna, puoi visualizzare il contenuto facendo clic sull&#39;icona **[!UICONTROL Edit link]**.

   * Crea uno script per calcolare la consegna. A tale scopo, selezionare l&#39;opzione **[!UICONTROL Computed by a script]** e immettere lo script. È possibile aprire una finestra di input facendo clic sull&#39;opzione **[!UICONTROL Edit...]**. L’esempio seguente recupera l’identificatore della consegna:

     ![Calcolato da un&#39;opzione di script con la finestra Modifica script che mostra l&#39;espressione vars.deliveryId](assets/diffusion_edit_3.png)

   * Crea una nuova consegna. A questo scopo, seleziona l’opzione **[!UICONTROL New, created from a template]** e seleziona il modello di consegna su cui basare la consegna.

     ![Nuovo, creato da un&#39;opzione modello con un modello di consegna selezionato e l&#39;icona Modifica collegamento](assets/diffusion_edit_4.png)

     Fare clic sull&#39;icona **[!UICONTROL Select link]** per sfogliare le cartelle e fare clic sull&#39;icona **[!UICONTROL Edit link]** per visualizzare il contenuto del modello selezionato.

1. **Destinatari**

   I destinatari possono essere specificati dagli eventi in entrata, ad esempio dopo un’importazione di file, o specificati nell’azione di consegna. Possono anche essere archiviati in uno o più file.

   ![Sezione Destinatari con le opzioni specificate dagli eventi in entrata, specificate nella consegna e nei file specificati](assets/diffusion_edit_5.png)

1. **Contenuto**

   Il contenuto del messaggio può essere definito nella consegna o nell’evento in entrata.

   ![Sezione contenuto con specificato dall&#39;evento in entrata e specificato nelle opzioni di consegna](assets/diffusion_edit_6.png)

1. **Azione da eseguire**

   Puoi creare la consegna, prepararla, avviarla, stimare il target o inviare una bozza.

   ![Azione per eseguire le opzioni Salva per preparare e avviare e l&#39;opzione Genera una transizione in uscita](assets/diffusion_edit_7.png)

   Seleziona il tipo di azione da eseguire:

   * **[!UICONTROL Save]**: questa opzione consente di creare la consegna e salvarla. Non lo analizzerà né lo consegnerà.
   * **[!UICONTROL Estimate the target]**: questa opzione consente di calcolare il target di consegna per valutarne il potenziale (prima fase di analisi). Questa azione equivale a selezionare l&#39;opzione **[!UICONTROL Estimate the population to be targeted]** e a fare clic su **[!UICONTROL Analyze]** durante l&#39;invio di una consegna alla destinazione principale tramite **Consegna**.
   * **[!UICONTROL Prepare]**: questa opzione consente di eseguire l&#39;intero processo di analisi (calcolo destinazione e preparazione contenuto). La consegna non viene inviata. Questa azione equivale a selezionare l&#39;opzione **[!UICONTROL Deliver as soon as possible]** e a fare clic su **[!UICONTROL Analyze]** quando si invia una consegna alla destinazione principale con **Consegna**.
   * **[!UICONTROL Send a proof]**: questa opzione ti consente di inviare una prova della consegna. Questa azione equivale a fare clic sul pulsante **[!UICONTROL Send a proof]** nella barra degli strumenti di una consegna con **Consegna**
   * **[!UICONTROL Prepare and start]**: questa opzione avvia l&#39;intero processo di analisi (calcolo di destinazione e preparazione dei contenuti) e invia la consegna. Questa azione equivale a fare clic sull&#39;opzione **[!UICONTROL Deliver as soon as possible]**, **[!UICONTROL Analyze]** e **[!UICONTROL Confirm delivery]** durante l&#39;invio di una consegna alla destinazione principale con **Consegna**.

   L&#39;attività **[!UICONTROL Act on a delivery]** utilizzata in seguito nel flusso di lavoro consente di avviare tutti i passaggi rimanenti necessari per avviare la consegna (calcolo del target, preparazione del contenuto, consegna). Per ulteriori informazioni, consulta [Controllo della consegna](delivery-control.md).

   Sono inoltre disponibili le seguenti opzioni:

   * **[!UICONTROL Generate an outbound transition]**

     Crea una transizione in uscita che verrà attivata alla fine dell’esecuzione. Puoi scegliere se recuperare o meno la destinazione della consegna in uscita.

   * **[!UICONTROL Do not recover target]**

     Non recupera il target dell’azione di consegna in uscita.

   * **[!UICONTROL Processing errors]**

     Consulta [Controllo della consegna](delivery-control.md).

   La scheda **Script** consente di modificare i parametri di consegna.

   ![Scheda Script dell&#39;attività Delivery con uno script di modifica dell&#39;oggetto delivery che imposta l&#39;etichetta di consegna](assets/edit_diffusion_fil_script.png)

## Esempio: flusso di lavoro di consegna {#example--delivery-workflow}

Crea un nuovo flusso di lavoro e aggiungi le attività come mostrato nell’immagine seguente:

![Flusso di lavoro con attività di inizio, consegna e approvazione, quindi controllo della consegna su Sì e Fine su No](assets/new-workflow-5.png)

Apri l&#39;attività **Consegna** e definisci le proprietà come segue:

* Nella sezione **[!UICONTROL Delivery]**, selezionare **[!UICONTROL New, created from a template]** e selezionare un modello di consegna.
* Nella sezione **[!UICONTROL Recipients]**, selezionare **[!UICONTROL Specified in the delivery]**.
* Nella sezione **[!UICONTROL Action to execute]**, mantenere l&#39;opzione **[!UICONTROL Prepare]**.

![Attività di consegna con nuovo, creata da un modello, specificata nei destinatari della consegna e Prepara selezionati](assets/new-workflow-param-delivery.png)

Fare clic su **[!UICONTROL OK]** per chiudere la finestra delle proprietà. Hai appena configurato un’attività che consiste nella creazione e preparazione di una nuova consegna basata su un modello di consegna il cui target verrà specificato al suo interno.

Apri l&#39;attività **Approval** e definisci le proprietà come segue:

1. Nel campo **[!UICONTROL Assignment type]**, selezionare un gruppo in cui si è registrati. Se si è connessi utilizzando l&#39;account &#39;admin&#39;, selezionare il gruppo Amministrazione.
1. Quindi, inserisci un titolo e il testo seguente nel corpo del messaggio:

   ```
   Do you wish to approve delivery (<%= vars.recCount %> recipient(s))?
   ```

   Questo messaggio include un&#39;espressione scritta in JavaScript: **[!UICONTROL vars.recCount]** rappresenta il numero di destinatari interessati dalla consegna dell&#39;attività precedente. Per ulteriori informazioni sulle espressioni di JavaScript, fare riferimento a [Script e modelli di JavaScript](javascript-scripts-and-templates.md).

   ![Attività di approvazione con tipo di assegnazione Gruppo e un messaggio tramite vars.recCount con richiesta di approvazione della destinazione](assets/new-workflow-param-validation.png)

   L&#39;attività Approvazione è descritta in [Approvazione](approval.md).

## Parametri di input {#input-parameters}

Identificatore di consegna, se l&#39;opzione **[!UICONTROL Specified in the transition]** è selezionata nella sezione **[!UICONTROL Delivery]**.

* deliveryId
* tableName
* schema

Ogni evento in entrata deve specificare una destinazione definita da questi parametri.

>[!NOTE]
>
>Questo parametro viene visualizzato solo se l&#39;opzione **[!UICONTROL Specified by inbound event(s)]** è selezionata nella sezione **[!UICONTROL Recipients]**.

* nome file

  Nome completo del file generato se l&#39;opzione **[!UICONTROL File(s) specified by inbound event(s)]** è selezionata nella sezione **[!UICONTROL Recipients]**.

* contentId

  Identificatore di contenuto se l&#39;opzione **[!UICONTROL Specified by inbound events]** è selezionata nella sezione **[!UICONTROL Content]**.

## Parametri di output {#output-parameters}

* tableName
* schema
* recCount

Questo set di tre valori identifica il target risultante dalla consegna. **[!UICONTROL tableName]** è il nome della tabella che memorizza gli identificatori della destinazione, **[!UICONTROL schema]** è lo schema della popolazione (in genere nms:recipient) e **[!UICONTROL recCount]** è il numero di elementi nella tabella.

La transizione associata al complemento ha gli stessi parametri.

>[!NOTE]
>
>Non sono presenti parametri di output quando l&#39;opzione **[!UICONTROL Do not recover target]** è selezionata.
