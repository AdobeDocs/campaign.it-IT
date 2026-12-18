---
product: campaign
title: Rendering della casella in entrata in Campaign
description: Scopri come acquisire i rendering di e-mail e renderli disponibili in un rapporto dedicato
feature: Inbox Rendering, Monitoring, Email Rendering
role: User
version: Campaign v8, Campaign Classic v7
exl-id: a3294e70-ac96-4e51-865f-b969624528ce
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c858a28b-ea19-49b0-8d48-828717fad89c
    internal-label: Prepare and test messages
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: 2317b1ea-6db4-58c7-851f-717a69c0f5c0
    internal-label: Inbox Rendering
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
  - id: aef0b685-fc31-54d4-b831-a87fdb9d69de
    internal-label: Email Rendering
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '834'
ht-degree: 7%
---
# Rendering della casella in entrata{#inbox-rendering}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come utilizzare il rendering della casella in entrata, comprendere i token Litmus e leggere il rapporto sul rendering della casella in entrata in modo da poter verificare che il messaggio venga visualizzato in modo ottimale in diversi client web, servizi di posta sul web e dispositivi.

>[!ENDSHADEBOX]

## Informazioni sul rendering della casella in entrata {#about-inbox-rendering}

Prima di premere il pulsante **Invia**, assicurati che il messaggio venga visualizzato ai destinatari in modo ottimale in diversi client Web, servizi di posta sul Web e dispositivi.

Per consentire questa operazione, Adobe Campaign sfrutta la soluzione di test e-mail basata sul Web [Litmus](https://litmus.com/email-testing){target="_blank"} per acquisire i rendering e renderli disponibili in un report dedicato. Ciò consente di visualizzare in anteprima il messaggio inviato nei diversi contesti in cui può essere ricevuto e di verificare la compatibilità nei desktop e nelle applicazioni principali.

>[!CAUTION]
>Il rendering della casella in entrata non è compatibile con [consegne ricorrenti](../../automation/workflow/recurring-delivery.md).

Litmus è un’applicazione di convalida e anteprima delle e-mail ricca di funzioni. Consente ai creatori di contenuti e-mail di visualizzare in anteprima il contenuto dei messaggi in oltre 70 renderer e-mail, ad esempio la casella in entrata Gmail o il client Apple Mail.

I client per dispositivi mobili, di messaggistica e di posta sul Web disponibili per il **rendering Posta in arrivo** in Adobe Campaign sono elencati nel [sito Web Litmus](https://litmus.com/email-testing){target="_blank"} (fare clic su **Visualizza tutti i client di posta elettronica**).

>[!NOTE]
>
>Il rendering della casella in entrata non è necessario per testare la personalizzazione nelle consegne. Personalization può essere controllato con gli strumenti di Adobe Campaign come **[!UICONTROL Preview]** e [Bozze](preview-and-proof.md#send-proofs).

## Informazioni sui token Litmus {#about-litmus-tokens}

Poiché Litmus è un servizio di terze parti, funziona su un modello di credito per utilizzo. Ogni volta che un utente chiama la funzionalità Litmus, il credito viene dedotto.

In Adobe Campaign, il merito corrisponde al numero di rendering disponibili (noti come token).

>[!NOTE]
>
>Il numero di token Litmus disponibili dipende dalla licenza Campaign acquistata. Controllare il contratto di licenza.

Ogni volta che utilizzi la funzione **[!UICONTROL Inbox rendering]** in una consegna, ogni rendering generato diminuisce di uno i token disponibili.

>[!IMPORTANT]
>
>I token rappresentano ogni singolo rendering e non l’intero report di rendering della casella in entrata, il che significa che:
>
>* Ogni volta che viene generato il report di rendering della casella in entrata, viene dedotto un token per ogni client di messaggistica: un token per il rendering di Outlook 2000, uno per il rendering di Outlook 2010, uno per il rendering di Apple Mail 9 e così via.
>* Per la stessa consegna, se generi nuovamente il rendering della casella in entrata, il numero di token disponibili viene nuovamente diminuito del numero di rendering generati.
>

Il numero di token disponibili rimanenti viene visualizzato nel report di rendering della [casella in entrata](#inbox-rendering-report).

![Rapporto dei risultati di rendering della casella in entrata con il numero di token utilizzati del pacchetto mensile evidenziato](assets/s_tn_inbox_rendering_tokens.png)

In genere, la funzione di rendering della casella in entrata viene utilizzata per testare il framework HTML di un messaggio e-mail di nuova progettazione. Ogni rendering richiede circa 70 token (a seconda del numero di ambienti generalmente testati su). Tuttavia, in alcuni casi potresti aver bisogno di più rapporti di rendering della casella in entrata per testare completamente la consegna. Potrebbero quindi essere necessari più token per completare diversi controlli.

## Accesso al report di rendering della casella in entrata {#accessing-the-inbox-rendering-report}

Dopo aver creato la consegna e-mail e averne definito il contenuto e la popolazione target, effettua le seguenti operazioni.

Per ulteriori informazioni sulla creazione, progettazione e targeting di una consegna, consulta questa [pagina](defining-the-email-content.md).


1. Nella barra superiore della consegna, fai clic sul pulsante **[!UICONTROL Inbox rendering]**.

1. Select **[!UICONTROL Analyze]** per avviare il processo di acquisizione.

   ![Pulsante di rendering della casella in entrata nella barra degli strumenti di consegna e il pulsante Analizza nella finestra di dialogo di rendering della casella in entrata](assets/s_tn_inbox_rendering_button.png)

   Viene inviata una bozza. È possibile accedere alle miniature di rendering nella bozza pochi minuti dopo l’invio delle e-mail. Per ulteriori informazioni sull&#39;invio di bozze, consulta [Invia bozze](preview-and-proof.md#send-proofs).

1. Dopo l’invio, la bozza viene visualizzata nell’elenco delle consegne. Fare doppio clic su di esso.

   ![Elenco delle consegne con la prova della consegna e-mail selezionata dopo l&#39;invio](assets/s_tn_inbox_rendering_delivery_list.png)

1. Passa alla scheda **Rendering casella in entrata** della bozza.

   ![Scheda Rendering casella in entrata della bozza, evidenziata, con il riepilogo del report e la sezione Mobile](assets/s_tn_inbox_rendering_tab.png)

   Viene visualizzato il report di rendering della casella in entrata.

## Rapporto di rendering della casella in entrata {#inbox-rendering-report}

Questo report visualizza i rendering della casella in entrata così come vengono visualizzati al destinatario. I rendering possono variare a seconda di come il destinatario apre la consegna e-mail: in un browser, su un dispositivo mobile o tramite un’applicazione e-mail.

La sezione superiore presenta la ripartizione del numero di messaggi ricevuti, indesiderati (spam), non ricevuti o in attesa di ricezione tramite una rappresentazione grafica con codice colore.

![Grafico a torta di Posta in arrivo, Spam, Non ricevuto e In attesa di ricezione, con Non ricevuto e In attesa nascosto](assets/s_tn_inbox_rendering_summary.png){width="40%"}

Passa il puntatore del mouse sul grafico per visualizzare i dettagli di ciascun colore. Fare clic su un elemento dell&#39;elenco per nascondere o visualizzare la categoria corrispondente nel grafico.

Il corpo del report è diviso in tre parti: **[!UICONTROL Mobile]**, **[!UICONTROL Desktop]** e **[!UICONTROL Webmails]**. Per visualizzare tutti i rendering raggruppati in queste tre categorie, scorri il report verso il basso.

![Sezione Webmails del report di rendering della casella in entrata con una scheda per ogni combinazione di webmail e browser](assets/s_tn_inbox_rendering_report.png)

Per ottenere i dettagli di ciascun report, fai clic sulla scheda corrispondente. Viene visualizzato il rendering per il metodo di ricezione selezionato.

![Rendering dettagliato dell&#39;e-mail in Gmail su Chrome, aperto dalla relativa scheda nel report](assets/s_tn_inbox_rendering_example.png)
