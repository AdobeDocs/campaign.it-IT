---
title: Inviare e monitorare le e-mail
description: Scopri l’ambito e le specificità dell’invio di e-mail con Adobe Campaign
feature: Email
role: Developer
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: f2c26351-8ed7-498a-ac83-d4c583fb98f3
TQID: 'https://experienceleague.adobe.com/LHKXRb4lBbTL6DVrnsnTIPE-Pj-f5I5qQcG3O57Wz5I'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '867'
ht-degree: 2%
---
# Inviare e monitorare le e-mail  {#send-and-monitor-emails}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come monitorare la consegna e-mail, comprendere l&#39;MTA di Campaign e seguire gli stati del servizio di feedback e-mail in modo da poter confermare che i messaggi sono stati inviati correttamente.

>[!ENDSHADEBOX]

Quando la consegna è configurata e pronta per essere inviata, assicurati di aver eseguito l’analisi della consegna. [Ulteriori informazioni](delivery-analysis.md)

Al termine, conferma la consegna per avviare la consegna dei messaggi.

Monitora l&#39;esecuzione della consegna dalla scheda **Consegna**, accessibile tramite i dettagli della consegna o tramite l&#39;elenco delle consegne.

## Monitorare le e-mail {#email-monitoring}

Una volta inviato, controlla lo stato della consegna nel **dashboard di consegna** e accedi ai registri di consegna e ai rapporti per verificare che i messaggi siano stati inviati correttamente.

Dal dashboard di consegna, puoi controllare i messaggi elaborati e i registri di controllo della consegna. Puoi anche controllare lo stato dei messaggi nei registri di consegna.

Ulteriori informazioni su [stati di consegna](delivery-statuses.md).

>[!NOTE]
>
>Gli stati di consegna non vengono visualizzati in tempo reale. Ulteriori informazioni sul servizio di feedback delle e-mail [sono disponibili in questa sezione](#email-feedback-service).

## MTA della campagna {#mta}

Campaign v8 Mail Transfer Agent (MTA) fornisce un’infrastruttura di invio all’avanguardia che consente di migliorare il recapito messaggi, la reputazione, il throughput, il reporting, la gestione dei messaggi non recapitati, l’incremento graduale dell’IP e la gestione delle impostazioni di connessione.

Disponibile per tutti i clienti di Campaign v8, garantisce scalabilità, un elevato throughput di consegna e consente di inviare più e-mail più rapidamente. Ciò si ottiene con nuove tecniche di consegna adattiva che modificano le impostazioni di invio delle e-mail in tempo reale in base al feedback ricevuto dai provider di servizi Internet.

### Vantaggi

Adobe Campaign utilizza l&#39;**MTA avanzato** (Mail Transfer Agent), un motore di consegna e-mail ad alte prestazioni.

L’MTA avanzato include una gestione più intelligente dei messaggi non recapitati e una funzionalità di ottimizzazione automatizzata della consegna che consente ai mittenti di raggiungere e mantenere tassi di consegna della casella in entrata ottimali.

* L’MTA consente un aumento massiccio della velocità di trasmissione complessiva e una riduzione significativa dei mancati recapiti non permanenti.
* Utilizza la tecnologia MTA più recente per fornire le velocità effettive ottimali per la consegna delle e-mail.
* Adattandosi istantaneamente e automaticamente al feedback ricevuto, garantisce inoltre una consegna delle e-mail più precisa e intelligente con dati in tempo reale.

### Qualificazione di mancato recapito

Per i messaggi di errore di consegna **sincroni**, l&#39;MTA determina il tipo di mancato recapito e la qualifica e invia nuovamente tali informazioni a Campaign.

L’MTA qualifica il mancato recapito SMTP e invia nuovamente tale qualifica a Campaign sotto forma di un codice di mancato recapito mappato su un motivo e una qualifica di mancato recapito della campagna.

>[!NOTE]
>
>Attualmente **mancati recapiti asincroni** sono qualificati dal processo inMail tramite le regole **[!UICONTROL Inbound email]**.

Ulteriori informazioni sugli errori di consegna in [Errori di consegna in Campaign](delivery-failures.md).


### Regole MX specifiche

Le regole MX (Mail eXchanger) sono le regole che gestiscono la comunicazione tra un server di invio e un server ricevente.

L’MTA dispone di proprie regole MX che gli consentono di personalizzare la velocità effettiva per dominio in base alla reputazione cronologica dell’e-mail e al feedback in tempo reale proveniente dai domini in cui stai inviando le e-mail.

### Firma DKIM

Domain Keys Identified Mail (DKIM) è un metodo di autenticazione utilizzato per rilevare indirizzi di mittente contraffatti (comunemente denominato spoofing).

In Adobe Campaign, la firma di autenticazione e-mail di DKIM viene eseguita dall’MTA.

Ulteriori informazioni su DKIM sono disponibili nella [Guida alle best practice per il recapito messaggi di Adobe](https://experienceleague.adobe.com/docs/deliverability-learn/deliverability-best-practice-guide/transition-process/infrastructure.html?lang=it#authentication){target="_blank"}.

## Servizio di feedback delle e-mail {#email-feedback-service}

Il servizio di feedback delle e-mail di Campaign (EFS) segnala lo stato di ogni consegna e-mail inviata con Adobe Campaign.

Una volta avviata la consegna, non vi è alcuna modifica nella percentuale di **[!UICONTROL Success]** quando il messaggio viene inoltrato correttamente da Campaign all’MTA. I registri di consegna mostrano lo stato **[!UICONTROL Taken into account by the service provider]** per ogni indirizzo di destinazione.

Quando il messaggio viene effettivamente recapitato ai profili target e una volta che queste informazioni vengono segnalate in tempo reale dall’MTA, i registri di consegna mostrano lo stato **[!UICONTROL Sent]** per ogni indirizzo che ha ricevuto correttamente il messaggio. La percentuale di **[!UICONTROL Success]** viene aumentata di conseguenza a ogni consegna riuscita.

Quando i messaggi non recapitabili vengono segnalati dall&#39;MTA, lo stato del registro cambia da **[!UICONTROL Taken into account by the service provider]** a **[!UICONTROL Failed]**<!-- and the **[!UICONTROL Bounces + errors]** percentage is increased accordingly-->.

Quando vengono segnalati i messaggi in mancati recapiti dall&#39;MTA, lo stato del registro rimane invariato (**[!UICONTROL Taken into account by the service provider]**): viene aggiornato solo il [motivo errore](delivery-failures.md#delivery-failure-reasons)<!-- and the **[!UICONTROL Bounces + errors]** percentage is increased accordingly-->. La percentuale **[!UICONTROL Success]** rimane invariata. I messaggi non recapitabili vengono quindi ritentati per tutto il [periodo di validità](https://experienceleague.adobe.com/docs/campaign-classic/using/sending-messages/communication-channels){target="_blank"} della consegna:

* Se un nuovo tentativo ha esito positivo prima della fine del periodo di validità, lo stato del messaggio cambia in **[!UICONTROL Sent]** e la percentuale di **[!UICONTROL Success]** viene aumentata di conseguenza.

* In caso contrario, lo stato diventa **[!UICONTROL Failed]**. La **[!UICONTROL Success]** <!--and **[!UICONTROL Bounces + errors]** --> percentuale rimane invariata.

>[!NOTE]
>
>Per ulteriori informazioni sui mancati recapiti permanenti e non permanenti, vedere [Perché la consegna del messaggio non è riuscita](delivery-failures.md#delivery-failure-reasons).
>
>Per ulteriori informazioni sui nuovi tentativi dopo un errore temporaneo di consegna, vedere [Gestione dei nuovi tentativi](delivery-failures.md#retries).

La tabella seguente mostra come vengono aggiornati gli stati dei KPI e dei registri di invio in ogni fase del processo di invio.

| Passaggio nel processo di invio | Riepilogo KPI | Stato dei registri di invio |
|--- |--- |--- |
| Il messaggio è stato inoltrato correttamente da Campaign all’MTA | La percentuale **[!UICONTROL Success]** non viene visualizzata (inizia da 0%) | Considerato dal fornitore di servizi |
| I messaggi non recapitabili vengono segnalati dall’MTA | Nessuna modifica nella percentuale **[!UICONTROL Success]** | Non riuscito |
| I messaggi in soft-bouncing vengono segnalati dall’MTA | Nessuna modifica nella percentuale **[!UICONTROL Success]** | Considerato dal fornitore di servizi |
| Nuovi tentativi di messaggio in mancati recapiti non permanenti riusciti | La percentuale di **[!UICONTROL Success]** viene aumentata di conseguenza | Inviato |
| Nuovi tentativi di messaggi con mancati recapiti non riusciti | Nessuna modifica nella percentuale **[!UICONTROL Success]** | Non riuscito |
