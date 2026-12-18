---
product: campaign
title: Audit trail
description: Scopri come monitorare l’istanza con Campaign Audit trail
feature: Audit Trail, Monitoring, Workflows
version: Campaign v8, Campaign Classic v7
exl-id: 6a937575-42d4-4dc5-8168-43c25bb2cde6
TQID: 'https://experienceleague.adobe.com/0a5LrtW8EomSlw-mLwLTplBpEPovWLC-sXFdoSQYhV0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: cebd7cfa-b9fa-4d9f-a2ab-fce31f32c4a3
    internal-label: Audit trail
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '710'
ht-degree: 1%
---
# Audit trail{#audit-trail}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come accedere a Audit trail, controllare le ultime modifiche apportate alle entità e abilitarlo o disabilitarlo per un&#39;attività specifica per risparmiare spazio nel database.

>[!ENDSHADEBOX]

La funzionalità **[!UICONTROL Audit trail]** di Adobe Campaign offre un record granulare di tutte le modifiche apportate a entità importanti all&#39;interno dell&#39;istanza, in genere quelle che influiscono in modo significativo sul corretto funzionamento dell&#39;istanza. Fungendo da registro in tempo reale, acquisisce un elenco dettagliato di azioni ed eventi nel momento in cui si verificano.

>[!NOTE]
>
>Adobe Campaign non controlla le modifiche apportate all’interno di diritti utente, modelli, personalizzazioni o campagne.\
>L’audit trail può essere gestito solo dagli amministratori dell’istanza.

+++ Ulteriori informazioni sulle entità disponibili in Audit Trail

* **Audit trail dello schema**: consente di esplorare le modifiche apportate agli schemi, nonché di identificare chi ha apportato tali modifiche e quando si sono verificate.

  Per informazioni dettagliate sugli schemi, consulta questa [pagina](../dev/schemas.md).

* **Audit trail del flusso di lavoro** tiene traccia di tutte le azioni relative ai flussi di lavoro, tra cui:

  * Inizio
  * Pausa
  * Interruzione
  * Riavvio
  * Pulizia che è uguale all’azione Cancella cronologia
  * Simula, che è uguale all’azione Avvia in modalità simulazione
  * Riattivazione uguale all&#39;azione Esegui attività in sospeso ora
  * Interruzione incondizionata

  Per ulteriori informazioni sui flussi di lavoro, consulta questa [pagina](../../automation/workflow/about-workflows.md).

  Per ulteriori informazioni su come monitorare i flussi di lavoro, consulta la [sezione dedicata](../../automation/workflow/monitor-workflow-execution.md).

* **Option audit trail** consente di controllare le attività e le ultime modifiche apportate alle opzioni.

  Per ulteriori informazioni sulle opzioni, consulta questa [pagina](https://experienceleague.adobe.com/it/docs/campaign-classic/using/installing-campaign-classic/appendices/configuring-campaign-options).

* **Audit trail consegna** consente di controllare le attività e le ultime modifiche apportate alle consegne.

  Per ulteriori informazioni sulle consegne, consulta questa [pagina](../start/create-message.md).

* **Account esterno** consente di controllare le modifiche apportate agli account esterni, utilizzate da processi tecnici quali flussi di lavoro tecnici o flussi di lavoro per campagne.

  Per ulteriori informazioni sugli account esterni, consulta questa [pagina](../config/external-accounts.md).

* **Mappatura consegna** consente di monitorare le attività e le modifiche recenti apportate alle mappature di consegna.

  Per ulteriori informazioni sulla mappatura della consegna, consulta questa [pagina](../audiences/target-mappings.md).

* **Applicazione Web** consente di controllare le modifiche apportate ai moduli Web in Campaign V8 utilizzati per creare pagine con campi di input e di selezione e che possono includere dati dal database.

  Per ulteriori informazioni sulle applicazioni Web, consulta questa [pagina](../dev/webapps.md).

* **Offerta** ti consente di controllare le attività e le ultime modifiche apportate alle offerte.

  Per ulteriori informazioni sulle offerte, consulta questa [pagina](../interaction/interaction.md).

* **Operatore** consente di monitorare le attività e le modifiche recenti apportate agli operatori.

  Per ulteriori informazioni sugli operatori, consulta questa [pagina](../interaction/interaction-operators.md).

+++

## Accesso a Audit trail {#accessing-audit-trail}

Per accedere a **[!UICONTROL Audit trail]** dell&#39;istanza:

1. Accedi al menu **[!UICONTROL Explorer]** della tua istanza.

1. Nel menu **[!UICONTROL Administration]**, selezionare **[!UICONTROL Audit]** e quindi **[!UICONTROL Audit Trail]**.

   ![Struttura di Explorer con Administration, Audit, AuditTrail selezionato e l&#39;elenco delle entità sottoposte a audit](assets/audit-trail-1.png)

1. Viene visualizzata la finestra **[!UICONTROL Audit trail]** con l&#39;elenco delle entità. Adobe Campaign controllerà le azioni di creazione, modifica ed eliminazione per le diverse entità.

   Select è una delle entità per ulteriori informazioni sulle ultime modifiche.

1. La finestra **[!UICONTROL Audit entity]** fornisce informazioni più dettagliate sull&#39;entità scelta, ad esempio:

   * **[!UICONTROL Type]**: flusso di lavoro, opzioni, consegne o schemi.
   * **[!UICONTROL Entity]**: nome interno delle attività.
   * **[!UICONTROL Modified by]**: nome utente della persona che ha modificato per ultima l&#39;entità.
   * **[!UICONTROL Action]**: ultima azione eseguita sull&#39;entità, Creata, Modificata o Eliminata.
   * **[!UICONTROL Modification date]**: data dell&#39;ultima azione eseguita su questa entità.

   ![Dettagli entità di controllo che mostrano Tipo, Entità, Modificato da, Azione e Data modifica](assets/audit-trail-2.png)

>[!NOTE]
>
>Per impostazione predefinita, il periodo di conservazione è impostato su 180 giorni per **[!UICONTROL Audit logs]**. Questo valore può essere modificato nella procedura guidata di distribuzione.

## Attiva/disattiva Audit trail {#enable-disable-audit-trail}

L’audit trail può essere facilmente attivato o disattivato per un’attività specifica se, ad esempio, si desidera risparmiare spazio nel database.

Per eseguire questa operazione:

1. Accedi al menu **[!UICONTROL Explorer]** della tua istanza.

1. Nel menu **[!UICONTROL Administration]**, selezionare **[!UICONTROL Platform]** e quindi **[!UICONTROL Options]**.

1. Select una delle seguenti opzioni a seconda dell’entità da attivare/disattivare:

   * Per il flusso di lavoro: **[!UICONTROL XtkAudit_Workflows]**
   * Per gli schemi: **[!UICONTROL XtkAudit_DataSchema]**
   * Per le opzioni: **[!UICONTROL XtkAudit_Option]**
   * Per le consegne: **[!UICONTROL XtkAudit_Delivery]**
   * Per Account Esterno: **[!UICONTROL XtkAudit_ExtAccount]**
   * Per mapping di consegna: **[!UICONTROL XtkAudit_DeliveryMapping]**
   * Per l&#39;applicazione Web: **[!UICONTROL XtkAudit_WebApp]**
   * Per offerta: **[!UICONTROL XtkAudit_Offer]**
   * Per l&#39;operatore: **[!UICONTROL XtkAudit_Operator]**
   * Per ogni entità: **[!UICONTROL XtkAudit_Enable_All]**

   ![Elenco opzioni in Amministrazione, Platform filtrato su XtkAudit_ con l&#39;opzione XtkAudit_Delivery selezionata](assets/audit-trail-3.png)

1. Modificare **[!UICONTROL Value]** in 1 se si desidera abilitare l&#39;entità o in 0 se si desidera disabilitarla.

   ![Opzione XtkAudit_Delivery con il campo Valore (numero intero) impostato su 1 per abilitare Audit trail](assets/audit-trail-4.png)

1. Fai clic su **[!UICONTROL Save]**.
