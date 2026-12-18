---
title: Registri di tracciamento degli accessi
description: Scopri come accedere e interpretare i registri di tracciamento
feature: Monitoring
role: User
level: Beginner
exl-id: df494786-5950-4646-aa9c-4dde45845057
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/yiuHvMtsmTULvX9X0ZjlMexNMsXpyGhkosOyMc-VoTs'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: a39dbcf0-89cb-4765-9bcb-cf9dfbe2875f
    internal-label: Troubleshooting
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '403'
ht-degree: 0%
---
# Registri di tracciamento degli accessi {#accessing-the-tracking-logs}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come visualizzare il tracciamento nei profili dei destinatari e nelle consegne e come controllare il flusso di lavoro tecnico di tracciamento in modo da poter analizzare il comportamento dei destinatari e identificare i pattern di coinvolgimento.

>[!ENDSHADEBOX]

Quando la consegna è stata inviata e il tracciamento è attivato, il flusso di lavoro tecnico **[!UICONTROL Tracking]** è responsabile del recupero dei dati di tracciamento. Viene eseguito ogni ora per impostazione predefinita.

## Visualizza tracciamento nei profili dei destinatari {#recipient-tracking}

Queste informazioni vengono visualizzate nella scheda **[!UICONTROL Tracking]** del profilo dei destinatari interessati dalla consegna, come nell’esempio seguente:

![Scheda di tracciamento di un elenco di profili dei destinatari con clic tracciati e aperture con data, etichetta, tipo e consegna](assets/s_ncs_user_select_tracking_tab_from_recipient.png)

In questa scheda vengono visualizzati tutti gli URL tracciati e su cui il destinatario ha fatto clic, tra cui:

* URL su cui è stato fatto clic
* Data e ora del clic
* La consegna in cui è stato trovato l’URL
* Qualsiasi altra informazione di tracciamento rilevante

Puoi filtrare e ordinare queste informazioni per analizzare il comportamento dei destinatari e identificare i pattern di coinvolgimento.

## Visualizza tracciamento nelle consegne {#delivery-tracking}

Le informazioni di tracciamento sono accessibili anche tramite la scheda **[!UICONTROL Tracking]** della consegna.

![Scheda di tracciamento di un elenco di consegne con registri di tracciamento contenenti data, etichetta, tipo e destinatario](assets/s_ncs_user_select_tracking_tab_from_del.png)

Da questa scheda puoi visualizzare:

* **[!UICONTROL Tracking statistics]**: fornisce una panoramica di aperture, clic e altri eventi di tracciamento
* **[!UICONTROL URLs and click streams]**: mostra quali collegamenti sono stati selezionati e quante volte
* **[!UICONTROL Hot clicks]**: visualizza una rappresentazione visiva della posizione in cui i destinatari hanno fatto clic nel messaggio
* **[!UICONTROL Tracking logs]**: fornisce record di tracciamento individuali dettagliati

## Risoluzione dei problemi di tracciamento {#troubleshooting}

>[!NOTE]
>
>Se non riesci a visualizzare la scheda **[!UICONTROL Tracking]** di una consegna, significa che il tracciamento non è stato attivato. Per informazioni su come configurare il tracciamento, consulta [Configurare i collegamenti tracciati](tracked-links.md).

### Controlla il flusso di lavoro tecnico di tracciamento {#check-tracking-workflow}

Per raccogliere i dati di tracciamento, il flusso di lavoro tecnico di tracciamento deve essere in esecuzione. È possibile individuare il flusso di lavoro tecnico di tracciamento nella cartella **[!UICONTROL Administration > Production > Technical workflows]**.

Per verificare il flusso di lavoro:

1. Apri il flusso di lavoro **[!UICONTROL Tracking]**
1. Controlla la data dell’ultima esecuzione
1. Verifica che non siano presenti errori nei registri del flusso di lavoro

Se il flusso di lavoro non è in esecuzione o presenta errori, contatta l’amministratore di sistema.

## Verificare la raccolta dati di tracciamento

Dopo aver inviato una consegna con il tracciamento abilitato:

1. Attendi l’esecuzione del flusso di lavoro di tracciamento (per impostazione predefinita, ogni ora)
1. Apri la consegna e passa alla scheda **[!UICONTROL Tracking]**
1. Verifica che siano visualizzati i dati di tracciamento
1. Se non vengono visualizzati dati, verificare che:
   * Il tracciamento è stato attivato nelle impostazioni di consegna
   * Il flusso di lavoro tecnico di tracciamento è in esecuzione
   * I destinatari hanno aperto l’e-mail e fatto clic sui collegamenti

## Argomenti correlati {#related-topics}

* [Scopri come configurare i collegamenti tracciati](tracked-links.md)
* [Scopri come verificare il tracciamento](testing-tracking.md)
* [Comprendere i rapporti di tracciamento](../reporting/delivery-reports.md#tracking-indicators)

