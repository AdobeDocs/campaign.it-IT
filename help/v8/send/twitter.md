---
title: Pubblicare messaggi su X (Twitter) con Adobe Campaign
description: Scopri come utilizzare il modulo Adobe Campaign Social Marketing per pubblicare messaggi su X (precedentemente noto come Twitter) e inviare messaggi diretti ai tuoi follower
role: User
level: Beginner, Intermediate
exl-id: 0783e289-ae8e-4bb7-80f1-f90937a528c1
TQID: 'https://experienceleague.adobe.com/VWrEUKs-J0gBHkhpyqKOQie5DFcweMywIzxq-dhW4AE'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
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
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '937'
ht-degree: 2%
---
# Pubblicare messaggi su X (Twitter) con Adobe Campaign {#post-tw-messages}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come creare e pubblicare un post X, controllarlo con una bozza, inviare messaggi diretti ai follower e accedere ai dati di tracciamento in modo da ottenere un rendering esatto su una pagina di test X privata prima della pubblicazione.

>[!ENDSHADEBOX]

Adobe Campaign viene fornito con un modulo **Social Marketing** che consente di interagire con i clienti attuali e potenziali tramite X (precedentemente noto come Twitter).

Una volta configurata l’integrazione, puoi:

* Inviare messaggi diretti ai propri follower
* Pubblica sul tuo account X
* Raccogliere nuovi contatti recuperando i dati del profilo, che consente di eseguire campagne di targeting e, quando possibile, di implementare strategie cross-channel. Questa azione richiede il consenso dell’utente.


I passaggi di configurazione per integrare l&#39;account X con Adobe Campaign sono descritti in [Operazioni con Campaign e X (Twitter)](../connect/ac-tw.md).

## Creare e pubblicare un post X {#publish-on-tw}

Segui i passaggi seguenti per pubblicare un messaggio sul tuo account X:

1. Creare una consegna X

   Creare una nuova consegna basata sul modello di consegna **[!UICONTROL Tweet (twitter)]**.

   ![Finestra di dialogo per una nuova consegna con il modello di consegna Tweet (twitter) selezionato nell&#39;elenco dei modelli](assets/tw-new-delivery.png)

1. Select il target principale

   Select gli account a cui desideri inviare i post.

   ![Finestra di dialogo Destinazione Select nella scheda Destinazione principale con la destinazione dell&#39;account Twitter e il pulsante Aggiungi evidenziato](assets/tw-define-target.png)

   1. Fai clic sul collegamento **[!UICONTROL To]**.
   1. Fai clic sul pulsante **[!UICONTROL Add]**.
   1. Seleziona **[!UICONTROL A Twitter account]**.
   1. Nel campo **[!UICONTROL Folder]** selezionare la cartella del servizio che contiene l&#39;account X. Quindi seleziona l’account X a cui inviare il tweet.

1. Select la destinazione della bozza

   La scheda **[!UICONTROL Target of the proofs]** ti consente di definire l’account X da utilizzare per le consegne di test prima della consegna finale.

   Come descritto nei [passaggi di configurazione](../connect/ac-tw.md#tw-test-account), devi creare un account X di test privato dedicato all&#39;invio delle bozze.

   >[!NOTE]
   >
   >Se utilizzi lo stesso account di test X per tutte le consegne, puoi salvare la destinazione della bozza nel modello di consegna **[!UICONTROL Tweet]**, accessibile tramite il nodo **[!UICONTROL Resources > Templates > Delivery templates]**. La destinazione della bozza verrà quindi inserita per impostazione predefinita per ogni nuova consegna.

1. Definire il contenuto del post

   Immettere il contenuto del post nella scheda **[!UICONTROL Content]**.

   ![Scheda Contenuto di una consegna Tweet con il testo del post e un campo di personalizzazione immesso](assets/tw-delivery-content.png)

   >[!CAUTION]
   >
   >Quando si registra su X, si applicano le seguenti limitazioni:
   >
   >* Il messaggio non può superare i 140 caratteri.
   >* Formato HTML non supportato.
   >

1. Anteprima del post

   Sfoglia la scheda **[!UICONTROL Preview]** per controllare il rendering del post.

   ![Scheda Anteprima di una consegna Tweet che mostra il testo del post renderizzato con il nome del servizio](assets/tw-delivery-preview.png)

   1. Fare clic sulla scheda **[!UICONTROL Preview]**.
   1. Fare clic sul menu a discesa **[!UICONTROL Test personalization]** e selezionare **[!UICONTROL Service]**.
   1. Nel campo **[!UICONTROL Folder]** selezionare la cartella del servizio che contiene l&#39;account X.

1. Inviare una bozza

   Prima di pubblicare il tweet, assicurati di convalidarlo inviando una prova della pubblicazione: potrai quindi ottenere un rendering esatto della pubblicazione su una pagina di test X privata.

1. Pubblica il messaggio

   1. Una volta approvato il contenuto, fare clic sul pulsante **[!UICONTROL Send]**.
   1. Select **[!UICONTROL Deliver as soon as possible]** e fare clic sul pulsante **[!UICONTROL Analyze]**.
   1. Al termine dell’analisi, verifica il risultato.
   1. Fare clic su **[!UICONTROL Confirm delivery]**, quindi su **[!UICONTROL Yes]**.

## Inviare messaggi diretti ai follower {#direct-tw-messages}

Il flusso di lavoro tecnico **[!UICONTROL Synchronize Twitter accounts]** recupera l&#39;elenco degli X follower in modo da poter inviare loro messaggi diretti. [Ulteriori informazioni](../connect/ac-tw.md#synchro-tw-accounts)

Per inviare messaggi diretti ai tuoi follower, segui i passaggi seguenti:

1. Creare una consegna X basata sul modello di consegna incorporato **[!UICONTROL Tweet (Direct Message)]**.

1. Select il target principale

   ![Finestra di dialogo di destinazione di Select con mappatura sottoscrizioni visitatore e pulsante Aggiungi evidenziato per un messaggio diretto](assets/tw-dm-define-target.png)

   1. Select il collegamento **[!UICONTROL To]** e il pulsante **[!UICONTROL Add]**.

   1. Scegli un tipo di targeting

      * Select **[!UICONTROL Twitter subscribers]** per inviare un messaggio diretto a tutti i tuoi follower.

      * Select **[!UICONTROL Filter conditions]** per definire una query e visualizzarne il risultato. Scopri come creare un filtro in [Filtri avanzati](../audiences/create-filters.md#advanced-filters).

1. Select la destinazione della bozza dalla scheda **[!UICONTROL Target of the proofs]**: questo account riceverà la bozza del tuo messaggio diretto.

   Come descritto nei [passaggi di configurazione](../connect/ac-tw.md#tw-test-account), devi creare un account X di test privato dedicato all&#39;invio delle bozze.


   >[!NOTE]
   >
   >Se desideri inviare tutte le bozze dei messaggi diretti allo stesso account X, puoi salvare la destinazione della bozza nel modello di consegna **[!UICONTROL Tweet (Direct Message)]**, accessibile tramite il nodo **[!UICONTROL Resources > Templates > Delivery templates]**.

1. Immettere il contenuto del messaggio nella scheda **[!UICONTROL Content]**.

   ![Scheda Contenuto di una consegna di messaggi diretti di Twitter con testo del messaggio personalizzato](assets/tw-dm-content.png)

   I campi di personalizzazione possono essere utilizzati come per le consegne e-mail, ad esempio per aggiungere il nome del follower nel corpo del messaggio. Ulteriori informazioni in [Introduzione alla personalizzazione](../send/personalize.md).

1. Anteprima del messaggio

   Sfoglia la scheda **[!UICONTROL Preview]** per controllare il rendering del post.

   ![Scheda Anteprima di un messaggio diretto di Twitter che mostra il testo personalizzato per un utente iscritto selezionato](assets/tw-dm-preview.png)

   1. Fare clic sulla scheda **[!UICONTROL Preview]**.
   1. Fare clic sul menu a discesa **[!UICONTROL Test personalization]** e selezionare **[!UICONTROL Visitor Subscription]**.
   1. Scegli un account X con cui desideri verificare l’anteprima.

1. Inviare una bozza

   Prima di inviare il messaggio, assicurati di convalidarlo inviando [una bozza a un account di prova](../send/preview-and-proof.md): potrai quindi ottenere un rendering esatto del messaggio su un account X privato e controllare il contenuto e la personalizzazione.

1. Inviare il messaggio diretto

   1. Una volta approvato il contenuto, fare clic sul pulsante **[!UICONTROL Send]**.
   1. Select **[!UICONTROL Deliver as soon as possible]** e fare clic sul pulsante **[!UICONTROL Analyze]**.
   1. Al termine dell’analisi, verifica il risultato.
   1. Fare clic su **[!UICONTROL Confirm delivery]**, quindi su **[!UICONTROL Yes]**.

>[!CAUTION]
>
>Non puoi inviare più di 250 messaggi diretti al giorno. Per evitare di superare questa soglia, è possibile effettuare la consegna in ondate. Per ulteriori informazioni, consulta questa [sezione](configure-and-send.md#sending-using-multiple-waves).


## Accedere ai dati di tracciamento {#tw-tracking}

Nel modello di consegna **[!UICONTROL Tweet]** incorporato, il tracciamento è abilitato per impostazione predefinita.

I dati di tracciamento possono essere visualizzati nei report di consegna e nella scheda **[!UICONTROL Edit > Tracking]** della consegna e del servizio.

La configurazione di tracciamento è la stessa di una consegna e-mail. Ulteriori informazioni sul [tracciamento](tracking.md).

