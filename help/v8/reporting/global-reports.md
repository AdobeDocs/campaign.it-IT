---
title: Rapporti globali di Adobe Campaign
description: Scopri come accedere e utilizzare i rapporti globali
feature: Reporting, Monitoring
version: Campaign v8, Campaign Classic v7
role: User, Developer
exl-id: 6e3409d8-86bd-44ba-a40d-10287f53a960
TQID: 'https://experienceleague.adobe.com/4BSV9uMb9AfI4Su-UcDOwcvT7LN0HDNsW4s9PC8Bx90'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '2020'
ht-degree: 8%
---
# Rapporti globali {#global-reports}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come aprire i report globali dalla scheda Report, leggere report come la velocità effettiva di consegna e le attività degli utenti e utilizzare il tracciamento degli abbonamenti per monitorare le attività di consegna e gli abbonamenti.

>[!ENDSHADEBOX]

Tali relazioni riguardano l&#39;attività dei dati nell&#39;intero database. Per visualizzare il dashboard dei report, passare alla scheda **[!UICONTROL Reports]**.

![Scheda Report della home page di Adobe Campaign, che mostra la dashboard Global Reports con riquadri](assets/reports-tab.png)

Per visualizzare i rapporti, fai clic sui relativi nomi. Per impostazione predefinita sono disponibili i seguenti rapporti:

![Elenco di rapporti globali che mostra i rapporti predefiniti, ad esempio le attività degli utenti, la velocità effettiva di consegna e i browser](assets/report-global-list.png)

>[!NOTE]
>
>Questa sezione mostra solo i rapporti collegati alle consegne.

* **[!UICONTROL Delivery throughput]**: fare riferimento a [Velocità effettiva di consegna](#delivery-throughput).
* **[!UICONTROL Browsers]**: fare riferimento a [Browser](#browsers).
* **[!UICONTROL Sharing to social networks]**: fare riferimento a [Condivisione su social network](#sharing-to-social-networks).
* **[!UICONTROL Statistics on sharing activities]**: fare riferimento a [Statistiche sulle attività di condivisione](#statistics-on-sharing-activities).
* **[!UICONTROL Operating systems]**: fare riferimento a [Sistemi operativi](#operating-systems).
* **[!UICONTROL URLs and click streams]**: fare riferimento a [URL e flussi di clic](delivery-reports.md#urls-and-click-streams).
* **[!UICONTROL Tracking indicators]**: fare riferimento a [Indicatori di tracciamento](delivery-reports.md#tracking-indicators).
* **[!UICONTROL Non-deliverables and bounces]**: fare riferimento a [Messaggi non recapitati e non recapitati](#non-deliverables-and-bounces).
* **[!UICONTROL User activities]**: fare riferimento a [Attività utente](#user-activities).
* **[!UICONTROL Subscription tracking]**: fare riferimento a [Tracciamento abbonamento](#subscription-tracking).
* **[!UICONTROL Delivery summary]**: fare riferimento a [Riepilogo consegne](delivery-reports.md#delivery-summary).
* **[!UICONTROL Delivery statistics]**: fare riferimento a [Statistiche di consegna](#delivery-statistics).
* **[!UICONTROL Breakdown of opens]**: fare riferimento a [Raggruppamento delle aperture](#breakdown-of-opens).

## Velocità di consegna {#delivery-throughput}

Questo rapporto contiene informazioni sulla velocità effettiva di consegna dell’intera piattaforma per un determinato periodo. I criteri utilizzati per misurare la velocità con cui vengono consegnati i messaggi comprendono il numero di messaggi inviati all’ora e le dimensioni dei messaggi (in bit al secondo). Nell’esempio seguente, il primo grafico mostra le consegne riuscite in blu e il numero di consegne con errori in arancione.

![Rapporto della velocità effettiva di consegna con l&#39;intervallo di tempo Parametri, il collegamento Aggiorna e i grafici dei successi e degli errori all&#39;ora](assets/report-toolbar.png)

Puoi configurare i valori visualizzati modificando la scala cronologica: visualizzazione a 1 ora, visualizzazione a 3 ore, visualizzazione a 24 ore, ecc. Fai clic su **[!UICONTROL Refresh]** per confermare la selezione.

>[!NOTE]
>
>Puoi anche monitorare il numero di consegne inviate all&#39;ora utilizzando [Pannello di controllo Campaign](https://experienceleague.adobe.com/docs/control-panel/using/sftp-management/sftp-storage-management.html?lang=it){target="_blank"}.
>
>Il Pannello di controllo è accessibile a tutti gli utenti amministratori. I passaggi per concedere a un utente l’accesso come amministratore sono descritti in[questa pagina](https://experienceleague.adobe.com/docs/control-panel/using/discover-control-panel/managing-permissions.html?lang=it#discover-control-panel){target="_blank"}.
>

## Attività degli utenti {#user-activities}

Questo rapporto mostra il raggruppamento di aperture, clic e transazioni per mezz’ora, ora o giorno, sotto forma di un grafico.

Sono disponibili le seguenti opzioni:

* **[!UICONTROL Opens]**: numero totale di messaggi aperti. Le e-mail in formato testo non vengono prese in considerazione. [Ulteriori informazioni](metrics-calculation.md#tracking-opens-).
* **[!UICONTROL Clicks]**: numero totale di clic sui collegamenti nelle consegne. I clic sui collegamenti di annullamento dell’abbonamento e sulle pagine mirror non vengono presi in considerazione.
<!--
* **[!UICONTROL Transactions]**: Total number of transactions after a message is received. In order for a transaction to be taken into account, a transaction type webtracking tag must be inserted into the matching web page. Webtracking configuration is presented in [this section](../../configuration/using/about-web-tracking.md).
-->

## Messaggi non recapitati e non consegnabili {#non-deliverables-and-bounces}

Questo rapporto mostra il raggruppamento dei messaggi non recapitati e dei messaggi non recapitati per dominio Internet.

**[!UICONTROL Number of messages processed]** rappresenta il numero totale di messaggi elaborati dal server di consegna. Questo valore è inferiore al numero di messaggi da consegnare quando alcune consegne sono state interrotte o sospese (prima di essere elaborate dal server).

**[!UICONTROL Breakdown of errors by type]**

>[!NOTE]
>
>Gli errori inclusi in questo rapporto attivano il processo di quarantena. Per ulteriori informazioni sulla gestione della quarantena, consulta [Gestione della quarantena](../send/quarantines.md).

La prima sezione di questo rapporto mostra la suddivisione dei messaggi non recapitati sotto forma di tabella di valori e di grafico.

Per ogni tipo di errore, sono disponibili:

* il numero di messaggi di errore di questo tipo,
* la percentuale di messaggi con errori di questo tipo rispetto al numero totale di messaggi con errori,
* percentuale di messaggi di errore di questo tipo rispetto al numero totale di messaggi elaborati.

Sono utilizzati i seguenti indicatori:

* **[!UICONTROL User unknown]**: tipo di errore generato durante la consegna per indicare che l&#39;indirizzo e-mail non è valido.
* **[!UICONTROL Invalid domain]**: tipo di errore generato durante l&#39;invio di una consegna per indicare che il dominio dell&#39;indirizzo e-mail è errato o inesistente.
* **[!UICONTROL Inbox full]**: tipo di errore generato dopo cinque tentativi di consegna per indicare che la casella in entrata dei destinatari contiene troppi messaggi.
* **[!UICONTROL Account disabled]**: tipo di errore generato durante l&#39;invio di una consegna per indicare che l&#39;indirizzo non esiste più.
* **[!UICONTROL Rejected]**: tipo di errore generato quando un indirizzo viene rifiutato da IAP (Internet Access Provider), ad esempio in seguito all&#39;applicazione di una regola di sicurezza (software anti-spam).
* **[!UICONTROL Unreachable]**: tipo di errore che si verifica nella stringa di distribuzione del messaggio: incidente sull&#39;inoltro SMTP, dominio temporaneamente non raggiungibile, ecc.
* **[!UICONTROL Not connected]**: tipo di errore per indicare che il telefono cellulare dei destinatari è spento o disconnesso dalla rete al momento dell&#39;invio.

  >[!NOTE]
  >
  >Questo indicatore si riferisce alle consegne solo su [canali mobili](../send/send.md).

  È possibile aprire ogni riga della tabella dei valori facendo clic sul simbolo `[+]`. Per ogni tipo di errore, puoi visualizzare la suddivisione dei messaggi di errore per dominio.

**[!UICONTROL Breakdown of errors per domain]**

La seconda sezione di questo rapporto mostra la suddivisione degli errori per dominio Internet sotto forma di tabella di valori e grafico.

Per ogni nome di dominio, abbiamo:

* il numero di messaggi con errori per questo dominio,
* la percentuale di messaggi con errori per questo dominio rispetto al numero totale di messaggi elaborati per questo dominio,
* la percentuale di messaggi di errore per questo dominio rispetto al numero totale di messaggi di errore.

Per aprire ogni riga della tabella dei valori, fare clic sul simbolo [+]. Per ogni tipo di dominio, puoi visualizzare la suddivisione dei messaggi di errore per tipo.

![Suddivisione degli errori per tabella di dominio, con righe di dominio espandibili che mostrano i conteggi degli errori per tipo di errore](assets/errors-report-details.png)

>[!NOTE]
>
>I nomi di dominio visualizzati in questo report sono definiti a livello di cubo. Per modificare questi valori, modificare il cubo **[!UICONTROL Delivery logs (broadlogrcp)]**. Per ulteriori informazioni, consulta [Introduzione ai rapporti di Adobe Campaign Analytics](gs-cubes.md). La categoria **[!UICONTROL Others]** include nomi di dominio che non appartengono a una classe specifica.

## Browser {#browsers}

Questo rapporto mostra il raggruppamento dei browser Internet utilizzati dai destinatari della consegna per il periodo in questione.

>[!NOTE]
>
>I valori mostrati in questo rapporto sono stime: verranno presi in considerazione solo i destinatari che hanno fatto clic in una consegna.

**Statistiche globali**

Le statistiche globali sull’utilizzo del browser sono presentate sotto forma di tabella di valori e di grafico.

![Rapporto browser Internet con una tabella di visitatori, pagine visualizzate, tasso di utilizzo per browser e un grafico ad anello](assets/browser-report.png)

Sono utilizzati i seguenti indicatori:

* **[!UICONTROL Visitors]**: numero totale di destinatari di destinazione (per browser Internet) che hanno fatto clic almeno una volta su una consegna.
* **[!UICONTROL Pages viewed]**: numero totale di clic sui collegamenti in una consegna (per browser Internet) per tutte le consegne.
* **[!UICONTROL Usage rate]**: questo tasso rappresenta il raggruppamento dei visitatori (per browser Internet) in relazione al numero totale di visitatori.

**Statistiche per browser**

Nella tabella dei valori delle statistiche globali, puoi fare clic sul nome di ogni browser per visualizzarne le statistiche di utilizzo.

![Statistiche per un browser, con la curva Cronologia, il grafico Raggruppamento per versioni e il tasso globale e il tasso relativo](assets/browser-report-info.png)

Le statistiche sono presentate sotto forma di curva, grafico e tabella di valori.

La curva **[!UICONTROL History]** rappresenta la frequenza giornaliera di questo browser. Il tasso è il rapporto tra il numero di visitatori al giorno (in questo browser) e il numero di visitatori misurato nel giorno con il tasso di partecipazione più elevato.

Il grafico **[!UICONTROL Breakdown per version]** rappresenta il raggruppamento dei visitatori per versione rispetto al numero totale di visitatori (in questo browser).

La tabella dei valori utilizza i seguenti indicatori:

* **[!UICONTROL Global rate]**: questo tasso rappresenta il raggruppamento dei visitatori per versione rispetto al numero totale di visitatori (su tutti i browser).
* **[!UICONTROL Relative rate]**: questo tasso rappresenta il raggruppamento dei visitatori per versione rispetto al numero totale di visitatori (in questo browser).


<!--
### Sharing to social networks {#sharing-to-social-networks}

Viral marketing lets delivery recipients share information with their contact network: they can add a link to their profile (Facebook, Twitter, etc.) or send a message to a friend. Each share and each access to shared information is tracked within the delivery. For more information on viral marketing, refer to [this section](../../delivery/using/viral-and-social-marketing.md).

This report shows the breakdown of shared and opened messages per social network (Facebook, Twitter, etc.) and/or per email.

![](assets/s_ncs_user_social_report.png)

**[!UICONTROL Email delivery statistics]**

In the email delivery statistics, two values are displayed:

* **[!UICONTROL Number of messages to be delivered]**: Total number of messages processed during delivery analysis.
* **[!UICONTROL Number of successful deliveries]**: Number of messages processed successfully.

**[!UICONTROL Sharing activities and mail open statistics]**

The central table shows the statistics on email shares and opens.

In the **[!UICONTROL Shares]** column, we have the following indicators:

* **[!UICONTROL No. of sharing activities]**: Total number of messages shared on each social network. This value equals the total number of clicks on the icon of the matching **[!UICONTROL Links for sharing to social networks]** personalization block.
* **[!UICONTROL Breakdown]**: This rate represents the breakdown of shares per social network, in relation to the total number of shares.
* **[!UICONTROL Sharing rate]**: This rate represents the breakdown of shares per social network, in relation to the number of messages to be delivered.

In the **[!UICONTROL Opens]** column, we have the following indicators:

* **[!UICONTROL No. of opens]**: Total number of messages opened by people whom the message was forwarded to (via the **[!UICONTROL Links for sharing to social networks]** personalization block). This value equals the number of times the mirror page was displayed. Opens by delivery recipients are not taken into account.
* **[!UICONTROL Breakdown]**: This rate represents the breakdown of opens per social network, in relation to the total number of opens.
* **[!UICONTROL Rate of opens]**: This rate represents the breakdown of opens per social network, in relation to the total number of shares.

**[!UICONTROL Breakdown of sharing activities and opens]**

This section includes two charts which represent the breakdown of sharing activities and opens per social network.


## Statistics on sharing activities {#statistics-on-sharing-activities}

This report shows the evolution of shares to social media in time.

For more information on viral marketing, refer to [this section](../../delivery/using/viral-and-social-marketing.md).

Statistics are presented in the form of a table of values and a chart.

The following indicators are used:

* **[!UICONTROL New contacts]**: Number of new subscriptions following the reception of a message shared via email. This value matches the number of people who received a message shared via email, clicked the **[!UICONTROL Subscription link]** and filled in the subscription form.
* **[!UICONTROL Opens]**: Total number of messages opened by people whom the message was transferred to (via the **[!UICONTROL Link for sharing to social networks]** personalization block). This value equals the number of times the mirror page was displayed. Opens by delivery recipients are not taken into account.
* **[!UICONTROL Sharing activities]**: Total number of messages shared via social networks. This value matches the total number of clicks on the icon of the **[!UICONTROL Links for sharing to social networks]** personalization block.
-->

## Sistemi operativi {#operating-systems}

Questo rapporto mostra la suddivisione dei sistemi operativi utilizzati dai destinatari delle consegne per il periodo in questione.

>[!NOTE]
>
>I valori mostrati in questo rapporto sono stime: verranno presi in considerazione solo i destinatari che hanno fatto clic in una consegna.

**Statistiche globali**

Le statistiche di utilizzo globali dei sistemi operativi vengono presentate sotto forma di tabella di valori e di grafico.

![Rapporto Sistemi operativi con una tabella di visitatori, pagine visualizzate, tasso di utilizzo per sistema e un grafico ad anello](assets/os-report.png)

Sono utilizzati i seguenti indicatori:

* **[!UICONTROL Visitors]**: media giornaliera del numero totale di destinatari di destinazione (per sistema operativo) che hanno fatto clic almeno una volta in una consegna.
* **[!UICONTROL Pages viewed]**: media giornaliera del numero totale di clic sui collegamenti di consegna (per sistema operativo) per tutte le consegne.
* **[!UICONTROL Rate of use]**: questo tasso rappresenta il raggruppamento dei visitatori (per sistema operativo) in relazione al numero totale di visitatori.

**Statistiche per sistema operativo**

Nella tabella dei valori delle statistiche globali fare clic sul nome di ogni sistema operativo per visualizzare le statistiche per sistema operativo.

![Pagina delle statistiche di Windows con la curva Cronologia, il grafico Raggruppamento per versioni e il tasso globale e il tasso relativo per versione](assets/os-report-details.png)

Le statistiche sono presentate sotto forma di curva, grafico e tabella di valori.

La curva **[!UICONTROL History]** rappresenta il tasso di utilizzo giornaliero del sistema operativo. Questo tasso è il rapporto tra il numero di visitatori al giorno (in questo sistema operativo) e il numero di visitatori misurato nel giorno con la partecipazione più elevata.

Il grafico **[!UICONTROL Breakdown by version]** rappresenta il raggruppamento dei visitatori per versione in relazione al numero totale di visitatori su questo sistema operativo.

La tabella dei valori utilizza i seguenti indicatori:

* **[!UICONTROL Global rate]**: questo tasso rappresenta il raggruppamento dei visitatori (per versione) in relazione al numero totale di visitatori in tutti i sistemi operativi.
* **[!UICONTROL Relative rate]**: questo tasso rappresenta il raggruppamento dei visitatori (per versione) in relazione al numero totale di visitatori per questo sistema operativo.

## Tracciamento abbonamento {#subscription-tracking}

Questo report consente di monitorare gli abbonamenti ai servizi di informazione. Mostra gli abbonamenti e il loro annullamento.

![Rapporto di tracciamento delle sottoscrizioni con l&#39;evoluzione complessiva della tabella delle sottoscrizioni e le curve di evoluzione delle sottoscrizioni](assets/service-report.png)

È possibile visualizzarlo per un abbonamento facendo clic sul nodo **[!UICONTROL Profiles and targets > Services and subscriptions]** della home page o dell&#39;Explorer. Select la sottoscrizione desiderata, quindi fare clic sulla scheda **[!UICONTROL Reports]**. Il report **[!UICONTROL Subscriptions tracking]** è disponibile per impostazione predefinita. Ti consente di visualizzare le tendenze di abbonamento e annullamento dell’abbonamento e il tasso di fedeltà in un periodo. Puoi configurare la rappresentazione di questi dati tramite l’elenco a discesa. Fare clic su **[!UICONTROL Refresh]** per convalidare la configurazione selezionata.

Per ulteriori informazioni, consulta [Gestire gli abbonamenti e il loro annullamento in Campaign](../start/subscriptions.md).

**[!UICONTROL Number subscribed to date]** rappresenta il numero totale di persone attualmente abbonate.

**[!UICONTROL Overall evolution of subscriptions]**

La tabella dei valori utilizza i seguenti indicatori:

* **[!UICONTROL Subscribers]**: numero totale di abbonati per il periodo in questione.
* **[!UICONTROL Subscriptions]**: numero di abbonamenti per il periodo interessato.
* **[!UICONTROL Unsubscriptions]**: numero di annullamenti di abbonamenti per il periodo in questione.
* **[!UICONTROL Evolution]**: numero di annullamenti di abbonamenti meno il numero di abbonamenti. La tariffa viene calcolata in base al numero totale di abbonati.
* **[!UICONTROL Loyalty]**: tasso di fedeltà degli abbonati per il periodo in questione.

**[!UICONTROL Subscription evolution curves]**

Questo grafico mostra l’evoluzione degli abbonamenti e dei loro annullamenti per il periodo in questione.

## Statistiche consegna {#delivery-statistics}

Questo rapporto mostra la suddivisione per dominio Internet di tutti i messaggi elaborati e inviati, di mancati recapiti permanenti e non permanenti, aperture, clic e annullamenti di abbonamenti.

![Report delle statistiche di consegna che mostra e-mail elaborate, consegnate, non recapitate, aperture, clic e annullamenti di abbonamenti per dominio e-mail](assets/broadcast-report.png)

Sono utilizzati i seguenti indicatori:

* **[!UICONTROL Emails processed]**: numero totale di messaggi elaborati dal server di consegna.
* **[!UICONTROL Delivered]**: percentuale del numero di messaggi elaborati correttamente rispetto al numero totale di messaggi elaborati.
* **[!UICONTROL Hard bounces]**: percentuale del numero di mancati recapiti &quot;permanenti&quot; rispetto al numero totale di messaggi elaborati.
* **[!UICONTROL Soft bounces]**: percentuale del numero di mancati recapiti &quot;non permanenti&quot; rispetto al numero totale di messaggi elaborati.

  >[!NOTE]
  >
  >Per ulteriori informazioni sui mancati recapiti permanenti e non permanenti, consulta [Gestione della quarantena in Campaign](../send/quarantines.md).

* **[!UICONTROL Opens]**: percentuale del numero di destinatari che hanno aperto un messaggio almeno una volta rispetto al numero di messaggi elaborati correttamente.
* **[!UICONTROL Clicks]**: percentuale del numero di persone che hanno fatto clic almeno una volta in una consegna rispetto al numero di messaggi elaborati correttamente.
* **[!UICONTROL Unsubscription]**: percentuale del numero di clic su un collegamento di annullamento dell&#39;abbonamento rispetto al numero di messaggi elaborati correttamente.

## Raggruppamenti delle aperture {#breakdown-of-opens}

Raggruppamenti delle aperture: questo rapporto mostra le aperture raggruppate per sistema operativo, dispositivo e browser per il periodo in questione. Per ogni categoria vengono utilizzati due grafici. Il primo visualizza le statistiche relative all’apertura su un computer e dispositivi mobili. Il secondo visualizza le statistiche relative solo all’apertura su dispositivi mobili.

Il numero di aperture corrisponde al numero totale di messaggi aperti. Le e-mail in formato testo non vengono conteggiate. Per ulteriori informazioni sulle aperture di tracciamento, fare riferimento a [Aperture di tracciamento](metrics-calculation.md#tracking-opens-).

![Raggruppamento del report di aperture con grafici a torta di sistemi operativi, dispositivi e browser per tutte le aperture e solo per le aperture per dispositivi mobili](assets/user-agent-report.png)

>[!NOTE]
>
>I nomi del browser e del sistema operativo costituiscono parte delle informazioni inviate dall’agente utente del browser a cui è stato aperto il messaggio. Adobe Campaign deduce il tipo di dispositivo utilizzando le informazioni sul dispositivo.
