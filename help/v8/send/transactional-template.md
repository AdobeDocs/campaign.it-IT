---
title: Creare e pubblicare il modello per la messaggistica transazionale
description: Scopri come creare e pubblicare il modello per i messaggi transazionali
feature: Transactional Messaging
role: User
level: Beginner, Intermediate
exl-id: 858c9216-c5a0-4bf9-b4b0-91e403293f73
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/uHf2o7h-iEwuPhNgjT-sAOES0A-uzpye9UGgZkgxdOA'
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
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: d3b34fea-a110-482f-adb2-aae8d686bac8
    internal-label: Transactional messaging
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1525'
ht-degree: 0%
---
# Creare e pubblicare il modello per la messaggistica transazionale{#template-transactional-messages}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come creare un modello e il relativo contenuto, testarlo con indirizzi di seed, anteprima e bozze, quindi pubblicarlo in modo da poter inviare messaggi collegati a eventi batch e in tempo reale.

>[!ENDSHADEBOX]

Ogni evento può attivare un messaggio personalizzato. Affinché questo accada, devi creare un modello di messaggio corrispondente a ciascun tipo di evento. I modelli contengono le informazioni necessarie per personalizzare il messaggio transazionale. Puoi inoltre utilizzare i modelli per verificare l’anteprima dei messaggi e inviare bozze utilizzando indirizzi di seed prima della consegna al target finale.

## Creare il modello{#create-message-template}

Per creare un modello di messaggio, effettua le seguenti operazioni:

1. Passare alla cartella **[!UICONTROL Message Center >Transactional message templates]** nella struttura Adobe Campaign.
1. Nell&#39;elenco dei modelli di messaggi transazionali, fare clic con il pulsante destro del mouse e selezionare **[!UICONTROL New]** nel menu a discesa oppure fare clic sul pulsante **[!UICONTROL New]** sopra l&#39;elenco dei modelli di messaggi transazionali.

   ![Nuovo pulsante nell&#39;elenco Modelli di messaggi transazionali, utilizzato per creare un modello di messaggio](assets/messagecenter_create_model_001.png)

1. Nella finestra di dialogo di consegna, seleziona il modello di consegna adatto al canale che desideri utilizzare.

   ![Elenco dei modelli di consegna con Android, direct mailing, e-mail, iOS e modelli di messaggi transazionali per dispositivi mobili](assets/messagecenter_create_model_002.png)

1. Se necessario, modificane l’etichetta.
1. Select il tipo di evento che corrisponde al messaggio che desideri inviare. I tipi di evento destinati all’elaborazione da parte di Adobe Campaign devono essere creati in precedenza. [Ulteriori informazioni](../send/transactional.md#create-event-types)

   ![Elenco a discesa del tipo di evento nella nuova finestra di consegna dei messaggi transazionali, con l&#39;elenco dei tipi di evento di acquisto e comando](assets/messagecenter_create_model_003.png)

   >[!CAUTION]
   >
   >Un tipo di evento non deve mai essere collegato a più di un modello.

1. Immettere una natura e una descrizione, quindi fare clic su **[!UICONTROL Continue]** per creare il corpo del messaggio.

## Creare il contenuto{#create-message-content}

La definizione del contenuto dei messaggi transazionali è la stessa di tutte le consegne in Adobe Campaign. Ad esempio, per una consegna e-mail, puoi creare contenuti in formato HTML o testo, aggiungere allegati o personalizzare l’oggetto di consegna. [Ulteriori informazioni](../start/create-message.md).

>[!CAUTION]
>
>Le immagini incluse nel messaggio devono essere accessibili al pubblico. Adobe Campaign non fornisce alcun meccanismo di caricamento di immagini per i messaggi transazionali.\
>A differenza di JSSP o WebApp, `<%=` non ha alcun escape predefinito.
>
>Devi eseguire correttamente l’escape di ogni elemento di dati proveniente dall’evento. L’escape dipende da come viene utilizzato questo campo. Ad esempio, all’interno di un URL, utilizza encodeURIComponent. Per essere visualizzato in HTML, puoi utilizzare escapeXMLString.

Dopo aver definito il contenuto del messaggio, puoi integrare le informazioni sull’evento nel corpo del messaggio e personalizzarlo. Le informazioni sull’evento vengono inserite nel corpo del testo grazie ai tag di personalizzazione.

![Editor di contenuti HTML con il menu Messaggio aperto per inserire campi di personalizzazione in un messaggio transazionale](assets/messagecenter_create_content.png)

* Tutti i campi di personalizzazione provengono dal payload.
* È possibile fare riferimento a uno o più blocchi di personalizzazione in un messaggio transazionale. <!--The block content will be added to the delivery content during the publication to the execution instance.-->

Per inserire i tag di personalizzazione nel corpo di un messaggio e-mail, effettua le seguenti operazioni:

1. Nel modello del messaggio, fai clic sulla scheda corrispondente al formato dell’e-mail (HTML o testo).
1. Inserisci il corpo del messaggio.
1. Nel corpo del testo, inserire il tag utilizzando i menu **[!UICONTROL Real time events>Event XML]**.

   ![Menu Eventi in tempo reale con XML evento selezionato per inserire un tag di personalizzazione evento nel contenuto di HTML](assets/messagecenter_create_custo_1.png)

1. Compila il tag utilizzando la seguente sintassi: **nome elemento**.@**nome attributo** come mostrato di seguito.

   ![Tag di personalizzazione degli eventi nel contenuto di HTML utilizzando il nome dell&#39;elemento e la sintassi dell&#39;attributo, un tag sottolineato](assets/messagecenter_create_custo_2.png)

## Testare il modello di messaggio transazionale {#test-message-template}

### Aggiungere indirizzi seed{#add-seeds}

Un indirizzo di seed consente di visualizzare un’anteprima del messaggio, inviarne una bozza e testare la personalizzazione del messaggio prima di inviarlo. Gli indirizzi di seed sono collegati alla consegna e non possono essere utilizzati per altre consegne.

1. Nel modello di messaggio transazionale, fare clic sulla scheda **[!UICONTROL Seed addresses]**, quindi sul pulsante **[!UICONTROL Add]**.

   ![Scheda Indirizzi seed del modello con il pulsante Aggiungi evidenziato](assets/messagecenter_create_seed_1.png)

1. Assegna un’etichetta a esso per una facile selezione in un secondo momento, quindi inserisci l’indirizzo seed (e-mail o telefono cellulare a seconda del canale di comunicazione).

1. Immetti l’identificatore esterno: questo campo opzionale ti consente di immettere una chiave aziendale (ID univoco, nome + e-mail, ecc.) comune a tutte le applicazioni sul sito web, utilizzato per identificare i profili. Se questo campo è presente anche nel database di marketing di Adobe Campaign, puoi riconciliare un evento con un profilo nel database.

   ![Finestra di dialogo dell&#39;indirizzo di seed con i campi Etichetta, E-mail e Identificatore esterno compilata](assets/messagecenter_create_seed_2.png)

1. Inserire i dati di prova. [Ulteriori informazioni sui dati di personalizzazione nella documentazione di Campaign Classic v7](https://experienceleague.adobe.com/en/docs/campaign-classic/using/transactional-messaging/testing-message-templates#personalization-datal){target="_blank"}

   ![Finestra di dialogo Indirizzo seed con dati di test nella sezione Contenuto, scritta come XML per il contesto dell&#39;evento](assets/messagecenter_create_custo_3.png)

1. Fare clic su **[!UICONTROL Ok]** per confermare la creazione dell&#39;indirizzo di seed.

1. Ripeti il processo per creare tutti gli indirizzi necessari.

   ![Scheda Indirizzi seed in cui sono elencati tre indirizzi seed creati per il modello di consegna acquisti](assets/messagecenter_create_seed_6.png)

Una volta creati gli indirizzi, puoi accedervi all’anteprima e alla personalizzazione.

<!--
### Add personalization data{#personalization-data}

You can add data in the message template to test transactional message personalization. This will allow you to generate a preview or send a proof. If you install the **Deliverability** module, this data allows you to display a rendering of the messages for various desktop, web or mobile clients.

The purpose of this data is to test your messages before their final delivery. These messages do not coincide with actual data to be processed by Message Center.

However, the XML structure must be identical to that of the event stored in the execution instance, as shown below.

![](assets/messagecenter_create_custo_4.png)

This information enables you to personalize message content using personalization tags.

1. In the message template, click the **[!UICONTROL Seed addresses]** tab.
1. In the event content, enter the test information in XML format.

   ![](assets/messagecenter_create_custo_3.png)
-->

### Anteprima del messaggio sulle transazioni{#transactional-message-preview}

Dopo aver creato uno o più indirizzi di seed e il corpo del messaggio, puoi visualizzare l’anteprima del messaggio e controllarne la personalizzazione.

1. Nel modello del messaggio, fare clic sulla scheda **[!UICONTROL Preview]**, quindi selezionare **[!UICONTROL A seed address]** nell&#39;elenco a discesa.

   ![Scheda Anteprima con il menu di personalizzazione Test aperto e un indirizzo di seed selezionato](assets/messagecenter_preview_1.png)

1. Select l’indirizzo seed creato in precedenza per visualizzare il messaggio personalizzato.

   ![Finestra di dialogo per la selezione dell&#39;indirizzo di seed e anteprima del contenuto del messaggio personalizzato](assets/messagecenter_create_seed_7.png)

### Inviare una bozza {#send-proof}

Puoi verificare la consegna dei messaggi inviando una bozza a un indirizzo seed creato in precedenza.

L’invio di una bozza comporta la stessa procedura applicata per qualsiasi consegna.

Ulteriori informazioni sulle bozze in [Invia una bozza](../send/preview-and-proof.md#proofs-send).

Tuttavia, per inviare la bozza di un messaggio sulle transazioni, è necessario effettuare le operazioni seguenti:

* Crea uno o più [indirizzi seed](#add-seeds) con dati di test di personalizzazione
* Creare il contenuto del messaggio

Per inviare la bozza:

1. Fai clic sul pulsante **[!UICONTROL Send a proof]** nella finestra di consegna.
1. Analizza la consegna.
1. Correggi eventuali errori e conferma la consegna.

   ![Finestra di dialogo Invia una bozza che mostra la preparazione della consegna completata con i messaggi da inviare e il pulsante Conferma consegna](assets/messagecenter_send_proof_001.png)

1. Verifica che il messaggio sia stato recapitato all’indirizzo di seed e che il suo contenuto sia conforme alla configurazione.

   ![E-mail di bozza ricevuta con valori di personalizzazione dai dati dell&#39;indirizzo di seed sottolineati](assets/messagecenter_send_proof_002.png)

È possibile accedere alle bozze in ogni modello tramite la scheda **[!UICONTROL Audit]**.

![Scheda Audit del modello in cui sono elencate le bozze inviate, con i relativi messaggi da inviare, elaborati e conteggi di esito positivo](assets/messagecenter_send_proof_003.png)

#### Transizione da [!DNL Campaign Classic] v7 {#transition-from-v7}

Se [esegui la transizione da Campaign Classic v7](../start/v7-to-v8.md), tutte le consegne passano attraverso il server MID-sourcing.

Tuttavia, quando si crea un modello di messaggio transazionale, il routing necessario per il corretto utilizzo del modello è **consegna e-mail interna**. Questo ciclo impedisce l’invio di bozze.

Di conseguenza, per inviare una bozza per il modello di messaggio transazionale, devi modificare il routing dalla consegna e-mail interna all&#39;**account di routing mid-sourcing**.

![Scheda Generale delle proprietà di consegna con i campi Indirizzamento e Indirizzamento e-mail selezionati con l&#39;account di mid-sourcing](assets/messagecenter_send_proof_004.png)

Una volta inviate le bozze, devi ripristinare il routing alla consegna e-mail interna prima di pubblicare il modello di messaggio transazionale.

## Pubblicare il modello {#publish-message-template}

Quando il modello di messaggio creato<!-- on the control instance--> è completo, è possibile pubblicarlo, in modo da poter inviare messaggi collegati a eventi batch e in tempo reale.

<!--
This process will also publish it on all execution instances.

NOTE: When publishing transactional message templates, typology rules are also automatically published on the execution instances.

Publication lets you automatically create two message templates on the execution instances, which will allow you to send messages linked to real-time and batch events.
-->

>[!CAUTION]
>
>Ogni volta che apporti modifiche a un modello, assicurati di pubblicarle nuovamente affinché risultino efficaci durante la consegna dei messaggi transazionali.

1. Passare alla cartella **[!UICONTROL Message Center > Transactional message templates]** della struttura.
1. Select il modello da pubblicare<!--on your execution instances-->.
1. Fai clic su **[!UICONTROL Publish]**.

   ![Pubblicazione della finestra di dialogo del modello con il processo completato e il registro della pubblicazione dopo aver fatto clic su Pubblica](assets/messagecenter_publish_template.png)

Al termine della pubblicazione, nella cartella **[!UICONTROL Administration > Production > Message Center Execution> Default > Transactional message templates]** vengono creati sia i modelli di messaggio da applicare a eventi batch che gli eventi di tipo in tempo reale.

![Modello pubblicato nell&#39;elenco e i relativi due modelli distribuiti nella cartella Esecuzione del Centro messaggi](assets/messagecenter_deployed_model.png)

Dopo la pubblicazione di un modello, se viene attivato l&#39;evento corrispondente, Adobe Campaign<!--execution instance--> riceverà l&#39;evento, lo collegherà al modello transazionale e invierà il messaggio transazionale corrispondente a ciascun destinatario.

<!--
>[!NOTE]
>
>If you replace an existing field of the transactional message template, such as the sender address, with an empty value, the corresponding field on the execution instance(s) will not be updated once the transactional message is published again. It will still contain the previous value.
>
>However, if you add a non-empty value, the corresponding field will be updated as usual after the next publication.
-->

## Annullare la pubblicazione di un modello

Dopo la pubblicazione di un modello di messaggio <!--on the execution instances-->, è possibile annullarne la pubblicazione.

* In effetti, un modello pubblicato può ancora essere chiamato se viene attivato l’evento corrispondente: se non utilizzi più un modello di messaggio, si consiglia di annullarne la pubblicazione. In questo modo si evita di inviare per errore un messaggio transazionale indesiderato.

  Ad esempio, hai pubblicato un modello di messaggio da utilizzare solo per le campagne natalizie. Puoi annullarne la pubblicazione al termine del periodo natalizio e pubblicarla nuovamente l’anno prossimo.

* Inoltre, non è possibile eliminare un modello di messaggio transazionale con stato **[!UICONTROL Published]**. Devi prima annullare la pubblicazione.

Per annullare la pubblicazione di un modello di messaggio sulle transazioni, effettua le seguenti operazioni.

1. Selezionare la cartella **[!UICONTROL Message Center > Transactional message templates]**.
1. Select il modello da annullare la pubblicazione.
1. Fai clic su **[!UICONTROL Unpublish]**.
1. Fai clic su **[!UICONTROL Start]**.

![Annullamento della pubblicazione della finestra di dialogo del modello con il pulsante Start, aperto dal pulsante Annulla pubblicazione di un modello pubblicato](assets/message-center-unpublish.png)

Lo stato del modello di messaggio transazionale torna da **[!UICONTROL Published]** a **[!UICONTROL Being edited]**.

Una volta completata la pubblicazione:

* Entrambi i modelli di messaggio (applicati a eventi di tipo batch e in tempo reale) sono stati eliminati<!-- from each execution instance-->.

  Non vengono più visualizzati nella cartella **[!UICONTROL Administration > Production > Message Center Execution > Default > Transactional message templates]**.

* Una volta annullata la pubblicazione di un modello, è possibile eliminarlo<!-- from the control instance-->.

  A tale scopo, selezionarlo dall&#39;elenco e fare clic sul pulsante **[!UICONTROL Delete]** in alto a destra dello schermo.
