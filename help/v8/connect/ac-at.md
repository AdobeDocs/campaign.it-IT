---
title: Utilizzare Campaign e Adobe Target
description: Scopri come utilizzare Campaign e Adobe Target
feature: Target Integration
role: Admin, User
level: Beginner, Intermediate
exl-id: 891a9a87-f3a4-405a-87ed-a7703be90a67
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/d5k2eJVXkyK0buudvJfqokZ5q9dPJhcDyiNcKImz-KE'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: b1fd1501-3105-4d6b-b4d4-9af53126df75
    internal-label: Target integration
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '1285'
ht-degree: 0%
---
# Utilizzare Campaign e Adobe Target

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come inserire un&#39;immagine dinamica da Adobe Target, creare offerte di reindirizzamento e tipi di pubblico e creare un&#39;attività Targeting esperienza in modo da poter visualizzare una versione dinamica del contenuto quando un destinatario apre un messaggio e-mail.

>[!ENDSHADEBOX]

Connetti Campaign e Target per includere un’offerta da Adobe Target in una consegna e-mail di Adobe Campaign.

Questa integrazione consente di implementare i casi d’uso come segue: quando un destinatario apre un’e-mail inviata tramite Adobe Campaign, una chiamata ad Adobe Target consente di visualizzare una versione dinamica del contenuto. Questa versione dinamica viene calcolata in base alle regole specificate in precedenza durante la creazione dell’e-mail.

>[!NOTE]
>* L’integrazione supporta solo immagini statiche. Gli altri tipi di contenuto non possono essere personalizzati.
>
>* In qualità di utente di Managed Cloud Services, [contatta Adobe](../start/campaign-faq-comprehensive.md#support) per implementare i trigger di Experience Cloud con Campaign.

Adobe Target può utilizzare i seguenti tipi di dati:

* Dati dal database di Adobe Campaign
* Segmenti collegati all’ID visitatore in Adobe Target, solo se i dati utilizzati non sono soggetti a limitazioni legali
* Dati Adobe Target: agente utente, indirizzo IP, dati di geolocalizzazione

## Inserire contenuto dinamico

Nell&#39;esempio seguente verrà illustrato come integrare **un&#39;offerta dinamica** da Adobe Target in un messaggio e-mail di Adobe Campaign.

Vogliamo creare un messaggio con un’immagine che cambia dinamicamente in base al paese del destinatario. I dati vengono inviati con ogni richiesta mbox e dipendono dall’indirizzo IP del visitatore.

In questa e-mail, vogliamo che una delle immagini vari in modo dinamico in base alle seguenti esperienze utente:

* L’e-mail è stata aperta in Francia.
* L’e-mail viene aperta negli Stati Uniti.
* Se nessuna di queste condizioni è applicabile, viene visualizzata un&#39;immagine predefinita.

![Varianti e-mail per pubblico: per impostazione predefinita viene visualizzato un aereo, in francese la Torre Eiffel, in americano la Statua della Libertà](assets/target_4.png)

In Adobe Campaign e Adobe Target è necessario eseguire i seguenti passaggi:

1. [Inserire l’offerta dinamica in un messaggio e-mail](#inserting-dynamic-offer)
1. [Creare offerte di reindirizzamento](#create-redirect-offers)
1. [Creare tipi di pubblico](#audiences-target)
1. [Creare un’attività Targeting esperienze](#creating-targeting-activity)
1. [Anteprima e invio del messaggio](#preview-send-email)

### Inserire l’offerta dinamica in un messaggio e-mail {#inserting-dynamic-offer}

In Adobe Campaign, definisci il target e il contenuto dell’e-mail. È possibile inserire un’immagine dinamica da Adobe Target.

A questo scopo, specifica l’URL dell’immagine predefinita, il nome della posizione e i campi da trasferire in Adobe Target.

In Adobe Campaign, esistono due modi per inserire un’immagine dinamica da Target in un messaggio e-mail:

* Se utilizzi l&#39;editor di contenuti digitali, scegli un&#39;immagine esistente e seleziona **[!UICONTROL Insert]** > **[!UICONTROL Dynamic image served by Adobe Target]** dalla barra degli strumenti.

  ![Editor di contenuti digitali con l&#39;immagine dinamica fornita da Adobe Target selezionata nel menu della barra degli strumenti dell&#39;immagine](assets/target_5.png)

* Se si utilizza l&#39;editor standard, posizionare il cursore nel punto in cui si desidera inserire l&#39;immagine e selezionare **[!UICONTROL Include]** > **[!UICONTROL Dynamic image served by Adobe Target...]** dal menu a discesa di personalizzazione.

  ![Editor standard con inclusione, quindi immagine dinamica fornita da Adobe Target selezionata nel menu di personalizzazione](assets/target_12.png)

Puoi quindi definire i parametri dell’immagine:

* L&#39;URL di **[!UICONTROL Default image]** è l&#39;immagine che verrà visualizzata quando non viene soddisfatta alcuna delle condizioni. Puoi anche selezionare un’immagine dalla libreria Assets.
* **[!UICONTROL Target location]** è il nome della posizione dell&#39;offerta dinamica. Dovrai selezionare questa posizione nell’attività di Adobe Target.
* **[!UICONTROL Landing Page]** consente di reindirizzare l&#39;immagine predefinita a una pagina di destinazione predefinita. Questo URL si applica solo quando l’immagine predefinita viene visualizzata nell’e-mail finale. È opzionale.
* **[!UICONTROL Additional decision parameters]** definiscono il mapping tra i campi definiti nei segmenti Adobe Target e i campi Adobe Campaign. I campi Adobe Campaign utilizzati devono essere stati specificati nella rawbox. Nel nostro esempio, abbiamo aggiunto il campo Paese.

Se utilizzi le autorizzazioni Enterprise nelle impostazioni di Adobe Target, aggiungi la proprietà corrispondente in questo campo. Per ulteriori informazioni sulle autorizzazioni Enterprise per Target, consulta la [documentazione di Adobe Target](https://experienceleague.adobe.com/en/docs/target/using/administer/manage-users/enterprise/properties-overview#administer){target="_blank"}.

![Inserisci un&#39;immagine fornita dalla finestra di dialogo di Adobe Target con l&#39;immagine predefinita, la posizione di destinazione, la pagina di destinazione e i parametri decisionali](assets/target_13.png)

### Creare offerte di reindirizzamento {#create-redirect-offers}

In Adobe Target puoi creare diverse versioni dell’offerta. A seconda di ogni esperienza utente, è possibile creare un’offerta di reindirizzamento e specificare l’immagine da visualizzare.

Nel nostro caso, abbiamo bisogno di due offerte di reindirizzamento, la terza (quella predefinita) deve essere definita in Adobe Campaign.

1. Per creare una nuova offerta di reindirizzamento in Target Standard, dalla scheda **[!UICONTROL Content]**, fare clic su **[!UICONTROL Code offers]**.

1. Fai clic su **[!UICONTROL Create]**, quindi su **[!UICONTROL Redirect Offer]**.

   ![Scheda Offerte Adobe Target, Offerte codice, con menu Crea aperto ed Offerta di reindirizzamento evidenziata](assets/target_9.png)

1. Immetti un nome per l’offerta e l’URL dell’immagine.

   ![Modulo Crea offerta di reindirizzamento Adobe Target con il campo Nome impostato sul pubblico francese e il campo URL di reindirizzamento](assets/target_6.png)

1. Segui la stessa procedura per l’offerta di reindirizzamento rimanente. Per ulteriori informazioni, consulta questa [documentazione di Adobe Target](https://experienceleague.adobe.com/docs/target/using/experiences/offers/offer-redirect.html?lang=it#experiences){target="_blank"}.

### Creare tipi di pubblico {#audiences-target}

In Adobe Target, devi creare i due tipi di pubblico in cui le persone che visitano la tua offerta verranno categorizzate per i diversi contenuti da distribuire. Per ogni pubblico, aggiungi una regola per definire chi sarà in grado di visualizzare l’offerta.

1. Per creare un nuovo pubblico in Target, dalla scheda **[!UICONTROL Audiences]**, fai clic su **[!UICONTROL Create Audience]**.

   ![Scheda Pubblico di Adobe Target con il pulsante Crea pubblico evidenziato](assets/audiences_1.png)

1. Aggiungi un nome al pubblico.

   ![Finestra di dialogo Nuovo pubblico di Adobe Target con il campo Nome pubblico e il pulsante Aggiungi regola](assets/audiences_2.png)

1. Fare clic su **[!UICONTROL Add a rule]** e selezionare una categoria. La regola utilizza criteri specifici per eseguire il targeting dei visitatori. Puoi perfezionare le regole aggiungendo condizioni o creando nuove regole in altre categorie.

1. Segui la stessa procedura per i tipi di pubblico rimanenti.

### Creare un’attività Targeting esperienze {#creating-targeting-activity}

In Adobe Target, è necessario creare un’attività Targeting esperienza, definire le diverse esperienze e associarle alle offerte corrispondenti.

Innanzitutto devi definire il pubblico:

1. Per creare un&#39;attività Targeting esperienze, dalla scheda **[!UICONTROL Activities]**, fai clic su **[!UICONTROL Create Activity]** e quindi su **[!UICONTROL Experience Targeting]**.

   ![Scheda Attività di Adobe Target con il menu Crea attività aperto ed Experience Targeting evidenziato](assets/target_10.png)

1. Select **[!UICONTROL Form]** come **[!UICONTROL Experience Composer]**.

1. Scegliere un pubblico facendo clic sul pulsante **[!UICONTROL Change audience]**.

   ![Passaggio Nuove esperienze attività con Cambia pubblico selezionato nel menu Pubblico Tutti i visitatori](assets/target_10_2.png)

1. Select il pubblico creato nei passaggi precedenti.

   ![Finestra di dialogo Scegli pubblico in cui è elencata la libreria Pubblico con tutti i visitatori e altri tipi di pubblico](assets/target_10_3.png)

1. Creare un&#39;altra esperienza facendo clic su **[!UICONTROL Add Experience Targeting]**.

Quindi aggiungi il contenuto per ogni pubblico:

1. Select è il nome della posizione scelto al momento dell’inserimento dell’offerta dinamica in Adobe Campaign.

   ![Attività Targeting esperienza con il percorso v_rawbox selezionato nell&#39;elenco Percorso Select](assets/target_15.png)

1. Fare clic sul pulsante a discesa e selezionare **[!UICONTROL Change Redirect Offer]**.

   ![Menu dei contenuti dell&#39;attività con Change Redirect Offer evidenziato](assets/target_content.png)

1. Select l’offerta di reindirizzamento creata in precedenza.

   ![Finestra di dialogo delle offerte di reindirizzamento di Select con l&#39;offerta del pubblico francese selezionata e il pulsante Salva](assets/target_content_2.png)

1. Segui gli stessi passaggi per la seconda esperienza.

La finestra **[!UICONTROL Target]** riepiloga l&#39;attività. Se necessario, puoi aggiungere altre esperienze.

![Passaggio di Target che elenca il pubblico francese come Esperienza A e il pubblico americano come Esperienza B con Aggiungi esperienza](assets/target_experience.png)

La finestra **[!UICONTROL Goal & Settings]** consente di personalizzare l&#39;attività impostando una priorità, un obiettivo o una durata.

La sezione **[!UICONTROL Reporting Settings]** consente di selezionare un&#39;azione e modificare i parametri che determineranno quando l&#39;obiettivo verrà raggiunto.

![Passaggio Obiettivo e impostazioni con metrica obiettivo impostata su Conversione e visualizzazione di una mbox per v6_rawbox](assets/target_experience_2.png)

## Anteprima e invio del messaggio {#preview-send-email}

In Adobe Campaign, ora puoi visualizzare in anteprima il messaggio e-mail e testarne il rendering su destinatari diversi.

Noterai che l’immagine cambia in base alle diverse esperienze create.

Ora puoi inviare la tua e-mail contenente un’offerta dinamica di Target.

![Anteprima e-mail per Marie Dupont con l&#39;immagine della Torre Eiffel fornita da Adobe Target per il pubblico francese](assets/target_20.png)
