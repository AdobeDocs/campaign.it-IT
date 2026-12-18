---
product: campaign
title: E-mail in entrata
description: Ulteriori informazioni sull’attività del flusso di lavoro Inbound Email
feature: Workflows, Channels Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 6cc2c415-1886-4f31-8020-dbaf97a3cc43
TQID: 'https://experienceleague.adobe.com/5Kmhzi-ZkvEhkzJr6LGk-wPo8EPWsbUOjHwPymcNGtA'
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
  - id: bce277d1-7efa-48d8-9a1b-b588bb45ba1c
    internal-label: Channels Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '419'
ht-degree: 0%
---
# E-mail in entrata{#inbound-emails}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come immettere i parametri del server POP3, creare uno script per l&#39;elaborazione di ogni messaggio e impostare una pianificazione e una scadenza in modo da poter scaricare ed elaborare i messaggi e-mail da un server di posta POP3.

>[!ENDSHADEBOX]

L&#39;attività **Inbound emails** ti consente di scaricare ed elaborare messaggi di posta elettronica da un server di posta POP3.

![Finestra di dialogo attività e-mail in entrata con il server POP3, l&#39;account esterno e i campi di script](assets/email_rec_edit_1.png)

La prima scheda dell&#39;attività **Posta in arrivo** consente di immettere i parametri del server POP3 e di immettere lo script da eseguire al ricevimento di ogni messaggio. La seconda scheda ti consente di assegnare una pianificazione all’attività e la terza scheda definisce le condizioni di scadenza dell’attività.

1. **[!UICONTROL Inbound Emails]**

   * **[!UICONTROL Use an external account]**

     Quando questa opzione è attivata, è possibile selezionare un account POP3 esterno invece di immettere i parametri di connessione. Il campo **[!UICONTROL External account]** specifica l&#39;account POP3 esterno da utilizzare per la connessione al servizio e-mail. Questo campo è visibile solo se è abilitata l’opzione &quot;Usa un account esterno&quot;.

     Se questa opzione non è selezionata, è necessario specificare i seguenti parametri:

     ![Sezione del server POP3 con i campi del server POP3, dell&#39;account POP3, della password e della porta](assets/email_rec_edit_1b.png)

     * **[!UICONTROL POP3 server]**

       Nome del server POP3.

     * **[!UICONTROL POP3 account]**

       Nome dell’utente.

     * **[!UICONTROL Password]**

       Password dell’account utente.

     * **[!UICONTROL Port]**

       Numero porta di connessione POP3. La porta predefinita è 110.

   * **[!UICONTROL Stop as soon as email is processed]**

     Questa opzione consente di elaborare le e-mail singolarmente. L’attività attiva la relativa transizione una sola volta e quindi termina l’elaborazione, lasciando sul server i messaggi non elaborati.

1. **[!UICONTROL Script]**

   Lo script consente di elaborare il messaggio ed eseguire varie operazioni che dipendono dal contenuto del messaggio. Lo script viene eseguito per ogni messaggio e può determinare l’operazione da eseguire sui messaggi (lasciare o eliminare il messaggio) e l’attivazione della transizione in uscita.

   Il codice restituito deve essere uno dei seguenti valori:

   * 1 - Elimina il messaggio dal server e attiva la transizione in uscita.
   * 2 - Lascia il messaggio sul server e attiva la transizione in uscita.
   * 3 - Elimina il messaggio dal server.
   * 4 - Lascia il messaggio sul server.

   Il contenuto del messaggio è accessibile dalla variabile globale **[!UICONTROL mailMessage]**.

1. **[!UICONTROL Schedule]**

   Per definire una pianificazione per l&#39;attività, fare clic sulla scheda **[!UICONTROL Scheduling]** e selezionare **[!UICONTROL Plan execution]**. Fare clic sul pulsante **[!UICONTROL Change]** per configurare la pianificazione.

   La configurazione della pianificazione è la stessa dell’attività di pianificazione. Consulta [Scheduler](scheduler.md).

1. **[!UICONTROL Expiration]**

   È possibile definire i ritardi di scadenza tramite la scheda **[!UICONTROL Expiration]**.

   ![Scheda Scadenza e-mail in entrata con l&#39;elenco Tipo di scadenza che mostra le opzioni di ritardo e scadenza](assets/email_rec_edit_3.png)

   La configurazione è la stessa dell’attività di pianificazione. Consulta [Scadenze](define-approvals.md).
