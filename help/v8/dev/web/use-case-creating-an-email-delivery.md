---
product: campaign
title: 'Caso d’uso: creare una consegna e-mail'
description: 'Caso d’uso: creare una consegna e-mail'
feature: Web Apps, Web Forms, Landing Pages, Email Design
version: Campaign v8, Campaign Classic v7
exl-id: e2679f12-459b-466d-9c82-60a28363b104
TQID: 'https://experienceleague.adobe.com/5j2bwBpCx4WAyHD4jyypi5EMhw3NS-11-HkoTQ9AnU4'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
  - id: b631758a-142d-425f-b9aa-f756d85cb979
    internal-label: Campaign Email Designer
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: f391046b-0cf3-4e76-bd3b-97fe06654506
    internal-label: Web Apps
  - id: ed29abcd-b6a8-4d4b-ab8b-b7e746973281
    internal-label: Web Forms
  - id: d7be2b01-dc9c-40f7-aace-a151707504ed
    internal-label: Landing pages
  - id: e739ee2b-6228-412e-878f-45de0791417d
    internal-label: Use cases
  - id: c8da4fdd-eb94-4751-a43c-f82733fb2d6e
    internal-label: Email design
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '905'
ht-degree: 1%
---
# Caso d’uso: creare una consegna e-mail{#use-case-creating-an-email-delivery}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come progettare una consegna di e-mail con l&#39;Editor di contenuti digitali selezionando il contenuto, progettando il messaggio e aggiungendo un collegamento a una pagina speculare in modo che i destinatari possano visualizzare il contenuto della consegna in un browser.

>[!ENDSHADEBOX]

In questo caso d’uso, scoprirai i passaggi per progettare una consegna e-mail utilizzando Adobe Campaign Digital Content Editor (DCE).

Il nostro obiettivo finale è quello di creare una consegna con un modello personalizzato contenente:

* Un indirizzo diretto per un destinatario (utilizzando nomi e nomi)
* Due tipi di collegamenti a un URL esterno
* Una pagina mirror
* Collegamento a un&#39;applicazione Web

>[!NOTE]
>
>Prima di iniziare, è necessario disporre di almeno un **modello HTML** configurato per ospitare il contenuto delle consegne future.
>
>Nella consegna **[!UICONTROL Properties]**, assicurati che **[!UICONTROL Content editing mode]** (nella scheda **[!UICONTROL Advanced]**) sia impostato su **[!UICONTROL DCE]**. Per garantire il funzionamento ottimale dell&#39;editor, consulta le [best practice per la modifica dei contenuti](content-editing-best-practices.md).

## Passaggio 1: creazione di una consegna {#step-1---creating-a-delivery}

Per creare una nuova consegna, posiziona il cursore nella scheda **Campagne** e fai clic su **Consegne**. Fai clic sul pulsante **Crea** sopra l&#39;elenco delle consegne esistenti. Per ulteriori informazioni sulla creazione di consegne, consulta [questa pagina](https://experienceleague.adobe.com/en/docs/campaign-classic/using/sending-messages/about-email-channel){target="_blank"}.

![Elenco delle consegne nella scheda Campagne con il pulsante Crea utilizzato per avviare una nuova consegna.](assets/delivery_step_1.png)

## Passaggio 2: selezione di un modello {#step-2---selecting-a-template}

Select un modello di consegna, quindi assegna un nome alla consegna. Questo nome sarà visibile solo agli utenti della console Adobe Campaign e non ai destinatari; tuttavia, questa intestazione verrà visualizzata nell’elenco delle consegne. Fai clic su **[!UICONTROL Continue]**.

![Finestra di dialogo per la creazione della consegna con il modello di consegna e-mail, un campo Etichetta e il pulsante Continua.](assets/dce_delivery_model.png)

## Passaggio 3: selezione del contenuto {#step-3---selecting-a-content}

Digital Content Editor viene fornito con vari modelli pronti all’uso con strutture diverse (colonne, aree di testo, ecc.).

Select il modello di contenuto che si desidera utilizzare, quindi fare clic sul pulsante **[!UICONTROL Start with the selected content]** per visualizzare il modello nella consegna creata.

![Passaggio del contenuto di consegna in cui sono elencati i modelli di contenuto con il pulsante Inizia con il contenuto selezionato.](assets/dce_select_model.png)

È inoltre possibile importare contenuto HTML creato al di fuori di Adobe Campaign selezionando **[!UICONTROL From a file]**.

![Modelli di contenuto disponibili con l&#39;opzione Da un file evidenziata.](assets/dce_select_from_file_template.png)

Puoi salvare questo contenuto come modello da utilizzare in futuro. Una volta creato un modello di contenuto personalizzato, puoi visualizzarne l’anteprima dall’elenco dei modelli. Per ulteriori informazioni, consulta [Gestione modelli](template-management.md).

>[!CAUTION]
>
>Se si utilizza l&#39;**interfaccia Web di Adobe Campaign**, è necessario importare un file .zip contenente il contenuto di HTML e le immagini correlate.

## Passaggio 4: Progettazione del messaggio {#step-4---designing-the-message}

* Visualizza il primo e il secondo nome dei destinatari

  Per inserire il primo e il secondo nome dei destinatari in un campo di testo della consegna, fai clic sul campo di testo scelto, quindi posiziona il cursore nel punto in cui desideri visualizzarli. Fare clic sulla prima icona nella barra degli strumenti popup, quindi fare clic su **[!UICONTROL Personalization block]**. Select **[!UICONTROL Greetings]**, quindi **[!UICONTROL OK]**.

  ![Inserisci una finestra di dialogo dell&#39;elemento con il blocco di personalizzazione Greetings selezionato, aperto dal menu della barra degli strumenti.](assets/dce_personalizationblock_greetings.png)

* Inserire un collegamento in un&#39;immagine

  Per indirizzare i destinatari della consegna a un indirizzo esterno tramite un&#39;immagine, fare clic sull&#39;immagine corrispondente per visualizzare la barra degli strumenti popup, posizionare il cursore sulla prima icona, quindi fare clic su **[!UICONTROL Link to an external URL]**. Per ulteriori informazioni, consulta [Aggiunta di un collegamento](editing-content.md#adding-a-link).

  ![Menu della barra degli strumenti Immagine con l&#39;opzione Collega a un URL esterno selezionata.](assets/dce_externalpage.png)

  Immetti l&#39;URL per il collegamento nel campo **URL** utilizzando il seguente formato **https://www.myURL.com**, quindi conferma.

  Il collegamento può essere modificato in qualsiasi momento utilizzando la sezione a destra della finestra.

* Inserire un collegamento nel testo

  Per integrare un collegamento esterno nel testo della consegna, seleziona un testo o un blocco di testo e fai clic sulla prima icona nella barra degli strumenti a comparsa. Fare clic su **[!UICONTROL Link to an external URL]**, immettere l&#39;indirizzo di collegamento nel campo **[!UICONTROL URL]**. Per ulteriori informazioni, consulta [Aggiunta di un collegamento](editing-content.md#adding-a-link).

  Il collegamento può essere modificato in qualsiasi momento utilizzando la sezione a destra della finestra.

  >[!CAUTION]
  >
  >Il testo immesso nel campo **[!UICONTROL Label]** sostituisce il testo originale.

* Aggiungere una pagina mirror

  Per consentire ai destinatari di visualizzare il contenuto della consegna in un browser web, puoi integrare nella consegna un collegamento a una pagina speculare.

  Fai clic sul campo di testo in cui desideri visualizzare il collegamento pubblicato. Fare clic sulla prima icona nella barra degli strumenti popup, selezionare **[!UICONTROL Personalization block]**, quindi **[!UICONTROL Link to Mirror Page (MirrorPage)]**. Fai clic su **[!UICONTROL Save]** per confermare.

  ![Menu della barra degli strumenti nell&#39;editor di testo con l&#39;opzione di blocco Personalization selezionata.](assets/dce_mirrorpage.png)

  >[!CAUTION]
  >
  >L’etichetta del blocco di personalizzazione sostituisce automaticamente il testo originale nella consegna.

* Integrare un collegamento a un’applicazione web

  L’Editor di contenuti digitali consente di integrare i collegamenti alle applicazioni web dalla console Adobe Campaign, ad esempio una pagina di destinazione o una pagina di modulo. Per ulteriori informazioni, consulta [Collegamento a un&#39;applicazione Web](editing-content.md#link-to-a-web-application).

  Select un campo di testo per il collegamento a un&#39;applicazione Web, quindi fare clic sulla prima icona. Scegliere **[!UICONTROL Link to a Web application]**, quindi selezionare l&#39;applicazione desiderata facendo clic sull&#39;icona alla fine del campo **Applicazione Web**.

  ![Inserire una finestra di dialogo di collegamento con i campi Etichetta e Applicazione Web e un pulsante OK.](assets/dce_webapp.png)

  Fai clic su **Salva** per confermare.

  >[!NOTE]
  >
  >Questo passaggio richiede il salvataggio anticipato di almeno un&#39;applicazione Web. Sono disponibili nella scheda **[!UICONTROL Campaigns > Web applications]** della console.

## Passaggio 5: salvataggio della consegna {#step-5---saving-the-delivery}

Una volta integrato il contenuto, salvare la consegna facendo clic su **Salva**. Ora verrà visualizzato nell&#39;elenco delle consegne, disponibile nella scheda **[!UICONTROL Campaigns > Deliveries]**.
