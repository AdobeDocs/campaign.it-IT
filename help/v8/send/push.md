---
title: Inviare notifiche push con Adobe Campaign
description: Introduzione alle notifiche push in Campaign
feature: Push
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: f04c6e0c-f2b9-496a-9697-04ef4c3411ee
TQID: 'https://experienceleague.adobe.com/p2PfMRhMJi7WEDptyTEzpSp6u6WVFjqSvaC9g8Qaq9g'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: b12f6872-9271-4369-85e5-86969a0b99a2
    internal-label: APIs
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: a4657621-810c-498b-8a27-7ced9c176dda
    internal-label: Push notifications
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '1192'
ht-degree: 10%
---
# Creare e inviare notifiche push{#push-notifications-create}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come creare notifiche push iOS e Android dai modelli di consegna e immettere valori di variabili di applicazione che ti consentano di definire il comportamento delle notifiche, quindi di testare, inviare e monitorare le consegne.

>[!ENDSHADEBOX]

Le consegne tramite app mobile ti consentono di inviare notifiche ai dispositivi iOS e Android.

Prima di iniziare a inviare notifiche push con Adobe Campaign, è necessario assicurarsi che le configurazioni e le integrazioni siano attive nell’app mobile e per i tag in Adobe Experience Platform. [Ulteriori informazioni sulla configurazione push.](push-settings.md).

>[!CAUTION]
>
>Alcune modifiche importanti al servizio Android Firebase Cloud Messaging (FCM) verranno rilasciate nel 2024 e potrebbero influire sull’implementazione di Adobe Campaign. Per supportare questa modifica, potrebbe essere necessario aggiornare la configurazione dei servizi di abbonamento per i messaggi push Android. Puoi già verificare e intervenire.

## Creare la prima notifica push {#push-create}

Questa sezione descrive gli elementi specifici per la consegna delle notifiche di iOS e Android.

>[!IMPORTANT]
>
>Nel contesto di una distribuzione [Enterprise (FFDA)](../architecture/enterprise-deployment.md), la registrazione mobile è ora **asincrona**. [Ulteriori informazioni](../architecture/staging.md)


Per creare una nuova consegna, passare alla scheda **[!UICONTROL Campaigns]**, fare clic su **[!UICONTROL Deliveries]** e fare clic sul pulsante **[!UICONTROL Create]** sopra l&#39;elenco delle consegne esistenti.

![Elenco delle consegne nella scheda Campagne con il collegamento Consegne evidenziato e una freccia sul pulsante Crea](assets/delivery_step_1.png)


Per impostazione predefinita, Adobe Campaign viene fornito con due modelli di consegna: uno per iOS e uno per Android. Puoi duplicarli per definire le tue impostazioni. Di seguito sono riportati i passaggi per configurare una consegna push in base a questi modelli.

>[!BEGINTABS]

>[!TAB iOS]

Per inviare notifiche sui dispositivi iOS, effettua le seguenti operazioni:

1. Select il modello di consegna **[!UICONTROL Deliver on iOS]**.

   ![Elenco modelli di consegna con consegna su iOS (ios) selezionato prima di fare clic su Continua](assets/push_ios_1.png)

1. Per definire la destinazione della notifica, fare clic sul collegamento **[!UICONTROL To]**, quindi su **[!UICONTROL Add]**.

   ![Finestra di dialogo di destinazione di Select con mappatura delle applicazioni in abbonamento e il pulsante Aggiungi nella popolazione target della consegna](assets/push_ios_2.png)

1. Select **[!UICONTROL Subscribers of an iOS mobile application (iPhone, iPad)]**, selezionare il servizio relativo all&#39;app mobile, quindi selezionare la versione iOS dell&#39;applicazione.

   ![Passaggio del tipo di destinazione con gli abbonati a un&#39;applicazione mobile iOS (iPhone, iPad) selezionata](assets/push_ios_3.png)

1. Scegli **[!UICONTROL Notification type]** tra **[!UICONTROL General notification (Alert, Sound, Badge)]** o **[!UICONTROL Silent notification]**.

   ![Scheda Generale con Tipo di notifica: Notifica generale (avviso, suono, badge) o Notifica silenziosa](assets/push_ios_4.png)

   >[!NOTE]
   >
   >La modalità **Invio automatico** consente di inviare una notifica &quot;invisibile all&#39;utente&quot; a un&#39;app mobile. L’utente non viene informato dell’arrivo della notifica. Viene trasferita direttamente all’applicazione.

1. Nel campo **[!UICONTROL Title]**, immettere l&#39;etichetta del titolo che si desidera visualizzare nell&#39;elenco delle notifiche disponibili dal centro notifiche.

   Questo campo consente di definire il valore del parametro **title** del payload di notifica iOS.

1. Puoi aggiungere un valore **[!UICONTROL Subtitle]** del parametro **subtitle** del payload di notifica di iOS.

1. Immettere il contenuto del messaggio nella sezione **[!UICONTROL Message content]** della procedura guidata.

1. Dalla scheda **[!UICONTROL Sound and Badge]**, è possibile modificare le opzioni seguenti:

   * **[!UICONTROL Clean Badge]**: abilitare questa opzione per aggiornare il valore del badge.

   * **[!UICONTROL Value]**: impostare un numero che verrà utilizzato per visualizzare direttamente sull&#39;icona dell&#39;applicazione il numero di nuove informazioni non lette.

   * **[!UICONTROL Critical alert mode]**: abilita questa opzione per aggiungere un suono alla notifica anche se il telefono dell&#39;utente è impostato sulla modalità di attivazione o se l&#39;iPhone è disattivato.

   * **[!UICONTROL Name]**: selezionare il suono che verrà riprodotto dal terminale mobile alla ricezione della notifica.

   * **[!UICONTROL Volume]**: volume dell&#39;audio da 0 a 100.

     >[!NOTE]
     > 
     >I suoni devono essere inclusi nell&#39;applicazione e definiti al momento della creazione del servizio.
     >

   ![Scheda Suono e badge con valore badge, Distintivo pulito, modalità avviso critico e impostazioni nome audio](assets/push_ios_5.png)

1. Dalla scheda **[!UICONTROL Application variables]**, **[!UICONTROL Application variables]** viene aggiunto automaticamente. Consentono di definire il comportamento di notifica; ad esempio, puoi configurare una schermata di un’applicazione specifica da visualizzare quando l’utente attiva la notifica.

1. Dalla scheda **[!UICONTROL Advanced]**, è possibile modificare le seguenti opzioni generali:

   * **[!UICONTROL Mutable content]**: abilitare questa opzione per consentire all&#39;app mobile di scaricare contenuti multimediali.

   * **[!UICONTROL Thread-id]**: identificatore utilizzato per raggruppare le notifiche correlate.

   * **[!UICONTROL Category]**: nome dell&#39;ID categoria che visualizzerà i pulsanti di azione. Queste notifiche forniscono all’utente un modo più rapido per eseguire diverse attività in risposta a una notifica senza aprire o esplorare l’applicazione.

   ![Scheda Avanzate con contenuto variabile, ID thread e campi Categoria evidenziati](assets/push_ios_6.png)

1. Per le notifiche sensibili all’ora, puoi specificare le seguenti opzioni:

   * **[!UICONTROL Target content ID]**: identificatore utilizzato per individuare la finestra dell&#39;applicazione da portare avanti quando viene aperta la notifica.

   * **[!UICONTROL Launch image]**: nome del file dell&#39;immagine di avvio da visualizzare. Se l’utente sceglie di avviare l’applicazione, verrà visualizzata l’immagine selezionata invece della schermata di avvio dell’applicazione.

   * **[!UICONTROL Interruption level]**:

     * **[!UICONTROL Active]**: per impostazione predefinita, il sistema visualizza immediatamente la notifica, illumina lo schermo e può riprodurre un suono. Le notifiche non interrompono le modalità Focus.

     * **[!UICONTROL Passive]**: il sistema aggiunge la notifica all&#39;elenco delle notifiche senza accendere lo schermo o riprodurre un suono. Le notifiche non interrompono le modalità Focus.

     * **[!UICONTROL Time sensitive]** Il sistema presenta immediatamente la notifica, accende lo schermo, può riprodurre un suono e interrompere le modalità di messa a fuoco. Questo livello non richiede un’autorizzazione speciale da Apple.

     * **[!UICONTROL Critical]** Il sistema visualizza immediatamente la notifica, illumina lo schermo e ignora le modalità di disattivazione audio o di attivazione. Tieni presente che questo livello richiede un’autorizzazione speciale da parte di Apple.

   * **[!UICONTROL Relevance score]**: impostare un punteggio di rilevanza da 0 a 100. Il sistema utilizza questa funzione per ordinare le notifiche nel riepilogo delle notifiche.

   ![Scheda Avanzate con ID contenuto di destinazione, immagine di lancio, livello di interruzione e punteggio di pertinenza compilata](assets/push_ios_7.png)

1. Una volta configurata la notifica, fare clic sulla scheda **[!UICONTROL Preview]** per visualizzare l&#39;anteprima della notifica.

   ![Scheda Anteprima che mostra il titolo e il messaggio della notifica push di iOS in un mockup di telefono](assets/push-ios-preview.png)


>[!TAB Android]

Per inviare notifiche sui dispositivi Android, effettua le seguenti operazioni:

1. Select il modello di consegna **[!UICONTROL Deliver on Android (android)]**.

   ![Elenco modelli di consegna con consegna su Android (Android) selezionato prima di fare clic su Continua](assets/push-template-android.png)

   >[!NOTE]
   > 
   >Con le API FCM più recenti (HTTP v1), devi aggiornare i **modelli di consegna** per le notifiche push di Android per aumentare il numero di messaggi batch. A questo scopo, sfoglia le proprietà del modello di consegna Android e, nella scheda **Consegna**, imposta la [quantità batch messaggi](../../v8/send/configure-and-send.md#delivery-batch-quantity) su **256**. Applica questa modifica a tutti i modelli di consegna utilizzati per le consegne Android e a tutte le consegne Android esistenti.


1. Per definire la destinazione della notifica, fare clic sul collegamento **[!UICONTROL To]**, quindi su **[!UICONTROL Add]**.

   ![Finestra di dialogo di destinazione di Select con mappatura delle applicazioni in abbonamento e pulsante Aggiungi per la consegna di Android](assets/push-android-select-target.png)

1. Select **[!UICONTROL Subscribers of an Android mobile application]**, scegli il servizio relativo alla tua app mobile (Neotrips, in questo caso), quindi seleziona la versione Android dell&#39;applicazione.

   ![Passaggio del tipo di destinazione con gli abbonati a un&#39;applicazione mobile Android selezionata](assets/push-android-subscribers.png)

1. Quindi inserisci il contenuto per la notifica.

   ![Scheda Contenuto consegna Android con le opzioni Tipo di messaggio, Testo del messaggio e Tabella delle variabili dell&#39;applicazione](assets/push-android-content.png)

1. Fai clic sull&#39;icona **[!UICONTROL Insert emoticon]** per inserire gli emoticon nella notifica push.

1. Nel campo **[!UICONTROL Application variables]**, immettere il valore di ciascuna variabile. Ad esempio, puoi configurare una schermata dell’applicazione specifica da visualizzare quando l’utente attiva la notifica.

1. Una volta configurata la notifica, fare clic sulla scheda **[!UICONTROL Preview]** per visualizzare l&#39;anteprima della notifica.

   <!--![](assets/push-android-preview.png)-->

>[!ENDTABS]


## Testare, inviare e monitorare le notifiche push {#push-test}

Per inviare una bozza e la consegna finale, utilizza lo stesso processo utilizzato per le altre consegne.

Scopri come convalidare una consegna in [Anteprima e test dell&#39;e-mail](preview-and-proof.md).

Scopri come confermare e inviare la consegna in [Inviare e monitorare le e-mail](send.md)

Dopo aver inviato i messaggi, puoi monitorare e tenere traccia delle consegne. Ulteriori informazioni sui motivi degli errori di recapito delle notifiche push sono disponibili in [Tipi di errore per le notifiche push](delivery-failures.md#push-error-types).

