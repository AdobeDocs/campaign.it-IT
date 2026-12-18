---
product: campaign
title: Forum di discussione
description: Scopri come utilizzare i forum di discussione di Campaign
feature: Campaigns, Resource Management
version: Campaign v8, Campaign Classic v7
role: User
exl-id: c2336507-beea-4ddb-aa8c-1ec591eb5683
TQID: 'https://experienceleague.adobe.com/I855vY4L1Lz8qBtecg-bvTf-Rh2ci6Wd8MCsKJ7UqVo'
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
  - id: 8d5d4b17-44c6-5e7b-891c-b4277613013d
    internal-label: Resource Management
subfeature_v2:
  - id: efa38731-2723-4334-8d8b-a778af834835
    internal-label: Access management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '601'
ht-degree: 0%
---
# Forum di discussione{#discussion-forums}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come accedere e pubblicare su un forum, abbonarti in modo da poter ricevere un&#39;e-mail di notifica ogni volta che viene pubblicato un messaggio e risolvere eventuali problemi di consegna delle notifiche.

>[!ENDSHADEBOX]

Gli operatori Adobe Campaign possono utilizzare i forum di discussione per condividere informazioni. Ognuno dei seguenti elementi ha un proprio forum: piani, programmi, campagne, risorse di marketing, simulazioni, stock. Ogni operatore ha anche un forum personale. Tutte le discussioni sono pubbliche, anche sui forum personali.

Gli operatori possono iscriversi a un forum per ricevere un’e-mail di notifica ogni volta che viene pubblicato un messaggio.

## Accedere a un forum {#accessing-a-forum}

Per accedere a un forum, passare a un dashboard e fare clic sul collegamento **[!UICONTROL Forum]** nell&#39;angolo superiore destro.

![Dashboard di Campaign con una freccia che punta al collegamento del forum e all&#39;elenco delle discussioni.](assets/mrm-forum-icon.png)

I messaggi e le relative risposte vengono visualizzati dal più recente al meno recente.

Per avviare un nuovo thread, fare clic sul pulsante **[!UICONTROL Add a discussion]** nell&#39;angolo superiore destro. Viene visualizzata la casella **[!UICONTROL Discussion forum]** (vedere di seguito).

![Finestra di dialogo del forum di discussione con oggetto, messaggio, operatore da notificare, allegare un documento e creare il messaggio.](assets/mrm-forum-new-thread.png)


Immettere il testo nel campo **[!UICONTROL Message]** e un titolo di discussione nel campo **[!UICONTROL Subject]**.

Gli operatori che hanno già pubblicato un messaggio in questo forum ricevono una notifica per impostazione predefinita. Puoi selezionare un operatore aggiuntivo da notificare. Per notificare più operatori, seleziona un gruppo di operatori.

È possibile aggiungere un allegato al messaggio utilizzando il pulsante **[!UICONTROL Browse...]**. L’allegato verrà incluso anche nell’e-mail di notifica. Gli allegati possono essere inviati solo singolarmente: per inviare diversi file, è necessario comprimerli in un file .zip.

>[!CAUTION]
>
>Una volta inserito nel forum, il messaggio non può più essere modificato o eliminato.

## Pubblica nel forum personale di un operatore {#posting-to-the-personal-forum-of-an-operator}

Puoi inviare un messaggio al forum di un operatore. I forum personali sono pubblici e tutti gli operatori possono visualizzare il messaggio. L’operatore riceve una notifica e-mail ogni volta che un utente pubblica sul proprio forum personale.

Per accedere al forum di un operatore, puoi effettuare le seguenti operazioni:

* Individua la cartella **[!UICONTROL Administration > Access management > Operators]** di Campaign Explorer, seleziona l’operatore per aprire il dashboard, quindi fai clic sul collegamento **[!UICONTROL Forum]** nell’angolo in alto a destra.
* Trova il nome dell’operatore nell’interfaccia utente di Adobe Campaign (tramite un messaggio inviato al forum da questo operatore, a cui viene assegnata un’attività) e fai clic su di esso per accedere al dashboard dell’operatore.

## Iscriviti a un forum {#subscribing-to-a-forum}

La sottoscrizione a un forum consente di seguire tutte le discussioni. Una volta effettuato l’abbonamento, riceverai una notifica e-mail ogni volta che un messaggio viene inviato al forum.

Per rispondere a un messaggio, fai clic sul corpo dell’e-mail, quindi accedi all’interfaccia web di Adobe Campaign.

* Per iscriversi a un forum, fare clic sul pulsante **[!UICONTROL Follow discussions]** nella sezione superiore destra sopra l&#39;elenco dei messaggi.

  La sezione diventa blu e mostra che hai effettuato l’iscrizione al forum.

* Per annullare l&#39;iscrizione a un forum, fare clic sul pulsante **[!UICONTROL Unsubscribe]**.

* Nel dashboard personale sono elencati i forum a cui sei abbonato. Fai clic sul collegamento **[!UICONTROL Subscription to discussion forums]** per visualizzare l&#39;elenco, quindi fai clic sull&#39;elemento che ti interessa per accedere al relativo forum.

  ![Dashboard dell&#39;operatore con l&#39;elenco Sottoscrizioni ai forum di discussione evidenziato.](assets/forum-subscribed.png)


## Risoluzione dei problemi di consegna delle notifiche {#checking-notification-delivery}

Se gli operatori abbonati a un forum non ricevono le notifiche previste:

* Verifica che gli indirizzi e-mail vengano immessi nei profili dell’operatore.
* Individua la cartella **[!UICONTROL Administration > Production > Technical workflows > Campaign processes]** di Campaign Explorer e verifica che il flusso di lavoro **[!UICONTROL Jobs in discussion forums]** sia avviato senza errori.
* Controlla i registri di consegna:

  * Nella home page di Adobe Campaign, passa a **[!UICONTROL Campaigns > Navigation > Deliveries]**, quindi apri la consegna **[!UICONTROL Discussion forum notification]**.
  * In Esplora campagne, passa a **[!UICONTROL Administration > Production > Objects created automatically > Technical deliveries > Workflow notifications]**, quindi fai clic su **[!UICONTROL Discussion forum notifications]**.

  Nella casella **[!UICONTROL Discussion forum notifications]**, i registri di consegna si trovano nella scheda **[!UICONTROL Edit > Delivery]**. È inoltre possibile visualizzare le schede **[!UICONTROL Tracking > Log]** e **[!UICONTROL Exclusion causes]**.
