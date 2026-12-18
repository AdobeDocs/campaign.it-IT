---
product: campaign
title: Impostazioni di esecuzione
description: Impostazioni di esecuzione
feature: Interaction, Offers
version: Campaign v8, Campaign Classic v7
audience: interaction
content-type: reference
topic-tags: simulating-offers
exl-id: e2dea4a0-9ed8-47b6-a16b-eeee653d2290
TQID: 'https://experienceleague.adobe.com/k2-e-laXDXtVyBJnoiyKAdNHKiS3nB-t1X1cEaqeudM'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b6fcaf36-3bc4-4604-94f3-81b5d3f41ecf
    internal-label: Offer Management
  - id: 65702805-0026-5ca1-843a-144fa79f0883
    internal-label: Interaction
  - id: ea08db70-4682-59a2-9408-9aedd9548e07
    internal-label: Offers
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '190'
ht-degree: 3%
---
# Impostazioni di esecuzione{#execution-settings}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come pianificare una simulazione per un periodo di bassa attività in base alla priorità e registrare le query SQL nel giornale di registrazione per ottimizzare le prestazioni di Adobe Campaign e rilevare eventuali malfunzionamenti.

>[!ENDSHADEBOX]

Quando crei una simulazione, puoi specificare le impostazioni di esecuzione, se necessario. Queste impostazioni consentono di eseguire la simulazione in un periodo di bassa attività a seconda della priorità o di registrare le query SQL nel registro. Questa fase è facoltativa.

Queste impostazioni possono essere modificate in seguito nella scheda **[!UICONTROL General]** della finestra di simulazione.

![Scheda Generale di una simulazione con impostazioni di esecuzione: pianificazione attività bassa, registrazione SQL e elenco priorità.](assets/offer_simulation_008.png)

* **[!UICONTROL Schedule execution for a time of low activity]** : consente di pianificare la simulazione in base alla priorità scelta (Bassa, Media o Alta) per ottimizzare le prestazioni di Adobe Campaign.
* **[!UICONTROL Priority]** : questo è il livello applicato alla simulazione per pianificarla. Quando l&#39;opzione **[!UICONTROL Schedule execution for a time of low activity]** è selezionata, il flusso di lavoro di elaborazione della campagna seleziona un periodo di bassa attività per avviare la campagna.
* **[!UICONTROL Log SQL queries in the journal]** : questa funzionalità è riservata agli utenti esperti. Consente di aggiungere una scheda al registro che visualizza le query SQL per rilevare possibili malfunzionamenti se la simulazione termina con errori.
