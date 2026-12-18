---
audience: end-user
title: Progettare una consegna push avanzata per iOS
description: Scopri come progettare una consegna di notifiche push potenziata da iOS con Adobe Campaign Web
feature: Push
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 75a57ddb-558e-4dd2-a684-e63e51545554
TQID: 'https://experienceleague.adobe.com/dsY9ca4rRoixG-P-u6SG4gjfRCcT4xtjST7H7ZEiS70'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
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
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '1373'
ht-degree: 6%
---
# Progettare una consegna push iOS avanzata {#rich-push}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come definire i contenuti push avanzati di iOS con i modelli Predefinito, Base, Carosello e Timer e impostare audio, badge e opzioni avanzate in modo da poter personalizzare ulteriormente le notifiche push.

>[!ENDSHADEBOX]

>[!IMPORTANT]
>
>Prima di progettare una notifica push potenziata, è necessario configurare il connettore V2. Per la procedura dettagliata, consulta [questa pagina](https://experienceleague.adobe.com/it/docs/campaign-classic/using/sending-messages/sending-push-notifications/configure-the-mobile-app/configuring-the-mobile-application).

## Definire il contenuto di una notifica iOS {#push-message}

Una volta creata la consegna push, puoi definirne il contenuto utilizzando uno dei seguenti modelli:

* **Predefinito** consente di inviare notifiche con una semplice icona e un&#39;immagine associata.

* **Basic** può includere testo, immagini e pulsanti nelle notifiche.

* **Carosello** consente di inviare notifiche con testo e più immagini che gli utenti possono scorrere.

Per ulteriori informazioni su come personalizzare questi modelli, accedi alle schede seguenti.

>[!BEGINTABS]

>[!TAB Predefinito]

1. Scegli **[!UICONTROL General notification (Alert, Sound, Badge)]** come **[!UICONTROL Notification type]**.

1. Dall&#39;elenco a discesa **[!UICONTROL Notification Type]**, selezionare **[!UICONTROL Default]**.

   ![Scheda Generale con elenco a discesa Tipo di notifica Predefinito, Base, Carosello e Timer](assets/rich_push_ios_default_1.png)

1. Nel campo **[!UICONTROL Title]**, immettere l&#39;etichetta del titolo che si desidera visualizzare nell&#39;elenco delle notifiche disponibili dal centro notifiche.

   Questo campo consente di definire il valore del parametro **title** del payload di notifica iOS.

1. Facoltativamente, aggiungi **[!UICONTROL Subtitle]**, che corrisponde al parametro **subtitle** del payload di notifica di iOS.

1. Immettere il contenuto del messaggio nella sezione **[!UICONTROL Message content]** della procedura guidata.

   ![Scheda Generale con il tipo di notifica predefinito, il titolo e il contenuto del messaggio compilati](assets/rich_push_ios_default_2.png)

1. Passare alla scheda **[!UICONTROL Sound and Badge]** per personalizzare ulteriori impostazioni, ad esempio le opzioni audio e di badge per le notifiche. [Ulteriori informazioni](#sound-badge)

   ![Scheda Suono e badge con le impostazioni Pulisci badge selezionate, Modalità avviso critico e Nome suono](assets/rich_push_ios_default_3.png)

1. Dalla scheda **[!UICONTROL Application variables]**, **[!UICONTROL Application variables]** viene aggiunto automaticamente. Consentono di definire il comportamento di notifica; ad esempio, puoi configurare una schermata di un’applicazione specifica da visualizzare quando l’utente attiva la notifica.

1. Per ulteriori personalizzazioni, esplora **[!UICONTROL Advanced options]** disponibile per le notifiche push. [Ulteriori informazioni](#push-advanced)

   ![Scheda Avanzate con campi Thread-id, Category, Target Content id, Launch image e Relevance score](assets/rich_push_ios_default_4.png)

1. Una volta configurata la notifica, fare clic sulla scheda **[!UICONTROL Preview]** per visualizzare l&#39;anteprima della notifica.

>[!TAB Base]

1. Scegli **[!UICONTROL General notification (Alert, Sound, Badge)]** come **[!UICONTROL Notification type]**.

1. Dall&#39;elenco a discesa **[!UICONTROL Notification Type]**, selezionare **[!UICONTROL Basic]**.

   ![Elenco a discesa Tipo di notifica con Basic selezionato, aggiunta dei campi Titolo espanso e Messaggio espanso](assets/rich_push_ios_basic_1.png)

1. Per comporre il messaggio, immettere il testo nei campi **[!UICONTROL Title]**,**[!UICONTROL Expanded message]**, **[!UICONTROL Message]** e **[!UICONTROL Expanded message]**.

   Il testo **[!UICONTROL Message]** viene visualizzato nella visualizzazione compressa mentre **[!UICONTROL Expanded message]** viene visualizzato quando la notifica viene espansa.

   ![Notifica di base con i campi Titolo, Titolo espanso, Messaggio ed Messaggio espanso compilati](assets/rich_push_ios_basic_2.png)

1. Facoltativamente, aggiungi **[!UICONTROL Subtitle]**, che corrisponde al parametro **subtitle** del payload di notifica di iOS.

1. Passare alla scheda **[!UICONTROL Sound and Badge]** per personalizzare ulteriori impostazioni, ad esempio le opzioni audio e di badge per le notifiche. [Ulteriori informazioni](#sound-badge)

1. Dalla scheda **[!UICONTROL Application variables]**, **[!UICONTROL Application variables]** viene aggiunto automaticamente. Consentono di definire il comportamento di notifica; ad esempio, puoi configurare una schermata di un’applicazione specifica da visualizzare quando l’utente attiva la notifica.

1. Per ulteriori personalizzazioni, esplora **[!UICONTROL Advanced options]** disponibile per le notifiche push. [Ulteriori informazioni](#push-advanced)

   ![Scheda Avanzate con campi Thread-id, Category, Target Content id, Launch image e Relevance score](assets/rich_push_ios_default_4.png)

1. Nel menu **[!UICONTROL Color options]** immettere i codici colore esadecimali per **[!UICONTROL Title]**, **[!UICONTROL Message]** e **[!UICONTROL Background]**.

   ![Scheda Opzioni colore con i campi Colore titolo, Colore messaggio e Colore sfondo](assets/rich_push_ios_basic_3.png)

Dopo aver definito il contenuto del messaggio, puoi utilizzare gli abbonati di prova per visualizzare in anteprima e verificare il messaggio.

>[!TAB Carosello]

1. Scegli **[!UICONTROL General notification (Alert, Sound, Badge)]** come **[!UICONTROL Notification type]**.

1. Dall&#39;elenco a discesa **[!UICONTROL Notification Type]**, selezionare **[!UICONTROL Carousel]**.

   ![Elenco a discesa Tipo di notifica con carosello selezionato, aggiunta delle schede Opzioni colore e Opzioni carosello](assets/rich_push_ios_carousel_1.png)

1. Per comporre il messaggio, immettere il testo nei campi **[!UICONTROL Title]**, **[!UICONTROL Expanded Title]** e **[!UICONTROL Message]**.

   ![Notifica carosello con i campi Titolo, Titolo espanso e Messaggio compilati](assets/rich_push_ios_carousel_2.png)

1. Passare alla scheda **[!UICONTROL Sound and Badge]** per personalizzare ulteriori impostazioni, ad esempio le opzioni audio e di badge per le notifiche. [Ulteriori informazioni](#sound-badge)

1. Dalla scheda **[!UICONTROL Application variables]**, **[!UICONTROL Application variables]** viene aggiunto automaticamente. Consentono di definire il comportamento di notifica; ad esempio, puoi configurare una schermata di un’applicazione specifica da visualizzare quando l’utente attiva la notifica.

   ![Scheda Avanzata di una notifica Carosello con i campi ID thread, ID contenuto di destinazione e Azione di clic](assets/rich_push_ios_carousel_4.png)

1. Per ulteriori personalizzazioni, esplora **[!UICONTROL Advanced options]** disponibile per le notifiche push. [Ulteriori informazioni](#push-advanced)

1. Nel menu **[!UICONTROL Color options]** immettere i codici colore esadecimali per **[!UICONTROL Title]**, **[!UICONTROL Message]** e **[!UICONTROL Background]**.

1. Scegliere il funzionamento di **[!UICONTROL Carousel]** nella scheda **[!UICONTROL Carousel options]**:

   * **[!UICONTROL Auto]**: passa automaticamente da un&#39;immagine all&#39;altra sotto forma di diapositive, passando a intervalli predefiniti.
   * **[!UICONTROL Manual]**: consente agli utenti di scorrere manualmente tra le diapositive per spostarsi tra le immagini.

1. Fai clic su **[!UICONTROL Add image]** e immetti **[!UICONTROL Image URL]**, **[!UICONTROL Text]** e **[!UICONTROL Action URL]**.

   Assicurati di includere un minimo di tre immagini e un massimo di cinque.

   ![Scheda Opzioni carosello con modalità di funzionamento manuale e elenco di immagini con URI azione](assets/rich_push_ios_carousel_3.png)

Dopo aver definito il contenuto del messaggio, puoi utilizzare gli abbonati di prova per visualizzare in anteprima e verificare il messaggio.

>[!TAB Timer]

1. Scegli **[!UICONTROL General notification (Alert, Sound, Badge)]** come **[!UICONTROL Notification type]**.

1. Dall&#39;elenco a discesa **[!UICONTROL Notification Type]**, selezionare **[!UICONTROL Timer]**.

   ![Elenco a discesa Tipo di notifica con Timer selezionato, aggiunta delle schede Opzioni colore e Opzioni timer](assets/rich_push_ios_timer_1.png)

1. Per comporre il messaggio, immettere il testo nei campi **[!UICONTROL Title]**, **[!UICONTROL Expanded title]**, **[!UICONTROL Message]** e **[!UICONTROL Expanded message]**.

   Il testo **[!UICONTROL Message]** viene visualizzato nella visualizzazione compressa mentre **[!UICONTROL Expanded message]** viene visualizzato quando la notifica viene espansa.

   ![Notifica con timer con i campi Titolo, Titolo espanso e Messaggio compilati](assets/rich_push_ios_timer_2.png)

1. Facoltativamente, aggiungi **[!UICONTROL Subtitle]**, che corrisponde al parametro **subtitle** del payload di notifica di iOS.

1. Passare alla scheda **[!UICONTROL Sound and Badge]** per personalizzare ulteriori impostazioni, ad esempio le opzioni audio e di badge per le notifiche. [Ulteriori informazioni](#sound-badge)

1. Dalla scheda **[!UICONTROL Application variables]**, **[!UICONTROL Application variables]** viene aggiunto automaticamente. Consentono di definire il comportamento di notifica; ad esempio, puoi configurare una schermata di un’applicazione specifica da visualizzare quando l’utente attiva la notifica.

1. Per ulteriori personalizzazioni, esplora **[!UICONTROL Advanced options]** disponibile per le notifiche push. [Ulteriori informazioni](#push-advanced)

1. Nel menu **[!UICONTROL Color options]** immettere i codici colore esadecimali per **[!UICONTROL Title]**, **[!UICONTROL Message]** e **[!UICONTROL Background]**.

   ![Scheda Opzioni colore con i campi Colore titolo, Colore messaggio, Colore sfondo e Colore timer](assets/rich_push_ios_timer_4.png)

1. Dalla scheda **[!UICONTROL Timer]**, imposta **[!UICONTROL Timer duration]** in secondi o **[!UICONTROL Timer end timestamp]** su un timestamp epoca specifico.

1. Immettere il testo e l&#39;immagine che verranno visualizzati dopo la scadenza del timer nei campi **[!UICONTROL Alternate title]**, **[!UICONTROL Alternate message]** e **[!UICONTROL Alternate image]**.

   ![Scheda Opzioni timer con i campi Titolo alternativo, Durata timer, Immagine alternativa e Messaggio alternativo](assets/rich_push_ios_timer_3.png)

Dopo aver definito il contenuto del messaggio, puoi utilizzare gli abbonati di prova per visualizzare in anteprima e verificare il messaggio.

>[!ENDTABS]

## Impostazioni avanzate della notifica push {#push-advanced}

### Opzioni audio e badge {#sound-badge}

| Parametro | Descrizione |
|---------|---------|
| **[!UICONTROL Clean Badge]** | Abilita questa opzione per aggiornare il valore del badge. |
| **[!UICONTROL Value]** | Impostare un numero che verrà utilizzato per visualizzare direttamente sull&#39;icona dell&#39;applicazione il numero di nuove informazioni non lette. |
| **[!UICONTROL Critical alert mode]** | Abilita questa opzione per aggiungere un suono alla notifica anche se il telefono dell’utente è impostato sulla modalità di attivazione o se l’iPhone è disattivato. |
| **[!UICONTROL Name]** | Select il suono che il terminale mobile deve riprodurre quando viene ricevuta la notifica. |
| **[!UICONTROL Volume]** | Impostare il volume dell&#39;audio da 0 a 100. I suoni devono essere inclusi nell&#39;applicazione e definiti al momento della creazione del servizio. |

### Opzioni avanzate {#notification-options}

| Parametro | Descrizione |
|---------|---------|
| **[!UICONTROL Mutable content]** | Abilita questa opzione per consentire all’app mobile di scaricare contenuti multimediali. |
| **[!UICONTROL Thread-id]** | Imposta l’identificatore utilizzato per raggruppare le notifiche correlate. |
| **[!UICONTROL Category]** | Imposta il nome dell&#39;ID categoria che visualizzerà i pulsanti di azione. Queste notifiche forniscono all’utente un modo più rapido per eseguire diverse attività in risposta a una notifica senza aprire o esplorare l’applicazione. |
| **[!UICONTROL Target content ID]** | Impostare un identificatore utilizzato per impostare la finestra dell&#39;applicazione da portare avanti quando viene aperta la notifica. |
| **[!UICONTROL Launch image]** | Imposta il nome del file dell&#39;immagine di avvio da visualizzare. Se l’utente sceglie di avviare l’applicazione, verrà visualizzata l’immagine selezionata invece della schermata di avvio dell’applicazione. |
| **[!UICONTROL Click action]** | Imposta l’azione associata a un utente che fa clic sulla notifica. |
| **[!UICONTROL Interruption level]** | <ul><li>Attivo: per impostazione predefinita, il sistema presenta immediatamente la notifica, illumina lo schermo e può riprodurre un suono. Le notifiche non interrompono le modalità Focus.</li><li>Passivo: il sistema aggiunge la notifica all’elenco delle notifiche senza accendere lo schermo o riprodurre un suono. Le notifiche non interrompono le modalità Focus.</li><li> Sensibile al tempo: il sistema presenta immediatamente la notifica, accende lo schermo, può riprodurre un suono e interrompere le modalità di messa a fuoco. Questo livello non richiede un’autorizzazione speciale da Apple.</li><li>Critico: il sistema presenta immediatamente la notifica, illumina lo schermo e ignora le modalità di disattivazione audio o di messa a fuoco. Tieni presente che questo livello richiede un’autorizzazione speciale da parte di Apple.</li></ul> |
| **[!UICONTROL Relevance score]** | Imposta un punteggio di rilevanza da 0 a 100. Il sistema utilizza questa funzione per ordinare le notifiche nel riepilogo delle notifiche. |
