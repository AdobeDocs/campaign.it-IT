---
product: campaign
title: Tracciare le visite in un’applicazione web
description: Tracciare le visite in un’applicazione web
feature: Web Apps, Reporting, Monitoring
version: Campaign v8, Campaign Classic v7
exl-id: 07bd36ce-c701-4998-974f-81fd4fac22a0
TQID: 'https://experienceleague.adobe.com/TtUrQKKVdMc4ZttsgFG9ly8hTCdqCnb3bMm2Tn3E6ww'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: f391046b-0cf3-4e76-bd3b-97fe06654506
    internal-label: Web Apps
  - id: ed29abcd-b6a8-4d4b-ab8b-b7e746973281
    internal-label: Web Forms
  - id: d7be2b01-dc9c-40f7-aace-a151707504ed
    internal-label: Landing pages
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '548'
ht-degree: 3%
---
# Tracciare le visite in un’applicazione web{#tracking-a-web-application}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come tenere traccia delle visite con i tag di tracciamento, identificare l&#39;origine del traffico e inserire tag nelle pagine progettate con Digital Content Editor in modo da poter definire diversi percorsi di navigazione e valutarne il successo.

>[!ENDSHADEBOX]

Adobe Campaign consente di tenere traccia e misurare le visite sulle pagine delle applicazioni web inserendo tag di tracciamento. Questa funzionalità può essere utilizzata per tutti i tipi di applicazioni Web (moduli, pagine Web e così via).

In questo modo, puoi definire diversi percorsi di navigazione e valutarne il successo. I dati recuperati sono quindi disponibili nei rapporti di ciascuna applicazione.

I principali miglioramenti presenti in questa versione sono i seguenti:

* Possibilità di inserire diversi tag di tracciamento nella stessa pagina per semplificare la definizione dei percorsi di navigazione (ad esempio acquisto, abbonamento, restituzione, ecc.).
* Visualizzazione dei percorsi di navigazione e dei tag di tracciamento delle diverse pagine nel dashboard dell’applicazione Web.

  ![Dashboard dell&#39;applicazione Web con sezione dei tag di tracciamento che elenca i percorsi di conversione e la fase del tag di tracciamento in ogni pagina](assets/trackers_1.png)

* Generazione di un rapporto di tracciamento completo.

  ![Rapporto di analisi dei tag di tracciamento con visite totali, visitatori univoci, tasso di conversione, tasso di mancato recapito e grafico delle visite](assets/trackers_5.png)

  I principali indicatori sono i seguenti:

  * **Tasso di conversione**: numero di persone che hanno visualizzato tutti i passaggi di un percorso di navigazione.
  * **Percentuale non recapitate**: numero di persone che hanno visualizzato solo il primo passaggio
  * **funnel di conversione**: tasso di perdita tra ciascun passaggio.

  Inoltre, un grafico di tipo **Settore** mostra la popolazione in base alla sua origine.

## Identificazione dell’origine del traffico {#identifying-the-traffic-source}

Per identificare l’origine del visitatore durante l’accesso a un’applicazione web è possibile utilizzare due diverse modalità:

1. Invio di una consegna specifica per concedere l’accesso alle pagine dell’applicazione web: in questo caso, l’origine del traffico è la consegna,
1. Associazione dell’applicazione web a un’origine del traffico dedicata: in questo caso, deve essere una consegna esterna di tipo &quot;origine del traffico&quot;. Può essere selezionato dalle proprietà dell’applicazione web o dalla mappatura di destinazione.

   ![Finestra di dialogo Parametri avanzati delle proprietà dell&#39;applicazione Web, con il campo Origine traffico impostato su una consegna Web](assets/trackers_6.png)

Per identificare l’origine del traffico in un’applicazione web, Adobe Campaign cerca successivamente le seguenti informazioni:

1. l’identificatore della consegna sorgente, se esistente (cookie nlId),
1. l’identificatore della consegna esterna definito nelle proprietà dell’applicazione web, se presente,
1. l’identificatore della consegna esterna definito nella mappatura di destinazione, se presente.

>[!NOTE]
>
>Il tracciamento anonimo è disponibile solo se l’opzione è stata attivata nella procedura guidata di distribuzione durante l’installazione di Campaign.

## Applicazioni Web progettate con Digital Content Editor (DCE) {#web-applications-designed-with-digital-content-editor--dce-}

Quando un&#39;applicazione Web viene creata utilizzando l&#39;editor di contenuti di HTML - **Digital Content Editor (DCE)** - i tag di tracciamento vengono inseriti dalla scheda **[!UICONTROL Properties]** dell&#39;editor. Per ulteriori informazioni su Digital Content Editor (DCE), fare riferimento a [Introduzione a Campaign HTML Editor](about-campaign-html-editor.md).

![Scheda Proprietà pagina DCE in cui a un tag di tracciamento viene assegnato un obiettivo come Abbonamento, Conversione o Aggiornamento](assets/trackers_2.png)

Quando si utilizza l’interfaccia web, i tag di tracciamento devono essere inseriti dalle proprietà della pagina.

![Proprietà della finestra di dialogo della pagina, scheda Tag di tracciamento, elenco di ogni tag con la relativa area di visualizzazione e azione di destinazione](assets/trackers_3.png)

L&#39;icona **[!UICONTROL Display blocks]** ti consente di visualizzare il numero di tag di tracciamento definiti per la pagina.

![Visualizza l&#39;icona dei blocchi nell&#39;editor Web, con una descrizione comando che indica 2 tag di tracciamento nella pagina](assets/trackers_4.png)
