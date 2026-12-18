---
product: campaign
title: Approvazione
description: Approvazione
feature: Workflows, Approvals
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 9e57d21c-ce16-448d-97f1-8c6844acb37b
TQID: 'https://experienceleague.adobe.com/wmqV-ZCTwYaGQHTxIZ3iZpv9cTR4TrGDtXuV-YfF1Io'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
  - id: ce296ecd-3d06-45ab-83c3-37214e8ce31c
    internal-label: Approvals
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '646'
ht-degree: 0%
---
# Approvazione{#approval}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come assegnare un&#39;attività Approvazione agli operatori, personalizzare il messaggio ricevuto e definire le possibili risposte in modo da consentire al flusso di lavoro di eseguire altre attività in attesa di una risposta.

>[!ENDSHADEBOX]

Un&#39;attività **Approval** richiede la partecipazione di un operatore. All’operatore viene assegnata un’attività e può rispondere tramite e-mail, utilizzando la pagina web collegata nel messaggio e-mail o tramite la console.

## Assegnazione attività {#task-assignment}

Per impostazione predefinita, l’approvazione viene assegnata a un gruppo di operatori. Questo gruppo rappresenta un ruolo, ad esempio &quot;Gruppo di contenuti newsletter&quot; o &quot;Gruppo di targeting newsletter&quot;. Ogni operatore del gruppo può rispondere, ma viene presa in considerazione solo la prima risposta (tranne in caso di più approvazioni).

Se necessario, è possibile assegnare l&#39;attività di approvazione a un singolo operatore o a un insieme di operatori definiti da un filtro.

* Per selezionare un singolo operatore, selezionare il valore **[!UICONTROL Operator]** nel campo **[!UICONTROL Assignment type]** e selezionare l&#39;operatore corrispondente nell&#39;elenco a discesa del campo **[!UICONTROL Assignee]**.

  ![Attività di approvazione con l&#39;elenco dei tipi di assegnazione aperto ed operatore evidenziato](assets/s_advuser_validation_box_assign.png)

  >[!CAUTION]
  >
  >Solo l&#39;operatore scelto sarà autorizzato ad approvare l&#39;attività.

* Puoi definire una query per filtrare gli operatori di approvazione. A tale scopo, selezionare il valore **[!UICONTROL Filter]** nel campo **[!UICONTROL Assignment type]** e fare clic sul collegamento **[!UICONTROL Advanced parameters...]** per definire le condizioni di filtro, come illustrato nell&#39;esempio seguente:

  ![Attività di approvazione impostata su Filtro, con parametri avanzati che filtrano condizioni in cui Reparto è uguale a un valore](assets/s_advuser_validation_box_filter.png)

In caso di approvazione singola, viene attivata la transizione corrispondente alla scelta dell’operatore e l’operazione è terminata: gli altri operatori non possono rispondere.

In caso di più approvazioni, sono abilitate le transizioni corrispondenti alla scelta di ciascun operatore. L&#39;attività viene completata quando tutti gli operatori del gruppo hanno risposto o quando l&#39;attività è scaduta.

Questa attività non blocca l’elaborazione e il flusso di lavoro può eseguire altre attività in attesa di risposta.

Un operatore può approvare i compiti assegnati a tale operatore dalla console client. Un operatore con diritti di amministratore può visualizzare ed eliminare le attività assegnate a qualsiasi operatore, ma non può rispondervi.

La modifica del titolo o del corpo del messaggio dell’attività non influisce sulle attività correnti, ma, d’altra parte, la modifica delle scelte possibili influisce direttamente sulle attività correnti, che ereditano automaticamente il nuovo elenco di scelte.

Le attività di tipo **Approvazione** sono accessibili dal nodo **[!UICONTROL Administration > Production > Objects created automatically > Approvals pending]**: gli operatori possono accedere al modulo di approvazione direttamente tramite questa visualizzazione.

![Elenco approvazioni in sospeso con il messaggio nella finestra Approvazione attività, Scelta Sì o No e pulsante Approva](assets/s_advuser_validation_from_console.png)

## Proprietà {#properties}

Le variabili di personalizzazione possono essere utilizzate nel messaggio inviato ai revisori. Possono essere inseriti nel titolo o nel corpo del messaggio.

![Attività di approvazione con un menu di personalizzazione utilizzato per inserire variabili di attività ed eventi nel campo Titolo](assets/edit_validation.png)

Questo campo **[!UICONTROL Title]** contiene il titolo del messaggio: Questo è l&#39;oggetto del messaggio e-mail inviato. Il titolo e il corpo del messaggio sono modelli di JavaScript e possono quindi contenere valori calcolati in base al contesto del flusso di lavoro.

La sezione inferiore dell’editor ti consente di definire l’elenco delle risposte possibili. Esiste una transizione corrispondente a ogni risposta. Il nome è l&#39;identificatore interno e l&#39;etichetta è il testo che verrà visualizzato nell&#39;elenco di scelte.

Fai clic sul collegamento **[!UICONTROL Advanced parameters...]** per selezionare il modello di consegna da utilizzare per la notifica agli operatori. Il modello predefinito (nome interno &quot;notificationAssignee&quot;) prende il titolo e il messaggio e aggiunge un collegamento alla pagina web utilizzata per rispondere.

Questo modello può essere modificato per personalizzare il layout del messaggio, ma è preferibile crearne una copia. Il meccanismo di targeting (file esterno, mappatura destinazione) non deve essere modificato perché è necessario per il corretto funzionamento delle notifiche.

Un esempio di approvazione viene visualizzato in [Definizione delle approvazioni](define-approvals.md).

## Parametri di output {#output-parameters}

* **[!UICONTROL response]**

  Commento relativo alla risposta

* **[!UICONTROL responseOperator]**

  Identificatore dell’operatore che ha risposto. Questo campo è un valore numerico, ma un campo **[!UICONTROL String]**.
