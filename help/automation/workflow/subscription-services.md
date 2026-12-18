---
product: campaign
title: Servizi di iscrizione
description: Ulteriori informazioni sull’attività del flusso di lavoro Subscription Services
feature: Workflows, Targeting Activity, Subscription Services Activity
version: Campaign v8, Campaign Classic v7
exl-id: 919630ed-b39f-40e5-b893-f3a203713b15
TQID: 'https://experienceleague.adobe.com/JT5ZcURy2sxP9UclzGhhwJgaSpcv3Exi2X6FRUmCNc0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
  - id: ff84ab2f-a7c2-4ced-a3c8-5113f4348d99
    internal-label: Targeting Activity
  - id: 2454f09c-f028-5647-8fef-1e986ec2d4e5
    internal-label: Subscription Services Activity
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '468'
ht-degree: 1%
---
# Servizi di iscrizione{#subscription-services}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come configurare l&#39;attività Subscription Services, selezionare l&#39;azione Subscription o Unsubscription e inviare un messaggio di conferma per avvisare i destinatari che sono abbonati o annullati da un servizio.

>[!ENDSHADEBOX]

Un&#39;attività di tipo **Subscription services** consente di creare o eliminare un abbonamento a un servizio informazioni per il gruppo specificato nella transizione.

Per configurarla, modifica l’attività e immetti la relativa etichetta, quindi seleziona l’azione da eseguire (Abbonamento o Annullamento dell’abbonamento) e il servizio interessato, come nell’esempio seguente:

![Attività dei servizi di abbonamento con registrazione o annullamento dell&#39;abbonamento, opzione del messaggio di conferma ed elenco dei servizi](assets/edit_service_inscription.png)

1. Inserisci l’etichetta dell’attività.
1. Select **[!UICONTROL Generate an outbound transition]** se si desidera creare una transizione al termine dell&#39;esecuzione.

   In genere, l’abbonamento di una destinazione a un servizio di informazioni segna la fine del flusso di lavoro di targeting, ed è per questo che l’opzione non è attivata per impostazione predefinita.

1. Fare clic su **[!UICONTROL Subscription]** o **[!UICONTROL Unsubscription]** per sottoscrivere o annullare l&#39;abbonamento della popolazione specificata al servizio informazioni selezionato.
1. Select **[!UICONTROL Send a confirmation message]** per notificare ai destinatari l&#39;abbonamento o l&#39;annullamento dell&#39;abbonamento a un servizio.

   Il contenuto di questo messaggio è specificato in un modello di consegna correlato al servizio informazioni.

## Esempio: iscrivere un elenco di destinatari a una newsletter {#example--subscribe-a-list-of-recipients-to-a-newsletter}

Con un&#39;unica operazione, il seguente flusso di lavoro intende stilare un elenco dei destinatari idonei per una newsletter, destinata ai lavoratori che vivono a Parigi, al fine di farli iscrivere.

A questo scopo, devi escludere anche i destinatari che si sono già abbonati.

>[!CAUTION]
>
>Prima di abbonare manualmente i destinatari a un servizio, verifica che accettino di ricevere comunicazioni da te.

![Tre query generano un&#39;intersezione, quindi un aggiornamento elenco e un&#39;attività Subscription Services](assets/subscription_services_example.png)

1. Aggiungi le tre query seguenti:

   * Un’azione mirata a destinatari di età compresa tra i 18 e i 60 anni.
   * Un secondo obiettivo riguarda i destinatari che vivono a Parigi.
   * Un terzo esegue il targeting dei destinatari che non sono attualmente abbonati alla newsletter.

1. Aggiungi un’attività di intersezione per fare riferimento incrociato ai diversi risultati.
1. Se lo desideri, inserisci un aggiornamento dell’elenco per mantenere aggiornato l’elenco degli abbonati più recenti.
1. Inserisci un’attività dei servizi di abbonamento, quindi fai doppio clic su di essa per configurarla.
1. Immettere l&#39;etichetta dell&#39;attività e selezionare **[!UICONTROL Subscription]**.

   Se lo desideri, puoi informare i destinatari della loro iscrizione alla newsletter selezionando la casella **[!UICONTROL Send a confirmation message]**.

1. Seleziona la cartella in cui si trova la newsletter, quindi seleziona la newsletter dall’elenco visualizzato.
1. Lascia **[!UICONTROL Generate outbound transition]** deselezionato in modo che questa attività contrassegni la fine del flusso di lavoro, quindi fai clic su **[!UICONTROL Ok]**.

Durante l’esecuzione del flusso di lavoro, i destinatari corrispondenti a tutte e tre le query vengono aggiunti all’elenco e iscritti alla newsletter.

Per verificare che l&#39;abbonamento sia stato eseguito correttamente, vai alla scheda **[!UICONTROL Subscription]** per i destinatari.

## Parametri di input {#input-parameters}

* tableName
* schema

Ogni evento in entrata deve specificare una destinazione definita da questi parametri.
