---
product: campaign
title: Creare modelli di consegna
description: Scopri come eseguire il test A/B tramite un caso d’uso dedicato
role: User
feature: A/B Testing
version: Campaign v8, Campaign Classic v7
exl-id: 77b3a906-b76e-49e1-b524-b6f1ae537259
TQID: 'https://experienceleague.adobe.com/eble-fTf8Rk7fFGnKNh5pLUhMaLdZlJrG-vjrhbHx1I'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b631758a-142d-425f-b9aa-f756d85cb979
    internal-label: Campaign Email Designer
  - id: c858a28b-ea19-49b0-8d48-828717fad89c
    internal-label: Prepare and test messages
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: d5bbe3da-ba85-4242-817e-54f7c4b943e0
    internal-label: A/B testing
  - id: e739ee2b-6228-412e-878f-45de0791417d
    internal-label: Use cases
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 22d1f1c0d684951999f8f49772629c0e9afceca2
workflow-type: tm+mt
source-wordcount: '95'
ht-degree: 6%
---
# Test AB: creare i modelli di consegna {#step-3--creating-two-delivery-templates}

Ora vogliamo creare due modelli di consegna. A ogni modello verrà fatto riferimento in un&#39;attività **[!UICONTROL Email delivery]** collegata all&#39;attività **[!UICONTROL Split]**. Consulta la [documentazione di Campaign v8](https://experienceleague.adobe.com/docs/campaign/campaign-v8/send/create-templates.html?lang=it){target="_blank"}.

1. Selezionare la cartella **[!UICONTROL Resources > Delivery template]**.
1. Duplica il modello di consegna **[!UICONTROL Email]**.

   ![](assets/use_case_abtesting_deliverymodel_001.png)

1. Crea il contenuto da utilizzare per la consegna A.

   ![](assets/use_case_abtesting_deliverymodel_002.png)

1. Ripeti questo processo per creare un modello per la consegna B.

   ![](assets/use_case_abtesting_deliverymodel_003.png)

Ora puoi configurare le consegne nel flusso di lavoro. [Ulteriori informazioni](a-b-testing-uc-configuring-deliveries.md).
