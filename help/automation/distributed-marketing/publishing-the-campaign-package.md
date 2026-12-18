---
product: campaign
title: Pubblicare il pacchetto della campagna
description: Pubblicare il pacchetto della campagna
feature: Distributed Marketing
version: Campaign v8, Campaign Classic v7
role: User
exl-id: 2cd1981d-f192-41dc-b2f2-4fcd60493079
TQID: https://experienceleague.adobe.com/cikc1fFIGeRzZ-mas4mqGqMsuMCSDOHhBT2g4tf8fZw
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
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '600'
ht-degree: 2%
---
# Pubblicare il pacchetto della campagna{#publishing-the-campaign-package}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come assegnare un revisore, aggiungere altri revisori, impostare la timeline di approvazione con i promemoria e approvare tramite la console client in modo da poter pubblicare le campagne che desideri offrire alle entità locali.

>[!ENDSHADEBOX]

Gli operatori di entità centrali pubblicano le campagne che desiderano offrire alle entità locali in **[!UICONTROL list of campaign packages]**.

Prima di poter essere pubblicati nell’elenco dei pacchetti della campagna, i pacchetti della campagna devono essere approvati dall’entità centrale. A questo scopo, puoi specificare un revisore o un gruppo di revisori tramite il collegamento **[!UICONTROL Approval parameters]** nel pacchetto della campagna.

## Assegnare un revisore {#assigning-a-reviewer}

Per selezionare il revisore, fare clic sul collegamento **[!UICONTROL Approval parameters]** dal pacchetto della campagna e scegliere il revisore appropriato dall&#39;elenco a discesa.

![Finestra di dialogo Parametri di approvazione di un pacchetto della campagna con il campo Revisore impostato su un gruppo di gestione centrale.](assets/s_advuser_mkg_dist_define_valid.png)

È quindi possibile avviare il processo di approvazione facendo clic su **[!UICONTROL Submit for approval]**.

![Dashboard del pacchetto Campaign che mostra il messaggio inviato per l&#39;approvazione e il pulsante Approva il pacchetto.](assets/s_advuser_mkg_dist_valid_process.png)

Viene quindi inviato un messaggio di notifica al revisore per confermare la disponibilità di questo pacchetto della campagna. Il messaggio contiene un collegamento per accettare o rifiutare l’approvazione tramite accesso web.

![E-mail di approvazione con il collegamento Accetta o rifiuta, apertura della pagina Azione sul pacchetto con le opzioni Accetta e Rifiuta.](assets/s_advuser_mkg_dist_valid_process1.png)

>[!NOTE]
>
>A livello di entità organizzativa, è inoltre possibile specificare revisori per approvare gli ordini. Per ulteriori informazioni, consulta [Entità organizzative](about-distributed-marketing.md#organizational-entities).

## Aggiungi altri revisori {#adding-other-reviewers}

Puoi aggiungere altri revisori dal collegamento **[!UICONTROL Edit...]**, che si trova nella scheda **[!UICONTROL Approval parameters...]** del pacchetto della campagna.

![Collegamento Modifica nei parametri di approvazione che apre la finestra Modifica revisori con revisori aggiuntivi e pianificazione dell&#39;approvazione.](assets/s_advuser_mkg_dist_select_op_valid.png)

## Timeline di approvazione {#approval-periods}

Per impostazione predefinita, ai revisori vengono concessi tre giorni dalla data di invio per elaborare l’approvazione.

All’interno della finestra di modifica dei revisori, puoi anche impostare i promemoria per l’invio di uno o più messaggi se un pacchetto della campagna non è stato approvato. A tale scopo, fare clic sul collegamento **[!UICONTROL Add reminder]**, quindi sul pulsante **[!UICONTROL Add]**.

I promemoria possono essere inviati in una determinata data e/o **x** giorni dopo la data di invio. Il tipo di promemoria può essere configurato nella prima colonna della tabella dei promemoria. Nell&#39;esempio seguente, i revisori riceveranno un messaggio di promemoria il 01/11/2023, ovvero due giorni prima della data selezionata nella colonna **[!UICONTROL Date]**, e un secondo promemoria un giorno prima della fine del periodo di approvazione, ovvero due giorni dopo la data di invio per l&#39;approvazione.

![Finestra Modifica revisori con un ritardo di approvazione 3d e due promemoria: Ritardo dalla scadenza di approvazione e Data specificata.](assets/s_advuser_mkg_dist_reminder_planning.png)

Una volta definito e inviato il pacchetto per l&#39;approvazione, la pianificazione dell&#39;esecuzione viene visualizzata nella scheda **[!UICONTROL Audit]**. Mostra la scadenza dell’elaborazione calcolata in base alla configurazione precedente, nonché le date di tutti i promemoria configurati.

## Approva tramite la console client {#approving-via-the-adobe-campaign-console}

Se non è stato specificato alcun revisore o se nessuno degli operatori notificati ha approvato il pacchetto, il pulsante **[!UICONTROL Approve the package]** consente di passare direttamente all&#39;approvazione dal pacchetto della campagna **[!UICONTROL Dashboard]** o dalla panoramica dei pacchetti.

![Approva il pulsante del pacchetto aprendo la finestra di dialogo Azione sul pacchetto con le opzioni Accetta o Rifiuta e un campo Commento.](assets/s_advuser_mkg_dist_valid_button.png)

Dopo l’approvazione, la campagna viene pubblicata, aggiunta all’elenco e, non appena viene raggiunta la data di disponibilità, le entità locali possono utilizzarla. Se durante la creazione della campagna sono state specificate le entità locali, viene inviato un messaggio agli operatori nel gruppo di notifica per comunicare loro che la campagna è disponibile. Se in precedenza non è stata specificata alcuna entità, la campagna è disponibile per tutte le entità locali per impostazione predefinita. Per ulteriori informazioni, consulta [Entità organizzative](about-distributed-marketing.md#organizational-entities).
